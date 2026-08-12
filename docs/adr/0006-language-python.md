# pr-bot is written in Python

The repo was already bootstrapped with Python 3.13 via `uv`/`pyproject.toml` before this decision, and Bolt (Slack's SDK) is equally mature in Python and Node for a persistent-process deployment. The one material gap found: octokit.js bundles GitHub App webhook-signature verification/routing out of the box, where PyGithub covers GitHub App authentication but not webhook payload verification — Python needs a small hand-rolled HMAC-SHA256 check against stdlib `hmac`. That gap didn't outweigh keeping the working bootstrap already in this repo.

## Considered Options

- **Node**: octokit.js's built-in webhook verification is genuinely more turnkey, but not enough on its own to abandon the existing Python setup.
