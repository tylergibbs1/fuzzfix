# Input Generation Strategies

Generate inputs that real-world attackers, careless callers, and Murphy's Law would produce. Don't just test happy paths with slight variations.

## By Type

### Strings
- Empty string `""`
- Whitespace only: `" "`, `"\t"`, `"\n"`, `"  \n\t  "`
- Very long strings (10K+ chars)
- Unicode: emoji `"😀"`, RTL `"مرحبا"`, zero-width chars `"\u200B"`, combining chars `"é"` vs `"é"`
- Null bytes: `"hello\x00world"`
- Format string attacks: `"%s%s%s"`, `"${7*7}"`, `"{{constructor}}"`
- Injection probes: `"'; DROP TABLE--"`, `"<script>alert(1)</script>"`, `"../../../etc/passwd"`
- Special values: `"null"`, `"undefined"`, `"NaN"`, `"Infinity"`, `"true"`, `"false"`, `"0"`, `"-1"`
- Numeric strings: `"1e308"`, `"0x1F"`, `"0b1010"`, `"-0"`, `"1_000"`
- Dates: `"9999-99-99"`, `"2026-02-29"`, `"0000-00-00"`, `"2026-13-01"`

### Numbers
- Zero: `0`, `-0`
- Boundaries: `Number.MAX_SAFE_INTEGER`, `Number.MIN_SAFE_INTEGER`, `2**53`, `-(2**53)`
- Special: `NaN`, `Infinity`, `-Infinity`
- Floats: `0.1 + 0.2`, `Number.EPSILON`, `1e-308`, `1e308`
- Negative: `-1` when only positive expected
- Non-integer when integer expected: `1.5`, `0.999999`

### Arrays / Lists
- Empty: `[]`
- Single element: `[x]`
- Very large: 10K+ elements
- Nested: `[[[[]]]]`
- Mixed types: `[1, "two", null, undefined, {}, []]`
- Contains holes: `[1, , 3]` (sparse arrays)
- Circular references (if objects)

### Objects / Dicts
- Empty: `{}`
- Missing required fields
- Extra unexpected fields
- Fields with wrong types
- `__proto__` pollution: `{"__proto__": {"isAdmin": true}}`
- `constructor` access: `{"constructor": {"prototype": {}}}`
- Very deep nesting (100+ levels)
- Keys with special chars: `{"": 1, " ": 2, "\n": 3}`

### Null / Undefined / None
- `null` where object expected
- `undefined` where value expected
- `None` in Python
- Optional fields omitted entirely vs explicitly null

### Booleans
- Non-boolean truthy/falsy: `0`, `1`, `""`, `"false"`, `"0"`, `[]`, `{}`
- In languages with type coercion: values that coerce unexpectedly

## By Pattern

### Boundary Values
- Off-by-one: if max is 100, try 99, 100, 101
- Signed/unsigned boundaries: 127/128, 255/256, 32767/32768, 2^31-1/2^31
- Array index boundaries: -1, 0, length-1, length, length+1

### State-Dependent
- Call function twice with same input (idempotency)
- Call with valid input, then invalid, then valid again
- Concurrent calls (if async)

### Combination
- Valid structure, invalid values
- Invalid structure, valid values
- Partially valid (some fields good, some bad)
- Type confusion: pass array where object expected, string where number expected

## When Stuck

If you can't find new failures:

1. **Review results.tsv** — what categories of input haven't been tried?
2. **Read the implementation** — look for assumptions, unchecked casts, missing bounds
3. **Check error paths** — what happens when internal calls fail? Mock or force failures.
4. **Try composition** — combine two inputs that individually pass but together might fail
5. **Fuzz deeper** — if function A calls function B, fuzz B's interface from A's perspective
6. **Increase batch size** — generate 50+ inputs instead of 10-15
7. **Move to next function** — some functions are genuinely robust. That's a win.
