# Voidbell

*It rings when nothing happens.*

Voidbell is a planned monitor for scheduled jobs that runs in your own Cloudflare account. **Design stage: there is no software to install yet.**

A backup can exit successfully and leave you with an empty archive. A restore test can catch the problem, and the alert about it can still go missing. Voidbell will track those three things separately: what the job reported, what an independent check verified, and how far the alert got.

## What the first version should show

Here’s the acceptance test, using a fictional backup job. These are expected results, not a live incident.

| UTC | Event | What you should see |
| --- | --- | --- |
| 02:00 | The backup reports success. | Job finished. Restore not verified. |
| 02:01 | A restore test finds an empty archive. | Restore failed. Incident opened. |
| 02:02 | The alert endpoint returns HTTP 503. | Acceptance unconfirmed. Retry pending. |
| 02:03 | A replacement backup passes the restore test. | Recovered. Alert still pending. |
| 02:04 | The endpoint accepts the failure alert on retry. | Recovery can now be sent. Human receipt unknown. |

If retries run out, the failed notification should stay visible. A later successful job must not erase it.

## Scope

- **No first check-in:** a new monitor starts unverified. If its first deadline passes without a signal, it becomes overdue.
- **No new scheduler:** keep running jobs where they already run. The proposed design uses Rust on Cloudflare Workers with a separate React dashboard. Jobs should be able to check in while the dashboard is offline.
- **No cost assumptions:** storage requirements and operating costs are still being evaluated.

## Feedback and licensing

Issues are for discussion only. Please describe failure cases with fictional examples. Don't post code, real logs, credentials or check-in URLs. External patches are not being accepted.

Licensing is undecided and may include paid commercial terms. No additional license is granted beyond GitHub's terms.
