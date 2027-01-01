# Classification and placement

Choose the smallest boundary that can prove the intended behavior. Record the
entry point, the observable outcome, and any dependencies replaced by test
doubles. Use these criteria to classify tests and select when to run them.

| Class | Evidence | Typical boundary | Default placement |
| --- | --- | --- | --- |
| Unit | One cohesive rule or transformation works | In-process code with controlled dependencies | `tests/unit/` |
| Integration | Components or an adapter cooperate across the boundary being tested | A service and its persistence adapter, or an HTTP client and a controlled HTTP endpoint | `tests/integration/` |
| Contract | The project's public interface conforms to its documented contract | Public API, CLI, or message protocol checked against its specification | `tests/contract/` |
| Database | Migrations, queries, transactions, or constraints work on the target engine | A test-owned database with the relevant schema and data | `tests/db/` |
| End-to-end | A complete user journey reaches an observable result | A running application's public UI, API, or CLI through to the outcome | `tests/e2e/` |
| Smoke | A built or installed artifact can perform a critical minimal path | One or more representative checks against the final artifact | `tests/smoke/` |

An integration test may use doubles for collaborators outside its scope. For
example, exercise a real HTTP client against a stub whose requests and
responses follow the provider's published API specification.

For an end-to-end test, run the application and the components needed to prove
the journey. Use the entry point the user actually uses. A browser test that
exercises an isolated component fits the unit or integration boundary. For a
user journey that saves and later displays data, use real persistence and verify
the result after a reload or a separate request. An unrelated email provider
can return a controlled response during that same journey.
Use the [dependency design policy](external-dependencies.md) to keep the
journey self-contained.

Use the database label when the database behavior is the focus. For example,
run the real migration tool on a test database, then exercise the changed
queries and check the affected constraints or data. Integration and end-to-end
tests can also use a database.

A regression test goes in the suite for the behavior it verifies. For example,
a test that prevents an input validation bug from recurring belongs in
`tests/unit/` when it exercises only the validation rule.

## Placement

Use the plural `tests/` directory for suites that live outside production source.
Use the placements in the table when the project has the corresponding suites.
The convention also applies to TypeScript filenames ending in `.test.mts`.
Preserve framework-required placement.

In a workspace, keep package-owned tests under the package root, such as
`packages/web/tests/integration/`. Keep tests whose scope crosses package
boundaries at the workspace level, such as `tests/e2e/`. Use the smallest
suite that provides the evidence and select shared cases once per required
environment. Split jobs when cost, permissions, runner, credentials, artifact
lineage, or failure ownership differ.

Report lint, formatting, type analysis, schema validation, and build validation
separately from behavioral test and coverage results.
