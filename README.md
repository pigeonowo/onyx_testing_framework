# onyx_test

A decorator-driven test framework for the Onyx programming language.

## Quick Start

```onyx
package main

#load "../module" // or `#load "./lib/packages"` when installed via `onyx pkg`

use test

@test.it.{"addition works"}
(t: &test.T) {
    t->expect_eq(2 + 2, 4)
}

main :: () {
    test.run()
}
```

Run it:

```bash
onyx run tests/example_test.onyx
```

## CLI Flags

Pass runner flags after `--`:

```bash
onyx run tests/framework_test.onyx -- --filter "slice"
onyx run tests/framework_test.onyx -- --tag core --verbose
onyx run tests/framework_test.onyx -- --leak-check --fail-fast
onyx run tests/framework_test.onyx -- --format tap
onyx run tests/framework_test.onyx -- --format json
```

## Decorators

- `@test.it.{"name"}` (or `@test.it` / `@test.Case.{"name"}`) — mark a test procedure
- `@test.skip.{"reason"}` — skip a test
- `@test.only` — run only `@test.only` tests
- `@test.tag.{"label"}` — attach a filterable label
- `@test.expect_fail.{"reason"}` — pass only if the test fails
- `@test.before_all`, `@test.after_all`, `@test.before_each`, `@test.after_each` — package-scoped lifecycle hooks

## Assertions

- `t->expect_true(cond)` / `t->expect_false(cond)`
- `t->expect_eq(actual, expected)` / `t->expect_ne(actual, unexpected)`
- `t->expect_approx(actual, expected, epsilon := 1e-6)`
- `t->expect_slice_eq(actual, expected)`
- `t->expect_contains(haystack, needle)`
- `t->expect_some(opt)` / `t->expect_none(opt)`
- `t->expect_ok(res)` / `t->expect_err(res)`
- `t->fail(msg)`
- `t->run(name, (t) => { ... })` / `t->run_with(name, data, (t, data) => { ... })` — subtests
