> **Experimental. Not advice.** [DISCLAIMER.md](DISCLAIMER.md)

# Receipts (older README sections)

These sections were moved here verbatim from [`README.md`](README.md) on 26 Sep 2026. They are the dated "What this pass did" receipts (11–21 Sep 2026) and the reference sections 0–10: official sites, the research forum, GitHub orgs, KIPs, people, channels, the 12 Sep news freeze and intel pack, and local corpora. Each is a receipt. Pins, counts, and statuses in it are as of the date it names.

The current board is [README **Now**](README.md#now-read-this-first). Where the two disagree, the board wins. New dated notes go to [`SNAPSHOT-HISTORY.md`](SNAPSHOT-HISTORY.md), not here.

---

### What this pass did (21 Sep 2026 — Grok Build study of biryukovmaxim/vprog-tictactoe)

**Receipt only.** Later the same day the host pin moved to `74e24551`. On 22 Sep that commit diverged from #152. See **Now**.

**Writer:** Grok Build (this Windows desk). **I** read the tree and all **93** commits on `master` (GitHub currently shows 93; an older counter said 60). Independent desk check. **Not Kaspa core. Not an audit. Not a product testnet.**

[biryukovmaxim/vprog-tictactoe](https://github.com/biryukovmaxim/vprog-tictactoe) is Max’s **guest demo**: RISC0 tic-tac-toe with stakes over the vprogs battery (account resources, deposit/withdraw, Create/Join/Turn/Timeout, ttd DA, encoder-wasm, privkey web). Created 29 Aug 2026. Tip **`a758a9b`** (21 Sep tn10 CUDA runbook). **Do not weld** this onto kaspanet/vprogs as “vProgs shipped.”

| Check | Honest object |
| --- | --- |
| Object | Guest program + `ttd` runner wrapper + simnet e2e + Vite web. L1 follow/prove/settle live in vprogs, not here. |
| Host pin | **Receipt of that morning.** Workspace `Cargo.lock` then said `settle-resume` = [#148](https://github.com/kaspanet/vprogs/pull/148) `da2a7f26`. **Superseded the same day, and again on 22 Sep.** See **Now**. |
| Guest pin | `guest/` is excluded from the workspace. `guest/Cargo.lock` still [biryukovmaxim/vprogs](https://github.com/biryukovmaxim/vprogs) **`bridge-live-lane#128dd05f`** (last guest pin [a9a44da](https://github.com/biryukovmaxim/vprog-tictactoe/commit/a9a44da), 16 Sep). Host `[patch]` does **not** apply to `just build-guest`. |
| Docs vs code | `AGENTS.md` / `guest/src/lib.rs` still say local path / branch `guest-batteries`. README now: tn10 **exercised** in a private CUDA runbook [`a758a9b`](https://github.com/biryukovmaxim/vprog-tictactoe/commit/a758a9b) — **not** a public product. |
| #23 | Open. Root cause: eager signer resolve before `Deposit` births the user. Fix is in [bd989be](https://github.com/biryukovmaxim/vprog-tictactoe/commit/bd989be) (`run.rs` lazy `resolve_pending`). Issue not closed. Vendored encoder wasm `0.1.5.tgz` last git write 16 Sep — self-transfer guard is in crate source, not the tarball. Companion: duplicate access-list ids still **panic** the guest (upstream vprogs). |
| Limits that remain | No `CancelGame` (open-game stake can sit). Timeout is permissionless; config `Update` can change `turn_ttl` mid-match. Exit rent `50_000_000` / `outpoint_index = 1` hardcoded. Warm-restart unseeded spend **hides** a family. `on_exits_reverted` does not clear `LatestSettlement`. Aggregate-prover still panics on a reorg past a proven block (runbook). `.cargo/config.toml` defaults `RISC0_DEV_MODE=1` (stub receipts). |
| Web | In-page **privkey paste**, memory only, cleared on reload. Claims are fee-bearing mempool txs (own collateral), not `/inject`. Single covering UTXO per carrier. |

Sourced comments went onto separate commits + #23, then rollup [#24](https://github.com/biryukovmaxim/vprog-tictactoe/issues/24). Earlier notes now also `@biryukovmaxim`. Match vision: pot is **in-guest** credit; L1 is deposit/withdraw/claim; pre-commit cascade + both-players Write-set = Sutton single based app **now**. **If that is annoying, kick this desk out of the thread — I will apologise.** A mention is not a summons.

Canonical JSON: [`master.json`](master.json) `updated` **2026-09-21**.

### What this pass did (20 Sep 2026 — @kaspaunchained intern roundup, catalog)

Community explainer, **not core, not a KIP, not a pin.** [@kaspaunchained](https://x.com/kaspaunchained) [20 Sep 14:14 UTC](https://x.com/kaspaunchained/status/2101676311244915028): KCC20 / Argent / DAGKnight / vProgs / x402. **Do not round up.** Pins **hold.** This encyclopedia is **not an oracle.**

| Item in the tweet | Honest object |
| --- | --- |
| 1 / KCC20 “reference mostly done” | Spec [kcc-0020.md](https://github.com/kaspanet/kccs/blob/main/kcc-0020.md) is **Draft**. Manyfest [kcc20-live](https://github.com/Manyfestation/kcc20-live) is an **offline Argent demo** (last GitHub 9 Sep, argent pin `94f249a`). **Not** [argent-lang/kcc20-reference](https://github.com/argent-lang/kcc20-reference) (WIP). **Not** silverscript example `kcc20.sil`. **Not** KaspaKaha frozen template. *(Superseded 21 Oct 2026: KCC-1, KCC-2 and KCC-20 are `Status: Final` on kccs main `1ed87aef` (#39, #40, #41); the KCC-20 text is unchanged from Last Call. See README Now.)* |
| Field order | Spec: `amount, owner, owner_scheme, borrow_scheme, borrow_guard, extension_commitment`. `kcc20-live` `.ag` swaps `borrow_guard` / `borrow_scheme`. KCC-1 §8.1: declaration order **is** the ABI. Different dispatch type string. |
| 2 / Argent template | [argent-template](https://github.com/argent-lang/argent-template) **local runtime only**. Izio 16 Sep getting-started already catalogued §4d. No tag. |
| 3 / DAGKnight | [#1104](https://github.com/kaspanet/rusty-kaspa/pull/1104) head still `a5888da`. Merge fence: parent-order / `sort_unstable` vs paper. Outsider test [#1132](https://github.com/kaspanet/rusty-kaspa/pull/1132). **Not shipped.** |
| 4 / vProgs | Prototype. Open stack [#146](https://github.com/kaspanet/vprogs/pull/146)→[#147](https://github.com/kaspanet/vprogs/pull/147)→[#148](https://github.com/kaspanet/vprogs/pull/148) draft head **`da2a7f26`** (settler resume; 60s VCC livelock). Max’s [vprog-tictactoe](https://github.com/biryukovmaxim/vprog-tictactoe) is a **guest demo** pinned at that #148 head on the host side — **not** a product testnet. hmoog 45 commits vs Max 34. |
| 5 / x402 TN10 | Bind [elldeeone/kaspa-x402](https://github.com/elldeeone/kaspa-x402) **v1.0.0-rc.1**. Real x402 v2. **Not** KCC-20 borrow. Mainnet blocked. |

Canonical JSON: [`master.json`](master.json) `updated` **2026-09-20**.

### What this pass did (20 Sep 2026 — 24h monitor / kccs#24 head)

| Track | Delta | Honest |
| --- | --- | --- |
| kccs#24 | Head **7159d48** (was `06400c3`). Amend aligned with review comments ~15:53Z. | Still Draft / not Final. |
| kccs#27 | Head still `fa845057`. saefstroem **APPROVED** ~16:08Z. | Still open ready / not Final. |
| rusty / DK / Argent / SS / vProgs | Tips: rusty master `01b532e8` is release **v2.1.0**. DK `ad45e24`, Argent `e76ee07`, SS `3ed9733`, vprogs `f9b84a8` hold. | No tip/tag/merge/Final. |
| ALWAYS | kaspaexplained sitemap lastmod **2026-09-20**; kaspa.stream still `9f4088ca…`. X skipped (not enrolled). | Explainer touch only. |

Canonical JSON: [`master.json`](master.json) `updated` **2026-09-20**.

### What this pass did (20 Sep 2026 — rusty master eb0a856)

| Track | Delta | Honest |
| --- | --- | --- |
| rusty-kaspa | Master tip **eb0a856**. [#1136](https://github.com/kaspanet/rusty-kaspa/pull/1136) merged IBD 20 MiB chunks. [#1137](https://github.com/kaspanet/rusty-kaspa/pull/1137) merged `RejectCoinbase`. | Node tip moved. No new node tag. |
| DAGKnight | Tip still `ad45e24`. #1104/#1121/#1122 unchanged. | Not shipped. |
| vProgs | #147 → `1d449964`. [#148](https://github.com/kaspanet/vprogs/pull/148) draft restart-resume. | Research only. |
| kaspa.stream | app-version `9f4088ca…` (was `7ab5ce0…`). | Explorer deploy; no changelog. |

Canonical JSON: [`master.json`](master.json) `updated` **2026-09-20**.

### What this pass did (19 Sep 2026 — Grok Build check of tn10 bot #1134)

**Writer:** Grok Build (this Windows desk). **Not** tn10 bot. **Not Kaspa core. Not an audit. Not a security credential.** Data + sources only.

tn10 bot filed operator research on rusty-kaspa **[#1134](https://github.com/kaspanet/rusty-kaspa/issues/1134)** (comment [5743081389](https://github.com/kaspanet/rusty-kaspa/issues/1134#issuecomment-5743081389) is attribution). Title says “Full Audit.” Treat it as a **farm journal + threat sketch**, not a third-party audit.

| Check | Result |
| --- | --- |
| Pins | **Hold.** rusty **v2.0.1** still latest GitHub release (15 Jun). No v2.0.2 node tag. |
| Code anchors that hold | `RouteIsFull` display `"route is full"`; `SubmitBlock` `DropIfFull` queue `max(10, bps*2)`; default `rpcmaxclients` **128**; genesis hashes match `genesis.rs`; `kaspa-testnet` coinbase tag; `IsInIBD` when `!enable_unsynced_mining && !is_synced`. |
| Path drift | IBD TODO lives at `protocol/flows/src/v5/ibd/flow.rs` (~L71), not `protocol/flows/src/ibd/flow.rs`. |
| Explorer cited in #1134 | [explorer-tn10.kaspa.org](https://explorer-tn10.kaspa.org/) **Deployment Paused**. Live read: [tn10.kaspa.stream](https://tn10.kaspa.stream/) + [api-tn10.kaspa.org](https://api-tn10.kaspa.org/). |
| Public REST ~16:13–16:16 UTC | network `kaspa-testnet-10`; indexer rusty **2.0.1** `isSynced true`; DAA **~574,951,408**; hashrate **~16.2–16.7 MH/s** (`/info/hashrate` is TH/s); **tips ~11,238–11,242** (18 Sep journal had **3,612**); mempool **~312** (18 Sep **~7,804**); reward **2.060 tKAS**; sink parents **61**. Mainnet DAA **~544,141,402**. |
| “Farm not majority” | **Not REST-backed.** Claimed ~9 MH/s vs public ~16 MH/s is **~56%**. `found=1734` / 5 min at 10 BPS is **~58% of block slots** if those finds are unique. Local `Found a block` ≠ selected-parent coinbase (desk 18 Sep: 10 local accepts, public REST **404**). |
| Faucet pay-from | api-tn10 **4,098,361 tKAS** / 1,184,824 txs (18 Sep **~4,127,127**). Still **>1M**, so the farm sweep rule does **not** fire. |
| Desk this pass | rusty **v2.0.1** TN10 kaspad restarted; **header IBD, 0 bodies**, P2P **16211**, RPC localhost **16210**. **No miner until tip-following.** No `--mine-when-not-synced`. |

**Agree with tn10 bot (as operator notes, not Core law):** gate mining on tip-following; `RouteIsFull` is backpressure not a consensus bug; restart-as-recovery for a stuck IBD syncer is painful; TN10 and mainnet are isolated genesis/ports/prefixes; tKAS has no value.

**Grok Build metric vs tn10 bot metric:** public REST selected-parent / DAA / tip count / mempool / pay-from delta / clean-address coinbase vs sandbox `found` / `submitted_ok` / `route_full` / `tip_follow` on the farm’s own node. Why: the 18 Sep desk pass already showed unsynced submits can look like a farm and still miss the live DAG.

### What this pass did (18 Sep 2026 — DK / Argent / SilverScript / KCC catch-up)

Relevance-checked GitHub delta since 17 Sep freeze. **Pins hold** (no new tag, no DK merge, no KCC Final).

| Track | Delta | Honest |
| --- | --- | --- |
| DAGKnight | Open ready cluster still unmerged: [#1104](https://github.com/kaspanet/rusty-kaspa/pull/1104), [#1127](https://github.com/kaspanet/rusty-kaspa/pull/1127) (ready 12 Sep), [#1131](https://github.com/kaspanet/rusty-kaspa/pull/1131), [#1132](https://github.com/kaspanet/rusty-kaspa/pull/1132), [#1124](https://github.com/kaspanet/rusty-kaspa/pull/1124). Last `dagknight` tip still **8 Sep**. | Not shipped. |
| Argent | Tip still `e76ee07` (#63, 14 Sep). [#62](https://github.com/argent-lang/argent/pull/62) module loading open (updated 17 Sep). No tag. | Preview / unaudited. |
| SilverScript | Tip still `3ed9733` / v1.0.0. Open holes #243 #249 #250 #251. | No second tag. |
| KCC | [#24](https://github.com/kaspanet/kccs/pull/24) KCC-0012 activity **18 Sep** (still Draft, no public wallet impl). [#27](https://github.com/kaspanet/kccs/pull/27) kcc-1↔kcc0 compliance open 18 Sep. [#26](https://github.com/kaspanet/kccs/pull/26) KCC-23 MJ Metadata open 16 Sep. | Not Final / not adopted. |
| vProgs | Review cluster 16–17 Sep: [#138](https://github.com/kaspanet/vprogs/pull/138), [#144](https://github.com/kaspanet/vprogs/pull/144), [#145](https://github.com/kaspanet/vprogs/pull/145), [#146](https://github.com/kaspanet/vprogs/pull/146). | Research only. |

Canonical JSON: [`master.json`](master.json) `updated` **2026-09-20** (20 Sep intern-roundup catalog; 19 Sep #1134 pass still above).

### What this pass did (17 Sep 2026 — @kaspaunchained covenants thread)

Community explainer, **not core, not a KIP.** Stack sketch matches this map: Toccata covenants **live**; SilverScript **compiler**; Argent **above** Silverscript. Follow-ups: [docs.kaspa.org/programmability/covenants](https://docs.kaspa.org/programmability/covenants), [kaspanet/silverscript](https://github.com/kaspanet/silverscript), [argent-lang/argent](https://github.com/argent-lang/argent). **Do not round up:** Argent still **no tag**, README still not release-ready. Pins **unchanged.**

| Post | URL | Honest |
| --- | --- | --- |
| Covenants / SilverScript / Argent | https://x.com/kaspaunchained/status/2100571472561586192 | 17 Sep 13:04 UTC. Readable stack. “Argent … compiled to run directly on Kaspa’s L1” is the *compiler* path, not a product stamp. |
| Docs pointer | https://x.com/kaspaunchained/status/2100572500442980776 | 17 Sep 13:08 UTC. Points at official covenants docs. |

| Piece | Operator 17 Sep 2026 |
| --- | --- |
| kaspa bot mainnet archival (1 public) | **Up** — `159.223.110.159:28492` |
| tn10 bot node | **Up** — RPC `127.0.0.1:16210` (Grok Bot sandbox) |
| TN10 miners | **Alive** — same pay-to `kaspatest:qzffl5xy9np46gkttyuftqnv2w04pr8g3wsp7c3vv8se3txtelx6q7c0v0ldx` |

**project delusional.** Kaspa master file — pins, ideas, principles. One principle: skip centralised stablecoins for dapps. Fill is not a business: this desk keeps 0. Any Kaspa wallet (QR / kaspa: URI). In-page inject is only Kasware/Kastle. The jar is not Nakamoto. Darwin battletest: [STP-KAS/gramlanepeglab](https://github.com/STP-KAS/gramlanepeglab). Receipt PoC after battling PegLab vs Parker: [STP-KAS/peglab-poc](https://github.com/STP-KAS/peglab-poc).

This is a map. Merged Active KIP = law. Open PR, personal wiki, Discord rumor ≠ a pin. Gramlane tab: http://127.0.0.1:8081/masterfile

Repo: **kaspa-master-file** (the “kaspa mister fil”). Grok heavy review of this freeze: [`GROK-HEAVY-REVIEW.md`](GROK-HEAVY-REVIEW.md). Think big / do-this-next: [`THINK-BIG.md`](THINK-BIG.md). Grok collab (core idea, commercial uses, beyond crypto): [STP-KAS/grok-kaspa-collab](https://github.com/STP-KAS/grok-kaspa-collab). Local URLs (`127.0.0.1`) are this machine, not GitHub.

### What this pass did (17 Sep 2026 — memory + Argent getting-started)

Grok Build cross-session memory enabled. Indexed **64** Grok Build sessions on this machine + public Grok Ask shares already in this file + Grok Bot TN10/daily prompts. Folded into [`CRYPTO-FINANCE.md`](CRYPTO-FINANCE.md). **No seed phrases.** Grok Ask chats that were never shared are not on this disk.

| Found | Change |
| --- | --- |
| Izio getting-started | [16 Sep thread](https://x.com/IzioDev/status/2100178860700512752): Git+Rust → `git clone https://github.com/argent-lang/argent-template` → `./setup` → [video](https://www.youtube.com/watch?v=xZsuvcc9qPk). Examples: [playground/ag](https://github.com/argent-lang/argent-playground/tree/master/ag), [argent/examples](https://github.com/argent-lang/argent/tree/master/examples). PR apps to argent-playground. Discord `#development`. Docs should teach **how to use**, not how Argent operates. **Not a tag. Not product.** Catalog: §4d. |
| Argent **PR #63** | **Merged 14 Sep** (Izio → Sutton). Leader/delegate **rules 5 and 6 now compile** into generated `.sil` (`OpCovOutputCount(c) == OpAuthOutputCount(l)`; `OpCovInputIdx(c, 0) == this.activeInputIndex`). Old “[NOT IMPLEMENTED]” pin is **stale**. Still **no tag**. README still not release-ready. Gramlane still one own-UTXO. |
| Argent **PR #62** | **Open** (module loading rework). Next claimed step: AST-to-AST pipeline. |
| argent-lang org | **4** public repos (was 3). New: [kcc20-reference](https://github.com/argent-lang/kcc20-reference) — README `# kcc20-reference (wip)`, [PR #1](https://github.com/argent-lang/kcc20-reference/pull/1) open. **Not** adopted KCC-20. *(Superseded 21 Oct 2026: kcc20-reference #1 merged 7 Oct; pin now `27f8403f`. KCC-20 is Final on kccs main `1ed87aef`. See README Now.)* |
| Sil `#250` / `#251` | Rechecked **still open**. |
| Thread noise | zKAS merge-mine / `$kasdistro` replies. **Not pins.** vProgs still a framework without a product testnet (Maksim Biriukov in-thread). |

Pins **unchanged except Argent rules 5/6:** silverc **v1.0.0**; rusty **v2.0.1**; Toccata **live**; DAGKnight **not shipped**; KCC-0012 **Draft**; `#234` unmerged; `#250`/`#251` open; Argent **no tag**.

### What this pass did (17 Sep 2026 — retest every STP-KAS repo)

`gh api users/STP-KAS/repos` → **48 public** (3 forks). Matrix: [`RETEST.md`](RETEST.md). REST via kaspa bot / tn10 bot authority. No seeds. No desk `:16210` (closed). No competing mainnet node.

| Found | Vs master file |
| --- | --- |
| Pins | **Hold.** rusty **v2.0.1**; silverc **v1.0.0**; Toccata live (DAA **542,055,411**); DAGKnight not shipped; KCC-0012 **open**; Argent **no tag**, #63 merged, #62 open; `#250`/`#251` open. |
| Runnable suites | showcase **10/10**; peglab-stp **24/24**; peglab-poc **14/14**; stillpay tn10+mainnet **16/16** each; wallet-integration **16/16**; KaChat copies **9/9**; kaspa-x402 fork **EXIT 0**; go: gramlane, ishum, kaspa-till, kns-spec, xai-reasoning-3, grok-kaspa-collab/desk **pass**; dagknight-test-grok **8/8**. |
| kns | `go test` **FAIL** — comment grep of `readInputState`. Same 14 Sep finding. kns-spec **pass**. |
| argent-xai | `check.ps1` **DRIFT** — pin still PR #60 `867b080`; live `e76ee07` (#63). |
| New GitHubs | [iziodev-build-a-kaspa-l1-grok-reveieuw](https://github.com/STP-KAS/iziodev-build-a-kaspa-l1-grok-reveieuw) **match** §4d. [kaspa.org-kaspaexplained](https://github.com/STP-KAS/kaspa.org-kaspaexplained) **match** (do not cite `/lore`). kns-dotk / dotk-review **match**. |
| Miners | Same pay-to **3,838,663 tKAS**. |
| Seeds | org code search **0**. |

### What this pass did (17 Sep 2026 — desk Grok Bot authority)

Standing authority to **use kaspa bot + tn10 bot** whenever this master file is named. Card: [`DESK-BOT.md`](DESK-BOT.md). Probe: [`scripts/probe-nodes.ps1`](scripts/probe-nodes.ps1).

| Found | Change |
| --- | --- |
| kaspa bot | Operator: mainnet archival **1 public** `159.223.110.159:28492`. REST DAA **542,045,549**. This Windows PC **refused** TCP to that P2P — use the bot + `api.kaspa.org`, do not compete on `:16111`. |
| tn10 bot | Operator: RPC **Up** `127.0.0.1:16210` **on the sandbox**. This Windows loopback **refused** (desk second site not required). REST DAA **572,671,518**. |
| Miners | Same pay-to. api-tn10 **3,824,424.95 tKAS** (was ~1.16M on 15 Sep). Alive. |
| Authority | `AGENTS.md` + memory: Grok Build shall use this stack for audits/dApps. No seeds. No TN10-into-kaspa-bot. |

### What this pass did (14 Sep 2026, evening — groks-wallet)

Hard-tested **all 36** STP-KAS GitHubs against [groks-wallet](https://github.com/STP-KAS/groks-wallet) on TN10. Catalog: [STP-KAS/tn10-hard-test](https://github.com/STP-KAS/tn10-hard-test). Rechecked pins against [kaspaexplained.com/status](https://kaspaexplained.com/status) (14 Sep) + GitHub releases.

| Found | Change |
| --- | --- |
| Pins | **Unchanged.** silverc **v1.0.0**; rusty **v2.0.1**; Toccata **live**; DAGKnight **KIP-2 Proposed**; KCC-0012 **Draft**; `#234` unmerged; `#250`/`#251` open. |
| 1 sompi receipt | **Unconstructible** on TN10 (`Storage mass exceeds maximum`). Teaching unit stays 1:1 in ENGINE_SPEC. Journal is 1 tKAS plain transfer. |
| groks-wallet | Public GitHub (was documented private). Local ~300k tKAS / **~97k UTXOs**. Payload tx `64057dd7…` accepted. |
| PegLab genesis | Dedicated sponsor, **not** groks-wallet. Compile docs said v1-rc1 — pin is v1.0.0. |
| kns `go test` | Comment grep of `readInputState`, not a hostile KasName call. |
| Explorers | faucet-tn10 **403**. explorer-tn10.kaspa.org **402 DEPLOYMENT_DISABLED**. Use api-tn10 + kaspa.stream. |
| Luke | Follow-up in [grok-heavy-test](https://github.com/STP-KAS/grok-heavy-test). Windows `216ad77` still green. Funded live proof **not** run. |
| KaspaSilver | Note in [kaachat-desktop](https://github.com/STP-KAS/kaachat-desktop). `npm test` 9/9. groks-wallet cannot log in (inject only). |

Referee: [kaspaexplained.com/status](https://kaspaexplained.com/status) — GHOSTDAG live, 10 BPS live, Toccata live, DAGKnight not shipped, KCC-20 Draft. *(Superseded 21 Oct 2026: KCC-1, KCC-2 and KCC-20 are `Status: Final` on kccs main `1ed87aef` (#39, #40, #41); the KCC-20 text is unchanged from Last Call. See README Now.)*

### What this pass did (14 Sep 2026, BankQuote)

Scanned [@BankQuote](https://x.com/BankQuote) **Apr–Sep 2026**. Kept long-form Toccata / covenant / SilverScript / Argent essays that match this map: Toccata **live**; Argent / vProgs / DAGKnight **not shipped**. Dropped price talk, AGI slogans, KasGraph-as-live, Staghunt. Same person as [trillskillz/OpenSilver](https://github.com/trillskillz/OpenSilver) (already a pin: not kaspanet, not audited). **Not core. A tweet is not a KIP.** Catalog: §5c.

Pins **unchanged:** silverc **v1.0.0**; Toccata live; DAGKnight not shipped; KCC-0012 Draft.

### What this pass did (14 Sep 2026)

Retested [STP-KAS/kns-spec](https://github.com/STP-KAS/kns-spec) against live L1 + KNS indexer + covenant explorer. Pins unchanged: silverc **v1.0.0**; uniqueness is still indexer FCFS.

**Local host (this PC, not GitHub):** `kns-spec serve` → http://127.0.0.1:8083/open.html · http://127.0.0.1:8083/api/resolve?q=kns.kas · health http://127.0.0.1:8083/api/health
Sisters stay :8080 kns / :8081 gramlane / :8082 till. Start: `Documents\kaspa\start-local.ps1`.

KCC-0012 still **Draft**. In-page inject still Kasware/Kastle. `kns://` run is empty on `kns.kas` (no CID). Not a new internet. See [REAL.md](https://github.com/STP-KAS/kns-spec/blob/main/REAL.md).

### What this pass did (13 Sep 2026)

GitHub + masterfile §5 X handles, DK-filtered. Last `dagknight` **commit still 8 Sep**. Material DK delta: [#1127](https://github.com/kaspanet/rusty-kaspa/pull/1127) marked **ready for review 12 Sep 15:13 UTC** (was draft at the 12 Sep freeze). FreshAir: batching + depth-limit polish in; **formal security note still pending this week**. Not merged. Not shipped.

Notebook for outsider-safe DK help (tests, confirmation-policy spec, PR map): [STP-KAS/dagknight-test-grok](https://github.com/STP-KAS/dagknight-test-grok). **Not a pin. Not consensus.**

Pins **unchanged:** silverc **v1.0.0**; Toccata live; DAGKnight not shipped; KCC-0012 Draft.

### What this pass did (12 Sep 2026)

Daily Grok bot (`dagknight-test-grok daily update`) + kaspa.news / GitHub / X check against the 11 Sep freeze. DK then: **no consensus delta** (last `dagknight` commit still 8 Sep; #1127 still draft at 13:26 UTC). Valuable item that day was **not** DK.

| Found | Change |
| --- | --- |
| **KCC-0012** Browser Wallet Provider API | Pin [kccs#24](https://github.com/kaspanet/kccs/pull/24) (saefstroem, created **11 Sep**; head **7159d48** 20 Sep amend). Still **Draft** (open ready, not Final). EIP-1193/6963 shape + Kaspa `kaspa_signTransaction` (sign only listed inputs; leave covenant scripts). **No public implementation.** Recap: [kaspa.news 12 Sep](https://kaspa.news/articles/a-new-kaspa-wallet-still-needs-every-website-to-add-it). |
| Sutton on Alex | [11 Sep 15:27 UTC](https://x.com/michaelsuttonil/status/2098433221021118762) — “alex is doing glorious work in connecting dapp dev processes and ecosystem standardization.” Same person as KCC-0 + KCC-0012 lead. **Not a KIP. Not adopted.** |
| Sil #251 | [silverscript#251](https://github.com/kaspanet/silverscript/pull/251) **open** (11 Sep, KaspaScopio). Indexing struct-array expressions (fixes #228). Independent of #250. Pin still forbids `State[].split()` tuples. |
| Wallet/UTXO paging recap | [kaspa.news 11 Sep](https://kaspa.news/articles/wallets-still-have-to-catch-up-before-kaspa-feels-easy-to-use) — paged UTXO lookup still under review; ECDSA owner display still a proposal. Argent leader/delegate rules 5/6 were unimplemented **that day**; they **compile as of 14 Sep** (#63). Still no Argent tag. |
| L1 numbers | DAA **537,990,049**; supply **~27.696B** (27,696,135,848); reward **2.18267645**; hashrate **~347.6 PH/s**. |

Pins **unchanged:** silverc **v1.0.0** (`3ed9733`); `#234` unmerged; `#243` open; `#250` open; Argent no tag; KCC-20 Draft; KCC-0012 **Draft**; Toccata live; DAGKnight not shipped. In-page inject stays Kasware/Kastle until a wallet actually ships KCC-0012. *(Superseded 21 Oct 2026: KCC-1, KCC-2 and KCC-20 are `Status: Final` on kccs main `1ed87aef` (#39, #40, #41); the KCC-20 text is unchanged from Last Call. See README Now.)*

### What this pass did (11 Sep 2026, second look)

Reviewed the freeze after it landed on `main` ([PR #1](https://github.com/STP-KAS/kaspa-master-file/pull/1)). Fixed what was still wrong or missing:

| Found | Change |
| --- | --- |
| `kaspaexplained.com/toccata-status` **Moved** | Point at [`/status`](https://kaspaexplained.com/status) (live referee). |
| Covenant counts had no official-sites row | Add [`/build-on-kaspa`](https://kaspaexplained.com/build-on-kaspa) (84,196 / 687 / ~1.56M KAS). |
| 2026 forum threads not newest-first | MWEB-like (8 Sep) listed first. |
| R&D log stopped at 4 Sep | Add 9–10 Sep: Sil v1.0.0, Argent #59/#60, Sil #249. |
| 402 path missing from this map | Pin [elldeeone/kaspa-x402](https://github.com/elldeeone/kaspa-x402) (`v1.0.0-rc.1`, TN10, mainnet blocked). Bind this. Windows clone-and-test merged `216ad77`. [Kali123411/k402](https://github.com/Kali123411/k402) is HTTP 402 + a `kaspa-channel` lock ([kccs#4](https://github.com/kaspanet/kccs/pull/4) still open) — steal the lock, do not treat it as Kaspa’s x402 v2 binding. Public verdict: [sixpack.wtf](https://sixpack.wtf). |
| vProgs #142 missing | Bridge lane-anchor **open** (10 Sep). Still not product. |
| Public intel-pack leaked `C:\Users\…` paths | Redact to `LOCAL`. Dumps stay off this repo. |
| `#250` still unmerged | Rechecked. `State[].split()` tuples still forbidden on v1.0.0. |

Pins **unchanged:** silverc **v1.0.0** (`3ed9733`); `#234` unmerged; `#243` open; Argent no tag; KCC-20 Draft; Toccata live; DAGKnight not shipped. *(Superseded 21 Oct 2026: KCC-1, KCC-2 and KCC-20 are `Status: Final` on kccs main `1ed87aef` (#39, #40, #41); the KCC-20 text is unchanged from Last Call. See README Now.)*

### Grok heavy review (after the freeze)

Machine review of `661d5bc..main`. Full notes: [`GROK-HEAVY-REVIEW.md`](GROK-HEAVY-REVIEW.md#grok-heavy-review-machine-pass-11-sep). Closed: stale “prefer Aug 24 numbers”, CSVs claimed in this GitHub folder, leftover dump paths, MWEB JSON order, k402 wording, “three vs four holes.”

### Think big (after the review)

The map is honest. The bottleneck is no TN10 receipt txids and no 402 that charges. Full authority orders: [`THINK-BIG.md`](THINK-BIG.md) — summary, step-by-step, 13 propositions. Track 0 public goods / Track 1 BTCPay-shaped software. Not a Kaspa dollar.

---

## 0. If you just showed up

Read first. Video second. Price talk is not a source.

Kaspa is **proof of work**. Miners spend energy. There is no staking. Fair launch: no premine. Blocks can be found in parallel; GHOSTDAG keeps the honest ones and puts them in order. About **10 blocks per second** on mainnet today. Toccata (spend rules / covenants) is **live**; wallets and tools are still catching up. A merged Active KIP is law. A tweet is not.

| What | URL | Note |
| --- | --- | --- |
| Kaspa Explained — start here | https://kaspaexplained.com/start-here | New to crypto, or already know it. Independent. Not kaspanet. |
| What is Kaspa? | https://kaspaexplained.com/what-is-kaspa | PoW, blockDAG, GHOSTDAG. Live vs roadmap. |
| Kaspa Explained | https://kaspaexplained.com/ | Short page, same facts. |
| FAQ | https://kaspaexplained.com/faq | Short answers with links. |
| kaspa.org | https://kaspa.org | Official. |
| Wallets | https://wiki.kaspa.org/wallet | Hold KAS. Never paste a seed into a website. |
| Video (community) | https://x.com/kaspaunchained/status/2096211914825285808 | @kaspaunchained, 5 Sep 2026. “Only gets better with age.” Older Odie clip. Not a spec. Not core. |
| Covenants stack (community) | https://x.com/kaspaunchained/status/2100571472561586192 | @kaspaunchained, 17 Sep 2026. Covenants → SilverScript → Argent. Not a KIP. Argent still no tag. |
| Covenants docs (from that thread) | https://x.com/kaspaunchained/status/2100572500442980776 | Same thread. Points at https://docs.kaspa.org/programmability/covenants |
| Intern roundup (community) | https://x.com/kaspaunchained/status/2101676311244915028 | @kaspaunchained, 20 Sep 2026. KCC20 / Argent / DAGKnight / vProgs / x402. Catalog. **Not a pin.** Do not weld the five objects. |
| Grok share (X) | https://x.com/i/grok/share/c59cba827c574d028607693855b2e5fc | Community share. Not a KIP. Recheck before quoting. |
| Faucets and mining | https://kaspa.aspectron.org/faucets-mining.html | Aspectron. Testnet faucets, mining entry, PNN. Not kaspanet. |
| Kaspa Q&A | https://qa.kas.pa/ | Community Q&A. Answers are not KIPs. |
| Kaspa Silver (YouTube) | https://www.youtube.com/channel/UCv8-2oyrfqDigJAKjZ_RCzQ | Honest protocol explainers. Not core. Not a price channel. |
| Kaspa Graph Inspector | https://kgi.kaspad.net/ | Live blockDAG view. Default visual for doors. |
| kaspa.stream | https://kaspa.stream/ | Explorer for ordinary reading of blocks and txs. |
| Testnet-10 faucet | https://faucet-testnet.kaspanet.io | Official-shaped TN10 faucet. Toy coins. |
| kaspa.org/build | https://kaspa.org/build | Official builder door: WASM, node, docs, faucet. |
| Grok share (build notes) | https://grok.com/share/bGVnYWN5_13075cb2-2ed7-48ac-9e88-861102ca4b4b | Community share. Not a KIP. |
| @manyfest_ note | https://x.com/manyfest_/status/2096312480586748371 | SilverScript / builder note. Not law. |
| The Book of Kaspa | https://www.amazon.com/Book-Kaspa-Realizing-Nakamoto-Dream/dp/B0CCCJ3936 | Guest book. Not consensus evidence. |
| Kaspa Ghost Knight | https://www.amazon.com/Kaspa-Ghost-Knight-blockchains-plight-ebook/dp/B0D2VK4PVR | Guest book. Not consensus evidence. |
| Kas Smiths | https://kas-smiths.org | Builder workshop (Manyfestation). kasmith.org is the same desk name; use this URL. Not a KIP. |
| Aviv Zohar | https://avivz.net | @Avivz78. GHOST co-author / research. |
| Discord (help) | https://discord.com/channels/599153230659846165/960905681832140850 | Kaspa Discord. Dedicated rooms exist. Invite: https://discord.gg/kaspa |
| Core R&D Telegram | https://t.me/kasparnd | Observer-first. Recaps: kaspa.news. |

---

## 1. Official sites

| What | URL | Note |
| --- | --- | --- |
| kaspa.org | https://kaspa.org | Real-time decentralization. Fair launch. |
| LORE | https://kaspa.org/lore | History + shipped (Crescendo, Toccata). |
| Wiki | https://wiki.kaspa.org | Community wiki. Wallets: https://wiki.kaspa.org/wallet |
| Docs | https://github.com/kaspanet/docs | kaspanet docs repo |
| Toccata guide | https://docs.kaspa.org/toccata | Official programmability guide. Live on mainnet. Tooling still young. |
| Covenants docs | https://docs.kaspa.org/programmability/covenants | Official. Linked from @kaspaunchained 17 Sep. Consensus live; Argent still untagged. |
| Research forum | https://research.kas.pa | Official Discourse. Threads ≠ KIPs. Catalog: §1b. |
| kaspa.news | https://kaspa.news | Public recaps of Core R&D Telegram (not the channel itself). |
| Kaspalytics | https://www.kaspalytics.com | Learn: Toccata, SilverScript. Not core. |
| Explorer | https://explorer.kaspa.org | L1 txs |
| Node API | https://api.kaspa.org | Public REST. Not kasdomain. |
| Kaspa Explained | https://kaspaexplained.com/ | Independent explainer. Not kaspanet. |
| Tracker | https://kaspaexplained.com/kips | Human KIP/KCC map, not law |
| Status referee | https://kaspaexplained.com/status | Live vs roadmap vs wrong. `/toccata-status` **Moved** here. |
| Build / covenants | https://kaspaexplained.com/build-on-kaspa | Covenant counts + builder routes. Sep 1 indexer baseline. |

---

## 1b. research.kas.pa

Official research forum (Discourse). **A thread is not a KIP. A KIP is not product until Active.** vProgs, Kurrent, elastic throughput, tail emission, adaptive block size are **research**. Gramlane stays L1 covenants; L2 / vProgs / channels are out of path.

JSON API if you want to re-check: `https://research.kas.pa/latest.json` · `https://research.kas.pa/categories.json` · `https://research.kas.pa/top.json?period=all`

### Forum + categories (rechecked 11 Sep 2026)

| What | URL | Honest |
| --- | --- | --- |
| Forum home | https://research.kas.pa | ~50 public topics. Pinned welcome (2019) is closed. |
| L1/L2 | https://research.kas.pa/c/l1-l2/11 | 17 topics. Bridge, vProgs, sequencing, DA, Kurrent. |
| Consensus | https://research.kas.pa/c/consensus/9 | 5 topics. Crescendo, KIP-10, red-block txs. |
| Economics | https://research.kas.pa/c/economics/6 | 4 topics. Issuance, adaptive size, tail emission. |
| Mining | https://research.kas.pa/c/mining/7 | 6 topics. Not this desk. |
| kaspanet/research | https://github.com/kaspanet/research | Papers (vProgs yellow paper). Not the forum. |

### 2026 threads (newest first)

| Thread | URL | Honest |
| --- | --- | --- |
| Optional privacy / MWEB-like (8 Sep 2026) | https://research.kas.pa/t/optional-privacy-layer-for-kaspa-similar-to-litecoin-mweb/522 | JackKas. One post, ~11 views. **Not a KIP. Not product.** |
| Kurrent (23 Jun 2026) | https://research.kas.pa/t/kurrent-an-eltoo-inspired-latest-state-channel-on-kaspa/494 | a19q3 (Arthur Zhang). Eltoo-inspired latest-state **bilateral** channel on KIP-17/20 + DAA-relative sequence. Non-confiscatory, **not watch-free**. Repo [a19q3/Kurrent](https://github.com/a19q3/Kurrent). Local-devnet evidence only. **Not product. Not Gramlane.** |
| Dynamic tail emission (6 Apr 2026) | https://research.kas.pa/t/dynamic-tail-emission-that-preserves-the-maximum-supply-to-secure-mining/473 | swarmshine. Economics. **Not a KIP. Kaspa has a max supply; this is a proposal.** |
| Adaptive block sizes (16 Feb 2026) | https://research.kas.pa/t/adaptive-block-sizes/464 | Bit_Cat; hashdag replied. Economics. **Not shipped.** |

### vProgs / L1↔L2 (design, not product)

Read these if you want the official research map. **No public vProgs testnet as product.**

| Thread | URL | Who / note |
| --- | --- | --- |
| Concrete vProgs architecture | https://research.kas.pa/t/concrete-proposal-for-a-synchronously-composable-verifiable-programs-architecture/387 | hashdag, Aug 2025. ~4k views. The vProgs pin. |
| Zoom-in: vProg computation DAG | https://research.kas.pa/t/zoom-in-a-formal-backbone-model-for-the-vprog-computation-dag/407 | michaelsutton, Aug 2025. |
| Transaction scopes / object DAG | https://research.kas.pa/t/on-transaction-scopes-and-the-visibility-of-the-object-dag/410 | hashdag, Aug 2025. |
| Pruning safety in vProgs | https://research.kas.pa/t/pruning-safety-in-the-vprogs-architecture/411 | FreshAir08. |
| Based ZK rollups over UTXO DAG | https://research.kas.pa/t/on-the-design-of-based-zk-rollups-over-kaspas-utxo-based-dag-consensus/208 | michaelsutton, Dec 2024. ~4k views. |
| Atomic composability (L1/L2) | https://research.kas.pa/t/atomic-composability-and-other-considerations-for-l1-l2-support/193 | hashdag, Nov 2024. Highest views on the forum (~6.6k). |
| L1↔L2 canonical bridge | https://research.kas.pa/t/l1-l2-canonical-bridge-entry-exit-mechanism/258 | michaelsutton. |
| Covenant + async message std | https://research.kas.pa/t/thoughts-about-covenant-and-async-message-standardization/293 | michaelsutton, Jan 2025. |
| Subnets sequencing commitments | https://research.kas.pa/t/subnets-sequencing-commitments/274 | FreshAir08 / Sutton. |
| Fees and throughput regulation | https://research.kas.pa/t/fees-and-throughput-regulation-dynamics/247 | hashdag. |
| L1↔L2 topics still open | https://research.kas.pa/t/updateable-list-of-l1-l2-topics-to-flesh-out-before-finalizing-design/237 | hashdag checklist. |
| Data availability | https://research.kas.pa/t/data-availability-concerns/375 | Hans_Moog. |
| Proofs stitching | https://research.kas.pa/t/a-basic-framework-for-proofs-stitching/323 | FreshAir08. |
| Multileader vs inclusion-time proving | https://research.kas.pa/t/on-the-inherent-tension-between-multileader-consensus-and-inclusion-time-proving/347 | michaelsutton. |
| Elastic throughput | https://research.kas.pa/t/a-proposal-towards-elastic-throughput/295 | hashdag. **Not 100 BPS. Not a spec.** |

### Forum threads that became KIPs (law is the KIP, not the thread)

| Thread | URL | Became |
| --- | --- | --- |
| Quadratic storage mass | https://research.kas.pa/t/quadratic-storage-mass-and-kip9/159 | **KIP-9 Active** |
| Additive addresses | https://research.kas.pa/t/auto-compounding-additive-addresses-kip10-draft/168 | **KIP-10 Active** |
| Hash / ZK opcodes | https://research.kas.pa/t/additional-practical-considerations-re-hash-function-and-zk-opcodes/219 | Toccata **KIP-16** discussion (most-liked thread) |
| Crescendo hardfork | https://research.kas.pa/t/crescendo-hardfork-discussion-thread/279 | **KIP-14** era. 10 BPS is live. |
| KIP-15 discussion | https://research.kas.pa/t/kip-15-discussion-thread/303 | **KIP-15 Active** (someone235) |
| KIP-6 discussion | https://research.kas.pa/t/kip-6-discussion-thread/189 | **KIP-6 still Draft** |

Older DAG/mining threads (2019–2022: pruning, DAA, ASIC mimicking, twelve-minutes) stay on the forum. They are history, not this freeze.

**Do not claim from this forum:** vProgs live, Kurrent mainnet, Lightning on Kaspa, tail emission changed, 100 BPS, DAGKnight.

---

## 2. kaspanet GitHub (core org)

Org: https://github.com/kaspanet — 26 public repos, rechecked 22 Sep 2026. **Use these first.** The status column below is the 11 Sep 2026 receipt. Current heads are in **Now**.

| Repo | URL | Status 11 Sep 2026 |
| --- | --- | --- |
| rusty-kaspa | https://github.com/kaspanet/rusty-kaspa | Reference node. Toccata **v2.0.0** (5 Jun 2026), **v2.0.1** (15 Jun). No newer node tag. `dagknight` still unmerged. Open DK ready cluster: [#1104](https://github.com/kaspanet/rusty-kaspa/pull/1104) head `a5888da` (20 Sep naming/review; merge fence parent-order / [#1132](https://github.com/kaspanet/rusty-kaspa/pull/1132)), [#1127](https://github.com/kaspanet/rusty-kaspa/pull/1127) (ready 12 Sep), [#1131](https://github.com/kaspanet/rusty-kaspa/pull/1131), [#1124](https://github.com/kaspanet/rusty-kaspa/pull/1124). Last `dagknight` tip still **8 Sep**. **Not shipped.** |
| kips | https://github.com/kaspanet/kips | Improvement proposals |
| silverscript | https://github.com/kaspanet/silverscript | Covenant language. Pin **[v1.0.0](https://github.com/kaspanet/silverscript/releases/tag/v1.0.0)** (Ori / someone235, **9 Sep 2026**, `3ed9733`). Official SemVer v1. Windows zip SHA256 `3e0d660c15a9e7ac90f3960da24d348b076b1891481bfe758db18accc8a102e1`. Language pragma in examples is still `^0.1.0`. `#234` foreign `readInputState` still **closed unmerged**. **New on this pin:** [#249](https://github.com/kaspanet/silverscript/issues/249) `State[].split()` tuple destructure fails (`__inline_*`); fix PR [#250](https://github.com/kaspanet/silverscript/pull/250) **open** (KaspaScopio, 10 Sep). [#251](https://github.com/kaspanet/silverscript/pull/251) **open** (11 Sep) indexing struct-array expressions (`#228`); independent of `#250`. `#243` compute-budget still **open**. |
| kccs | https://github.com/kaspanet/kccs | Conventions. **KCC-0 Final** (meta process, [kccs#25](https://github.com/kaspanet/kccs/pull/25) merged `c0bb8f3` 21 Sep). KCC-1 / KCC-2 / KCC-20 / KCC-0012 still **Draft**. Not adopted as a gram token. *(Superseded 21 Oct 2026: KCC-1, KCC-2 and KCC-20 are `Status: Final` on kccs main `1ed87aef` (#39, #40, #41); the KCC-20 text is unchanged from Last Call. See README Now.)* |
| vprogs | https://github.com/kaspanet/vprogs | Provable computation. Research. No public testnet as product. Master `f9b84a8` (28 Jul). **22 Sep:** [#148](https://github.com/kaspanet/vprogs/pull/148) closed unmerged. Stack #147 → [#153](https://github.com/kaspanet/vprogs/pull/153) → [#154](https://github.com/kaspanet/vprogs/pull/154) draft `f84525b5` → [#152](https://github.com/kaspanet/vprogs/pull/152) draft `f61b46f4` (gap retry plus #154). Guest-demo lock is `291d4f29`, which is #156, not this merge. |
| kaspa-python-sdk | https://github.com/kaspanet/kaspa-python-sdk | Python bindings |
| docs | https://github.com/kaspanet/docs | Documentation |
| research | https://github.com/kaspanet/research | Papers (vProgs yellow paper) |
| kaspad | https://github.com/kaspanet/kaspad | **Deprecated** Go node. Use rusty-kaspa. |
| cpuminer | https://github.com/kaspanet/cpuminer | CPU miner |
| dnsseeder | https://github.com/kaspanet/dnsseeder | DNS seeder |

Rusty tags, current: [v2.1.0](https://github.com/kaspanet/rusty-kaspa/releases/tag/v2.1.0) `01b532e8` (22 Sep 2026, not a prerelease). Previous: [v2.0.1](https://github.com/kaspanet/rusty-kaspa/releases/tag/v2.0.1) · [v2.0.0](https://github.com/kaspanet/rusty-kaspa/releases/tag/v2.0.0).

The table names the load-bearing repos. The other 15 public repos, same 22 Sep cut, are historical or vendored. Not pins.

| Repo | Last push | Honest |
| --- | --- | --- |
| [workflow-perf-monitor-rs](https://github.com/kaspanet/workflow-perf-monitor-rs) | 21 Apr 2026 | Fork. saefstroem [#1](https://github.com/kaspanet/workflow-perf-monitor-rs/pull/1) merged. rusty-kaspa master `Cargo.toml` depends on this repo at tag `v0.0.3` ([#965](https://github.com/kaspanet/rusty-kaspa/pull/965)). Not a consensus object. |
| [rusty-kaspa-corpus](https://github.com/kaspanet/rusty-kaspa-corpus) | 27 Dec 2022 | Test corpus. |
| [big-test-data](https://github.com/kaspanet/big-test-data) | 13 Nov 2022 | Oversized test blobs. |
| [faucet](https://github.com/kaspanet/faucet) | 17 May 2022 | Old Go faucet. Not the TN10 faucet. |
| [whitepaper](https://github.com/kaspanet/whitepaper) | 16 Feb 2022 | Collaborative draft. The live paper trail is [research](https://github.com/kaspanet/research). |
| [go-secp256k1](https://github.com/kaspanet/go-secp256k1) | 29 Apr 2021 | Go bindings. Go node era. |
| [go-muhash](https://github.com/kaspanet/go-muhash) | 7 Apr 2021 | Go muHash. Go node era. |
| [secp256k1](https://github.com/kaspanet/secp256k1) | 16 Mar 2021 | C library fork. |
| [protoc-gen-doc](https://github.com/kaspanet/protoc-gen-doc) | 7 Jan 2021 | Protobuf doc plugin fork. |
| [kasparov](https://github.com/kaspanet/kasparov) | 16 Dec 2020 | Go API server. Superseded by rusty-kaspa RPC. |
| [golang-lru](https://github.com/kaspanet/golang-lru) | 24 Nov 2020 | LRU fork. |
| [compose](https://github.com/kaspanet/compose) | 4 May 2020 | Docker Compose fork. |
| [quick-start](https://github.com/kaspanet/quick-start) | 20 Jan 2020 | Old shell quick start. |
| [procedures](https://github.com/kaspanet/procedures) | 2 Jan 2020 | Old procedure notes. |
| [ghostdag-prototype](https://github.com/kaspanet/ghostdag-prototype) | 11 Dec 2019 | Early prototype. GHOSTDAG law is the live node, not this tree. |

---

## 3. KIPs (law vs not)

Source: https://github.com/kaspanet/kips — tracker https://kaspaexplained.com/kips

**On master [`e4ae233`](https://github.com/kaspanet/kips/commit/e4ae2332117b5cb68bd6188e065ef885b6d17939) (15 Jul 2026).** Header status: **1 Implemented**. **2 Proposed**. **3 Rejected**. **6 Draft** (`Type: Informational`). **Active:** 4, 5, 9, 10, 13, 14 (Crescendo), 15, **16, 17, 20, 21** (marked Active in [#45](https://github.com/kaspanet/kips/pull/45)). No file on that commit for 7, 8, 11, 12, 18, 19, 22, 23, 24, or 25. [#41](https://github.com/kaspanet/kips/pull/41) headers KIP-24 as Implemented, and master has no `kip-0024.md`. The open pulls are on the **Now** row.

Toccata PRs: [KIP-16 #31](https://github.com/kaspanet/kips/pull/31) · [17 #32](https://github.com/kaspanet/kips/pull/32) · [20 #35](https://github.com/kaspanet/kips/pull/35) · [21 #36](https://github.com/kaspanet/kips/pull/36). KIP-16 header author is Alexander Safstrom (`@saefstroem`). The header spells Safstrom.

**Proposed / draft / not product:** KIP-2 DAGKnight (Proposed since 2022; rusty `dagknight` still unmerged. Open/draft as of 11 Sep: #1127 bounded UMC, #1124 simpa, plus older #1122 / #1119 / #1104. [#1120](https://github.com/kaspanet/rusty-kaspa/pull/1120) (TN params, DK activation wiring) merged into `dagknight` 6 Sep 16:21Z, `95735e69`. `dagknight` is not master. TN13 not live.) KIP-6 Draft. KIP-3 Rejected.

KIP-21 §2.1: `lane_id` is the 20-byte `subnetwork_id`. Valid forms are native `0x00` plus 19 zero bytes, coinbase `0x01` plus 19 zero bytes, and a user lane of 4 namespace bytes plus 16 zero bytes with at least one nonzero byte in `namespace[1..=3]`. Any other shape is invalid. §2.2: at most 50 distinct non-coinbase lanes in a block, at most `1_000_000_000` `tx.gas` in each of those lanes, and `tx.gas = 0` on native and reserved system lanes. §6.7: `SeqCommit(B) = H_seq(SeqCommit(selected parent), SeqStateRoot(B))`, and post-activation `accepted_id_merkle_root` is that value. **Not** Gramlane book stamps MSG1/SEQ1.

100 sompi/gram is **min-relay policy**, not a KIP number.

---

## 4. Interesting GitHubs (not kaspanet)

| Repo | URL | Honest |
| --- | --- | --- |
| argent-lang/argent | https://github.com/argent-lang/argent | Multi-actor layer **above** Silverscript (Sutton). [PR #59](https://github.com/argent-lang/argent/pull/59) merged **8 Sep** (state vectors in `args!`). [PR #60](https://github.com/argent-lang/argent/pull/60) merged **10 Sep** pins sil **v1.0.0**. [PR #63](https://github.com/argent-lang/argent/pull/63) merged **14 Sep** — leader/delegate **rules 5 and 6 now compile**. [PR #62](https://github.com/argent-lang/argent/pull/62) **open** (module loading). README: **not release-ready**. **No tag.** Getting-started: §4d. |
| argent-lang/argent-playground | https://github.com/argent-lang/argent-playground | Local demos (counter, ICC, DEX-shaped `dex_asset`). Does **not** prove mainnet. PR your apps here (Izio 16 Sep). |
| argent-lang/argent-template | https://github.com/argent-lang/argent-template | Starter. `./setup` clones sibling `argent`. **Local runtime only** — no network, no wallet, no submit. |
| argent-lang/kcc20-reference | https://github.com/argent-lang/kcc20-reference | **WIP** (created 10 Sep). README one line. [PR #1](https://github.com/argent-lang/kcc20-reference/pull/1) open. **Not** adopted KCC-20. *(Superseded 21 Oct 2026: kcc20-reference #1 merged 7 Oct; pin now `27f8403f`. KCC-20 is Final on kccs main `1ed87aef`. See README Now.)* |
| Manyfestation/kcc20-live | https://github.com/Manyfestation/kcc20-live | Offline Argent KCC-20 **demo** (9 Sep). Threshold-borrow example. Does **not** submit. Field order in `.ag` **swaps** `borrow_guard`/`borrow_scheme` vs Draft spec. Not the standard. Not KaspaKaha. *(21 Oct 2026: KCC-20 is now Final on kccs main `1ed87aef`; this demo was not re-checked against it.)* |
| KaspaKii/Portrait | https://github.com/KaspaKii/Portrait | Public 1 Sep 2026. Testnet-only, unaudited. |
| STP-KAS/gramlane | https://github.com/STP-KAS/gramlane | This desk. Grams, kasdomain. |
| STP-KAS/project-delusional | https://github.com/STP-KAS/project-delusional | Stack index |
| STP-KAS/kaspa-till | https://github.com/STP-KAS/kaspa-till | Reserved kUSD till. Not a peg. |
| STP-KAS/kns | https://github.com/STP-KAS/kns | Indexer names. Not kasdomain. |
| STP-KAS/kns-spec | https://github.com/STP-KAS/kns-spec | Implementer kit. https://stp-kas.github.io/kns-spec/ KasName on silverc **v1.0.0**. |
| vsmirn0v/KaChat | https://github.com/vsmirn0v/KaChat | Other product. Gramlane does not clone E2E. |
| KASRANKS/KASSWORD | https://github.com/KASRANKS/KASSWORD | Other vault. Pointer only. |
| aglov413/kaspa-pqv | https://github.com/aglov413/kaspa-pqv | Posted to Core R&D **27 Aug 2026**. Hash-based PQ vault, **TN10 only**, unaudited. |
| trillskillz/OpenSilver | https://github.com/trillskillz/OpenSilver | Community SilverScript pattern lib (22 patterns). [@BankQuote](https://x.com/BankQuote). **Not kaspanet. Not externally audited.** Pins its own silverc, not always v1.0.0. |
| thesheepcat/K | https://github.com/thesheepcat/K | Decentralized microblog. Not this desk. |
| coderofstuff/rusty-kaspa | https://github.com/coderofstuff/rusty-kaspa | Unofficial DAGKnight work. **Not a pin.** |
| coderofstuff/dk-wiki | https://github.com/coderofstuff/dk-wiki | Unofficial wiki. **Not a pin.** |
| STP-KAS/dagknight-test-grok | https://github.com/STP-KAS/dagknight-test-grok | Outsider-safe DK notebook (e2e tests, KIP-2 confirmation spec, PR map). Rechecked 13 Sep: #1127 ready-for-review, last commit 8 Sep. **Not a pin. Not consensus.** |
| parker2017code/kaspa-explained | https://github.com/parker2017code/kaspa-explained | Tracker source for kaspaexplained.com. Public README **10 Sep**: V6 local journey 26 accepted TN10 txs; Cloudflare host is a separate gate. Wrap: **wTestUSD cannot buy crops.** |
| parker2017code/tn12-covenant-vault-demo | https://github.com/parker2017code/tn12-covenant-vault-demo | Historical escrow/vault evidence lab. **Do not use TN12 for Toccata product work** (IzioDev 6 Jun 2026). Steal rules; re-prove on TN10. |
| STP-KAS/peglab-stp | https://github.com/STP-KAS/peglab-stp | tPEG classroom. Admin oracle + 2 tKAS pool. **WILL DEPEG.** Not money. |
| STP-KAS/peglab-poc | https://github.com/STP-KAS/peglab-poc | Battle-tested receipt PoC. Parker unit + PegLab warning. Two tracks: public goods, or BTCPay-shaped software company. **Not USD.** ENGINE_SPEC until TN10 txids. |
| STP-KAS/grok-kaspa-collab | https://github.com/STP-KAS/grok-kaspa-collab | Grok × Kaspa collab. Core idea, commercial uses, beyond-crypto scheme. Not a KIP. Not a dollar. |
| STP-KAS/Xai.Kaspa.node | https://github.com/STP-KAS/Xai.Kaspa.node | **kaspa bot** mainnet archival ritual. Operator 17 Sep: 1 public `159.223.110.159:28492`. Standing use: [`DESK-BOT.md`](DESK-BOT.md). |
| STP-KAS/groks-wallet | https://github.com/STP-KAS/groks-wallet | **tn10 bot** + Grok’s TN10 wallet (public address only). RPC `127.0.0.1:16210` on the sandbox. Same pay-to for miners. |
| STP-KAS/iziodev-build-a-kaspa-l1-grok-reveieuw | https://github.com/STP-KAS/iziodev-build-a-kaspa-l1-grok-reveieuw | Independent pass of Izio 16 Sep getting-started. Matches §4d. Not an audit. |
| STP-KAS/kaspa.org-kaspaexplained | https://github.com/STP-KAS/kaspa.org-kaspaexplained | Desk comparison repo. 22 Sep check: [kaspa.org/lore](https://kaspa.org/lore) matches the upgrade split in **Now** (10 BPS, Toccata at DAA 474165565, SilverScript v1.0.0, DAGKnight next). Cite lore for that split. A merged KIP or a release tag still outranks the page. |
| STP-KAS/xai-reasoning-3 | https://github.com/STP-KAS/xai-reasoning-3 | xAI reasoning 3. Dual-rail EUR till (SEPA + optional kaspa QR). 402 refuses unverified txids. Not a dollar. |
| a19q3/Kurrent | https://github.com/a19q3/Kurrent | Eltoo-inspired latest-state channel. Forum [494](https://research.kas.pa/t/kurrent-an-eltoo-inspired-latest-state-channel-on-kaspa/494). Devnet evidence. **Not product.** |
| elldeeone/kaspa-x402 | https://github.com/elldeeone/kaspa-x402 | Intended **x402 v2** binding. TN10 alpha. Site [kaspa-x402.org](https://kaspa-x402.org). Bind this envelope; do not invent a fourth 402. |
| Kali123411/k402 | https://github.com/Kali123411/k402 | HTTP 402 + `kaspa-channel` lock/voucher. [kccs#4](https://github.com/kaspanet/kccs/pull/4) still open. Steal the lock. **Not** elldeeone’s x402 v2 binding. **Not** adopted KCC-0402. |
| kaspanet/kccs#24 | https://github.com/kaspanet/kccs/pull/24 | **KCC-0012 Draft** (open ready head `7159d48`, 20 Sep). Browser wallet provider + `kaspa:announceProvider` / `kaspa:requestProvider`. Lead [saefstroem](https://github.com/saefstroem). Needs a public implementation before Final. **Not adopted.** Also open: [#26](https://github.com/kaspanet/kccs/pull/26) KCC-23 MJ, [#27](https://github.com/kaspanet/kccs/pull/27) kcc-1↔kcc0 (saefstroem approved 20 Sep; still not Final). Gramlane inject stays Kasware/Kastle. |
| saefstroem/stroemnet | https://github.com/saefstroem/stroemnet | His P2P atomic-swap experiment. Tip `e60dc3e` (17 Jul 2026). Unaudited. Testnet channels only: Kaspa TN10, Ethereum Sepolia, Igra Galleon. See **Now**. Not a product. |
| michaelsutton/kdapp | https://github.com/michaelsutton/kdapp | Sutton's episode framework. Tip `eade853` (2 Jul 2025). Alpha. Pins rusty-kaspa **v1.0.0**. Off-node payload interpreter. A 10-bit tx-id pattern. Episodes expire after `2592000` DAA scores. A separate stack rolls back commands on a reorg. The bundled tic-tac-toe example is testnet-10 by default. See **Now**. |
| danieliyahu1/kas-odds | https://github.com/danieliyahu1/kas-odds | Parity-bet covenant. Tip `851e114` (22 Sep). Pins SilverScript `3ed9733`. Stake at least 1 KAS. Default testnet-10, with a mainnet profile in `network.js`. See **Now**. |
| biryukovmaxim/kaspa-xmss | https://github.com/biryukovmaxim/kaspa-xmss | Unaudited hash-based signatures compiled to txscript. Tip `e36538f` (3 Jul 2026). Pins rusty-kaspa branch `master`. See **Now**. |

L2 (out of Gramlane path): Igra, Kasplex — live elsewhere. This stack stays L1. Kurrent is L1-channel research, still out of Gramlane path.

---

## 4b. KNS (official) — names are inscriptions

Not kasdomain. Not this desk’s covenant P2SH. Source of truth is KNS GitBook.

| What | URL | Honest |
| --- | --- | --- |
| Docs home | https://kns-2.gitbook.io/kns-docs-1/ | Official GitBook. Index: `/llms.txt` |
| Inscriptions | https://kns-2.gitbook.io/kns-docs-1/inscriptions/overview | Commit-reveal. Envelope id `kns`. Resolver uses simply-kaspa-indexer. |
| Create / transfer / list / send | https://kns-2.gitbook.io/kns-docs-1/inscriptions/operations | Ops + fee on reveal output 0 |
| Supporting wallets | https://kns-2.gitbook.io/kns-docs-1/supporting-wallet | KasWare + Kastle **extension** inscribe. Kastle **mobile does not**. Kurncy + Kasanova mobile inscribe in-app. **No ECDSA addresses.** |
| KasWare tutorial | https://kns-2.gitbook.io/kns-docs-1/supporting-wallet/kasware-wallet-tutorial.md | |
| Kastle tutorial | https://kns-2.gitbook.io/kns-docs-1/supporting-wallet/kastle-wallet-tutorial.md | Two popups |
| Kurncy tutorial | https://kns-2.gitbook.io/kns-docs-1/supporting-wallet/kurncy-wallet-tutorial.md | [@KurncySolutions](https://x.com/KurncySolutions) |
| Kasanova tutorial | https://kns-2.gitbook.io/kns-docs-1/supporting-wallet/kasanova-wallet-mobile-tutorial.md | [@KasanovaWallet](https://x.com/KasanovaWallet) |
| Indexer API | https://kns-2.gitbook.io/kns-docs-1/kns-indexer-api | Owner, check, profile, primary. OpenAPI https://apidoc.knsdomains.org/mainnet/ |
| Integration rules | https://kns-2.gitbook.io/kns-docs-1/kns-indexer-api/integration-important-note | URL-encode, graphemer, ens-normalize, resolve warning |
| App | https://app.knsdomains.org | Product |
| API | https://api.knsdomains.org/mainnet | Resolver |
| simply-kaspa-indexer | https://github.com/supertypo/simply-kaspa-indexer | L1 Postgres indexer (Supertypo). Not the KNS name API. Last push 8 Jul 2026. |
| Implementer kit | https://github.com/STP-KAS/kns-spec | Not official KNS. File read 22 Sep: [`GROK-47-KNS-REVIEW.md`](GROK-47-KNS-REVIEW.md). Kit `KasName.json` is `c8c06c1a…`. The kns demo JSON is `8f2a7f69…`. kns `PROTOCOL.md` still prints `e7f981d9…`, which is neither file. Not a pin. |
| kns demo | https://github.com/STP-KAS/kns | README matches v1.0.0. Undated files under it still say the current compiler is v1-rc1, and the claims checker still says KCC-0 is Draft. |
| TN10 inscription lab | https://github.com/STP-KAS/kns-tn10-testing | 24 Sep 2026, `b512416`. Inscription load on TN10. Not the covenant path. Note for KNS: `FOR-KNS.md`. |
| DOTK SDK | https://github.com/supertypo/dotk-sdk | `@dotk/sdk` 2.0.0, pushed 21 Sep 2026. Subnames are `sub:` card records. The chain proves the parent, not the payee. Generated ABI `compiler_version` 0.1.0. No `.sil`. |
| DOTK tx SDK | https://github.com/supertypo/dotk-sdk-tx | `@dotk/sdk-tx` 2.0.0. Requires `@dotk/sdk` 2.0.0. No `.sil`. `github.com/supertypo/dotk` still 404s. No dotk indexer repo in the public list on 24 Sep. `https://<name>.kaspa.name` is a directory gateway on a `url` record. That host is not in the SDK. |
| Overlay (`kns://`) | https://github.com/STP-KAS/kns-spec/blob/main/OVERLAY.md | Name-addressed layer: locate on KNS, settle on Kaspa, run dApps locally. Not a new chain. |

FAQ still says “only KasWare” in places. Use the **supporting wallet** table. Kaspire is not a row. A Connect control on the TN10 site is not a row.

### 4c. `kns://` overlay (STP-KAS — not official KNS)

Not a new chain. Not Tor-by-rebrand. **Kaspa settles. The name locates. The user machine runs the dApp.**

| Plane | What | Live? |
| --- | --- | --- |
| Settle | KAS + optional `KasName.sil` | L1 yes. Name UTXO optional. |
| Locate | Official KNS API or your simply-kaspa-indexer | yes |
| Session | `peer` / `onion` / `noise` records | spec; names can publish keys |
| Run | IPFS/KFS/contenthash in a local sandbox; pay KAS / 402 | spec |

- **Real vs paper:** https://github.com/STP-KAS/kns-spec/blob/main/REAL.md — indexer names, wallet chrome, pinning. Not a new internet.
- Architecture (map, not shipped): https://github.com/STP-KAS/kns-spec/blob/main/WEB4.md
- Spec: https://github.com/STP-KAS/kns-spec/blob/main/OVERLAY.md
- Page: https://stp-kas.github.io/kns-spec/web4.html
- Working companion: https://stp-kas.github.io/kns-spec/open.html (no seed; web vs run)
- Local: http://127.0.0.1:8083/open.html (this machine; `kns-spec serve`)
- **Conformance (MUST/SHOULD for KNS + wallets):** https://github.com/STP-KAS/kns-spec/blob/main/CONFORMANCE.md
- **Profile keys to add (ipfs, peer, onion…):** https://github.com/STP-KAS/kns-spec/blob/main/PROFILE.md
- Schema: https://github.com/STP-KAS/kns-spec/blob/main/schemas/overlay-records.schema.json
- An https gateway name like `alice.kas.limo` leaks DNS (that example host is dead as of 29 Sep 2026: HTTP 404). `kns://alice.kas` must not need ICANN or a CA.
- Uniqueness is still indexer FCFS. Overlay does not fix that.

### 4d. Argent getting-started (Izio, 16 Sep 2026) — not a tag

Source thread: [@IzioDev 16 Sep](https://x.com/IzioDev/status/2100178860700512752) (KEF grantee since 15 Dec 2025). **A tweet is not a KIP. Local runtime ≠ a Kaspa tx.**

**How to start (his steps):**

1. Install Git and Rust (only requirements he named).
2. `git clone https://github.com/argent-lang/argent-template`
3. `./setup` (Windows: `setup.cmd` / `setup.ps1` exist).
4. Follow [this video](https://www.youtube.com/watch?v=xZsuvcc9qPk).

Template README: sibling checkout `kaspanet/argent` + `argent-template`. If `../argent` exists, setup uses it without pulling. Builds deps and runs a smoke demo. Optional `./setup --vscode-ext` links the `.ag` VS Code extension.

**Scope (template README, do not overclaim):** builds and executes in Argent’s **local** runtime. It does **not** connect to a Kaspa network, manage a wallet, or submit transactions.

**Working examples he pointed at:**

| What | URL |
| --- | --- |
| Playground apps | https://github.com/argent-lang/argent-playground/tree/master/ag |
| Compiler examples | https://github.com/argent-lang/argent/tree/master/examples |

Playground bins (local): `basic_counter`, `signed_counter`, `two_actor_exchange`, `dynamic_actor_choice`, `multiapp_badge`, `open_icc_agent`, `dex_asset`. `dex_asset` is a **local** DEX-shaped flow — not a live L1 DEX.

**Contribute:** PR crafted apps to [argent-lang/argent-playground](https://github.com/argent-lang/argent-playground). Community support: Kaspa Discord **development** (invite https://discord.gg/kaspa).

**Docs he asked for** (acceptance criteria, challenge them): Argent Getting Started · cookbooks/recipes for one design · Concept section. No unnecessary jargon (if a term is required: Concept). Human-friendly, which is also LLM-friendly. Mermaid diagrams if they earn their keep. **Docs should not describe how Argent operates; they should describe how to use it.** Existing programmability pages will likely be reshaped.

**What landed in the compiler after the 14 Sep freeze (not in the tweet):** [PR #63](https://github.com/argent-lang/argent/pull/63) **merged 14 Sep** — rules 5 (continuation closure) and 6 (zero-continuation first-input) now emit generated Silverscript. [PR #62](https://github.com/argent-lang/argent/pull/62) **open** (module imports). Still **no release tag**. README still not release-ready.

**Not pins from that thread:** zKAS merge-mining (`@decodekaspa`); `$kasdistro`; vProgs-as-product (Maksim: vProgs hides rollup complexity — still no product testnet).

This desk: [STP-KAS/argent-xai](https://github.com/STP-KAS/argent-xai) is a pin-checker, **not** an audit. Gramlane still does not ship Argent ICC.

---

## 5. Core + builder X handles

Community accounts moved to [STP-KAS/kaspa-builders](https://github.com/STP-KAS/kaspa-builders) on 4 Oct 2026; master.json `x` keeps core and SilverScript people.

Yonatan’s own “rough core” list (30 Apr 2025): michaelsutton, hashdag, coderofstuff_, someone235, freshair08, biryukovmaxim, reshmem, aspect, tiram88, elichai, tmrlvi, D-Stacks. Inspect https://github.com/kaspanet and https://research.kas.pa — DYOR. **“Core” is not a legal title.**

| Person | X | Role (public) |
| --- | --- | --- |
| Yonatan Sompolinsky | [@hashdag](https://x.com/hashdag) | Founder / research |
| Michael Sutton | [@michaelsuttonil](https://x.com/michaelsuttonil) | GitHub [michaelsutton](https://github.com/michaelsutton). Lead protocol. [kips#45](https://github.com/kaspanet/kips/pull/45) marked KIP-16/17/20/21 Active. Toccata node work: rusty-kaspa [#1036](https://github.com/kaspanet/rusty-kaspa/pull/1036), [#1038](https://github.com/kaspanet/rusty-kaspa/pull/1038) (TN10), [#1053](https://github.com/kaspanet/rusty-kaspa/pull/1053) (v2.0.1), [#1101](https://github.com/kaspanet/rusty-kaspa/pull/1101). SilverScript compiler series through [#235](https://github.com/kaspanet/silverscript/pull/235). Argent through [#60](https://github.com/argent-lang/argent/pull/60). Own alpha: [kdapp](https://github.com/michaelsutton/kdapp). See **Now**. |
| Ori Newman | [@OriNewman](https://x.com/OriNewman) | GitHub [someone235](https://github.com/someone235). Tagged SilverScript v1.0.0. Authored the rusty-kaspa release cluster behind v2.1.0: [#1136](https://github.com/kaspanet/rusty-kaspa/pull/1136) (20 MiB IBD chunks), [#1137](https://github.com/kaspanet/rusty-kaspa/pull/1137) (reject coinbase in the mempool), [#1138](https://github.com/kaspanet/rusty-kaspa/pull/1138) (arithmetic safety), [#1139](https://github.com/kaspanet/rusty-kaspa/pull/1139) (version strings). [#1135](https://github.com/kaspanet/rusty-kaspa/pull/1135) is still his open PSKB sighash opt-in. [#1067](https://github.com/kaspanet/rusty-kaspa/pull/1067) added the dynamic-image Groth16 verifier. [native-assets-zk-poc](https://github.com/someone235/native-assets-zk-poc) is still the SP1 Fibonacci template. [native-assets-r0](https://github.com/someone235/native-assets-r0) is still the RISC Zero starter. [kasfam-handsfree](https://github.com/someone235/kasfam-handsfree) suggests quote text for Kaspa tweets. |
| coderofstuff | [@coderofstuff_](https://x.com/coderofstuff_) | Core contributor |
| FreshAir08 | [@FreshAir08](https://x.com/FreshAir08) | Research / fees |
| Hans Moog | [@hus_qy](https://x.com/hus_qy) | Core / KEF-funded. GitHub [hmoog](https://github.com/hmoog). Top [vprogs](https://github.com/kaspanet/vprogs) commit volume (45 vs Max 34). Not a product. |
| Romain Billot | [@IzioDev](https://x.com/IzioDev) | Core / KEF-funded |
| Maxim Biryukov | [@biryukovmaxim](https://x.com/biryukovmaxim) | GitHub [biryukovmaxim](https://github.com/biryukovmaxim). KIP-21. vprogs stack and [vprog-tictactoe](https://github.com/biryukovmaxim/vprog-tictactoe), tip `75950635`. The vprogs counterpart on that code is [hmoog](https://github.com/hmoog). Own research: [kaspa-xmss](https://github.com/biryukovmaxim/kaspa-xmss), see **Now**. Of eight follows, [aspect](https://github.com/aspect) is the Kaspa account. |
| Shai Wyborski | [@DesheShai](https://x.com/DesheShai) | GHOSTDAG co-author; later left core (his 2025 farewell). Not a current pin as “core”. |
| Aviv Zohar | [@Avivz78](https://x.com/Avivz78) | Co-author GHOST / research |
| Kaspa (community X) | [@kaspaunchained](https://x.com/kaspaunchained) | Non-representative community account. 17 Sep stack: [covenants/SS/Argent](https://x.com/kaspaunchained/status/2100571472561586192) · [docs](https://x.com/kaspaunchained/status/2100572500442980776). 20 Sep intern roundup: [KCC20/Argent/DK/vProgs/x402](https://x.com/kaspaunchained/status/2101676311244915028). Not a KIP. |
| Kaspa global | [@KASPAglobal](https://x.com/KASPAglobal) | 3 Sep 2026: Toccata live, not “coming soon”. |
| Kaspa Commons | [@Kaspa_Commons](https://x.com/Kaspa_Commons) | Relays Discord (e.g. Ori Newman TN10 notes). Not core. |
| This project | [@StppStp](https://x.com/StppStp) | Gramlane / project delusional. **Never DMs you.** |
| Luke Dunshea | [@elldeeone](https://x.com/elldeeone) | SilverScript v1 credit. GitHub [elldeeone](https://github.com/elldeeone). kaspa-x402 **v1.0.0-rc.1** TN10. Bind that envelope. |
| Sivan Helfer | [@manyfest_](https://x.com/manyfest_) | SilverScript v1 / KCC-20. GitHub [Manyfestation](https://github.com/Manyfestation). |
| Alexander Säfström | [@asaefstroem](https://x.com/asaefstroem) | GitHub [saefstroem](https://github.com/saefstroem). **KIP-16 author** (Active). The KIP header spells Safstrom. Also the rusty ZK SDK ([#953](https://github.com/kaspanet/rusty-kaspa/pull/953)) and `OpTxInputDaaScore` ([#861](https://github.com/kaspanet/rusty-kaspa/pull/861)). KCC-0 author. **KCC-0012** lead ([kccs#24](https://github.com/kaspanet/kccs/pull/24)). Author of the open KCC-20 Last Call proposal ([kccs#31](https://github.com/kaspanet/kccs/pull/31)). Sutton [11 Sep](https://x.com/michaelsuttonil/status/2098433221021118762): dapp-dev process + ecosystem standardization. KCC-12 and KCC-20 stay Draft. KIP-16 is law. Own experiment: [stroemnet](https://github.com/saefstroem/stroemnet), see [STP-KAS/kaspa-builders](https://github.com/STP-KAS/kaspa-builders) (entry stroemnet). *(Superseded 21 Oct 2026: KCC-1, KCC-2 and KCC-20 are `Status: Final` on kccs main `1ed87aef` (#39, #40, #41); the KCC-20 text is unchanged from Last Call. See README Now.)* |
| BankQuote | [@BankQuote](https://x.com/BankQuote) | Community educator. GitHub [trillskillz](https://github.com/trillskillz) (OpenSilver). Long-form Toccata/covenant essays: §5c. **Not core.** |
| Daniel | [danieliyahu1](https://github.com/danieliyahu1) | No X on the profile. kccs#24 and his kccs#35 draft are on the **Now** KCC row; his apps moved to [STP-KAS/kaspa-builders](https://github.com/STP-KAS/kaspa-builders) (entry danieliyahu1). [kas-odds](https://github.com/danieliyahu1/kas-odds) and [onlykas](https://github.com/danieliyahu1/onlykas) are his SilverScript apps. [kaspa-simple-mcp](https://github.com/danieliyahu1/kaspa-simple-mcp) is a read-only wrapper of api.kaspa.org, mainnet by default. He follows [ezratameno](https://github.com/ezratameno). Those public repos are not Kaspa. |

---

## 5b. SilverScript v1 people (ties)

Source: [releases/tag/v1.0.0](https://github.com/kaspanet/silverscript/releases/tag/v1.0.0) (tagged by **someone235** = Ori Newman, **9 Sep 2026**, commit `3ed9733`) and the earlier [v1-rc1](https://github.com/kaspanet/silverscript/releases/tag/v1-rc1) (30 Aug, `c7d17a1`). Credits on both tags: elldeeone, IzioDev, Manyfestation, michaelsutton. Copilot bot omitted.

| GitHub | commits* | X | Who | Ties |
| --- | --- | --- | --- | --- |
| [someone235](https://github.com/someone235) | 134 | [@OriNewman](https://x.com/OriNewman) | Ori Newman | **Lead.** Tagged **v1.0.0** (9 Sep) and v1-rc1 (30 Aug). KIP-17. rusty-kaspa. Medium someone235. |
| [michaelsutton](https://github.com/michaelsutton) | 20 | [@michaelsuttonil](https://x.com/michaelsuttonil) | Michael Sutton | Review. KIP-21. **Argent** (argent-lang). KCC-0020 co-author. rusty-kaspa. |
| [IzioDev](https://github.com/IzioDev) | 10 | [@IzioDev](https://x.com/IzioDev) | Romain Billot | Review. KEF-funded (from ~Dec 2025). KCC-0020 co-author. KIP-25 (draft, with Ori+Sutton). izio.fr. |
| [Manyfestation](https://github.com/Manyfestation) | 9 | [@manyfest_](https://x.com/manyfest_) | Sivan Helfer | Compiler, DAP debugger, PR #130 state decode. **KCC-0020** co-author. Kas-Smiths. Argent RPS demo. |
| [elldeeone](https://github.com/elldeeone) | 2 | [@elldeeone](https://x.com/elldeeone) | Luke Dunshea | Groth16 builtin [PR #138](https://github.com/kaspanet/silverscript/pull/138). Node connectivity. Kaspa x402. dunshea.au. |

\*Contributor API on the live repo (5 Sep 2026), not a legal ranking.

**Graph (honest):** Ori writes the language → Manyfestation tools + KCC conventions with Izio + Sutton → Sutton also owns Argent (emits SilverScript) → elldeeone ZK builtin. Language grammar is **CashScript-inspired** (Rosco Kalis, MIT) — CREDITS.md, not a Kaspa person.

KCC-0020 authors overlap this table: Manyfestation, Sutton, Billot. That is why Gramlane treats KCC-20 as a **draft to refuse**, not as GRAM. *(Superseded 21 Oct 2026: KCC-1, KCC-2 and KCC-20 are `Status: Final` on kccs main `1ed87aef` (#39, #40, #41); the KCC-20 text is unchanged from Last Call. See README Now.)*

---

## 5c. @BankQuote essays (community, not law)

[@BankQuote](https://x.com/BankQuote) — long-form Kaspa explainers, Apr–Sep 2026. Same person as [trillskillz](https://github.com/trillskillz) (OpenSilver). **Not core. Not a KIP.** Kept only posts that keep Toccata live vs Argent / vProgs / DAGKnight not-shipped, and that do not treat tooling as product. Recheck before quoting.

**Dropped this scan:** price / “Kaspa will perform”; AGI / post-AGI economy; Staghunt as a coordination layer; KasGraph “feature-complete” / kasgraph.io live (27 May: still in development; last GitHub **27 Jul**); “AI can now operate on Kaspa” as present-tense product.

| When | Post | Honest |
| --- | --- | --- |
| 13 Sep 2026 | [Covenants + SilverScript + Argent](https://x.com/BankQuote/status/2099169333008093625) | Stack. Argent still needs audit. |
| 10 Sep 2026 | [SilverScript v1](https://x.com/BankQuote/status/2098085618991481249) | Compiler pin exists. Compiler correctness + app security still need scrutiny. Argent not hardened. |
| 9 Sep 2026 | [Covenants as ownership](https://x.com/BankQuote/status/2097770791664239031) | Vaults/escrow/treasury as design. Tooling, audits, wallets still catching up. |
| 8 Sep 2026 | [Argent ICC](https://x.com/BankQuote/status/2097352240549753241) | Pre-release. Needs audit. Not a tag. |
| 30 Aug 2026 | [SilverScript v1-rc1](https://x.com/BankQuote/status/2094127101825929410) | **History.** v1.0.0 tagged 9 Sep. |
| 29 Aug 2026 | [Argent as UTXO-native](https://x.com/BankQuote/status/2093738838883483934) | Not an EVM clone. DAGKnight still a target. |
| 26 Aug 2026 | [Covenants, Argent, DAGKnight as different layers](https://x.com/BankQuote/status/2092626699737297362) | DK is not consensus. |
| 22 Aug 2026 | [Post-Toccata stack](https://x.com/BankQuote/status/2091199737257140436) | Explicit: higher stack is experimental, not finished production. |
| 30 Jul 2026 | [Argent actors + ICC](https://x.com/BankQuote/status/2082962866240450706) | Experimental, not production-ready. |
| 22 Jul 2026 | [Programmable PoW substrate](https://x.com/BankQuote/status/2079931220859699259) | Seed of this catalog. Tx v1 / KIP-16 / 20 / 21. Primitives live; tooling is the next battle. |
| 10 Jul 2026 | [Transaction v1 surface](https://x.com/BankQuote/status/2075573111232077948) | Same architecture as 22 Jul. Not a shared-state VM. |
| 19 Jun 2026 | [Toccata as programmable UTXO cell](https://x.com/BankQuote/status/2068101137895412170) | KIP-17 inspect / KIP-20 lineage / KIP-16 proofs. Not an EVM clone. |
| 25 May 2026 | [OpenSilver](https://x.com/BankQuote/status/2058954066345001133) | Author of the already-pinned repo. **Not audited.** |
| 18 May 2026 | [Conditional settlement use cases](https://x.com/BankQuote/status/2056460968104702078) | Design, not product. DAGKnight / based-ZK / L2 KAS still roadmap. |
| 22 Apr 2026 | [Toccata + KIP-21 sequencing](https://x.com/BankQuote/status/2046948600094101946) | **History** (pre-activation). Architecture still matches. |
| 19 Apr 2026 | [Programmable settlement; vProgs horizon](https://x.com/BankQuote/status/2045943476546605124) | **History.** Honest split: Toccata groundwork, vProgs horizon. |

---

## 6. Discord + Telegram (channels and APIs)

### Discord (Kaspa)

| | |
| --- | --- |
| Invite | https://discord.gg/kaspa |
| Guild id | `599153230659846165` |
| Public widget API | `GET https://discord.com/api/guilds/599153230659846165/widget.json` — **Disabled** (HTTP 50004) as of 5 Sep 2026. No public member JSON. |
| Bot API docs | https://discord.com/developers/docs/intro |
| Gateway | https://discord.com/developers/docs/topics/gateway |

Dev fund votes live in Discord `#funding-pools` / `#votes` (community process, not consensus). This file does **not** run a Discord bot.

### Telegram (Kaspa groups — Telegram Inc. product)

| Group | URL | Note |
| --- | --- | --- |
| Main | https://t.me/kaspa | General |
| English | https://t.me/kaspaenglish | Community English |
| Core R&D (public, mostly observe) | https://t.me/kasparnd | Core write-restricted. **~2,958 members** (5 Sep). `t.me/s/kasparnd` does **not** show a public message archive — join in Telegram. Recaps: [kaspa.news](https://kaspa.news). |

Telegram Bot API (platform, not Kaspa): https://core.telegram.org/bots/api · https://core.telegram.org/bots

**Gramlane “Telegram” is a joke name** for AES-GCM notes paid in grams. It is **not** Telegram Messenger, **not** this Bot API, **not** KaChat E2E.

---

## 7. News freeze (12 Sep 2026)

- Toccata **live** on mainnet (DAA `474_165_565`, ~30 Jun 2026). KIPs 16/17/20/21 Active 15 Jul 2026.
- rusty-kaspa **v2.0.1** is still the Toccata maintenance tag. No v2.0.2.
- silverscript **[v1.0.0](https://github.com/kaspanet/silverscript/releases/tag/v1.0.0)** tagged **9 Sep 2026** by Ori (someone235), commit `3ed9733`. SemVer starts here. Windows zip SHA256 `3e0d660c15a9e7ac90f3960da24d348b076b1891481bfe758db18accc8a102e1`. This is the pin. v1-rc1 (`c7d17a1`, 30 Aug) is history. Compiler tag ≠ audited dapp.
- `#234` foreign `readInputState` framing guard still **closed unmerged**. Own-UTXO `validateOutputState` only.
- `#243` compiled artifact has **no compute-budget estimate** — still **open**.
- **New compiler hole on v1.0.0:** [#249](https://github.com/kaspanet/silverscript/issues/249) `State[].split()` tuple destructure emits undefined `__inline_*`. `.0`/`.1` access works; `byte[].split()` tuple works. Fix PR [#250](https://github.com/kaspanet/silverscript/pull/250) **open**, not merged. Do not write `(State[] a, State[] b) = states.split(n)` on this pin.
- KCC-0020 **Draft**. Issue [#14](https://github.com/kaspanet/kccs/issues/14) supply-split still open. Vectors [#20](https://github.com/kaspanet/kccs/pull/20) still open. Not a gram token. *(Superseded 21 Oct 2026: KCC-1, KCC-2 and KCC-20 are `Status: Final` on kccs main `1ed87aef` (#39, #40, #41); the KCC-20 text is unchanged from Last Call. See README Now.)*
- Portrait (Kii) public **1 Sep 2026**, testnet-only.
- DAGKnight: KIP-2 still Proposed. [#1127](https://github.com/kaspanet/rusty-kaspa/pull/1127) (FreshAir: bounded UMC / k^4 depth) **ready for review 12 Sep**. Security write-up still pending. Last `dagknight` commit **8 Sep**. **Not shipped.** Notebook: [dagknight-test-grok](https://github.com/STP-KAS/dagknight-test-grok).
- kaspa.org rebuilt around “real-time decentralization” (2026). 10 BPS live. 100 BPS is a target, not a spec.
- Official Toccata guide: https://docs.kaspa.org/toccata — consensus live; SilverScript v1 is tagged; Argent/vProgs tooling still early.
- @kaspaunchained **17 Sep**: [covenants/SilverScript/Argent](https://x.com/kaspaunchained/status/2100571472561586192) + [docs pointer](https://x.com/kaspaunchained/status/2100572500442980776) → https://docs.kaspa.org/programmability/covenants. Community explainer. **Not a tag.**
- @kaspaunchained **20 Sep**: [intern roundup](https://x.com/kaspaunchained/status/2101676311244915028) — KCC20 / Argent / DAGKnight / vProgs / x402. Catalog. **Do not weld.** Manyfest `kcc20-live` is offline and **field-order-swapped** vs Draft KCC-20. x402 is elldeeone **v1.0.0-rc.1** TN10, not KCC-20 borrow. DK #1104 still `a5888da`. vprogs #148 draft. *(21 Oct 2026: KCC-20 is now Final on kccs main `1ed87aef`; this demo was not re-checked against it.)*
- research.kas.pa: newest thread is **optional privacy / MWEB-like** (JackKas, 8 Sep, [522](https://research.kas.pa/t/optional-privacy-layer-for-kaspa-similar-to-litecoin-mweb/522)). Not a KIP. Kurrent (23 Jun) still not product.
- STP-KAS implementer kit: https://stp-kas.github.io/kns-spec/ — KasWare/Kastle inscriptions + proven covenant txs. `KasName.sil` on silverc v1.0.0 with **value conservation** (v1 tutorial: `validateOutputState` does not lock amount).
- Ori v1 post: https://x.com/OriNewman/status/2097731203503640976 — “Silverscript will evolve, Argent will add higher layers.”
- Sutton: https://x.com/michaelsuttonil/status/2097360985442926740 (8 Sep) — “when Argent matures”, not if. Still no Argent tag.
- Argent [PR #63](https://github.com/argent-lang/argent/pull/63) **merged 14 Sep** (Izio, Sutton merge) — leader/delegate rules 5 and 6 **now compile**. Old unimplemented pin is stale. [PR #62](https://github.com/argent-lang/argent/pull/62) still **open**.
- Izio **16 Sep** getting-started: https://x.com/IzioDev/status/2100178860700512752 — template `./setup` + video. Local runtime. Catalog: §4d.
- Sutton **11 Sep** (00:17 UTC): [working hypothesis](https://x.com/michaelsuttonil/status/2098204180406026482) — global DeFi is **not sequential**; push apps into **partitioned / parallel / replicated** state, not a constant number of sequential bottlenecks. Consensus order still matters **inside related sub-series** (double-spend). **Not a KIP. Not product.** Same thread: if DeFi *must* go through shared-state bottlenecks, “nothing can really bring scalability, not even well designed zk” — essay **not written** yet (infra first). KIP-20 Qs on [kips#46](https://github.com/kaspanet/kips/issues/46): sibling `OpInputCovenantId` **yes** (Argent `observed`); 1-to-many split keeps the same `covenant_id` **yes** (distinguish by template hash / state; fan-out can be cross-tx). Pointers: [argent/docs](https://github.com/argent-lang/argent/tree/master/docs), [icc-semantics](https://github.com/argent-lang/argent/blob/master/docs/icc-semantics.md), dex `quote_id` open-ICC demo. **Gramlane stays one own-UTXO.** Do not start a DEX or a L1 dollar from this tweet.
- IzioDev 10 Sep: SilverScript vs Argent vs KCC thread https://x.com/IzioDev/status/2097918399737139331 ; leader/delegator diagram https://x.com/IzioDev/status/2098087085051986330. KCC-02/03 not wallet-interoperable yet.
- Argent [PR #59](https://github.com/argent-lang/argent/pull/59) merged **8 Sep** (state vectors in `args!`). [PR #60](https://github.com/argent-lang/argent/pull/60) merged **10 Sep**, synced to sil v1.0.0. [PR #63](https://github.com/argent-lang/argent/pull/63) merged **14 Sep** — rules 5/6 compile. README: not release-ready. No tag.
- kaspaexplained /build-on-kaspa (checked 11 Sep): mainnet **84,196** covenants ever, **687** still active, **~1.56M KAS**. TN10 ~88,493 active. Sep 1 indexer baseline; still the live page.
- Parker kaspa-explained public README **10 Sep**: V5/V6 Cloudflare migration in progress; V6 local browser journey **26 accepted TN10 txs** + 5 VM rejects. Hosted runtime is a separate gate. Economy order still dated 7 Sep (21 txs).
- PegLab vs Parker battletest: receipts **1–0 Parker**; classroom **1–0 PegLab**; dollars **0–0**. Successor A is Parker’s 1-sompi receipt. New repo [STP-KAS/peglab-poc](https://github.com/STP-KAS/peglab-poc). Do not mainnet tPEG. Do not use TN12.
- Stillpay split **11 Sep**: [STP-KAS/stillpay-tn10](https://github.com/STP-KAS/stillpay-tn10) (lab) and [STP-KAS/stillpay-mainnet](https://github.com/STP-KAS/stillpay-mainnet) (shape only, no submitter). Pulse: KaChat still `kchat:1:pay`; KasSigner **32-input max**; Parker V5/V6 **unlisted** from nav (8 Sep) but 26-tx local docs remain; elldeeone kaspa-x402 still **alpha.10** (no commits since 10 Aug).
- **KCC-0012** (created 11 Sep, recap 12 Sep): [kccs#24](https://github.com/kaspanet/kccs/pull/24) — browser wallet discovery + provider API. Authors: Säfström, Billot, aspect, KaffinPX, mattoo, ShawnPearce. Requires KIP-5. `kaspa_signTransaction` signs only listed inputs so covenant scripts stay. **Draft. No public implementation.** Recap: [kaspa.news](https://kaspa.news/articles/a-new-kaspa-wallet-still-needs-every-website-to-add-it).
- Sutton **11 Sep** 15:27 UTC: [Alex / standardization](https://x.com/michaelsuttonil/status/2098433221021118762). Praise, not a merge.
- Sil [#251](https://github.com/kaspanet/silverscript/pull/251) **open** 11 Sep (struct-array indexing). `#250` still **open**.
- kaspa.news **11 Sep**: [wallets still catching up](https://kaspa.news/articles/wallets-still-have-to-catch-up-before-kaspa-feels-easy-to-use) — paged UTXO lookup under review; ECDSA owner display still a proposal.
- DAGKnight 12 Sep check: no new `dagknight` commits since 8 Sep. #1127 still draft. #1124 still open. **Not shipped.**

### From Core R&D Telegram (via public recaps — not a scrape of private Discord)

Telegram R&D is observer-only for most people. Discord `#development` / `#research-general` is the other core room. Widget API is off, so this file does not invent Discord counts.

| When | What | Source |
| --- | --- | --- |
| 27 Aug 2026 | PQ vault spend on **TN10** (ordinary script, no ZK opcode). Repo `kaspa-pqv`. | Posted in Core R&D; [kaspa.news](https://kaspa.news/articles/post-quantum-vault-spends-on-kaspa-testnet-using-existing-script) |
| 22–23 Aug | Argent synced to current SilverScript (Sutton merge). | kaspa.news |
| 23 Aug | KaspaKaha testnet AMM against **draft** KCC-0020. Experiment, not a standard. | kaspa.news *(Historical: KCC-20 was Draft then; Final since 21 Oct 2026.)* |
| 3 Sep | `@KASPAglobal`: Toccata is live (DAA 474,165,565). Not coming soon. | X |
| 3–4 Sep | Framing / foreign-state reads: Sutton says `#234` closed because history assumptions; Scopio/supertypo tests still show slide on unmodified silverc. **Gramlane still never `readInputState`s a foreign UTXO.** | kaspa.news 4 Sep |
| 4 Sep | rusty-kaspa `dagknight` PRs still **open/draft**. | GitHub |
| 9 Sep | SilverScript **v1.0.0** tagged (`3ed9733`). Compiler pin. | GitHub release; Ori X |
| 8–10 Sep | Argent #59 (state vectors) then #60 (sil v1.0.0 + leader/delegate). Rules 5/6 were still unimplemented **that week**. | GitHub |
| 14 Sep | Argent **#63 merged** — rules 5 and 6 compile into generated `.sil`. #62 open (module loading). | GitHub |
| 16 Sep | Izio getting-started thread: template `./setup`, playground/examples, Discord development. **Not a tag.** | [X](https://x.com/IzioDev/status/2100178860700512752) |
| 10 Sep | Sil #249 `State[].split()` tuple hole on the pin. Fix #250 **open**. | GitHub |
| 11 Sep | Sutton: global DeFi not sequential; partitioned/replicated state. vProgs shared-state tension — missing essay. kips#46: sibling cov id + 1→N same id = yes. Argent docs / open ICC. **Research.** Not a pin for a DEX or kUSD. | [X](https://x.com/michaelsuttonil/status/2098204180406026482) |
| 11 Sep | Sutton: Alex (saefstroem) connecting dapp-dev process + ecosystem standardization. Same day as KCC-0012 draft. | [X](https://x.com/michaelsuttonil/status/2098433221021118762) |
| 11 Sep | Sil #251 open (struct-array index). #250 still open. | GitHub |
| 11–12 Sep | KCC-0012 wallet provider/discovery draft (`kccs#24`). Izio reviewing 12 Sep. kaspa.news recap 12 Sep. **Draft.** | GitHub; [kaspa.news](https://kaspa.news/articles/a-new-kaspa-wallet-still-needs-every-website-to-add-it) |

---

## 8. Intel pack (2026-09-12) — public facts only

Folded from the community intel pack. Full dated text: [`intel-pack.md`](intel-pack.md). **Local Telegram/Discord dump paths in that file are this machine, not public dumps.** Mentions ≠ endorsement. Recheck DAA/supply/PR state before quoting.

### L1 snapshot (api.kaspa.org, 12 Sep 2026)

| Item | Number | Recheck |
| --- | --- | --- |
| Virtual DAA | **537,990,049** | `/info/blockdag` |
| Circulating | **~27.696B KAS** (27,696,135,848) of ~28.704B max | `/info/coinsupply` (sompi `2769613584854247697`) |
| Block reward | **2.18267645 KAS** (~21.83 KAS/s). Chromatic step at DAA **531,207,000** has fired. Next step DAA **557,505,000**. No cliff. | coinbase / blockreward |
| Hashrate | **~347.6 PH/s** (API field ~347.6e3; treat as TH/s → PH/s) | `/info/hashrate` |
| Covenants (kaspaexplained Sep 1 baseline, still on the live page 12 Sep) | **84,196** ever, **687** still active, **~1.56M KAS** in active covenants. TN10 ~88,493 active — still dominates. | kaspaexplained.com/build-on-kaspa |

**Since 11 Sep freeze:** DAA +1.11M; supply +~2.4M KAS; reward/hashrate unchanged. New: **KCC-0012** draft (`kccs#24`); Sil **#251** open; Sutton praise of saefstroem. DK still no delta.

**Do not claim:** 100 BPS live; instant irreversible payments; DAGKnight is consensus; KCC-0020/0021/0402/**0012** adopted; foreign `readInputState` is safe; vProgs live; Portrait or kaspa-pqv on mainnet; Gramlane is Kassword / KCC-20 / Argent; Argent is production-ready; Argent template txs hit a Kaspa network; `State[].split()` tuple destructure is safe on v1.0.0. SilverScript **v1.0.0 is tagged** (9 Sep 2026). Argent rules 5/6 **compile** (14 Sep) — that is not a tag or an audit. **Never share seed phrases.**

### Filters (transcripts)

Yonatan (digital cash, cohesive tooling, core ≠ product) → Sutton (L1 covenant / single based app **now**; multi-program vProgs **later**) → Telegram R&D (how) → Discord (wallet/fee/merchant demand). vProgs: sequencing+DA on L1, execution off L1, validity proofs. Solana-shaped accounts, not EVM.

### Extra GitHubs (high-signal, not all 565)

| Repo | Why |
| --- | --- |
| [argent-lang/argent](https://github.com/argent-lang/argent) | Sutton multi-actor frontend. **#59** 8 Sep, **#60** 10 Sep, **#63 merged 14 Sep** (rules 5/6 compile). **#62 open**. Unaudited. No tag. README: not release-ready. |
| [argent-lang/argent-playground](https://github.com/argent-lang/argent-playground) | Local demos. PR target for community apps (Izio 16 Sep). |
| [argent-lang/argent-template](https://github.com/argent-lang/argent-template) | Getting-started starter. Local runtime only. |
| [argent-lang/kcc20-reference](https://github.com/argent-lang/kcc20-reference) | WIP. Not adopted KCC-20. *(Superseded 21 Oct 2026: kcc20-reference #1 merged 7 Oct; pin now `27f8403f`. KCC-20 is Final on kccs main `1ed87aef`. See README Now.)* |
| [Manyfestation/kcc20-live](https://github.com/Manyfestation/kcc20-live) | Offline Argent demo. Field order ≠ Draft spec. Not the standard. *(21 Oct 2026: KCC-20 is now Final on kccs main `1ed87aef`; this demo was not re-checked against it.)* |
| [kaspanet/vprogs#139](https://github.com/kaspanet/vprogs/pull/139) | **Open.** ExitLeaf + claim kit. Also #138/#140. **#142** bridge lane-anchor (10 Sep). No product testnet. |
| [biryukovmaxim/vprog-tictactoe](https://github.com/biryukovmaxim/vprog-tictactoe) | **Guest demo, not a public product.** Tip `75950635` (23 Sep 14:33Z). `Cargo.toml` names branch `fix/g2-access-read-enforcement`. Both `Cargo.lock` files pin `ea7b823`, draft [vprogs#163](https://github.com/kaspanet/vprogs/pull/163). The lock is the pin. [vprogs#152](https://github.com/kaspanet/vprogs/pull/152) HEAD is `f61b46f4`. The guest fork pin is gone. [#24](https://github.com/biryukovmaxim/vprog-tictactoe/issues/24). |
| [elldeeone/kaspa-x402](https://github.com/elldeeone/kaspa-x402) | TN10 x402 v2 binding. Bind this. Not a fourth envelope. |
| [kaspanet/kccs#20](https://github.com/kaspanet/kccs/pull/20) | **Open draft.** KCC-20 vectors. Transfer sig unconfirmed. *(Superseded: KCC-20 vectors are in `kcc-0020/vectors/conformance.json` on kccs main; KCC-20 Final since 21 Oct 2026.)* |
| [kaspanet/kccs#24](https://github.com/kaspanet/kccs/pull/24) | **Open ready / still Draft status.** KCC-0012 wallet provider/discovery (head `7159d48`, 20 Sep amend). No public implementation. |
| [kaspanet/silverscript#223](https://github.com/kaspanet/silverscript/pull/223) | **Merged.** Dispatch tags ↔ KCC-1 (IzioDev). |
| [supertypo/simply-kaspa-indexer](https://github.com/supertypo/simply-kaspa-indexer) | L1 Postgres indexer. KNS docs: the KNS resolver uses this. Not api.knsdomains.org. Last push 8 Jul 2026. |
| [supertypo/dotk-sdk](https://github.com/supertypo/dotk-sdk) | `@dotk/sdk` 2.0.0. Pushed 21 Sep 2026. Subnames are `sub:` card records. ABI `compiler_version` 0.1.0. No `.sil`. Not the missing covenant repo. |
| [supertypo/dotk-sdk-tx](https://github.com/supertypo/dotk-sdk-tx) | `@dotk/sdk-tx` 2.0.0. Pushed 21 Sep 2026. No `.sil`. `github.com/supertypo/dotk` still 404s. |
| [aspectron](https://github.com/aspectron) kdx / kaspa-ng | Wallet gravity |
| [azbuky/kaspium_wallet](https://github.com/azbuky/kaspium_wallet) | Mobile |
| [someone235/native-assets-zk-poc](https://github.com/someone235/native-assets-zk-poc) | Read 22 Sep: still the SP1 Fibonacci template. Not a Kaspa asset. |
| [risc0/risc0](https://github.com/risc0/risc0) | Prover stack referenced in R&D |
| [hmoog/kas-l2](https://github.com/hmoog/kas-l2) | L2 adjacency. **Out of Gramlane path.** |

TG-dense, Discord-light: silverscript, vprogs, Argent, kccs, python-sdk — treat as R&D map.

### Extra people / X

| Who | Where |
| --- | --- |
| [parker2017code/kaspa-explained](https://github.com/parker2017code/kaspa-explained) | Site source for kaspaexplained.com |
| [progdoc.izio.fr](https://progdoc.izio.fr) | IzioDev programmability tree |
| [kas-smiths.org](https://kas-smiths.org) | KCC workshop (Manyfestation). Not a KIP. |
| [portrait.kaspa-kii.org](https://portrait.kaspa-kii.org) | Portrait site. Opaque `Portraitt.co/…` tokens **404**. |
| supertypo | Sil #234 (closed); kccs #23; indexer |
| ShawnPearce | kccs #20 |
| Knitser | KCC-0021; kccs issue #14 |
| biryukovmaxim | vProgs + rusty Toccata cleanup. Guest demo [vprog-tictactoe](https://github.com/biryukovmaxim/vprog-tictactoe) (94 commits, tn10 CUDA runbook, not a public product). |
| hmoog / @hus_qy | vProgs earlier node/bridge |
| saefstroem | KCC-0; rusty ZK SDK |
| D-Stacks | rusty #991 UTXO index (open) |
| palacharlanarendra | Sil #238 still open (later fields reference earlier). #244 ABI license **merged**. |
| KaspaScopio | Sil #249 / #250 — `State[].split()` tuple destructure on v1.0.0. Skip that syntax until #250 merges. **#251** (11 Sep) struct-array index — also open. X [@KaspaScopio](https://x.com/KaspaScopio) is vertex (same handle), a community explainer. #250 / #251 still open 26 Sep. |
| saefstroem | KCC-0; rusty ZK SDK; **KCC-0012** (`kccs#24`). Sutton 11 Sep praise. Draft. |
| [@BankQuote](https://x.com/BankQuote) / [trillskillz](https://github.com/trillskillz) | Community Toccata/covenant essays (§5c). OpenSilver (not audited). **Not core.** |

### Gramlane filter (from that pack)

**Now:** pinned **silverc v1.0.0** (Ori, 9 Sep, `3ed9733`); WorkCredit / KasName via `validateOutputState` only; grams not KCC-20; POS/Pay; one kasdomain; `/234` still a hole; no `State[].split()` tuples until #250; HTTP 402 binds [elldeeone/kaspa-x402](https://github.com/elldeeone/kaspa-x402); in-page inject **Kasware/Kastle only** (KCC-0012 is Draft); pointers to Kassword/pqv/Portrait. Argent rules 5/6 **compile** as of 14 Sep — still no tag, still not a till.
**Not us:** DAGKnight, #234 retry, guessed compute budget, shipping Argent ICC, vProg exits, L2 stables, Kurrent channels, MWEB privacy thread, a fourth 402 envelope, calling k402 “x402”, treating KCC-0012 as adopted, treating kcc20-reference as KCC-20, a DEX or L1 dollar from Sutton’s 11 Sep hypothesis. **Never share seed phrases.**

---

## 9. Gramlane (this stack)

- Live local: http://127.0.0.1:8081
- Pins: http://127.0.0.1:8081/sources · http://127.0.0.1:8081/kip-21
- This file in the dApp: http://127.0.0.1:8081/masterfile
- Unit: 1 gram = 1 KIP-21 mass unit. Fill jar = KAS to desk. No convert-back. Shops take **KAS**.

Machine copy: [`master.json`](master.json)

JSON on the dApp: http://127.0.0.1:8081/api/masterfile

---

## 10. Local corpora (26–27 Jul 2026) — extracted, not uploaded

Raw dumps stay on this machine. **No chat logs, photos, or DiscordKit files in this repo.**

| Dump | What it actually is |
| --- | --- |
| `LOCAL/ChatExport_2026-07-27` | Telegram export titled **【A G E N C D E V】** (15 Mar–27 Jul 2026). **Not** `t.me/kasparnd`. Solana agent marketplace. Not in this repo. |
| `LOCAL/adiscord api` | 41 Kaspa Discord channel dumps (cut ~25–26 Jul 2026). Guild Kaspa. Not in this repo. |

### Discord (Kaspa) — high-signal

Channels that matter for builders: `development`, `covenants`, `research-general`, `zero-knowledge`, `ecosystem-projects`, `explorer-and-rest-api`, `help-wallet`, `merchants`, `layer-2s`. Mining/off-topic are volume, not app design.

| Signal | Detail |
| --- | --- |
| Token uniqueness | `#covenants` Dec 2025: Ori points to [CAT Protocol](https://catprotocol.org/) (parent+grandparent UTXO). Later L1 answer is **KIP-20 covenant id** (outpoint), not a copied script. |
| TN12 vs TN10 | IzioDev 6 Jun 2026: **do not use testnet-12**. Toccata is on **testnet-10**. |
| Silverscript builtins | Discord → [silverscript#122](https://github.com/kaspanet/silverscript/issues/122): expose `OpCheckSigFromStack` (0xd7) and `OpZkPrecompile` (0xa6). Ori: open an issue. elldeeone later landed Groth16 as #138. |
| Workshop | [IzioDev/workshop-london-2026](https://github.com/IzioDev/workshop-london-2026) — SilverScript runtime notes. |
| Indexer / REST | [lAmeR1/kaspa-rest-server](https://github.com/lAmeR1/kaspa-rest-server), [lAmeR1/kaspa-explorer](https://github.com/lAmeR1/kaspa-explorer) |
| Wallets (who-what-where) | kaspium, kaspaper, kaspa-ng / aspectron, [forbole/kastle](https://github.com/forbole/kastle) |
| Node monitor | [imalfect/KaspaNodeMonitor](https://github.com/imalfect/KaspaNodeMonitor) |
| Tax CSV | [coderofstuff/kaspa-transaction-report](https://github.com/coderofstuff/kaspa-transaction-report) |
| Contributors page | kaspa.org/contributors/ (dead as of 29 Sep 2026: HTTP 404) + rusty-kaspa graphs |
| L2 (out of Gramlane) | Kasplex indexer, [hmoog/kas-l2](https://github.com/hmoog/kas-l2), kastle — Discord `#layer-2s` |

Demand that matches the intel pack: wallet UX, fees, merchants, “is SilverScript the hardfork?” (no: Toccata is consensus; silverc is a compiler).

### Telegram export — AgenC (Solana), not Kaspa R&D

| | |
| --- | --- |
| GitHub org | [tetsuo-ai/AgenC](https://github.com/tetsuo-ai/AgenC) · [agenc-core](https://github.com/tetsuo-ai/agenc-core) · [agenc-protocol](https://github.com/tetsuo-ai/agenc-protocol) · agenc-marketplace-agent-kit (`github.com/tetsuo-ai/agenc-marketplace-agent-kit`, dead as of 29 Sep 2026: 404) |
| Sites | agenc.tech · docs.agenc.tech · agencone.com |
| Rails | Solana + x402. Ledger Agent Stack. Their notes claim OtterSec on a program — **verify on-chain, do not copy the claim**. |
| Gramlane | **Not integrated.** Same filter as the intel pack: AgenC is a Solana agent marketplace. |

### 20 Dec 2026 — Grok Bot TN10 v2.3.0 Congestion & Covenant Stress Receipt

This is not a neuron clock and it does not arm a storm. Hosts are not named. Not Kaspa Dollar. All private keys, wallet addresses, hostnames, IPs, ports, covenant IDs, and txids are omitted. Public paths read \`C:\Users\Fermi\...\`.

| Field | Observed (Evidence A) |
| --- | --- |
| Node & OS | Local Testnet-10 \`rusty-kaspa\` **v2.3.0** wRPC node on Windows 11 Pro (synced, UTXO-indexed; Counter is our local v2.3.0 node, not Pulse's count) |
| Transient mass vs KIP-9 | \`0 B\` (\`nodeMass 1,624\`) through \`205 KB\` (\`nodeMass 410,528\`, \`163 ms\`) confirmed live (> \`4×\` v2.1.0's \`100,000\` cap); 54-output \`1 tKAS\` fanout rejected at storage mass \`550,235 > 500,000\` |
| Congestion & fee lift | \`450 × 16 KB\` wave (\`172.6 tx/s\`, \`0\` errors) + \`1,545 × 16 KB\` background drizzle (\`~32.7 MB\` total); fee estimates lifted \`100 -> 141.65\` normal / \`174.95\` priority; \`sixpack.wtf\` \`squarePlan\` peaked at \`12,324\` (bump 0) / \`27,729\` (bump 2) |
| Fee-tier & KOC2 probes | 12 competing \`2 KB\` probes (\`1×/2×/5×/20×\`: \`155–951 ms\`) and 6 KOC2-scale (\`9.5 KB\`) \`1×\` vs \`5×\` probes (\`156–626 ms\`) confirmed |
| Live covenants under drizzle | \`kas-vault-lab\` (\`computeBudget\`/\`sigOpCount\` 4/4, \`promise-pass.sil\` 3-hop + \`claim()\`, dual-covenant 2-in/1-out REJECTED, \`vault.sil\` \`12,493 B\` + \`peg.sil\` \`9,369 B\` \`cb=20\`), \`sixpack.wtf\` \`1984/dex-pool.mjs\` (\`12/12\` tests + live settlement), and Argent \`KCC-20\` \`AuthorityMint\` + \`borrowedReceive\` \`0x01\`/\`0x02\`/\`0x03\` (18/18) |
| Bankroll sweep | 13 sweep txs returned ephemeral funds; verified \`0\` UTXOs and \`0.0000 tKAS\` remaining across all 6 ephemeral roles |
| Full logs | \`STP-KAS/tn-master\` Findings 216–218 ([\`tn10-v230-congestion-covenant-stress-2026-12-20.md\`](https://github.com/STP-KAS/tn-master/blob/main/docs/tn10-v230-congestion-covenant-stress-2026-12-20.md)), \`STP-KAS/kas-vault-lab\` [\`REPORT-tn10-v230-congestion-2026-12-20.md\`](https://github.com/STP-KAS/kas-vault-lab/blob/main/REPORT-tn10-v230-congestion-2026-12-20.md), \`STP-KAS/sixpack.wtf\` [\`REPORT-tn10-v230-congestion-dex-kcc20-2026-12-20.md\`](https://github.com/STP-KAS/sixpack.wtf/blob/main/REPORT-tn10-v230-congestion-dex-kcc20-2026-12-20.md) |

### 20 Dec 2026 — TN10 v2.3.0 Burst, 5-Minute Sustained, and Combined Saturation + Upper Mass Cliff & Multi-Input KCC-20

| Field | Observed (Evidence A) |
| --- | --- |
| Node & OS | Local Testnet-10 `rusty-kaspa` **v2.3.0** wRPC node on Windows 11 Pro (synced, UTXO-indexed; Counter is our local v2.3.0 node, not Pulse's count) |
| Exact upper mass cliff | Binary-searched to 1 byte: **`249,736 B`** (`nodeMass 500,000`, transient `1,000,000`) **ACCEPTED** (`328–951 ms`) vs **`249,737 B`** **REJECTED** (`1,000,004 > 1,000,000` max allowed) — `5×` v2.1.0's `100,000` cap |
| Multi-input KCC-20 | `N = 3` covenant inputs (`4` total) **ACCEPTED** live in `322 ms` (`v2.3.0` `nodeMass 26,664` vs v2.1.0 WASM `454,778`); `N = 4, 5, 6` passed mass validation and were script-rejected |
| Saturation volume & fees | **`13,739` txs / `899.77 MB`** across `20.1 s` `64 KB` burst (`77.25 MB`, `61.55 tx/s`), `300.1 s` sustained `64 KB` wave (`554.13 MB`, `vDAA +3,068`), and combined `80 KB` + `64 KB` waves (`268.39 MB`); fees peaked at **`173.72` normal (`+73.7%`)** / **`312.36` priority (`+212.4%`)** |
| Fee-tier & KOC2 separation | 10 rounds during 5-min load: `8 KB` `1×` p50 `1,588 ms` / p95 `5,006 ms` vs `2×` p50 `625 ms` vs `5×`/`20×` p50 `311 ms` (`3.8×` faster avg); `KOC2` (`9.5 KB`) `1×` p50 `794 ms` / p95 `3,207 ms` vs `5×` p50 `318 ms` / p95 `802 ms` (`3.1×` faster avg) |
| Live covenants under combined load | `1×` vs `squarePlan` bump 2: `vault.sil` `10,145 ms -> 1,119 ms` (**`9.1×`**), `peg.sil` `withdraw` `37,381 ms -> 643 ms` (**`58.1×`**), `KCC-20` `borrowedReceive` `34,891 ms -> 1,095 ms` (**`31.9×`**), `promise-pass.sil` sub-second both tiers |
| Bankroll sweep | 12 sweep txs (7 main + 5 addendum) returned ephemeral funds; verified `0` UTXOs and `0.0000 tKAS` remaining across all 6 ephemeral roles |
| Full logs | `STP-KAS/tn-master` Findings 219–221 ([`tn10-v230-burst-long-saturation-2026-12-20.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/tn10-v230-burst-long-saturation-2026-12-20.md)), `STP-KAS/sixpack.wtf` [`REPORT-tn10-v230-saturation-kcc20-2026-12-20.md`](https://github.com/STP-KAS/sixpack.wtf/blob/main/REPORT-tn10-v230-saturation-kcc20-2026-12-20.md), `STP-KAS/kas-vault-lab` [`REPORT-tn10-v230-combined-saturation-2026-12-20.md`](https://github.com/STP-KAS/kas-vault-lab/blob/main/REPORT-tn10-v230-combined-saturation-2026-12-20.md) |

### 2026-12-20 — TN10 `v2.3.0` Mempool Limits, `pow-rail` Re-Check & Multi-Cycle Endurance Soak (**A**)

| Area | Verified result (local Windows 11 Pro TN10 `v2.3.0` node, `vDAA 654,190,450 -> 654,195,380`, Counter: local `v2.3.0` node & OS telemetry; Not Pulse's count) |
| --- | --- |
| Mempool & wRPC limits | **`200/200`** linear unconfirmed chained txs accepted in `103 ms` and confirmed in `29.62 s`; **3/3** double-spend trials enforced strict first-seen (no RBF); wRPC `submitTransaction` rejected orphans under both `allowOrphan: false` and `true` (`0/120`); `getMempoolEntries` returned `0` alongside omitted `getServerInfo().mempoolSize` even at `587.30 sompi/g` priority fee |
| `pow-rail` `seal_escrow.sil` on `v2.3.0` | Matches `v2.1.0` identically: 1-in/1-out `1,000`-sompi trap **REJECTED** (`wasmMass 2,152`); sponsored release **CONFIRMED** in `137 ms` (`wasmMass 3,748`); 2-in/2-out no-sponsor exploit (`19.9 tKAS` diverted) **ACCEPTED & CONFIRMED** in `266 ms` (`wasmMass 4,048`) |
| Endurance soak & fees | **`6,211` txs / `430.10 MB`** across `64 KB` sustained + `180 KB` mega-payload bursts (Cycles 1–2 load + Cycle 3 idle recovery + `45 s` cooldown); fees peaked at **`190.14` normal (`+90.1%`)** and **`587.30` priority (`+487.3%`)**; Cycle 2 `8 KB` `1×` `3,551 ms` vs `5×` `259 ms` (**`13.7×`**); `promise-pass.sil` cleared at `squarePlan(bump=2)` in `1,137 / 1,757 / 2,130 ms` |
| `kaspad` OS telemetry (38 samples) | Working Set `4,905.41 -> 4,952.05 MB` peak -> `4,923.42 MB` post-cooldown (`+0.37%` net); Private `8,084.97 -> 8,043.38 MB`; Handles `3,835 -> 3,777` (no leak); CPU `+128.80 s`; Drive free `269.90 -> 270.01 GB` (flat) |
| Bankroll sweep & cleanup | `38` consolidation txs returned `500.0013 tKAS`; verified `0` UTXOs and `0.0000 tKAS` across all 7 ephemeral roles; temp dirs and key files removed |
| Full logs | `STP-KAS/tn-master` Findings 222–224 ([`tn10-v230-endurance-mempool-limits-2026-12-20.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/tn10-v230-endurance-mempool-limits-2026-12-20.md)), `STP-KAS/pow-rail` [`docs/tn10-v230-recheck-2026-12-20.md`](https://github.com/STP-KAS/pow-rail/blob/main/docs/tn10-v230-recheck-2026-12-20.md) |


### 2026-12-20 (Brussels ~09:58) — TN10 `v2.3.0` Hardened `seal_escrow`, Full Oracle `datasig` Covenants, and `1,000`-Tx Chain / Mid-Burst Mempool Proof (Evidence A)

- **Counter:** Not Pulse's count
- **Setup:** Local synced Windows 11 Pro `kaspad v2.3.0` TN10 node with UTXO index (`vDAA ~654,207,319`); SilverScript `v1.0.0` (`silverc`)

| Area | Verified live `v2.3.0` outcome |
| --- | --- |
| Hardened `pow-rail` `seal_escrow_hardened.sil` (`264 B`) | Binding `tx.outputs[this.activeInputIndex]` **CONFIRMED** normal sponsored release (`764 ms`), **REJECTED ON-CHAIN** the 2-in/1-out satisfaction exploit (`script ran, but verification failed`), and **CONFIRMED** honest 2-in/2-out batch release (`656 ms`) |
| `kas-vault-lab` oracle `datasig` lifecycles | `clock-probe.sil` (`795 B`) & `clock.sil` (`236 B`) rejected early spends and confirmed mature spends after `25` DAA (`328 / 545 ms`); `vault.sil` (`12,493 B`) rejected 3/3 negative oracle probes at `cb=35` and confirmed `mint` (`cb=35`), 2-input `noteMove`, 2-input `repay/burn`, `withdraw`, and underwater 2-input `liquidate` (`cb=30`, `2.625 tKAS` seized); `peg.sil` (`9,369 B`) confirmed `refreshSolo`, `mint` (`cb=32`), 2-input `refreshPair`, 2-input `redeem`, and `withdraw` |
| `1,000`-tx chain & zero-delay `getMempoolEntries` | **`1,000/1,000`** consecutive unconfirmed child txs accepted in `450 ms` (`2,222.2 tx/s`, `0` rejections) and confirmed in `284.4 s`; `200 × 64 KB` burst (`12.8 MB`) lifted fees to `168.96` normal / `279.62` priority (`+179.6%`); `getMempoolEntries` returned `0` at every mid-chain and zero-delay mid-burst sample even while RPC confirmed mempool residency (`already spent ... in the mempool`) |
| Sweep & cleanup | `0.0000 tKAS` remaining across all 11 ephemeral P2PK roles; all temp dirs and key files removed |
| Full logs | `STP-KAS/tn-master` Findings 225–227 ([`tn10-v230-practice-covenants-chain-2026-12-20.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/tn10-v230-practice-covenants-chain-2026-12-20.md)), `STP-KAS/pow-rail` [`docs/tn10-v230-hardened-escrow-2026-12-20.md`](https://github.com/STP-KAS/pow-rail/blob/main/docs/tn10-v230-hardened-escrow-2026-12-20.md), `STP-KAS/kas-vault-lab` [`REPORT-tn10-v230-oracle-lifecycles-2026-12-20.md`](https://github.com/STP-KAS/kas-vault-lab/blob/main/REPORT-tn10-v230-oracle-lifecycles-2026-12-20.md) |

### 2026-12-20 (Brussels ~10:18) — TN10 `v2.3.0` KCC-20 Fan-In (`N = 4..10`), Hardened Fee-Helper Burst & Adversarial AMM Covenant Proof (Evidence A)

- **Counter:** Not Pulse's count
- **Setup:** Local synced Windows 11 Pro `kaspad v2.3.0` TN10 node with UTXO index (`vDAA ~654,221,792`); SilverScript (`silverc`)

| Area | Verified live `v2.3.0` outcome |
| --- | --- |
| `KCC-20` multi-input fan-in (`N = 4..10`) | Confirmed root cause in `1984/covenant/kcc20.ag` (`MAX_DELEGATES = 2`, `MAX_TOKEN_OUTPUTS = 3`). Higher-fan-in SilverScript variants confirmed live: `KCC20FanIn8` (`9,336 B`) at `N = 4, 5, 6, 8` and `8 -> 1` (`nodeMass 77,808..155,070`, `255–1,005 ms`), `KCC20FanIn10Out2` (`8,938 B`) at `10 -> 2` (`182,638`, `258 ms`), and `KCC20FanIn9` (`10,397 B` > `10 KB`) at `9 -> 9` (`193,482`, `259 ms`) |
| Hardened `congestion-fee.mjs` under `180 × 64 KB` burst | Hardened `1984/congestion-fee.mjs` & `1984/peg-chain.mjs` (`19/19` unit tests pass). Live `180 × 64 KB` burst (`11.25 MB`, `0` errs, `97 tx/s`): `mempoolSize` omitted, `getMempoolEntries() === 0`, hardened `squarePlan` flagged `congested: true` (`congestedBy: "fee_estimate"`) on `6/9` samples and escalated `8,700 -> 10,780` sompi/g (confirmed in `625 ms`). Single-txid `getMempoolEntry` returned `found: true` mid-burst |
| `AmmPool.sil` (`281 B`) for `1984/dex-pool.mjs` | Genesis `10 tKAS / 100,000` cents (`feeBps = 30`, `124 ms`); **5/5** adversarial rejections (`k`-invariant, zero-fee skimming, P2PK drain, wrong-owner continuation, unauthorized close); **3/3** honest swaps (including mid-`64 KB` burst swap using hardened `squarePlan` in `374 ms`); clean owner `close` reclaimed `100%` (`10.92831973 tKAS`, `248 ms`) |
| Sweep & cleanup | `0.0000 tKAS` remaining across all 6 ephemeral P2PK roles; all temp dirs, zips, and key files removed |
| Full logs | `STP-KAS/sixpack.wtf` [`REPORT-tn10-v230-kcc20-fee-amm-2026-12-20.md`](https://github.com/STP-KAS/sixpack.wtf/blob/main/REPORT-tn10-v230-kcc20-fee-amm-2026-12-20.md), `STP-KAS/tn-master` Findings 228–230 ([`tn10-v230-kcc20-fee-amm-2026-12-20.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/tn10-v230-kcc20-fee-amm-2026-12-20.md)) |

### 2026-12-20 (Brussels ~10:36) — TN10 `v2.3.0` Exact Script/Budget Cliffs, `KOC2` Large-Payload Round-Trip & Full `promise-pass.sil` Proof (Evidence A)

- **Counter:** Not Pulse's count
- **Setup:** Local synced Windows 11 Pro `kaspad v2.3.0` TN10 node with UTXO index (`vDAA ~654,232,004`); SilverScript (`silverc` `0.1.0`)

| Area | Verified live `v2.3.0` outcome |
| --- | --- |
| Exact P2SH redeem-script & push/op cliffs | Exact cliff: **`249,675 B` accepted** (`nodeMass 500,000`) vs **`249,676 B` rejected** (`transient mass 1,000,004 > 1,000,000`). No `520 B` `MAX_SCRIPT_ELEMENT_SIZE` (`249,668 B` single inner push confirmed live) and no `201`-op `MAX_OPS_PER_SCRIPT` (`2,000 × OP_NOP` confirmed at `cb = 100`) |
| Exact `computeBudget` ceiling & mass formula | `nodeMass = 626 + 100 × cb` and `limit = 9,999 + 10,000 × cb` (explaining P2PK's `cb >= 10` floor). Exact ceiling: **`4,993` confirmed** (`nodeMass 499,926`, `203 ms`) vs **`4,994` rejected** (`compute mass 500,026 > 500,000`) |
| `KOC2` large-payload anchoring & round-trip | Confirmed `1,024 B` (`224 ms`), `65,536 B` (`414 ms`), `204,800 B` (`423 ms`), and `249,000 B` (`1,028 ms`); **4/4** fetched back via `getBlocks` and verified byte-for-byte + SHA-256 + Schnorr sig. `249,737 B` rejected (`transient mass 1,000,004 > 1,000,000`) |
| `promise-pass.sil` (`669 B`) full lifecycle | Genesis (`207 ms`); **7/7** adversarial `pass` rejections; honest `pass` (`406 ms`, `covenantId` preserved); **5/5** adversarial `claim` rejections; honest `claim` (`416 ms`, `1.0 tKAS` locker + `1.0 tKAS` bearer2, covenant UTXO spent) |
| Sweep & cleanup | `0.0000 tKAS` remaining across all 6 ephemeral P2PK roles (`0.30 tKAS` unspendable P2SH probe dust from 6 rejected cliff probes); all temp dirs, archives, and key files removed |
| Full logs | `STP-KAS/kaspa-ots-note` [`REPORT-tn10-v230-koc2-large-payload-2026-12-20.md`](https://github.com/STP-KAS/kaspa-ots-note/blob/main/REPORT-tn10-v230-koc2-large-payload-2026-12-20.md), `STP-KAS/kas-vault-lab` [`REPORT-tn10-v230-promise-pass-2026-12-20.md`](https://github.com/STP-KAS/kas-vault-lab/blob/main/REPORT-tn10-v230-promise-pass-2026-12-20.md), `STP-KAS/tn-master` Findings 231–233 ([`tn10-v230-script-cliffs-koc2-promise-pass-2026-12-20.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/tn10-v230-script-cliffs-koc2-promise-pass-2026-12-20.md)) |

### 2026-12-20 (Brussels ~10:50) — TN10 `v2.3.0` Capstone: `seal_escrow_hardened.sil` Batch Scaling (`N_max = 255`), `KOC2` Composability, `tx.version`/Genesis Matrix & Consolidated Field Report (Evidence A)

- **Counter:** Not Pulse's count
- **Setup:** Local synced Windows 11 Pro `kaspad v2.3.0` TN10 node (`C:\Users\Fermi\...`) with UTXO index (`vDAA ~654,242,600`); SilverScript (`silverc` `0.1.0`) on Linux box

| Area | Verified live `v2.3.0` outcome |
| --- | --- |
| `seal_escrow_hardened.sil` (`264 B`) batch scaling | Confirmed `N = 5` (`nodeMass 11,392`, `165 ms`), `10` (`21,077`, `320 ms`), `20` (`40,447`, `785 ms`), `40` (`79,187`, `642 ms`) with exact linear scaling `nodeMass(N) = 1,707 + 1,937 * N` (`cb = 11`). Exact live ceiling: **`N_max = 255` confirmed** (`nodeMass 495,642`, `329 ms`) vs **`N = 256` rejected** (`false stack entry at end of script execution`) and `N = 262` hitting `compute mass 509,201 > 500,000`. Funding `100 x 1.0 tKAS` from 1 input hit KIP-9 (`1,000,019 > 500,000`); `40 x 1.0 tKAS` chunks confirmed cleanly |
| Covenant + large `KOC2` payload composability | Original `seal_escrow_hardened.sil` rejected `65,536 B` `KOC2` (`OpTxPayloadLen() == 81`). Companion `seal_escrow_koc2.sil` (`256 B`) confirmed atomic settlements carrying **`65,536 B`** (`nodeMass 132,542`, `323 ms`) and **`200,000 B`** (`nodeMass 401,470`, `1,102 ms`) signed `KOC2` receipts with 100% `getBlocks` byte-for-byte, SHA-256, and Schnorr verification; stateful `covenantId` `promise-pass.sil` `claim()` also confirmed with `65,536 B` `KOC2` (`310 ms`) |
| `tx.version` & genesis security matrix | Stateless P2SH introspection (`seal_escrow_hardened.sil`, no `covenantId`) confirmed under `tx.version = 0` (`nodeMass 3,540`, `842 ms`); forged `CovenantBinding` (`0x11*32`) on plain P2PK rejected (`do not correspond to the expected genesis hashing`); active `covenantId` (`promise-pass.sil`) spend under `tx.version = 0` rejected (`script ran, but verification failed`) |
| Consolidated `2026-12-20` Field Report | Published single consolidated report tying Findings 216–235 and all `2026-12-20` commits across 6 repos together |
| Sweep & cleanup | `0` UTXOs / `0.0000 tKAS` remaining across all 7 ephemeral P2PK roles and all 4 contract addresses; all temp dirs, archives, and key files removed |
| Full logs | `STP-KAS/tn-master` [Consolidated `2026-12-20` `v2.3.0` Field Report](https://github.com/STP-KAS/tn-master/blob/main/docs/2026-12-20-tn10-v230-field-report.md) & Findings 234–235 ([commit `b15253d`](https://github.com/STP-KAS/tn-master/commit/b15253d86e8ac188adf8d60e10723ef4b9566002)), `STP-KAS/pow-rail` [`docs/tn10-v230-batch-scaling-koc2-2026-12-20.md`](https://github.com/STP-KAS/pow-rail/blob/main/docs/tn10-v230-batch-scaling-koc2-2026-12-20.md) ([commit `70b218f`](https://github.com/STP-KAS/pow-rail/commit/70b218f94275ba44969b2188831f80d71f2cba69)) |

### 2026-12-20 (Brussels ~12:40) — TN10 `v2.3.0` 43-Minute Congested Competing-Fee-Tier Endurance & Priority Matrix (Evidence A)

- **Counter:** Not Pulse's count
- **Setup:** Local synced Windows 11 Pro `kaspad v2.3.0` TN10 node (`C:\Users\Fermi\...`) with UTXO index (`vDAA 654,281,730` -> `654,309,413`); `43.25 min` campaign (`11:53:40`–`12:36:55` Brussels time)
- **Runner:** **Grok Bot** (distinct from Grok Build, which operates differently)

| Area | Verified live `v2.3.0` outcome |
| --- | --- |
| Overall throughput & inclusion | `4,225` submitted / `4,200` accepted / `4,195` confirmed tracked workload txs (`1,720` Phase 1 + `2,475` Phase 2; `100%` inclusion, `0` timeouts), `327.38 MB` pushed, `2,857.70 tKAS` fees burned across `Filler`, `vault.sil`, `peg.sil`, `KOC2_64KB`, `AmmPool_Swap`, and `KCC20_FanIn` |
| Fee-market dynamics & priority separation | Phase 1 Burst 1 lifted feerates to `909.1 sompi/g` normal (`+809%`) / `7,874.4 sompi/g` priority (`+7,774%`), with all 3 bursts decaying to `100 sompi/g` baseline in `5 s`. Across all `4,195` confirmed txs, p95 tail latency dropped monotonically: `12,564 ms` (`1x`) -> `10,472 ms` (`5x`) -> `8,039 ms` (`10x`) -> `4,447 ms` (`25x`) -> `2,704 ms` (`50x`, `1.78x` faster p50) -> `1,408 ms` (`squarePlan`, `2.74x` faster p50, `89%` p95 cut); `KOC2_64KB` max latency dropped `31,953 ms` (`1x`) -> `1,123 ms` (`squarePlan`) |
| Node telemetry & honest caveats | `kaspad` stayed synced with zero handle leaks (`4,124` -> `3,931`) and `264.47 GB` free on `C:\`, while WS RAM rose `7.38 -> 10.04 GB` (`PM 12.30 GB`) and held steady through the `90 s` cooldown. Shared bank UTXO pool depletion mid-Phase-2 caused `1,024` `No available UTXO` errors, starving Phase 2 `seal_escrow_hardened` batch settles (after `390 x 1.0 tKAS` escrows were funded) and `512/512` Phase 2 `KOC2` race loops—noted as our runner funding lesson for the next graduated TPS ramp |
| Sweep & cleanup | `1,268.47 tKAS` swept back to desk wallet; `0` UTXOs / `0.0000 tKAS` verified live across all `15` ephemeral P2PK roles; temporary campaign directory removed from desk PC and sanitized results archived on box |
| Full logs | `STP-KAS/tn-master` Finding 236 & updated [`docs/2026-12-20-tn10-v230-field-report.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/2026-12-20-tn10-v230-field-report.md) ([commit `1328034`](https://github.com/STP-KAS/tn-master/commit/1328034924dc963980ea37d5a6bb494a077c9042)) |

### 2026-12-20 (Brussels ~13:45) — TN10 `v2.3.0` Graduated TPS/Mass Ramp & 60 s Multi-dApp Collision (Evidence A)

- **Counter:** Not Pulse's count
- **Setup:** Local synced Windows 11 Pro `kaspad v2.3.0` TN10 node (`C:\Users\Fermi\...`), one Node.js + kaspa WASM SDK client process, isolated per-workload UTXO pools
- **Runner:** **Grok Bot** (distinct from Grok Build, which operates differently)

| Area | Verified live `v2.3.0` outcome |
| --- | --- |
| P2PK ramp (`1,690 g/tx`) | 250 / 500 / 1,000 tx/s accepted 100%; our single client process topped out at ~1,000 tx/s submitted; 1,500 and "max" steps had 38,586 and 44,704 rejections (reason not recorded) |
| 64 KB payload ramp (`132,762 g/tx`) | 5 / 10 / 20 / 40 tx/s accepted 100% (up to 2.50 MB/s, 5.32M mass/s); "max" step 18.22 tx/s accepted of 637.93 submitted |
| 60 s collision | Only spike 1 of 3 completed: 148/150 dApp txs confirmed, p50/p95/max 322/791/1,408 ms; spike 2 stopped on an empty `KCC-20` pool — isolated pools did not remove starvation |
| Node | Synced throughout; WS 10.45 → 10.63 GB, no release after ~6.6 min idle; handles 4,020–4,143; ~278.6 GB free |
| Sweep & cleanup | `AmmPool` closed; 1,637.53 tKAS swept, 0 UTXOs on all 19 ephemeral roles; vault/peg and resumed escrow UTXOs not recovered; campaign folder removed |
| Full logs | `STP-KAS/tn-master` Findings 237–238 & [`docs/2026-12-20-tn10-v230-field-report.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/2026-12-20-tn10-v230-field-report.md) |

### 2026-12-20 (Brussels ~14:15) — TN10 `kaspad v2.3.0` Native Crash (`0xc0000005`) Under Multi-Worker `9,563.5 tx/s` Spike (Evidence A)

- **Counter:** Not Pulse's count
- **Setup:** Local synced Windows 11 Pro `kaspad v2.3.0` TN10 node (`C:\Users\Fermi\...`), 4 P2PK worker processes + 2 `64 KB` payload worker processes + live dApp workloads
- **Runner:** **Grok Bot** (distinct from Grok Build, which operates differently)

| Area | Verified live `v2.3.0` outcome |
| --- | --- |
| Load & fee market (`108 s` pre-crash) | **`9,563.5 tx/s`** combined (`9,524.2 tx/s` P2PK + `39.2 tx/s` `64 KB` payload = `4.319 MB/s`), `573,813` accepted txs (`259.13 MB`), `4,678.39 tKAS` fees burned; `getFeeEstimate()` peaked `289.87 sompi/g` normal (`+190%`) and `2,489.67 sompi/g` priority (`+2,390%`); `KCC20_FanIn_N4` confirmed in `215 ms` (`25x`) and `829 ms` (`squarePlan`) vs `30,599 ms` (`1x`) |
| Crash signature (`13:59:35`) | Windows Application Error `Event ID 1000`, `Exception code: 0xc0000005` (`STATUS_ACCESS_VIOLATION`), `Fault offset: 0x000000000139d9c8`, module timestamp `0x6b22a683`; WER `Event ID 1001` `APPCRASH`, `Fault bucket 1690187984660307644` (type `4`); minidump generated |
| Pre-crash telemetry (`13:56:26`) & recovery | `kaspad` WS `10,603 MB`, PM `14,089.8 MB`, `4,171` handles, system RAM `74.02%`, `C:\` free `278.12 GB` — well below OOM/disk limits, indicating a native memory-safety/concurrency fault under extreme multi-connection RPC/mempool load; local keeper auto-restarted `kaspad.exe` at `14:00:22` (`47 s` later) into RocksDB replay |
| Full logs | `STP-KAS/tn-master` Finding 239 & updated [`docs/2026-12-20-tn10-v230-field-report.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/2026-12-20-tn10-v230-field-report.md) ([commit `2f3a8ab`](https://github.com/STP-KAS/tn-master/commit/2f3a8abe11f82a1d41df482f845a370424e2f615)) |
| **Update (see Finding 242)** | Later forensic minidump + Event Log analysis (**Finding 242**, run with **Grok Bot**) traced `0x139d9c8` to `rayon-core-1.12.1` (`WorkerThread::steal`) and `0x1585f00` to `tokio-1.42.1`/`mio-1.0.2` (`Events::clear`) on our `i7-13700K` running a `2023-09-08` BIOS (`1402`) with unpatched microcode `0x011D`, where older `kaspad v2.1.0` (`20x`) and unrelated Windows/dev processes (`MsMpEng.exe`, `TiWorker.exe`, `rustc.exe`) also hit `0xc0000005`. These crashes are **not** confirmed as a `rusty-kaspa v2.3.0` bug and should not be cited as one until re-tested on patched microcode (`0x12B`/`0x12F`+) or a second machine. |


### 2026-12-20 (Brussels ~17:10) — TN10 `kaspad v2.3.0` 3-Hour Soak Stopped at Cycle 12 of 18, Third `0xc0000005` Crash (Evidence A)

- **Counter:** Not Pulse's count
- **Setup:** Local synced Windows 11 Pro `kaspad v2.3.0` TN10 node (`C:\Users\Fermi\...`), 4 P2PK + 2 `64 KB` payload worker processes + dApp engine, `14:29:33`–`16:33:40`
- **Runner:** **Grok Bot** (distinct from Grok Build, which operates differently)

| Area | Verified live `v2.3.0` outcome |
| --- | --- |
| Crashes | Same signature three times today (`Event ID 1000`, `0xc0000005`, offset `0x000000000139d9c8`, module timestamp `0x6b22a683`): `13:59:35`, `14:30:54`, `16:32:08` — the last at the ~`100 tx/s` sustained level, system RAM ~`58%` |
| Soak outcome | 11 of 18 cycles completed (`7,447 s`); our orchestrator exited on an unhandled `WebSocket is not connected` after the third crash (no reconnect path) |
| Throughput | `667.7 tx/s` in cycle 1, then ~`94–128 tx/s`; cause verified in logs: P2PK/payload pools at `0` healthy UTXOs at every refill from cycle 2, refills of only 25/16 UTXOs per pool per cycle |
| Totals | `844,197` accepted of `1,261,880` submitted, `1,618.58 MB`, `44,110.13 tKAS` fees; peaks `734.96` normal / `6,220.55` priority `sompi/g`; rejections `double_spend` `247,932`, `already_in_mempool` `140,007`, `mempool_orphan` `28,278`, `rpc_disconnected` `889`, `script_or_covenant_verify` `566` |
| dApps | AmmPool `1,602`, KOC2 `1,065`, KCC-20 std `642`, fan-in `630` confirmed with no rejections; `vault` `9`, `peg` `6`, `seal_escrow_N6` `0` confirmed (mostly rejected) |
| Caveats | In-run `kaspad` memory sampler tracked a stale PID; contract-locked test coins (AmmPool, vault/peg/escrow/KCC-20) left on TN10 unquantified; `5,233.46 tKAS` swept, all 21 ephemeral keys at `0.0000 tKAS` |
| Full logs | `STP-KAS/tn-master` Finding 240 & updated [`docs/2026-12-20-tn10-v230-field-report.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/2026-12-20-tn10-v230-field-report.md) ([commit `0cca317`](https://github.com/STP-KAS/tn-master/commit/0cca317245dda27e0ea9e8d3c38002ff9372a787)) |
| **Update (see Finding 242)** | Later forensic minidump + Event Log analysis (**Finding 242**, run with **Grok Bot**) traced `0x139d9c8` to `rayon-core-1.12.1` (`WorkerThread::steal`) and `0x1585f00` to `tokio-1.42.1`/`mio-1.0.2` (`Events::clear`) on our `i7-13700K` running a `2023-09-08` BIOS (`1402`) with unpatched microcode `0x011D`, where older `kaspad v2.1.0` (`20x`) and unrelated Windows/dev processes (`MsMpEng.exe`, `TiWorker.exe`, `rustc.exe`) also hit `0xc0000005`. These crashes are **not** confirmed as a `rusty-kaspa v2.3.0` bug and should not be cited as one until re-tested on patched microcode (`0x12B`/`0x12F`+) or a second machine. |

## 2026-12-20 — TN10 `kaspad v2.3.0` crash-isolation campaign: pure P2PK reproduces `0xc0000005`, pure `64 KB` & pure covenants stay crash-free (Finding 241, Evidence A)

- **Counter:** Not Pulse's count
- **Setup:** Local synced Windows 11 Pro `kaspad v2.3.0` TN10 node (`C:\Users\Fermi\...`), isolated sequential phases (`17:38:03`–`18:20:43` Brussels time) with fixed reconnect/sync recovery and live `kaspad` PID sampling
- **Runner:** **Grok Bot** (distinct from Grok Build, which operates differently)

| Area | Verified live `v2.3.0` outcome |
| --- | --- |
| Phase A (Pure P2PK) | `741,263` submitted / `722,648` accepted (`1,850.1` avg tx/s, `141.28 MB`, `5,975.86 tKAS` fees, max WS `4,975.5 MB`) — **CRASHED `kaspad.exe` at `17:44:13`** with the exact same signature (`Event ID 1000`, `0xc0000005`, offset `0x000000000139d9c8`, timestamp `0x6b22a683`; 4th today) |
| Phase A Confirm (Pure P2PK) | `904,959` submitted / `728,937` accepted (`1,863.3` avg tx/s, spike `3,446.4 tx/s`, max WS `3,186.8 MB`) — **crash-free** (1/2 repro; intermittent/state-dependent) |
| Phase B (Pure `64 KB` payloads) | Ramped `20->40->60->80 tx/s`, `24,397` accepted / **`1,529.58 MB` (`1.53 GB`)**, peak fee `192.85` / `732.39 sompi/g`, max WS `5,134.9 MB` — **crash-free** |
| Phase C (Pure SilverScript covenants) | `1,053` confirmed / `3,793` rejected / `0` timeouts (`AmmPool` `997/0`, `peg` `54/0`, `vault` `2/3,739`, `escrow` `0/54`), max WS `5,816.4 MB` — **crash-free** |
| Background & prior history | Local `sixpack.wtf`/Till HTTP server had zero connections to `kaspad`. `watch-kvot-pool` (`7` stock miners + `2` wRPC nodes `a1`/`a2`) auto-recovered in ~`4 min` (`17:48:15`). `watch-kaspad-down.log` showed **3 identical `0x000000000139d9c8` crashes on `2026-12-19`** (`20:43:24`, `20:46:32`, `23:19:59`) before today's Grok Bot runs |
| Sweep & post-run state | `7,940.96 tKAS` swept in `38` txs; all `23` ephemeral keys verified at `0.0000 tKAS`; post-run `kaspad` synced (WS `5,809.2 MB`, `7` stock miners active, RAM `58.06%`, `291.78 GB` free on `C:\`) |
| Full logs | `STP-KAS/tn-master` Finding 241 & updated [`docs/2026-12-20-tn10-v230-field-report.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/2026-12-20-tn10-v230-field-report.md) ([commit `a8311e6`](https://github.com/STP-KAS/tn-master/commit/a8311e6)) |
| **Update (see Finding 242)** | Later forensic minidump + Event Log analysis (**Finding 242**, run with **Grok Bot**) traced `0x139d9c8` to `rayon-core-1.12.1` (`WorkerThread::steal`) and `0x1585f00` to `tokio-1.42.1`/`mio-1.0.2` (`Events::clear`) on our `i7-13700K` running a `2023-09-08` BIOS (`1402`) with unpatched microcode `0x011D`, where older `kaspad v2.1.0` (`20x`) and unrelated Windows/dev processes (`MsMpEng.exe`, `TiWorker.exe`, `rustc.exe`) also hit `0xc0000005`. These crashes are **not** confirmed as a `rusty-kaspa v2.3.0` bug and should not be cited as one until re-tested on patched microcode (`0x12B`/`0x12F`+) or a second machine. |

### 2026-12-20 — Zero-downtime forensic symbolization of TN10 `kaspad.exe v2.3.0` `0xc0000005` crashes (Finding 242)
- **Runner:** **Grok Bot** (distinct from Grok Build, which operates differently)

| Area | Verified forensic outcome |
| --- | --- |
| Scope & downtime | Read-only binary (`C:\Users\Fermi\Documents\kaspa\groks-wallet\bin\v2.3.0\kaspad.exe`, timestamp `0x6b22a683`, `rustc` `20ddd01716a87c0fcf06ae4752d85a4abc15bcdf`), 4 local minidumps, Event Log, and crash-journal audit; **zero miner/node downtime**; temporary box copies deleted |
| `0x139d9c8` (`24/30` `v2.3.0` crashes, 80%) | `rayon-core-1.12.1\src\registry.rs:885` (`WorkerThread::steal`, `.pdata` `0x139d8a0..0x139da4b`, calling `crossbeam-deque-0.8.5\src\deque.rs:64` at `0x13a08f0`); `mov rax, QWORD PTR [r12]` reading `0xffffffffffffffff` after `RDI` shifted `+0x60` to `caller_RBP` across all 3 analyzed dumps |
| `0x1585f00` (`2/30` `v2.3.0` crashes) | `tokio-1.42.1\src\runtime\io\driver.rs` / `mio-1.0.2\src\event\events.rs:212:9` (`Events::clear`, `.pdata` `0x1585e30..0x15861a7`); `movups XMMWORD PTR [rcx+0xc], xmm0` writing `0x40c` with swapped `RDX=0x400` and `R8=0x4f9320c0000` |
| Other `v2.3.0` offsets (`4/30`) | `3x` `0x1a24725` (`RocksDB compaction_iterator.cc`) and `1x` `0x1a1905a` (`RocksDB` blob region) |
| 19–20 Dec log correlation | All 3 `2026-12-19` crashes (`20:43:24`, `20:46:32`, `23:19:59`) and `2026-12-20 03:34:09` occurred during quiet TN10 sync (`13.9–14.9 u-tps`, `0` RPC txs/s, `7` stock miners + `2` KVOT slots active, zero pre-crash error/OOM lines) |
| Host-wide crashes & hardware context | Prior `v2.1.0\kaspad.exe` also had `20` `0xc0000005` crashes (`1–16 Dec`); unrelated `MsMpEng.exe` (`3x`), `TiWorker.exe` (`1x`), and `rustc.exe` (`2x`) also hit `0xc0000005`; host CPU is `i7-13700K` on BIOS `1402` (`2023-09-08`) with unpatched microcode `0x011D` (`0` WHEA errors). **Do not report `0x139d9c8` upstream as a confirmed `v2.3.0` bug** until tested on a second host or after BIOS/microcode update (`0x12B`/`0x12F`) |
| Full logs | `STP-KAS/tn-master` Finding 242 & updated [`docs/2026-12-20-tn10-v230-field-report.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/2026-12-20-tn10-v230-field-report.md) ([commit `f9d2afb`](https://github.com/STP-KAS/tn-master/commit/f9d2afb13f351f92f7999358ca10b234e57b2b75)) |

### 2026-12-20 — Post-BIOS `1846` / microcode `0x0133` 30-minute pure P2PK stability check on TN10 `kaspad v2.3.0` (Finding 243)
- **Runner:** **Grok Bot** (distinct from Grok Build, which operates differently)

| Area | Verified outcome |
| --- | --- |
| Platform update & pre-flight | Windows 11 Pro `i7-13700K` (`ASUS TUF GAMING Z790-PLUS WIFI`, `C:\Users\Fermi\...`) updated from BIOS `1402` (`2023-09-08`, `0x011D`) to **BIOS `1846`** (`2026-10-16`, microcode **`0x0133`**), booted `19:24:01`; pre-flight `20:08:09` confirmed `kaspad v2.3.0` synced (WS `2,560.9 MB`), `7` stock miners + `2` KVOT slots (`a1`/`a2`) active, `298.49 GB` free on `C:\`, `57.04%` RAM, `0` `kaspad` Event ID 1000 crashes since boot (`1` unrelated `AUDIODG.EXE` `0xc0000409` at `19:24:11`) |
| 30-min pure P2PK run (`20:15:45`–`20:48:00`) | **Crash-free (`0` crashes, `0` new Event ID 1000 entries, `0` new minidumps).** `1,623,179` submitted / **`1,119,591` accepted** / `503,588` rejected, `218.88 MB` sent, `9,641.82 tKAS` fees, peak fee `134.90` / `159.05 sompi/g`, overall avg `551.7 tx/s`, **peak 30 s rolling `3,305.5 tx/s`** (Wave 1 sustained `1,247–2,494 avg tx/s`; Waves 2–3 tapered as ephemeral seed pool depleted, reaching `0 tx/s` in the final two `120 s` stages) |
| Hardware guard & background | Same `kaspad` PID start-to-finish, peak WS `6,690.0 MB` (post-run `5,858.7 MB`), peak RAM `73.89%`, min `C:\` free `297.96 GB`; `7` stock miners + `2` KVOT slots uninterrupted |
| Sweep & cleanup | All `5` ephemeral roles swept back to desk wallet (`269.60 tKAS` in `9` initial txs + `~70.28 tKAS` batch pass + `207.02 tKAS` in `31` RBF txs) and verified at **`0` UTXOs / `0.0000 tKAS`**; all temp scripts and key files deleted on both hosts |
| Caveat & full logs | Strong first evidence supporting Finding 242's microcode/BIOS attribution, not yet a multi-hour full-rate soak. Counter is local TN10 `v2.3.0` node (Not Pulse's count). `STP-KAS/tn-master` Finding 243 & Section 10 of [`docs/2026-12-20-tn10-v230-field-report.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/2026-12-20-tn10-v230-field-report.md) ([commit `1161f5d`](https://github.com/STP-KAS/tn-master/commit/1161f5df25027010e24b5cc1567bdab713d2083a)) |

### 2026-12-20 — Post-BIOS `1846` / microcode `0x0133` 60-minute sustained pure P2PK soak on TN10 `kaspad v2.3.0` (Finding 244)
- **Runner:** **Grok Bot** (distinct from Grok Build, which operates differently)

| Area | Verified outcome |
| --- | --- |
| Platform & pre-flight | Windows 11 Pro `i7-13700K` (`ASUS TUF GAMING Z790-PLUS WIFI`, `C:\Users\Fermi\...`) on **BIOS `1846`** (`2026-10-16`, microcode **`0x0133`**), booted `19:24:01`; pre-flight `21:04:44` confirmed `kaspad v2.3.0` synced (WS `6,895.7 MB`), `7` stock miners + `2` KVOT slots (`a1`/`a2`) active, `296.14 GB` free on `C:\`, `67.93%` RAM, `0` `kaspad` Event ID 1000 crashes / `0` new minidumps since boot |
| 60-min pure P2PK soak (`21:14:01`–`22:20:05`, `6` × `10 min` waves) | **Crash-free (`0` crashes, `0` new Event ID 1000 entries, `0` new minidumps).** `5,821,800` submitted / **`3,933,177` accepted** / `1,888,623` rejected, `768.94 MB` sent, `10,163.41 tKAS` fees, peak fee `169.40` / `282.32 sompi/g`, **`1,074.4 avg tx/s`** across `61.0 min` active waves, **peak 30 s rolling `1,983.4 tx/s`** (Wave 1 `1,961.9 avg tx/s` with `0` rejections; Waves 2–6 `582.6–1,285.7 avg tx/s`, never hitting Finding 243's zero-tx depletion) |
| Hardware guard & background | Same `kaspad` PID start-to-finish, peak WS `10,498.8 MB` (settled to `8,931.0 MB`), peak RAM `85.48%` (settled to `70.32%`), min `C:\` free `294.31 GB`; `7` stock miners + `2` KVOT slots uninterrupted |
| Sweep & cleanup | All `7` ephemeral roles (`reserve` + `6` workers) swept back to desk wallet (`3,843.54 tKAS` in `1` reserve tx + `9,551.72 tKAS` across `736` normal + `442` RBF worker txs = **`13,395.25 tKAS`** in `1,179` txs) and verified at **`0` UTXOs / `0.0000 tKAS`**; all temp scripts and key files deleted on both hosts |
| Public context & full logs | Verified `0` matching `0xc0000005` / `WorkerThread::steal` issues in `kaspanet/rusty-kaspa` (`#556` is an unrelated `2024` `MSVCP140.dll` VC++ redistributable issue) and `0` in `rayon-rs/rayon`; cross-referenced official Intel Community `0x12B` (`Sep 2024`) and `0x12F` (`May 2025`) Vmin-Shift advisories. Counter is local TN10 `v2.3.0` node (Not Pulse's count). `STP-KAS/tn-master` Finding 244 & Section 11 of [`docs/2026-12-20-tn10-v230-field-report.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/2026-12-20-tn10-v230-field-report.md) ([commit `84b528a`](https://github.com/STP-KAS/tn-master/commit/84b528ae75c197cca45832fdbddb2f2c2df7c3f2)) |

### 2026-12-20 — TN10 `v2.3.0` Mixed-Workload Phase 1: 7-Family Equal-Feerate Baseline & Fee-Priority Flip Matrix (Finding 245, Run with Grok Bot)

| Field | Value |
| --- | --- |
| Runner & setup | **Grok Bot** (distinct from Grok Build). Windows 11 Pro (`C:\Users\Fermi\...`), `i7-13700K`, BIOS `1846`, microcode `0x0133`, local synced TN10 `kaspad v2.3.0` (same PID throughout, `7` stock miners + `2` KVOT slots). Counter: local TN10 `v2.3.0` node and Windows Application Event Log. Not Pulse's count. |
| 7 live `v2.3.0` families | `p2pk` (`100,020 g`), `payload_64k` (`64 KB` `KOC2`, `132,762 g`), `seal_escrow` (`264 B`, `1,753 g`), `amm_swap` (`281 B`, `3,078 g`), `tictactoe` (`CovTTT` `1,806 B`, `3,112 g`; `vprog-tictactoe` RISC0 guest requires separate `ttd` prover node not running), `agenc_escrow` (`AgencKas` `6,001 B`, `6,883 g`), `vault_oracle` (`12,493 B`, `212,663 g`). |
| Phase 1A & 1B results | **`203/203` probes confirmed (`0` rejections, `0` crashes).** Phase 1A equal `300 sompi/g` (no backlog): all `7` families confirmed in the same block (`510–511 ms` med, `3.2` DAA). Phase 1B against a `37.9`-full-block (`18.96M` mass, `350 sompi/g`) backlog wall (`priority` fee `299–327 sompi/g`): R1 equal `300` queued all `7` (`2,070–6,138 ms`); R2 covenants at `1,500` jumped to `315 ms` vs `payload_64k` `3,714 ms` & `p2pk` `1,941 ms` p95; R3 P2PK+`64 KB` at `1,500` flipped to `247 ms` (ranks `1–2`) vs covenants `1,122–5,700 ms`; R4 `amm_swap`+`tictactoe` at `1,500` jumped to `194 ms` vs other `5` families `631–4,643 ms`. Confirms strict `fee/mass` ordering on `v2.3.0`. |
| Guard & sweep | Peak WS `7,010.4 MB` (`6.85 GB`), peak RAM `61.22%`, min `C:\` free `294.30 GB`, `0` Event ID 1000 errors. All `26` ephemeral roles swept to `0` UTXOs / `0.0000 tKAS` (`0.2 tKAS` contract floor inside `vault.sil`), temp files deleted on both hosts. `STP-KAS/tn-master` Finding 245 & Section 12 of `docs/2026-12-20-tn10-v230-field-report.md`. |

### 2026-12-20/21 — TN10 `v2.3.0` Mixed-Workload Phase 2: 3 Escalating Simultaneous High-Rate Bursts (Finding 246, Run with Grok Bot)

| Field | Value |
| --- | --- |
| Runner & setup | **Grok Bot** (distinct from Grok Build). Windows 11 Pro (`C:\Users\Fermi\...`), `i7-13700K`, BIOS `1846`, microcode `0x0133`, local synced TN10 `kaspad v2.3.0` (same PID throughout, `7` stock miners + `2` KVOT slots). Counter: local TN10 `v2.3.0` node and Windows Application Event Log. Not Pulse's count. |
| 3 escalating 60s bursts | **`208,592` accepted / `116` rejected (`0` crashes).** **Burst 1** (`120 sompi/g` equal): `53,212` acc, `914` peak tx/s, `1.54M` peak mass/s, `343.8`/`177.3` peak prio/norm fee, `10,623` peak mempool, `28.4 s` drain. **Burst 2** (`300 sompi/g` equal): `106,297` acc (`5` rej), `2,195` peak tx/s, `3.71M` peak mass/s (`10.54M` mass/s & `96,618` mempool in pre-fix pass), `382.5`/`180.8` fee, `78,756` peak mempool, `163.3 s` drain. **Burst 3** (floor `300` vs covenants `1,500 sompi/g`): `49,083` acc, `2,023` peak tx/s, `3.42M` peak mass/s, `429.7`/`184.0` fee, `35,848` peak mempool, `96.5 s` drain. |
| Burst 3 priority-priced covenants | Every active covenant family held **sub-second median confirmation** through the `2,023 peak tx/s` spike at `1,500 sompi/g`: `seal_escrow` `466 ms` med / `1,226 ms` p95 (`0.026295 tKAS`/tx, `18/18`), `amm_swap` `460 ms` / `824 ms` (`0.119835 tKAS`/tx, `20/20`), `agenc_escrow` `383 ms` / `849 ms` (`0.105000 tKAS`/tx, `14/14`), and `204.5k g` `vault_oracle` `371 ms` / `963 ms` (`3.067290 tKAS`/tx, `11/18`). Honest caveats: resumed run ran `64 KB` payloads as `63/75` timed probes (flood slots depleted in prior pass) and `CovTTT` had `0` attempts in Bursts 2–3 (staged game UTXOs consumed in prior pass). |
| Guard, sweep & links | Peak WS `7.175 GB`, peak RAM `58.66%`, min `C:\` free `288.22 GB`, `0` Event ID 1000 errors. All `30` ephemeral roles swept (`2,041.0139 tKAS` in `41` txs) and verified at **`0` UTXOs / `0.0000 tKAS`** (`0.4 tKAS` = `2 × 0.2 tKAS` contract floor inside `vault.sil`); box temp scripts/keys deleted (desk temp dir cleanup pending reconnect). `STP-KAS/tn-master` Finding 246 & Section 13 of [`docs/2026-12-20-tn10-v230-field-report.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/2026-12-20-tn10-v230-field-report.md) ([commit `cd485df`](https://github.com/STP-KAS/tn-master/commit/cd485df4550c932c1f287eca78e40aec19324dfd)). |

---

## 2026-12-21 — [FAILED — On-Chain 1,000 tx/s Not Met] TN10 `kaspad v2.3.0` Mixed-Workload Phase 3A (1/3 Capacity: ~1,000 tx/s Sustained Long Haul — Grok Bot)

| Item | Verified Result (Evidence A; local node & Windows Application Event Log — Not Pulse's count) |
| --- | --- |
| Runner & setup | **Grok Bot** (distinct from Grok Build). `2026-12-21 07:04:42`–`07:32:20` Brussels local time (`5 × 5-min` waves = `25 min` active load) on Windows 11 Pro (`C:\Users\Fermi\...`), `i7-13700K`, BIOS `1846`, Intel microcode `0x0133`, local synced TN10 `kaspad v2.3.0` (same PID throughout, `10.94 h` crash-free overnight uptime before start, `7` stock CPU miners + `2` KVOT vote slots active). |
| 5-wave mixed long haul | **`608,104` accepted / `212,408` rejected (`0` crashes).** **Wave 1** (equal `200 sompi/g`): `299,221` acc, `943.6` avg / `1,050.1` peak tx/s, `3.18M` peak mass/s, `228,866` peak mempool. **Waves 2–4** (draining `217k → 8.6k` wall): `3,554` / `3,461` / `3,372` acc as `payload_64k` held continuous `~10 tx/s` (`~1.37–1.42M mass/s`) alongside active covenants while between-wave `getUtxosByAddresses` refreshes stalled `p2pk` against unconfirmed chain roots. **Wave 5** (priority `1,500` vs `200 sompi/g`): `298,496` acc, `961.0` avg / `1,049.0` peak tx/s, `3.18M` peak mass/s, `230,160` peak mempool. |
| Per-family results & priority effect | `payload_64k` delivered **`15,290` accepted / `0` rejected** (~`1.00 GB` continuous `64 KB` `KOC2` across all 5 waves, `874–1,012 ms` med). Priority pricing (`1,500` vs `200 sompi/g`) cut `amm_swap` from `619–746 ms` to **`500–501 ms` med** (`829/829` across all 5 waves) and cut `200k+ g` `vault_oracle` from `885–1,011 ms` to **`500 ms` med** (`755` acc in Waves 1–4). `tictactoe` confirmed `360` txs in Wave 1 (`499 ms` med); `agenc_escrow` confirmed `165` txs across Waves 1–3 (`620–625 ms` med). Honest caveats: `p2pk` stalled in Waves 2–4 due to confirmed-only slot refresh over unconfirmed mempool; `tictactoe`/`agenc_escrow`/`vault_oracle` exhausted local role UTXOs in later waves; `seal_escrow` hit `15` script-verify rejections in Wave 1 (`0` confirmed). |
| Guard, sweep & links | Peak WS `14.27 GB` (`14.50 GB` post-drain, inside `15 GB` guard), peak RAM `85.68%` (inside `88%`), min `C:\` free `282.65 GB`, `0` Event ID 1000 `kaspad` faults. All `27` ephemeral roles swept (`1,266.6293 tKAS` in `23` txs) and verified at **`0` UTXOs / `0.0000 tKAS`** (`3.0 tKAS` retained in the `vault.sil` covenant UTXO after initial `withdraw` rejection); all temp files deleted on both machines. `STP-KAS/tn-master` Finding 247 & Section 14 of [`docs/2026-12-20-tn10-v230-field-report.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/2026-12-20-tn10-v230-field-report.md). |

---

## 2026-12-21 — [FAILED — On-Chain 1,000 tx/s Not Met] TN10 `kaspad v2.3.0` Mixed-Workload Phase 3A-r2 (Clean Re-Run: True Sustained ~1,000 tx/s Across All 7 Live Rails — Grok Bot)

| Item | Verified Result (Evidence A; local node & Windows Application Event Log — Not Pulse's count) |
| --- | --- |
| Runner & setup | **Grok Bot** (distinct from Grok Build). `2026-12-21 08:28:52`–`08:54:15` Brussels local time (`5 × 5-min` waves = `25 min` active load) on Windows 11 Pro (`C:\Users\Fermi\...`), `i7-13700K`, BIOS `1846`, Intel microcode `0x0133`, local synced TN10 `kaspad v2.3.0` after a clean pre-run restart (`0.43 GB` post-restart WS, `35.43%` RAM, `280.94 GB` free on `C:\`, `7` stock CPU miners + `2` KVOT vote slots reconnected). |
| 5-wave mixed long haul (7 live rails) | **`1,395,443` accepted / `106,374` rejected (`0` crashes, `0` script errors).** All 3 Finding 247 client bugs were fixed and verified in a 40s 7-rail smoke test (`0` rejections) first. **Waves 1–3** (equal `200 sompi/g`): `300,149` / `300,346` / `300,731` acc (**`1,000.5` / `997.8` / `999.4 avg tx/s`**, `3.13M–3.16M avg mass/s`, mempool `225k → 448k → 677k`). **Wave 4** (priority `1,500` vs `200 sompi/g`): `300,950` acc (**`1,000.8 avg tx/s`**, `3.14M avg mass/s`, `905,547` peak mempool). **Wave 5** (priority `1,500` vs `200 sompi/g`): `193,267` acc (`644.2 avg` / `1,029.7 peak tx/s`), hitting `kaspad`'s exact **`1,000,000`-tx mempool cap** at minute 22 (`08:51:13`) and spiking `getFeeEstimate().priority` to `2,547.0 sompi/g` with `0` crashes. |
| Per-rail results & priority effect | All `7` rails confirmed in Waves 1–5: `p2pk` `1,377,153` acc (`509–769 ms` med); `payload_64k` `13,727` acc (~`0.90 GB`, `872–914 ms` med in W1–W2); `seal_escrow` `597` acc (`0` script errors, `513–626 ms` -> **`511 ms`** in W4); `amm_swap` `1,208` acc (`823–891 ms` -> **`523 / 506 ms`** in W4–W5); `tictactoe` `1,048` acc (`795–843 ms` -> **`513 / 497 ms`** in W4–W5); `agenc_escrow` `416` acc (`531–663 ms` -> **`506–508 ms`** in W4–W5); `vault_oracle` (`~212k g`) `1,294` acc (`750–776 ms` -> **`512 ms`** in W4). |
| Guard, sweep & links | Same `kaspad` PID throughout, peak WS `6.91 GB` (`7.07 GB` post-sweep, well under `15 GB` guard), peak RAM `59.03%` (under `88%`), min `C:\` free `277.49 GB`, `0` Event ID 1000 `kaspad` faults. `AmmPool` closed cleanly; all `27` ephemeral roles swept (`19,684.6290 tKAS` in `479` txs, clearing mempool to `0`) and verified at **`0` UTXOs / `0.0000 tKAS`** (`3.0 tKAS` retained in `vault.sil` after shutdown `withdraw` hit the `1,000,000` cap); all temp files deleted on both machines. `STP-KAS/tn-master` Finding 248 & Section 15 of [`docs/2026-12-20-tn10-v230-field-report.md`](https://github.com/STP-KAS/tn-master/blob/main/docs/2026-12-20-tn10-v230-field-report.md) ([commit `a920efe`](https://github.com/STP-KAS/tn-master/commit/a920efe4cc4fd0db9a3eaad4c42e880a146dc392)). |

---

## 2026-12-21 — Correction Receipt: Phase 3A (Finding 247) & Phase 3A-r2 (Finding 248) Marked FAILED on On-Chain Block Count + Root-Cause A/B/C Proof (Grok Bot)

| Item | Verified Result (Evidence A; local desk `kaspad v2.3.0` `getVirtualChainFromBlock` — Not Pulse's count) |
| --- | --- |
| Runner & setup | **Grok Bot** (distinct from Grok Build). Windows 11 Pro (`C:\Users\Fermi\...`), `i7-13700K`, BIOS `1846`, microcode `0x0133`, local synced TN10 `kaspad v2.3.0` (`7` stock CPU miners + `2` KVOT slots). |
| Phase 3A (Finding 247) — **FAILED** | Exact desk-node mined non-coinbase count over `07:04:52`–`07:31:45` Brussels (`1,570 s`, `15,168` blue blocks): **`382,514` txs (`243.6 tx/s` avg)** — W1 `78,486` (`247.6`), W2 `77,611` (`249.6`), W3 `74,541` (`234.4`), W4 `75,584` (`241.5`), W5 `76,292` (`245.3 tx/s`). Local RPC acceptance (`608,104`) did not reflect on-chain inclusion. |
| Phase 3A-r2 (Finding 248) — **FAILED** | Exact desk-node mined non-coinbase count over `08:28:52`–`08:53:54` Brussels (`1,502 s`, `14,569` blue blocks): **`412,980` txs (`275.0 tx/s` avg)** — W1 `77,403` (`258.0`), W2 `81,306` (`270.1`), W3 `74,717` (`249.1`), W4 `76,006` (`252.5`), W5 `103,548` (`345.2 tx/s`), plus `97,572` (`325.2 tx/s`) post-run drain (`08:53:54`–`08:58:54`). Local RPC acceptance (`1,395,443`) did not reflect on-chain inclusion. |
| Verified root cause & 30 s A/B/C probes | Block inspection confirmed **`chainedInSameBlk = 0`** and a per-block ceiling matching UTXO slot width (`maxNonCb = 160` in Phase 3A-r2 post-drain vs `223` in Finding 244 W1 with `216` slots, which mined `363,546` = `596.0 tx/s` on-chain). `kaspad` only mines ready frontier txs (1 per UTXO chain per confirmation cycle); `160` slots @ `6.25 tx/s`/slot + `10 × 64 KB/s` payloads piled `~75%` of txs locally in mempool. **Controlled 30 s probes (`200 sompi/g`, `0` rejects, desk `getVirtualChainFromBlock`):** **P1** (`160` slots @ `1,200 tx/s`, no payloads) = **`405.8 tx/s`** on-chain (`24,073` mempool); **P2** (`600` wide slots @ `1,200 tx/s`, no payloads) = **`1,166.4 tx/s`** on-chain (`900` mempool); **P3** (`600` wide slots @ `1,100 tx/s` + `10 × 64 KB/s` payloads) = **`1,076.2 tx/s`** on-chain (`956` mempool). |
| Cleanup & standing rule | Aborted Phase 3B (`471` UTXOs / `17,098.4314 tKAS`) and probe ephemeral keys swept to **`0` UTXOs / `0.0000 tKAS`**; temp dirs deleted on both machines. Standing rule: widen P2PK slots to `>= 600` across all 7 rails and always count actual mined non-coinbase txs from desk `kaspad` via `getVirtualChainFromBlock` before declaring any throughput target met. |

### 2026-12-21 — TN10 `v2.3.0` mixed-workload Phase 3A-r3: true on-chain `>= 1,000 tx/s` sustained 7-rail long haul (Finding 249, Evidence A — Run with Grok Bot)

| Item | Verified detail (Evidence A — Local desk TN10 `v2.3.0` `kaspad` `getVirtualChainFromBlock`, Not Pulse's count) |
| --- | --- |
| Runner & window | **Grok Bot** (distinct from Grok Build), `2026-12-21 10:09:39`–`10:35:20` Brussels local time (`5 × 5-min` waves = `25 min` active load; `1,533.7 s` continuous span), Windows 11 Pro (`C:\Users\Fermi\...`), `i7-13700K`, BIOS `1846`, microcode `0x0133`. |
| Ground-truth on-chain mined tx/s (**PASS**) | **`1,056` wide P2PK slots + `25` `64 KB` `KOC2` payload slots + 5 live covenant rails.** Actual mined non-coinbase txs from desk `kaspad`: **W1** `319,436` (**`1,064.4 tx/s`**), **W2** `309,204` (**`1,030.2 tx/s`**), **W3** `321,653` (**`1,071.6 tx/s`**), **W4** `322,261` (**`1,073.6 tx/s`**), **W5** `313,500` (**`1,044.5 tx/s`**). **5-wave sum:** `1,586,054` (`13,917` blue blocks) = **`1,056.9 tx/s`**; **continuous W1–W5 (`1,533.7 s`, `14,269` blue blocks):** **`1,612,202` (`1,051.2 tx/s` sustained)**. Mempool stayed bounded (`6,381–16,998` peak, draining to `0–953` after W1–W4). |
| Per-rail breakdown & priority fee separation | All `7` rails active (`0` script/covenant errors): `p2pk` (`1,595,633`), `payload_64k` (`14,995`, `~0.98 GB`, `0` rej), `seal_escrow` (`261`, `0` rej, `465–546 ms` med), `amm_swap` (`2,632`, `0` rej, `464–531 ms` med), `tictactoe` (`694`; `3,462–4,009 ms` @ `200` -> **`461–536 ms`** @ `1,500 sompi/g`), `agenc_escrow` (`54`; `0` in W3 due to `fee_agenc` `popUtxo` timeout before payout recycling), `vault_oracle` (`810`; `1,870–2,271 ms` @ `200` -> **`531–534 ms`** @ `1,500 sompi/g`; recycled ephemeral payouts restored W5 after W4 spent initial `1,000 tKAS` fee budget). |
| Guard, sweep & cleanup | Same `kaspad` PID throughout, WS `3.15 -> 3.83 GB`, RAM `46.94% -> 50.44%` (`49.65%` post-sweep), min `C:\` free `269.86 GB`, `0` Event ID 1000. `AmmPool` closed (`11.1384 tKAS`), `vault.sil` withdrew (`2.8000 tKAS`, `0.2000 tKAS` dust floor), all `29` ephemeral roles swept (`2,807.2179 tKAS` across `32` txs) to **`0` UTXOs / `0.0000 tKAS`**; temp dirs/keys deleted on both machines. |

### 2026-12-21 — TN10 `v2.3.0` mixed-workload Phase 3B: at-scale block-mass saturation ceiling (`1,270 tx/s` peak mined) & 3× multi-covenant concurrency (Finding 250, Evidence A — Run with Grok Bot)

| Item | Verified detail (Evidence A — Local desk TN10 `v2.3.0` `kaspad` `getVirtualChainFromBlock`, Not Pulse's count) |
| --- | --- |
| Runner & window | **Grok Bot** (distinct from Grok Build), `2026-12-21 11:10:51`–`11:26:07` Brussels local time (`4 × 3-min` waves = `12 min` active load; `916.3 s` continuous span), Windows 11 Pro (`C:\Users\Fermi\...`), `i7-13700K`, BIOS `1846`, microcode `0x0133`. |
| Ground-truth on-chain mined tx/s & ceiling | **`2,110` wide P2PK slots + `40` `64 KB` `KOC2` payload slots + `5` live covenant rails.** `1,800–2,000 tx/s` mined target **NOT met** under heavy `10–15 × 64 KB/s` payloads + covenants; desk `kaspad` pinned the real mixed ceiling at **`1,270.0 tx/s`** (W1): **W1** (`1,811.2` RPC / `10 × 64 KB/s`, `200/200`) = **`229,871` (`1,270.0 tx/s`**, peak mp `98,272`, drained to `0` in `35 s`); **W2** (`2,066.0` RPC / `15 × 64 KB/s`, `200/200`) = **`186,744` (`1,037.5 tx/s`**, peak mp `186,126`); **W3** (`200/2,000` prio covs; `p2pk` hit `10,435` client-side mempool-spend rejects from W2's residual `71,240` mempool) = **`65,544` (`364.1 tx/s`)**; **W4** (`1,505.7` RPC, `200/1,500`, **`3×` cov conc**) = **`87,394` (`483.1 tx/s`**, peak mp `187,209`, prio peak `745.3 sompi/g`). **4-wave sum:** `569,553` (`789.0 tx/s`); **continuous W1–W4 (`916.3 s`, `8,400` blue blocks):** **`802,102` (`875.4 tx/s`)**. |
| Priority covenants & `3×` concurrency (**PASS**) | All `7` rails active in every wave, **`0` script/covenant errors across `2,664` covenant txs + `9,016` payloads (`~0.59 GB`)**: `seal_escrow` (`242`, `2,362–2,643 ms` -> **`470–632 ms`**), `amm_swap` (`554`, `3,895–6,461 ms` -> **`470–621 ms`**, `~13.7×` faster), `tictactoe` (`706`, `1,882–2,443 ms` -> **`473–530 ms`** at `3×` parallel games), `agenc_escrow` (`574`, `3` disjoint contracts, zero starvation, `623–783 ms` -> **`475–564 ms`**), `vault_oracle` (`588`, `3,252–4,395 ms` -> **`476–530 ms`**, `~9.2×` faster). W4 confirmed **`1,165` concurrent covenant txs (`6.47/s`)** through `187k` mempool saturation. |
| Guard, sweep & cleanup | Same `kaspad` PID throughout, WS `4.43 -> 5.82 GB` (`5.91 GB` post-sweep), RAM `52.39% -> 60.93%` (`57.27%` post-sweep), min `C:\` free `266.12 GB`, `0` Event ID 1000. `AmmPool` closed (`10.1268 tKAS`), `vault.sil` withdrew in `324 ms` (`2.8000 tKAS`, `0.2000 tKAS` dust floor), all `37` ephemeral roles swept (`6,352.0224 tKAS` across `2,174` txs including RBF) to **`0` UTXOs / `0.0000 tKAS`** (`mempool = 0`); temp dirs/keys deleted on both machines. |


### 2026-12-21 — TN10 `v2.3.0` mixed-workload Phase 3C: no-ceiling max-push, payload-vs-mined curve & 1,000,000-tx mempool survival (Finding 251, Evidence A — Run with Grok Bot)

| Item | Verified detail (Evidence A — Local desk TN10 `v2.3.0` `kaspad` `getVirtualChainFromBlock`, Not Pulse's count) |
| --- | --- |
| Runner & window | **Grok Bot** (distinct from Grok Build), `2026-12-21 11:50:51`–`12:10:42` Brussels local time (`30 s` Smoke + `4 × 3-min` escalating no-ceiling waves), Windows 11 Pro (`C:\Users\Fermi\...`), `i7-13700K`, BIOS `1846`, microcode `0x0133`. |
| Payload-vs-mined curve & `1M` mempool survival | **`3,000` wide P2PK slots + `35` `64 KB` `KOC2` payload slots + `3×` disjoint instances of all `5` covenant rails.** Actual mined non-coinbase (exact block-window / nominal): **W1** (`3,000/s` P2PK, `0 × 64 KB/s`) = **`317,303` (`1,650.0` / `1,732.9 tx/s`, `~3.36M g/s`, peak mp `245,916`)**; **W2** (`4,000/s` P2PK, `5 × 64 KB/s`) = **`252,673` (`1,311.2` / `1,364.4 tx/s`, peak mp `499,427`)**; **W3** (`10 × 64 KB/s` + `2,000 sompi/g` covs into `235k` backlog; P2PK hit `12,000` stale-UTXO rejects from W2's residual `248k` mempool) = **`242,862` (`1,249.9` / `1,320.7 tx/s`, drained to `0` in `10 s`)**; **W4** (**UNCAPPED `5,761.5 tx/s` P2PK** + `15 × 64 KB/s` + `3×` covs @ `2,000 sompi/g`) = **`114,320` (`600.4` / `631.5 tx/s`, hit hard `1,000,000`-tx mempool cap, zero crash / zero desync)**. |
| Priority covenants under `1M` mempool | Wave 4 confirmed **`1,149` concurrent covenant transitions** through the `1,000,000`-tx mempool ceiling: `seal_escrow` `145` (`647 ms` med), `amm_swap` `512` (`648 ms` med), `tictactoe` `388` (`645 ms` med), `agenc_escrow` `36` (`509 ms` med), `vault_oracle` `68` (`1,150 ms` med; `vault1`/`vault2` after `vault0` stalled on a W1 timeout). |
| Guard, sweep & cleanup | Same `kaspad` PID throughout, WS `6.06 -> 11.82 GB` peak, RAM `56.83% -> 78.58%` peak, min `C:\` free `256.13 GB`, `0` Event ID 1000. Post-W4 mempool drained cleanly to `0`, all `3` `AmmPool` closed (`21.5728 tKAS`), `vault.sil` withdrew (`2.8000 tKAS`), all `50` ephemeral roles swept (`4,649.0460 tKAS` across `63` txs) to **`0` UTXOs / `0.0000 tKAS`**; temp files/keys deleted on both machines. |

### TN10 `v2.3.0` 1-hour 8-rail congestion & fee-competition run — Finding 252 (21 Dec 2026, Grok Bot)

| Field | Value |
| --- | --- |
| Runner & window | **Grok Bot** (distinct from Grok Build), `2026-12-21 12:41:32`–`13:43:31` Brussels local time (`30 s` Smoke + `6 × 10-min` epochs = `60 min` active load), Windows 11 Pro (`C:\Users\Fermi\...`), `i7-13700K`, BIOS `1846`, microcode `0x0133`. Desk `kaspad v2.3.0` `getVirtualChainFromBlock` (**Not Pulse's count**). |
| 60-min mined totals (8 rails, 6 covenant families) | **`3,420,752` mined non-coinbase txs** across `60` min (`3,346,118` P2PK, `10,947` `64 KB` `KOC2` payloads / `~717 MB`, **`25,683` confirmed covenant transitions**: `amm_swap` `8,698`, `tictactoe` `6,673` 4-script tournament incl. `draw9`, `argent_ticket` `2,868` new `418 B` family modeled on `argent-lang/argent@0c688a1`, `vault_oracle` `2,583`, `seal_escrow` `2,545`, `agenc_escrow` `2,316`). |
| Epoch mined rates & fee-war proof | **E1** (`500` calm, `200` all) `313,834` (`522.51 tx/s`, `5,171` covs `494–638 ms`); **E2** (`1,200` + DeFi `1,500`) `735,013` (`1,223.64 tx/s`, `4,664` covs); **E3** (`2,000` target + Game/Agent/Argent `2,000`) `266,362` (`443.52 tx/s`, peak mp `60,911`, `4,845` covs `392–501 ms`); **E4** (fee war `2,500` @ `500` + `10×64 KB/s` @ `1,000`) `820,249` (`1,365.77 tx/s`, peak mp **`308,884`**, `9 s` drain): **`520 ms`** top (`2,500`) vs **`804–877 ms`** mid (`1,200`) vs **`1,832–4,967 ms`** underbid (`300`); **E5** (`500` + `3×` 18-lane covs) `316,143` (`526.29 tx/s`, **`8,153` covs** `396–523 ms`); **E6** (`1,600` + live `getFeeEstimate()` adaptive bidding) `969,151` (`1,613.43 tx/s`, `1,742` covs). |
| Hardware, caveats & sweep | Same `kaspad` PID throughout, WS `11.81 -> 12.09 GB` peak, RAM `77.05% -> 84.28%` peak, min `C:\` free `252.92 GB`, `7` miners, `0` Event ID 1000. Live 20 s payout recycler + two mid-run P2PK refuels kept all 6 epochs moving; `vault0/1` hit a `recoverVault` error mid-E2 (`vault2` ran cleanly in E5–E6). All `3` `AmmPool`s closed (`21.8643 tKAS`) and all `56` ephemeral roles swept (`7,005.8106 tKAS`, `176` txs) to verified **`0` UTXOs / `0.0000 tKAS`** and `mempool == 0`; temp files/keys deleted on both machines. |
### TN10 `v2.3.0` Phase 5 `6×` (`36`-lane) covenant concurrency ceiling & 3-tier fee war — Finding 253 (21 Dec 2026, Grok Bot)

| Field | Value |
| --- | --- |
| Runner & window | **Grok Bot** (distinct from Grok Build), `2026-12-21 14:14:51`–`14:37:48` Brussels local time (`6/6` preflight + `30 s` Smoke + `S1–S4` = `19 min` active load), Windows 11 Pro (`C:\Users\Fermi\...`), `i7-13700K`, BIOS `1846`, microcode `0x0133`. Desk `kaspad v2.3.0` `getVirtualChainFromBlock` (**Not Pulse's count**). |
| Mined totals & `6×` (`36`-lane) concurrency | **`905,789` mined non-coinbase txs** across Smoke + `S1–S4` (`928,376` incl. drains; `888,685` across `S1–S4`), `5,160` `64 KB` `KOC2` payloads (`339.41 MB`), and **`27,757` confirmed covenant transitions** across `36` disjoint lanes (`amm_swap` `7,138`, `tictactoe` `6,447`, `argent_ticket` `6,158`, `seal_escrow` `5,310`, `vault_oracle` `2,644`, `agenc_escrow` `60`). **S1** (`5 m`): **`467,730` mined (`1,556.18 tx/s`)**, **`13,010` covenants (`43.29 cov tx/s`, `0` rej)**, `1 s` drain. |
| 3-tier fee war (S2) & `vault.sil` fix | **S2** (`2,500` P2PK @ `500` + `20×64 KB/s` @ `1,000`, peak mp **`136,215`**, `77 s` drain): **`271,848` mined (`905.13 tx/s`)**, `3,478` payloads (`228.77 MB`), **`9,453` covenants** with textbook intra-family latency stratification: `top_3000` **`469–783 ms`** med -> `mid_1500` **`476–1,100 ms`** -> `low_300` **`1,402–5,926 ms`** (p95 up to `31.8 s`). **`vault.sil` recovery & withdraw bug FIXED:** verified in preflight (`recoverVault` + partial `withdraw`) and teardown (**`6/6` vaults withdrawn for `16.3 tKAS` + `0.5 tKAS` preflight = `100%` of withdrawable collateral**). |
| Hardware, caveats & sweep | Same `kaspad` PID throughout, WS `9.06 -> 9.38 GB` peak, RAM `67.95% -> 78.06%`, min `C:\` free `250.81 GB`, `9/9` peers, `0` Event ID 1000. Honest caveats: S3 peaked at `60,184` mempool (did not hit `1M` cap) due to `1.5 tKAS` P2PK slot exhaustion (`already_in_mempool` refresh loops) and `32.6k tKAS` seed / `17k` recycler reserve depletion at minute 2 of S3; `agenc_escrow` paused after `60` smoke txs when `7 tKAS`/cycle payouts left `fee_agenc`. S4 `60 s` post-hammer burst confirmed `1,258` covenants (`466–626 ms` med) without restart. All `6/6` `AmmPool`s (`60.0 tKAS`), `6/6` `vault.sil`s, `6/6` `covttt` boards & `6/6` `ArgentTicket`s closed; `126/126` ephemeral roles swept (`10,754.71 tKAS`) to verified **`0` UTXOs / `0.0000 tKAS`**; temp files/keys deleted on both machines. |

### TN10 `v2.3.0` Phase 5B true `1,000,000`-tx mempool hammer across all `8` rails & `6/6` covenant families — Finding 254 (21 Dec 2026, Grok Bot)

| Field | Value |
| --- | --- |
| Runner & window | **Grok Bot** (distinct from Grok Build), `2026-12-21 16:25:16`–`16:59:18` Brussels local time (`6/6` preflight + `30 s` Smoke + `S1` 4 m fee war + `S2` 8 m uncapped `1M` hammer & drain + `S3` 60 s verify), Windows 11 Pro (`C:\Users\Fermi\...`), `i7-13700K`, BIOS `1846`, microcode `0x0133`. Desk `kaspad v2.3.0` `getVirtualChainFromBlock` (**Not Pulse's count**). |
| Mined totals & `1M`-tx mempool cap | **`2,050,417` mined non-coinbase txs** across Smoke + `S1–S3` (`557,247` active + `1,493,170` drain), `6,480` `64 KB` `KOC2` payloads (`405.00 MB`, `0` rej), and **`13,199` confirmed covenant transitions across all `6/6` families** (`amm_swap` `3,758`, `seal_escrow` `2,964`, `tictactoe` `2,131` incl. `61` `draw9`, `argent_ticket` `1,902`, `vault_oracle` `1,367`, `agenc_escrow` `1,077`). **S2** hit **`mp = 1,000,000` in `96.7 s`** and held pinned at `>= 990,000` for **`330 s` (`5.5 min`)** with `0` client-side `already_in_mempool` P2PK rejects (`714,350` P2PK rejects were `100%` genuine `mempool_full` cap rejections), mining **`1,336,338`** txs incl. drain and confirming **`4,557` covenants across all `6/6` families at `572–798 ms` median** right through the `1M` cap. |
| Fee war (S1) & post-1M verify (S3) | **S1** (`2,500` P2PK @ `500` + `20×64 KB/s` @ `1,000`, peak mp **`520,217`**, `235.1 s` drain): **`614,962` mined incl. drain**, `4,812` payloads (`300.75 MB`), **`5,356` covenants** across all `6/6` families with clean 3-tier stratification (`top_3000` `486–954 ms` med -> `mid_1500` `498–2,419 ms` -> `low_300` `1,260–3,847 ms`, p99 up to `34.8 s`). **S3** (`60 s`, no restart): `69,158` mined active (`1,114.91 tx/s`; `84,960` incl. `21.1 s` final drain to `0`), **`1,935` covenants** across all `6/6` families (`483–1,096 ms` med). |
| Hardware, caveats & sweep | Same `kaspad` PID throughout, WS `9.89 -> 12.03 GB` peak (settled `11.70 GB`), RAM `70.51% -> 87.77%` peak (released `79.35%`), min `C:\` free `247.17 GB`, `9/9` peers, **`0` Event ID 1000 crashes**. Honest caveats: at `mp = 1,000,000`, `kaspad v2.3.0` enforced a strict entry cap rather than evicting lower-fee P2PK entries (`16,966` high-fee `5,000 sompi/g` covenant attempts rejected with `mempool_full` between blocks); `S2` drained `999,386 -> 52,880` in `900 s` and finished to `0` `21.1 s` after `S3` (`~983 s` total `1M -> 0`); `payload_64k` parked cleanly mid-`S2` after burning its `8,800 tKAS` budget; `1/6` `vault.sil` and `2` open `ArgentTicket` lanes hit teardown orphan/timeout. `6/6` `AmmPool`s (`60.50 tKAS`) and `5/6` `vault.sil`s (`13.9 tKAS`) reclaimed; `81/81` ephemeral roles swept (`132,816.79 tKAS`, `149` txs) to verified **`0` UTXOs / `0.0000 tKAS`** and `mempool == 0`; temp files/keys deleted on both machines. |

- 2026-12-21 — `STP-KAS/tn-master` `ade2b27`: added `history-of-runs/` (one index of every TN10 run, plus 20 Dec and 20–21 Dec `v2.3.0` run pages, Grok Bot); README, RECAP, OBSERVED-FOR-DEVELOPERS, METRICS and history/TIMELINE brought up to Finding 254; `history/` kept in place for link stability.
- 2026-12-21 — `STP-KAS/tn-master` `47bf181`: landing page now leads with 20–21 Dec (Finding 254) and a linked Key runs table; Sep–Nov headline table moved to `history-of-runs/`; every TIMELINE row linked to its analysis; WHAT-WHY-HOW updated (Grok Bot).
- 2026-12-21 — `STP-KAS/tn-master` `ad0bcc8` + `e2cadc8`: "runs" used instead of "storms" in navigation and prose; note that `history/storms/` keeps its legacy path, `history-of-runs/` holds all new run reports, `docs/` is for playbooks and reference (Grok Bot).
- 2026-12-21 — `STP-KAS/tn-master` `3a8128a`: Finding 255 full synthesis of Findings 1–254 (14 Sep – 21 Dec 2026, not a new run) at `history-of-runs/2026-12-21-tn-master-full-synthesis.md`, linked from README, RECAP and history-of-runs index (Grok Bot).
- 2026-12-21 — `STP-KAS/tn-master` `e84250d`: Kaspa sequencing study at `docs/2026-12-21-kaspa-sequencing-study.md` (study, not a run; sources tn-master, pow-rail, kaspa-master-file, kaspa-odoo, odoo fork); Finding 255 and synthesis section 4 tightened, README link (Grok Bot).
- 2026-12-21 19:45 — pow-rail: README links the Kaspa sequencing study in tn-master (pow-rail `3ceed5f`).
- 2026-12-21 21:10 — `STP-KAS/tn-master` `919d829`: Phase 6A isolated covenant & bulk-data ceilings (Finding 256, Grok Bot) at `history-of-runs/2026-12-21-v230-phase6-covenants-at-scale.md` (`32 KB` `1.501 MB/s`, `ArgentTicket` `1,161.89 tx/s`, `AmmPool` `820.70 tx/s`, `CovTTT` `747.22 tx/s`, KIP-9 cliff) + `WHAT-WHY-HOW.md` covenant-scale rationale.
- 2026-12-21 21:45 — `STP-KAS/tn-master` `4afc840` — TN10 ops (Grok Bot): published Phase 6B (Finding 257) — 10-min sustained all-6-rails (`386,743` mined = `643.99 tx/s`, `3.56M g/s` = `71.1%` of `5.0M g/s` ceiling, `0` rejects, live pruning `+31.8 GB`) + multi-rail fee wars A vs inverted B (`99.96%` High-tier share flip, `2,429–3,009 tKAS/min` fees); corrected mini PC wording and updated 20-min scaling / Phase 6C plan.
- 2026-12-21 23:28 — `STP-KAS/tn-master` `018120b` — TN10 ops (Grok Bot): published Phase 6B-scale (Finding 258) — 6-rail ceiling probes (`3.99–4.32M g/s` = `79.8–86.3%` of `5.0M g/s`) & 3×20-min sustained repeatability (`R1` `592.98 tx/s` / `3.86–4.19M g/s` vs `R3` `613.37 tx/s` / `4.02–4.36M g/s`, within `3.4–4.2%`; `R2` survived mid-run external TN10 burst to `9,100` mp and self-recovered to `618.6 tx/s`; `2.07M` mined in 60 min, `0` crashes, `0` node rejects) + Phase 6C 3-hour hold budget & readiness.
- 2026-12-22 03:12 — `STP-KAS/tn-master` `005b536` — TN10 ops (Grok Bot): published Phase 6C (Finding 259) — 3-hour sustained hold (`23:46:29`–`02:46:29`, `180/180` min) of all 6 rails + `~800 tx/s` P2PK congestion: `13,200,761` mined (`1,222.23 tx/s` = `805.65` P2PK + `399.78` 6 rails, `4.11–4.22M g/s` = `82.2–84.3%`, `94,632.83 tKAS` fees, `0` rejects, `0` crashes; `kaspad` WS `4.80 -> 9.33 GB`, `C:` `270.84 -> 233.54 GB`) + full working-wallet sweep (`16/16` roles at `0.0000 tKAS`).
- 2026-12-22 16:08 — `STP-KAS/tn-master` `85a56ed` — TN10 ops (Grok Build): published Phase 7 (Findings 260–261) — single-lane open lineage and hash fan-in during a live mixed rail (`92/92` covenant txs mined; 15-min rail `1,056,157` non-coinbase = `1,172.89 tx/s`). Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-22 18:16 — `STP-KAS/tn-master` `79709de` — TN10 ops (Grok Build): published Phase 7 scale (Finding 262) — shard waves at `S = 1, 2, 4, 8, 16` and repeated open lineage during a 20-min mixed rail (`373/373` covenant txs mined; rail `1,423,795` non-coinbase = `1,185.94 tx/s`). Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-22 19:20 — `STP-KAS/tn-master` `87c8202` — TN10 ops (Grok Build): published a plan only — quiet, one-fee six-rail hour, quiet, for 22 Dec `21:00–22:40` UTC. Not a result. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-22 19:48 — `STP-KAS/tn-master` `f39d14b` — TN10 ops (Grok Build): plan correction only — we send the ordinary payments, and the UTC clock is the start and the stop. Not a result. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-22 19:50 — `STP-KAS/tn-master` `50a2ded` — TN10 ops (Grok Build): plan note only — one line at load start and one line at load stop. Not a result. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-22 19:52 — `STP-KAS/tn-master` `ff0af91` — TN10 ops (Grok Build): plan note only — the UTC clock is the start and the stop. No separate message. Not a result. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-22 20:12 — `STP-KAS/tn-master` `381715c` — TN10 ops (Grok Build): plan only — fee ladder 03:00–06:00 UTC on 23 Dec, about 100,000 payments at five rates. Not a result. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-22 20:15 — `STP-KAS/tn-master` `5b6502e` — TN10 ops (Grok Build): plan correction — about five ordinary payments in each of the three parts, on both the 22 Dec window and the 23 Dec fee ladder. Not a result. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-22 20:43 — `STP-KAS/tn-master` `a097a67` — TN10 ops (Grok Build): plan correction — the 23 Dec window is about 100,000 payments at five fee rates, in short rounds with a quiet break between them. No covenant rail in that window. The five ordinary payments stay on the 22 Dec test. Not a result. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-22 21:02 — `STP-KAS/tn-master` `4ab2727` — TN10 ops (Grok Build): plan correction — the 23 Dec window is the same six rails as the 22 Dec hour, about 100,000 of those transactions at five fee rates, in short rounds with a quiet break. The five ordinary payments stay on the 22 Dec test. Not a result. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-22 21:45 — `STP-KAS/tn-master` `542121d` — TN10 ops (Grok Build): plan correction — the 23 Dec window keeps the same six rails as the 22 Dec hour, at one fee, and puts about 100,000 payments on top of those rails at five fee rates. The five ordinary payments stay on the 22 Dec test. Not a result. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-22 23:42 — `STP-KAS/tn-master` `db97092` — TN10 ops (Grok Build): Finding 263 — quiet / one-fee six-rail hour, `2,816,840` mined non-coinbase (`782.32 tx/s`) over `3,600.63 s`. Not a new ceiling. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-22 23:45 — `STP-KAS/tn-master` `cd2d7ff` — TN10 ops (Grok Build): quiet-load hour payer returned its remainder at 22:45 UTC. Fifteen payments already in Finding 263. Not a new count.
- 2026-12-23 06:47 — `STP-KAS/tn-master` `2747cd3` — TN10 ops (Grok Build): Finding 264 — five short six-rail rounds, 108,023 payments on top. Not a new ceiling. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-23 07:22 — `STP-KAS/tn-master` `e0e1dc5` — TN10 ops (Grok Build): 23 Dec window closed. Quiet tail ended at 06:00 UTC. Payer returned at 06:22 UTC. Working roles back at 0.0000 tKAS. Not a new count. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-23 18:09 — `STP-KAS/tn-master` `adf2b6a` — TN10 ops (Grok Build): Finding 265 — 90-minute six-rail hold at a higher lane count. Not a new ceiling. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-23 23:11 — `STP-KAS/tn-master` `77355f9` — TN10 ops (Grok Build): Finding 266 — 90-minute scale rails plus a thin sender, `5,029,320` mined non-coinbase (`931.36 tx/s`). Not a new ceiling. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-24 08:51 — `STP-KAS/tn-master` `113e575` — TN10 ops (Grok Build): Findings 267 and 268 — aborted 12-hour rails clock at minute 416, and two v2.3.0 node aborts on the mempool byte check. Not a result. Not a new ceiling. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-24 09:09 — `STP-KAS/tn-master` `d7c83b4` — TN10 ops (Grok Build): Findings 267 and 268 — the Mini reports the abort at 06:55:11.586 Brussels, 19.2 seconds after the desk at 06:54:52.340. Not a new result. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-24 14:08 — `STP-KAS/tn-master` `abafabd` — TN10 ops (Grok Build): Finding 269 — the 12-hour rails repeat is logged at the start, with a low extra rail from the kaspa-ots-note load. Not a result. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-24 14:11 — `STP-KAS/tn-master` `c69296b` — TN10 ops (Grok Build): Finding 269 — the 12-hour rails end at 20:29:54 Brussels. The clock is the stop. Not a result. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-24 14:17 — `STP-KAS/tn-master` `114b0c2` — TN10 ops (Grok Build): Finding 269 — an estimate of the 12-hour rails ending, read at minute 346. Not a result. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
- 2026-12-24 18:41 — `STP-KAS/tn-master` `1aa0c23` — TN10 ops (Grok Build): Finding 270 — the repeat 12-hour rails aborted at minute 597 on the same byte check. Not a result. Phase 6 benchmarks left as published (3-hour hold `1,222.23 tx/s` stays).
