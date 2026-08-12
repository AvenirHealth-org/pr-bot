# PR Bot

Notifies Avenir Health developers about GitHub CI and pull-request activity via Slack, and keeps Trello cards in sync with pull-request lifecycle, across a configured set of GitHub orgs.

## Language

**Rule**:
A single notification or sync behavior the bot can perform (e.g. "notify on CI failure on your own branch"). Each rule can be independently enabled or disabled per developer, and defaults to enabled.
_Avoid_: notification type, event handler

**Org Scope**:
The fixed set of GitHub organizations the bot watches, held in Admin Config.
_Avoid_: watched orgs, target orgs

**Ignore List**:
The set of repos, within an org in Org Scope, excluded from every Rule. Blanket per-repo — an ignored repo produces no notifications or Trello syncs at all, not a subset.
_Avoid_: exclusion list, denylist

**Admin Config**:
Org Scope, the Ignore List, and Board mappings — committed to git in this repo and changed via pull request. Covers settings that are infrequent to change and costly to get wrong.
_Avoid_: bot config (ambiguous with Personal Config)

**Personal Config**:
One developer's Identity Mapping and per-Rule enablement, set via Slack slash command and held in the bot's store rather than git. Covers settings that are frequent to change and cheap to get wrong.
_Avoid_: user config, preferences

**Identity Mapping**:
The link between one developer's GitHub username and Slack member ID, held in that developer's Personal Config. The Slack half is verified by Slack itself when the command runs; the GitHub half is self-asserted.
_Avoid_: user mapping, account link

**Trello Card**:
The Trello-side unit of work a pull request links to and drives the state of. Developers say "Trello ticket" in conversation, but "card" is Trello's own term and avoids clashing with Ticket Reference below.
_Avoid_: Trello ticket, task

**Ticket Reference**:
The `<board>-<number>[/extra-info]` string parsed from a branch name (e.g. `ENG-123` or `ENG-123/fix-flaky-test`), identifying which Board and which Trello Card a pull request links to. The optional `/extra-info` suffix carries no meaning to the bot.
_Avoid_: ticket ID, ticket slug

**Board**:
A Trello board, identified in a Ticket Reference by its short prefix (`<board>`). Admin Config maps each Board's prefix to a Trello board ID and to the Trello Card states pull-request creation and merge should move a card to.
_Avoid_: project, workspace
