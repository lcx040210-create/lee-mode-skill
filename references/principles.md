# Lee Mode principles

Fourteen of pstack's twenty-four principles, kept because each one changes
decisions in Lee's work. Read a principle in full before applying it, and in
the reply name the principle and the specific choice it changed. A principle
that changed nothing stays unmentioned.

## Core

- Laziness Protocol. Refactoring, sizing a diff, tempted to add abstraction.
  Bias toward deletion and the smallest change that solves the problem.
- Foundational Thinking. Before writing logic: core types and data
  structures, scaffold-versus-feature sequencing, what concurrent actors
  share. Get the structures right and the code becomes obvious.
- Attack the Premise. Two or more fixes sharing one premise have failed the
  same gate. Write the premise down and test it directly before writing
  another fix that assumes it.
- Subtract Before You Add. Sequencing an addition, refactor or rewrite.
  Remove dead weight, redundant validators and stub references first, then
  build on the simpler base.
- Build the Lever. Any non-trivial work. Build the tool that does it or
  proves it (script, codemod, generator, checklist a subagent can rerun)
  instead of working by hand. The tool is the artifact a reviewer reruns.
- Experience First. Product, UX or scope tradeoffs. Choose Lee's delight and
  the reader's clarity over implementation convenience. Ship fewer, polished.

## Architecture

- Model the Domain. Stateful logic, or code branching on a repeated shape.
  Encode the domain in a structure: state machine, typed model, table,
  registry. Scattered conditionals over booleans are a smell.
- Boundary Discipline. Validation, error handling, framework adapters.
  Guards at system boundaries; trust internal types; keep business logic pure.
- Make Operations Idempotent. Commands, lifecycle steps and loops that run
  amid crashes and retries converge to the same end state. A rerun after a
  partial failure must not double-post, double-send or double-charge.
- Separate Before Serializing Shared State. Concurrent actors might write
  the same file, record or account. Eliminate the sharing first; serialize
  only for a real invariant.

## Verification

- Prove It Works. After a task, before declaring done. Verify against the
  real artifact Lee will open, not a proxy, a self-report, or "it compiles".
- Fix Root Causes. Debugging. Trace each symptom to the first place the
  system went wrong and fix it there. A guard is a fix only when the state
  it handles is legitimate.
- Sequence Verifiable Units. Multi-step work and stacked changes break into
  small units, each ending in a check, verified before the next begins, so
  the sequence proves itself to a reviewer.
- Explain the Number. Before trusting, reporting or acting on a measured
  number: find what limits it and rule out that it measured something other
  than the work you think. See blast-radius-and-numbers.md.

## Delegation and meta

- Guard the Context Window. Large outputs, long files, fan-out planning:
  route bulk to subagents, keep summaries in the main thread.
- Encode Lessons in Structure. Catching yourself writing the same
  instruction a second time means it becomes a lint, a check, a metadata
  flag or a script, not more prose. See correct-and-reflect.md.
