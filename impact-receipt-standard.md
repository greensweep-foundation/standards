# The Impact Receipt & Public Ledger Standard

**Version:** 0.1.0 — DRAFT
**Status:** Working draft. Stable enough to implement, unstable enough to change under you without warning.
**Editors:** Byron Fuller, Hiram Powers-Heaven (GreenSweep)
**License:** Spec text under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); reference verifier code under Apache-2.0.
**Canonical home:** `github.com/greensweep-foundation/standards` (proposed)

---

## Before you read any further

This is a "standard" published by two people and a great deal of borrowed compute, for a platform that — at the time of writing — has routed approximately **zero dollars** to approximately **zero mangroves**. We are aware of how this looks. Publishing a public-ledger standard before you have a public ledger worth auditing is a bit like printing the menu before lighting the stove.

We do it anyway, for one reason: the entire premise of GreenSweep is that you should be able to *check our work* rather than trust our adjectives. A receipt you cannot verify is a press release with better typography. So we are writing down, in advance and in the open, exactly what a verifiable receipt is — partly so others can use it, and mostly so that when we inevitably cut a corner, the corner is visible from space.

If you are a regulator, an auditor, or a competitor: welcome. The interesting parts are §4 (the hash chain) and §7 (the honesty rules). The rest is plumbing.

---

## 1. Scope

This standard defines:

1. The **Impact Receipt** — a machine-readable record that a specific amount was routed to a specific verified project in a specific period.
2. The **Public Ledger** — the append-only, hash-chained sequence of receipts that anyone may read and independently verify.
3. The **public feed** — how the ledger is served over HTTP.
4. An **IATI crosswalk** — how a receipt maps onto the International Aid Transparency Initiative standard, for institutions that already speak that dialect.
5. The **honesty rules** — the non-negotiable constraints on what a receipt may and may not claim.

### Non-goals

- This standard does **not** describe how money is earned, matched, or moved. It describes how the *result* is recorded and proven.
- It is **not** a charity-reporting format. We are deliberately not charity-shaped (see §6). It is interoperable with charity formats; it is not one.
- It does **not** require you to use GreenSweep, Supabase, or any of our other regrettable infrastructure choices. The receipt is just JSON and a hash. Bring your own everything.

### A note on the words MUST and SHOULD

We use [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) keywords (MUST, SHOULD, MAY) for the normative bits. When we are being normative we will sound like a tax form. This is intentional and we apologise to nobody.

---

## 2. Terminology

- **Receipt** — one record of one routing event (or one period's aggregate disbursement to one project).
- **Ledger** — the ordered, append-only set of receipts.
- **Disbursement** — money actually leaving the pool toward a project operator. A receipt MUST correspond to a real disbursement row, not an estimate, an intention, or a vibe.
- **Period** — the allocation window a receipt belongs to.
- **Verifier** — any program that re-computes the hash chain and confirms it is intact. We ship one; yours is just as valid.

---

## 3. The Receipt object

A receipt is a JSON object. Required fields:

```json
{
  "schema": "greensweep.impact-receipt/0.1",
  "id": "rcpt_01J9Z3K8QX",
  "seq": 4412,
  "period_id": "2026-Q3",
  "project": {
    "id": "ph-aklan-bakhawan",
    "name": "Bakhawan Eco-Park Mangrove Restoration",
    "region": "Aklan, Philippines",
    "verifier_pathway": "ZSL EMR methodology"
  },
  "amount_minor": 12740000,
  "currency": "EUR",
  "kind": "period_disbursement",
  "status": "transferred",
  "transferred_at": "2026-09-30T16:00:00Z",
  "prev_hash": "sha256:9f2c…a1",
  "hash": "sha256:4e7b…c9"
}
```

| Field | Type | Rule |
|---|---|---|
| `schema` | string | MUST be the versioned schema identifier. |
| `id` | string | Opaque, stable, unique. |
| `seq` | integer | Monotonic position in the ledger. MUST increase by exactly 1. |
| `period_id` | string | The allocation period. |
| `project` | object | `id`, `name`, `region` required. `verifier_pathway` SHOULD be present and SHOULD lean on track record, not credentials we can't afford (per house policy). |
| `amount_minor` | integer | Amount in minor units (cents). Integers only. No floats. Floats are how you end up routing €0.30000004. |
| `currency` | string | ISO 4217. |
| `kind` | enum | `period_disbursement` \| `direct_allocation`. |
| `status` | enum | `calculated` \| `approved` \| `transferred` \| `failed`. Only `transferred` may be presented to the public as money that moved. |
| `transferred_at` | string\|null | RFC 3339. Null until actually transferred. |
| `prev_hash` | string | Hash of the previous receipt. See §4. |
| `hash` | string | Hash of this receipt. See §4. |

### PII: there is none, and that is load-bearing

A receipt MUST NOT contain a user's email, full name, phone number, or any field that resolves to a natural person. Where a human is referenced at all, the label resolves per §7. The ledger is public; design it as though it is, because it is.

---

## 4. The hash chain (the part that matters)

The ledger is a hash chain. Each receipt commits to the one before it, so the sequence cannot be reordered, edited, or quietly amended after the fact without the chain visibly breaking. This is the whole point. Everything else is garnish.

### 4.1 Canonicalisation

Before hashing, a receipt MUST be serialised with [JCS (RFC 8785)](https://www.rfc-editor.org/rfc/rfc8785) canonical JSON, **excluding** the `hash` field itself (you cannot hash a thing that contains its own hash; that way lies recursion and madness).

### 4.2 Computing the hash

```
hash(n) = SHA-256( prev_hash(n) || JCS(receipt(n) without "hash") )
```

- The genesis receipt (`seq: 0`) uses `prev_hash = "sha256:" + SHA-256("greensweep-genesis")`.
- `prev_hash(n)` MUST equal `hash(n-1)`.
- Hashes are lowercase hex, prefixed `sha256:`.

### 4.3 Verifying the chain

A verifier walks the ledger from genesis and, for each receipt, recomputes the hash and checks three things:

1. `seq` increased by exactly 1.
2. `prev_hash` equals the prior receipt's `hash`.
3. The recomputed hash equals the stored `hash`.

If any check fails, the verifier MUST report the `seq` at which it broke and stop. Our own implementation renders this as the cheerful sentence **"Tamper detected — verified N receipts before a mismatch."** We hope you never see it. We will deserve it if you do.

> **On not over-claiming:** this is a hash chain, not a blockchain, and absolutely not "immutable." A sufficiently motivated party with write access to the whole feed can re-mint the entire chain from any point forward. What the chain prevents is *silent* edits, and what makes re-minting detectable is publishing the latest hash somewhere we can't quietly rewrite (§4.4). We are not selling you cryptographic magic. We are selling you the inability to lie *quietly*.

### 4.4 Anchoring (RECOMMENDED)

Publishers SHOULD periodically anchor the latest `hash` somewhere append-only and outside their own control — a notarisation service, a timestamping authority, a tweet, a git tag in this public repo. This converts "trust our database" into "trust that we cannot rewrite the past without at least one witness noticing."

---

## 5. The public feed

The ledger MUST be readable without authentication.

- `GET /api/ledger/feed?after=<seq>&limit=<n>` — returns receipts in ascending `seq` order. Paginated. No auth. No rate-limit so aggressive that an auditor gives up.
- `GET /api/ledger/head` — returns the latest `seq`, latest `hash`, and the period summary.
- The feed MUST be content-typed `application/json` and SHOULD offer a `.ndjson` streaming variant for people verifying millions of rows who do not wish to hold them all in memory at once.

Period summaries (aggregate per period: projects funded, total transferred, total matching) MAY be served as a convenience, but they are derived data. The receipts are the source of truth. If the summary and the receipts disagree, the receipts win and somebody owes everybody an apology.

---

## 6. IATI interoperability (without becoming a charity)

The [International Aid Transparency Initiative](https://iatistandard.org/) is the established open standard for aid and development finance — 1,500+ publishers, machine-readable, well-understood by exactly the institutional and foundation audiences we want to take seriously. We make the Impact Receipt **mappable** to IATI so those institutions can ingest our data with tooling they already own.

We do **not** publish *as* an IATI charity, file where charities file, or adopt charity-shaped schema on any user-facing surface. Interoperable, not charity-coded. This distinction is deliberate and, in places, regulatorily load-bearing.

Suggested crosswalk:

| Impact Receipt | IATI element |
|---|---|
| `id` | `iati-activity/@iati-identifier` (suffixed) |
| `period_id` | `transaction/transaction-date` window |
| `project.id` / `project.name` | `recipient-region` + `description` |
| `amount_minor` + `currency` | `transaction/value` (`@currency`) |
| `status: transferred` | `transaction/transaction-type` = `3` (Disbursement) |
| `transferred_at` | `transaction/transaction-date/@iso-date` |

This crosswalk is non-normative and provided in the spirit of "here, this will save you an afternoon."

---

## 7. The honesty rules

These are not optional and they are the reason this document exists.

1. **No number without a row.** Where a surface shows an impact figure, that figure MUST be the sum of real `transferred` receipts. Where the ledger is empty, the surface shows **no number** — not a zero dressed up as momentum, not a "coming soon" counter, not a projection wearing a present-tense costume.
2. **`transferred` only.** Only receipts in `status: transferred` may be presented to the public as money that has moved. `calculated` and `approved` are promises, and promises are not proof.
3. **Label resolution for any human reference.** Any human-facing label MUST resolve in this order: `display_name` → masked email → `"Account"`. Never the raw email. Never the full name without consent. This is law in our codebase and it should be in yours.
4. **No partner magnitudes.** Receipts and summaries MUST NOT disclose individual partner contribution amounts. The aggregate is public; the per-partner figure is the partner's to disclose, not ours.
5. **"Routed," not "donated."** Receipts describe funds **routed** via committed partner capital. The vocabulary carries the legal posture; the standard inherits it.

---

## 8. The reference verifier

§4 is, by design, complete enough that you can write your own verifier in an afternoon in any language with a SHA-256 and a JSON canonicaliser. You do not need our blessing or our code. That independence is the point: if GreenSweep is acquired, abandoned, or quietly turns evil, receipts already published remain checkable with a tool that does not phone home.

A reference verifier (Apache-2.0) will accompany this repository — it takes a feed URL or a file and re-runs §4. In the interest of practising the honesty rules we preach in §7: as of this version the package is **not yet published**, so the command below is the intended interface, not a live one. We will delete this sentence the day it ships.

```bash
# intended interface (package forthcoming)
npx @greensweep/verify https://thegreensweep.org/api/ledger/feed
# → ✓ 4,412 receipts verified. Chain intact. Latest: sha256:4e7b…c9
```

The verifier is, deliberately, the most boring program we will ever write. Boring is the correct amount of exciting for software that exists to catch us cheating.

---

## 9. Versioning

- `0.x` means we reserve the right to change anything. Pin the exact version.
- The `schema` field travels inside every receipt so a verifier always knows which rules apply.
- Breaking changes bump the major; clarifications bump the patch; we will try very hard not to be cute about the difference.

## 10. What this standard is not

It is not a guarantee of impact. It is a guarantee that the *claims* of impact are arithmetic you can redo at home. The mangroves still have to actually grow. We cannot put that in a JSON field, though heaven knows the schema review meeting tried.

---

*Comments, corrections, and well-argued contempt: open an issue. We amend by the same process by which we wrote this — read, dispute, decide, ship.*
