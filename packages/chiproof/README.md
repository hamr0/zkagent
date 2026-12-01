# chiproof

The verifier library a website runs to check a yes/no answer, such as "over 18?", proven from the NFC chip in a passport or ID card. The answer comes from the zkagent scanner app on the holder's phone. No document, date of birth, name or number reaches your server. See the [zkagent README](https://github.com/hamr0/zkagent) for the full picture.

**Status.** chiproof has been tested end to end against the reference scanner app and demo site, on one phone and two documents (a US passport and an NL ID card). It has no external adopter yet and has not been independently audited. With no evidence plug configured (bare mode), a "verified" verdict means only that a nonce was spent once, on time, under a challenge your process issued. It does not prove who the person is. Configure an evidence plug you trust before relying on a verdict as identity.

## Install

```
npm install chiproof
```

Node 20 or newer, no runtime dependencies, TypeScript types included.

## Quickstart

```js
import { createVerifier, InMemoryNonceStore } from 'chiproof';

process.env.NODE_ENV = 'test'; // InMemoryNonceStore is test-only; see the context file
const verifier = createVerifier({
  scopeDomain: 'example.com',
  challengeSecret: 'a-secret-at-least-16-bytes-long',
  stores: { nonce: new InMemoryNonceStore({ quiet: true }) },
});
const challenge = verifier.issueChallenge({ tier: 'A', ttlMs: 60_000 });
const verdict = await verifier.verify({
  spec: 'zkagent/1', tier: 'A',
  claim: { over_threshold: true, threshold: 18 }, challenge,
});
```

`verify()` never throws: a bad or unverifiable presentation comes back as a verdict (`ok: false` means no answer and `allowed: null`; `valid: false` means `allowed: false`). `issueChallenge` throws on a malformed request, for example tier C without an issuer.

## Tiers

| Tier | What the site gets |
|---|---|
| A | An anonymous yes/no. Two visits by the same person look identical. |
| B | A yes/no plus a per-site tag, so a repeat visitor is recognised without being identified. The tag differs at every site. |
| C | A yes/no on specific document fields (expiry, date-of-birth range, nationality, name, document number). Off by default. |

### Tier C: asking specific questions

Tier C asks a pinned site's chosen questions about the document (expiry bucket, date-of-birth range, nationality, name, document number) and gets back one yes/no per question. It is off unless you turn it on in two places, and the challenge must be signed by an issuer you trust:

```js
import { generateKeyPairSync } from 'node:crypto';
import { createVerifier, InMemoryNonceStore, verifyTierCRefusal } from 'chiproof';

const issuerKeys = generateKeyPairSync('ed25519'); // your challenge-signing key; keep the private half server-side
const verifier = createVerifier({
  scopeDomain: 'example.com',
  challengeSecret: 'a-secret-at-least-16-bytes-long',
  stores: { nonce: new InMemoryNonceStore({ quiet: true }) },
  allowInMemoryStore: true, // examples only: use a persistent NonceStore in production
  tiers: { max: 'C' },                                                                   // 1. allow tier C
  trustedChallengeIssuers: [{ pubkey: issuerKeys.publicKey, key_id: 'my-issuer', maxTier: 'C' }], // 2. trust this signer for C
});

const challenge = verifier.issueChallenge({
  tier: 'C',
  predicates: [
    { name: 'expiry_beyond', months: 6 },                  // months: 3 | 6 | 12
    { name: 'dob_at_least', age: 18 },                     // age: 15 | 16 | 18 | 21 | 60 | 65
    { name: 'nationality_not_in', codes: ['CUB', 'RUS'] }, // 1 to 10 codes
  ],
  ttlMs: 60_000,
  issuer: { privateKey: issuerKeys.privateKey, key_id: 'my-issuer' },
});

// `presentation` is what the phone posts back: { spec: 'zkagent/1', tier: 'C', challenge, answers }.
const verdict = await verifier.verify(presentation);
// verdict.answers: [{ name: 'expiry_beyond', months: 6, result: true }, ...]  one per question, in order

// If the holder declines, the app posts an OpenID4VP error; classify it:
const refusal = verifyTierCRefusal({ error: 'access_denied', state }); // { ok: true, allowed: false, refused: true, ... }
```

- **Read `verdict.answers[].result`, never `verdict.allowed`.** `allowed: true` only means "a well-formed answer to exactly what you asked arrived". A `result: false` is a real answer, not a failure.
- **The refusal is generic.** `verifyTierCRefusal` returns the same verdict for every cause, so you cannot tell why the holder said no. You match `state` to your own transaction.
- **Limits, checked when you issue the challenge** (`issueChallenge` throws, and `validateTierCPredicates(list)` returns `{ok:false, reason}` without throwing): an exclusion set holds at most 10 country codes, a request carries at most one `nationality_is` and at most one `nationality_not_in` (reason `nationality_asked_more_than_once`), and at most one `document_number_is` (reason `document_number_asked_more_than_once`). Other questions are not capped.
- **A signing key is required to issue.** `issueChallenge({ tier: 'C', ... })` without an `issuer` throws at creation (`issuer_required_at_tier_c`), because `verify()` refuses any unsigned tier-C challenge. You learn on your first test run, not after a scan.
- **Names are normalised exactly as the app does.** Apostrophes are dropped (`O'Neil` is `ONEIL`), and hyphens, dashes (U+2010 to U+2015, the minus sign U+2212, U+2E3A, U+2E3B, U+FE58, U+FE63, U+FF0D), `<` and whitespace separate words (`Jean-Pierre` and `Jean—Pierre` are `JEAN PIERRE`). Normal names are unchanged; only a `given_names` or `surname` left with no word at all (for example `'` or `-`) is refused, with reason `name_fields_malformed`.
- Without `tiers: { max: 'C' }` and a `trustedChallengeIssuers` entry with `maxTier: 'C'`, `verify()` returns `tier_exceeds_max` or `signature_required_at_tier_c`.

## Evidence plugs

By default there is no evidence plug, so the verifier runs in bare mode (see Status). Four plugs ship: `signed-receipt/1`, `zk-passport/1`, `sig-ed25519/1` and `sig-p256/1`. To leave bare mode, configure `evidence.require` and `evidence.accept`.

- `evidence.require` may be per tier, for example `{B: [...]}`, so one instance serves a bare tier A next to an evidence-required tier B. A plain array applies at every tier.
- Each `require` entry is either a registry-key string (all of them are needed) or a non-empty array of registry-key strings, an alternatives group. A group is satisfied when at least one member is present and verifies, for example `require: { B: [['sig-ed25519/1', 'sig-p256/1']] }` lets the device present whichever of the two it can produce. A present-but-invalid group member is never masked by another member passing; it still fails the presentation.
- A plug may declare `binds.zktag` to tie its evidence to the presented tag (`ctx.zktag`, which is `null` at tier A).
- `zk-passport/1` is tier A only: its underlying circuit has no nonce input, so its nullifier cannot double as a stable tier B or C pseudonym. The context file explains why.
- `sig-ed25519/1` and `sig-p256/1` are the device-key family (up to tier B). The app's own device-bound signing key vouches for the challenge binding, and the algorithm is whichever the phone's Keystore supports. They are co-equal alternatives.
- The device key is per site, so an item may carry `data.pubkey` (SubjectPublicKeyInfo DER, base64) alongside `key_id`. The verifier recomputes `key_id` from `pubkey` and refuses a mismatch. An unpinned `pubkey` is trusted on first sight and bound to `(scope, zktag)` through a pluggable `attesterStore` passed when you register the plug (`{ get({scope,zktag}), bind({scope,zktag,key_id,pubkey}) }`; `InMemoryAttesterStore` is the reference implementation, with the same conventions as `InMemoryNonceStore`). A later presentation for the same `(scope, zktag)` must carry the identical pubkey, or it fails with `attester_key_mismatch`.

## Integration guide

Every config option, the complete public API, the `NonceStore` and evidence-plug extension contracts, the threat model and the sharp edges are in [`chiproof.context.md`](./chiproof.context.md), which ships in this package. Read that, not the source, to wire the library up, or point an integrating agent at it.

## Running the tests

```
cd packages/chiproof
node --test
```

Tests are split three ways: `tests/unit/` covers the pure logic (`verdict.js`, `canonical.js`); `tests/integration/` exercises `challenge.js`, `index.js` (boot checks) and `verify()` against the real in-memory store and real Ed25519 keys; `tests/e2e/` runs against local proof artefacts that are not in the repository and skips cleanly when they or `bb` are absent.

To try it with a real phone, follow the [install and test guide](https://github.com/hamr0/zkagent/blob/main/docs/product/install-and-test-guide.md).

## What this is not

- Not a zero-knowledge proof by itself: bare mode is captcha-grade. The `zk-passport/1` evidence plug verifies a third-party zero-knowledge proof, validation-grade, tier A only. Absent that plug, the verifier checks a hardware attestation that trustworthy code computed an answer; it does not check a proof it could verify itself. The accurate description is attested windowed disclosure.
- Not an identity provider, wallet, issuer, or certificate authority.
- Not certified under any regulatory scheme, and not claiming to satisfy any legal age-verification requirement anywhere.

## License

Apache-2.0
