# The bot assumes one shared Slack workspace across both GitHub orgs

Both GitHub orgs in Org Scope are staffed by developers in the same Slack workspace, confirmed directly rather than inferred. The bot is therefore a single Slack app installed once, addressing developers by Slack member ID with no per-org workspace routing. If a second workspace is ever introduced, Identity Mapping and message delivery both need a workspace dimension added — this decision is why that dimension doesn't exist today.
