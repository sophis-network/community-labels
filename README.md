# Sophis Community Labels

A community-maintained recommended vocabulary of category labels for the `categories` field of Sophis self-attestation files (`.well-known/sophis-wallet.json`, see [`SIPS/SIP-6-WALLET-VERIFICATION.md`](https://github.com/sophis-network/Sophis/blob/main/SIPS/SIP-6-WALLET-VERIFICATION.md) in the main Sophis repository).

This repository is **community-operated.** It is not maintained by, hosted by, or endorsed by the Sophis core team. Following the vocabulary is opt-in for publishers and opt-in for verifiers. A label being on or off this list carries no protocol-level meaning and does not constitute endorsement of any address that uses it.

---

## What this is

When an organization publishes a `.well-known/sophis-wallet.json` file declaring one or more Sophis wallet addresses (per the format defined in `SIPS/SIP-6-WALLET-VERIFICATION.md` of the main repository), the file may include a `categories` field on each address — a free-form array of tags that describes the kind of work that address funds.

The Sophis protocol does not validate or curate the contents of that field. The core team does not adjudicate which labels are "valid." But if every organization invents its own labels, the result is `"environmental"` vs `"Environmental"` vs `"env"` vs `"ecology"` vs `"ambiental"` — different strings that mean roughly the same thing, making it harder for dashboards, wallets, and donors to filter or aggregate consistently.

This repository is the community's answer to that fragmentation:

- A small, deliberately conservative list of **recommended canonical labels** (in [`labels.md`](labels.md)).
- An explicit `others` fallback for everything that does not fit the list.
- A documented process for proposing new labels, removing obsolete ones, and resolving disputes — handled by community maintainers via Pull Request.

Publishers who follow the recommended vocabulary make their attestation files easier to consume. Publishers who do not are equally valid at the protocol level — verifiers may recognize any label, or none.

## What this is not

- **Not a Sophis core team initiative.** The core team does not operate this repository. The Sophis Operational Boundaries Statement explicitly excludes curating donation address lists, validating recipient identities, or maintaining authoritative category enums.
- **Not authoritative.** A label appearing in this list grants no special status to any wallet address that uses it. Dashboards, wallets, and verifiers are free to recognize this vocabulary, recognize a subset, recognize a superset, or ignore it entirely.
- **Not a verification or due-diligence service.** Whether an organization actually does environmental work, education, etc. is the verifier's question to answer using whatever sources they prefer (the organization's website, third-party audits, national charity registries). This repository only standardizes the *label string*, not the *underlying claim*.
- **Not a registry of organizations.** This repository does not list organizations, wallet addresses, or signatories. It lists *labels*. Organizations declare which labels apply to them in their own `.well-known/sophis-wallet.json` files, hosted on their own domains.
- **Not on-chain.** Nothing in this repository is encoded in Sophis consensus. It is plain markdown text consumed off-chain by tools that opt in to use it.

## How to use the vocabulary (publishers)

When filling in the `categories` array of an entry in your `.well-known/sophis-wallet.json`, pick one or more labels from [`labels.md`](labels.md). Labels are case-sensitive lowercase ASCII with hyphens (no spaces, no underscores, no Unicode). Multiple labels per address are allowed:

```json
{
  "address": "sophis:q...",
  "purpose": "donations",
  "categories": ["environmental", "climate"]
}
```

If no label fits, use `others`. Do not invent new labels in the `categories` array if you want consumers that follow this vocabulary to recognize the entry — instead, open a Pull Request here proposing the new label (see [`GOVERNANCE.md`](GOVERNANCE.md)).

## How to consume the vocabulary (dashboards / wallets / explorers)

Read [`labels.md`](labels.md). Pin the version (via Git tag or commit hash) you decide to support. Treat labels not in your pinned version as `others`. Do not present the vocabulary as "official Sophis approved categories" — it is community guidance, not project endorsement.

## How to propose changes

See [`GOVERNANCE.md`](GOVERNANCE.md) for the full process. In short:

1. Open a Pull Request with the proposed change in [`labels.md`](labels.md).
2. Include a one-paragraph rationale: what the label means, why it cannot be expressed by existing labels, examples of organizations that would use it.
3. Maintainers review against the documented criteria.
4. Decision is recorded in the PR thread and the changelog at the bottom of [`labels.md`](labels.md).

The bar is intentionally conservative: a new label should describe a *category of work* that meaningfully clusters together a non-trivial number of organizations, not a single project or a synonym of an existing label.

## Governance summary

- Maintainers are **not** members of the Sophis core team. The core team does not have merge authority on this repository.
- Maintainers are recruited by self-declaration (see [`MAINTAINERS.md`](MAINTAINERS.md)).
- Decisions are made by maintainer consensus, with public PR discussion as the audit trail.
- This repository is licensed CC0 1.0 Universal — public domain, fork freely.

## Relation to other Sophis community resources

- [`green-miner-pledge`](https://github.com/sophis-network/green-miner-pledge) — independent repository where miners voluntarily declare they use the `--donate-to` flag for a stated cause. Uses the vocabulary defined here for its category column.
- `SIPS/SIP-6-WALLET-VERIFICATION.md` in the main Sophis repository — the v1 specification for the `.well-known/sophis-wallet.json` self-attestation format. This labels repository is referenced from §3.2 of that spec.

## License

CC0 1.0 Universal. See [`LICENSE`](LICENSE).
