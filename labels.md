# Recommended category labels

Version: **v0.1** (initial template state — first ratified version will be `v1.0`)

Last updated: 2026-05-12

This file lists the labels that the community-maintained vocabulary recommends for the `categories` field of `.well-known/sophis-wallet.json` entries. Each label is case-sensitive lowercase ASCII, hyphen-separated, no spaces, no underscores, no Unicode.

## Canonical labels

| Label | Description | Examples of organizations that fit |
|---|---|---|
| `environmental` | Direct environmental action: conservation, reforestation, ecosystem restoration, biodiversity, pollution reduction, land protection. | A reforestation nonprofit, a marine protection trust, a wildlife corridor land-acquisition fund. |
| `climate` | Specifically focused on climate-change mitigation or adaptation: carbon removal, renewable energy deployment, climate science, climate-policy advocacy. Distinct from `environmental` because climate work often does not map to a single ecosystem and may be policy- or technology-centric. | A carbon-removal R&D fund, a climate-litigation legal defense group, a renewable-energy access nonprofit. |
| `education` | Schools, scholarships, learning platforms, educational content, libraries, teacher training. | A scholarship fund, a free online learning platform, a public-library digitization project. |
| `open-source` | Free and open-source software development, open hardware, open data, open standards. Includes general-purpose FOSS infrastructure (not Sophis-specific). | A FOSS project maintainer collective, a Linux distribution foundation, an open-data civic-tech group. |
| `healthcare` | Medical care, public health, disease research, mental health, access to medicines, healthcare workforce training. | A community clinic, a vaccine equity nonprofit, a rare-disease research foundation. |
| `humanitarian` | Direct humanitarian aid: food, shelter, refugee support, conflict relief, anti-poverty programs. Distinct from `disaster-relief` because humanitarian work is often chronic rather than tied to a specific event. | A food bank network, a refugee resettlement organization, a homelessness service nonprofit. |
| `science` | Scientific research not specifically tied to climate, healthcare, or another listed category: basic research, science communication, open scientific tooling, citizen science. | A basic-research foundation, an astronomy outreach nonprofit, a science-journalism collective. |
| `animal-welfare` | Animal rescue, shelter, anti-cruelty advocacy, wildlife rehabilitation (when distinct from ecosystem conservation). | An animal shelter, a wildlife rehab center, a farmed-animal welfare advocacy group. |
| `disaster-relief` | Emergency response to specific disasters: earthquakes, floods, wildfires, conflict displacement, pandemics. Time-bounded response work, distinct from chronic `humanitarian` aid. | A wildfire emergency-fund, an earthquake-response medical team, a flood-recovery rebuilding fund. |
| `others` | Anything that does not fit the above. Use freely when no listed label applies; this is the explicit fallback, not a failure case. | A label-resistant project, an emerging cause not yet recognized as a category, a niche or hybrid focus. |

## Usage notes

- A wallet may declare **multiple labels**. A reforestation project that also does climate-policy advocacy may use `["environmental", "climate"]`. Order is not significant.
- `others` is always valid. There is no penalty for using it.
- Labels are **lowercase ASCII with hyphens**. `Environmental`, `ENVIRONMENTAL`, `env`, `eco`, `ambiental` are not recognized by tools that follow this vocabulary — they would be treated as `others` (or simply unrecognized).
- The vocabulary is **deliberately small**. The intent is to give dashboards a few high-traffic buckets to aggregate, not to capture every possible cause. If your work spans two listed labels, use both. If it spans none, use `others`.
- The vocabulary is **not stable across major versions**. Labels may be added, renamed (with deprecation), or removed across `vN.0` versions. Consumers should pin to a specific version (via Git tag) and treat unrecognized labels as `others`.

## Proposing changes

See `GOVERNANCE.md`. Summary: open a Pull Request, include rationale showing the proposed label clusters a non-trivial number of real organizations and is not adequately covered by an existing label, wait for maintainer review.

## Changelog

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-05-12 | Initial template state with 10 labels (`environmental`, `climate`, `education`, `open-source`, `healthcare`, `humanitarian`, `science`, `animal-welfare`, `disaster-relief`, `others`). Not ratified — awaiting first maintainer and first round of community review before `v1.0`. |
