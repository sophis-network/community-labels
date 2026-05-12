# Governance

This document describes how decisions are made about the contents of `labels.md`. The goal is to keep the vocabulary small, stable, and useful, without any single party (especially the Sophis core team) having decisive authority.

## Decision-making body

Decisions are made by the maintainers listed in `MAINTAINERS.md`. The Sophis core team is **not** on that list and has **no role** in label decisions.

## Process for adding a label

1. **Open a Pull Request** that:
   - Adds a row to the canonical labels table in `labels.md`.
   - Bumps the version in the heading and adds a changelog entry.
   - Includes a separate paragraph in the PR description with rationale.
2. **Rationale must address all of:**
   - **What the label means**, in one sentence. If the meaning needs more than a sentence, the label is probably too broad.
   - **Why it cannot be expressed by existing labels**, including the `others` fallback. "Use `others`" is the default — a new label needs to clear a real bar.
   - **At least three real, distinct organizations** that would plausibly use this label and that would not be well-served by an existing label. Real means publicly identifiable; "an NGO somewhere" does not count.
   - **Whether the proposed label overlaps existing labels**, and if so, how a publisher should choose. Vague overlap ("could apply to many things") is a red flag.
3. **Review period:** at least 14 calendar days from PR open, even if all current maintainers approve sooner. The window exists so community members who watch the repo can raise objections.
4. **Approval threshold:**
   - At least 2 maintainer approvals, OR if there are fewer than 2 maintainers, the sole maintainer plus 14 days with no substantive objection from any subscriber to the repository.
   - No active maintainer NACK (explicit rejection).
5. **Merge** updates the version, the changelog, and the canonical table in one commit.

## Process for renaming a label

Renames are **strongly discouraged** because they break consumers that pin specific labels. If a rename is unavoidable (e.g., the original label was confusing or factually misleading):

1. Add the new label with the same description as the existing one.
2. Mark the existing label `deprecated` in the table with a pointer to the new label.
3. Wait **one full version cycle (≥ 1 year, or ≥ 1 major release of the parent Sophis spec)** before removing the deprecated label.
4. Document the rename and deprecation timeline in the changelog.

Two labels for the same concept must not coexist as canonical for more than the deprecation window.

## Process for removing a label

Removal happens in two cases:

- **Deprecation tail expired** (a label was previously renamed and the deprecation window has passed). Removal is procedural.
- **The label is no longer useful** (no real organizations adopt it, the cluster collapsed, or it was a mistake to add in the first place). This requires:
  - PR with rationale showing zero or near-zero adoption over at least 1 year.
  - 28-calendar-day review window.
  - Same approval threshold as adding (2 maintainers or 1 + 14d silence).
  - Changelog entry noting the removal and rationale.

A removed label MAY be re-added later via the standard add process.

## Process for resolving disputes

If two maintainers disagree about a PR after the review period:

1. The disagreement is documented in the PR thread.
2. The submitter may revise and re-open, or withdraw.
3. If no maintainer is willing to merge after 30 days of inactivity, the PR closes as "no consensus" and the author may reopen no sooner than 6 months later with new information.

There is no escalation path to the Sophis core team. The core team is not the tiebreaker.

## What is explicitly out of scope

Maintainers do **not**:

- Adjudicate whether a specific organization is "really environmental" or "really educational." Labels describe *categories of work*, not endorsements of specific organizations.
- Maintain or curate a list of approved organizations, approved wallet addresses, or approved domains. This repository contains *labels*, not *recipients*.
- Verify `.well-known/sophis-wallet.json` files. Verification is the consumer's responsibility (see `SIPS/SIP-6-WALLET-VERIFICATION.md` in the main Sophis repository).
- Operate dashboards, indexers, or wallet software. Tools that consume the vocabulary are operated by their own teams under their own governance.
- Represent or speak for the Sophis core team or the Sophis Project.

## License of contributions

By submitting a Pull Request to this repository, the contributor agrees that their contribution is dedicated to the public domain under CC0 1.0 Universal (see `LICENSE`).

## Amendments to this document

Changes to `GOVERNANCE.md` itself follow the same process as adding a label, with the additional requirement of a **28-calendar-day review window** (twice the label-addition window) and unanimous maintainer approval (rather than 2-of-N). The intent is to make governance changes harder than label changes.
