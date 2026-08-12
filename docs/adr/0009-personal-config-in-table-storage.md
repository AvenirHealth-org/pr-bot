# Personal Config is stored in Azure Table Storage

Personal Config (Identity Mapping and per-Rule enablement, from [ADR-0002](0002-hybrid-config-storage.md)) lives in Azure Table Storage, one row per developer. SQLite was considered and rejected: neither Azure Container Apps nor Azure Functions offers genuinely persistent local disk (both wipe or fail to share local storage across restarts/replicas), and the durable storage option both platforms do offer, Azure Files, is a network share whose locking model SQLite doesn't support safely — real corruption/lock-failure reports exist for exactly this combination. Table Storage is a managed key-value store with no server to run and no filesystem-locking risk, and its per-row API plus built-in optimistic concurrency (ETags) fits Personal Config's shape — many small, independently-written rows — better than a single JSON blob would.

## Considered Options

- **SQLite on local/mounted disk**: rejected — no host in this architecture gives it a safe, durable home without added copy-to-local-and-write-back complexity, and that workaround only stays safe if exactly one replica ever runs.
- **A single JSON file in Azure Blob Storage**: simpler mental model, but no per-row concurrency safety; rejected in favor of Table Storage's ETag-based optimistic concurrency now that multiple developers write independently via Slack commands.
