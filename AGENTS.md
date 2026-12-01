# ExZcal

Elixir client for [zcal](https://zcal.co) scheduling.

zcal has **no public REST API** (webhooks only), so there is nothing here to
authenticate and no HTTP client to configure. This library verifies and parses
the webhooks zcal sends, and builds booking URLs that behave correctly when
embedded.

Everything is a pure function over data you already have. **No runtime
dependencies.** README has the payload shapes and URL helpers.


## Conventions

- HTTP with `Req`, JSON with `Jason`. Return `{:ok, value}` or `{:error, reason}`.
- Tests must not hit the network: use `Req.Test` or `Mimic` stubs already in the suite.
- Do not add dependencies unless asked. Keep the public API stable.
- Run `mix test` and `mix format --check-formatted` before committing.

