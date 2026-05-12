# Maintainers

This repository is community-maintained. Maintainers are volunteers from the Sophis community whose role is to review Pull Requests against `labels.md`, run the governance process described in `GOVERNANCE.md`, and keep `labels.md` and the version metadata in sync.

The Sophis core team is **not** on this list and has no merge authority. The core team is not consulted on label decisions.

## Current maintainers

| Name / handle | Role | Since | Public key (optional) |
|---|---|---|---|
| _(none yet — repository is in template state until the first maintainer volunteers)_ | | | |

## Becoming a maintainer

Open an Issue titled `maintainer: volunteer <your handle>` describing:

- Your prior involvement in the Sophis community or in adjacent open-source / civic-tech work (no minimum required).
- Why you want to maintain the labels vocabulary.
- Whether you commit to reviewing PRs and Issues within a reasonable response time (no formal SLA; the practical expectation is "responsive enough that PRs do not rot for months").

Existing maintainers, if any, will respond. If there are no existing maintainers, the first volunteer becomes maintainer by self-declaration via PR — there is no permission to grant. The Sophis core team has no role in this decision.

## Conflict-of-interest expectations

Maintainers may themselves be operators of organizations that use the vocabulary. That is fine. Maintainers should **recuse from format-review of PRs that directly affect their own organization's preferred label** — e.g., if a maintainer's project would benefit from a new label being added, another maintainer should be the merging reviewer. If only one maintainer is available, the PR is open for community comment for an extra 14 calendar days before merge.

Maintainers are not paid by the Sophis core team or by any of the organizations using the vocabulary. If a future funding source for maintainer time emerges (community grant, donor-funded stipend), it must be disclosed in this file alongside the maintainer's row.

## Resigning

Open a PR removing your row from this file. No notice period, no explanation required. The remaining maintainers should be informed in the PR thread so they know the roster shrunk.

## Removing an inactive maintainer

If a maintainer becomes unresponsive (no PR review activity for 90 days, no Issue response for 30 days, no equivalent communication on a public channel), the remaining maintainers may open an Issue proposing removal. Decision is by simple majority of remaining maintainers. If there is only one other maintainer, that maintainer decides unilaterally with a 14-day community-comment window.

If **all** maintainers become inactive simultaneously, the repository falls back to community self-organization: anyone may open an Issue proposing themselves as new maintainer, and if no Sophis-community objection emerges within 30 days, the volunteer self-merges into this file. The Sophis core team will not intervene to appoint maintainers.

## What maintainers do

- Review PRs against `labels.md` for adherence to the criteria in `GOVERNANCE.md`.
- Merge PRs that meet the criteria and the review window has elapsed.
- Decline PRs that fail the criteria, with a written reason in the PR thread.
- Triage Issues; close stale or off-topic Issues.
- Update this file when the maintainer roster changes.
- Cut a new tagged release (`vN.M`) when `labels.md` is updated, so consumers can pin.

## What maintainers do not do

- Adjudicate whether a specific organization is "really" in a given category. Labels describe categories of work, not endorsements.
- Maintain or curate any list of organizations, wallet addresses, or domains.
- Verify `.well-known/sophis-wallet.json` files. That is the consumer's responsibility, governed by the v1 specification in `SIPS/SIP-6-WALLET-VERIFICATION.md` of the main Sophis repository.
- Speak for the Sophis core team or the Sophis Project.
- Solicit donations to any address.
- Operate dashboards, indexers, or wallet software that consumes the vocabulary. Those are separate efforts under separate governance.
