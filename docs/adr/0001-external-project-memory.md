# ADR — Durable decision records instead of relying on AI conversation memory

- **Date:** 2026-11-15
- **Status:** Accepted
- **Scope:** Public, sanitized Home Lab documentation

## Context

AI assistants sometimes forget earlier decisions, repeat completed experiments or confidently recommend choices that were already ruled out. The project owner observed, with deliberate humor, that the assistant's memory can seem worse than that of a 53-year-old who already thought his own memory was poor when younger. This observation motivates a process improvement—not a judgement about the user's memory.

## Decision

Maintain **Architecture Decision Records (ADRs)** in version-controlled Markdown for significant decisions, including the context, alternatives, evidence, decision owner, consequences, status and conditions for reconsideration.

Before suggesting a change or repeating a test, the AI assistant should **read relevant accepted ADRs, experiment results, and current project status**. Store experiments and incidents in separate logs and repeatable commands in runbooks. If a decision changes, preserve prior history and explicitly supersede it. Don't write an ADR for every small command.

Do not commit secrets, private data or credentials. ADRs are durable reference material, **not automatic or infallible AI memory**; the assistant must actively consult them.

## Alternatives

- Rely on conversation memory: unreliable in practice.
- Keep only a large README: makes rationale difficult to trace.
- Versioned ADRs plus experiment logs/runbooks: **accepted**.

## Consequences

Adds modest upkeep but reduces repetition, protects project continuity and supports future public case studies.

## Reconsideration

Revise the process if documentation maintenance becomes disproportionate, while preserving external, auditable decision history.

## Publication constraint
Public records must include only generalizable and sanitized architecture; production endpoints, secrets and sensitive details remain private.
