# Fork notes (nachtschatt3n/nextcloud-mcp-server)

This fork carries a small patch set on top of upstream releases so a household
deployment can run a current release with known defects fixed. Branch `cberg`.

Patches (drop each one once upstream ships the fix):

1. `calendar.py` `_get_calendar_url`: do not `unquote()` the calendar name a
   second time. `list_calendars` already returns the decoded URI segment, so a
   calendar whose URI contains a literal `%` was addressed at a non-existent
   collection and silently returned no events. Upstream issue: cbcoutinho/nextcloud-mcp-server#2023.
   Regression tests in `tests/unit/client/test_calendar.py`.

Release flow: rebase `cberg` onto the new upstream `vX.Y.Z` tag, run the unit
tests, tag `cberg-X.Y.Z-fixN`; the `cberg image` workflow publishes
`ghcr.io/nachtschatt3n/nextcloud-mcp-server:X.Y.Z-fixN`. The weekly schedule
rebuilds the newest `cberg-*` tag under a `-b<date>` tag.
