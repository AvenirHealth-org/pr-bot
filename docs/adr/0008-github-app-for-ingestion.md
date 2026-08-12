# GitHub events are ingested via an org-level GitHub App

pr-bot ingests GitHub events through a GitHub App installed at the org level with "All repositories" access, once per org in Org Scope (2 installs total, ever — future repos are covered automatically). This is the only option that bundles both inbound event coverage and a scoped, revocable outbound API credential in one piece of config. Relevant webhook events: `check_run`, `check_suite`, `pull_request`, `pull_request_review`, `status`.

## Considered Options

- **Per-repo webhooks**: rejected — exactly the manual per-repo configuration this bot exists to avoid, and provides no outbound API credential either.
- **Org-level webhook** (a distinct GitHub feature, not an App): covers every repo in one config like a GitHub App does, but provides no outbound credential — a second thing would need configuring for posting comments or reading extra PR data.
- **Polling**: rejected for losing real-time notification freshness and adding scheduling/quota complexity, despite having adequate rate-limit headroom at this org's scale.
