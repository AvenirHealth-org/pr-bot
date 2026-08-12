# Ticket Reference is parsed from the branch name only, not the PR title

A Ticket Reference (`<board>-<number>[/extra-info]`) links a pull request to a Trello Card. We parse it from the branch name exclusively — never the PR title, and no title fallback. A branch name is set once at creation and rarely edited, making it a more stable anchor than a PR title, which developers freely rewrite. This also keeps the parser single-purpose: one input, one format, no precedence rules between two possible sources.

## Consequences

A pull request whose branch doesn't follow the `<board>-<number>` convention has no Trello linking, full stop — there is no PR-title fallback to catch it.
