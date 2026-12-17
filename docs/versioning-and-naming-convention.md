# BioNode Versioning and Naming Convention

| Field | Value |
|---|---|
| Document | Versioning and Naming Convention |
| Version | v1.1 |
| Applies to | BioNode, all generations |
| Status | Released |
| Date | 2026-12-17 |
| Author | Gugan |

## 1. Purpose

Defines how every versioned item in the BioNode project is named and revised, so that no two axes share a version token and every artifact is individually traceable. This document is itself a controlled document and follows the rules below.

## 2. Core principle

Each axis is versioned independently. Items are tied together by reference (applicability), never by sharing a number. A document does not inherit the hardware's version; it states which hardware it governs. This is what lets a scope doc sit at v1.4 while the board it describes is still Rev A, with no conflict.

The second rule follows from the first: every axis uses a visibly different token shape, so a bare token is never ambiguous about which axis it belongs to.

## 3. Version axes

| Axis | Token shape | Examples | Where it appears |
|---|---|---|---|
| Product generation | V + integer | V1, V2 | product name, repo name, doc applicability |
| PCB board revision | Rev + letter | Rev A, Rev B | silkscreen, fab and assembly notes, schematic title block |
| Controlled document | v + decimal | v1.0, v1.1 | doc header, git tag or release |
| Firmware / software image | semver | 0.3.1, 1.2.0 | git tag, build banner |

No two shapes overlap: V plus integer, Rev plus letter, decimal, and three-part semver are each distinguishable on sight. That is deliberate and is the whole point of the scheme.

## 4. Rules per axis

### 4.1 Product generation

- Format: V followed by an integer, starting at V1.

- Bumps only for a new product generation or a re-architecture large enough to re-baseline the scope.

- Never carries a decimal. There is no "V1.5".

### 4.2 PCB board revision

- Format: Rev followed by an uppercase letter, starting at Rev A for the first fabricated build.

- Each respin that changes copper bumps the letter: A, B, C, and so on.

- Skip I, O, and Q, which read as 1 and 0.

- Marked on the silkscreen and recorded in the schematic and layout title block.

- Bare board (fabrication) and assembly (BOM and stuffing options) may be tracked as separate rev lines if you want to change a populate option without respinning copper. For this project a single board rev letter covering both is acceptable; split them only if the need arises.

- Build-maturity tags (Proto, EVT, DVT, PVT) are a separate vocabulary describing build intent. They annotate a build, they do not replace the rev letter.

### 4.3 Controlled document version

- Format: v followed by MAJOR.MINOR.

- 0.x while drafting and unreleased (0.1, 0.2, and so on).

- 1.0 at the first formal release or review.

- MINOR increments on every released change, which in practice is every merged PR.

- MAJOR stays at 1 for the life of a product generation. Bump to 2.0 only for a substantial rewrite or re-baseline of the document that warrants re-approval from scratch.

- Optional: add a PATCH digit (v1.1.1) for typo and formatting fixes that do not change meaning, if you want to separate trivial edits from substantive ones. Otherwise fold them into the next MINOR.

- Every controlled document carries the header block in Section 7 and the revision-history table in Section 8.

### 4.4 Firmware and software

- Format: semver MAJOR.MINOR.PATCH, applied with git tags.

- Each independently releasable image versions on its own line. The AP Linux image and the M33 real-time firmware are separate items and do not share a version number.

- Listed here for completeness. It follows the same decoupling as every other axis.

## 5. Applicability (effectivity)

- Every controlled document states an "Applies to" field naming the product generation and, where relevant, the board revisions it governs. Example: "Applies to: V1, board Rev A and later".

- Documents and hardware are kept aligned by this reference, not by matching version numbers.

- When a document is re-baselined for a new product generation, it starts a fresh version line at v1.0 under the new applicability. In practice this is a new document (for example the V2 scope doc), and the V1 document is frozen at its final version.

## 6. Change control

- Each change to a released controlled document goes through a git PR and merge. This is the project's equivalent of an engineering change order.

- The merge and release tag is the approval step and freezes that version.

- The revision-history table records version, date, author, a summary of the change, and the reason for it.

- Drafts (0.x) and optional patch-level fixes may skip the formal PR to reduce friction. Anything that moves a requirement or a scope boundary goes through PR.

- Branch naming for controlled document PRs follows `bionode<gen>-<doc>-<version>` (for example, `bionodeV1-scope-v1.1`).

## 7. Document header block (template)

Place at the top of every controlled document:

```markdown
| Field | Value |
|---|---|
| Document | <title> |
| Version | v1.0 |
| Applies to | V1, board Rev A and later |
| Status | Draft | Released | Superseded |
| Date | YYYY-MM-DD |
| Author | <name> |
```

## 8. Revision history table (template)

Place at the bottom of every controlled document:

```markdown
| Version | Date | Author | Change | Reason |
|---|---|---|---|---|
| v1.0 | YYYY-MM-DD | <name> | Initial release | First baseline |
```

## 9. Quick reference

| String | Meaning |
|---|---|
| BioNode V1 | Product generation 1 |
| BioNode V1, Rev A | First fabricated board build of V1 |
| BioNode V1, Rev B | Second board spin of V1 (the Rev B respin) |
| BioNode V1 Scope v1.0 | First release of the V1 scope document |
| BioNode V1 Scope v1.1 | Next scope-doc release, same product and board |
| BioNode V2 Scope v1.0 | Scope document re-baselined for product generation V2 |
| `bionodeV1-scope-v1.1` | PR branch for updating the V1 scope doc to v1.1 |

## 10. Applying this to existing documents

- Adopt the Section 7 header block and Section 8 revision table in each existing controlled doc as that doc's next release.

- Sweep existing docs for legacy mixed tokens. In the scope doc, R-11's "V1.1 rev-B spin" should read "Rev B spin", since that risk is about the board, not the document or the product generation.

- Tag the current scope doc as "BioNode V1 Scope v1.0" at its first release under this convention.

## Revision history

| Version | Date | Author | Change | Reason |
|---|---|---|---|---|
| v1.0 | 2026-12-16 | Gugan | Initial release | First baseline of the project versioning convention |
| v1.1 | 2026-12-17 | Gugan | Added PR branch naming convention (`bionode<gen>-<doc>-<version>`) in Section 6 and Section 9 | Standardize git branch names for controlled document PRs |
