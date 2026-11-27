# Studio Garage

**Security requirement:** this repository must be private before Studio sync is allowed. GitHub visibility is the source of truth; documentation is not proof of privacy. Studio verifies the remote is private before every push and blocks publication when that check fails.

One folder per product. Written by every AI in AI Org Studio after every reply:
- MEMORY.md: shared memory every AI reads first
- journal/: one line per AI turn (which AI, what was asked, what was done)
- notes/, research/, plans/, reports/, mockups/, screenshots/: files the AIs create
- team-models.json: which model each AI Org agent should use (from the Studio Team table)

Never put keys or customer personal data here; the Studio removes key-looking values before every save.

## Runtime continuity (v1)

The canonical lifecycle is owned by AI Org, not Garage. Studio observes trusted worker receipts and stores a small per-issue checkpoint on local disk adjacent to the Garage checkout (`<garage-dir>-runtime-local/`). That location is deliberately outside the Git worktree. Merely observing a receipt never publishes memory or invokes an agent. The existing private-remote requirement still applies to actual memory synchronization.

- [Receipt schema](contracts/runtime-receipt-v1.schema.json) defines the portable metadata shape.
- [Synthetic example](contracts/runtime-receipt-v1.example.json) illustrates an exact successful read-only attempt. It is fictional, not a product task or execution proof.
- Source of truth: [AI Org runtime recovery](https://github.com/appsworld2027/parent-plus-ai-org/blob/main/governance/RUNTIME_RECOVERY.md). GitHub issue labels and trusted worker receipts remain authoritative; Garage is a continuity record, not the scheduler.

A successful attempt is not product acceptance, and a historical receipt does not prove live state. Store only the canonical identifiers, status, timestamp and run evidence reference. Never include task descriptions, source, raw model output, customer data, logs or tokens in receipt checkpoints. Local records remain available across Studio restarts; cross-machine/tier continuity requires a separately verified private synchronization path.
