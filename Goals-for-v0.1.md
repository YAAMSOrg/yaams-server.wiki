# Alpha Release 0.1 - Readiness Checklist

Tracking what must work before the official alpha. Grouped by priority.

## Tracked feature issues

### Application logging (do first - others depend on it)
- [ ] Add `spatie/laravel-activitylog` (preferred over a hand-rolled trait)
- [ ] Auto-log Eloquent model changes (create/update/delete)
- [ ] Log user actions (login, PIREP file/accept/reject, invite redeem)
- [ ] Add a `LOG_LEVEL` setting wired into `Setting::defaults()`, `/setup`, and admin settings
- [ ] Admin-only view to browse the activity log

### Aircraft lifecycle (create / edit / deactivate)
- [ ] Add an `active` boolean column + query scope (NOT SoftDeletes - old flights must still resolve the aircraft)
- [ ] "Deactivate" action on the edit view, separate from a normal save
- [ ] Exclude inactive aircraft from the "pick aircraft" dropdown when filing a PIREP
- [ ] Keep inactive aircraft visible/resolvable in historical flight rows
- [ ] Log every activate/deactivate action

### Aircraft screenshot storage
- [ ] Choose storage disk (private vs public)
- [ ] Server-side validation: `image`, dimensions, max file size
- [ ] Re-encode on upload to strip EXIF / embedded payloads
- [ ] Make limits (max resolution / size) settings-driven per the `Setting::` pattern
- [ ] Display the screenshot in the aircraft detail/edit views

### New flight fields
- [ ] Migration for: landing rate (fpm), burned vs planned fuel, pilot CID (VATSIM/IVAO)
- [ ] Optional fields: IATA delay codes, cost index
- [ ] All new columns nullable so existing/seeded flights don't break
- [ ] Validation on file (web + API)
- [ ] Surface fields in the flight form, detail view, and `FlightResource`

## Must-have before alpha (not yet tracked)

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

### Queue behavior
- [ ] Decide: real queue worker in production vs keep `sync`
- [ ] Ensure a slow/failing SMTP cannot hang PIREP filing (mail must not block the request)
- [ ] Document the chosen queue setup for production

### Account deletion (danger zone)
- [ ] Replace the disabled placeholder with a working flow
- [ ] Decide semantics: anonymize/deactivate vs hard-delete (flights reference the pilot)
- [ ] Log the action

## Should-have before alpha

- [ ] Custom branded error pages (403, 404, 419, 500)
- [ ] Rate limiting on login and API token endpoints
- [ ] Authorization audit: confirm `/api/v1/` enforces per-airline roles like the web UI (flight review, aircraft add)

## Nice-to-have (can slip past alpha)

- [ ] Backup / upgrade note in docs (migrations are the schema source of truth)
- [ ] Pagination / performance check on flight lists at volume
