# gha-cron-canary

One workflow with a `*/5 * * * *` schedule that runs `echo`. Created on December 5, 2026, to see how often GitHub Actions runs a 5-minute schedule on a brand-new repo with no history.

It asks for 288 runs a day. It got 4 on December 6, and 2 each on December 7 and 8. Count them in the [Actions tab](https://github.com/runwisp/gha-cron-canary/actions/workflows/canary.yml?query=event%3Aschedule), or for the last 24 hours:

```sh
gh api "repos/runwisp/gha-cron-canary/actions/workflows/canary.yml/runs?event=schedule&per_page=100" \
  --jq '[.workflow_runs[] | select(.created_at > (now - 86400 | todate))] | length'
```

Its twin, [riki137/gha-cron-canary](https://github.com/riki137/gha-cron-canary), is under a personal account and runs in the same sweeps, minutes apart.

The same count for 636 public workflows: [GitHub Actions cron every 5 minutes is broken: it runs twice a day](https://runwisp.com/blog/github-actions-cron-every-5-minutes/).

If a job needs to run every 5 minutes, trigger it with `workflow_dispatch` from a clock you control. [RunWisp](https://github.com/runwisp/runwisp) does that with a three-line task.
