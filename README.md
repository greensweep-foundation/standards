# GreenSweep Standards

Two open specifications for routing money to good ends without lying about it.

This repository is published by [GreenSweep](https://thegreensweep.org) — a small, pre-launch, attention-to-impact platform — on the theory that the cheapest way to be trusted is to let people check. We are not a charity, we do not solicit donations, and we have, as of this writing, moved a grand total of nothing. We publish these standards now anyway. A map drawn before the journey is at least honest about the territory it has not yet seen.

## The standards

| Standard | What it is | Status |
|---|---|---|
| [**Impact Receipt & Public Ledger**](./impact-receipt-standard.md) | A verifiable, hash-chained record that money actually reached a project. Ships with a reference verifier. | Implementable draft (`0.1`) |
| **Allocation Authority** *(forthcoming)* | A pattern for letting people *direct* pre-committed corporate funds without donating. | Held pending legal review — not yet published |

Right now this repo publishes the **Impact Receipt** standard — the one with running code behind it. The **Allocation Authority** standard (a pattern for directing pre-committed corporate funds) is drafted but deliberately held back until counsel has cleared the mechanism it describes. We would rather publish it a few weeks late than publish a money-movement spec we are not yet cleared to ship — which is, after all, the entire personality of this organisation.

## Why publish at all

Because "trust us" is not a transparency strategy, and because the [International Aid Transparency Initiative](https://iatistandard.org/) (1,500+ publishers) and [Open Collective](https://opencollective.com/) already proved that an open standard beats a closed dashboard for credibility in this space. We would like to be interoperable with the serious institutions without becoming charity-shaped ourselves. The Impact Receipt standard threads exactly that needle.

## What you can do with these

- **Use them.** The Impact Receipt format and verifier are yours under permissive licenses. Route your own money, prove it your own way.
- **Break them.** Open an issue. A standard that cannot survive an argument is not a standard, it is a wish.
- **Ignore the parts that don't apply.** Most projects need the receipt and not the voucher. That is fine.

## Licenses

- Specification text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Reference verifier code: Apache-2.0

## Provenance, in the interest of the above

Written by Byron Fuller and Hiram Powers-Heaven, with extensive AI assistance and the occasional borrowed metaphor from people who were doing participatory allocation while we were still in school. Amended by the only process we trust: read, dispute, decide, ship.
