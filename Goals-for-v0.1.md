Tracking what must work before the official alpha. Grouped by priority.

### Tests
- [ ] Replace the default `ExampleTest` stubs with real coverage
- [ ] Feature test: register -> email verify -> login
- [ ] Feature test: PIREP file -> notify reviewers -> accept/reject
- [ ] Feature test: invite-code generation and single-use redemption
- [ ] Feature tests: `/api/v1/` endpoints under Sanctum auth
- [ ] CI runs the suite on push/PR

### Email path (blocks login - `User implements MustVerifyEmail`)
- [ ] `/setup` wizard captures and validates SMTP config
- [ ] Manually confirm email verification delivers and completes
- [ ] Manually confirm password reset (Fortify) delivers and completes

## Should-have before alpha

- [ ] Custom branded error pages (403, 404, 419, 500)
- [ ] Rate limiting on login and API token endpoints
- [ ] Authorization audit: confirm `/api/v1/` enforces per-airline roles like the web UI (flight review, aircraft add)

## Nice-to-have (can slip past alpha)

- [ ] Backup / upgrade note in docs (migrations are the schema source of truth)
- [ ] Pagination / performance check on flight lists at volume
