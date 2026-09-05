# Perl parsing idioms

Read this during Step 7 when the target is Perl. The failures are in-band signaling inside
ordinary-looking arguments, context-dependent coercion that makes comparisons mean
different things in different lines, regex features that evaluate code, and `unpack`
templates that encode layout assumptions the way struct casts do in C.

## Two-argument `open` is in-band signaling

`open(my $fh, $file)` parses `$file` as a *mode plus a target*, so a filename of
`">/etc/passwd"` truncates, `">>log"` appends, and `"rm -rf / |"` runs a command. The
filename field carries control. Any two-argument `open` on an input-derived path is a
finding whether or not the current callers look safe, because the recognizer for filenames
is the open call itself and its language includes shell pipelines.

The three-argument form `open(my $fh, '<', $file)` separates mode from target and is the
structural fix. It still does not stop a leading `-` or a path traversal, so it is a
necessary and not a sufficient repair.

The same shape appears in `system` and backticks: `system("cmd $arg")` builds a shell
command, `system('cmd', $arg)` does not — except that a single-element list containing
shell metacharacters is still handed to the shell. Prefer the multi-argument list form and
say so explicitly in the report, and see the in-band signaling section of
`format-design.md` for why these are all one finding.

## Taint mode, and how it gets laundered

`-T` is one of the few language-level features that models the recognizer boundary
directly: data from outside the program is tainted, and tainted data cannot reach `open`,
`system`, `exec`, backticks, or `eval`. Untainting happens in exactly one way — extracting
a substring through a regex capture.

That makes the untainting regex the recognizer, and it inherits every property of one. A
capture of `(.*)` with `/s` launders the taint of anything at all, and `($clean) = $dirty
=~ /^(.+)$/` is the same thing with an anchor that does not mean what it looks like (see
below). When auditing a taint-mode program, find every untainting capture and treat each
as a grammar; a program with taint mode on and three permissive untainting regexes has a
recognizer boundary in name only. When taint mode is off, say so — the absence is a
structural finding for a program that shells out.

### Two documented holes in taint, which the regex audit does not cover

Taint mode is the reason the previous section matters, and it has two exemptions that
`perlsec` states outright. Both were checked against Perl 5.40's own documentation rather
than taken from a secondary account, because both change what an audit can conclude.

- **Arguments to `print` and `syswrite` are not checked for taintedness.** Tainted data
  reaches output with no untainting step and no diagnostic. This is why taint mode never
  addressed XSS: the sink that matters for output is exempt by design.
- **Hash keys are never tainted.** Any value used as a hash key and read back out has been
  laundered — `$h{$tainted} = 1; my ($k) = keys %h;` — with no regex, no capture, and
  nothing for the audit above to find.

So the regex audit is **necessary and not sufficient**. A codebase can be free of
laundering regexes and still move tainted data to a sink through either route. Grep for
tainted values used as hash keys, and treat `print` and `syswrite` as unprotected sinks
regardless of what taint mode reports. `unparsing.md` has the general argument about
output-side sinks.

## Regular expressions

- `$` matches at the end of the string **or before a final newline**; `\z` is absolute end
  and `\Z` is the newline-tolerant form. So `/^\w+$/` accepts `"admin\n"`, and a validated
  identifier can carry a newline into a line-oriented protocol downstream. This is a
  differential generator, and it is the same bug Python has.
- The `/e` modifier evaluates the replacement as Perl code, and `/ee` evaluates the result
  of that. A substitution with `/e` anywhere near input-derived data is a code-execution
  finding, not a style note.
- A pattern interpolated from a variable is compiled from input. `qr//` on user data, or
  `/$pat/` where `$pat` came from outside, gives the attacker a regex engine — pattern
  syntax errors become exceptions, `(?{ })` becomes code execution where `use re 'eval'`
  is in effect, and catastrophic backtracking is available for free.
- `\d` and `\w` match Unicode digits and word characters by default on decoded strings, so
  `\d+` accepts numerals that `int()` and the database will disagree about. Use `/a` for
  ASCII semantics on protocol fields.

## `unpack` and `pack` are the struct cast

`unpack` is where Perl parses binary, and the template is the grammar:

- `A` strips trailing spaces and NULs, `a` keeps everything, `Z` is NUL-terminated. Three
  different languages, one letter apart.
- `n`/`N` are big-endian 16/32-bit, `v`/`V` little-endian; `s`/`S`/`l`/`L` are **native**
  size and byte order, so a template using them describes a different format on a
  different build. Any native-size code in a wire-format template is a portability bug
  that presents as a parsing bug.
- `x`/`X`/`@` skip, back up, and seek to an absolute offset within the buffer. An `@` with
  an input-derived offset is the Perl spelling of a pointer computed from the input.
- A template consuming more than the buffer holds yields undef or a short list rather than
  an error, so a missing check of the returned list's length is a silent partial parse.
  `unpack` does not tell you whether the whole input was consumed unless the template ends
  in a check you wrote.

## Context and coercion

- `==` compares numerically and `eq` compares as strings; `"abc" == 0` is true, and
  `"10" == "1e1"` is true while `"10" eq "1e1"` is false. A comparison chosen wrongly on
  the input path silently accepts a much larger set of values.
- Numeric conversion of a leading-numeric string succeeds with a warning, so `"12; DROP"`
  used numerically is 12 and used as a string is the whole thing. Which one happens
  depends on the operator at each site, which is the definition of a validator that is not
  a recognizer.
- List versus scalar context changes what a function returns; a subroutine returning a
  list, assigned to a scalar, yields a count or the last element depending on the
  construct. Parsers that return `(ok, value)` and are called in scalar context are a
  recurring source of a truthy "value" that is really a count.
- `split /,/, $s` drops trailing empty fields unless a negative limit is passed, so a
  field-count check disagrees with the wire format for inputs ending in empty fields.
  `split` with a single-space string literal is a special case that also strips leading
  whitespace.

## Deserialization and encoding

- `Storable::thaw` and `retrieve` on untrusted data reconstruct blessed references and
  invoke hooks; treat as equivalent to Python's `pickle` — no HMAC makes it safe, because
  the authentication only moves the trust question.
- `YAML::Load` and `YAML::XS::Load` construct arbitrary objects; `YAML::XS` gates this
  behind `$YAML::XS::LoadBlessed`, so check the version and the flag rather than the
  module name.
- `Data::Dumper` output round-tripped through `eval` is a code-execution path wearing a
  serialization costume.
- The `Encode` layer matters: `decode('UTF-8', $bytes)` is strict, `decode('utf8', ...)`
  is lax and accepts surrogates and overlongs. Validation on a laxly decoded string is
  validation of a string no strict peer will agree with. `use open ':encoding(UTF-8)'` and
  explicit layers on every handle, or the boundary is wherever Perl guessed.

## The recognizer boundary in Perl

There is no type system to lean on, so the boundary has to be a convention enforced by
structure: one module that consumes bytes and returns a blessed object with accessors, no
other constructor, and no method returning the original string. `Params::Validate`,
`Type::Tiny`, or `Moo`/`Moose` with type constraints in the attribute definitions give the
check a place to live where it can be seen. A hash reference passed around after a
`validate_input` function returned true is the no-validated-type finding.

## Grep starting points

```
# in-band signaling in open and process spawning
grep -rnE 'open\s*\(\s*[^,]+,\s*[^,)]+\)' | grep -v "'<'\|'>'\|'>>'"
grep -rnE 'system\s*\(\s*"|`[^`]*\$|exec\s*\(\s*"|qx[({/]'

# taint mode present, and where it is laundered
grep -rn '^#!.*perl.*-T\|use taint'
grep -rnE '=~\s*[/(]\^?\(\.[*+]\)'

# code-evaluating substitutions and interpolated patterns
grep -rnE 's/.*/.*/[a-z]*e|qr/\$|=~\s*/\$'

# newline-tolerant anchors
grep -rnE '\^.*\$/' 

# binary templates using native sizes or absolute offsets
grep -rnE 'unpack\s*\(?\s*["'"'"'][^"'"'"']*[sSlLqQ@]'

# unsafe deserialization
grep -rnE 'Storable|thaw\(|retrieve\(|YAML::(XS::)?Load|Dumper'
```

## Sources

- `perldoc perlsec` (Perl 5.40) — arguments to `print` and `syswrite` not checked for
  taintedness, and hash keys never tainted. Verified against the documentation for a named
  release rather than a secondary summary.
