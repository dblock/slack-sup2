### Changelog

* 2026/12/09: Respond to unsupported HTTP methods with a quiet 405 and stop reporting Grape 4xx client errors (`405`, `Not Found`, parameter validation) to New Relic - [@dblock](https://github.com/dblock), [@Claude](https://claude.com/claude-code).
* 2026/11/20: Update rack to 3.2.9 - [@dblock](https://github.com/dblock), [#161](https://github.com/dblock/slack-sup2/pull/161).
* 2026/11/20: Upgrade Ruby to 4.0.10 and update dependencies to their latest minor versions, leaving Stripe dependencies unchanged - [@dblock](https://github.com/dblock), [#160](https://github.com/dblock/slack-sup2/pull/160).
* 2026/10/25: Upgrade slack-ruby-bot-server to 2.3.0 and rack-server-pages to 0.3.0, version local website assets, and centrally configure revalidating HTML and generated CSS caching while preserving subscription, credit-card, and Google Calendar flows - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent), [#150](https://github.com/dblock/slack-sup2/pull/150).
* 2026/10/25: Redesign the S'Up website with a focused high-contrast purple hero, original Slack demonstrations, a triads explanation, participation reporting, clearer visual hierarchy, responsive layouts, subtle ribbon artwork, and expandable help while preserving Slack installation, statistics, subscription, credit-card, and Google Calendar flows - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent), [#150](https://github.com/dblock/slack-sup2/pull/150).
* 2026/10/25: Keep introductions, next-round times, follow-ups, and reminders at the configured local time across daylight-saving changes, with deterministic scheduling regression tests - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/10/23: Upgrade Ruby to 4.0.9 and refresh dependencies, leaving Stripe dependencies unchanged - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/08/30: Optimize the unique connections (pairs) aggregation used by `/api/stats` to avoid a slow, correlated `$lookup` subquery, speeding it up by more than 10x - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/08/30: Include legacy sup.playplay.io stats (from an earlier version of this app) in the S'Ups facilitated count shown in the tagline - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/08/30: Remove the active teams count from the "Add to Slack" tagline, keeping S'Ups facilitated and unique connections made - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/08/30: Add a live stats tagline near the "Add to Slack" button (active teams, S'Ups facilitated, unique connections made), fetched from `/api/stats` - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/08/29: Improve SEO for public marketing pages with sitemap and metadata updates - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/06/27: Bumped concurrent-ruby to 1.3.7, faraday to 2.14.3, nokogiri to 1.19.4 - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/05/03: Throttle past due subscription notifications to at most once every 72 hours - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/04/20: Raise a descriptive error when Slack OAuth returns `ok: false`, or when an Enterprise Grid install is attempted - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/04/19: Added `check_stripe_subscribers!` cron to reconcile Stripe subscriptions with teams - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/03/29: Added `stats [yearly|monthly|quarterly]` to show S'Up stats broken down by time period, with gaps shown for periods with no S'Ups - [@dblock](https://github.com/dblock).
* 2026/03/29: Limited `stats monthly` to the last year and `stats quarterly` to the last 3 years - [@dblock](https://github.com/dblock).
* 2026/03/12: Added `suggest [@mentions] [topic]` to suggest on-demand S'Ups - [@dblock](https://github.com/dblock).
* 2026/03/12: Ignore prior S'Up pairings for recency when groups reported they hadn't met - [@dblock](https://github.com/dblock).
* 2026/03/12: Made auto-closing old S'Up DMs enabled by default for new channels - [@dblock](https://github.com/dblock).
* 2026/03/12: Capped auto-closing of old S'Up DMs per cron run to reduce Slack rate-limit errors - [@dblock](https://github.com/dblock).
* 2026/03/11: Added `set close [on|off]` and global `set close [on|off]` to opt-in to auto-closing old S'Up group DMs - [@dblock](https://github.com/dblock).
* 2026/03/11: Close old S'Up group DMs when a newer round has run for the same channel - [@dblock](https://github.com/dblock).
* 2026/03/10: Added `set week [1st|2nd|3rd|4th|last]` to S'Up on the nth weekday of every month - [@dblock](https://github.com/dblock).
* 2026/03/10: Added global `set notify [channel|admin|off]` to set round notifications for all channels - [@dblock](https://github.com/dblock).
* 2026/02/27: Added `set notify [channel|admin|off]` to control where round notifications are sent - [@dblock](https://github.com/dblock).
* 2025/10/02: Upgraded to Ruby 3.4.6 - [@dblock](https://github.com/dblock).
* 2025/09/01: Fix: removing bot from channel doesn't disable S'Up - [@dblock](https://github.com/dblock).
* 2025/05/04: Visibly handle vacationing users - [@dblock](https://github.com/dblock).
* 2025/02/15: Added `data [n|all]` and only export the last round by default - [@dblock](https://github.com/dblock).
* 2025/02/04: Added `admins` that shows team and channel admins - [@dblock](https://github.com/dblock).
* 2025/02/03: Fix: remove disabled users from channel admins - [@dblock](https://github.com/dblock).
* 2025/02/03: Background data export - [@dblock](https://github.com/dblock).
* 2025/02/03: Fix: S'Up runs on time a week after being delayed - [@dblock](https://github.com/dblock).
* 2024/11/01: Enable changing channel settings from a DM with `set #channel ...` - [@dblock](https://github.com/dblock).
* 2024/10/31: Fix: subscribe and change cc for teams with special characters in name - [@dblock](https://github.com/dblock).
* 2024/10/28: Added stats for unique matching pairs - [@dblock](https://github.com/dblock).
* 2024/10/26: Added `data` in DMs and channels - [@dblock](https://github.com/dblock).
* 2024/10/26: Added collections of missed and matched users to rounds API - [@dblock](https://github.com/dblock).
* 2024/10/26: Added captain's username to sups API - [@dblock](https://github.com/dblock).
* 2024/10/26: Added round stats to API - [@dblock](https://github.com/dblock).
* 2024/10/05: Upgraded to Ruby 3.3.5 - [@dblock](https://github.com/dblock).
* 2024/07/27: Only send reminders after S'Up time of day - [@dblock](https://github.com/dblock).
* 2024/05/02: Fix incorrect list of admins listed in `set` errors - [@dblock](https://github.com/dblock).
* 2023/12/01: Added `promote` and `demote @someone` - [@dblock](https://github.com/dblock).
* 2023/07/28: Default channel S'Up to tomorrow when created - [@dblock](https://github.com/dblock).
* 2023/07/28: Add `set day today` - [@dblock](https://github.com/dblock).
* 2023/06/19: Fix odd user added to more than 1 sup - [@dblock](https://github.com/dblock).
* 2023/03/15: Fork of slack-sup with support for channel S'Ups - [@dblock](https://github.com/dblock).
* 2023/02/18: Added `set sync now` for admins to manually sync users - [@dblock](https://github.com/dblock).
* 2023/02/18: Fix [#118](https://github.com/dblock/slack-sup2/issues/118), link to TimeZone values - [@dblock](https://github.com/dblock).
* 2023/01/21: Upgraded to Ruby 2.7.7 - [@dblock](https://github.com/dblock).
* 10/1/2022: Display and set time zone in `set time` - [@dblock](https://github.com/dblock).
* 10/1/2022: Migrated to new Google Identity Services library for gcal - [@dblock](https://github.com/dblock).
* 1/2/2021: Will sync user when opting in/out before an initial sync - [@dblock](https://github.com/dblock).
* 1/2/2021: Added a "We Haven't Met Yet" option to meeting response - [@dblock](https://github.com/dblock).
* 6/26/2020: Toggle opt in state for new users with `set opt in` and `out` - [@dblock](https://github.com/dblock).
* 6/14/2020: Added `next` to show next sup - [@dblock](https://github.com/dblock).
* 6/13/2020: Added `set odd` to toggle odd user behavior - [@dblock](https://github.com/dblock).
* 6/13/2020: Add odd remaining user to an existing S'Up - [@dblock](https://github.com/dblock).
* 6/13/2020: Generate an additional S'Up if number of users not divisible by size - [@dblock](https://github.com/dblock).
* 6/13/2020: Show opt in and missed numbers in rounds - [@dblock](https://github.com/dblock).
* 4/11/2020: Added unsubscribe - [@dblock](https://github.com/dblock).
* 7/2/2018: Added stats per round - [@dblock](https://github.com/dblock).
* 9/25/2017: Configure followup day - [@ashkan18](https://github.com/ashkan18).
* 9/4/2017: Added optional API token - [@dblock](https://github.com/dblock).
* 8/27/2017: Skip users on vacation - [@dblock](https://github.com/dblock).
* 8/25/2017: Add Google calendar integration - [@dblock](https://github.com/dblock).
* 8/24/2017: Customize sup messages - [@dblock](https://github.com/dblock).
* 8/16/2017: Initial public release, Artsy hackathon 2017 - [@dblock](https://github.com/dblock).
