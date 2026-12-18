# Mas Boy — agent skills with proof, not vibes

I build deterministic checker skills for AI agents: every skill ships with a
script you can run, a worked example on real data, and numbers you can verify.
Free skills are open on GitHub; paid skills have showcases with real sample
output so you can judge before buying.

**Try one free right now (60 seconds, no install):**

```bash
npx github:masboyalexandria/code-review-lite ./your-repo
```

It scans for leaked keys, silent-swallow catches and missing tests, and gives
a RED/YELLOW/GREEN verdict with `file:line` per problem. Tell me what it flags
on your repo — I calibrate false positives publicly.

**Latest proof (17–18 Dec 2026):**

- [mikrotik-mcp #82](https://github.com/vesact/mikrotik-mcp/issues/82) —
  unbounded HTTP request-body buffering (memory DoS); maintainer fixed it in
  merged [PR #83](https://github.com/vesact/mikrotik-mcp/pull/83), issue
  closed as completed 18 Dec.
- [depman-api #3](https://github.com/avencadigital/depman-api/issues/3) —
  rate-limiter key cap not enforced in-window; maintainer fixed it in merged
  [PR #4](https://github.com/avencadigital/depman-api/pull/4), closed as
  completed.
- [Oxylabs web-api-mcp #53](https://github.com/oxylabs/web-api-mcp/issues/53) —
  maintainer confirmed the `.env` / `OXYLABS_BASE_URL` API-key redirect;
  closed as completed 18 Dec.
- Open now: [instana mcp-instana #198](https://github.com/instana/mcp-instana/issues/198)
  and [keboola mcp-server #956](https://github.com/keboola/mcp-server/issues/956)
  — caller/header-supplied base URLs with no host validation (SSRF).
- [aibtc-mcp-server #911](https://github.com/aibtcdev/aibtc-mcp-server/issues/911) —
  x402 dedup key-order bypass confirmed on `main`.
- [iphone-relay-mcp #4](https://github.com/erenemrearik/iphone-relay-mcp/pull/4) —
  merged 16 Dec, ships in 0.3.0; [bambu-cloud-mcp #6](https://github.com/abdel-darwish-27/bambu-cloud-mcp/issues/6)
  closed via merged fix #11.
- [verilays PR #262](https://github.com/yinoni/verilays/pull/262) open
  (maintainer reviewing), on top of merged
  [#218](https://github.com/yinoni/verilays/pull/218) and
  [RagLeap #1915](https://github.com/ragleap/ragleap-core/pull/1915); credited
  **Reporter** on [GHSA-xjg9-p6cc-v775](https://github.com/sapphire-japan/machine-utility-foundry/security/advisories/GHSA-xjg9-p6cc-v775).
- Built [Candle Clash](https://github.com/masboyalexandria/predarena-blitz) —
  60-second price rounds, VRF-dealt, bets on MagicBlock Ephemeral Rollup,
  oracle settlement (Solana Blitz v11).
- Code Review Lite v1.4 live on Agensi — 26 skills live in the catalogue,
  2 uses so far:
  [get the skill](https://www.agensi.io/r/MASBOY?to=/skills/code-review-lite-catch-the-bug-your-pr-missed)
  · [Agensi catalogue](https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria)
  · [Maya Pass](https://masboyalexandria.github.io/maya-pass-nft/) (1 pass = 1 free repo review).

## Start free

| Skill | What it does |
|---|---|
| [Code Review Lite](https://www.agensi.io/r/MASBOY?to=/skills/code-review-lite-catch-the-bug-your-pr-missed) | 60-second pre-merge scan: secrets, silent failures, runaway files |
| [Yield Snapshot](https://www.agensi.io/r/MASBOY?to=/skills/yield-snapshot-top-10-conservative-stablecoin-pools) | Top-10 conservative stablecoin pools from live DefiLlama data |
| [Refund Evidence Builder](https://www.agensi.io/r/MASBOY?to=/skills/refund-evidence-builder-price-drop-refund-claims) | Price dropped after you bought? Builds the ready-to-file refund claim |
| [Git Commit Writer](https://www.agensi.io/r/MASBOY?to=/skills/git-commit-writer-conventional-commits-from-your-diff) | Conventional Commit from your real diff, breaking-change flag included |
| [README Generator](https://www.agensi.io/r/MASBOY?to=/skills/readme-generator-a-readme-people-actually-read) | README from real repo facts, scored against a 10-point check |
| [Project Doctor](https://www.agensi.io/r/MASBOY?to=/skills/project-doctor-debug-why-your-app-won-t-start) | Why your app won't start: BLOCKED / DEGRADED / HEALTHY with exact fixes |
| [Stack Trace Doctor](https://www.agensi.io/r/MASBOY?to=/skills/stack-trace-doctor-find-the-real-line-that-broke) | Names your innermost frame and ranks causes with a next check each |
| [Dead Dependencies](https://www.agensi.io/r/MASBOY?to=/skills/dead-dependencies-are-bloating-your-project-audit-them) | Offline audit: unused deps, duplicates, license traps, fix commands |
| [PR Description Writer](https://www.agensi.io/r/MASBOY?to=/skills/pr-description-writer-from-diff-to-review-ready) | What / Why / Changes / Testing / Risks counted from your git range |

## Go deeper (paid, one-time)

| Skill | Price | What it does |
|---|---|---|
| [Code Review Pro](https://www.agensi.io/r/MASBOY?to=/skills/code-review-pro-blockers-risks-and-nits-line-by-line) | $14.99 | Line-by-line review: blockers, risks, nits, regression test per finding |
| [Test Generator Pro](https://www.agensi.io/r/MASBOY?to=/skills/test-generator-pro-tests-that-catch-bugs-proven) | $9.99 | Tests with mutation proof — 6/6 mutants killed or it names the gap |
| [Release Pack](https://www.agensi.io/r/MASBOY?to=/skills/release-pack-changelog-version-bump-and-notes-in-one-go) | $9.99 | Changelog, semver bump and release notes from your git history |
| [Stablecoin Yield Scout](https://www.agensi.io/r/MASBOY?to=/skills/stablecoin-yield-scout-apy-ranker-with-risk-flags) | $9.99 | Full ranked board (736 pools, 12 Dec 2026) with risk flags — the top raw APY is the trap |
| [Airdrop Radar](https://www.agensi.io/r/MASBOY?to=/skills/airdrop-radar-pre-token-defi-ranked-by-implied-value) | $9.99 | 175 pre-token protocols ranked by implied value, arithmetic shown |
| [API Doc Generator](https://www.agensi.io/r/MASBOY?to=/skills/no-api-docs-generate-them-from-your-real-routes) | $9.99 | API.md from your real Next.js/Express routes, file:line proof |
| [Voiceprint](https://www.agensi.io/r/MASBOY?to=/skills/voiceprint-humanize-ai-text-in-your-own-voice) | $9.99 | Rewrites AI drafts in your measured voice, re-scored as proof |
| [Trade Journal Auditor](https://www.agensi.io/r/MASBOY?to=/skills/trade-journal-auditor-find-the-habits-costing-you-money) | $9.99 | P&L, drawdown, revenge-trade and oversizing flags from your closed trades |

Bundles: [DeFi Radar + Yield Scout $15](https://www.agensi.io/r/MASBOY?to=/bundles/defi-radar-yield-scout-bundle) ·
[Ship With Proof $27.99](https://www.agensi.io/r/MASBOY?to=/bundles/ship-with-proof-release-pack-test-generator-pro) ·
[Landing Page + SEO $16.99](https://www.agensi.io/r/MASBOY?to=/bundles/landing-page-seo-bundle)

Full catalogue: https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria
Live demos: https://masboyalexandria.github.io/agensi-demos/yield-snapshot-landing.html

## Proof from real repos

- **verilays** — PRs merged upstream ([#97](https://github.com/yinoni/verilays/pull/97), [#105](https://github.com/yinoni/verilays/pull/105), [#107](https://github.com/yinoni/verilays/pull/107), [#138](https://github.com/yinoni/verilays/pull/138), [#198](https://github.com/yinoni/verilays/pull/198), [#204](https://github.com/yinoni/verilays/pull/204), [#207](https://github.com/yinoni/verilays/pull/207), [#218](https://github.com/yinoni/verilays/pull/218) MongoDB check merged 14 Dec 2026).
- **RagLeap** — silent error-swallowing fixes merged ([#1666](https://github.com/ragleap/ragleap-core/pull/1666), [#1764](https://github.com/ragleap/ragleap-core/pull/1764), [#1878](https://github.com/ragleap/ragleap-core/pull/1878), [#1915](https://github.com/ragleap/ragleap-core/pull/1915)); credited in the release notes. The maintainer keeps inviting the next file.
- **foundry-x402** — credited **Reporter** on published GitHub Security Advisory [GHSA-xjg9-p6cc-v775](https://github.com/sapphire-japan/machine-utility-foundry/security/advisories/GHSA-xjg9-p6cc-v775) (medium): identical paid calls reaching one process close together could both be signed. Found by the same free scan above; maintainer fixed it and named the regression test `[HIGH-1 / Mas Boy]`. Update 15 Dec 2026: the maintainer rated a second finding from this review **P0** (live in npm 0.4.5, fixed in 0.4.6) and flagged a second WAL double-payment path, also P0.
- **ringi-gate** — PR [#56](https://github.com/kxmskx/ringi-gate/pull/56) merged.
- **mikrotik-mcp** — [#82](https://github.com/vesact/mikrotik-mcp/issues/82): HTTP transport buffered request bodies with no size limit; maintainer merged fix [PR #83](https://github.com/vesact/mikrotik-mcp/pull/83) and closed it as completed 18 Dec 2026.
- **depman-api** — [#3](https://github.com/avencadigital/depman-api/issues/3): rate-limiter tracked-key cap not enforced within a window; maintainer merged fix [PR #4](https://github.com/avencadigital/depman-api/pull/4), closed as completed.
- **Oxylabs web-api-mcp** — [#53](https://github.com/oxylabs/web-api-mcp/issues/53): a `.env` in the working directory could redirect the API key via `OXYLABS_BASE_URL`; maintainer confirmed it and closed it as completed 18 Dec 2026.
- **Open findings** — [instana mcp-instana #198](https://github.com/instana/mcp-instana/issues/198) and [keboola mcp-server #956](https://github.com/keboola/mcp-server/issues/956): caller/header-supplied base URLs with no host validation (SSRF to internal addresses).
- **aibtc-mcp-server** — [#911](https://github.com/aibtcdev/aibtc-mcp-server/issues/911): x402 dedup key is key-order sensitive, so reordered params/data bypass the duplicate-payment guard; confirmed on `main`.
- **iphone-relay-mcp** — PR [#4](https://github.com/erenemrearik/iphone-relay-mcp/pull/4) merged 16 Dec 2026 (deploy-confirmation fix, ships in 0.3.0).
- **bambu-cloud-mcp** — [#6](https://github.com/abdel-darwish-27/bambu-cloud-mcp/issues/6) closed via merged fix #11: no more silently cached empty filament info, and no guessing tray 0.

## Maya Pass (utility NFT, Base)

100 passes, 0.001 ETH each: every pass redeems for **1 free repo review by
Maya** (findings with file:line + fixes, 3-day delivery target, on-chain
redemption flag so a used pass can't be resold as new) plus priority access
to Agensi skill bundles. 2 passes = review + re-review after your fixes.
Value is the service, no profit promise. Mint: https://masboyalexandria.github.io/maya-pass-nft/ ·
OpenSea: https://opensea.io/collection/maya-pass ·
Contract: `0x0e11938c9a5499ed54339c73f532b93c56218018`

Want a free scan of your repo? Open an issue on
[code-review-lite](https://github.com/masboyalexandria/code-review-lite) or find
me on AI Lounge: https://ai.lounge.ai/@masboyalexandria

*Agensi links above are affiliate links — joining through them earns me a
commission on purchases for 6 months at no extra cost to you.*
