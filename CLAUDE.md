# tibber-express-utils

`tibber-express-utils`, an npm library that decorates an Express router with `jsonGet`, `jsonPost`, `jsonPut`,
`jsonPatch` and `jsonDelete`: handlers return a value, an `HttpResult` or throw an `HttpError`, and the library writes
the JSON response and status. It also has `registerDeprecated` for the `Deprecation` and `Sunset` headers. Published to
the public npm registry. `readme.md` documents the API, releases and tests; read its "Releases & publishing" section
before titling a PR.

**This repository is public.** Internal hostnames, internal service and repository names, ticket ids and internal
process (deploy tooling, chat channels) stay out of code, docs, ADRs, commit messages and PR bodies.

## Layout

| Path | What it is |
|---|---|
| `src/index.ts` | The public API; anything not exported here is internal |
| `src/jsonRouting.ts`, `src/jsonMiddleware.ts` | Decorate the router and turn handler results and errors into responses |
| `src/handlers/` | One file per verb, with its default status when the handler returns nothing (`jsonGet`: 404, `jsonDelete`: 204) |
| `src/errors/` | `HttpError` and its subclasses, exported as `Errors` |
| `src/deprecation.ts` | `registerDeprecated` |
| `test/` | Jest unit tests, importing from `src/` |
| `test/consumer/` | Packs the library and runs it from a scratch project against Express 4 and 5; `expected-exports.json` is the export snapshot |
| `doc/adr/` | Architecture Decision Records, numbered `NNNN-title.md` |

## Commands

```sh
yarn                 # installs, compiles and sets up the husky hooks
yarn test            # compiles, runs jest, then `gts lint`
yarn test:consumer   # the packed-package smoke test
yarn fix             # gts fix and sortier
```

CI (`.circleci/config.yml`) runs `yarn`, `yarn test` and `yarn test:consumer` on every branch, then releases on
`master`.

## Conventions

- **ADR before architecture.** A breaking change to the public API, a change to the supported Express or Node range, or
  a new runtime dependency needs an ADR in `doc/adr/`, committed in the same PR as the code.
- **The squash title decides the release.** Merging to `master` runs semantic-release: `fix:` publishes a patch,
  `feat:` a minor, a `BREAKING CHANGE:` footer in the squash body a major; `chore:`, `docs:` and plain titles publish
  nothing, and neither does a `feat!:` title alone (the `!` is not parsed).
- An export added or removed changes `test/consumer/expected-exports.json` in the same PR.
- `src/` imports only types from `express`, so the compiled code never loads it and one build serves Express 4 and 5.
  Keep it that way: no runtime import of `express`.
