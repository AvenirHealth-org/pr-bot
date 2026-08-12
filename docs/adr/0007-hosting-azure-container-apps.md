# Hosting: Azure Container Apps, minReplicas: 1

pr-bot runs on Azure Container Apps at `minReplicas: 1`, smallest size (0.25 vCPU / 0.5 GiB) — roughly $4.70–6.50/month. The user's original idea, Azure Functions, was rejected: Python cold starts on Functions commonly run 1–10+ seconds, risking Slack's hard 3-second slash-command-ack deadline and eating into GitHub's 10-second webhook-response deadline (GitHub does not auto-retry a failed delivery), and Bolt has no first-party Azure Functions adapter for Python — it would need a hand-rolled receiver, and no ready-made community one exists for Python either. An always-on App Service (~$13/month) was also considered and rejected as unnecessarily expensive once Container Apps' idle billing showed a comparable no-cold-start result for roughly a third the cost.

## Considered Options

- **Azure Functions** (Flex Consumption, on-demand or with an "Always Ready" instance): rejected for cold-start risk and/or the missing Bolt adapter.
- **Always-on Azure App Service (B1)**: rejected — ~$13/month for no meaningful benefit over Container Apps' ~$5–6.50/month at `minReplicas: 1`.
- **AWS Lambda**: has a first-party Bolt adapter and a permanent free tier that would have solved the cost concern outright, but ruled out because the requirement is to stay within Azure rather than add a second cloud provider.

## Consequences

`minReplicas: 1` must never be dropped to 0 — that's what removes cold-start risk. It's a setting to protect going forward, not a one-time choice.
