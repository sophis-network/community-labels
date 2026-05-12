# Contributing

Thank you for considering a contribution. This document covers the mechanics of opening a Pull Request. For the substantive criteria a label proposal must meet, see `GOVERNANCE.md`.

## Scope of contributions accepted

This repository accepts contributions of three kinds:

1. **Changes to `labels.md`** — adding, renaming, deprecating, or removing a recommended label.
2. **Editorial improvements** — typo fixes, clarifications, formatting consistency in existing files. These are merged without the 14-day window if all maintainers approve.
3. **Governance changes** — changes to `GOVERNANCE.md`, `MAINTAINERS.md`, or this file. These follow the stricter process described in `GOVERNANCE.md`.

Pull Requests outside this scope (e.g., adding lists of organizations, adding wallet addresses, adding dashboard code) are out of scope and will be closed with a pointer to the right destination (your own repository, the `green-miner-pledge` repository, or the relevant main Sophis repository).

## Pull Request format

1. **Branch from `main`.** Use a short descriptive branch name (e.g., `add-disaster-relief`, `deprecate-research`).
2. **One change per PR.** Combining multiple label changes makes review harder. If you have multiple ideas, open multiple PRs.
3. **Update the changelog at the bottom of `labels.md`.** Include the new version number, date, and a one-line summary.
4. **Bump the version number in the `labels.md` heading.** Use semantic versioning: patch for editorial / wording fixes, minor for label additions, major for renames or removals.
5. **PR description must include** (for label changes):
   - What the label means, in one sentence.
   - Why existing labels (including `others`) do not adequately cover the case.
   - At least three named, publicly identifiable organizations that would use the label.
   - Any overlap with existing labels and disambiguation guidance.

## Developer Certificate of Origin (DCO)

Every commit must be signed off, certifying that you have the right to contribute the change under CC0 1.0 Universal (this repository's license). Add `Signed-off-by:` to each commit:

```
git commit -s -m "Add disaster-relief label"
```

This appends a line like `Signed-off-by: Your Name <your.email@example.com>` to the commit message. The full DCO text is at <https://developercertificate.org/>; signing certifies the points listed there.

PRs without DCO signoff will be asked to amend before review.

## Review timing

- **Label additions and removals:** at least 14 calendar days from PR open, regardless of how fast maintainers approve.
- **Editorial fixes:** merged as soon as approved.
- **Governance changes:** 28 calendar days, unanimous maintainer approval (see `GOVERNANCE.md`).

If a PR sits with no maintainer activity for 60 days, the author may comment to request attention. If still no response in 30 more days, the PR is closed and the author may reopen later. This is not a hostile policy — it is recognition that volunteer maintainers may be unavailable.

## Code of conduct

There is no formal code of conduct file in this repository. The expectation is straightforward: discuss labels, not people. Disagree about the merits of a proposed label freely; do not attack the proposer or their organization. Maintainers may close threads that devolve into personal attacks.

## License of your contribution

By opening a Pull Request, you agree that your contribution is dedicated to the public domain under CC0 1.0 Universal. See `LICENSE`.
