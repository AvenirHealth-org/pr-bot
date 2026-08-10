# Research: Slack Bot API mechanics

Status: findings only, not a decision. Feeds ticket #5 ("Lock architecture").
Date: 2026-08-10
Source issue: [#3](https://github.com/AvenirHealth-org/pr-bot/issues/3), part of [#1](https://github.com/AvenirHealth-org/pr-bot/issues/1).

All claims below are checked against Slack's own developer docs. Slack migrated its
docs from `api.slack.com` to `docs.slack.dev` in 2025 — `api.slack.com/...` URLs
below 302-redirect to the `docs.slack.dev` equivalent, which is what's cited.

## 1. Sending a DM to a specific developer by Slack member ID

Two viable approaches, both first-party documented:

- **Direct**: call `chat.postMessage` with `channel` set to the user's ID
  (`U...`). The method reference states: "If you want your app's bot user to
  start a 1:1 conversation with another user in a workspace, provide the
  user's ID as the `channel` value and a direct message conversation will be
  opened if it isn't open already."
  ([chat.postMessage](https://docs.slack.dev/reference/methods/chat.postMessage/))
- **Recommended/safe two-step**: call `conversations.open` with the target
  user ID in `users` to get back a DM channel ID (`D...`), then
  `chat.postMessage` to that `D...` ID.
  ([conversations.open](https://docs.slack.dev/reference/methods/conversations.open/))

**Caveat found in Slack's own docs**: a separate section of the messaging
guide ("Sending messages as other entities") contains a note that conflicts
with the chat.postMessage method reference above: "If the `channel` parameter
is set to a User ID (beginning with `U`), the message will appear in that
user's direct message channel with Slack (the system user, `USLACK`). To post
a message to that user's direct message channel with the app, use the DM ID
(beginning with `D`) instead."
([Sending and scheduling messages](https://docs.slack.dev/messaging/sending-and-scheduling-messages/))
This directly contradicts the method reference's own description of the same
parameter. I could not resolve which is authoritative from the docs alone —
it may be a stale caveat from an older API era that Slack hasn't fully
scrubbed. **Recommendation given the ambiguity**: use the two-step
`conversations.open` → `chat.postMessage` pattern; it's unambiguous in both
sources and is also what Slack's own tutorials and the Bolt SDK examples use
in practice.

**Scopes required (bot token):**
- `chat:write` — "Send messages as your Slack app," required for
  `chat.postMessage` in all cases (channel or DM).
  ([chat:write scope](https://docs.slack.dev/reference/scopes/chat.write/))
- `im:write` — "Start direct messages with people," required for
  `conversations.open`. Listed as a compatible scope for that method.
  ([im:write scope](https://docs.slack.dev/reference/scopes/im.write/))

## 2. Posting to a fixed channel (master CI fail/fix notifications)

- Method: `chat.postMessage` with `channel` set to the channel ID.
- Scope: `chat:write` is the base requirement. If the app is newly created
  and needs to post into **public** channels it hasn't been added to,
  `chat:write.public` is also needed; without it, `chat.postMessage` returns
  an error indicating "the workspace token used in this request does not have
  the permissions necessary to complete the request... Make sure your app is
  a member of the conversation it's attempting to post to."
  ([chat.postMessage](https://docs.slack.dev/reference/methods/chat.postMessage/))
- **Practical implication for the fixed CI-notification channel**: simplest
  and most robust setup is to `/invite @pr-bot` into that one channel
  manually at install time. That sidesteps needing the broader
  `chat:write.public` scope entirely and works for public or private
  channels alike. This matches ADR-0005's "single app install, once" framing
  — one manual invite to one channel is a trivial one-time step.

## 3. Formatting a message with a clickable link

- **mrkdwn syntax** (Slack's own flavor, not standard Markdown):
  `<https://example.com|Link text>` — angle brackets, pipe-separated label.
  Plain `[text](url)` Markdown is **not** rendered as a link by Slack.
  ([Formatting message text](https://docs.slack.dev/messaging/formatting-message-text/))
- Bare URLs in `text` are auto-linkified by Slack, but the docs recommend not
  relying on this for anything other than trivial cases, and note "URLs with
  spaces will break."
- **Block Kit alternative**: a `button` block element with a `url` field
  renders as a clickable button rather than an inline link.
  ([Block Kit](https://docs.slack.dev/block-kit/))
- **Recommendation for this bot's use case** (a link to a GitHub Actions run,
  PR, or review inside a notification): plain mrkdwn `<url|text>` in the
  `text` field is sufficient and is what Slack's own docs present as the
  standard case for a link inside message copy. Block Kit is Slack's
  recommendation for structured/interactive layouts (multiple fields,
  buttons, dividers) — worth reaching for if the notification needs more
  than "here's what happened, here's a link," but is not required just to
  make a link clickable.

## 4. Handling an incoming slash command

- **Delivery**: Slack POSTs `application/x-www-form-urlencoded` to the app's
  configured Request URL when the slash command is invoked.
  ([Enabling interactivity with Slash Commands](https://docs.slack.dev/interactivity/implementing-slash-commands/))
- **Payload fields include**: `command` (e.g. `/pr-bot`), `text` (everything
  after the command, e.g. `link-github rob`), `user_id` (who ran it),
  `user_name` (deprecated, don't rely on it), `channel_id`, `team_id`,
  `enterprise_id`, `response_url` (a temporary webhook for delayed replies),
  `trigger_id` (for opening modals), `api_app_id`. A `token` field is also
  present but is deprecated in favor of signature verification.
- **Authentication / trustworthiness of `user_id`**: Slack signs every
  request with a per-app signing secret via the `X-Slack-Signature` and
  `X-Slack-Request-Timestamp` headers (HMAC-SHA256 over
  `v0:{timestamp}:{raw body}`, with the timestamp also guarding against
  replay — requests older than 5 minutes should be rejected).
  ([Verifying requests from Slack](https://docs.slack.dev/authentication/verifying-requests-from-slack/))
  Once that signature is verified, the entire payload — including `user_id`
  — is confirmed to have come from Slack's own infrastructure. **This
  confirms ADR-0002's assumption**: no separate per-user verification step
  (e.g. OAuth) is needed to trust which Slack user issued the command: Slack
  itself is the identity authority, and signature verification is the only
  integrity check required on the bot's side. The one implementation
  obligation this adds (not mentioned in ADR-0002) is that the bot **must**
  implement signing-secret verification on its slash-command endpoint —
  skipping it would mean trusting an unauthenticated `user_id` from anyone
  who can reach the endpoint.
- **3-second acknowledgment requirement**: the app must return HTTP 200
  within 3000ms of the request. Documented consequence of missing the
  window: Slack shows the user an `operation_timeout` error for the command.
- **Standard pattern for slower processing**: return an immediate HTTP 200
  (optionally with a small ack message body) within the 3s window, then do
  the real work asynchronously and post the actual result via an HTTP POST
  to the `response_url` supplied in the original payload (this webhook stays
  valid for a limited time — Slack docs describe it as usable for up to 30
  minutes, up to 5 times). This is exactly the shape needed for
  `/pr-bot link-github <username>` and `/pr-bot mute <rule>`: ack instantly,
  validate/persist to the Personal Config store, then confirm via
  `response_url` if that write is not instant.

## 5. Installing the app once into the single shared workspace

**Required OAuth bot scopes for everything above:**

| Scope | Needed for |
|---|---|
| `chat:write` | Posting to channels and DMs (`chat.postMessage`) |
| `im:write` | Opening a DM conversation (`conversations.open`) |
| `commands` | Receiving slash commands at all |
| `chat:write.public` (optional) | Only if the bot must post to public channels it hasn't been invited to; avoidable by just inviting it to the one fixed CI channel |

`commands` scope: "enables shortcuts and slash commands for a workspace" —
required for the app to receive `/pr-bot ...` invocations at all.
([commands scope](https://docs.slack.dev/reference/scopes/commands/))

**Basic app-creation/installation steps** (from Slack's quickstart):
1. Create the app at `api.slack.com/apps/new`, ideally from a manifest
   (single YAML/JSON declaring scopes, the slash command, and the request
   URL) rather than clicking through the UI.
2. Add the bot token scopes above under OAuth & Permissions.
3. Register the `/pr-bot` slash command with its Request URL.
4. Install the app to the (single, shared) workspace — this generates the
   bot token (`xoxb-...`).
5. Store the bot token and signing secret as server-side secrets for the
   bot process.
6. Manually `/invite` the bot to the one fixed CI-notification channel.

([Quickstart](https://docs.slack.dev/quickstart/))
This is a small, one-time, single-workspace setup — consistent with
ADR-0005's framing of "one shared workspace, one app install, no
multi-workspace routing." Nothing above requires re-running install steps
per developer; Personal Config (ADR-0002) is entirely runtime, not
install-time.

**Paid plan requirement**: none of the above needs a paid Slack tier.
`chat.postMessage`, `conversations.open`, slash commands, and Block Kit are
all available on Slack's free plan. The one relevant constraint on the free
plan is a cap of **10 total third-party/custom apps** per workspace ("You can
add up to ten third-party or custom apps.") — a real ceiling for the
workspace overall, but not a blocker for installing this one app, and not
something this bot's design can influence.
([Usage limits for free workspaces](https://slack.com/help/articles/115002422943-Usage-limits-for-free-workspaces))
Note this is a `slack.com/help` (end-user help center) page rather than a
`docs.slack.dev` developer-docs page — still first-party/official, but a
different section of Slack's own site; the developer docs did not separately
address free-plan API restrictions.

## Open questions not resolved by this research

- The `chat.postMessage` U-id vs D-id contradiction in section 1 above is
  worth a quick empirical check (send a test DM both ways) before locking
  the architecture, rather than trusting docs prose alone.
- `response_url`'s exact validity window/use-count wasn't independently
  re-verified beyond what's summarized in section 4 — worth reading the
  primary "Handling user interaction" doc directly if the delayed-response
  pattern becomes load-bearing for a specific command.
