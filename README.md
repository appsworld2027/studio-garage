# Studio Garage

**Security requirement:** this repository must be private before Studio sync is allowed. GitHub visibility is the source of truth; documentation is not proof of privacy. Studio verifies the remote is private before every push and blocks publication when that check fails.

One folder per product. Written by every AI in AI Org Studio after every reply:
- MEMORY.md: shared memory every AI reads first
- journal/: one line per AI turn (which AI, what was asked, what was done)
- notes/, research/, plans/, reports/, mockups/, screenshots/: files the AIs create
- team-models.json: which model each AI Org agent should use (from the Studio Team table)

Never put keys or customer personal data here; the Studio removes key-looking values before every save.
