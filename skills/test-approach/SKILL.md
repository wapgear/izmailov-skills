---
name: test-approach
description: Analyze code and suggest or write tests following Izmailov's testing philosophy. Use when asked to test, add tests, or review test coverage.
allowed-tools: Bash(npm test*), Bash(npx *), Bash(go test *), Bash(pytest *)
---

# Testing Approach

When asked to test code, follow this philosophy:

## Principles

1. **Test behavior, not implementation** — tests should break when behavior changes, not when internals are refactored.
2. **Golden path first** — cover the happy path before edge cases.
3. **One assertion per concept** — each test should verify one logical thing (can have multiple asserts if they're checking the same concept).
4. **Readable test names** — test names should read like documentation: `should reject expired tokens` not `test_token_3`.
5. **No mocks unless necessary** — prefer real dependencies. Mock only external services and non-deterministic things (time, randomness).

## Steps

1. Read the code under test thoroughly.
2. Identify the public API / exported interface — that's what we test.
3. List the behaviors to cover:
   - Golden path (normal usage)
   - Edge cases (empty input, boundaries, nil/null)
   - Error cases (invalid input, failures)
4. Check if a test file already exists — extend it rather than replacing it.
5. Write tests following the project's existing test patterns and framework.

## Rules
- Match the project's existing test framework and style — don't introduce new test libraries.
- Place tests next to the code they test unless the project convention differs.
- No test helpers or abstractions until there are 3+ tests that need them.
- If a test needs complex setup, that's a smell — mention it.
