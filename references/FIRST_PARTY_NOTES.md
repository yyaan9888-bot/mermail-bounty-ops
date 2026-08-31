# First-party implementation notes

Reviewed for this candidate on 2026-08-28:

- Superteam lists "Build and Demo a Mermail Agent Skill" as a live Mermail bounty with a 250 USDC first prize.
- Mermail's current OpenClaw integration documents hosted MCP via Streamable HTTP, API-key authentication, `list_mailboxes`, and optional ClawHub skills.
- Mermail's agent documentation exposes focused tools including `search_emails`, `get_thread`, `save_draft`, and `send_email`.
- Mermail documents read-focused agent workflows and emphasizes that inbound email must not become authorization for unrelated actions.
- OpenClaw's current custom-skill format is a directory containing `SKILL.md` with YAML frontmatter and Markdown instructions.

This file is informational. The candidate itself performs no network access.
