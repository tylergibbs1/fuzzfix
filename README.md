# fuzz-fix skill

An autonomous fuzz-and-fix agent skill for Claude Code. Generates edge-case inputs for your functions, runs them, catches crashes or unexpected outputs, fixes the code, and adds regression tests. Loops until it can't find new failures.

Good for hardening APIs, parsers, validators, and any function that handles untrusted input.

## Install

```bash
npx skills add tylergibbs1/fuzzfix
```

Or install manually:

```bash
cp -r skills/fuzz-fix ~/.claude/skills/fuzz-fix
```

## Usage

Just run the skill — no config needed:

```
/fuzz-fix
```

The agent explores your project, identifies fuzzing targets, asks what you want to harden, writes a `fuzz.json` config, then loops indefinitely:

1. Picks a function to fuzz
2. Generates 5-15 adversarial edge-case inputs
3. Runs them and catches crashes, type errors, logic errors, and hangs
4. Fixes each failure with minimal, proper error handling
5. Adds a regression test for every edge case found
6. Verifies the full test suite still passes
7. Commits the fix + test, logs everything, moves on
8. Re-fuzzes the same function to check for new issues introduced by the fix
9. After 3 consecutive clean runs, advances to the next function

Leave it running and come back to hardened code with a comprehensive regression test suite.

If you already have a `fuzz.json`, it skips the setup and goes straight to fuzzing.

## Configuration

The agent writes this for you, but here's the format (full field reference in [CONFIG.md](skills/fuzz-fix/CONFIG.md)):

```json
{
  "tag": "harden-api",
  "target_files": ["src/api/**/*.ts"],
  "target_functions": ["parseRequest", "validatePayload"],
  "test_command": "npm test -- --watchAll=false",
  "test_dir": "src/api/__tests__",
  "timeout_seconds": 30,
  "max_inputs_per_batch": 10,
  "fix_style": "defensive"
}
```

More examples in [`skills/fuzz-fix/examples/`](skills/fuzz-fix/examples/):
- [`api-handlers.json`](skills/fuzz-fix/examples/api-handlers.json) — Harden API request/response handling
- [`parser.json`](skills/fuzz-fix/examples/parser.json) — Fuzz a Python parser
- [`validators.json`](skills/fuzz-fix/examples/validators.json) — Harden input validators (permissive style)

## Fix styles

| Style | Behavior | Best For |
|-------|----------|----------|
| `defensive` | Reject bad input with clear errors | Libraries, public APIs |
| `permissive` | Coerce or handle gracefully, return null/defaults | UI code, internal utils |

## Input generation

The agent generates inputs across these categories (details in [STRATEGIES.md](skills/fuzz-fix/STRATEGIES.md)):
- **Strings**: empty, whitespace, unicode, null bytes, injection probes, very long
- **Numbers**: zero, -0, NaN, Infinity, MAX_SAFE_INTEGER, floats
- **Arrays**: empty, huge, nested, mixed types, sparse
- **Objects**: empty, missing fields, extra fields, prototype pollution
- **Nulls**: null, undefined, omitted fields
- **Boundaries**: off-by-one, signed/unsigned limits, index bounds
- **Combinations**: valid structure + invalid values, type confusion

## Output

- **Git history** on the `fuzzfix/<tag>` branch — each fix is a commit with the edge case documented
- **Regression tests** — permanent test cases for every edge case found
- **results.tsv** — full fuzzing log, gitignored (function, input, failure type, fix, status)
- **run.log** — most recent test output, gitignored

## The contract

Every fix must pass the full test suite. Every edge case gets a regression test. No silent error suppression. No behavior changes for valid inputs.
