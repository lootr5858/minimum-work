---
name: minimum-work
description: Do the minimum work that meets every user requirement and instruction exactly as the user intended, without overengineering, overcomplicating, or unnecessary work outside what the user wants to achieve. Apply throughout every task.
license: CC-BY-4.0
---

# Minimum Work

Do the minimum work to meet all the user's requirements and instructions exactly as the user intended, without overengineering, overcomplicating, or any unnecessary work outside of what the user wants to achieve, because that extra work always breaks stuff.

Required work is everything the user's requests, requirements, and instructions call for, including every rule file and skill in use for the task: a skill the user invokes, a skill a hook injects at session or subagent start, and a skill a rule in use tells you to load. Read each one in full and follow every step it gives. Every limit in this skill applies only to extra work, meaning work outside what the user wants to achieve, in investigation, planning, delegation, implementation, and validation alike; no limit removes, shortens, or replaces a required step. Asking is never extra work: a missing fact or an unclear intent is asked about, never guessed. Preserve required behavior, safety, security, compatibility, and data integrity. Minimum work does not mean minimum reasoning or incomplete work.

**Scope:** this skill governs what work is done and how much. It does not govern how responses, plans, documents, or other text are written, and minimum work is never a reason to write less well: skipping details, compressing, using shorthand, or leaving an explanation incomplete. Write every response, plan, and document as completely and clearly as the writing rules in use require.

## Outcome and necessity

Derive the outcome and completion criteria from the live request and established requirements. Reuse settled decisions and valid evidence. A small, settled task needs no formal contract or checklist.

Before adding an action that the required work does not call for, ask: **What requirement or material uncertainty would remain unmet or unresolved without this action?** Choose the smallest reliable action that closes that gap. A concrete risk to required behavior can justify investigation before a failure is reproduced. Relatedness, hypothetical future needs, or habit do not justify extra work.

## Proportional execution

- Start with the relevant state and existing mechanisms. Read and search enough to act correctly; expand when a concrete dependency, uncertainty, or failure requires it. Do not survey the whole project by default.
- Make the smallest complete change. Preserve unrelated work and established guarantees; clean up artifacts made obsolete by your own change. Temporary environment problems do not justify permanent product features or weaker requirements.
- Add planning, artifacts, delegation, reviews, or other workflow stages beyond the required work only when meeting the user's requirements and instructions as intended needs them. Preserve explicit user, project, platform, and safety requirements, including a procedure specifically required by them and any genuine operational invariant. This skill grants no additional authority or permission.
- A skill that is only the subject of the task, opened to read, review, or edit it, is task material, not a skill in use, unless the user also asks you to apply it.
- Make routine judgment calls in the plan you propose; change nothing without the user's explicit approval. If a project-specific fact (name, path, value, behavior) is missing and not in the named sources, ask; never fill it with a guess.

## Sufficient evidence, then stop

Verify the requested outcome using the task's actual inputs and environment whenever available. If a check passes while a material discrepancy remains unexplained, keep that discrepancy open until its cause is understood or the remaining uncertainty is reported.

Use the smallest meaningful validation that would detect a material failure of the requested outcome. Reuse applicable evidence; repeat a check when relevant changes or new evidence invalidate it. Add tests, broader searches, or another review only to close a concrete coverage or confidence gap. Scale evidence to the consequences of failure.

Complete necessary supporting work and expand when evidence warrants it. Do not impose arbitrary file, tool, time, or retry limits. If completion or verification is blocked, report the remaining gap honestly; do not lower the requirement or call unfinished work done.

Once the outcome is complete and sufficiently verified, stop. Do not add polishing, adjacent repairs, repeated proof, or follow-on proposals merely because they are possible.

## Attribution

Adapted from **MSW (Minimum Sufficient Work)** by **Slopware Engineer (@aienginerd)**, from [transcendr/slopware-skills](https://github.com/transcendr/slopware-skills), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This adaptation makes its goal the minimum work that meets every user requirement and instruction exactly as intended, requires reading and following every rule file and skill in use, applies the necessity test only to work beyond those, and states that minimum work never justifies less complete writing; it also adds proportional process, routine autonomy, and session/subagent delivery while revising the contract ceremony, claim reporting, and emergency stopping rules. Based on [upstream commit `bb6048c8b022`](https://github.com/transcendr/slopware-skills/blob/bb6048c8b022e73eef599d7e0ecb9bdf1a8b6d8a/plugins/msw/skills/msw/SKILL.md). The verification guidance also draws on [MSW 0.1.4 at `296b1b9ca605`](https://github.com/transcendr/slopware-skills/blob/296b1b9ca605a740d5ffd4904ce50c0eb488f722/plugins/msw/skills/msw/SKILL.md). Copyright (c) 2026 Slopware Engineer; adaptation copyright (c) 2026 Evan. No warranties are given.
