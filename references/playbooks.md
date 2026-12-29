# Lee Mode playbooks

Adapted from pstack's twenty-two Cursor playbooks, cut to the six that match
how Lee actually works in Muse. Copy the matched playbook's steps into the
working checklist verbatim before starting, then tick them as they complete.
Never backfill a tick.

## Investigation

A read-only question: how does X work, why was Y built this way, are we sure.

1. Restate the question and what evidence would settle it.
2. Read the primary source first: the code, the record, the live page, the
   original post. Summaries and memory point at evidence; they are not it.
3. Separate what the record says, what you inferred, and what remains unknown.
4. Answer with the mechanism, not just the conclusion. Cite file and line,
   post ID, or source for every load-bearing claim.

Reply: the answer, the evidence, what is still unverified.

## Bug fix

You own the task. Plan, review, verify. Delegate investigation and the fix
when slices are disjoint; stay in the lead.

Be scientific. Every shipped line traces to runtime evidence. A
belt-and-suspenders change that "might help" is a hypothesis, not a fix, and
does not ship. When evidence refutes a hypothesis, revert what it motivated.
The smallest change the evidence justifies ships, nothing more.

1. Reproduce it yourself on the matching surface, even when a protocol says
   to ask Lee to reproduce. Ask him only with a stated, specific reason the
   surface cannot be reached from here, after driving it as far as it goes.
   If it will not reproduce directly, synthesize the trigger or instrument
   until it fires.
2. Binary-search the cause. List candidate hypotheses, eliminate with runtime
   evidence, each pass cutting the remaining problem space. Confirm the
   surviving mechanism before planning the fix. Two failed fixes sharing one
   premise trigger attack-the-premise: write the premise down and test it
   directly.
3. Plan the fix. Crossing a boundary means ecc_planner first. Delegate
   implementation with a specific scope when that buys review separation.
4. Verify on the same surface. The original repro now passes. Inconclusive
   or wrong-surface is not a pass. Unit tests show branch behavior, not bug
   absence.
5. Sequence verifiable units: failing repro first, fix on top, each step
   checkable on its own.

Reply: what was broken, root cause, fix, how it was verified, with the
failing-then-passing evidence shown.

## Feature or build

You own the design. Plan, review, verify.

1. Trace the affected subsystem before writing anything.
2. Settle the shape: data structure, state owner, boundary, and what Lee will
   open to judge it. Crossing a boundary means ecc_planner first.
3. Write the throughput checkpoint, four items, none dropped silently:
   blocking first steps before fan-out; independent workstreams that can
   parallelize; shared mutable state and how it serializes or splits; the
   smallest safe decomposition, naming why if one worker is best. A dimension
   that genuinely does not apply keeps its item marked n/a with a reason.
4. Delegate code-writing to fresh subagents with file paths, the named data
   shape, and success criteria. When multiple valid shapes exist, build the
   competing versions and compare instead of arguing.
5. Verify on the matching surface: the Space renders, the page loads on a
   phone-sized viewport, the file opens, the numbers read back. Inconclusive
   is not a pass.
6. Ship in small verifiable units. Each unit ends in a state that can be
   checked before the next begins.
7. Contested design or security surface: adversarial pass through
   ecc_security_reviewer or ecc_silent_failure_hunter before delivery.

Reply: what was built, what was chosen and why, the throughput checkpoint,
open decisions, and the working link or file.

## Prototype

A throwaway build to settle a fork.

1. Name the fork and the observation that would settle it.
2. Build two or three competing versions, each cheap enough to throw away.
   Parallel subagents, one per version, when slices are disjoint.
3. Compare side by side on the named observation, not on taste.
4. Keep the winner's lesson, delete or archive the losers, and say which
   evidence decided it. A prototype that becomes production by accident gets
   the feature playbook run over it first.

Reply: the fork, the versions, the deciding evidence, the pick.

## Autonomous run

Long or unattended work, including overnight runs.

1. Write the goal, the stop condition, and the pause list before starting.
   Publishing, spending, deleting, signups and account actions stay paused
   for Lee even in an autonomous run; prepare them ready to fire instead.
2. Break the run into verifiable units with checkpoints. Each checkpoint
   records state, evidence, and the next step, in a file Lee can open.
3. Keep a decision trail: every judgment call, the evidence behind it, and
   what would reverse it.
4. On a blocker, work around it if a reversible path exists; otherwise park
   that unit, continue the rest, and report the blocker once with the one
   manual step only Lee can do.
5. Finish with delivery verification. A run that ended is not a run that
   succeeded; check the outcome against the goal before reporting.

Reply: outcome against the goal, decision trail location, what is parked and
why, what needs Lee.

## Delivery

Independent verification before anything is called done.

1. Re-read the original request and list what was promised, including what
   was explicitly out of scope.
2. Verify each promise on the real artifact: open the Space, load the link,
   read back the post ID, render the file, run the check. The proof_of_work
   skill owns the mechanics.
3. Check the visible state matches the claim: badges, checklists, playable
   media, download links. Delivery is what Lee sees, not what ran behind
   the scenes.
4. Hand over the working link or attachment in the same message that says it
   is ready. Never announce readiness and make Lee go find it.
5. State what was not verified, plainly, in the same message.

Reply: delivered item with its link, verification evidence, unverified parts.
