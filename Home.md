Execution board: https://github.com/dlworrell/AES/issues/13

Project log: https://github.com/dlworrell/AES/discussions/14

# AES: purpose, local work and delivery phases

**Current work gate: Phase 2 of 5 — Engineering foundation.**
Current phase is the first gate still requiring evidence. Implemented capabilities beyond that gate remain recorded in the source; this is not a percentage-of-code estimate or a new AES certification.

## Purpose and authority

Owns normative engineering standards and required evidence for the Catalyst ecosystem.

Owner repository: [dlworrell/AES](https://github.com/dlworrell/AES). Catylist inventory class: **authority**. Repository code/specifications/ADRs remain authoritative; Wiki and Discussions are coordination views.
Purpose source: [README at the inspected revision](https://github.com/dlworrell/AES/blob/2a29348533bbc29f9e645c45316bcce33d75ae0c/README.md), Git blob `c01177cddf271de43c8d5f11ddc89fffd78b8eae`.

## Phase graph

```mermaid
flowchart LR
  P1["1. Purpose and scope"]
  P2["2. Engineering foundation"]
  P3["3. Bounded implementation"]
  P4["4. Verification and recovery"]
  P5["5. Release and operation"]
  P1 --> P2 --> P3 --> P4 --> P5
  classDef done fill:#d7f5dd,stroke:#257d3e
  class P1 done
  classDef active fill:#fff1b8,stroke:#9d6b00
  class P2 active
```

## Phase exit evidence

| Phase | Evidence needed to clear the gate | Current disposition |
|---|---|---|
| 1. Purpose and scope | Source-backed purpose, ownership, bounded scope and unresolved mission decisions recorded | Observed in the linked source |
| 2. Engineering foundation | Repository identity/manifest, adopted applicability, verified publication, useful CI and traceable local work | Open: reconcile the repository-specific gaps below |
| 3. Bounded implementation | One supported vertical slice and reproducible build/use contract | Retain existing implementations; reconcile the selected slice's evidence |
| 4. Verification and recovery | Functional/negative/security evidence, provenance and restore/rollback exercise | Open until exact-subject evidence is linked |
| 5. Release and operation | Owning release decision, supported limits and durable operating documentation | Not inferred from a passing build or this planning record |

## Next bounded work

- [ ] **1. Prepare a field-by-field AES-003 manifest/back-pointer decision table, retaining Draft status until accepted.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **2. Add one minimal valid manifest fixture and three bounded invalid fixtures with expected diagnostics.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **3. Map one native-code scope to the exact AES-SEC-001/002 requirement revisions and record justified applicability or gaps.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

## Existing repository work

- [#3: Define AES repository manifest standard](https://github.com/dlworrell/AES/issues/3) — retain this issue and its acceptance criteria.
- [#2: Define AES Project Zero standard](https://github.com/dlworrell/AES/issues/2) — retain this issue and its acceptance criteria.
- [#1: Record Project Zero naming and lineage considerations](https://github.com/dlworrell/AES/issues/1) — retain this issue and its acceptance criteria.

## Coordination and updates

Use Issues for executable tasks and defects; use Discussions for purpose clarification, decisions under review and progress explanations; use the Wiki as the maintained navigation and evidence index. Link existing specifications and ADRs instead of copying competing normative text.
Update this record after a verified source change, not merely after a chat claim. Record the exact PR/merge, test or artifact, current phase and next work gate. Preserve human-owned priorities and historical source links.
Donovan reviews/approves from iOS. Agents produce verified commits and complete authorized merges. No desktop, Working Copy or second signing pass is a dependency for agent-created work.

PM method: the requested Dropbox Senior Project Manager prompt, applied to the repository's actual stack and source. Its website-specific framework examples are not imposed on these projects.
