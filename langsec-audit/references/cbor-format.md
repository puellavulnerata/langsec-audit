# CBOR

Read this during Step 2 when CBOR, COSE, CWT, or a CBOR-based protocol crosses a trust
boundary. CBOR is a binary self-describing format with a JSON-like data model plus tags,
and much of `json-format.md` applies to its data model. Its own problems are the ones a
binary encoding adds: several valid encodings of the same value, a length header that
precedes the data it describes, and a map key space richer than most languages'
dictionaries.

## Well-formed is not valid

RFC 8949 draws a line the audit should reuse. **Well-formedness** is syntactic: the bytes
decode to a data item. **Validity** adds constraints such as text strings being valid
UTF-8 and maps not containing duplicate keys. A decoder that checks only well-formedness
accepts documents the specification calls invalid, and most decoders do exactly that by
default.

So the first question is not "does it parse" but which of the two levels the decoder
enforces, and the finding is usually that nobody chose.

## Several encodings of the same value

- **Non-minimal integer arguments.** A value that fits in the five-bit additional
  information field can instead be written in a following one-, two-, four-, or eight-byte
  argument. Encoders that do this are legal; strict decoders reject it. This is the same
  class as BER's non-minimal lengths, and it has the same consequence for anything
  comparing or hashing encoded bytes.
- **Indefinite-length strings, arrays, and maps**, terminated by a break byte, with byte
  and text strings splittable into arbitrary chunks. A chunked text string defeats
  substring inspection by anything scanning the encoded form, and decoders differ on
  whether they reassemble or reject. Again: BER constructed strings, in a newer format.
- **Half-precision floats** exist and are unimplemented by a fair number of decoders.
  `-0.0`, `0.0`, and NaN payloads all round-trip differently between implementations, and
  as map keys they may or may not collide.

## Two canonicalization rules, which is worse than none

CBOR defines deterministic encoding — shortest-form arguments, definite lengths, and a
defined map key ordering — but the ordering rule **changed**. The canonical form in the
original RFC 7049 sorted keys by length first and then bytewise; RFC 8949's core
deterministic encoding sorts bytewise over the encoded keys. Both exist in deployed code.

The consequence for signing is sharper than JSON's, because the existence of a documented
canonical form invites people to rely on it: a signer using one rule and a verifier using
the other produce different bytes for the same map. Where COSE is in use, the profile must
name which deterministic encoding applies, and the safe implementation still verifies over
the received octets rather than a re-encoding. See `second-parsers.md`.

## Map keys are the CBOR-specific hazard

Unlike JSON, CBOR map keys can be any data item: integers, byte strings, floats, arrays,
even maps. Two things follow.

**Duplicates.** A map with duplicate keys is invalid, and decoder behaviour varies between
rejecting, first-wins, and last-wins. RFC 8949 calls this out in its own security
considerations. Any two components resolving it differently is a differential in the
authorization path.

**Collision on conversion.** Decoding into a native dictionary can merge keys the format
considers distinct. In Python, `1` and `True` hash equal, so a two-entry CBOR map becomes
a one-entry dict; `1` and `1.0` collapse similarly in several languages. The decode
succeeds, no error is raised, and a field disappears. Check what native type the decoder
targets, and prefer a decoder that surfaces the key type or rejects heterogeneous keys.

## Length headers precede the data

A definite-length array or map header declares its element count, and a byte string header
declares its length, before any of that data has been seen. A decoder that preallocates
from the header turns a nine-byte input into an allocation of up to 2⁶⁴ elements. This is
the single most common CBOR denial-of-service and it is the `with_capacity`/`size_hint`
finding from `rust-idioms.md` in its purest form: **bound the declared length against the
remaining input before committing the resource**, and treat any decoder that cannot be
configured to do so as unsuitable for untrusted input.

Nesting depth is likewise unbounded in the grammar; the limit is whatever the decoder was
configured with, or the stack.

## Tags

Major type 6 attaches a semantic tag to the following item. The audit questions:

- **Unknown tags**: ignored or rejected? Ignoring means the item is processed with its
  semantics stripped — a tagged date-time becomes a bare integer — while a peer that
  honours the tag reads something else.
- **Bignum tags (2 and 3)** decode to arbitrary-precision integers, which lands in
  whatever integer type the host offers. That is the Bignum-to-Fixnum wrong-type finding
  from Step 3, and CBOR reaches it without any malformed input.
- **Tag 24** embeds a CBOR data item inside a byte string, so there is a second parser
  inside the first, with its own depth and its own limits.
- Some libraries **construct host types from tags**, which is the YAML tag problem and the
  `pickle` problem again. If tag handlers can be registered and any of them instantiates a
  class, that registry is the accept-set and belongs in the report.

## What to recommend

- Choose and state the enforcement level: well-formed only, or valid. Then configure the
  decoder to match.
- Reject non-minimal arguments and indefinite lengths on ingress unless the protocol
  requires them; that is a strict subset with a clean definition.
- Set explicit limits on depth, total size, collection element counts, and string length,
  and confirm the decoder checks the declared length against remaining input rather than
  allocating first.
- Write the grammar down in **CDDL** (RFC 8610) and validate against it. CBOR is one of
  the few formats with a standard schema language, and using it is the direct form of the
  "write the grammar down" recommendation in `grammar-classification.md`.
- Restrict the tag set to an allowlist, and pin the deterministic-encoding profile
  anywhere bytes are signed or compared.

## Sources

- RFC 8949 — the well-formedness/validity distinction this file reuses, the current
  deterministic encoding, and the duplicate-key security consideration.
- RFC 7049 — the superseded canonical ordering, length first and then bytewise, which is
  the half of the pair that makes signing ambiguous.
- RFC 8610 — CDDL, the schema language the closing recommendation names.
