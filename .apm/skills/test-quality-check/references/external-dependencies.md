# Dependencies in self-contained tests

Write automated tests that run without contacting deployed services. Use
dependencies that the test environment can start, configure, and reset.
Choose which behavior the test needs to observe before selecting a
replacement for a dependency.

## Choose the dependency by what the test proves

1. Run the actual implementation inside the test environment when its
   behavior is in scope and it can be started there. For SQL behavior,
   start the target DB engine, apply migrations, and use isolated test
   data. For a journey that spans two services your team owns, use a
   fixed build of the other service in the same test environment.
2. Use an emulator when the dependency's behavior is in scope and a
   suitable emulator implements the relevant operations and state changes.
   Check those capabilities for the specific scenario.
3. Use a stub when the test needs a controlled response from the dependency.
   Use the provider's official specification or API documentation as the
   contract for documented behavior. Reuse a suitable stub or implement
   only the request matching and responses the scenario needs. This is
   the usual route when the provider cannot be run in the test environment.
   Investigate observed discrepancies or ambiguity that affects an
   expected result. Reconsider a stub that starts to duplicate the service.

Use the published documentation when writing the fixture. Commit the relevant
requests and responses as fixtures and reference the applicable specification
section when it helps maintain them. Test the application's behavior against
the fixtures. Keep live documentation fetching, prose or DOM parsing, and
comparisons against changing documentation out of the test.

For a separately maintained API, keep its business rules with the provider's
tests. Cover the consumer's requests and its handling of the responses it
relies on. A consumer stub should return the responses needed for those cases
and leave the provider's business decisions to the provider implementation.

Provider-side tests belong in the provider repository. Changes or pull
requests to that repository require separate authorization.

## Connect the test to its dependencies

Configure the client that makes the request with the endpoint provided by
the test. Use browser-level interception for requests made by the browser,
and configure the application server's client for requests made by that
server. Require the test endpoint at startup and fail unexpected requests
so the suite reports a missing fixture or an incorrect request.

## Examples

| Test | Dependency choice |
| --- | --- |
| Save a generated note and confirm it remains after a page reload | Run the application and a test-owned DB. Stub the LLM response so the test can assert the saved result. |
| Check how the UI reports a failed attachment upload | Return the expected failure from a stub at the application's storage boundary. |
| Confirm a checkout journey creates a billing record in another service | Start a fixed build of the billing service in the test environment and verify the resulting record. |
