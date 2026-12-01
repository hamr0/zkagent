```
   ┌───────────────────────────────┐
   │   chip in ──────→ 1 bit out   │
   │   (and nothing else, ever)    │
   └───────────────┬───────────────┘
                   │
               zkagent
```

> The NFC chip already in your passport or ID card answers one question, such as "over 18?", with true or false and nothing else.

<p align="center">
  <img src="https://img.shields.io/npm/v/chiproof?label=chiproof&color=2a4f8c" alt="chiproof on npm">
  <img src="https://img.shields.io/github/v/release/hamr0/zkagent?label=scanner%20APK&color=2a4f8c" alt="scanner release">
  <img src="https://img.shields.io/badge/license-Apache%202.0-2a4f8c" alt="license: Apache 2.0">
</p>

<p align="center">
  <img src="docs/assets/how-it-works.gif" width="300" alt="One age check on a phone: the site asks to prove over 18, the scanner app reads the passport chip, and the site gets a yes">
</p>
<p align="center"><sub>One "over 18" check with the local demo (debug build): the site asks, the phone reads the chip, the site gets "over 18: yes" and nothing else. Document details are blurred.</sub></p>

---

## Why

- **The problem:** age checks are spreading, and most collect far more than they need: ID uploads, face scans, wallets run by an issuer.
- **The idea:** your passport or ID card already carries a government-signed chip. zkagent reuses it. No new issuer, no sign-up, no account.
- **What you get:** a site asks one question and gets yes or no. Your document never leaves the phone, and nothing from it is stored.

Three parts, all open source: the Android scanner app, the [`chiproof`](https://www.npmjs.com/package/chiproof) verifier library on npm, and a local demo site. It is minimal disclosure, not zero-knowledge cryptography. The latest release is v0.10.1.

## How it works

1. A site asks a question, such as "over 18?", with a link or a QR code.
2. The zkagent app reads your document's chip over NFC.
3. The app checks the government's own signature on the chip.
4. You confirm on your phone with your fingerprint or PIN, and the site gets yes or no, nothing else.

## Features

**Privacy**
- **One answer out, never the data.** The site learns yes or no, not your name, number or birth date.
- **Sites can't link you.** Anonymous checks look the same every time.
- **Nothing is stored.** Nothing from the document is kept on the phone, only a short scan log with no values.
- **Age questions are locked.** A site's age question is fixed the first time it asks, so it can't fish for your exact age.

**Proofs**
- **Anonymous age check.** Yes or no, and two visits look identical.
- **One person, once per site.** A per-site tag spots a repeat sign-up without revealing who you are, and it is different at every site.
- **Optional document checks.** Yes or no on name, birth date, nationality, expiry or document number. Off by default.

**Security**
- **Government-checked.** The chip's signature is checked against government certificates.
- **You approve each scan.** The app shows the site and the question before you confirm.
- **Refusals are refusals.** They always show as refusals in the app, never as success.

**Works with**
- **Documents:** e-passports and chip ID cards.
- **Phones:** Android with NFC. Tested on a Pixel 6a. No iOS.
- **Sites:** any Node 20+ site, via `chiproof`.

## What a site can ask

| | **Tier A** (anonymous) | **Tier B** (unique human, per site) | **Tier C** (yes/no on document fields, off by default) |
|---|---|---|---|
| What the site learns | "Over N?" yes or no | "Over N?" yes or no, plus a per-site tag | Yes or no on name, birth date, nationality, document number, or time left before expiry |
| Recognises a repeat visit? | No | Yes, at that one site only | Only if it asks about a document number it already holds |
| Can two sites link you? | No | No | Only if both already hold your document number |
| Good for | Age gates, senior checks, discounts | One account per human, bans that stick, bot gating | KYC-style checks, government services |

Age thresholds: over 15, 16, 18, 21, 60 or 65. Tier C answers only sites the operator pinned, and only when the holder turns on "Allow additional verifications" (off by default). Details are in the [customer guide](docs/product/customer-guide.md).

## Get started

You need an Android phone with NFC and a passport or ID card that has a chip.

- **Use the app:** install the signed scanner APK from [Releases](https://github.com/hamr0/zkagent/releases). The [customer guide](docs/product/customer-guide.md) explains every screen. Sites that want their own signed app can build one, as described in section 7.1 of the customer guide.
- **Add it to your site:** `npm install chiproof`.
- **Try it locally first:** run the demo site on your computer and use your phone with it. The [install and test guide](docs/product/install-and-test-guide.md) covers this step by step.

## Limits

| Limit | What it means |
|---|---|
| Not proof of ownership | It proves the chip data is genuine, not that the person holding the phone owns the document. |
| Cloned chips | Where a document lacks chip authentication, a cloned chip answers like the real one. Disclosed, not fixed. |
| Not bank-grade | Good for age gates, uniqueness and bans that stick. Not for payments or legal identity, and not certified for any legal age-verification duty. |
| Narrow testing | One phone (a Pixel 6a), two documents, mostly the local demo. Other countries, devices and sites are untested. |
| Accessibility | TalkBack was found unusable and is not checked. |

Tier C has its own limits; see section 4.1 of the [customer guide](docs/product/customer-guide.md).

## Related

- **Agents:** the agent half (delegation, signed agent requests) lives in the IETF individual draft [draft-hamr-oauth-agent-delegation](https://datatracker.ietf.org/doc/draft-hamr-oauth-agent-delegation/), which cites zkagent as an issuer-free human root. Individual submission, not IETF-endorsed.
- **Telco networks:** [justabit](https://github.com/hamr0/justabit) applies the same one-bit answer to mobile-network APIs (CAMARA and IETF tracks). Submitted, not adopted.
- **Background:** [8een](https://github.com/hamr0/8een) walks the EU age-verification design and where its issuer-based mdoc approach falls short.

## License

Apache 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
