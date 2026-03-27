# fuzz.json Reference

## Required Fields

| Field | Description |
|-------|-------------|
| `tag` | Run name for branch `fuzzfix/<tag>` |
| `target_files` | Files containing functions to fuzz (glob patterns OK) |
| `test_command` | Must pass after every fix. This is the safety gate. |
| `test_dir` | Where to write generated regression tests |

## Optional Fields

| Field | Default | Description |
|-------|---------|-------------|
| `target_functions` | all exported | Specific function names to fuzz (if omitted, fuzz all exports) |
| `exclude_functions` | `[]` | Function names to skip |
| `timeout_seconds` | `30` | Max seconds per fuzz test run |
| `max_inputs_per_batch` | `15` | How many edge-case inputs to generate per iteration |
| `consecutive_clean_to_advance` | `3` | Clean runs before moving to next function |
| `failure_types` | all | Which failure types to look for: `crash`, `type_error`, `logic_error`, `hang` |
| `fix_style` | `"defensive"` | `"defensive"` (validate + reject) or `"permissive"` (coerce + handle) |

## Fix Styles

**defensive** (default): Invalid inputs are rejected with clear error messages.
Functions throw/return errors for bad input. Best for libraries and public APIs.

```js
// defensive fix
function parseDate(input) {
  if (typeof input !== 'string') throw new TypeError(`Expected string, got ${typeof input}`);
  if (!input) throw new RangeError('Date string cannot be empty');
  // ...
}
```

**permissive**: Invalid inputs are coerced or handled gracefully. Functions try
to do something reasonable. Best for UI code and internal utilities.

```js
// permissive fix
function parseDate(input) {
  if (!input || typeof input !== 'string') return null;
  // ...
}
```

## Example

```json
{
  "tag": "harden-api",
  "target_files": ["src/api/**/*.ts"],
  "target_functions": ["parseRequest", "validatePayload", "formatResponse"],
  "test_command": "npm test -- --watchAll=false",
  "test_dir": "src/api/__tests__",
  "timeout_seconds": 30,
  "max_inputs_per_batch": 10,
  "fix_style": "defensive"
}
```

## Writing Good Configs

- **Scope target_files to input-handling code** — parsers, validators, API handlers,
  serializers. Internal pure functions with typed inputs are lower priority.
- **Set target_functions for focused runs** — if you know which functions handle
  untrusted input, list them explicitly.
- **Choose fix_style based on audience** — `defensive` for libraries/APIs (fail fast),
  `permissive` for UI/internal code (fail gracefully).
- **Keep timeout short** — fuzzing runs should be fast. 30s is enough for most functions.
  Increase only for functions that do I/O or heavy computation.
