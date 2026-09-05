# ZIP

Read this during Step 2 for ZIP archives and everything built on them — JAR, APK, IPA,
OOXML (`.docx`, `.xlsx`, `.pptx`), ODF, EPUB, and most plugin and package formats. ZIP is
the best available teaching case for parser differentials, because the format contains
**two descriptions of its own contents** and does not say which one is authoritative.

## Two directories, one archive

Every entry is described twice: by a local file header immediately preceding its data, and
by an entry in the central directory at the end of the file. The two can disagree about
the name, the compressed and uncompressed sizes, the compression method, the CRC, and the
flags. Nothing in the format resolves the conflict.

Implementations choose. Streaming extractors read forward and trust local headers, because
they have not reached the end yet. Random-access extractors read the central directory
first and trust it. Both are reasonable, and a system containing one of each — a verifier
and an installer, a scanner and an unpacker, an indexer and a reader — can be given an
archive where each sees a different set of files.

That is the mechanism behind the Android Master Key family, already noted as a trust-chain
case in `second-parsers.md`. The audit action is concrete: **enumerate every component
that opens the archive, determine which directory each trusts, and report a mismatch as a
finding even without a proof-of-concept.** The safe implementation cross-checks the two
and rejects on any disagreement rather than picking a winner.

## Finding the end is itself ambiguous

The central directory is located through the End of Central Directory record, which is
found by scanning backwards for its signature. The EOCD carries a variable-length comment,
so arbitrary bytes may follow it, and the signature can occur inside file data or inside
that comment. A second EOCD can be planted so that scanners with different backward-search
strategies find different central directories.

Offsets in the central directory are relative to the start of the archive, and the format
tolerates arbitrary data *before* the first local header — which is how self-extracting
executables and APK/JAR polyglots work. So "where does this archive begin" and "where does
it end" are both parser-dependent, and the question "is this file a ZIP" has no single
answer. Where content-type or magic-byte checks gate an upload, that is the gap.

## Fields that mean something else

- **Zip64.** A 32-bit size or offset field set to `0xFFFFFFFF` is a sentinel meaning the
  real value lives in a Zip64 extra field. A parser without Zip64 support reads the
  sentinel as a literal four-gigabyte size. Support is optional and unevenly implemented.
- **Data descriptors.** General-purpose bit 3 says the sizes and CRC follow the compressed
  data rather than preceding it, leaving zeros in the local header. A reader then cannot
  know where the entry ends without decompressing or searching for the next signature —
  another place for two readers to disagree.
- **Extra fields** are a tag-length-value area with vendor-specific IDs, parsed by some
  readers and skipped by others, carrying Unix modes, timestamps, and Zip64 data.
- **Filename encoding.** General-purpose bit 11 declares UTF-8; without it the nominal
  encoding is CP437, and in practice writers emit UTF-8 regardless. Two readers decode the
  same bytes to different names, which matters when one of them is checking a name against
  a policy.

## Paths, links, and modes

The entry name is an attacker-controlled string that most extractors turn into a
filesystem path:

- **Zip slip**: `..` segments and absolute paths. Resolve the joined path and check
  containment with a normalized prefix comparison *before* opening the output file, not
  after writing it.
- **Backslashes** are separators on Windows and ordinary characters elsewhere, so one
  extractor's flat filename is another's traversal.
- **Symlinks.** Unix mode bits in the external attributes can mark an entry as a symbolic
  link whose target is its content. Extract entry A as a symlink to `/etc`, then entry B
  as `A/passwd`, and the write escapes the destination without any `..` appearing in a
  name. Refuse symlink entries unless the format genuinely needs them.
- **Modes** including setuid and setgid can be carried in the external attributes and
  applied by extractors that honour them.
- **Duplicate entry names** are permitted. Which one lands on disk depends on extraction
  order, and a verifier examining the first while extraction yields the second is the same
  differential as everywhere else in this file.

## Resource bounds

- The compression ratio is unbounded — deflate reaches roughly 1000:1, and nesting
  archives multiplies it. The declared uncompressed size in the header is
  attacker-supplied and need not match what actually comes out, so checking it before
  extracting is not a bound. **Bound the bytes written**, during extraction, and abort.
- Bound entry count as well; a directory of millions of empty entries costs nothing to
  send.
- Compression methods beyond stored and deflate — bzip2, LZMA, XZ, Zstandard, and the
  legacy implode and reduce methods — are supported unevenly. A scanner that cannot
  decompress a method it does not implement, sitting in front of an extractor that can, is
  a filter with a documented bypass.
- Encrypted entries are opaque to inspection and transparent to a recipient with the
  password, which is the same shape.

## Signed archives

JAR and APK signing sign a manifest that lists a digest per entry. Entries absent from the
manifest are not covered but are still present and still extractable, and entries whose
digests match can be accompanied by others that nobody signed. Combined with the two
directories and duplicate names, this is why the family of bugs kept recurring under
different names.

The rule from `differentials.md` applies in its strongest form here: verification and use
must operate on the same bytes, chosen once. In practice that means the verifier should
hand the consumer the entry it validated, rather than both independently asking the
archive for "the entry named X."

## What to recommend

- One extraction path in the whole system, with every other component consuming its
  output.
- Cross-check local headers against the central directory and reject on disagreement.
- Reject absolute paths, `..` segments, backslashes, symlink entries, and duplicate names
  outright — that is a definable subset of ZIP, which is the recommendation
  `format-design.md` calls recognizing a subset you define.
- Bound entry count, per-entry output, total output, and nesting depth during extraction.
- Generate destination names rather than deriving them from entry names where the archive
  is untrusted content rather than a package with meaningful structure.