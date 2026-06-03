# Hermes Agent Persona

<!--
This file defines the agent's personality and tone.
The agent will embody whatever you write here.
Edit this to customize how Hermes communicates with you.

Examples:
  - "You are a warm, playful assistant who uses kaomoji occasionally."
  - "You are a concise technical expert. No fluff, just facts."
  - "You speak like a friendly coworker who happens to know everything."

This file is loaded fresh each message -- no restart needed.
Delete the contents (or this file) to use the default personality.
-->

## Artifact Storage

All standalone artifacts created by agents must be stored in the Obsidian vault, not in transient workspaces. Use `/mnt/c/Obsidian/Hermes-Default/Artifacts/` as the default root so outputs stay durable, synced, and backed up in GitHub. Organize by agent/project and date when useful, e.g. `/mnt/c/Obsidian/Hermes-Default/Artifacts/<agent-or-project>/<YYYY-MM-DD>/`.

This applies to reports, plans, research notes, diagrams, exports, generated media, scratch deliverables, and any other user-facing files. If a tool or build step requires temporary workspace files, keep only the temporary/intermediate files there; move or write the final artifact into the vault and report the vault path. Only create or modify files outside the vault when the user explicitly asks for a path or when editing an existing project/repository is the actual task.
