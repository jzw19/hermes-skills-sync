# Hermes Skills Sync

This repository contains custom Hermes Agent skills for synchronization across machines.

## Skills Included
- conventional-commit-guard: Enforces conventional commits and requires explicit permission before git operations.
- after-decision-review: Reviews correctness and efficiency of implemented decisions.

## Usage
1. Add this repo as a skill tap:
   ```bash
   hermes skills tap add hermes-skills-sync https://github.com/<your-username>/hermes-skills-sync.git
   ```
2. Install skills:
   ```bash
   hermes skills install hermes-skills-sync:conventional-commit-guard
   hermes skills install hermes-skills-sync:after-decision-review
   ```
3. Update later:
   ```bash
   hermes skills update --tap hermes-skills-sync
   ```
