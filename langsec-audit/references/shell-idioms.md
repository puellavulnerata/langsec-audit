# Shell parsing idioms

Read this during Step 7 when the target is a shell script, or when a program in another
language builds a shell command. This file differs from the others in one respect worth
stating in the report: in shell, **the shell is the parser**. There is no boundary to
find between a recognizer and a processor, because every expansion re-parses the result of
the previous one. The audit question is therefore usually not "is this parser correct"
but "why is untrusted input being parsed here at all."

`unparsing.md` has the general argument this file is one instance of: why the correct
escape is a property of position in the output grammar, and why escaping anywhere but at
the point of emission is structurally wrong.

Start from the position that a shell script is not a place to recognize untrusted input,
and that the correct structural fix is frequently to move the parsing into a program with
types and call the shell with an argument vector, or not at all.

## Expansion is re-parsing

`$var` unquoted undergoes word splitting on `IFS` and then pathname expansion. So a
variable holding `a b` becomes two arguments, one holding `*` becomes the directory
listing, and one holding an empty string disappears entirely — changing the *arity* of the
command, which is the shell equivalent of an attacker adding a field to your message.

- `"$var"` and `"$@"` are the quoted forms and are almost always what was meant. `$*` and
  unquoted `$@` are not.
- `[ $x = y ]` breaks when `$x` is empty or contains spaces, and can be made to evaluate a
  different expression entirely. `[ "$x" = y ]` or bash's `[[ $x = y ]]`, which does not
  word-split, are the fixes.
- `eval` and unquoted command substitution re-run the whole parse on data. Any `eval` on
  an input-derived string is a top-severity finding; there is no escaping function that
  makes it safe, because the escaping would have to be a full shell parser.
- Arithmetic contexts `$(( ))` and `let` evaluate their contents, and in several shells an
  input-derived variable name inside them is dereferenced and evaluated too.

## Arguments are in-band too

A value that reaches a command as an argument can be read as an option. A filename of
`-rf`, `--exec=`, or `-o` changes what the command does without any shell metacharacter
being involved, so quoting does not help. The fixes are the `--` end-of-options marker
where the command supports it, and prefixing relative paths with `./`.

This is the same class as the injection cases and should be reported alongside them rather
than as a separate curiosity — see the in-band signaling section of `format-design.md`.

## Reading input

- `read` without `-r` treats backslash as an escape, silently altering the data. `IFS=
  read -r line` is the correct form; anything else is a lossy decode.
- A final line with no trailing newline is dropped by `while read`. Formats whose last
  record may be unterminated need `[[ -n $line ]]` after the loop.
- `for f in $(ls)` splits on whitespace, so filenames containing spaces or newlines
  produce phantom entries. Use a glob, or `find … -print0 | while IFS= read -r -d '' f`.
  A newline in a filename is attacker-supplied in any directory an attacker can write to.
- `$(cmd)` strips **all** trailing newlines, so a command whose output is a field value
  cannot represent one ending in a newline, and cannot distinguish empty output from
  output that was one newline.
- Here-documents expand variables unless the delimiter is quoted (`<<'EOF'`), which makes
  an unquoted here-doc containing input-derived data an injection into whatever consumes
  it.

## Output is a format too

- `echo` is not portable and not safe for data: implementations differ on `-n`, `-e`, and
  backslash escapes, so `echo "$x"` mangles some values and swallows others. `printf
  '%s\n' "$x"` is the correct form.
- `printf "$x"` with an input-derived format string is a format-string bug in shell.
  `%b`, and the argument-reuse behaviour when there are more arguments than conversions,
  both make this exploitable beyond garbled output.

## The environment is untrusted input

Environment variables, `PATH`, `IFS`, `CDPATH`, `GLOBIGNORE`, `BASH_ENV`, and `ENV` are all
inputs that arrive before the first line of the script runs. Shellshock is the canonical
case and the right one to reason from: bash parsed function definitions out of environment
variable *values* at startup, so environment metadata was code — an accidental interpreter
in exactly the sense of `weird-machines.md`. Scripts that run with a
partially-attacker-controlled environment (CGI, sudo rules, hooks, CI) should set `PATH`
explicitly and reset `IFS` at the top.

`curl … | sh` deserves its own line: the shell executes each complete command as it
arrives, so a connection truncated mid-download runs a *prefix* of the script. A prefix of
a valid program is a valid program, which is the reason the pattern is dangerous
independent of whether the server is trusted.

## Things that look like safety and are not

- `set -e` does not fire for a command in a condition, a command in a pipeline other than
  the last without `set -o pipefail`, or a function called in a context where its status is
  tested. A script relying on it for rejection is not rejecting.
- Locale changes the behaviour of `sort`, `tr`, `grep`, and bracket ranges like `[a-z]`, so
  the same script accepts different inputs on different machines — a differential between
  deployments rather than between implementations.
- Escaping helpers in other languages that "quote for the shell" are recognizers for a
  language whose grammar varies by shell and by platform. On Windows the quoting rules
  differ per receiving program, so the same helper is wrong in a way that has no fix.

## Grep starting points

```
# unquoted expansions and eval
grep -rnE '\$\{?[A-Za-z_][A-Za-z0-9_]*\}?' --include='*.sh' | grep -v '"'
grep -rnE '\beval\b|`|\$\(\(' --include='*.sh'

# lossy reads and ls-parsing
grep -rnE '\bread\b(?!.*-r)|for .* in \$\(ls|\$\(ls' --include='*.sh'

# echo on data, printf with a variable format
grep -rnE 'echo\s+"?\$|printf\s+"?\$'

# missing end-of-options
grep -rnE '\b(rm|cp|mv|tar|chmod|chown|grep)\b [^|]*\$' --include='*.sh'

# callers in other languages building a shell string
grep -rnE 'system\(|popen\(|os\.system|subprocess.*shell\s*=\s*True|child_process\.exec\(|Runtime\.getRuntime\(\)\.exec'
```
