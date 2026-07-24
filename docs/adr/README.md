[//]: # (TEMPLATE INSTRUCTIONS — delete this block before committing)
[//]: # (Profile: service)
[//]: # (Asset key: adr_index)
[//]: # (Destination: docs/adr/README.md)
[//]: # (Purpose: Index of all Architecture Decision Records for this service.)
[//]: # (How to use:)
[//]: # (  1. Copy this file to docs/adr/README.md in your service repository.)
[//]: # (  2. Replace every [placeholder] with real values.)
[//]: # (  3. Add one row to the table for every ADR you create.)
[//]: # (  4. Delete this instruction block.)
[//]: # (  5. Declare the path in your docs-manifest.yml under assets.adr_index.)

# Architecture Decision Records — [service-name]

This directory contains Architecture Decision Records (ADRs) for **[service-name]**.

An ADR records a significant architectural decision: the context that drove it, the options
considered, the choice made, and the consequences that followed. ADRs are append-only — once
a decision is accepted, only its status changes (e.g. to *superseded*). The reasoning behind
the original choice is preserved forever.

---

## Status legend

| Status | Meaning |
|---|---|
| **Draft** | Under discussion — not yet binding |
| **Accepted** | Adopted and in effect |
| **Superseded** | Replaced by a later ADR (link provided) |
| **Deprecated** | No longer relevant; kept for historical record |
| **Rejected** | Considered and declined |

---

## Decision index

| ID | Title | Status | Date | Author |
|---|---|---|---|---|
| [ADR-0001](adr-0001-[slug].md) | [Title of first decision] | Accepted | [YYYY-MM-DD] | [author] |

<!-- Add one row per ADR. Use sequential IDs: ADR-0001, ADR-0002, … -->
<!-- Title: short imperative phrase, e.g. "Use PostgreSQL as the primary datastore" -->
<!-- Keep the slug in the filename consistent with the title. -->

---

## Naming convention

```
adr-NNNN-short-title-slug.md
```

- `NNNN` — four-digit zero-padded sequence number (0001, 0002, …).
- `short-title-slug` — kebab-case summary of the decision topic.

**Examples**

```
adr-0001-use-postgresql-as-primary-datastore.md
adr-0002-adopt-event-driven-messaging-via-kafka.md
adr-0003-deprecate-legacy-rest-client.md
```

---

## When to write an ADR

Write an ADR whenever a decision:

- Affects the service's API surface, data model, or runtime behaviour.
- Introduces or removes a significant dependency.
- Changes a cross-cutting concern (auth, caching, observability, deployment strategy).
- Is contested — i.e. reasonable engineers could advocate a different choice.
- Will be hard or costly to reverse.

Trivial implementation details (variable naming, minor refactors) do **not** warrant an ADR.

---

## Process

1. Copy `adr-template.md` from `templates/service/adr/` to this directory.
2. Rename it following the convention above.
3. Fill in all sections.
4. Open a pull request targeting the repository's default branch.
5. Request review from the Engineering Manager and at least one peer.
6. Merge once accepted; update the index table above on the same PR.

---

## Related

- [Service README](../../README.md)
- [Runbook](../../runbook.md)
- Governance: [`ownership-policy.md`](https://github.com/Application-Management-Division/engineering-knowledge-platform_CSO/blob/main/ownership-policy.md)
