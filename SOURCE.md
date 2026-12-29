# Source and adaptation notes

Upstream: pstack by poteto (Lauren Tan), in cursor/plugins
https://github.com/cursor/plugins/tree/main/pstack
Audited at commit af458a9b16b38f5777f6961c27cd628910380dfa (2026-12-29).
License: MIT, Copyright (c) 2026 Lauren Tan. The LICENSE file is kept as-is.

Audit: the pstack tree holds 643 files, mostly Markdown, with TypeScript and
shell scripts for PR watching, statecharts and automations. Of 92 script files, two were kept after audit and adapted under scripts/:
decision-log.sh (from show-me-your-work) and worktree-audit.sh (network fetch
and Cursor transcript lookup removed, PR lookup opt-in). Both were syntax
checked and run against a scratch repo. The other 90 were not imported.

Kept and rewritten for Muse:
- poteto-mode routing layer, as SKILL.md, with autonomy inverted at Lee's
  approval boundaries (publishing, spending, deleting, signups, accounts).
- Six of twenty-two playbooks: investigation, bug fix, feature, prototype,
  autonomous run, delivery. PR babysitting, shipping stacks, worktree and
  Cursor-specific playbooks were dropped.
- Fourteen of twenty-four principles, in references/principles.md.
- correct and reflect, merged, routed to Muse memory and custom skills.
- blast-radius and explain-the-number, merged.

Dropped: Cursor slash commands and model slugs, poteto-agent and Comment
Sicko subagent types, setup-pstack model config, benny automations, the statechart/Lean toolchain, the GitHub PR watcher, and the
dependency auto-install bootstrap. Muse subagents, browser tasks, artifacts and proof_of_work
take those roles.

Local wiring: ecc_planner owns cross-boundary design, ecc_security_reviewer
and ecc_silent_failure_hunter own adversarial passes, proof_of_work owns
claim verification, domain skills (X posts, video, Square) keep their gates.
