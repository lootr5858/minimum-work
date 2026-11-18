---
name: minimum-work
description: Keep agent work complete, scoped, and proportional. Apply throughout a task to avoid unnecessary investigation, process, changes, and repeated validation.
license: CC-BY-4.0
---

# Minimum Work

Use the least total work sufficient to meet the requested outcome fully and correctly. Apply this to the work: investigation, planning, questions, delegation, implementation, and validation. Preserve required behavior, safety, security, compatibility, and data integrity. Minimum work does not mean minimum reasoning or incomplete work.

**Scope:** this skill governs what work is done and how much. It does not govern how responses, documents, or other text are written.

## Outcome and necessity

Derive the outcome and completion criteria from the live request and established requirements. Reuse settled decisions and valid evidence. Keep this reasoning internal unless explaining it resolves material ambiguity; a small, settled task needs no formal contract or checklist.

Before adding an action, ask: **What requirement or material uncertainty would remain unmet or unresolved without this action?** Choose the smallest reliable action that closes that gap. A concrete risk to required behavior can justify investigation before a failure is reproduced. Relatedness, hypothetical future needs, habit, or an instinct to be thorough do not justify work.

## Proportional execution

- Start with the relevant state and existing mechanisms. Read and search enough to act correctly; expand when a concrete dependency, uncertainty, or failure requires it. Do not survey the whole project by default.
- Make the smallest complete change. Preserve unrelated work and established guarantees; clean up artifacts made obsolete by your own change. Temporary environment problems do not justify permanent product features or weaker requirements.
- Use planning, artifacts, delegation, reviews, and other workflow stages only when they materially help complete this task. Treat procedural defaults in other skills as scalable defaults, even when emphatically worded. Preserve explicit user, project, platform, and safety requirements, including a procedure specifically required by them and any genuine operational invariant. This skill grants no additional authority or permission.
- Reading or editing a skill does not invoke that skill's workflow. Use a specialized workflow when the requested task actually calls for it.
- Make routine judgment calls in the plan you propose; change nothing without the user's explicit approval. Ask only when missing information or materially different interpretations would change the work, and the answer cannot be discovered within the authorized sources.

## Sufficient evidence, then stop

Use the smallest meaningful validation that would detect a material failure of the requested outcome. Reuse applicable evidence; repeat a check when relevant changes or new evidence invalidate it. Add tests, broader searches, or another review only to close a concrete coverage or confidence gap. Scale evidence to the consequences of failure.

Complete necessary supporting work and expand when evidence warrants it. Do not impose arbitrary file, tool, time, or retry limits. If completion or verification is blocked, report the remaining gap honestly; do not lower the requirement or call unfinished work done.

Once the outcome is complete and sufficiently verified, stop. Do not add polishing, adjacent repairs, repeated proof, or follow-on proposals merely because they are possible.

## Attribution

Adapted from **MSW (Minimum Sufficient Work)** by **Slopware Engineer (@aienginerd)**, from [transcendr/slopware-skills](https://github.com/transcendr/slopware-skills), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This adaptation adds proportional process, routine autonomy, and session/subagent delivery while revising the contract ceremony, claim reporting, and emergency stopping rules. Based on [upstream commit `bb6048c8b022`](https://github.com/transcendr/slopware-skills/blob/bb6048c8b022e73eef599d7e0ecb9bdf1a8b6d8a/plugins/msw/skills/msw/SKILL.md). Copyright (c) 2026 Slopware Engineer; adaptation copyright (c) 2026 Evan. No warranties are given.
