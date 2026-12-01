# Changelog

All notable changes to zkagent are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · versioning: [SemVer](https://semver.org/).

## [0.10.2] — 2026-12-01

Lockstep release (D72): `packages/chiproof`, `apps/demo` and `apps/scanner` move 0.10.1 →
0.10.2 together (`package.json` + lockfile for chiproof and the demo; scanner versionCode
11 → 12 / versionName "0.10.2"). Patch release: docs only, no behaviour change in chiproof,
the scanner or the demo. chiproof is republished so the npm README matches.

### Changed

- **The chiproof npm README was rewritten for site developers.** It now opens with what the
  library does, install, quickstart and tiers; the decision labels and project history were
  removed. Every technical rule (tier C caps, issuer requirement, name handling, evidence
  plugs) is kept.

## [0.10.1] — 2026-12-01

Lockstep release (D72): `packages/chiproof`, `apps/demo` and `apps/scanner` move 0.10.0 →
0.10.1 together (`package.json` + lockfile for chiproof and the demo; scanner versionCode
10 → 11 / versionName "0.10.1"). Patch release: docs only, no behaviour change in chiproof,
the scanner or the demo. chiproof is republished so the npm README matches.

### Changed

- **README reshaped for readers, not contributors.** Sections are now Why, How it works,
  Features, one tier table, Get started, Limits and Related (the owner's IETF draft,
  justabit/CAMARA and 8een); internals moved out into the guides.
- The customer guide §8 names the BSI masterlist and the origin-match rule.
- The chiproof README notes that `verify()` never throws and that `issueChallenge` throws on a
  malformed request.
- The install guide pins the v0.10.0 APK sha256 and its header is current for v0.10.0.

### Security

- `ws` bumped to 8.21+ in `spikes/m1-zk/run` via overrides (Dependabot high + medium). Spike
  only, not shipped: it is not part of chiproof, the scanner or the demo.

## [0.10.0] — 2026-11-02

> **UPGRADE NOTE (breaking for sites, chiproof).** From 0.10.0, `issueChallenge({tier:'C', ...})`
> **throws** (`issuer_required_at_tier_c`) when no issuer is passed (D120). 0.9.1 and earlier
> accepted the mint and the mistake only showed after a real scan. A site that mints tier C
> without an issuer must now pass one. `verify()` keeps its `signature_required_at_tier_c`
> path unchanged. Separately, the tier-C name-match refusal reason is renamed
> `name_fields_invalid` → `name_fields_malformed` (D121); update any code that matches the old string.

Lockstep release (D72): `packages/chiproof`, `apps/demo` and `apps/scanner` move 0.9.1 →
0.10.0 together (`package.json` + lockfile for chiproof and the demo; scanner versionCode
9 → 10 / versionName "0.10.0"). Minor bump: the demo becomes a test and showcase page, and
D120 changes chiproof behaviour. Versioning stays 0.x with no 1.0.

### Added

- **The demo page is now the local test and showcase page (item 24, D111, D122).** All 26
  scenario rows are on the page, each with a one-line explanation and a "Needs" marking
  (`apps/demo/scenarios.mjs`). Test mode is `DEMO_TEST_MODE=1`, off by default
  (`TIERC_POC_ALLOW_RAW=1` stays as an alias): test-only controls render only in test mode, and
  with it off the server refuses test-only request shapes (`400 test_mode_off`). Rows 17, 25 and
  26 use `http://localhost:8787` as the second, unlisted site (`as_host`, loopback-only), with a
  per-scope verifier so a localhost answer is checked against the scope it was minted for. Rows
  17, 18 and 26 show "No answer" (the app tells an unapproved site nothing); rows 14-16 show
  "Refused". `tierc-poc-request.mjs` gains `--threshold` and `--as-host` (#46). The READMEs gain a
  "Test it with a real phone" section. The page lead no longer says "Two things" (#32).
  Localhost proof-of-concept and device round on the Pixel 6a are recorded under `docs/logs/`.

### Changed

- **Names are normalised the way the app does it (D121, chiproof).** chiproof now mirrors the
  app's `TierCNameMatch.siteWords`: apostrophes are dropped and hyphens, dashes, whitespace and
  `<` are word separators. A name left with no word is refused at creation with the app's
  reason, now `name_fields_malformed` (renamed from `name_fields_invalid`). The em dash,
  horizontal bar, minus sign and the em, small and fullwidth hyphen variants are separators in
  the app as well, so a site's "Jean—Pierre" now matches JEAN<PIERRE instead of giving a wrong
  "no match". One truth table is pinned in both the chiproof and scanner suites.
- **Demo wording.** Row 5 says "already registered" on a repeat tier-B scan; row 21 says an old
  link still shows the question and Verify then gives "Verification session expired" (past its
  time) or "This link was already used" (used, in time).
- **Docs.** Customer guide section 6.9 now splits the stale-link row: only an expired link is
  refused before the chip read; a used link still in its time is read, the site answers 409 and
  the app shows "This link was already used". The demo README says to reset the store after an
  app reinstall (otherwise `attester_key_mismatch` while the phone says "Delivered"). Backlog and
  milestones swept (D120, D121, #32, #46 closed; item 24 records #55).

### Fixed

- **A link that arrives while an outcome popup is open survives the popup's dismissal (#55).**
  Closing a terminal outcome dialog released the live pending handoff, so a new `av://` link
  captured while the dialog was open (`onNewIntent`) was marked terminal and dropped; the next
  Verify did a local-only read ("Read OK — nothing was sent"). The dialog now releases only the
  handoff it reported (`OutcomeDismissScope.ownsHandoff`, reference identity). Confirmed on the
  Pixel 6a: Delivered popup open, fresh link, OK, question kept, Verify, Delivered.

### Known limits / not done

- Device evidence for item 24 and #55 comes from a debug build against the loopback demo;
  release APKs cannot reach loopback, so it is not release-build evidence.
- TalkBack was not checked.
- The limits listed under 0.9.0 and 0.9.1 are unchanged.

## [0.9.1] — 2026-10-29

> **UPGRADE NOTE (chiproof API change in a patch release).** From 0.9.1,
> `issueChallenge({tier:'C', predicates})` **throws** when the predicates contain more than
> one `document_number_is` (D119). 0.9.0 accepted two or more. A site that sent several
> document-number tests in one tier-C request must split them into separate requests before
> upgrading; the scanner app also refuses such a request on arrival (reason
> `document_number_asked_more_than_once`). `validateTierCPredicates` returns `ok:false` and
> `verify()` returns `challenge_predicates_invalid` for the same input; they do not throw. The
> owner chose a patch bump (0.9.1, not 0.10.0) knowingly, despite this behaviour change.

Lockstep release (D72): `packages/chiproof`, `apps/demo` and `apps/scanner` move 0.9.0 →
0.9.1 together (`package.json` + lockfile for chiproof and the demo; scanner versionCode
8 → 9 / versionName "0.9.1"). Patch bump, owner decision 2026-10-29 (see the upgrade note
above). Versioning stays 0.x with no 1.0. This release fixes what the phone check of 0.9.0
exposed; it adds no new tier-C capability.

### Fixed

- **No redirects on any site call (#52, HIGH, found in the 0.9.0 phone check).** The tier-C
  refusal POST and the answer `direct_post` followed a 301/302/303 as a body-less GET and read
  the landing page's 200 as delivered: the app showed a green "Delivered" (or "the website was
  only told") while the site received nothing and stayed pending. The refusal POST, the answer
  POST and the `request_uri` GET now all refuse redirects, so a 3xx takes the existing
  not-delivered / refused / fetch-failed path; the `request_uri` GET can no longer be sent on
  to a host the hostname gate did not allow. The well-known key fetch already refused redirects
  (D113), so all four network call sites now match. A 3xx response body is read from the input
  stream (a null error stream no longer throws). Operators must serve `request_uri` and
  `response_uri` at their final URL.
- **Friendly popup when the website does not accept the answer (#54).** Any non-2xx answer
  without its own message (302 since #52, 400, 500, and so on) used to read "Verifier refused:
  HTTP <n>". It now reads "The website did not accept the answer — reopen the link from the
  site." The HTTP status and label stay in the Log tab, the report and logcat. The 409
  already-used popup is unchanged.
- **Plain post-lock banner (#28 item 6).** After Verify the banner read "Locked: mode X — tap
  your document now"; it now reads "Ready — tap your document now" for every tier.

### Added

- **The Log names the specific tier-C refusal reason (#53).** The tier-C popup stays one
  generic message and the website still gets only a generic `access_denied` (D109 g5/h4), but
  the in-app Log line now states the specific reason in plain, value-free words.
- **D119: at most one `document_number_is` per tier-C request (chiproof and scanner).** Several
  document-number tests in one request would let a pinned site test many guesses in one scan
  (finding #28 item 3). Mirrors D118: a second `document_number_is` refuses the whole request,
  reason `document_number_asked_more_than_once`. In chiproof `validateTierCPredicates` returns
  `ok:false` (never throws), `issueChallenge` throws at creation, and `verify()` returns
  `challenge_predicates_invalid`. The app refuses on arrival (before any chip read), the Log
  says "the document number was asked more than once", and the site is told only "refused".
  This is not a general cap: the other question kinds stay uncapped as in 0.9.0.
- **Docs and test helpers.** A single install-and-test guide from clone to a passing phone test
  (`docs/product/install-and-test-guide.md`, linked from the READMEs); a redirect-proxy test
  helper (`apps/demo/scripts/redirect-proxy.mjs`, not product code, which found #52); the
  value-free 0.9.0 phone-check and fix re-check evidence log; and the customer guide now
  tells site builders about the per-request tier-C caps (D118, D119) and the no-redirect rule.

### Changed

- **Test strengthening.** The D112 tier-C arrival wiring test (#47) now pins the real plan
  inputs and the exact refusal guard in `MainActivity` (mutating the guard turns it red); a
  D118 admission-level test refuses a doubled `nationality_is` / `nationality_not_in` through
  `TierCAdmission.decide` with every gate passing; the locked-mode sentences, tier C included,
  are pinned. Also tidied with no behaviour change: one shared non-null rejected-popup helper
  (`VerifierRefusal.rejectedDialogMessage`), corrected code comments, and a header on
  `operator-json-negative.sh` warning that it rewrites the tracked `operator.json` and must
  never run alongside gradle.

### Known limits / not done

- Phone evidence for these fixes comes from a debug build (a tier-C-on build with a
  redirecting proxy on loopback); release APKs cannot reach loopback, so the redirect re-check
  is not release-build evidence. The #54 popup, the D119 refusal and the new banner were each
  read by the owner on the phone.
- TalkBack was not checked.
- The D118 one-of-each rule and the other limits listed under 0.9.0 are unchanged.
- Item 24, the showcase page covering every scenario, stays labelled for 0.10.0 (D117, D111).
- Verified at HEAD before the version bump: chiproof 212 tests + typecheck (0.9.0: 211), demo
  67 (66), scanner 649 with 0 failures (632).

## [0.9.0] — 2026-10-28

Lockstep release (D72, ship as 0.9.0 per D117): `packages/chiproof`, `apps/demo` and
`apps/scanner` move 0.8.0 → 0.9.0 together (`package.json` + lockfile for chiproof and the
demo; scanner versionCode 7 → 8 / versionName "0.9.0"). Minor bump: tier C is a new
feature. Versioning stays 0.x with no 1.0. M3b/tier C was revived by D109 after the 0.8.0
close-out, and is built and device-checked on a Pixel 6a with a US passport and an NL ID card.
This release does not claim zero-knowledge: tier C is plain passive-authentication reads
answered as yes/no.

### Added

- **Tier C: attributed yes/no checks for pinned sites (D109).** A pinned site can ask one
  request several plain questions and get a yes/no per question, never a value. Five question
  kinds: document expiry bucket (3/6/12 months), date-of-birth range with the fixed age
  boundaries, nationality (confirm "is it X?", or "not in this set"), document-number match,
  and a name match that takes two fields, `given_names` and `surname`, so no name order is
  assumed (given names match in full, ICAO 9303 Part 3 transliteration accepted, truncation
  stays disclosed). The whole request is all-or-nothing: if any question is off-list or the
  request breaks a rule, nothing is read. Proven on the real chip first (60/60 predicate
  battery on both documents) before the rest was built.
- **Three gates, all off or empty by default.** Tier C is reachable only through the
  operator's `operator.json` switch (`tier_c.enabled`), plus an exact-hostname
  `tier_c_verifiers` pin list, plus the holder's own Settings switch "Allow additional
  verifications" (OFF by default; it turns off again on reinstall). A build with the
  operator switch off shows a plain note instead of the setting.
- **Shared age lock (D109).** One age boundary per site is shared across tiers A, B and C
  (tier-C date-of-birth range included); `multi_threshold_verifiers` sites are exempt. The lock
  is written only after every question has been answered, never on a refusal.
- **Generic site refusal (D110).** When a gated tier-C request is refused, the site receives
  one generic OpenID4VP `access_denied` with the same body for every cause, so a pinned site
  learns only "refused"; the specific reason is shown in the app only. One attempt, never
  retried. The app says "the website was told" only after a 2xx.
- **D118: at most one `nationality_is` and one `nationality_not_in` per request.** Closes the
  one-scan route around D102's 10-code cap (many exclusion sets or many "is it X?" guesses in
  a single request could reveal nationality). Counted by kind, so one of each stays valid.
  chiproof returns `nationality_asked_more_than_once` (never throws), the scanner refuses
  with the same reason. D102's cap of 10 codes per exclusion set is enforced site-side and
  app-side.
- **chiproof tier-C API.** `validateTierCPredicates` (fixed vocabulary and boundary lists,
  never throws), `issueChallenge({tier:'C', predicates})` (predicates signed inside the
  challenge), `checkTierCAnswers` (answers checked against the challenge's predicates one for
  one, in order; echoes names and fixed boundaries, never a site value), and
  `verifyTierCRefusal` (`access_denied` → `ok:true, allowed:false, refused:true`; other
  errors `ok:false, allowed:null`). Answers wire: `{spec:'zkagent/1', tier:'C', challenge,
  answers}`. Contracts never throw.
- **Open age verification.** `operator.json` `verifiers` may now be the string `"any"` (build
  rule 12) instead of a hostname array, so tier A/B age checks can be open to any site.
  Tier C still needs the exact-hostname pin, and `multi_threshold_verifiers` keeps its own
  list. An unpinned tier-C request under "any" still costs the key fetch and the
  `request_uri` GET (stated in the customer guide).
- **Real-TLS key discovery with no redirects (D113).** The well-known request-signer key
  fetch follows no redirects (any 3xx counts as not resolvable). Verified with loopback
  sockets in the unit suite and once against a real CA-valid host: the good site answered, a
  mismatched-key site and an untrusted-certificate site were each refused.
- **Demo: tier-C site side.** `apps/demo` issues tier-C challenges through chiproof, verifies
  the answers, shows a third action "Prove specific attributes" (loopback only) with one
  generic Refused outcome, and renders no value. A `PUBLIC_SCHEME` knob and a test-only TLS
  deploy kit support the real-TLS run. The demo page stays the local test and showcase page
  for chiproof adopters (D111).

### Changed

- **Refusal popups (D112, D113).** Every refused site request shows one plain popup ("This
  website's request could not be verified, so it was not answered. Nothing was read and
  nothing was sent."); the technical reason stays in the Log tab. Tier-C refusals are decided
  on arrival, before any Verify tap. Every non-success outcome popup uses the red refusal
  colour; success popups stay plain.
- **Link-once and in-flight restore (item 18, finding #48).** Each incoming link is handled
  once: a persisted, capped record (50 SHA-256 hashes of the whole link, no origins or
  request text) keeps a replayed link from re-running after process death or a package
  update. A recreation during an in-flight check restores the verified handoff without a
  second `request_uri` GET.
- **Settings help (D114).** The help text is three paragraphs (Off / On / limits) and states
  that an approved website can ask the same questions again on later scans and that the
  setting turns off again on reinstall. A refused request's scan-pane status reads "This
  website's request could not be verified. You can still scan your document for yourself."
- **Tabless, always-light layout (D115).** The four-tab strip is replaced by three swipeable
  pages (Scan, Log, Settings) with a centred title, arrows and dots; Diagnostics sits at the
  bottom of Settings. The site's question shows in a navy box, and the last-scan line under
  the button is green when it worked, red when it didn't, grey before any scan. The app is
  always light (night resources removed). `ReportLog.append` no longer defaults a missing
  last-scan to REFUSED (finding #51).
- **operator.json build rules 10-12 and negative cases (item 19).** Rules 10-11 (tier C
  switch and pin list) and 12 (`verifiers: "any"`) are enforced at build time. The negative
  script now has 39 `PASS` cases, including comma/quote/backslash rejection for
  `multi_threshold_verifiers` and `tier_c_verifiers`.
- **Docs.** README rewritten for tier C and open age verification (and no longer says
  "zero-knowledge"); customer guide §4.1 states every tier-C limit plainly; the privacy
  policy names the holder setting, the hashed handled-link record and that tier C answers
  several yes/no questions; chiproof README gains a tier-C section; stale version and
  "closed" lines corrected. The D115 design plan and scanner design memory moved into `docs/`.
- **Housekeeping.** `.claude/` is no longer tracked in git (it stays on disk).

### Known limits / not done

- Not checked on the phone: the D118 one-of-each rule, the post-read refusal line, the
  Settings page on a tier-C-off build, the green "delivered" last-scan line, and TalkBack.
  These are covered by unit tests and the negative script only.
- The real-TLS key fetch was run once, on one host.
- Not device-checked and stated in the records: the under-threshold popup, a recreation while a
  request is still verifying (unit-tested only).
- Item 24, the showcase page covering every scenario, moves to 0.10.0 (D117).
- Chip cloning stays an accepted limitation; a pinned site learns only "refused" (finding #31).
- Verified at the release commit: chiproof 211 tests + typecheck, demo 66, scanner 632 with
  0 failures, operator-json negative script 39 `PASS`.

## [0.8.0] — 2026-10-24

Lockstep release (D72): `packages/chiproof` and `apps/scanner` move 0.7.1 →
0.8.0 together (`packages/chiproof/package.json` + lockfile, `apps/scanner`
versionCode 6 → 7 / versionName "0.8.0"). Minor bump per D108(b): the project
stays 0.x and there is no 1.0 ("v1" in the PRD means scope, not a version).
`apps/demo` now tracks lockstep too (`package.json` + lockfile, 0.0.0 →
0.8.0); it was previously unversioned. `packages/chiproof`'s own source is
untouched apart from its npm package description (below) — it republishes
under D72's one-version-across-the-repo rule.

- **Docs (customer guide, D87 / finding #23).** New customer-guide §6.13
  "Tapping a broken or truncated link": explains the non-blocking
  "link looks broken" notice the scanner shows for a malformed `av://` link:
  no popup, no Log-tab entry, no read attempted; device-confirmed 2026-10-24.

- **Close-out polish (D108, 2026-10-24; FIX).** Finding #23 / D87 (malformed `av://` guard) is
  now closed with three recorded proofs: the pure `AvLinkRules` truth table (11 tests; scanner
  suite 495, 0 failures; the earlier "code + unit tests" claim for it was false until `b3a03f0`),
  a wiring trace, and a device pass on a Pixel 6a (run 1 invalid, run 2 an unexplained
  once-only observation, run 3 clean in both cold and warm cases); see `findings.md` #23 and
  `milestones.md` §6.9.5. Nits fixed: `chiproof`'s `package.json` description (npm metadata,
  not the version) no longer says no real-hardware evidence backs it; stale Q40/Q45 and
  `ReportLog.MAX_ENTRIES` comments corrected; dead code `ImageUtil.kt`, `M2MasterlistProbe.kt` and
  the then-unused `jnbis` dependency removed from `apps/scanner` (no references found; builds
  and tests unchanged); `apps/scanner/NOTICE` rewritten for the distributed app (upstream licence
  statement kept); a README added to the historical `apps/demo/android` rig; the scanner README's
  dead `sig-ed25519-plug.mjs` reference repointed and the negative-script count clarified (15 bad
  cases plus a restore check, 16 `PASS` lines); D107(d) gets a dated correction note about where
  the D74 locks actually live. No version field changed.
- **Docs: close-out (D108, 2026-10-24; docs only, no code touched).** The owner closed zkagent as
  a complete experiment, to stay in clean, inspectable, usable standing (it is cited by the
  owner's individual Internet-Draft `draft-hamr-oauth-agent-delegation`, which has no IETF
  endorsement). D108 records five rulings: (a) the finish is docs close-out, D87 proof,
  `/branch-review`, `/release`, final stash; (b) versioning stays 0.x, the next release is 0.8.0,
  no 1.0 (lockstep, D72); (c) the README says what was built; (d) the NGI Zero grant draft is
  dropped; (e) a one-page reuse map is approved. Changes: new `docs/wiki/backlog.md` (every parked
  or unbuilt item with its reason, plus how to revive); new `docs/product/reuse-map.md`; PRD gets
  a status block and a §15 Close-out with the success criteria checked against the evidence docs
  (S2's "byte-identical" wording noted as revised by D22; S4 met in substance, with no explicit
  ban UI); `milestones.md` §6.9 (M3b) reclassified from DRAFT to PARKED and M4/M5 to backlog, not
  planned; every question Q1-Q52 and every findings entry except #23 given a final status;
  README rewritten with the tier facts as built (tier A unsigned, tier B signed with a phone key
  and bound on first sight, passive authentication only, not zero-knowledge, clone and
  trust-source gaps); customer guide §10/§13 and stale status lines, the scanner, demo and
  chiproof READMEs, and `chiproof.context.md` (which ships on npm: `sig-p256/1` is a co-equal
  alternative per D31, not a pending candidate) corrected. `docs/wiki/ngi-zero-application-draft.md`
  deleted (git history keeps it); D88 and the two history rows that cite it keep their text with a
  note that the file is gone. Verified this session: `chiproof` 191/191 tests and `apps/demo`
  41/41 tests pass (`node --test`); the scanner suite was not re-run. Finding #23 and the D87
  proof are left to the next step.

- **Docs (D107; §6.9 M3b draft fix pass, STILL NOT owner-approved).** Orchestrator review of the
  §6.9 M3b draft (commit `ab6bcf8`) found internal item-numbering off-by-one errors in about eight
  places and two items misdescribing `chiproof`'s role; the owner then ruled on five remaining
  open points. Recorded as D107(a)-(e): (a) the holder-side consent list (D89) is a new Settings
  tab, one checkbox per tier-C question type, every checkbox UNTICKED by default (pre-ticked would
  mean agreeing before looking); an operator-shipped consent list in `operator.json` was
  considered and NOT adopted (would reverse D89); unticking a locked predicate refuses that site's
  next request, all-or-nothing (D92). (b) A membership-statement signing tool is IN scope (new
  item 3) — needed by the POC and by the demo, output format left to the POC, not specified. (c)
  Per-site tier-C locks are shown in the Log tab, view-only, with NO reset control — a reset would
  let a site socially engineer holders into handing it three fresh questions, defeating D91's
  lifetime lock; reinstalling remains the only reset. (d) BUILD CONSTRAINT: the per-origin/
  per-person tier-C records MUST live in their own non-evicting store, never inside `ReportLog`'s
  20-entry capped/evicting log (`ReportLog.MAX_ENTRIES`) — `ThresholdPolicy.kt`'s separate store is
  the precedent; storing them in the capped log would silently roll a site's lock off after 20
  further scans, exactly the reset (c) just ruled out. (e) The shared per-person ceiling (D93) is a
  stated "one phone per person" assumption; two people sharing a phone share one limit of three
  predicates per site, disclosed as a limitation. `docs/wiki/decisions.md` title updated to
  D1–D107; D107 appended after D106. `docs/wiki/milestones.md` §6.9 renumbered from 15 to 17 scope
  items (inserting the signing tool at item 3 and per-site lock visibility at item 12, shifting
  everything after each insertion point), fixed every "item N" cross-reference against the new
  numbering (previously off by one in roughly eight places, including two pointing at the wrong
  vocabulary/chiproof items and one pointing at `ThresholdPolicy` via a non-existent "item 8"
  relationship), and rewrote item 14 (`chiproof`) to state correctly that `chiproof` is the SITE's
  own verifier library (runs on a requesting verifier's server, e.g. `apps/demo`) — never part of
  the holder's Android scanner, which has no `chiproof` dependency — with statement issuance (item
  3's tool), app-side statement verification (item 4, in the scanner), and site-side presentation/
  statement-embedding support (item 14, in `chiproof`) now three distinct, correctly-attributed
  roles. §6.9.3's traceability table, §6.9.4's OPEN list, and §6.9.6's size estimate all updated to
  match the new numbering and D107. **The section remains headed "DRAFT — NOT OWNER-APPROVED" —
  this fix pass prepares it for approval, it does not grant approval.** No conflicts were found
  between any two decisions during this pass. Verification performed this session: every Dn/Qn/
  section cross-reference was checked programmatically (python3, ugrep's bounded-repetition
  regexes are unreliable here) against the live decisions.md/milestones.md/questions.md files, and
  every "item N" cross-reference inside §6.9 was checked against the section's own new item
  numbering — all resolve. `docs/index.md`/`docs/log.md` regenerated via `docs-builder.cjs
  index-flat`, not hand-edited. No application code, build files, or `apps/`/`packages/` content
  touched; `.claude/remember/AGENT_RULES.md`'s pre-existing uncommitted modification was left
  untouched and unstaged. See `docs/wiki/decisions.md` D107; `docs/wiki/milestones.md` §6.9.
- **Docs (M3b scope draft, §6.9, NOT owner-approved).** With every §6.4 decision point now ruled
  (D89–D106), a candidate M3b build-scope section (§6.9 of `docs/wiki/milestones.md`) has been
  drafted from those rulings in §6.2/§6.3's numbered MUST/MUST NOT house format: an opening
  riskiest-assumption POC (pinning gate, replay negative, expiry/ceiling/floor cases, on both real
  documents), 15 numbered scope items (operator.json tier-C opt-in and issuer-key pinning;
  membership-statement verification, lifetime bound, and reference default; the holder-side
  consent list; the tier-C verb vocabulary and its fixed boundary lists; the per-presentation cap,
  per-origin lifetime predicate set, and shared cross-document ceiling with its names-only storage
  MUST and UI-explanation requirement; all-or-nothing consent matching; chiproof verifier-side
  changes; the demo page extension over M3; standing rules carried forward; and disclosed
  limitations), a decision-to-item traceability table, an OPEN list (membership-statement wire
  format, further name normalization, Q11's residual, MRZ truncation, the demo's own operator
  config, exact `operator.json` field shapes — none invented), and a size estimate (19 numbered
  units, largest being the membership-statement verifier, the per-origin/cross-document predicate
  store, and the chiproof verifier-side changes). **This section is explicitly marked DRAFT — NOT
  OWNER-APPROVED; NO-GO #10's scope gate is NOT satisfied by drafting it — nothing in §6.9 may be
  built until the owner approves it.** §6.4's own status line and the §6 table's M3b row both
  updated to point at §6.9 ("scope DRAFTED, awaiting owner approval"), not marked approved
  anywhere. Separately, and NOT an M3b item: finding #23 / D87's malformed-`av://` guard has no
  unit test and no device check yet — flagged as a pre-merge item for this branch
  (`feat/s68-rulings`), not folded into M3b's scope. Verification performed this session: every
  Dn/Qn/section cross-reference written was checked programmatically (python3, since ugrep's
  bounded-repetition regexes are unreliable here) against the live decisions.md/milestones.md/
  questions.md files — all resolve. `docs/index.md`/`docs/log.md` regenerated via
  `docs-builder.cjs index-flat`, not hand-edited. No application code, build files, or
  `apps/`/`packages/` content touched. See `docs/wiki/milestones.md` §6.9.
- **Docs (D106).** Owner ruling, closing the floor half of D98/D103's open
  tier-C membership-statement lifetime enforcement sub-point (D105 already
  closed the ceiling half): a statement claiming a lifetime shorter than
  D103's 1-week floor is ACCEPTED, not refused or clamped up. Owner:
  "accept it," adopting the orchestrator's recommendation. Reasoning
  recorded: a shorter lifetime only makes revocation faster, carrying no
  holder-side risk to guard against — the 1-week floor exists to bound
  operator renewal burden, not to protect holders, so there is nothing to
  refuse; refusing a short statement would only break an operator who
  deliberately chose a tighter setting. Resulting asymmetry stated as
  intentional: over the ceiling is refused (D105, holder-protective);
  under the floor is accepted (D106, no holder risk). This fully closes
  D98/D103's enforcement sub-point — only the statement's concrete format
  (D96 open point (ii)) remains open for M3b's own POC. `decisions.md`
  title updated to D1–D106; D105's floor paragraph rewritten to point at
  D106; D98/D103's open-point paragraphs updated to note both halves are
  now closed. `milestones.md` §6.4 item 5's "Floor case still OPEN"
  paragraph replaced with the D106 ruling and a closing note that
  enforcement of the bound is now fully decided — see
  `docs/wiki/decisions.md` D106.
- **Scanner (FIX, D86).** `isBareHostname` (`apps/scanner/app/build.gradle.kts`)
  now rejects commas, quotes and backslashes as a loud build failure (rule
  4/5), closing a footgun where `OperatorPolicy.parseHostnameList`'s
  comma-split silently turned one `verifiers`/`multi_threshold_verifiers`
  entry containing a comma into two allowlisted hostnames at build time.
  `apps/scanner/scripts/operator-json-negative.sh` grew from 13 to 16 cases.
- **Scanner (FIX, D87, finding #23).** A malformed/truncated `av://` VIEW
  intent (data that does not parse via `HandoffClient.parseAvLink`) now logs
  (`Log.w`) and shows a non-blocking Snackbar refusal notice
  (`HANDOFF_LINK_MALFORMED_MESSAGE`), instead of launching the app silently.
  Does not use `showBlockingOutcomeDialog` or append to `ReportLog` (findings
  #12/#13's standing rules for refusal/ignore paths). Not device-verified
  this session.
- **Docs (D85).** `DroppedOutcomeRelay`'s orphaned-stash residual accepted as
  documented risk, no code change — see `docs/wiki/decisions.md` D85,
  `.claude/remember/findings.md` #25.
- **Docs (D88).** `docs/wiki/ngi-zero-application-draft.md` corrected to
  match D83 — removed the Play Store closed-testing work package, described
  the actual GitHub Releases + sideload distribution.
- **Docs (D89-D92).** Owner rulings closing §6.4 items 1, 2 and 6 of the M3b
  scope placeholder, no code change. D89 — the "preapproved list" is a
  HOLDER-side consent list (matches D19's framing), not a verifier-side
  request list. D90 — tier-C v1 verb vocabulary ships with all four
  candidates: expiry buckets, name-match, DOB-range, and nationality (two
  boolean modes, exclusion and confirmation), plus document-number as a
  boolean match only, value never disclosed. D91 — a flat cap of 3 tier-C
  predicates per presentation with no operator knob, plus a per-origin
  lifetime predicate set capped at 3 mirroring D74's lock/refuse shape
  (the subset-re-ask reading was flagged unconfirmed at the time). D92 —
  consent matching is all-or-nothing: any predicate outside the holder's
  D89 consent list refuses the entire presentation, never a partial answer.
  `questions.md` Q34 closed; `milestones.md` §6.4 items 1/2/6 marked
  DECIDED, items 3-5 stay OPEN (NO-GO #10's scope gate not yet satisfied)
  — see `docs/wiki/decisions.md` D89-D92.
- **Docs (D91(d), D93).** Two owner rulings from a live exchange following
  D89-D92, no code change. D91(d) — the subset-re-ask reading flagged
  unconfirmed in D91(b) is confirmed as written: a locked origin may re-ask
  its full predicate set or any subset of it, never a predicate outside it.
  D93 (new) — the per-origin tier-C lock is keyed by origin + document, but
  the 3-predicate ceiling is shared across a holder's documents at the same
  origin, since the cap protects what a site learns about a person, not a
  credential, and only the device can enforce that under mode-B
  unlinkability (D13); the tally record MUST store predicate names only,
  never zktags or other document identifiers; D38 (signing-key binding) is
  explicitly untouched. `milestones.md` §6.4 item 2 updated to cite both —
  see `docs/wiki/decisions.md` D91(d), D93.
- **Docs (D94-D96).** Owner rulings closing §6.4 items 3, 4 and 5 of the M3b
  scope placeholder, no code change — all six §6.4 items are now ruled. D94 —
  an operator's trusted tier-C issuer public keys are pinned via
  `operator.json` at build time (new §6.7 knob), validated and checked
  offline like the existing verifier hostname allowlist; also corrects a
  routing misreading — no key is involved in `av://` routing, the site signs
  its own challenge with its own key (D20), the app verifies offline against
  the pinned list, and tier C is refused (never downgraded) if unpinned
  (D19/D20). Closes §6.4 item 3 and, with D89, fully closes Q49. D95 —
  tier-C DOB-range/expiry-bucket boundaries come from a fixed published
  list, same shape as D74's threshold list, never chosen by the verifier;
  narrows but does not close Q11 for tier C, since the list's contents are
  explicitly left open and three predicates from even a fixed list still
  yield three bits about a date of birth. D96 — tier C stays refused by
  default; an operator's build opts in via `operator.json` alongside D94's
  keys; per-verifier authorization is an operator-signed, short-lived
  membership statement the verifier carries and the app checks offline
  against the D94-pinned key, rejecting a live app-to-operator API call
  (would create a site-visit tracking channel, breaks offline, adds no
  security over build-time pinning); statement lifetime/format/binding and
  expired-statement behaviour flagged open for the owner/M3b's POC.
  `milestones.md` §6.4 items 3/4/5 marked DECIDED with a closing note that
  NO-GO #10's scope gate still requires an owner-approved M3b scope section;
  `questions.md` Q49 fully CLOSED, Q11 updated with its tier-C narrowing —
  see `docs/wiki/decisions.md` D94-D96.
- **Docs (D97-D102).** Owner rulings resolving the OPEN points left by
  D90/D95/D96, no code change. D97 — D95's boundary lists fixed: expiry
  `{3 months, 6 months, 1 year}`, DOB-range `{15, 16, 18, 21, 60, 65}` (D74's
  own threshold-preset ages, reused verbatim; an owner-proposed 31 was
  corrected to 21 and never adopted); off-list boundary still fails loudly.
  Consequence noted: tier-C DOB-range now answers the same kind of question
  tier-A/B thresholds already answer, attached to an attributed presentation.
  D98 — the D96 membership statement's lifetime is owner-chosen, bounded
  1 week to 1 month; this range IS the revocation window (disclosed, not
  mitigated); clarified as the site's permission lifetime, not answer
  validity; enforcement of the bound left OPEN. D99 — the statement MUST
  bind the verifier's origin and challenge-signing key (unbound would be a
  replayable bearer token). D100 — an expired statement is REFUSED, never
  downgraded (D19/D20). D101 — name-match comparison is case/hyphen-
  insensitive, strips accents, treats MRZ `<` as a separator, stays a hard
  boolean (Q22 unchanged); MRZ truncation flagged as a disclosed limitation
  and orchestrator recommendation, not owner-ruled; no further normalization
  adopted. D102 — nationality exclusion sets cap at 10 countries, else fail
  loudly (an uncapped exclusion set is a confirmation predicate in disguise).
  `decisions.md` title updated to D1–D102; `milestones.md` §6.4 items 1/4/5
  updated; `questions.md` Q11 and Q22 updated — see `docs/wiki/decisions.md`
  D97-D102.
- **Docs (D103).** Owner revised D98's range only: the tier-C membership
  statement's lifetime may now run 1 week to 6 months (was 1 week to 1
  month); D98's other content — the range IS the sole revocation window,
  disclosed not mitigated, and the site-permission-not-answer-validity
  clarification — stands unchanged. Clarification exchange recorded: the
  owner asked whether the lifetime meant how long a dropped verifier's past
  verifications stay valid; it does not — an already-issued statement can't
  be recalled, so the lifetime only bounds how long a dropped site can keep
  asking NEW tier-C questions of new holders. A separate "answer-reliance
  validity" option was laid out and NOT adopted (it would only bind a
  verifier that honestly uses chiproof). Worst case: a dropped site can keep
  asking for up to 6 months if the operator chose the maximum; an operator
  wanting fast revocation should pick the short end. `decisions.md` title
  updated to D1–D103; `milestones.md` §6.4 item 5's lifetime bound and its
  still-OPEN enforcement point updated to the 6-month ceiling (with the
  orchestrator's non-binding recommendation to refuse a statement claiming a
  lifetime over that ceiling, per D100) — see `docs/wiki/decisions.md` D103.
- **Docs (D104).** Owner ruling: the reference `operator.json` MUST default
  the tier-C membership-statement lifetime to 1 week — the short end of
  D103's 1-week-to-6-month range — and the operator guide MUST state
  plainly that a longer choice is a slower ban (a dropped site keeps asking
  tier-C questions until its statement expires, up to 6 months at the
  maximum). D103's range itself is unchanged; operators keep the full
  choice. Reasoning recorded: the ceiling risks becoming the de facto value
  for an operator who doesn't think about renewals, and that cost falls on
  holders, not the operator; renewal is a cheap scheduled signing job; the
  web PKI's TLS lifetime shrank from years to 90 days (heading toward ~47)
  for the same reason short expiry is the revocation that actually works,
  and tier C is zkagent's most sensitive mode. This is a forward
  requirement for M3b, not a change made today — the tier-C knob does not
  exist in `operator.json` yet, tier C is not built, and M3b scope is not
  owner-approved (NO-GO #10). The reference `operator.json` and
  customer-guide §7.2 are NOT modified by this entry. D98/D103's still-OPEN
  enforcement-of-bounds sub-point is untouched. `decisions.md` title
  updated to D1–D104; `milestones.md` §6.4 item 5 updated — see
  `docs/wiki/decisions.md` D104.
- **Docs (D105).** Owner ruling, closing the ceiling half of D98/D103's open
  enforcement sub-point: a tier-C membership statement claiming a lifetime
  over D103's 6-month ceiling is REFUSED — never clamped down to six
  months, never accepted as claimed. Owner: "agreed to refuse it," adopting
  the orchestrator's earlier D98/D103 recommendation as a ruling. Reasoning
  recorded: consistent with D100's refused-never-downgraded rule and with
  D19/D20; clamping would silently accept a statement the operator's own
  signing process should never have produced, hiding a misconfigured or
  compromised signer instead of surfacing it. The floor case (a statement
  claiming a lifetime shorter than the 1-week floor) is NOT addressed by
  this ruling and stays OPEN, flagged for the owner — D98/D103's original
  open-point text posed ceiling and floor together, but the owner's D105
  ruling names only the ceiling; nothing in it decides the floor by
  implication. `decisions.md` title updated to D1–D105; D98's open-point
  paragraph updated to note the ceiling is now closed and the floor stays
  open; `milestones.md` §6.4 item 5's "Still OPEN" line split into a
  DECIDED ceiling paragraph and an OPEN floor paragraph — see
  `docs/wiki/decisions.md` D105.
- **Release evidence (§6.8 row 6).** Tag `v0.8.0` (the tag this section ships
  under; created on `main` after the FF merge); signed
  `apps/scanner/app/build/outputs/apk/regular/release/app-regular-release.apk`,
  20,864,025 bytes, sha256
  `b60b86b076ebc1575a7c817361bb128d87c4bc68a25481cc2aa46d9ac83d3d36`;
  `apksigner verify --print-certs` (build-tools 36.1.0) exit 0, signer #1
  `CN=zkagent showcase`, certificate SHA-256 digest
  `1f6bceae0ffe9c2b326f2aab2202f0bdf3df7e5bdd8fac50aba2e1d318407264` (matches
  the showcase keystore, customer-guide §7.1 and
  `M3-KEYSTORE-EVIDENCE-2026-09-06.md`); `aapt2 dump badging` confirms
  `com.zkagent.scanner` versionName `0.8.0` / versionCode `7`, compileSdk 36;
  manifest `allowBackup="false"` with `networkSecurityConfig` set, and the
  `/branch-review` aapt2 check found `cleartextTrafficPermitted="false"` with
  no `domain-config`. Built with JDK 21 (`jdk-21.0.12.1+1`) because this box
  has no JDK 17; earlier signed builds used Gradle's JDK 17. Tests at the
  release commit, all exit 0: scanner `:app:testRegularDebugUnitTest`
  495/0/0/0 (JUnit XML parsed); `packages/chiproof` 191 pass + `tsc --noEmit`
  clean; `apps/demo` 41 pass; `operator-json-negative.sh` 16 PASS (at
  review). Lockstep (D72): chiproof, the demo `package.json` files and
  lockfiles, and the scanner all at 0.8.0, versionCode 7.

## [0.7.1] — 2026-09-07

Lockstep release (D72): `packages/chiproof` and `apps/scanner` move 0.7.0 →
0.7.1 together (`packages/chiproof/package.json` + lockfile, `apps/demo`'s
lockfile's `chiproof` dependency entry, `apps/scanner` versionCode 5 → 6).
`packages/chiproof`'s own source is untouched this release — it republishes
unchanged under D72's one-version-across-the-repo rule, not because anything
in it changed.

- **Scanner (FIX, ledger).** `escapeForStringLiteral` is now applied to every
  `operator.json`-derived string spliced into a `buildConfigField` literal in
  `apps/scanner/app/build.gradle.kts` — `OPERATOR_TIERS`, each
  `OPERATOR_VERIFIERS` entry, each `OPERATOR_MULTI_THRESHOLD_VERIFIERS` entry,
  and `OPERATOR_EVIDENCE_PLUG` (`OPERATOR_NAME`/`OPERATOR_CONTACT_URL` already
  escaped this way). Previously, an `operator.json` `verifiers`/tier/
  evidence-plug value containing a `"` broke the generated `BuildConfig`
  literal outright (reproduced pre-fix: "unclosed string literal"); it now
  escapes correctly. No behaviour change for any value the nine build-time
  validation rules currently admit — for every input the validator accepts,
  the generated `BuildConfig` output is byte-identical to 0.7.0.
  `isBareHostname` is unchanged.
- **Docs.** `CLAUDE.md`: corrected the `.claude/stash/` gitignore-state
  sentence — stash files are gitignored for *new* files (session handover
  notes, not deliverables) since `b778b49`, not tracked-by-design like the
  rest of `.claude/remember/`; files already tracked before that change stay
  tracked.
- **Release evidence (§6.8 row 6).** Tag `v0.7.1`; signed
  `app-regular-release.apk` sha256
  `2e2a2bbc6c2ade27bbe077f557f7248d05354db7e5c80d8157c5ed792d8340c7`;
  certificate SHA-256 digest
  `1f6bceae0ffe9c2b326f2aab2202f0bdf3df7e5bdd8fac50aba2e1d318407264` (matches
  the showcase keystore); `aapt2 dump badging` confirms versionName `0.7.1` /
  versionCode `6` and `cleartextTrafficPermitted="false"` with zero exceptions
  in `network_security_config` (resolved via the release manifest's obfuscated
  resource path, `res/8G.xml`); `testRegularDebugUnitTest` 484/0/0/0 (JUnit
  XML parsed); `apps/demo` 41/0/0; `packages/chiproof` 191/0/0 +
  `tsc --noEmit` clean; `operator-json-negative.sh` 13 PASS lines, exit 0,
  tree clean after.

## [0.7.0] — 2026-09-07

Lockstep release (D72): `packages/chiproof` and `apps/scanner` move 0.6.1 →
0.7.0 together (`packages/chiproof/package.json` + lockfile, `apps/demo`'s
lockfile, `apps/scanner` versionCode 4 → 5). §6.7 operator knobs
(`operator.json`, build-time verifier allowlist, tier mode, the
`multi_threshold_verifiers` knob, and the 12-case negative script) ship
BUILD for the first time this release, alongside two scanner fixes (the
S67-POC dropped-refusal relay, HIGH, and its close-out duplicate-notice
clear) and the G1 pre-fetch allowlist ordering fix.

- **Scanner (FIX, MEDIUM).** S67 close-out (2026-09-06): a losing sibling
  instance's stashed `DroppedOutcomeRelay` message could resurface as a
  duplicate notice on the surviving instance's own later, unrelated
  `onResume` — traced as REAL, not hypothetical, since the losing
  instance's async landing reliably arrives after the surviving instance's
  own `onResume`. Fixed with `DroppedOutcomeRelay.clear()`, called from
  `showBlockingNotice`/`showBlockingOutcomeDialog` right before a live
  instance shows its own dialog, so a sibling's stale stash can never
  resurface later. `apps/scanner/scripts/operator-json-negative.sh` grew
  from 6 to 12 cases (adds validation rules 1, 2, 5, 6, 9) plus a
  restore-and-rebuild check, now covering all 9 rules. Two new device
  observations recorded, not fixed (`.claude/remember/findings.md` #23/#24):
  a malformed `av://` intent missing `request_uri` launches silently with
  no log/notice, and a stale recents task can resurface an old intent as if
  freshly launched under scripted `adb install -r`/`am start` testing
  (test-tooling hazard, not an app defect — `force-stop` before every
  scripted launch avoids it).
- **Docs.** `docs/product/customer-guide.md` §7.2 (new): the `operator.json`
  walkthrough — the required `operator` block (`name`, `contact_url`),
  corrected "only string knob" wording.
- **Note.** The `DroppedOutcomeRelay` double-instance-race relay path
  (`e0eaea4`) stays unit-proven only, not device-reproduced: 0 of 14 cold
  launches (6 adb + 8 owner browser-tap) triggered the platform's own
  duplicate `ActivityTaskManager` relaunch that the fix targets.
- **Mutation check (orchestrator, post-review).** Three deliberate source
  breaks applied in a scratch worktree turned 6 of 484 scanner unit tests
  red (the G1 pre-fetch-gate test plus 5 `DroppedOutcomeRelayTest` cases),
  confirming the new tests actually exercise the changed code rather than
  passing tautologically.
- **Release evidence (§6.8 row 6).** Tag `v0.7.0`; signed
  `app-regular-release.apk` sha256
  `979761d559be5da26f2428f73710533e347537e953ec0e8f78b1597e8bd4596d`;
  certificate SHA-256 digest
  `1f6bceae0ffe9c2b326f2aab2202f0bdf3df7e5bdd8fac50aba2e1d318407264` (matches
  the showcase keystore, `M3-KEYSTORE-EVIDENCE-2026-09-06.md`); `aapt2 dump
  badging` confirms versionName `0.7.0` / versionCode `5` and
  `cleartextTrafficPermitted="false"` with zero exceptions in
  `network_security_config`; `testRegularDebugUnitTest` 484/0/0/0 (JUnit XML
  parsed); `apps/demo` 41/0/0; `packages/chiproof` 191/0/0 +
  `tsc --noEmit` clean; `operator-json-negative.sh` 13 PASS lines, exit 0.
- **Scanner (FIX, HIGH).** S67-POC device evidence (2026-09-06): a cold
  `av://` launch of `RegularActivity` (`singleTask`, fixed
  `screenOrientation`) into a brand-new task can trigger the platform's
  own duplicate `ActivityTaskManager` relaunch ("activity-requested-
  portrait"), briefly creating a second live Activity instance while the
  first is still mid-verification of the same handoff. A refusal computed
  by the instance that then gets destroyed was previously discarded
  outright — the fence check ran before the threshold/operator-policy
  decision was even computed, so the user saw the stale question line
  with no notice at all. New `DroppedOutcomeRelay` (process-wide, message-
  only) plus fence-gating moved to the actual dialog-show call
  (`showBlockingNotice`/`showBlockingOutcomeDialog`) so a dying instance's
  decided-but-unshowable refusal is relayed to the next live instance's
  `onResume` instead of lost. No scan-enabling state was ever found armed
  by this race (verified: every refusal branch nulls
  `pendingHandoff`/`verifiedRequest` on the deciding instance before any
  UI-show attempt). See `docs/logs/M3-S67-POC-EVIDENCE-2026-09-06.md`
  "Root cause + fix" for device before/after evidence.
- **Scanner.** §6.7 fix (G1, 2026-09-06 validation pass, orchestrator gap
  list): the verifier-hostname allowlist gate now runs BEFORE
  `HandoffClient.fetchRequestRaw`'s `request_uri` GET, not just after JWS
  verification — previously an unlisted/disallowed site's `request_uri`
  was fetched (learning the link was opened and the device's IP) before
  being refused. `OperatorPolicy.gateMessageFor` is the one pure function
  both the new pre-fetch check and the existing post-verification
  defence-in-depth check call. The verification pipeline moved out of
  `MainActivity` into `RequestTrust.verifyHandoff` (Activity-free, testable
  with injected `resolveKey`/`fetchRaw` lambdas). `apps/demo/server.mjs`'s
  `request_uri` GET is now logged so a device run can prove the fetch
  never happened for a refused host.
- **Scanner.** §6.7 POC (D82/D84): `apps/scanner/operator.json` — a
  committed, build-time-validated per-operator config (schema v1, nine
  validation rules enforced in `app/build.gradle.kts`, no runtime parsing,
  no file in the APK). Adds the verifier-hostname allowlist that did not
  exist before this change (any request whose JWS verified was previously
  accepted from any origin) — `OperatorPolicy.isVerifierAllowed`, wired at
  the one place a handoff's origin is accepted
  (`MainActivity.applyHandoffVerificationOutcome`). `ThresholdPolicy.PRESETS`/
  `NAMED_EXCEPTIONS` and the `app_name` resource now come from this config
  (single writer each) instead of hardcoded values. Device-verified
  2026-09-06 (evidence log:
  `docs/logs/M3-S67-POC-EVIDENCE-2026-09-06.md`). G1/G3/G4 device-confirmed
  same evening.
- **Docs.** PRD (`docs/wiki/decisions.md` D84, `milestones.md` §6.7.3–§6.7.7,
  `questions.md` Q52, `history.md` v1.75): owner rulings on the four §6.7
  decision points — `verifiers` hostname-only; reference `operator.json`
  committed; `strings` schema v1 is `app_name` only, permanently (D74 rule
  3 makes the question line's wording a user-protection requirement, not
  configurable branding); `apps/demo`'s verifier-side config deferred to a
  later round. Schema v1 gains `multi_threshold_verifiers` (D74 rule 2's
  existing `ThresholdPolicy.NAMED_EXCEPTIONS`, ships empty; Q52 stays
  DEFERRED). §6.7.5's POC re-targeted onto the verifier hostname allowlist
  itself, which doesn't exist in code today. Status: "PRD-gated for BUILD —
  schema v1 and D84 approved; POC next."
- **Docs.** PRD (`docs/wiki/milestones.md` §6.7, `history.md` v1.74):
  operator-knobs design — current-state table (none of the seven D82 knobs
  are configurable in `apps/scanner` today; thresholds/branding are
  single-writer constants, three knobs have no code path at all), a
  build-time `operator.json` mechanism recommendation (Gradle-read into
  `BuildConfig`/`resValue`, rejecting on-device parsing and per-operator
  flavors), schema v1, 8 build-fails-on validation rules, a not-yet-built
  riskiest-assumption POC, and 4 numbered owner decision points (each with
  a recommendation, none picked silently). Still PRD-gated for BUILD
  (NO-GO #10) — nothing built.
- **Docs.** PRD (`docs/wiki/decisions.md`, `questions.md`, `milestones.md`,
  `history.md` v1.73): D83 — Play track PARKED, the owner's Play developer
  account was closed for inactivity and the owner declined to open a new
  one; distribution moves to GitHub Releases + sideload (signed APK + sha256
  + cert digest attached to each `vX.Y.Z` release, verified with
  `apksigner`). Supersedes D82(a); §6.6 items 1–6 PARKED (not deleted), item
  7 (keystore) stays DONE and now signs the GitHub-released APK; §6.8 row 7
  replaced (Play/AAB row → GitHub Release row). Q50 CLOSED (moot); Q51
  point 3 reverted to "no Play listing." `docs/product/privacy-policy.md`
  kept and linked from `README.md`; `docs/product/play-listing.md` kept
  as reference-only for operators, with a banner added.
- **Docs.** `docs/product/privacy-policy.md` (new) and
  `docs/product/play-listing.md` (new): §6.6 item 1 (Play closed-testing
  upload) prerequisites — the public privacy policy Google Play will link
  to, and the owner's internal Play Console crib sheet (data safety form
  reasoning, permission justifications, screenshot rule, store listing
  text, post-upload recording checklist). No "zero-knowledge"/"ZK" wording
  in either doc's actual policy/listing text (NO-GO #7, D1); no PII in
  screenshots (§6.6 item 5).
- **Docs.** PRD (`docs/wiki/decisions.md`, `questions.md`, `milestones.md`,
  `history.md` v1.69), commit `aed1be8`: D82 — (a) Q51 point 3 closed, the
  owner builds and lists the showcase scanner on Google Play, closed testing
  track only, so §6.6 is live with item 7 (release-signing keystore, D80)
  first; (b) §6.7 operator knobs scoped as one build-time `config.json`
  bundled into the APK, never fetched at runtime (NO-GO #3) — tier mode,
  exact-hostname allowlist, threshold subset, evidence plug, reserved tier-C
  hostnames, wording/branding; signing stays a build input, not a knob; the
  `av://` link format is chiproof's, not an operator knob; (c) Q52
  multi-threshold origins DEFERRED — one question per hostname under D74,
  no new knob, follows broad adoption.
- **Docs.** `docs/product/customer-guide.md` §7.1, `apps/scanner/README.md`,
  `docs/wiki/milestones.md` §6.6 item 7 status: per-operator release-signing
  keystore recipe (PRD §6.6 item 7 part (a), D80/D81) — EC P-256 PKCS12
  keystore via `keytool`, stored under gitignored `secrets/`, fed to
  `assembleRegularRelease` only via the existing `KEYSTORE_FILE`/
  `KEYSTORE_PASSWORD`/`KEY_ALIAS`/`KEY_PASSWORD` env vars, verified
  independently with `apksigner`. Part (b), the owner's own showcase
  keystore, is not generated by this change.
- **Docs.** `docs/logs/M3-KEYSTORE-EVIDENCE-2026-09-06.md` (new),
  `docs/product/customer-guide.md` §7.1 (agent-shell `keytool` gotcha,
  digest-format note), `docs/wiki/milestones.md` §6.6 item 7 status —
  PRD §6.6 item 7 part (b) DONE: owner's showcase keystore generated
  (`secrets/zkagent-showcase.p12`, EC P-256, gitignored), first **signed**
  release APK built (`assembleRegularRelease --offline`, exit 0), signature
  and digest (`1f6bceae0ffe9c2b326f2aab2202f0bdf3df7e5bdd8fac50aba2e1d318407264`)
  independently verified with `apksigner`. D80's release-evidence MUST is
  now a standing obligation on `/release` — no dedicated release-checklist
  doc exists in this repo to also record it in, so it stands recorded in
  §6.6 item 7, D80, and the evidence log. Play-distributed digest remains
  unknown pending §6.6 item 1 (real upload); no trust-list pin slot exists
  yet in `apps/demo`/`chiproof` to enter this digest into (D78, unchanged).
- **Docs.** `docs/wiki/milestones.md` (new §6.8), `history.md` v1.71:
  Android release list, an ENHANCEMENT (owner-approved 2026-09-06) — a 7-row
  hand-run checklist covering what `ci.yml`/`publish.yml` do not (they gate
  only `packages/chiproof`): scanner unit tests, demo tests, D72 lockstep
  version check, signed release APK per D80's MUST, digest check against the
  showcase cert `1f6bceae0ffe9c2b326f2aab2202f0bdf3df7e5bdd8fac50aba2e1d318407264`,
  a release-evidence row, and the eventual Play/AAB row. Run by hand inside
  `/release` until CI is extended to `apps/scanner`/`apps/demo` (candidate
  rows, requiring owner sign-off on any `.github/` edit per AGENT_RULES).
- **Docs.** `.claude/remember/LIBRARY_CONVENTIONS.md` synced verbatim from
  the hamr0 source (238→351 lines): the repo copy was stale, missing §2's
  "Four authoring traps" and §5's adopter-gate load-bearing-properties
  sections. Diffed first for zkagent-specific local edits — none found — so
  nothing zkagent-specific was dropped by the overwrite.

## [0.6.1] — 2026-09-05

Lockstep patch release (D72): `packages/chiproof` and `apps/scanner` move
0.6.0 → 0.6.1 together. Neither package's code changed since 0.6.0 —
`apps/scanner` versionCode 3 → 4, republished under the lockstep rule same as
prior patch-only cuts. The one behaviour change is in `apps/demo`.

- **`apps/demo` — `LINK_SCHEME` defaults to `av`, commit `31c9d20` (PRD
  §6.3 item 13).** The demo verifier's default handoff link scheme flips
  from `https` to `av`: the sideloaded scanner reaches this demo only via
  `av://` VIEW intents (D76), and the `https` app-link default never
  resolved without a real wallet app-link host, so `npm start` alone
  produced a link the scanner could not open. `https` stays selectable via
  `LINK_SCHEME=https`. New subprocess test
  `apps/demo/tests/link-scheme.test.mjs` asserts the default. Demo README's
  open-questions section is retired in favour of pointers to D77/D78.
- **Docs.** PRD (`docs/wiki/milestones.md`, `decisions.md`, `questions.md`,
  `history.md` v1.65–v1.67): D80 (release-signing keystore written into
  §6.6 item 7, PRD-gated, not built), Q51 (distribution model — per-operator
  forks/keystores vs. one canonical build), D81 (model A confirmed — one
  upstream Apache-2.0 repo, each operator builds and signs their own;
  §6.7 "Operator knobs" added as a PRD-gated placeholder; Q51 point 3 still
  open). NGI Zero grant application drafted (`docs/wiki/ngi-zero-application-draft.md`,
  not filed). `.gitignore`: new `.claude/stash/` files are now ignored
  (already-tracked ones stay tracked) — session handover notes, not
  deliverables.

## [0.6.0] — 2026-09-05

Lockstep release (D72): `packages/chiproof` and `apps/scanner` move 0.5.0 →
0.6.0 together, one CHANGELOG section per release. chiproof code is
unchanged since 0.5.0 — republished anyway under the lockstep rule, same as
0.5.0's own note. `apps/scanner` moves versionName 0.5.0 → 0.6.0,
versionCode 2 → 3. Covers M3's §6.5 scanner follow-ups S1–S3 (all now
CLOSED), the D79 delivery-wording rework (closes finding #22), and
`apps/demo`'s move from `spikes/m2-handoff` with a JSON file store and page
pass.

- **`apps/scanner` — §6.5 S1 (D74), commit `def7b64`.** `ThresholdPolicy`:
  the age threshold is chosen from a fixed preset list (`{15,16,18,21,60,65}`)
  rather than accepted verbatim from the verifier; the app locks the
  first-seen threshold per origin (keyed by exact hostname, no wildcards)
  and refuses a different threshold from the same hostname thereafter, with
  the lock persisted in the existing log store. `NAMED_EXCEPTIONS` (the
  exact-hostname allowlist for a second threshold) ships empty. Device-
  confirmed 2026-09-05 — `docs/logs/M3-SCANNER-S1-EVIDENCE-2026-09-05.md`.
- **`apps/scanner` — §6.5 S2/S3 (D75), commit `d50d5de`.** S2: a pre-tap
  question line stating the origin and threshold before the user acts. S3:
  scan-pane cleanup — the "Paste link" button (D75: deliberate clear/reset
  on tap, dimmed with a hint while locked/reading, no bare-field auto-reset)
  replaces the earlier inline paste field; a Diagnostics tab takes probe
  output out of the scan pane; D79a's one-line last-scan summary
  (`Last scan: <origin>, over <threshold>: <true|false>, delivered ✓ /
  refused ✗ / not sent ✗ / read failed ✗`) replaces the old full
  `report_view` dump in the scan pane itself (the full report/log text is
  unaffected). Device-confirmed via three rounds covering wrong-details,
  card-lift, stale-link and expired-link negatives —
  `docs/logs/M3-SCANNER-S2-S3-EVIDENCE-2026-09-05.md`,
  `docs/logs/M3-POC-EVIDENCE-2026-09-04.md` session 3.
- **`apps/scanner` — D79b delivery wording, closes finding #22, commit
  `aca234b`.** The raw report/log `"verdict:"` line is now derived by a
  single pure `DeliveryVerdictLine` for every `DeliveryResult` variant
  instead of one hardcoded `"verdict: PASS (...)"` string that previously
  printed on every outcome regardless of what actually happened: `Accepted`
  → `"verdict: DELIVERED (<what was sent>)"` (was `PASS`);
  `RefusedHonestUnderThreshold` → `"verdict: REFUSED — under threshold,
  nothing sent"`; `RefusedOtherReason` → `"verdict: REFUSED — <reason>,
  nothing sent"`; `Rejected` (a non-2xx `direct_post` response, `Verifier
  Refusal`, e.g. HTTP 409 `already_responded`) → its own classified reason,
  never `PASS`; `NoResponseUri`/`TransportFailed` → `"verdict: NOT SENT —
  ..."`. The user-facing outcome dialog (`MINT_CONFIRMED_MESSAGE`) changed
  from "ID scanned successfully" to "Delivered — the website shows the
  result." for both tiers — the dialog states delivery status only, never
  the site's own verdict. Regression-proofed: `DeliveryVerdictLine` was
  temporarily stubbed back to the old always-PASS text and 5 of 8
  `DeliveryVerdictLineTest` cases failed against it before the real fix was
  restored. `VerifierRefusal`/`VerifierRefusalTest` cover the 409 case
  specifically; wrong-details re-entry and Diagnostics-tab routing fixed in
  the same commit.
- **`apps/demo` moved from `spikes/m2-handoff` (D73), commit `619af83`,
  with a JSON file store, tier-B already-registered handling, and LAN bind
  (commit `5f0cdd2`).** Duplicate-zktag rejection now persists across a
  server restart (the opening M3 POC's riskiest assumption) instead of
  living only in memory. M3 page pass (`aec100e`): layout, tier-A
  comparison table, threshold 18 hardcoded, README, customer guide, and a
  top-level `README.md` rewrite (version badge reads
  `packages/chiproof/package.json`, unaffected by this bump). PRD history
  v1.59–v1.62 recorded D76 (M3 origin fixed to
  `http://127.0.0.1:8787` via `adb reverse tcp:8787 tcp:8787`, Q50 Play HTTPS
  parked), D77 (tier-A "differs" column is nonce + challenge timestamps
  only, no signature — by design, D27), D78 (client trust list, FR10, moved
  to §6.5 S4 pending an attestation plug), and the S1/S1-evidence/exit-row
  updates above.
- **PRD (`docs/wiki/milestones.md`) §6.3 exit-criteria item 13** ("no
  scanner changes") is flagged as a real, unresolved exit-criterion gap:
  the M3 evidence gathered since S1–S3/D79 ran against a debug build
  carrying those scanner-side changes, not the released `v0.5.0` APK. This
  release is the owner's answer — option (a), cut a new release
  incorporating §6.5 S1–S3/D79 and re-baseline M3's "released APK" to
  `v0.6.0` — rather than option (b), re-running the M3-specific exit rows
  against the untouched `v0.5.0` APK. **Item 13's own row is not marked
  passed by this release**: cutting `v0.6.0` only gives M3 a released build
  to re-run its exit rows against next; the re-run itself is unfinished
  work, tracked separately.

## [0.5.0] — 2026-09-03

First lockstep release (D72): from this release, `packages/chiproof` and
`apps/scanner` share a single repo version, bumped together at every
release — chiproof is republished unchanged when only the app moved, so its
npm version always names the repo state. Closes out M2, the scanner
reference app: §6.2 items 1–25 complete, D66–D71 recorded, findings #18–#21
closed. chiproof code is unchanged since 0.4.0 (republished as 0.5.0 under
the lockstep rule); `apps/scanner` moves 0.2.0 → 0.5.0.

- **Docs (D71 device-confirmed, 2026-09-03 ~17:30–17:45, build `a61bcc8`): item 19 code
  removed, item 25 dialog mode sentence confirmed, tests 654/0.** Follow-up device session on the
  two commits D71 anticipated: `5cf39bf` (item 19/D71a — `ReportLog`/`MainActivity`/
  `ReportLogStore` dimming path removed) and `a61bcc8` (item 25/D71b — `OutcomeText.
  withModeSentence`, `SessionDisplay.modeLabel`). Owner confirmed every log entry now renders in
  the log view's normal text colour, no grey; a bare local scan on the NL ID card produced an
  outcome dialog reading "This scan was Mode A, anonymous.", matching mode A on the scan-pane
  status line and the log entry. Test counts on `a61bcc8`: 327 per variant × 2 = 654, 0 failures
  (was 660: −8 removed `ReportLogTest` dimming cases, +5 new `OutcomeTextTest` cases). §6.2 item
  19's exit-criteria row is filled in with the coder sha (was `<coder sha, pending>`); item 25's
  row moves from "Built, device-pending" to device-confirmed. New evidence recorded in section 14
  of `docs/logs/M2-DEVICE-SESSION-2026-09-03-PM-EVIDENCE.md`.
- **Docs (D71, 2026-09-03 ~15:30): item 19 withdrawn (Q44 closed as not wanted), item 25
  added (mode sentence in the outcome dialog), items 22/locked-button-wording owner-confirmed,
  item 18 device-confirmed.** Four owner decisions from the same device-session exchange, recorded
  before any code lands (scope gate, NO-GO #10): (a) item 19 (dim a completed run, built in
  `1bc345b`, device-observed 2026-09-03 PM as uniform grey when idle) is DROPPED — owner chose
  "drop dimming" over "keep as built"/"newest entry stays bright"; Q44 closes as "not wanted";
  §6.2 item 19 is marked WITHDRAWN (number reserved, not reused), exit-criteria row updated to
  "Withdrawn (D71a), code removed in `<coder sha, pending>`" pending a follow-up docs commit. (b)
  NEW §6.2 item 25: the terminal outcome dialog gains one sentence naming the presentation mode
  ("Mode A, anonymous" / "Mode B, recognisable to this site"), matching the existing status-line
  wording; entered the PRD before the code lands. (c) Item 22's glyph rule (an honest
  under-threshold outcome renders ✗) is owner-reviewed and confirmed, no change. (d) The
  locked-button wording ("Tap and verify" / "Tap and scan") is owner-reviewed and confirmed, no
  change. Also: item 18 (collapsed log entries, Q43) is now device-confirmed — the owner tapped an
  older collapsed entry and it expanded, in the same glance as the PM evidence page's section 13
  checks; exit-criteria row and Q43 updated the same way items 17/20/23 were in the prior commit.
  Addendum added to `docs/logs/M2-DEVICE-SESSION-2026-09-03-PM-EVIDENCE.md` section 13.
- **Docs (`apps/scanner`, M2 device session, 2026-09-03 PM, second pass): items 17/20/23
  device-confirmed, item 24 FIXED-IN-fb0e75f device-confirmed, item 19 observed as built.** A
  continuation of the same-day PM device session on the fix build (`fb0e75f`, versionName 0.2.0)
  closed out the four checks the first pass had recorded as "not exercised" plus a re-check of
  item 24's device FAIL. Item 24's version stamp is now visible on screen — the layout fix
  overturns the earlier device FAIL. Item 17 (tab switches to Scan on an incoming `av://` link)
  and item 20 (button verb "Verify"/"Scan") are both device-confirmed PASS. Item 23's remaining
  half ("Clear log" survives a swipe-away/reopen) is device-confirmed PASS. Item 19 (dim a
  completed run) is recorded as device-observed-as-built, not PASS/FAIL: with no scan in flight
  every log entry is terminal so all render equally dimmed by design — an owner decision on the
  dimming rule itself is still pending. New evidence recorded in section 13 of
  `docs/logs/M2-DEVICE-SESSION-2026-09-03-PM-EVIDENCE.md`.
- **Docs (`apps/scanner`, M2 device session, 2026-09-03 PM): exit-criteria row 1 re-run on the
  real build.** New evidence page
  `docs/logs/M2-DEVICE-SESSION-2026-09-03-PM-EVIDENCE.md` records device runs across three builds
  (`2525267`, `039fee7`, `7f25f40` v0.2.0). Reinstall zktag stability, masterlist two-bucket rule
  bucket (i), and mode A emitting no zktag after a mode-B presentation of the same document all
  PASS on the real build for the first time. Finding #21 (mode A never delivers a presentation) is
  reproduced failing on `039fee7` and confirmed fixed on `7f25f40` (a real bare tier-A `direct_post`
  against a live verifier). Finding #20 (unlogged lock early-exit guards) is device-confirmed
  fixed. Finding #19 is refined, not overturned: no second `RegularActivity` instance is ever seen
  handling a tag read post-fix, but a "Background activity launch blocked!" line continues to
  appear on every foreground-dispatched NFC intent — a harmless, unrelated side effect the
  `singleTask` fix was never trying to eliminate. Item 24 (visible version stamp) is a **device
  FAIL**: not found in either device-session log across all three builds — open. Q35/Q36's
  request-carried-threshold and honest-under-threshold paths are device-confirmed against a
  verifier spike started with a non-default threshold (99).
- **Fix (`apps/scanner`, §6.2 item 24 device FAIL 2026-09-03): version stamp footer now visible on screen.** `activity_main.xml`'s pane-container `FrameLayout` was `match_parent` with no `layout_weight` inside the root vertical `LinearLayout`, so it consumed all remaining height and laid `version_stamp_view` out below the screen edge; changed to `0dp` height + `layout_weight="1"`. (`ReportLog.kt`'s per-entry technical-block stamp line is unaffected — separately, it only renders when a log entry is expanded, which explains why the owner saw no stamp anywhere.)
- **Fix (`apps/scanner`, finding #19, D70(d)): `RegularActivity` launch mode
  is `singleTask`.** Every `av://` and NFC (`TECH_DISCOVERED`) intent now
  lands in the one live instance via `onNewIntent` instead of risking a
  second instance in a separate task, which the 2026-09-03 device session
  found going invisible and having its manifest-level intent-filter start
  blocked by Android's background-activity-launch hardening. Owner-approved
  2026-09-03 ~13:05; built in `039fee7`. Device re-check (a Chrome-launched
  and a camera-app-launched link both landing in and reusing the same
  instance) is still pending. See `.claude/remember/findings.md` #19;
  decisions.md D70(d); milestones.md exit-criteria table.
- **Test (`apps/scanner`, M2 exit-criteria row 1): masterlist two-bucket
  rule bucket (ii) unit-proven on the real build.** `M0Probe.passiveAuth`'s
  inline `CertPathValidator` call is extracted into a new pure
  `M0Probe.checkTrustPath(dsCerts, masterList): TrustPathResult`
  (behavior-preserving — `passiveAuth` now calls it, same exception-class
  message format). This is the narrowest seam that decides "is the
  presenting issuer's CSCA present in an already-loaded, well-formed trust
  store" without needing a real chip read. New
  `PassiveAuthTrustTest` synthesizes a self-signed CSCA and a DS cert signed
  by it (BouncyCastle `JcaX509v3CertificateBuilder`) and covers: (a) trust
  store containing the issuing CSCA => `Trusted`; (b) well-formed trust
  store lacking that CSCA => `NotTrusted("CertPathValidatorException")`,
  reconstructed into `Verdict.no(...)` (`ok:true, allowed:false`), never
  `Verdict.unknown(...)`; (c) an expired document-signer cert => not
  trusted (PKIX path validation checks `notBefore`/`notAfter` for every
  cert in the path, not just signatures — confirmed, no finding); (d) a
  half-loaded masterlist stays a `passiveAuth`-level `ok:false`, never
  reaching this seam at all. Verified non-vacuous: temporarily mutating
  `checkTrustPath` to always return `Trusted` fails 2 of the 4 new tests
  (the trusted/not-trusted pair), confirming they exercise real behavior,
  then reverted. `MasterlistVerifierTest` already covers bucket (i)
  (half-truncated CMS => `ok:false`) fully on the real bundled masterlist;
  this closes the unit-level gap on bucket (ii) that only existed as
  on-device evidence from the old M2-opening spike's `loadMasterList`
  (`excludeAnchorFor`), a code path the real build does not call. Unit
  tests 592 → 600 (296×2 → 300×2), 0 failures (measured directly from this
  worktree's own baseline run at `1a8ab6d`, not the `576` figure quoted in
  the prior CHANGELOG entry above — that entry predates two later commits,
  `8c063ec`/`039fee7`, that also added tests without updating it). That
  on-device spike evidence (2026-08-31) still stands and is not re-run here — a
  planted-negative device run of the real build remains a separate,
  outstanding exit-criteria item (see `docs/wiki/milestones.md`).
- **Fix (`apps/scanner`, finding #21, §6.2 item 9): mode A never delivered a
  presentation — the "ships bare (`evidence: []`)" MUST was unmet, and item
  15's blocking modal was missing for that outcome.** `MintGate.mayMint`
  folded EVERY mode A read outcome (successful or not) into the same "not
  met" branch mode B uses for a real read failure, so a mode A holder whose
  read passed the SAME `verdict.ok && verdict.allowed == true` integrity
  check mode B mints on never actually `direct_post`ed anything — device log
  evidence (2026-09-03 13:27, NL card): `mint_gate: NOT MET`, "Read OK —
  nothing sent", no `direct_post`, no dialog, the spike transaction left
  pending forever. `MintGate.actionFor(modeIsB, verdict)` replaces the
  single boolean with a 3-way `Action` (`MintB` / `PresentBareA` / `None`,
  6 new truth-table unit tests); `mayMint` is kept, unchanged in meaning,
  for the exact "may mode B mint" question every existing caller/test
  already asked. New `MainActivity.presentBareA`/`presentBareAOnBackground`
  build and send a bare tier-A presentation
  (`HandoffClient.buildPresentation("A", claim, challenge, zktag = null,
  evidence = emptyList())`) for a mode-A holder with a verified pending
  handoff — the same Q35/Q36 refuse-loudly threshold/DOB branches and
  `MintOutcome` honest-under-threshold classification as mode B's
  `mintAndMaybeHandoff`, minus every identity-touching step: no zktag, no
  `DeviceKey`, no biometric prompt. A mode-A local scan with no pending
  handoff keeps its existing "Read OK — nothing sent" report, now also
  paired with item 15's blocking dialog — previously the one silent
  `return` left in the file. Mode B's own not-met branch (masterlist
  real-no / integrity failure) is unchanged by design; no dialog was ever
  shown there and none was added, out of scope for #21. Verified two ways:
  a new `HandoffClientTest` pins the exact bare-tier-A JSON shape (no
  `zktag` key, `evidence: []`, claim carries only
  `over_threshold`/`threshold`, same `challenge` object untouched);
  `spikes/m2-handoff/verify-mode-a-bare.mjs` drove a LIVE spike instance
  with a hand-built presentation following the same rules — `over_threshold:
  true` polled back `{ok:true, allowed:true, tier:"A", evidence:[]}`,
  `over_threshold: false` polled back `{ok:true, allowed:false,
  reason:"under_threshold"}`, both against the real chiproof verifier
  inside the spike (not a mock). Unit tests 592 → 610 (296×2 → 305×2), 0
  failures. Device-pending: no real Pixel 6a run of the fixed mode-A path
  yet. See `.claude/remember/findings.md` #21.
- **Feature (`apps/scanner`, §6.2 item 24, D70(c)): version stamp — `versionName`
  + short git SHA on the scan pane and in each log entry's technical
  line.** `app/build.gradle.kts` computes the short SHA once at configure
  time via `ProcessBuilder` (`git rev-parse --short=7 HEAD`, `-dirty`
  suffix if `git status --porcelain` is non-empty, `nogit` fallback if git
  itself is unavailable) and exposes it as `BuildConfig.GIT_SHA`. A new
  pure `VersionStamp.format(versionName, sha)` (literal-expectation unit
  tests, `VersionStampTest`) builds the `"v<versionName> (<sha>)"` string;
  a new non-interactive footer `TextView` (`version_stamp_view`) on
  `activity_main.xml`, set once from `MainActivity.onCreate`, shows it on
  the scan pane; `ReportLog.renderEntry`'s `▸ technical:` header line
  carries the same stamp (`▸ technical: · build v<versionName>
  (<sha>)`) — the one place a log entry's technical line is composed.
  `versionName` bumped `0.1.0` → `0.2.0` (this round's items 17-24;
  proposed by the coder, owner-overturnable). The debug launcher label
  (item 21) is NOT extended with the SHA — doing so via `resValue` would
  collide with the existing static `app_name` string resource in
  `src/debug/res/values/strings.xml`; extending it correctly needs a
  second, coordinated change outside this task's scope, so it is left
  alone. Verified: `assembleRegularDebug`, `aapt2 dump badging` shows
  `versionName='0.2.0'`, and the built commit's short SHA is present,
  verbatim, in the APK's `classes3.dex`. Unit tests 570 → 576 (285×2 →
  288×2), 0 failures.
- **Feature (§6.2 item 22, D70(a)): outcome glyph on collapsed log entries,
  built.** Each `ReportLog` entry now carries a new `Outcome` enum
  ({PENDING, PASS, FAIL}), set at the same single write site
  ([ReportLog.append]) that already sets `terminalFlags`, classified by
  `MainActivity` from types it already has (`DeliveryResult`,
  `M0Probe.Verdict.ok`, each diagnostic probe's own `failed` boolean) —
  never parsed from the report string. Rendered as a fixed Unicode prefix
  ("✓ "/"✗ "/"… ") on the entry's title line, baked into the stored text so
  both the collapsed and expanded views show it identically. The PASS/FAIL
  rule (e.g. an honest under-threshold refusal is FAIL, not PASS) is
  documented in `ReportLog.Outcome`'s own KDoc as owner-overturnable. 11 new
  `ReportLogTest` cases. See milestones.md item 22; questions.md Q43/Q44.
- **Feature (§6.2 item 23, D70(b)): value-free log persisted in app-private
  storage; "Clear log" control, built.** `ReportLogStore` (new, pure,
  Android-free) serializes/deserializes `ReportLog`'s entries/expanded/
  terminal/outcome state to a single JSON file in `filesDir`, written
  atomically (temp file + rename) on every entry append/replace/toggle;
  D59's 20-entry cap is enforced again on load. Loaded in `onCreate` before
  first render, with the existing `onSaveInstanceState` Bundle path kept as
  the fast/authoritative path for an in-process Activity recreation (it
  always wins when present) — disk is the durable path for a cold start
  after process death. No MRZ/zktag/nonce/key material is ever threaded
  through the new persistence code (item 6 unchanged: `wipeSession` never
  calls it). A new "Clear log" button empties both memory and disk and logs
  `M2 stage: log cleared by user (entries=<n>)`. 10 new `ReportLogStoreTest`
  cases (round-trip, corrupt-file recovery, cap-on-load). See milestones.md
  item 23; questions.md Q38.
- **Correction: two commit bodies on this branch cite wrong unit-test
  arithmetic.** `1c5fef4` (item 22) claims "306 unit tests pass (was 285)" —
  the true per-variant count after that commit's 11 new `ReportLogTest`
  cases is 296 (285 + 11), not 306. `d78a4dc` (item 23) claims "622 unit
  tests pass (was 306, plus the 10 new x2 build variants)" — the true
  per-variant count after that commit's 10 new `ReportLogStoreTest` cases
  is 306 (296 + 10), not 622 (which is neither the per-variant nor the
  combined figure). Not rewriting either commit's history; recorded here
  instead. Reconciled on this branch — which also carries findings #19/#20
  (§6.2 item 24's version stamp, `singleTask`, and the lock-guard logging
  fix, none of which either isolated worktree-branch commit had) plus the
  masterlist bucket-(ii) test — the actual final count after both
  cherry-picks, measured from `app/build/test-results/**/*.xml`, is 321
  unit tests per build variant (642 combined across
  `testRegularDebugUnitTest`/`testRegularReleaseUnitTest`), 0 failures.
- **Docs (D70): three new §6.2 ENHANCEMENT items recorded from the 2026-09-03
  device session, before build (scope gate, NO-GO #10).** Item 22: a
  pass/fail/pending glyph on each collapsed log entry's title line, derived
  from item 19's existing terminal-outcome state (no new state, no document
  data) — **now built, see above.** Item 23: the value-free per-scan log
  (item 16) must persist across process death/app restart in app-private
  storage, subject to the D59 20-entry cap, with a "Clear log" control —
  promoting D64's deferred Option B; the in-flight-mint-loss case (finding
  #16/Q38) stays "accept and disclose," unchanged by persistence — **now
  built, see above.** Item 24: the scan pane and each log entry's
  `▸ technical:` line must show `versionName` plus the short git SHA the
  build came from, after the device's three reader apps (M0 spike, M2
  session POC, scanner) proved indistinguishable by version; only the
  scanner resolves `av://`, so link routing was never at risk. Not yet
  built. See decisions.md D70; milestones.md §6.2 items 22–24; questions.md
  Q38/Q43/Q44.
- **Docs: new finding #19 — two live `RegularActivity` instances across two
  tasks, unlocked `TECH_DISCOVERED` starts blocked by Android's
  background-activity-launch hardening.** One instance from Chrome's task,
  one from the camera app's task; a manifest-level NFC start against the
  invisible instance was blocked twice (12:56:18, 12:57:20). Benign today
  (unlocked taps are ignored by design) but a structural single-ownership
  violation — two instances hold independent handoff/session state.
  Proposed fix `android:launchMode="singleTask"`, owner ruling pending. See
  `.claude/remember/findings.md` #19.
- **Fix (`.claude/remember/findings.md` #20): `apps/scanner`'s `lockModeAndArm` early-exit
  guards are now logged; incomplete fields raise a blocking dialog.** Device-found 2026-09-03:
  tapping "Verify" with an incomplete document number/date of birth/expiry (or while a pending
  handoff's request was still verifying) showed a Snackbar with no matching `Log` call, making a
  real, completed guard indistinguishable from a hang. A new pure predicate,
  `LockPrecondition.evaluate` (`LockPrecondition.kt`, 8 unit tests), classifies the two conditions;
  the incomplete-fields case now shows `showBlockingOutcomeDialog` with a plain-language message and
  `Log.w` (field-presence booleans only, never values), using `isAccessEstablishmentFailure = true`
  so dismissal does not clear a legitimate pending handoff or wipe the MRZ fields already typed
  (finding #12's rule against a dismissal destroying in-flight state as a side effect). The
  still-verifying case stays a Snackbar with a new `Log.i`. A full audit of every other
  `Snackbar`/`showBlockingOutcomeDialog` call site in `MainActivity.kt` found each already paired
  with a log line. Tests 285 → 293 (×2 build variants = 570 → 586), 0 failures. No device
  confirmation yet — source- and unit-test-verified only.
- **Fix (finding #19): `apps/scanner`'s `RegularActivity` is `singleTask`,
  not `singleTop`.** Device evidence 2026-09-03 12:54–12:57: a Chrome-tapped
  `av://` link and a camera-app-scanned `av://` link each opened their own
  task, producing two live `RegularActivity` instances — two independent
  holders of handoff/session state — and a subsequent NFC tag tap routed by
  `armNfcDispatch`'s foreground-dispatch `PendingIntent` at the invisible one
  was blocked by Android's background-activity-launch hardening.
  `singleTask` (not `singleInstance` — this app never launches a second
  activity into the task, so `singleInstance`'s extra restriction buys
  nothing here) collapses both launch paths onto one instance in one task;
  a live instance receives the second link via `onNewIntent`, synchronously,
  with no recreation and so no state loss (`handleIncomingIntent`'s
  `av://`/`TECH_DISCOVERED` branches and `HandoffAdmission`'s guards are
  unchanged). Verified `launchMode=2` in the built debug APK's manifest via
  `aapt2 dump xmltree`. See `.claude/remember/findings.md` #19.
- **Fix (D69): `apps/scanner`'s in-app Google Code Scanner is removed
  entirely — the QR route is a camera-app + `av://` app link, with no
  scanner dependency of any kind.** Same-day reversal of the previous
  entry's D68(b) fix, after a device test: `play-services-code-scanner`
  still runs its scan UI in a Play services process, pulls Google's
  data-transport telemetry into the merged manifest, and downloads its
  scanning module from Google on first use — the app must be an
  independent tool with zero doubt about bytes reaching Google.
  `implementation(libs.play.services.code.scanner)` and its
  `libs.versions.toml` entry are removed; `MainActivity.kt`'s
  `qrScanner`/`launchQrScan` and imports, and the "Scan QR" button, are
  deleted; a one-line non-interactive hint replaces the button ("On
  another device? Scan the site's QR with your camera app, then tap the
  link."). The manual-paste field (`handoff_manual_input` /
  `applyPendingHandoffText`) is unchanged. The alternative route was
  device-proven, not merely proposed: Pixel Camera scanned the spike's
  rendered QR and fired the `av://` VIEW intent straight into the scanner
  twice (origin `http://127.0.0.1:8788`, `signature_verified=true`), since
  there is no public Android intent to launch a camera app directly into
  QR-scanning mode. Merged release manifest re-verified clean of
  `GmsBarcodeScanningDelegateActivity`/`MlKit*`/`datatransport`/
  `GoogleApiActivity`; `aapt2 dump permissions` on the debug APK carries no
  `CAMERA` or Google-services permission. `.claude/remember/findings.md`
  #18's decode half is CLOSED by this decision. See decisions.md D69;
  milestones.md §6.2 items 8/11; `docs/logs/M2-DEVICE-SESSION-2026-09-03-EVIDENCE.md`
  check 7.
- **Docs (D69): supersedes D68(b) — in-app QR scanner ruled out, native
  camera-app route ruled in.** decisions.md gains D69 (heading now
  D1–D69); milestones.md §6.2 items 8 and 11 amended; history.md gains
  v1.51; `docs/logs/M2-DEVICE-SESSION-2026-09-03-EVIDENCE.md` gains "Check
  7 — native camera QR route"; `apps/scanner/README.md` and
  `spikes/m2-handoff/README.md` describe the camera-app route.
- **Docs: end-of-round sweep** — `docs/index.md` line counts/ranges regenerated,
  `history.md` intro version bumped, D-range metadata updated to D1–D68,
  `learnings.md` gets 2026-09-02/09-03 entries, and worktree commit shas cited
  in `findings.md`/`questions.md` remapped to their branch equivalents.
- **Feature (§6.2 item 21, D67, ENHANCEMENT): launcher-distinguishable app
  built.** `apps/scanner` gets its own adaptive launcher icon — solid
  brand-colour background (`colorPrimary` `#009688`, reused from the app's
  existing theme, not a new palette pick), a monochrome white
  `verified_user` glyph foreground plus matching themed-icon (Android 13+)
  layer, replacing the inherited byte-identical passportreader icon set
  (five legacy `mipmap-*dpi/ic_launcher.png` fallbacks and `ic_launcher-web.png`
  removed as unreferenced — `minSdk 30` means only the `mipmap-anydpi-v26`
  adaptive-icon XML is ever resolved). Release label changed from
  "zkagent scanner (reference)" to "zkagent Scanner"; a new
  `app/src/debug/res/values/strings.xml` overrides it to
  "zkagent Scanner (Debug)" for debug builds, paired with a debug-only
  foreground override (`app/src/debug/res/drawable/ic_launcher_foreground.xml`)
  adding a small orange corner badge, so a release+debug side-by-side
  install is also distinguishable. `spikes/m0`/`spikes/m2-scan` intentionally
  untouched (frozen spike forks, out of this item's scope — flagged to the
  owner in Q48 if they're expected to stay installed long-term). Built and
  test-verified only; device confirmation still pending. Implements Option A
  of the coder's Q48 proposal (owner-approved 2026-09-03). See Q48;
  decisions.md D67; milestones.md §6.2 item 21.
- **Feature (§6.2 item 19, D67/Q44): dim a completed run.** `ReportLog`
  gains a second parallel flag list, `terminalFlags` (same index space as
  `entries`/`expandedFlags`), derived from the SAME pending/terminal model
  `append`'s own `attemptId`/`pending` parameters already track — never a
  new flag guessed from string content. `rendered()` gains a
  `dimmedTextColor` parameter applying a `ForegroundColorSpan` over every
  terminal entry's whole displayed range. `MainActivity.
  dimmedLogEntryColor()` derives the color from `logView`'s own configured
  text color at ~60% alpha, never a hardcoded color. Terminal state
  persists across recreation via a new `STATE_LOG_TERMINAL` Bundle key.
  Note: item 19's approved MUST text is dimming only, not the original
  Q44 "ticked checkboxes" phrasing — no checkbox was added; flagged for
  owner review. 8 new `ReportLogTest` cases. Built, device verification
  pending. Commit `a55ad9f`.
- **Feature (§6.2 item 18, D67/Q43): log entries collapsed by default,
  per-entry toggle.** `ReportLog` owns a new parallel `expandedFlags` list
  (same index space as `entries`), collapsed (`false`) by default for every
  newly-added entry and kept in lockstep through append/replace/evict/
  clear/restore; `rendered()` shows a collapsed entry's title line only
  and an expanded one's unmodified full block — `entriesSnapshot()`, the
  stored/persisted content, is never touched, matching item 18's "content
  unchanged" MUST. `MainActivity` wires a `ClickableSpan` over each
  title line (`logView.movementMethod = LinkMovementMethod.getInstance()`)
  through a new `onLogEntryTapped`/`refreshLogView` pair; expand state
  persists across Activity recreation via a new `STATE_LOG_EXPANDED`
  Bundle key. A replaced (pending -> terminal) entry keeps its prior
  expand state — design choice, flagged for owner review. 11 new
  `ReportLogTest` cases. Built, device verification pending. Commit
  `2837b9a`.
- **Feature (§6.2 item 17, D67/Q39): incoming handoff intent switches to the
  Scan pane.** `PaneState.onIncomingHandoffIntent(admitted: Boolean)` is a
  new writer on the same single owner of the tab index (finding #1, D58 step
  2 — not a second owner); `MainActivity.handleIncomingIntent`'s already-
  admitted `av://` branch calls it, then `showPane()`, before
  `beginHandoffVerification`, so the switch lands before the read begins. A
  refused (`HandoffAdmission`) intent never reaches the call — leaves the
  tab untouched, per the MUST NOT. Not fenced via `LifecycleFence`: the
  write is synchronous inside `onNewIntent`, never the late-async-landing
  shape that class guards against — flagged for owner review. 5 new
  `PaneStateTest` cases. Built, device verification pending. Commit
  `ee45300`.
- **Feature (§6.2 item 20, D68): scan-action button verb reads "Verify"/"Scan"
  as a pure projection of handoff state — no new control.** Owner ruled
  against the coder's proposed passive-banner shape: the existing single
  scan-action button changes its VERB instead. Reads "Verify" while a
  VERIFIED `av://` handoff request is pending or is driving the current
  lock; reads "Scan" otherwise. `SessionDisplay.LockButtonLabel`'s prior
  `DEFAULT`/`TAP_AND_SCAN` pair becomes `SCAN`/`VERIFY`/`TAP_AND_SCAN`/
  `TAP_AND_VERIFY`; the LOCKED verb is driven by the lock-time
  `authorizedHandoff != null` snapshot (D58 step 3's own pattern), never the
  live handoff state, so a foreign handoff's async verification resolving
  after a bare lock cannot flip the verb — mirrors the existing "locked
  wins" immunity the mode/handoff text already has. Q40's "Tap and scan"
  waiting-frame is preserved unchanged for a non-handoff lock; where it
  would collide with item 20's verb, the locked+handoff-driven case reads
  "Tap and verify" (a coder wording decision named in D68, not yet
  owner-approved). 10 new unit tests, including an explicit REFUSED-handoff
  → "Scan" case and a foreign-handoff-after-bare-lock immunity case (504 ->
  524 passing per pair of variants). Not yet device-confirmed (Q45).
- **Fix (Q36 follow-up): honest-under-threshold outcome now driven by this
  device's OWN computed answer on an accepted `direct_post`, not only by a
  body verdict.** `MintOutcome.classify` previously read the response
  body's `allowed:false` FIRST and `claimedOverThreshold` only as a
  tie-breaker underneath it — against `spikes/m2-handoff`'s reference
  server, whose `direct_post` echoes only `{accepted:true}` (no `allowed`
  key at all), an under-threshold holder therefore always landed on
  `AcceptedOrUnknown` and saw the generic success dialog: WRONG, since this
  device already knows from its own signed claim that the holder is under
  threshold. `classify` now reads `claimedOverThreshold` first:
  `over_threshold:false` is always `HonestUnderThreshold`, with or without
  a body verdict; a body verdict, when present, may only make the outcome
  STRICTER (demote a `claimedOverThreshold:true` claim to
  `RefusedOtherReason` on an explicit body `allowed:false`), never override
  an honest `false` back to a false success. Only the boolean and threshold
  are logged (`M2 stage: age check — over_threshold=... threshold=...`,
  unchanged) — no date of birth. 5 new/revised unit tests in
  `MintOutcomeTest` covering both directions.
- **Fix (finding #18, D68 part b): `apps/scanner`'s QR fallback replaces the
  thumbnail capture with a live camera barcode scanner.** The
  `TakePicturePreview` + `QrCapture` (zxing-core) single-photo decode path —
  which could not decode a laptop-screen-rendered `av://` link — is
  removed. `MainActivity`'s "Scan QR" button now launches Google's Code
  Scanner API (`com.google.android.gms:play-services-code-scanner:16.1.0`),
  chosen over ML Kit's bundled `barcode-scanning` because its scan UI runs
  inside a Play-services-owned delegate activity: `aapt2 dump permissions`
  on the built debug APK is identical to the pre-change baseline — no
  `CAMERA` permission or any other new permission was added, and the
  release manifest merge carries no new `<uses-permission>` or network
  config change. Decoded text still feeds `applyPendingHandoffText`
  unchanged, the same target function the manual-paste path already used.
  The three already-logged Snackbars on this path (cancel/no-code) are
  unaffected. `.claude/remember/findings.md` #18 is now FIXED (both
  halves) — not yet device-confirmed against a real laptop-screen QR.
- **Docs (D68 part b): finding #18's decode half ruled — keep QR, replace with a
  live camera scanner.** Owner ruling amends `docs/wiki/milestones.md` §6.2
  item 8: the QR cross-device fallback's inbound capture becomes a live
  camera barcode scanner (Google Code Scanner API,
  `com.google.android.gms:play-services-code-scanner`, chosen over ML Kit's
  bundled `barcode-scanning` for adding no manifest permission and no
  app-owned network surface) in place of the `TakePicturePreview` +
  `QrCapture` (zxing-core) single-photo thumbnail decode that could not
  decode a laptop-screen-rendered `av://` link. Decoded text still feeds
  `applyPendingHandoffText`, unchanged. The verifier spike
  (`spikes/m2-handoff/server.mjs`) will render `app_link_av` as a real QR
  image (npm `qrcode`, spike-only) alongside the existing text link.
  `.claude/remember/findings.md` #18's decode half moves OPEN → FIX in
  flight. Docs only this commit, no code touched.
- **Docs (D66/D67): Q36 resolved (real in-app age answer); Q39/Q40/Q43/Q44/Q45/Q48
  ruled; exit-criteria row 1 corrected.** D66 resolves Q36 — the scanner will
  compute a real over/under answer in-app, in a pure class, at mint time, from
  the DG1 date of birth against the D28-coarsened `current_date` with the
  Q35-sourced threshold; an under-threshold holder still gets an honest
  `over_threshold:false` mint and handoff, and a blocking dialog states the
  threshold was not met — build in flight, not yet implemented or
  device-confirmed. D67 closes Q40 (owner sign-off on "Tap and scan") and
  approves Q39/Q43/Q44/Q45/Q48 into `docs/wiki/milestones.md` §6.2 as five new
  MUST-language, ENHANCEMENT-tagged items (17-21); Q45/Q48 leave wording/design
  undecided by design ("coder proposes, owner approves" at build time). Also
  corrected: the M2 exit-criteria table's row 1 previously implied the three
  `M2-SCAN-EVIDENCE.md` checkpoints had been re-run on the real build — they
  have not; the row now states spike evidence only (2026-08-31), device
  session pending. Docs only, no code touched this session.
- **Fix (Q36/D66): scanner signs a REAL over/under-threshold answer, never
  `true` unconditionally.** `apps/scanner`'s `mintAndMaybeHandoff` previously
  signed `over_threshold: true` for every mint-B, regardless of the document
  holder's actual age — every prior "PASS (minted)" run was evidence about
  plumbing, not age. A new pure `AgeCheck` object computes the real answer
  from the chip's own DG1 date of birth (`MRZInfo.getDateOfBirth()`, ICAO 9303
  `YYMMDD`) against D28's client-side-coarsened current date (introduced here
  as the mint's one clock read — no other current-date coarsening existed in
  `apps/scanner` to reuse), using the standard ICAO 9303 MRZ sliding-century
  window and a birthday-on-or-after rule (29 Feb treated as 1 March in a
  non-leap threshold year) — both stated as owner-overturnable in `AgeCheck`'s
  class doc. An unparsable date of birth refuses the mint the same way Q35's
  absent-threshold branch does (no default). The under-threshold path still
  mints and hands off exactly as before; a new `MintOutcome` object tells an
  honest, expected `allowed:false` refusal (this device already claimed
  `over_threshold:false`) apart from any other kind of verifier refusal, so
  the two are no longer both reported as a generic "site rejected" plumbing
  failure — the blocking dialog and the `ReportLog` entry's `result` line both
  read "The site's age threshold was not met." Also cross-checked
  `Canonical`/`EvidenceSigner`'s byte layout against a `chiproof`-derived known
  vector for `over_threshold:false` (already correct — no boolean
  special-casing existed — added as a regression test). 29 new unit tests
  (`AgeCheckTest`, `MintOutcomeTest`, plus one each in `CanonicalTest`/
  `EvidenceSignerTest`; 223 -> 252 passing per variant).
- **Fix (Q35): scanner signs the verified request's threshold, never a
  hardcoded `18`.** `apps/scanner`'s `mintAndMaybeHandoff` previously signed
  `threshold = 18` unconditionally, ignoring whatever the verifier's request
  object actually asked for. `RequestTrust.thresholdOf` (pure extractor,
  mirroring `tierOf`/`expiresAtOf`) now reads the already-signed, nonce-bound
  `zkagent.challenge.threshold` field; absent, non-integer, or non-positive
  values fail loudly — the mint is refused (log + `ReportLog` entry +
  blocking dialog, no default) before any claim is built, mirroring item
  13's tier-refusal discipline. Closes D48's threshold-from-request MUST;
  `over_threshold` remains unconditionally `true` (Q36, unchanged, still
  open). 10 new unit tests in `RequestTrustTest` (213 -> 223 passing).
- Finding #18 (logging half) FIXED: `apps/scanner`'s three unlogged Snackbar sites in
  `MainActivity.kt` (QR capture cancelled, no QR decoded, unrecognised pasted/QR handoff text)
  each now log a value-free `Log.i`/`Log.w` line beside the Snackbar (length/fixed-scheme-prefix
  only — never the pasted text itself). The decode half of #18 (low-resolution QR thumbnail
  capture) remains OPEN, pending owner ruling. See `.claude/remember/findings.md` #18.
- `apps/scanner`'s `PaneState.kt` class doc corrected: rotation no longer recreates the Activity
  after D63's portrait lock (`d406f4b`); recreation now comes from other config changes only. The
  tab-index race/ownership reasoning is unaffected.
- Freeze lifted (D65).
- **Device session 2026-09-03 clears the D57/D60 freeze's remaining verification-debt
  items; the lift was ruled the same day, see D65 above.** Verified on the Pixel 6a: Q47's
  input-focus fix (`0b71957`) confirmed by owner eye ("cursor fixed"); D63's
  portrait lock (`d406f4b`) confirmed under both auto-rotate settings; the
  `BiometricPrompt` fence (finding #5/#16, D64 Option A) reproduced live —
  evidence left the device via a completed `direct_post` while the phone showed
  and logged nothing, exactly as disclosed; the QR-scan/manual-paste handoff path
  confirmed fenced under a mid-read recreation; finding #10/D61 device-proven
  against a genuinely foreign origin (`127.0.0.1:18787`), cross-checked against
  that origin's own verifier state. **Finding #6 note**: the mid-read branch of
  `HandoffAdmission.mayStartTagRead` is confirmed NOT reachable on device with
  real cards — the NFC stack serialises tag sessions and an in-flight read fails
  before a second discovery could occur; the fix stays proven by unit test and
  source trace only, recorded honestly rather than claimed as device-verified.
  **New finding #18** (non-blocking, not a freeze item): "Scan QR" uses a
  low-resolution preview thumbnail that does not decode a laptop-screen-sized
  `av://` link, and three Snackbars on that path have no matching log line. See
  `docs/logs/M2-DEVICE-SESSION-2026-09-03-EVIDENCE.md`, `docs/wiki/decisions.md`
  D57/D60, `docs/wiki/questions.md` Q47, `.claude/remember/findings.md`
  #6/#10/#16/#17/#18. Docs only, no code touched this session.
- **Owner rulings D61-D64: freeze exit criterion (3) MET; D57/D60 freeze not yet
  lifted.** D61 closes finding #10 (`av://` hijack) by construction —
  `HandoffAdmission` is now permanent policy, not a kept-by-recommendation
  stopgap; device proof against a genuinely foreign origin is still owed. D62
  closes finding #11 (biometric prompt origin disclosure) — the site-named
  prompt title is accepted as the fix, owner-confirmed on device. D63 locks
  `AndroidManifest.xml` `screenOrientation` to portrait (was `fullSensor`,
  landing in a follow-up commit on this branch), closing finding #4's
  rotation vector only; the non-rotation part of #4 carries to the next
  module's `SessionState` design item. D64 closes finding #16 and Q38 as
  Option A (accept and disclose): a mid-`direct_post` recreation still
  delivers the proof to the site while the phone shows nothing; zero code,
  D44's log stands unamended; Option B (an on-disk "sent, awaiting result"
  marker) is deferred to the next module's list. D57's exit criterion (3)
  is now MET by D61/D62, but the freeze's actual lift is withheld pending a
  dedicated device session and is not recorded here. Q47 (input-focus
  steal) has a fix in flight from a coder (`clearFocus()` plus hiding the
  keyboard after the `DatePickerDialog`), not yet device-confirmed — marked
  "fix in flight, device check pending," not FIXED. See `docs/wiki/decisions.md`
  D61-D64, `docs/wiki/questions.md` Q38/Q47, `.claude/remember/findings.md`
  #4/#10/#11/#16/#17. Docs only, no code touched this session.
- **`apps/scanner` — finding #6 residual (a) retired: mid-read tag-refusal
  Snackbar removed by owner decision.** `57f5ddd` removes the mid-read
  Snackbar and its `TAG_REFUSED_MID_READ_MESSAGE` constant from the NFC
  branch of `handleIncomingIntent` — a refused mid-read tag is normally the
  same physical card the user is already holding, so no user-facing message
  is needed. The static `Log.w` line and the `HandoffAdmission.mayStartTagRead`
  gate itself are unchanged and still fire. Tests 208, 0 failures. No device
  evidence for the guard firing — none was attached this session.
- **`apps/scanner` — finding #8 fully closed: `M0Probe.tryActiveAuth`'s
  three-state decision extracted and unit-tested.** `840779c` extracts
  `M0Probe.tryActiveAuth`'s DG15-absent/verified/failed three-state decision
  to a pure `ChipAuthClassification.fromActiveAuth(...)`, closing the
  narrower gap left open inside finding #8 after `651ecd5`. JMRTD I/O stays
  inline; detail strings byte-identical. 5 new hand-written tests, added
  TDD-style (compile-error red confirmed, then green). Tests 208 → 213, 0
  failures.
- **`apps/scanner` — Q46 fixed: MRZ input label corrected to "Document
  number."** `d4653b9` changes `strings.xml` `input_passport_number` from
  "Passport number" to "Document number" (owner's stated preference,
  Q46) — resource id and `passportNumberView` field name unchanged on
  purpose. Worked as a fix now, per owner direction 2026-09-02, rather than
  left deferred to the shared UI pass. No device evidence.
- **`apps/scanner` — Q47 investigated, not fixed: input-focus steal on the
  document-number field.** Traced every app-code focus mechanism
  (`requestFocus`, `TextWatcher`/`OnFocusChangeListener`/`clearFocus`, the
  date fields' `DatePickerDialog` callbacks, `showPane`/`SessionDisplay`/
  `PaneVisibility`) and ruled all of them out as the cause. Standing,
  unconfirmed hypothesis: Android's own default post-dialog focus
  restoration landing on `input_passport_number`, the form's only
  touch-focusable field — a framework mechanism, not app code, requiring a
  device repro to confirm or refute; none was performed this session. Also
  flagged a wording discrepancy in the existing repro evidence
  (`docs/logs/M2-FENCE-EVIDENCE.md`) for the owner to sharpen. See
  `.claude/remember/findings.md` #17 for the full record.

- **`apps/scanner` — finding #5 (fence): fix-ledger doc-drift bullet cleared.**
  `e13dab0` rewrites `LifecycleFence.kt`'s KDoc so its thread-safety proof no
  longer enumerates two syntactic forms (`runOnUiThread`, `onPostExecute`) as
  exhaustive. It now states the real invariant — every `passes()` read is a
  main-thread landing — lists the three forms actually observed (10
  `runOnUiThread`, 1 `onPostExecute`, 2 main-executor `BiometricPrompt`
  callbacks = 13 sites) as observed-not-exhaustive, and names the hazard
  predicate itself as the criterion for any future site. This closes the
  single open `.claude/remember/fix-ledger.md` bullet (ledger now 0 bullets;
  the file is gitignored). Doc-only: the `72e0b2c` BiometricPrompt fence
  guard remains without device evidence. Tests 184/0, unchanged.
- **`apps/scanner` — finding #8 fixed: chip-auth classification extracted
  and unit-tested for the first time.** `651ecd5` adds a pure
  `ChipAuthClassification` object (`fromDg14`, `combine`, `label`,
  `technical`) that replaces the inline DG14 decision, the CA+AA combine
  rule, and both owner-approved D53 string mappings previously inline in
  `MainActivity` — I/O stays inline, only the decision moved, and the
  rendered strings are byte-identical to before. New
  `ChipAuthClassificationTest.kt` (20 tests: a hand-written 3×3 combine
  truth table, 4 DG14 cases, NOT_SUPPORTED never contains "false"/"Not
  verified", FAILED contains "Not verified", three distinct labels). Tests
  184 → 204, 0 failures. **Noticed, not changed**: `M0Probe.tryActiveAuth`
  (`M0Probe.kt` ~:238) still holds its own separate inline
  VERIFIED/NOT_SUPPORTED/FAILED decision with no direct unit test — the
  same finding's narrower second half, left for the next spawn touching
  `M0Probe.kt`.
- **`apps/scanner` — finding #6 fixed: NFC-tag branch of
  `handleIncomingIntent` now refuses a tag arriving mid-read.** `c60354e`
  adds a pure predicate `HandoffAdmission.mayStartTagRead(sessionLocked,
  readInProgress) = sessionLocked && !readInProgress` (opposite polarity to
  the existing `mayAdmitInboundHandoff`, kept in the same object since both
  gate the same two fields for the two intent branches of one function), 4
  new truth-table tests. Wired into the NFC branch after the existing
  `lockedMode == null` check and before the MRZ snapshot/`MrzChangeTracker`
  diagnostic, so a refusal never disturbs `lastMrzHash`. Refusal shape
  mirrors the `av://` path: static `Log.w` + Snackbar (new
  `TAG_REFUSED_MID_READ_MESSAGE = "Ignored a tag that arrived mid-read."`) +
  return — no report-log append (finding #13's rule), no blocking dialog
  (finding #12's rule), no state assignment. Tests 204 → 208, 0 failures.
  Guard is unit-tested at the predicate level and source-verified at the
  call site only. **Residuals**: the Snackbar wording is PROPOSED, pending
  owner approval; NO device evidence — no device was attached this session.
  See `.claude/remember/findings.md` #6/#8/#5 for the full record.

## [0.4.0] — 2026-09-02

- **`apps/scanner` — D57 exit criterion (2) met: every async writer fenced
  against the Activity lifecycle (commits `b8e0e05`, then `72e0b2c`), with
  a completeness correction found by `/branch-review` recorded plainly, not
  buried.** Before this pass the module had NO `onDestroy` override and no
  lifecycle guard of any kind — `runOnUiThread` changes which thread code
  runs on, not whether the Activity it touches is still alive. New pure
  `LifecycleFence` (`alive`/`retire()`/`passes()`), held as a
  per-Activity-INSTANCE field, retired in a new `onDestroy` — deliberately
  not a singleton, since a shared fence retired by a dying instance would
  permanently block the next one. Owner-decided semantics: a fence drops a
  main-thread LANDING; it never cancels or aborts in-flight work — aborting
  a `direct_post` already in flight would be worse than letting it complete
  unobserved. Every drop and the retirement itself are logged (static,
  zero-interpolation messages), because an unlogged drop is
  indistinguishable from a crash — the same defect class as this project's
  earlier un-logged `reportView.text` write. No new Gradle dependencies.
  Unit tests 180 → 184.
  **The completeness correction**: `b8e0e05` enumerated its fence targets
  by grepping `runOnUiThread` (10 hits) plus `ReadTask.onPostExecute` and
  claimed 11 fenced sites — WRONG IN SCOPE, because that enumeration was
  syntactic, not by the actual hazard predicate. `/branch-review` found
  `BiometricPrompt.AuthenticationCallback`, dispatched on the main executor,
  unfenced: `onAuthenticationError` called `emitReport` then
  `showBlockingOutcomeDialog`, which does `AlertDialog.Builder(this).show()`
  against a possibly-destroyed Activity. Fixed in `72e0b2c` — **13 sites,
  not 11**; the same guard added to `onAuthenticationError` and, for
  defence-in-depth, `onAuthenticationFailed` (placed after its existing
  diagnostic log line so it never suppresses it). `onAuthenticationSucceeded`
  is unchanged — it only starts a `Thread{}` whose landings were already
  fenced. **Criterion (2) was NOT actually met between `b8e0e05` and
  `72e0b2c`**; it IS met now, at 13 sites.
  **Why the gap was reachable, bytecode-verified in `androidx.biometric`
  1.1.0** (worth recording — it is counter-intuitive): a destroyed host is
  *normally* never called back, because
  `BiometricPrompt$ResetCallbackObserver.resetCallback()` is annotated
  `@OnLifecycleEvent(ON_DESTROY)` and nulls
  `BiometricViewModel.mClientCallback`, after which `getClientCallback()`
  substitutes a no-op default. BUT `addObservers()` is invoked ONLY from the
  library's two `Fragment` constructors; both `FragmentActivity`
  constructors call neither `addObservers` nor `getLifecycle`. `MainActivity`
  is an `AppCompatActivity` using the `FragmentActivity` overload, so that
  protection is not active here — the safe behaviour exists and is one
  constructor overload away from being true.
  **Device evidence** (Pixel 6a, real NL ID card, `spikes/m2-handoff`
  verifier): six tests. Three verifier-cross-checked happy-path mints; a
  singleton-trap test proving `LifecycleFence` is constructed fresh per
  Activity instance — a property no unit test can give — via two in-process
  Activity recreations followed by a clean mint on the third instance with
  zero drops; a mid-verification drop; a mid-read drop with no mint and no
  stranded UI; and a mid-mint drop. **Limitations stated, not softened**:
  the mid-verification and mid-mint drop windows were reachable only via an
  artificial test-harness delay proxy (app and verifier both unmodified;
  natural windows ~12-28ms on localhost), and the `72e0b2c` biometric fix
  has NO device evidence at all — code/bytecode-verified only. Full record:
  `docs/logs/M2-FENCE-EVIDENCE.md`.
  **New finding #16, open by owner decision, not an oversight**: a
  completed delivery whose Activity died before `direct_post` resolved
  still posts — the verifier records a full tier-B verdict — while the
  report and confirmation dialog are dropped, so nothing is written to
  `ReportLog` and nothing is shown to the user. Render-only fencing did NOT
  create this loss: unfenced, the report would have landed in the dead
  instance's `ReportLog`, which is never restored to a later instance
  anyway — the fence turned a silent, accidental loss into an explicit,
  logged one. A disclosure question for the owner, not a bug left undone.
  **Q38 answered by device evidence, not decided**: `ReportLog` survives
  Activity recreation via saved instance state; nothing survives process
  death. **Q47/Q48 opened**: input focus steals back to the document-number
  field while typing date fields, corrupting entered MRZ (suspected — not
  confirmed — cause of one run's `SW 0x6985` access-establishment failure);
  and the three installed reader apps are indistinguishable on the
  launcher (only `com.zkagent.scanner` declares the `av://` VIEW filter,
  so intent routing is deterministic on this device — a
  human-identification problem, not a security one; does not bear on
  findings #10/#11).
  **D60 — branch close-out.** The D57 freeze is CARRIED FORWARD, not lifted
  and not abandoned: clearing it is the FIRST work item of the next module,
  ahead of that module's own work. Exit criteria (1) and (2) are met;
  criterion (3) is not — findings #10 and #11 remain OPEN at consequence
  HIGH, mitigated (commit `730ef09`) not closed, and are the entire reason
  the freeze does not lift. This is a deferral, not a lift: no new §6.2
  item, enhancement, or UX change lands while D57 stands, and every UI item
  already deferred under D57 (Q43-Q48) stays deferred.
- **`spikes/m2-handoff` — real-device scope-domain bug found and fixed
  (D37), plus the test-suite blind spot that let it pass — 23/23 spike
  tests, 191/191 chiproof tests.** A live Pixel 6a mode-B run returned
  `sig_invalid` (pinned key resolved fine — never `sig_unknown_key`): the
  scanner signs scope = host of its verified request origin (D37,
  `MainActivity.kt:876`, e.g. `127.0.0.1`), while `server.mjs`'s
  `SCOPE_DOMAIN` was hardcoded to an unrelated literal (`'m2-handoff.test'`)
  — one differing string in the signed preimage, every real-device
  signature fails. Fixed: `SCOPE_DOMAIN` now defaults to `BIND_HOST`
  (`'127.0.0.1'`, the address the server always binds), still overridable
  by env var. Decision recorded: derived ONCE at startup from the bind
  address (not per-transaction from the request origin) — chiproof's
  `createVerifier` takes `scopeDomain` as fixed boot-time config with no
  per-call override in `verify()`, so per-transaction derivation would need
  one verifier instance per origin; fine for a single-origin spike, flagged
  as awkward for chiproof's current API on a genuinely multi-origin
  deployment. **Escalated for the PRD, not decided here:** scope is HOST
  ONLY (matching the scanner) while D37's origin-consistency check (D34)
  uses the FULL scheme+host+port origin — a deliberate difference in
  granularity between two different jobs, recommended to stay that way,
  needs owner confirmation; the PRD file was not edited. The suite itself
  had carried its own hardcoded `SCOPE_DOMAIN` copies
  (`tests/tier-b.test.mjs`, `scripts/fake-wallet.mjs`) that happened to
  match the server's old literal — proving nothing about a real client's
  derivation, which is exactly why 17/17 passed while the real device
  failed. Fixed to derive independently: the fake wallet now derives scope
  from `requestObject.response_uri`'s host AFTER verifying that request
  object's JWS (the same verified-origin mechanism D37 specifies for the
  real scanner); the test file derives it from `new URL(srv.url).hostname`
  once the ephemeral server is up. Neither hardcodes a scope or imports the
  server's constant anymore, so a future scope-config regression fails for
  the right reason instead of silently agreeing with a copied literal.
- **`chiproof` 0.4.0 (still unpublished) — per-origin attester keys,
  trust-on-first-sight (D38) — 191/191 tests passing (173 + 18 new).**
  `sig-ed25519/1`/`sig-p256/1` items may now carry `data.pubkey`
  trust-on-first-sight (D38) — 191/191 tests passing (173 + 18 new).**
  `sig-ed25519/1`/`sig-p256/1` items may now carry `data.pubkey`
  (SubjectPublicKeyInfo DER, base64) alongside `key_id`; the verifier always
  recomputes `key_id` from `pubkey` via the new exported `keyIdFor(der)`
  (`sha256(der)` hex, first 16 chars — byte-identical construction to the
  scanner's Kotlin `EvidenceSigner.keyIdFor`) and refuses a mismatch
  (`sig_key_id_mismatch`). Key resolution order: operator-pinned `keys`
  (unchanged, still the only path that accepts an item without `pubkey`),
  else a new pluggable `attesterStore` (`{get({scope,zktag}),
  bind({scope,zktag,key_id,pubkey})}`, `InMemoryAttesterStore` reference
  implementation in `src/stores/attester.js`, same conventions as
  `InMemoryNonceStore`) binds an unpinned key to `(scope, zktag)` on first
  sight — only after its signature verifies, never before — and surfaces
  `attester_bound_first_sight` via the plug's existing `warnings` channel (no
  parallel field); a later presentation for the same `(scope, zktag)`
  carrying a DIFFERENT key is `attester_key_mismatch`, never silently
  re-bound. Store `get`/`bind` throwing maps to `ok:false`/`allowed:null`,
  never a "no" — same discipline as `NonceStore`. `sigEd25519`/`sigP256` now
  accept construction with an `attesterStore` and NO pinned `keys` at all
  (pre-D38: an empty/absent `keys` list always threw); `verify()` is now
  `async` (the store lookup needs it) — one pre-existing direct-call test
  updated to `await` it, no behavioural change. New test file
  `tests/integration/attester-sig-d38.test.js` (18 tests: pinned-path
  unaffected/pinned-precedence-over-store, first-sight bind then match (both
  algorithms), first-sight then a different key, pubkey/key_id mismatch,
  unpinned-no-pubkey, store `get`/`bind` throwing, bind-only-after-verify,
  registration validation, `InMemoryAttesterStore` itself). Types
  regenerated (`AttesterStore` typedef, `InMemoryAttesterStore` export).
  **Escalated, not decided:** whether the D30 `linkability: 'signer'`
  declaration is still the right one now that the key is per-origin rather
  than a single fixed device key — `evidence.js`'s tier gating treats
  `'signer'` and `'device'` identically today, so nothing in the code forces
  either answer; left unchanged pending owner sign-off (see PR/report).
  `spikes/m2-handoff` wired an `InMemoryAttesterStore` into its verifier so a
  real device binds on first sight, keeping the env-override pinned key path
  working; `tests/tier-b.test.mjs` and `scripts/fake-wallet.mjs` updated to
  send `pubkey`.
- **`chiproof` 0.4.0 (still unpublished) — `evidence.require` alternatives
  groups (D31/D36) — 173/173 tests passing (165 + 8 new).** A `require`
  entry may now be a registry-key string (all-of, unchanged since 0.2.0) or
  a non-empty array of registry-key strings — an alternatives GROUP,
  satisfied when at least one member is present and verifies, e.g.
  `require: { B: [['sig-ed25519/1', 'sig-p256/1']] }` lets the verifier
  accept whichever attester-sig algorithm a device's Keystore actually
  produced (D31 supersedes D30's single-required-plug framing; D36: the
  device never chooses to downgrade, only falls through on failure).
  `normalizeRequire` and `routeEvidence` (`src/evidence.js`) both extended;
  `Verdict.evidence` (already exposed, §6.2 item 9) continues to list every
  registry key actually checked, so which group member was used needs no
  new field — a present-but-invalid group member is a real no exactly like
  any other checked item, never masked by a different member of the same
  group passing. New test file
  `tests/integration/evidence-alternatives.test.js` (8 tests). Types
  regenerated (`RequireEntry = string | string[]`); `spikes/m2-handoff`
  updated to register both `sig-ed25519/1` and `sig-p256/1` and require the
  any-of group for tier B, retiring its local `sig-ed25519-plug.mjs` in
  favor of chiproof's own `sig-ed25519/1`/`sig-p256/1` plugs.
- **`chiproof` 0.4.0 — attester-key evidence plug family (`sig-ed25519/1`,
  `sig-p256/1`), PRD §6.2 items 1/9/11 + FR12/D30 — 165/165 tests passing.**
  One shared preimage (`src/plugs/attester-sig.js`) drives both plugs so
  their byte layouts cannot drift: `utf8(PLUG_TYPE + "\n") ‖
  sha256(canonical(claim)) ‖ base64urlDecode(nonce) ‖ utf8(scopeDomain) ‖
  utf8(zktag)`, domain-separated by the literal plug-type string so a
  signature minted for one algorithm cannot verify as the other.
  `sig-ed25519/1` (D30, the mode-B reference default) signs
  `sha256(preimage)` — Ed25519 has no prehash step in the Node/JCA APIs;
  `sig-p256/1` (candidate name, `Dn` pending, permitted by the §6.2 item 11
  amendment because Ed25519 is unavailable as an AndroidKeyStore key on the
  Pixel 6a, `docs/logs/M2-SESSION-POC.md` F2) signs the raw `preimage` with
  `ECDSA-P256-with-SHA256`, whose native prehash does the same job — applying
  sha256 in each algorithm's own native place is what keeps one preimage
  definition true on both sides (orchestrator-recommended reading of item
  9's layout for the P-256 case, not owner-decided — flagged for veto). Both:
  `binds: {nonce, claim, scope, zktag: true}`, `linkability: 'signer'`,
  `tierCeiling: 'B'`. P-256 signatures are DER-encoded (Node's default, and
  what Android Keystore produces); no raw r‖s support added. New test suite
  (`tests/integration/attester-sig.test.js`, 39 tests) covers both happy
  paths, cross-algorithm replay in both directions, wrong
  nonce/claim/scope/zktag each paired with a passing control, unknown
  `key_id`, malformed signatures, wrong key type pinned per plug, a proof
  that base64url-decoded nonce bytes (not the utf8 string) are what's
  signed, and a throwing plug mapping to `ok:false` never `allowed:false`.
- **`chiproof` M1 verifier core (buckets B1–B4) implemented and tested — 116/116
  passing, zero runtime deps.** Spec: `docs/product/m1-verifier-core-spec.md`.
  B1: the `ok`/`allowed` verdict invariant (`src/verdict.js`) structurally
  forbids `{ok:false, allowed:false}`; canonical JSON + sha256 for signing
  (`src/canonical.js`, JCS-like, floats rejected); a self-authenticating HMAC
  challenge/nonce with optional Ed25519 issuer signing (`src/challenge.js`,
  D20), ported from 8een. B2: `createVerifier(config).verify(presentation,
  ctx)` (`src/index.js`) checks spec, shape, challenge liveness and single
  use, tier negotiation (refuse, never downgrade), threshold match (D11),
  zktag/`chip_auth` presence rules (D21) and the FR10 trust list; fails loud
  at boot on a missing/weak `challengeSecret` or an `InMemoryNonceStore`
  outside tests. B3: the evidence slot (`src/evidence.js`, D24/FR12) — a plug
  registry with boot-time binding/linkability/tier-ceiling checks, `require`/
  `accept` routing, and fault isolation (`ok:false` on any throw) — plus two
  shipped plugs: `signed-receipt/1` (Ed25519 over `hash(claim)‖nonce‖scope`)
  and `zk-passport/1` (D25, the four-stage zkPassport UltraHonk composition,
  verified by shelling out to a pinned `bb` 5.0.0 binary, never on `PATH`).
  B4: end-to-end tests against real NL/US zkPassport proofs from
  `spikes/m1-zk/`, skipping cleanly when the artefacts or `bb` are absent.
  Applied a round of code-review findings before merge: evidence bounds
  checked before any plug runs, the four `bb verify` calls run in parallel,
  `bb`'s exit classified (clean non-zero = a real no; signal/timeout/spawn
  failure = the verifier being broken, `ok:false`), and tmpdir cleanup
  failures surfaced as warnings rather than swallowed.
- **D19–D25 (owner decisions, 2026-08-29/30) settle the M1 verifier design**,
  recorded in the PRD (v1.7 → v1.11) and `docs/product/learnings.md`:
  - **M1 POC (2026-08-29)** on the Pixel 6a confirmed risk #8: the raw
    Android key-attestation chain carries a stable per-device intermediate
    on both StrongBox and TEE paths (plus stable verified-boot fields), so
    tier A cannot carry it raw — opening **Q23**.
  - **D22** relaxes tier A's promise from same-site to cross-site
    unlinkability only (a site a holder returns to already links visits by
    other means; nothing in the payload may be stable *across* sites).
  - **D23** resolves Q23 for v1: **voucher-grade attestation (Play
    Integrity)**, D1 stands, and ZK-over-the-passport becomes a named,
    gated second track ("Track Z") rather than a maybe — five explicit
    gates (audited Barretenberg release, an audit of zkagent's own
    circuits, measured on-phone proving time, a chain-free nullifier path,
    an open-source on-device prover) must all hold before D1 is revisited.
    Measured on real documents: `docs/logs/M1-Q23-EVIDENCE.md`,
    `docs/product/zk-due-diligence.md`.
  - **D24** supersedes D23's Play Integrity framing after finding tokens are
    **not borrowable** (decode is tied to the app developer's own Google
    Cloud project) and introduces the **evidence slot**: the core ships with
    it empty (bare mode, captcha-grade, knowingly), adopters choose what
    fills it, plugs are published/versioned (FR12), and every plug must bind
    nonce + claim + scope or registration refuses it.
  - **D25** ships `zk-passport/1` as the evidence slot's genericity proof,
    **tier A only**: the zkPassport age circuit has no nonce input, so the
    challenge nonce rides in `service_subscope` — which also feeds the
    nullifier, making it per-request (unlinkable, but unusable as a stable
    tier-B/C zktag). Tier B/C ZK evidence is deferred to Track Z as **Q26**.
    Measured: `bb verify` 5.0.0 ≈0.035s for the four-stage composition on a
    real NL document.
  - **D20 seal amendment**: the nonce HMAC now covers every challenge field
    (tier, verbs, threshold, max_scan_age, expires_at), so an unsigned
    tier-A/B challenge is tamper-evident — editing any field after minting
    breaks the tag — without touching the nonce store.
- **PRD v1.6 — the post-M0 disclosure model, recorded as shape with mechanics deferred.**
  Also a new **§1.1 glossary** separating three objects the project's own notes had been
  calling "nonce": the *challenge nonce* (requester's single-use random number, all tiers,
  cannot recognise anyone — reuse is rejected, so replay protection and unlinkability are
  the same mechanism), the *secret* (chip-derived, phone-resident, never transmitted,
  never minted in tier A), and the *zktag* (the domain-scoped pseudonym, tiers B/C only,
  recognisable at one domain). One line: the nonce proves the request is fresh; the zktag
  proves the person is the same. Tier A wants the first and refuses the second.
  Three decisions of *shape*, taken so the stages that follow can be planned against them,
  and explicitly reopened at M1/M2 against code rather than prose. **D19 — three tiers**:
  A anonymous (one boolean, the default, open to any requester); B pseudonymous (A plus
  the domain-scoped zktag, open because a site can only compute its own pseudonym — safety
  by arithmetic, not judgment); C attributed (identifying booleans such as name-matches,
  gated to challenge issuers whose key the app build pins at tier C, and *refused* rather
  than downgraded from anyone else). The holder sees the tier's plain-language wording
  before every tap. The operator's surface is a **published verb vocabulary** with verbs
  switched on or off — a list of question *types* we write, never a registry of *askers*
  — and the PRD now says *asked*, not *captured*, because nothing is retained by anyone.
  Field count was rejected as the knob: two verbs can be fully anonymous or a full
  identification. **D20 — signed challenges**: the issuer's public key is its identity,
  pinned per build with a tier ceiling; resolves Q20 without a registry and supersedes the
  split-nonce sketch. **D21 — always read, conditionally mint**: no mode selection up
  front; `chip_auth: passed | absent` travels in tiers B/C only and the *verifier* enforces
  the requester's acceptance policy (M0 showed the US passport cannot prove it is the
  original and the NL card can). Tier A never carries the flag. New **Q21** (how an
  authority admits a bank to tier C — delegation, rung-2-shaped, deferred by D18) and
  **Q22** (the tier-C verb list; exact booleans only, no similarity scores). The
  predicates non-goal is narrowed to tiers A/B rather than retired.

- **M0 RUN — the riskiest assumption tested against real documents, and partially
  retired.** First evidence in this project; everything before this was design.
  Four valid runs on a Pixel 6a (stock Android 17): the owner's US passport twice
  and NL identity card twice, from a throwaway fork of `tananaev/passport-reader`
  (JMRTD 0.7.18) at `spikes/m0/`, telemetry and DG2 stripped. Eight planted
  negatives across the four runs; **all eight observed to fire.** Evidence:
  `docs/logs/M0-EVIDENCE.md` (11 findings, with what was *not* established stated
  as prominently as what was).
  - **One code path, two protocols, no per-country logic.** The same build read a
    BAC-only US passport and a PACE NL card, protocol chosen by what the chip
    advertised (`EF.CardAccess` present ⇒ PACE, absent ⇒ BAC). No configuration
    change, no rebuild. Two documents from two issuers is not coverage; the ban on
    coverage numbers stands (Q12).
  - **Government-signature verification works against a free public list.** The
    master list bundled with the fork was identified as the BSI all-country list
    (588 certificates, 116 issuing countries; US 8, NL 10), so PRD risk #3 is
    retired for both documents. Declared-vs-parsed asserted equal on every run.
  - **Q18 resolves per document, not per product — and runs opposite to
    intuition.** The **US passport carries neither DG14 nor DG15** (`SELECT EF.DG15`
    → `6A82 FILE NOT FOUND`): no challenge-response of any kind, so a cloned data
    set would mint the identical zktag. The **NL identity card carries both**, and
    both succeeded (Chip Authentication, and Active Authentication signing a fresh
    challenge with an EC key). Mode A is unaffected either way. **Mode B is
    clone-replayable on a US passport and clone-detectable on an NL card**, which
    makes chip-authenticity an adopter configuration trade-off (`acceptedDocuments`,
    D14) rather than a product-level claim.
  - **Derivation input is deterministic per document and distinct across
    documents.** All candidates byte-identical across two taps and two app processes
    per document; no candidate collides between the two documents (k>1 for one
    holder, as D14 predicts). The NL rescan is the stronger of the two, because AA
    and CA inject per-session randomness that a session-derived candidate would have
    exposed as a mismatch.
  - **New constraint on D9, only visible because both documents were read**: the
    chip-bound fields (`dg14_ca_key`, `dg15_aa_key`) are the most attractive
    derivation inputs precisely because they defeat cloning — and they **do not
    exist on a US passport**, so choosing one narrows `acceptedDocuments` by
    construction. `document_number` exists everywhere but rotates at renewal. D9
    stays open, now with the trade-off measured rather than theorised.
  - **A planted negative that silently tested nothing** (M0 run 1, recorded rather
    than quietly fixed): the CSCA-removal guard matched the literal string
    `"United States"`, which never appears in the US CSCA DN
    (`OU=U.S. Department of State MRTD CA … C=US`), so it excluded zero certificates
    and passive auth passed for the honest reason that the anchor was still present
    — a *plausible pass* proving nothing. Run 1 was voided under PRD §6.1. The guard
    now matches the document's real issuer DN and **asserts that the exclusion
    removed something**, because "excluded nothing" and "failed to fire" were
    indistinguishable. Carry to M1: every negative test must assert its precondition
    took effect.
  - **A live `ok`/`allowed` conflation found in third-party code.** Upstream
    `doPassiveAuth()` wraps digest comparison, master-list load, path validation and
    signature check in one `catch { Log.w(...) }`, leaving `passiveAuthSuccess =
    false` — "forged" and "undecidable" become the same value, exactly what PRD §3
    forbids, in an app with 451 stars. Replaced in the spike by a
    `Verdict(ok, allowed, reason)` that cannot represent `ok:false, allowed:false`.
    Evidence *for* the invariant, from the wild; cite it in the M1 SDK tests.
  - **Measured timings, no guessed numbers**: clean tap 2.5–3.3 s end to end
    (US 2,531 ms; NL 3,300/3,322 ms). BAC setup varied 363 ms → 5,537 ms across two
    taps of the same passport — alignment, not computation. Four runs is not a
    distribution and no percentile may be quoted from it.
  - **Explicitly NOT established, and written into the evidence doc as such**:
    renewal stability (D9's real question — no renewed document exists to test);
    mode-A unlinkability (no attestation was involved in M0 at all — still a design
    intent until M1b, FR9/Q15); coverage; performance distribution; anything about
    attestation, StrongBox or Play Integrity (Q14 unchanged).

- **PRD v1.5 — the M0 row rewritten so the spike could fail.** Written *before* the
  run, and it is the reason the run produced findings rather than reassurance.
  Planted negatives made mandatory (DG1 byte flip; issuing CSCA removed ⇒ must not
  return `allowed:true`); documents named (US passport primary, NL identity card
  second); access protocol negotiated by the chip and never hardcoded per country;
  MRZ key typed by hand, never stored, never in source; DG1 + SOD only, with
  DG14/DG15 probed for authenticity support; a zktag candidate derived per stable
  field so D9 is decided on a table rather than an argument; BSI all-country master
  list pinned with a certs-parsed = certs-declared assertion; a PII-free evidence
  rule (field names, counts, hashes and verdicts only — never values). New **§6.1
  M0 go/no-go table**: nine outcomes, each with its meaning and consequence, agreed
  in advance so a surprise could not be rationalised afterwards. Evidence path moved
  to `docs/logs/` (the `docs/02-evidence/` path predated the reorg); M0 device
  wording aligned with D2's Pixel-only decision; risk #2 now names PACE and both
  documents.

- **Q19 and Q20 parked, not designed** (owner-raised, 2026-08-29). **Q19 —
  freshness as a range, not a ceiling**: D10 fixes an operator *ceiling*, and the
  mirror case is a requester-stated *floor* (a bank wanting a scan under 24 hours
  old), which implies conveying when the secret was minted — in direct tension with
  D10's one-bit answer, since a precise mint date is a fingerprint (FR6/FR9).
  **Q20 — operator identity in a borrowable core**: if anyone may wrap the library,
  anyone may generate a challenge, and the hard part is uniqueness without a
  registry (NO-GO #3 forbids one). Recorded with the two existing mechanisms it must
  reconcile with — FR2 binds the zktag to the client-verified domain, FR10
  identifies *clients* by signing-cert digest — neither of which covers *operator*
  identity. Both stay parked until rung 1 ships (D18).

- **Licence and provenance recorded for the vendored spike.** `spikes/m0/LICENSE`
  (Apache-2.0, matching the repo) and `spikes/m0/NOTICE` added. The NOTICE records
  what the spike is a copy of, that **upstream states Apache-2.0 in its README but
  ships no LICENSE file** (so the text here rests on that statement and must be
  revisited if upstream's licensing is ever clarified otherwise), every modification
  made and why, and the fact that **the package name is still upstream's and must be
  changed before any distribution**. Upstream's own `google-services.json` (their
  Firebase project keys, dead once the flavour was removed) and `PRIVACY.md` (a
  Play-listing policy describing upstream's app) were deleted rather than carried.

- **Toolchain, reproducible and rootless.** Temurin JDK 21 at `~/opt` (Fedora 44
  packages only JDK 25/26 — `java-21-openjdk-devel` does not exist there) and the
  Android SDK at `~/Android/Sdk` (platform-tools 37.0.1, platform 36, build-tools
  36.1.0). The spike pins `compileSdk`/`targetSdk` 36 rather than upstream's 37,
  which is preview-channel only.

- **Docs reorganised with docs-builder.** `docs/01-product/`, `docs/02-engineering/`
  and `docs/context/` (each holding a single file) flattened into `docs/product/`
  and `docs/logs/`: `zkagent-prd.md` and `zkagent-design.md` classified as
  `product` (live specs); `future-digital.md` classified as `logs` rather than
  `product` on its own self-declaration as "the collector" — a session record of
  the strategy discussion that produced the PRD, distinct from the PRD itself,
  which the same sentence calls "the filter." 15 inbound links across
  `.claude/stash/`, `README.md` and `packages/chiproof/README.md` rewritten to
  match. New `docs/index.md` (generated, whole-corpus map — never hand-edited)
  and `docs/log.md` (append-only reorg history). New `CLAUDE.md`, carrying only
  the marker-wrapped pointer to `docs/index.md`. Nothing was oversized (largest
  file: 385 lines against a 500-line ceiling), so no split ran.
- **Development device settled (D2): Pixel, stock ROM; all other vendors ruled
  out for M0–M2.** Recorded with the reasoning so it is not relitigated: NFC
  Type A/B is not the discriminator (baseline on every phone-class NFC
  controller), and the extended-length-APDU variance behind commercial ID
  vendors' device blocklists does not apply here because zkagent never reads DG2
  — DG1 + SOD fit in short APDUs with chaining. The real discriminator is
  attestation quality. Huawei and China-market ROMs excluded outright (no Play
  Services, non-Google attestation root). The rationale is debuggability rather
  than capability; a non-Pixel second device is an M2 concern.
- **`chiproof@0.0.0` reserved on npm** (published by the owner as a manual step
  per NO-GO #8; source at `packages/chiproof/`) — two files, no code, README
  stating plainly that it does nothing and that this is not zero-knowledge.
  **Apache-2.0, matching the repo** — correcting the standing defect in the
  published `zkagent@0.0.0` placeholder, which is MIT and must be fixed or
  deprecated when NO-GO #8 is next revisited.
- **D18 — sequencing: the agent layer is not designed, discussed or specified
  further until the age-verification leg is finished.** Rung 2 stays decided,
  bounded and not started; reopening it before rung 1 ships is refused by
  default, including on a passing owner request. The rationale is this session's
  own evidence rather than principle: Q18 sat undetected through four PRD
  revisions and surfaced only when the read path had to be written out
  concretely. More design is currently producing more surface, not more
  certainty.
- **D13 extended: the agent layer is mode B only, structurally.** A delegation
  cert hangs off a persistent human root — an agent that cannot be recognised
  cannot be revoked, and mode A emits nothing to bind a cert to. Recorded so
  nobody later attempts agent delegation on the anonymous path and discovers
  mid-build that it cannot work.
- New companion document `docs/02-engineering/zkagent-design.md` — the design
  and disclosure model. Semi-technical description of how the product works
  rather than what gets built: the sealed-envelope framing and the two standing
  properties (**narrow by default, fresh by default**); the read path from MRZ
  key through SOD → DS → CSCA verification; **why the window is enforced by the
  phone and not by the chip** (an ICAO chip has no selective disclosure — DG1 is
  one signed blob, so reading a birth date means reading the name and document
  number too, which is precisely what makes the attestation load-bearing rather
  than a bonus signal); exactly what crosses the wire in each mode; the
  three-outcome verdict; an honest zero-knowledge comparison; the legal posture;
  the operator configuration surface with the reasoning behind each knob; the
  passports-then-ICAO coverage path; and a limitations section. Description, not
  commitment — the PRD wins on any conflict.
- **Q17 legal posture fixed (owner, 2026-08-07): demonstration, not
  certification.** The project is not contesting the regulatory requirement and
  is not seeking certified-provider status; the point being demonstrated is that
  the privacy properties the rules reach for are obtainable with far less
  machinery than the official route requires — no wallet, no attestation
  provider, no batch issuance. This lowers what must be proven (a demonstration
  must be honest, not certified) without removing the question: legal
  sufficiency in a named jurisdiction still gates any shift from demonstration
  to pitch.
- **New Q18 — chip cloning vs the uniqueness claim** (surfaced while writing the
  design companion; mode B only). Verifying the SOD is *passive* authentication:
  it proves the data was signed by the issuing government, not that the chip
  presenting it is the original. A replayed data dump would mint **the same
  zktag as the genuine document**, so a blocked human could re-present from a
  clone — which breaks blocking at its root. The defence is the chip's own
  challenge-response (Active or Chip Authentication), which is not universally
  present: AA is optional in ICAO 9303 and omitted by some issuers on privacy
  grounds. M0's chip inventory extended to report AA/CA support. Mode A is
  unaffected — with no identifier emitted there is nothing to impersonate.
- PRD restructured to v1.4 — the largest change since v1.0.
  - **D13 — disclosure has two modes, and the verifier must ask for the one it
    needs.** **Mode A (anonymous, default)** emits one bit and no identifier of
    any kind; two presentations by the same holder to the same service are
    unlinkable. **Mode B (pseudonymous, opt-in)** additionally emits the
    domain-scoped zktag, linkable within a service and unlinkable across
    services. Uniqueness and unlinkability are in direct tension and only one
    leg of the product needs each: age verification needs no pseudonym and
    emitting one is a pure privacy regression, while agent accountability is
    *defined* by recognising a returning human. Mode B must be requested
    explicitly, never inferred or silently upgraded, and mode-A payloads must be
    byte-shape identical whether or not the device has ever made a mode-B
    presentation.
  - **EU Age Verification Blueprint checked** (`ageverification.dev`, 2026-08-07)
    and it settles the linkability question in the opposite direction from the
    common assumption: linkability is **not** required by the EU approach, it is
    what that approach engineers against — single-use attestations removed from
    the batch after one use, batch issuance mandated to prevent linkability, and
    `ValidityInfo` timestamps deliberately coarsened because a clock field is a
    correlator. The batch machinery exists because their wallet must round-trip
    to an attestation provider and cannot do ZK; zkagent has no issuer in the
    path, so per-presentation freshness is free and needs no batching. Cited in
    PRD §12 with the normative text quoted. **Not claimed:** any legal standing
    from meeting those properties (Q17).
  - **New FR9 — unlinkability budget**, and **new Q15**: mode A's guarantee is a
    property of the *entire* payload including the attestation, not of our own
    fields. A device-unique attestation key, an unshared certificate
    intermediate, an OS/patch-level string or a precise timestamp each
    reintroduce linkability through the back door. Added as riskiest-assumption
    item 8 and gated behind a new milestone **M1b**, a black-box byte probe with
    a planted positive control (8een §7.3 method) that blocks M3. Until measured,
    mode A is a design intent and is to be described as one.
  - **New NO-GO #11 — no stable identifier in mode A**: not a zktag, not a device
    id, not a "rate-limit key", not "just for fraud detection". Recorded because
    that pressure will arrive and will sound reasonable every time.
  - **FR6 narrowed, not retired (D15).** Uniformity is required within one client
    build and mode; cross-client distinguishability is *accepted and is the
    mechanism*, because the trust list works by reading exactly the package name
    and signing-cert digest that distinguish clients. Safe only because of FR11:
    a published derivation means two clients produce the same zktag, so a visible
    client identity partitions the anonymity set, not the identity space. Cost
    written down rather than discovered — the anonymity set is "users of this
    client build in this mode", not "all zkagent users".
  - **New FR10 (D17) — adopter-held trust list**, and **new FR11 (D16) — the
    derivation is a published, versioned spec** (`zkagent-derivation/1`). Both are
    prerequisites of the borrowable core: without FR10 an open core is a forgeable
    one; without FR11 two conformant clients fork the identity space and blocking
    silently breaks. We publish no list and run no registry (NO-GO #3 extended to
    say so explicitly).
  - **D14 — `acceptedDocuments` is adopter-configurable and the default is
    greedy.** `k` has no cost in mode A: with no identifier emitted, a holder with
    three documents is not three identities but three ways to answer the same
    question. `k` is a real cost only in mode B, so a mode-B adopter needing k≈1
    narrows to passports and knowingly trades reach. NO-GO #5's "at most k" is
    therefore a mode-B claim.
  - **D12 — project/package split: project `zkagent`, package `chiproof`**
    (precedent: `8een` / `zk8een`). Verified available on npm 2026-08-07.
  - **D10 revised** — the mode-B secret ceiling becomes configurable (default 30,
    max 180 days) and freshness is *negotiated*: a verifier may state
    `max_scan_age_days` in the challenge and the presentation answers with one
    bit, never an age in days, which would be a fingerprint. Mode A is unaffected
    — it caches no secret.
  - **Structure**: document reorganised into two rungs — rung 1 (core: chip read,
    signature verification, both modes, verifier SDK, demo; M0–M3) is v1, rung 2
    (agent layer; M4–M5) is decided, specified and explicitly not started.
    Cross-document identity unification made an explicit non-goal and D9 narrowed
    accordingly. Q1 folded into Q14; Q2/Q5/Q6/Q9 closed out of the open-questions
    section into one-line summaries. New §2.1 states plainly why v1 is not
    zero-knowledge, alongside a standing claim-discipline rule in the header.
- M0 (planned): throwaway POC at the riskiest assumption — read a real
  passport chip, verify its government signature against a public masterlist,
  derive the same zktag across two scans. Evidence doc required before anything
  else is built.
- PRD amended to v1.1: M0 de-platformed (desktop USB PC/SC reader or Android
  via JMRTD — no Apple account/Mac needed); Q2 resolved as moot for M0; Q6
  added (Mac-less iOS build path, decided at M2).
- PRD amended to v1.3 (continued): **Q14 — attestation root is an open
  choice, not settled on Play Integrity.** Android Keystore hardware key
  attestation returns a vendor-rooted certificate chain carrying verified-boot
  state, patch level and the app's signing-certificate digest, with no runtime
  Google service call, no Play Console registration and no Play Services on
  device — so it works on GrapheneOS and de-Googled builds. Likely answer is
  both roots, key attestation primary. Three unknowns named as things to
  verify rather than assume: keybox extraction, OEM implementation quality,
  and revocation-list handling. Risk-register items 6 and 7 corrected
  accordingly — the Google dependency is a CA relationship under key
  attestation rather than a gatekeeper, and the GrapheneOS exclusion is a
  consequence of choosing Play Integrity alone, not an unavoidable cost.
- PRD amended to v1.3 (continued): two structural risks added to the
  riskiest-assumption register. **(6) We are not issuer-free** — identity is,
  attestation is not: Play Integrity is a Google-run service that can be
  gated, quota'd or withdrawn, and NO-GO #3 only forbids *us* running an
  issuer. Correct phrasing is "issuer-free identity, Google-dependent
  attestation." **(7) The users most aligned with the product are excluded by
  it** — GrapheneOS/CalyxOS and de-Googled devices fail Play Integrity
  permanently, and they are disproportionately the people who want anonymous
  personhood proof. No known mitigation at captcha-grade; stated rather than
  hidden.
- PRD amended to v1.3 (continued): **D11 — age threshold configurable, output
  stays one bit**, adopted verbatim from 8een D6 (`over_threshold`, default 18).
  Rejected the alternative of emitting a ladder of common thresholds at once —
  that buckets the holder's age instead of disclosing one bit. A proof of a
  threshold other than the one requested must be rejected, not accepted as
  close enough. **Q9 resolved** — cert handoff ships three paths (QR, LAN POST,
  file); the cert is signed so the channel needs no confidentiality. New
  **§13 Adoption risk**, plus **Q11** (age binary-search probing), **Q12**
  (passport-only coverage vs the age-verification positioning — blocks that
  pitch until answered), **Q13** (first-adopter path).
- PRD amended to v1.3: **D10 — the derived secret expires after 30 days**,
  renewable only by a fresh passport scan. Previously the secret was cached
  in StrongBox indefinitely, which meant borrowing someone's passport for one
  scan bought their identity permanently, undetectably and unrevocably. A
  30-day ceiling converts one-time possession into recurring possession.
  Enforced in the enclave, not by app-side date checks. Accepted cost: the
  passport must stay accessible. Recorded as FR1 and D10.
- PRD amended to v1.2:
  - D2 flipped to **Android-first** (JMRTD + Play Integrity). Google Play is
    $25 one-time against Apple's $99/yr, Android builds on the owner's Linux
    box with no Mac, and test builds sideload without an entitlement gate.
    iOS deferred until user demand justifies the cost. Q5 and Q6 resolved by
    this decision; iOS moves from goal to non-goal.
  - `tag` renamed **`zktag`** throughout. RFC 9421 defines its own `tag`
    signature parameter meaning "which protocol does this signature belong
    to" — the collision would have been silent and wire-visible.
  - New **FR8**: RFC 9421 wire mapping — `alg="ed25519"`, `keyid` =
    agent-pubkey thumbprint, RFC `tag` reserved for protocol labelling and
    never carrying the zktag, signature `expires` ≤ cert `expiry`, cert in
    its own header. An off-the-shelf 9421 verifier must accept our signature
    unpatched.
  - New **Q7** (M2): device-assurance tier vs FR6 uniformity — exposing
    StrongBox/strong-integrity tiers is itself fingerprinting metadata.
  - New **Q8** (M4): remaining 9421 mapping choices — cert header, mandatory
    covered components. Cert is sent inline per request; URL-reference
    rejected for v1 as it collides with NO-GO #1/#3.
  - New **Q9** (M4): phone→agent cert handoff UX (QR / paste / localhost
    POST). Added to the M4 deliverable and checkpoint.

## [0.3.0] — 2026-08-31

- **`chiproof@0.3.0`** — Two spec gaps found by the M2 handoff spike, closed
  together (owner-approved 2026-08-31). **Plugs can now bind the presented
  zktag:** `PlugCtx` gains `zktag` (`string | null` — `null` at tier A, which
  refuses a zktag by D21), and a plug may declare `binds.zktag: true`,
  mirroring `binds.claim`. Evidence bound to one zktag now dies under another
  — a zktag-swapped presentation is a real no (`ok:true, allowed:false`), not
  a shrug — while a zktag-binding plug on a tier-A presentation yields
  `ok:false, reason:'evidence_zktag_unavailable'` (could not check, never a
  "no"), and `binds.zktag:true` with `tierCeiling:'A'` is refused at
  registration as a plug that could never run. **`evidence.require` is now
  optionally per-tier:** `{A?, B?, C?}` lets one verifier instance serve a
  bare tier A (D27) beside an evidence-required tier B (D30), replacing the
  two-instance workaround the spike needed; the 0.2.0 plain-array form keeps
  its instance-global semantics unchanged and `routeEvidence` accepts both
  (new export `normalizeRequire`). 126 tests (116 pre-existing, zero
  regressions), typecheck and a strict-TS adopter gate green; no other
  runtime change.

## [0.2.0] — 2026-08-30

- **`chiproof@0.2.0`** — Types: `verify()` returns `Verdict`; `issueChallenge()`
  typed (options + `Challenge`) — 0.1.0's `.d.ts` declared both as `object`,
  breaking every TypeScript adopter. No runtime change. Added a shared
  `IssueChallengeOptions` typedef (`src/types.js`) and wired both
  `challenge.js`'s `issueChallenge` and `createVerifier(...).issueChallenge`
  to it and to the existing `Challenge` typedef, replacing the widened
  inline `object` annotations. The adopter gate (`ci.yml`/`publish.yml`) now
  also asserts `challenge.nonce: string` reads and rejects
  `issueChallenge({tier: 'Z', ...})` via `@ts-expect-error`, so either bug
  regressing fails the build.

## [0.0.0] — 2026-07-26

- npm name reservation placeholder published (`zkagent@0.0.0`) — no functional code.
- PRD v1.0 drafted (`docs/01-product/zkagent-prd.md`): owner decisions D1–D8 signed,
  NO-GO table, milestones M0–M5, riskiest-assumption register.
- Repo initialized.
