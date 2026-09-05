# Multipart and MIME

Read this during Step 2 for `multipart/form-data` uploads, `multipart/mixed` and email
MIME, and anything else that separates parts with a delimiter string. Read the in-band
signaling section of `format-design.md` alongside it, because multipart is that section's
worked example: the boundary between data and framing is a byte string that travels inside
the data channel, and it is chosen by the sender.

## The boundary is attacker-controlled, twice

The `Content-Type` header names the delimiter, and the body is scanned for it. The sender
picks both. The specification says a sender must choose a boundary that does not occur in
the content; a receiver has no way to enforce that, and cannot even detect a violation
without deciding which occurrence was meant.

So the parser's job is to find part separators in a stream where the attacker controls the
separator, the content, and the relationship between them. Everything below follows from
that.

Concretely, check how the parser handles:

- A boundary parameter that is quoted, unquoted, has trailing whitespace, is empty, is
  longer than the 70-character limit, or appears twice in the header.
- A missing boundary parameter, and a body whose first line is not a boundary.
- `--boundary` appearing inside a part's data, and `--boundary--` appearing early.
- Bare LF versus CRLF line endings. Parsers differ on whether a part may be terminated by
  a bare LF, and that difference alone lets one component see one part where another sees
  two.
- **Preamble and epilogue.** Text before the first boundary and after the final terminator
  must be ignored. Anything a parser ignores is a place to hide content that a differently
  written parser does not ignore.

Where the code resynchronizes after a malformed part rather than rejecting the message,
that is a step of the machine in `weird-machines.md`, not error handling.

## Part headers are a second, weaker parser

Each part carries its own headers, and `Content-Disposition` in particular:

- **`name` and `filename` are quoted strings** with escaping rules that parsers implement
  inconsistently. Embedded quotes, semicolons, and newlines inside the quoted value are
  the classic route to making two parsers disagree about where the parameter ends.
- **RFC 2231 / RFC 5987 continuations and encodings.** `filename*=UTF-8''...` coexists
  with plain `filename=`, and when both are present implementations differ on which wins.
  A scanner reading one and an application reading the other is a filename differential —
  which matters because the filename usually reaches a filesystem.
- **Duplicate part names.** First-wins, last-wins, or collected into a list, chosen
  independently by every framework. A gateway that inspects the first `file` part and an
  application that processes the last is the standard upload-filter bypass.
- **`Content-Transfer-Encoding` inside a part.** Legacy for `multipart/form-data`, but
  some parsers still honour base64 or quoted-printable. Where an inspection layer does not
  decode and the application does, the inspection layer is examining a different document
  — the historical antivirus and WAF evasion, and structurally identical to the
  canonicalization-gap entry in `second-parsers.md`.
- Nested `multipart/*` inside a part, with its own boundary and its own depth.

## There is no length

A part ends when the next boundary is found, so the length of a part is not known until
after it has been read. That has three consequences worth stating in a report:

- Full recognition before processing is impossible without buffering, which is the
  streaming case in Step 3. Where the code writes an upload to disk while scanning for the
  boundary, processing has begun before the message was accepted.
- Truncation is indistinguishable from a part that simply ends. A connection cut mid-part
  produces a structurally plausible document.
- Resource limits cannot be derived from the format. Part count, per-part size, total
  size, header count and header size per part, and nesting depth all have to be imposed
  from outside, and the absence of any of them is a denial-of-service finding rather than
  a hardening suggestion.

## Filenames are not paths

The `filename` parameter is a string chosen by the client. It is not a path component and
must never be used as one. The failure modes are the usual set — `..` segments, absolute
paths, backslashes on receivers that treat them as separators, embedded NUL, trailing dots
and spaces on Windows, reserved device names, and Unicode normalization making two
distinct uploads collide.

The recommendation is not "sanitize the filename." It is to generate the storage name
yourself and keep the client's string as an opaque label in metadata, which removes the
class rather than filtering it.

## Where multipart meets the transport

Multipart bodies sit inside HTTP requests, so the framing questions compound: a
`Content-Length` disagreeing with `Transfer-Encoding`, or a chunked body whose chunk
boundaries do not align with part boundaries, gives a front end and an origin two
different views of where the body ends. That is request smuggling, and it is already in
`second-parsers.md` under proxy-versus-origin; multipart adds a second delimiter layer for
the two components to disagree about.

## The envelope is the bypass, not the payload

A filter in front of a multipart consumer is usually tested against payloads. Jabiyev's
work inverts that: **mutate the envelope so the filter cannot parse the request at all,
and observe what it does with what it could not read.** A filter that forwards what it
fails to parse has an accept-set larger than its parser's, which is the relation in
`filters-and-detectors.md` failing in the least visible direction.

Two facts make this cheap for an attacker, and they are the ones to put in a report:

- **Most forms are convertible.** Over 70% of the forms sampled across 100 sites were
  `application/x-www-form-urlencoded`, and over 90% of those were accepted by the server
  when re-sent as `multipart/form-data`. An attacker can therefore *choose* the parser on
  the server side, moving from a format the filter parses to one it may not.
- **Normalization after policy is a bypass by construction.** Where the consumer
  normalizes — header folding, parameter continuation, charset decoding (`RFC 2231`, `RFC
  5987`) — and the filter applied its policy before that normalization, the two are
  looking at different strings by design.

The audit action: for each filter on the path, ask what it does with a request whose
content-type it does not recognize, and whether the answer is "forward" or "reject". Then
ask whether the consumer accepts a content-type the filter does not.

## What to recommend

- **One parser, at one place.** Multipart is the format where every additional
  reimplementation — a WAF rule, a size-checking pre-filter, a logging middleware that
  peeks at the body — is a second parser and therefore a differential. Parse once, at the
  edge, and hand the rest of the system the parsed structure rather than the bytes.
- Reject rather than resynchronize on any framing anomaly, and treat preamble and epilogue
  content as a rejection reason rather than as ignorable.
- Impose every limit named above explicitly, since none of them come from the format.
- For inspection layers, decode to the same representation the application will use, or
  accept that the layer is inspecting a different document and say so in the report.

## Sources

- B. Jabiyev. Security Challenges of Parsing Differentials on the Web. LangSec / IEEE SPW
  2024 (invited slides) — the envelope bypass against a filter that forwards what it
  cannot parse, the content-type upgrade path with its 70%/90% figures, and normalization
  applied after policy.

- RFC 2231; RFC 5987 — the parameter continuation and `filename*` encoding syntax that
  coexists with plain `filename=`, and the differential when both are present.
