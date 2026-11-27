# Architecture

## Purpose

`github.com/Trysac/u281-tf-drift-check` is a small, dependency-free Go library: Detect Terraform drift from the resource_drift section of plan JSON: attribute paths that changed outside Terraform, deletions, ignore rules, values never printed

## Shape

```text
caller code --> package tfdriftcheck (repository root)
                    |
                    +-- pure functions, no I/O, no global mutable state
                    +-- internal/ (optional private helpers)
```

- **Public API**: every exported identifier of the root package. Unexported identifiers and
  `internal/` packages may change without a major version.
- **Errors**: domain errors are `*Error` values with a stable `Code` (`invalid_json`,
  `input_too_large`, `too_deep`, `unsupported_format`, `invalid_rule`) and a message; callers
  branch with `errors.As` and the code. The library never panics on input, prints or exits.
- **Side effects**: none. If a feature needs I/O, accept an interface (`io.Reader` or a small
  custom one) instead of opening resources, and record the choice in an ADR.

## Quality contract

`scripts/check` is the single definition of the gates; `fabrica.json` tells the factory and CI
how to run it. See [TESTING.md](TESTING.md).

## Decisions

Architecture decisions are recorded in [decisions/](decisions/) as numbered ADRs.
