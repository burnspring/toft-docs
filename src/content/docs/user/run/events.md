---
title: Events
description: The failures Toft recorded for your app, and how to filter them.
---

Events are the things Toft noticed going wrong with your app: a failed deploy, a crash, a restart loop, a job or scheduled run that failed or was skipped, a deploy refused by policy.

They appear under **Recent failures** on the **Logs** tab, newest first, and from the CLI:

```bash
toft events
toft events --since 24h --severity error
toft events --kind deploy_failed --limit 50
```

`--kind` takes the install's own names — `deploy_failed`, `app_crashed`,
`app_restarted`, `job_run_failed`, `releases_pruned` and so on — and
`--severity` is `error`, `warning` or `info`. Anything else is refused with the
valid values listed.

## Why not just the log

The log is what your process printed; an event is what Toft observed. If a scheduled run never started, only the events say so.

Every event has a time, a kind and a severity, and you can filter on each. An event is recorded whether or not anybody was emailed about it, and a resolved one stays in the list.

| Common kinds | Meaning |
|---|---|
| **Deploy failed** | The build or start of a deploy failed. |
| **Crashed** | The workload went down. |
| **Restart loop** | It restarted repeatedly in a short period. |
| **Memory limit** / **Out of memory** | It was killed for memory, or stopped after repeated kills. |
| **Held at CPU limit** | It spent more than a quarter of the last hour held at its CPU limit, so requests were slow. Clears once it stays under a tenth for an hour. Owners and editors are emailed at most once every six hours. An administrator can raise the limit in the app's Runtime settings. |
| **Not restarting** | Toft stopped trying to restart it. |
| **Job run failed** / **Scheduled job failed** | A run exited with an error. |
| **Old versions removed** | Old deployments were deleted to keep **Deployments to keep**; names which. Informational, never emailed. |

Events are pruned after a period your administrator sets.

## Fix with Garth

If your organization runs Garth and your administrator has told Toft where it
is, a failure you can fix in code offers **Fix with Garth**: on a failed
deployment's **⋯** menu (**Deployments** tab), on the **⋯** menu of a job run
that failed, timed out or ran out of memory (**Automation** tab), and beside an open event here — a
failed deploy, a crash, a restart loop, a memory kill or a failed job run.
You see it if you can edit the app and the app deploys from a git
repository. Uploaded apps, Gallery apps and apps an administrator has locked
don't get it.

It opens Garth in a new tab, naming the failure. Nothing happens until you
click there: Garth then starts a session from the branch the app deploys
from, and the agent's first step is to read the failure's log.

When the fix is ready, **Ship** in Garth pushes it onto that branch and
redeploys your app. **It goes live with no review in between**, so read what
the agent changed before you ship. Your git host's branch protection still
applies. If the new version misbehaves, **Roll back** in the same session
puts the previous deployment back. The fix stays on the branch, so the next
deploy from it brings it back unless you revert it.

The link carries the failure's id, never its log, so it is safe to paste
somewhere. Anyone who follows it still needs their own access in Garth and
Toft.
