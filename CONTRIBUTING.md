# Contributing

Thank you for helping to improve the Open Authorship Initiative.

## Before you start

- Use synthetic records in public issues and pull requests. Real certificates can identify a person through a manuscript title, timestamps or checklist notes.
- Report security problems privately. See [SECURITY.md](SECURITY.md).

## Propose a change to the format

Open an issue in [provenance-spec](https://github.com/openauthorship/provenance-spec/issues). Include:

1. The use case.
2. A synthetic example.
3. The expected result for existing readers. Say whether the change breaks them.

The maintainers review compatibility and privacy. We explain each decision in the issue. Accepted changes ship in versioned releases.

## Change a verifier

1. Open an issue first for anything larger than a small fix.
2. Add or update a test that fails without your change.
3. Run the repository tests. Instructions are in its README.
4. Keep the Node.js and Python verifiers in agreement. Run the conformance cases in `provenance-spec/conformance` when you change a result.

## Licensing

By contributing, you agree that your contribution is licensed under the license of that repository: CC BY 4.0 for the specification, schemas and examples, Apache-2.0 for the verifiers and the check scripts in the specification repository.

## Conduct

All participants follow the [code of conduct](CODE_OF_CONDUCT.md).
