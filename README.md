# Tapestry Python client

> **Retired (December 2026).** This repository is no longer maintained. The
> `tapestry-client` package now lives inside the Tapestry platform repository as
> `packages/tapestry_client`, where it is versioned, tested and released together
> with the platform API it talks to. This copy is kept read-only for reference and
> will not receive fixes; in particular it predates the removal of
> `MailRuleRead.bypass_review`.

What follows is the README as it stood when the package moved.

---

The `tapestry-client` package for the Tapestry ecosystem.

```python
from tapestry_client import TapestryClient

async with TapestryClient(
    base_url="https://tapestry.example.com",
    service_token=registration_seed,
    service_token_file="storage/my-app-service-token.json",
) as client:
    client.start_service_token_maintenance()
    identity = await client.resolve_identity(current_request_delegation_token)
```

Companion apps use `tapestry_shared_kit.client.create_tapestry_client(settings)`;
the shared lifespan starts maintenance and closes the client automatically.

The private file persists renewed service credentials across restarts. Workers of
one installation share the same file; advisory locking serializes their renewal.
Changing the origin or environment seed explicitly starts a new credential chain.
Keep the file on persistent storage, readable only by the app owner. The SDK never
stores delegation tokens, changes `.env`, or replays a write after auth failure.
`service_token_status()` performs a read-only authenticated health probe.

Use `tapestry_client.webhooks.verify_webhook` to verify Tapestry's timestamped HMAC
body, the per-organization subscription secret and the expected producer app UUID.
Business handlers must remain idempotent for legitimate retries.

See Tapestry's `docs/platform/authentication.md` for headers, recovery and rollout,
and private apps' `deploy/AUTHENTICATION.md` for the Stash/Budtender event bridge.

Development: use the locked install and both test layers described in
[test suites](docs/test-suites.md), then run Ruff and mypy. Platform compatibility is
also exercised by Tapestry's `tests/test_tapestry_client` and companion compound tests.
