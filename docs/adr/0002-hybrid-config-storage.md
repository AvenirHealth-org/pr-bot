# Admin Config lives in git; Personal Config lives in a store behind Slack commands

Two kinds of configuration have different change frequency and blast radius. Org Scope, the Ignore List, and Board mappings are rare to change and expensive to get wrong (a wrong Board mapping silently misfiles Trello Cards) — these live in a git-committed config file in this repo, changed via pull request, giving review and an audit trail. Identity Mapping and per-Rule enablement are frequent (every new developer) and cheap to get wrong (a developer only affects their own notifications) — these are self-service via a Slack slash command (e.g. `/pr-bot link-github <username>`, `/pr-bot mute <rule>`) and persisted in a small key-value store, not git. No OAuth: Slack already authenticates who issued the command, and the trust bar for a small internal team accepts a self-asserted GitHub username.

## Considered Options

- Everything in git: rejected — makes every developer's onboarding require a pull request, defeating "self-service."
- Everything via Slack command + store: rejected — Admin Config changes are rare enough that losing pull-request review isn't worth the convenience, and a bad Board mapping is a worse failure mode than a bad Personal Config.
- OAuth-verified Identity Mapping: rejected for v1 as disproportionate setup (OAuth app, redirect URI, database) for a small internal team where a typo'd GitHub username is a low-stakes, easily-caught mistake.
