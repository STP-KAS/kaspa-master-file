# Core R&D Telegram — how they work (observer)

**Not a KIP. Not law. Not a scrape uploaded here.** Public group [t.me/kasparnd](https://t.me/kasparnd). Recaps: [kaspa.news](https://kaspa.news). The raw export stays on this machine as `LOCAL/ChatExport_2026-12-15` (Telegram Desktop HTML, 31 Aug–15 Dec 2026). GitHub objects named below already have pin rows on README **Now**; this file is how the room talks, not a second pin list.

Last full import of this group: 9 Nov 2026, messages through [16465](https://t.me/kasparnd/16465). This pass reads [16466](https://t.me/kasparnd/16466) to [17081](https://t.me/kasparnd/17081) (9 Nov 21:19 to 15 Dec 09:19 Europe/Brussels). 549 messages. Speakers in that window: Michael Sutton 143, Alexander S 92, FreshAir08 61, Guy Fawkes 61, IzioDev 60, Maxim Biryukov 39, Ori 30, others 63.

Export times are labelled `GMT+01:00`. After 25 Oct that is CET. Times in this file are UTC unless a message id is given.

---

## How the room works

The group is write-restricted for core and a handful of regular contributors. Most of the ~3,000 members watch. Design happens in the thread; the object that counts is a GitHub pull, a KCC file, or a KIP. Sutton posts “i opened …” with a PR URL, then later “merged”. Ori posts a short-term plan and a paper. Builders (FreshAir08, Guy Fawkes, Kaspero, Aglovale, Ross Ku, Nikolay) bring a concrete pain or a repo. Core answers with a constraint, a counter-example, or a request to write it so a conservative reader can say no.

Credit is tracked in the thread, not only in git. On hole punching [#1165](https://github.com/kaspanet/rusty-kaspa/pull/1165), coderofstuff ([16474](https://t.me/kasparnd/16474), 11 Nov 22:10Z) asked that elldeeone be named as co-author: "before this PR there has been several iterations of this work on his side" and "I'd like to make sure that @elldeeone 's contributions are recognized". Ori had already written that the PR was "Inspired by @elldeeone's implementation" ([16463](https://t.me/kasparnd/16463)). The pull is still open. See the P2P hole punching Now row.

Scope fights are public. Nikolay asked to merge rusty-kaspa [#788](https://github.com/kaspanet/rusty-kaspa/pull/788) (Rust wallet daemon) as a limited first cut ([16501](https://t.me/kasparnd/16501), [16538](https://t.me/kasparnd/16538)). IzioDev wanted multisig as a wallet-SDK primitive first, and a Go-daemon regression (select a wallet file) fixed ([16537](https://t.me/kasparnd/16537), [16539](https://t.me/kasparnd/16539)). coderofstuff said a working, semantically correct wallet experience at lower scope is mergeable after a full review ([16555](https://t.me/kasparnd/16555)). The pattern: ship a bounded slice, or wait until the primitive is right. Neither side treats Telegram agreement as a merge.

Builders report node UX as first-class bugs. FreshAir08 on 20–23 Nov ([16497](https://t.me/kasparnd/16497)–[16513](https://t.me/kasparnd/16513), [16518](https://t.me/kasparnd/16518)): mempool keeps a tx that a small reorg has invalidated; RPC conflict replies expose only a txid, so RBF of an opponent’s timeout needs a second query; `ReplaceByFeeTooManyTransactions` in `mining/errors/src/mempool.rs` blocks a replace of two parallel spends; RBF fee is checked against the replaced parent, not the parent plus its dependents. He opened [#1174](https://github.com/kaspanet/rusty-kaspa/issues/1174) / [#1175](https://github.com/kaspanet/rusty-kaspa/issues/1175) so clients stop parsing error *text*. Those issues are GitHub; the thread is why they exist.

Sutton's test for a protocol change is the conservative reader. On Guy Fawkes's static-address / parallel-dispatch note ([16587](https://t.me/kasparnd/16587), 2 Dec 16:25Z): "some purity does get degraded and i'd like to be able to quantify it"; "we should try to make the proposal convincing also for the conservative reader (who would lean to \"no change is safer\")". He says that to *help* the proposal, not to shut it down.

Argent is still treated as pre-release in the room. Sutton ([16561](https://t.me/kasparnd/16561), 29 Nov 15:08Z), after merging [#80](https://github.com/argent-lang/argent/pull/80) and opening [#81](https://github.com/argent-lang/argent/pull/81)/[#82](https://github.com/argent-lang/argent/pull/82): “i think the next goal after these is auditing and hardening before a first release”. Later the same week he posted a five-PR self+AI audit stack ([16590](https://t.me/kasparnd/16590)). No tag. README **Now** Argent row is the pin.

---

## How they think

**UTXO first, accounts as a covenant pattern.** Guy Fawkes wants a stable address that survives a spend ([16572](https://t.me/kasparnd/16572)) and later an account that names a swappable controller ([hmoog/kaa](https://github.com/hmoog/kaa), [16936](https://t.me/kasparnd/16936)). Sutton asks which abstract property of the current system stops holding. Guy Fawkes’s own cost: signatures would commit to an address instead of the read content — a limited form of blind signing and a heavier validity proof ([16596](https://t.me/kasparnd/16596)). The KAA sketch is two Argent actors (`Address` requires `account_id.co_spent()`; `Account` requires the next input’s covenant id to be the controller) ([16969](https://t.me/kasparnd/16969)). Pin: PQ research repos Now row. Not a KCC.

**Consensus holds atoms; covenants hold molecules.** After the RISC Zero advisory and the Ethereum Foundation's BN254 warning, Alexander S and Sutton argue that a full ZK verifier as a precompile is the wrong layer. Alexander S ([16981](https://t.me/kasparnd/16981)–[16983](https://t.me/kasparnd/16983), 10 Dec 16:35Z): "Consensus should contain the smallest possible elements like atoms in the universe, and then allow developers to assemble those atoms into molecules." Then: "if that molecule turns out to be completely toxic and terrible you can just throw it away and build a new one without a hard fork." The proposed atoms are field arithmetic, BLAKE2s, and `OpHashChain`; the Stwo verifier is then a covenant split across transactions (their PoC: 17 txs, 15 of them parallel between start and join). Sutton's reason to reject a native Stwo opcode as proposed: it introduces a while loop in the script engine, "which is a big deal and breaks the relation exec time ~<= script size", and the proof no longer fits one block ([16921](https://t.me/kasparnd/16921)). Kaspero, from the app side, called 18 transactions per proof "bloat" and asked whether shrinking the proof is still a goal ([16935](https://t.me/kasparnd/16935)). Pin: rusty-kaspa [#1195](https://github.com/kaspanet/rusty-kaspa/pull/1195) on the PQAI fork plan row. Draft.

**Hard forks are expensive; use today’s script when it is enough.** IzioDev on the OTS vault vs waiting for SPHINCS+ ([16650](https://t.me/kasparnd/16650)): “i don't see why we should wait for an hardfork … we already seem to have the right tools in hands today.” Ori’s tentative list ([16777](https://t.me/kasparnd/16777), 6 Dec 18:12Z): finalize the Argent Lamport inbox/vault and publish a KCC; research speed-up opcodes; QuHash on testnet-11; consider SPHINCS+; consider Starknet STARKs; hardware wallets; “Immediately remove the zk sdk until we have starks support.” That last item landed as rusty-kaspa [#1196](https://github.com/kaspanet/rusty-kaspa/pull/1196) (Now: ZK opcodes). The rest of the list is still a plan. The public roadmap pin is Ori’s 13 Dec PQAI post on the PQAI fork plan row.

**Hash-based PQ over lattices, in this room, after December 2026.** Alexander S ([16641](https://t.me/kasparnd/16641), 4 Dec 11:51Z) points at lattice-confidence notes and asks to target SPHINCS+ / SLH-DSA / WOTS-style schemes that the desk can verify end to end. FreshAir08 wants a *stateless* hash signature for cold wallets even if the fee is high ([16642](https://t.me/kasparnd/16642)). Guy Fawkes wants WOTS as an authenticator inside account abstraction, not a hard-coded vault ([16758](https://t.me/kasparnd/16758), [16886](https://t.me/kasparnd/16886)). Sutton compares the vault to SHRINCS’s stateful WOTS+C path and to Ethereum ephemeral-key AA ([16881](https://t.me/kasparnd/16881), [16883](https://t.me/kasparnd/16883)). Ross Ku prototyped tagged `OpCheckSigPq` ([16885](https://t.me/kasparnd/16885)). Ori added `OpSphincsPlus` and `OpSigHash` on the `pq` branch ([17022](https://t.me/kasparnd/17022); [#1199](https://github.com/kaspanet/rusty-kaspa/pull/1199)). None of that is mainnet. Mass tables in [16641](https://t.me/kasparnd/16641) are his spreadsheet, not a KIP.

**The DAG is a parallel computer.** The Stwo split, Maxim’s “split accumulators … merkle root … sync utxo set in parallel” ([16763](https://t.me/kasparnd/16763)), and “what if we allow get/fetch some tx data into script engine” ([16927](https://t.me/kasparnd/16927)) all treat 10 BPS parallel blocks as a way to spread work that will not fit in one script. Sutton still refuses an unbounded loop in the engine.

**Wallet identity is a covenant-id problem.** IzioDev ([16748](https://t.me/kasparnd/16748)): the vault UTXO *is* the vault; “the covenant id is the stable identifier vs in classic p2pk the address is the stable identifier.” coderofstuff asked whether the inbox design still has HD receive and change ([16860](https://t.me/kasparnd/16860)). Aglovale’s private `pq-covwallet` (collaboration invites, not in this repo) and KAA both try to keep a stable pay-to while rotating keys.

**SECURITY.md is the public-channel rule.** rusty-kaspa [#1171](https://github.com/kaspanet/rusty-kaspa/pull/1171) (Live row) asks reporters not to discuss a suspected vulnerability in public channels. The RISC Zero write-up went out as a Medium post plus a PR, after the advisory was public.

---

## Who talks to whom (this window)

| Who (display name in the export) | Usual job in the thread |
| --- | --- |
| Michael Sutton (`@missutton`) | Argent, OTS vault, Stwo split, conservative-reader test, merge announcements |
| Ori (`@someone235`) | Node, QuHash paper, SPHINCS opcode, ZK SDK removal, short-term PQ list |
| IzioDev | Wallet SDK, Argent education, “use today’s script”, file-path / HD UX |
| Alexander S (`@saefstroem`) | Opcode atoms, hash-based PQ, Stwo-in-script, KCC-shaped process |
| Maxim Biryukov | Parallel UTXO sync, fetch-tx-into-script, wallet-daemon scope |
| FreshAir08 | Mempool/RBF, structured errors, lthash+muhash, inverse-covenants *idea* |
| Guy Fawkes (`hmoog`) | Static addresses, KAA, STWO-upgrade philosophy |
| coderofstuff | Credit (elldeeone), wallet-daemon review, HD receive |
| Kaspero | Measures #1195, attack tests on the Stwo PoC, app-side bloat |
| Aglovale | pq-covwallet, lthash-alongside-muhash storage cost |
| Ross Ku | `pq-checksig` branch, SHRINCS tags |
| Nikolay | Rust wallet daemon #788, iterative merge |

Reply gravity in 16466–17081: Sutton ↔ Guy Fawkes, Sutton ↔ Maxim, IzioDev ↔ FreshAir08, Alexander S ↔ FreshAir08 / Guy Fawkes / Maxim. That is design, not chat.

---

## Drafts being looked at (not pins)

Use the Now board for status. This list is only so a later pass does not promote a Telegram sentence.

- Ori’s seven-point list ([16777](https://t.me/kasparnd/16777)) — tentative. ZK SDK removal is the one item that merged.
- Field / hash-chain opcodes and Stwo-in-script — [#1195](https://github.com/kaspanet/rusty-kaspa/pull/1195).
- `OpSphincsPlus` / `OpSigHash` — [#1199](https://github.com/kaspanet/rusty-kaspa/pull/1199), base `pq`.
- KAA — [hmoog/kaa](https://github.com/hmoog/kaa). Kas-Smiths [topic 177](https://kas-smiths.org/t/static-addresses-for-parallel-dynamic-dispatch/177) is the earlier static-address note.
- OTS inbox/vault — [michaelsutton/kaspa-ots-chain](https://github.com/michaelsutton/kaspa-ots-chain). Alexander S’s salt PR is [#3](https://github.com/michaelsutton/kaspa-ots-chain/pull/3) there.
- Stwo covenant PoC — [michaelsutton/kaspa-stwo-covenant-poc](https://github.com/michaelsutton/kaspa-stwo-covenant-poc). Kaspero’s attack questions ([16997](https://t.me/kasparnd/16997)) are unanswered in this export.
- QuHash — [arXiv:2612.16808](https://arxiv.org/abs/2612.16808) (Newman, Sutton, Freshair). Ori announced it in-group ([17018](https://t.me/kasparnd/17018)).
- Wallet daemon — rusty-kaspa [#788](https://github.com/kaspanet/rusty-kaspa/pull/788). Still a scope argument.
- FreshAir08 inverse covenants ([16705](https://t.me/kasparnd/16705)): “Not seriously suggesting to implement this.”
- DAA 10-per-second script clock — Sutton [16438](https://t.me/kasparnd/16438) / Ori [16439](https://t.me/kasparnd/16439), already on the SilverScript units row. No KIP pull in this window.
- Argent first release — Sutton’s goal after the range + audit PRs. No tag in this export.

---

## Do not weld

A Telegram plan is not a hard fork. A PoC repo is not a convention. A measured 17-transaction verifier is not “ZK is cheap now”. KAA is not account abstraction on L1. `pq` / `pq-activation` are not master. Lattice deprioritization in this room is not a KIP. The export is not in this GitHub.

Previous imports of this group: SNAPSHOT-HISTORY 2026-10-01 18:49 and 2026-11-09 21:55 (`master/telegram-rnd-2026-11-09`).
