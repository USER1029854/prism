# PRISM (PrismHookV2) — Contract Security Map

**Defensive pre-audit mapping.** This package expands one discovery-step address into the complete
graph an auditor needs so the audit cannot be blindsided by a contract it never looked at. It does
**not** assess exploitability — that is the next step. It hands over the whole resolved graph
(everything the target leans on, everything that holds power over it, every proxy followed through to
the code that actually runs) plus the live on-chain state that decides what is currently true, and an
explicit list of what could not be resolved.

| | |
|---|---|
| **Target** | `PrismHookV2` — a Uniswap v4 hook that is *also* the PRISM ERC-20 and the controller of the "facets" ERC-721 |
| **Address** | [`0xcf4d29f14cc585ddd1167f956092852af844e040`](https://etherscan.io/address/0xcf4d29f14cc585ddd1167f956092852af844e040) |
| **Chain** | Ethereum mainnet (chainid 1) |
| **Snapshot** | ~block 25,761,600 · 2026-08-15 |
| **Verified source** | Yes (Solidity 0.8.26, cancun) · **not a proxy** · codehash `0x9491…94ec` |
| **Owner** | **`address(0)` — ownership renounced** (block 25646631) |

Full verified source for every contract in the graph is committed under [`contracts/`](contracts/); the
live-reality snapshot is [`onchain/live-state.json`](onchain/live-state.json).

---

## 1. Bottom line for the audit

The headline token is, as expected, the least interesting part. Read only the token and walk outward
and you would conclude "immutable, fixed supply, no admin, safe." The two things that matter are:

1. **The novel money-path is the fee-accounting layer inside the target itself** — `pokeFees` /
   `claim` / `claimMany` / `withdrawPending(To)` / the realign-on-transfer machinery
   (`_afterTokenTransfer` → `_realignPair`/`_realignSolo` → `_mintCapped`/`_burnNFT`/`_move`), the
   per-share accumulators (`accFeesPerShareETH/PRISM`, `_ethDebt`/`_prismDebt`), and the transient
   anti-JIT quarantine. This is a one-off reflection/accrual implementation with no prior audit
   history. It is the primary surface for the *next* step; this step's job is only to make sure it is
   not wired to something that can move its value from the outside.

2. **Nothing project-controlled currently stands above the token.** Every authority that existed at
   deploy has been surrendered on-chain:
   - Hook `owner()` is **renounced** (`0x0`); the only privileged function, `seed()`, is spent.
   - The migration vault's only privileged action, `setToken`, is **spent and locked**
     (`tokenFinal = true`), and the vault has **no sweep** — its 742 PRISM is trustlessly locked.
   - The hook's own seeded LP position (`#356052`) is held by the hook itself with **zero approvals**,
     and the hook has no code path to transfer it or remove its liquidity, so **Prism's principal is
     permanently locked** (external LPs' own liquidity remains theirs to withdraw — see §7).
   - There is **no minter**, **no pause**, **no config switch**, and **no exemption-setter** — the
     exclusion set is fixed in code.

**The specific worst-case this step exists to catch — "a separate contract holding a secret key that
was granted permission to sell the token cheaply" — does not exist here.** The natural candidate (the
migration vault, which holds 742 PRISM) is provably locked: no sweep, `setToken` already latched, and
claims can only ever pay the rightful snapshot account. The only standing approval of the hook's own
PRISM is to canonical Permit2 → canonical POSM, exercisable only on the hook's own instruction.

The only residual upstream authority is **systemic Uniswap governance**, which — like on every v4 pool
— could switch on a ≤0.1% protocol fee on this pool's swaps (currently 0). It cannot mint or drain
PRISM.

---

## 2. The target

`PrismHookV2` fuses three roles in one immutable contract:

- **ERC-20 `PRISM`** (solady ERC20), fixed supply **5000**, minted once at construction. No mint path exists afterward.
- **Uniswap v4 hook** on a single ETH/PRISM pool. Declared hooks: `beforeInitialize` (gates
  initialization to `seed()` only) and `afterSwap` (a no-op returning `(selector, 0)`). The hook
  address low bits `0x2040` encode exactly those two permissions and nothing else — validated at
  deploy by `Hooks.validateHookPermissions`.
- **ERC-721 "facets" controller.** The collection's public ERC-721 face is the separate `PrismMirror`
  contract; all state and logic live in the hook. 1 whole PRISM ↔ 1 facet NFT ↔ 1 fee share.

Swap fees accrue to the hook; `pokeFees()` harvests them from the v4 position via POSM; holders pull
their share through the pull-based `claim`/`withdrawPending` accounting. ETH fees go 100% to holders;
PRISM fees are split 20% burned / 80% to holders.

**Constructor wiring** (`onchain/live-state.json` has the decoded values): PoolManager, owner (since
renounced), POSM, Permit2, migration vault, migration amount (4454.677 PRISM). `PrismMirror` is
deployed by the constructor (`new PrismMirror(address(this))`).

---

## 3. Downstream — everything the target leans on

Every downstream contract is resolved to real, verified source (committed under `contracts/`), and
none is a proxy. Codehashes are recorded in `onchain/live-state.json`.

| Contract | Address | What it is / why it's here | Proxy? | Source |
|---|---|---|---|---|
| **v4 PoolManager** | `0x0000…4444c5…08A90` | The v4 singleton that custodies all pool funds; the hook's counterparty for every swap/liquidity op | No (canonical, verified `PoolManager`) | on-chain |
| **v4 PositionManager (POSM)** | `0xbD21…64ee9e` | Holds the hook's LP NFT `#356052`; `pokeFees`/`seed` route through it | No (canonical, verified `PositionManager`) | on-chain |
| **Permit2** | `0x0000…22D473…78BA3` | ERC-20 allowance layer; hook approves it ∞, it sub-allowances POSM | No (canonical, verified `Permit2`) | on-chain |
| **PrismMirror** | `0xC1E6…bacC` | ERC-721 facade (`Prism-LP`), forwards to the hook; `onlyHook`/`onlyMirror` gated. `mirror.hook()` round-trips to the target | No | [contracts/target/PrismMirror.sol](contracts/target/PrismMirror.sol) |
| **PrismMigration** (vault) | `0xdF0A…09d47` | Merkle airdrop claim; was minted the 4454.677 PRISM reserve; excluded from fees | No | [contracts/downstream/PrismMigration.sol](contracts/downstream/PrismMigration.sol) |
| **PrismArt** | *(inlined)* | On-chain SVG art library; `internal`/`private` only, so compiled into the target — no separate address | — | [contracts/target/PrismArt.sol](contracts/target/PrismArt.sol) |
| **BURN_SINK** | `0x…dEaD` | Excluded burn address; inert | — | — |
| Bundled libs | *(in target)* | solady (ERC20/Ownable/ReentrancyGuard/Base64/LibString/LibBytes) + v4-core/periphery libs, as compiled into the target | — | [contracts/target/lib/](contracts/target/lib/) |

**PrismMigration** deserves emphasis because it is the one downstream contract that *holds real value*
(742 PRISM). Its trust surface is intentionally tiny and is now fully closed on-chain:

- Only privileged action is `setToken(address)`, **deployer-only** and one-shot; it locks forever on
  the first valid claim. On-chain: `tokenFinal = true`, `token = target`. **Spent.**
- **No sweep function exists.** Unclaimed PRISM is trustlessly locked in the (fee-excluded) vault.
- `claim` is permissionless but funds always go to the `account` named in the merkle leaf, verified
  against the immutable `merkleRoot`. A caller cannot redirect anyone's allocation.

---

## 4. Upstream — everything that holds power over the target

This is the direction that hides the worst cases, so it is enumerated deliberately. **Reality (not
code) is reported here.**

| Authority | Who / where | Power in principle | Live status |
|---|---|---|---|
| Hook `owner` | was `0xfe76…f110` | `seed()` (one-time pool bootstrap) | **RENOUNCED → `0x0`.** No live admin. `seed()` already spent |
| Deployer key | EOA `0xfe76…f110` | at deploy: owner + migration `setToken` | **Both spent.** EOA (single key) now controls nothing over PRISM; can only trade/LP like anyone |
| Migration `setToken` | deployer-only | re-point the airdrop token once | **Spent & locked** (`tokenFinal=true`); no sweep |
| Standing Permit2 allowance | hook→POSM | POSM may pull ≤4454.677 PRISM from the hook | Scoped to **canonical POSM**, only on the hook's own `modifyLiquidities`; expiry `uint48.max`, nonce 0 |
| LP position control | POSM NFT `#356052` | withdraw the pool's liquidity | Owned by the **hook**; `getApproved=0`, **0 operator approvals**; hook has no code path to transfer it → **liquidity locked** |
| Protocol fee | Uniswap gov timelock `0x1a9C…35BC` + feeController `0x89A5…51dB` | set ≤0.1% protocol fee on this pool | **Systemic v4 authority**, currently **0**. Cannot mint/drain PRISM |
| Minter / pause / config / exemption | — | — | **None exist** |

### The "handed authority the token never names" check
A separate contract can be part of the attack surface even though the token's own code never mentions
it — the canonical drain vector. We searched for it directly:

- **Every ERC-20 `Approval` where `owner == hook`:** exactly one — to Permit2 (∞). No rogue spender.
- **Every POSM `ApprovalForAll` where `owner == hook`:** none. Plus `getApproved(#356052) == 0`.
- **Who burns PRISM to `0xdEaD`:** only the hook's own fee-burn and swap-routed buy-and-burns
  (the "Spectrum buy-and-burn" mentioned in comments operates purely by swapping to the sink; **no
  dedicated privileged contract exists** for it in the graph).
- **Top non-user PRISM holders:** the locked migration vault (742) and the pool reserve in the
  PoolManager (200.6) — both mapped. The largest user holder is EOA `0xfe507be…` (228 PRISM, a named
  snapshot whale). Several mid-size "contract" holders are in fact **EIP-7702-delegated EOAs**
  (smart-account wallets, e.g. one delegated to MetaMask's `0x7702cb…` delegator) — holders, not
  authorities.

No separate contract holds mint/move/drain authority over PRISM or the pool.

---

## 5. Live reality snapshot

Selected live values (full set in `onchain/live-state.json`):

- `seeded = true`, `forfeitNextCollection = false`, `totalShares = 3844`, `hookPositionTokenId = 356052`
- Pool `poolId = 0x30850e19…7146`; `slot0`: tick `10551`, `lpFee 1%`, `protocolFee 0`; active
  liquidity `188.43e18` (hook's own position is `58.06e18` → **external LPs are present in the pool**)
- Balances (PRISM): hook `13.25`, migration vault `742.40` (of 4454.68 minted), `0xdEaD` `8.70`, pool
  reserve `200.61`. Hook ETH balance `3.15 ETH`.
- Fee accumulators both non-zero (fees are actively distributing).

**Pool vs. its claim:** GeckoTerminal reports ~$305k TVL. On-chain, the authoritative PRISM reserve is
**200.61 PRISM**; the ETH side cannot be isolated from the v4 singleton via `balanceOf` (the
PoolManager holds 46,362 ETH across all pools), but the value is order-of-magnitude consistent with
the reported TVL at the current price. The pool is genuine and singular: its `poolKey` matches
`_hostKey()` exactly, it is registered in the canonical PoolManager, and `beforeInitialize` provably
allowed only `seed()` to initialize it.

---

## 6. Building-block integrity (surroundings check)

Independently cross-checked (a second set of agents fetched the known-good originals and diffed):

- **Canonical infra — all match the official deployments, no look-alikes.** PoolManager
  `0x0000…4444c5…08A90`, PositionManager `0xbD21…64ee9e`, Permit2 `0x0000…22D473…78BA3`, and StateView
  `0x7ffe…97227` each equal the addresses published on Uniswap's official v4 deployments page
  (developers.uniswap.org) and carry the Etherscan official labels. Identity is established by address;
  codehashes are recorded in `onchain/live-state.json`.
- **Bundled solady is byte-for-byte identical to upstream.** `Ownable.sol`, `ReentrancyGuard.sol`, and
  `ERC20.sol` shipped in the verified source match `Vectorized/solady` main by SHA-256 and `diff` (zero
  differences). No hidden second owner, no extra mint path, no allowance/skim tampering.
- **Bundled v4-core libraries + BaseHook are byte-for-byte / semantically identical to upstream.**
  `Hooks.sol`, `TransientStateLibrary.sol`, and `Currency.sol` diff clean against `Uniswap/v4-core`;
  `BaseHook.sol` is equivalent to `Uniswap/v4-periphery` `BaseHook`. Hook-permission validation
  (`validateHookPermissions`, the flag-bit math) and `Currency.transfer` are intact — no recipient/
  selector/value redirection, no value leak.

**Conclusion: no quietly-altered building block.** The shared code is trusted-original; the only bespoke
code is the four Prism contracts.

## 7. Gaps / blind spots — where the audit is blind, and what each might hide

Nothing load-bearing for the authority analysis is unresolved. The residual gaps are recorded honestly
so the next step knows exactly where its own vision stops:

| # | Unresolved item | What it might be hiding | Assessment |
|---|---|---|---|
| 1 | **The bespoke fee-accounting math is not verified for correctness here** (out of scope for a mapping step) | Reflection/accrual bug classes: double-claim, rounding drift, stale `pendingFees`, anti-JIT bypass, realign edge cases | **This is the primary target for the next step**, not a coverage gap — the code is fully in-hand under `contracts/target/` |
| 2 | **Pool ETH reserve not isolatable** via `balanceOf` (v4 singleton commingles 46,362 ETH across all pools) | The exact ETH side of TVL | Low — PRISM reserve (200.61) is authoritative; ETH side is derivable from pool math if the audit needs a precise figure |
| 3 | **External LP identities not enumerated** (pool liquidity 188e18 > hook's 58e18) | Third-party LPs in the pool | None for authority — external LPs can only add/withdraw their *own* liquidity; they hold no power over PRISM |
| 4 | **One unverified ERC-20 spender** `0xf9280799c85d376e0425f6fb38e4a674e8bedb56` (61 holder approvals) | A router/MEV contract of unknown source | Low — it is a *holder-granted* approval; it can only move the approving holders' own PRISM, never the protocol's. Bytecode-only until someone verifies it |
| 5 | **Aggregator behind a proxy** `0x4313c378…` (`TransparentUpgradeableProxy` → impl `0xa6f8059c…`), approved by some holders | Its own admin could upgrade the implementation | Low — same as #4: a holder-granted approval; the proxy's admin affects only users who approved *it*, not PRISM or the pool |
| 6 | **The deployer key `0xfe76…f110` still exists** (an EOA) | A single private key that once held full control | Its on-chain powers are **spent** (owner renounced, `setToken` locked). It can trade/LP like anyone, but controls nothing over PRISM. Worth noting only because the key is not destroyed |
| 7 | **Systemic Uniswap governance** (PoolManager owner timelock `0x1a9C…35BC` + protocolFeeController `0x89A5…51dB`) | Ability to switch on a ≤0.1% protocol fee on this pool | Bounded and systemic (applies to every v4 pool); currently 0. Cannot mint or drain PRISM |
| 8 | **Migration merkle-tree contents not enumerated** | A distribution-fairness question — the tree could over-allocate or route to insiders | Bounded entirely by the vault's own reserve (742.40 PRISM unclaimed); cannot reach pool funds, the locked LP, or other holders. `merkleRoot` is immutable and `setToken` is dead |
| 9 | **"Spectrum buy-and-burn" is a negative finding** (no dedicated privileged contract found) | An off-chain keeper/unlisted contract doing the buy-and-burn | Even if one exists it would only be a holder-level swapper: the token grants no minter/exemption role, so it cannot be a protocol authority |

### Independent completeness pass — outcome
An adversarial critic re-ran the reality layer from scratch and returned **`mapComplete: true` — no
contract or authority able to mint, move, or drain PRISM or the locked LP was left un-mapped.** It
independently re-confirmed on-chain: the codehashes above, `owner()=0x0` (renounced), `seeded=true`,
migration `tokenFinal=true` / `token=hook` (`setToken` permanently dead), the hook address encoding
exactly `beforeInitialize|afterSwap` (`0x2040`) and no other callback, and — decisively — that **the
hook has no source path that transfers the position NFT or decreases its liquidity by a nonzero
amount** (its only `modifyLiquidities` calls are the spent seed-mint and `pokeFees` with a hardcoded
`liquidity = 0`), so the hook's *principal* is immovable at the code level. Two refinements it added
are worth carrying forward:

- **Scope of "LP locked":** it is the **hook's own seeded position `#356052`** (58.06e18) that is
  permanently locked — *not* the whole pool. The ~130e18 of external-LP liquidity is freely
  withdrawable by those LPs, and swap-driven reserves/price move normally. Only Prism's principal is
  locked; pool depth is not.
- **Permit2→POSM allowance:** its safety is not merely asserted — POSM's codehash matches the official
  canonical deployment, whose `_pay` binds the payer to `_msgSender()`, and actual exposure is further
  bounded by the hook's *live* PRISM balance (~13.25), not the 4454 allowance ceiling. (An audit should
  still re-walk `_pay` for the exact deployed POSM version rather than inherit the assumption.)

*(Read-only note: Uniswap v4 `StateView` `0x7ffe…97227` appears only in the reading tooling for this
report; it is a permissionless view with no authority over any pool and is not a dependency of the
target.)*

---

## Appendix — addresses & method

**Every address in the graph** (see `onchain/live-state.json` for codehashes and full state):

```
Target      PrismHookV2        0xcf4d29f14cc585ddd1167f956092852af844e040   (renounced, immutable)
Downstream  PrismMirror        0xC1E66f065eE0960e2eE4E1d7C1B3b48A9972bacC
            PrismMigration      0xdF0A7EC235Fb104E5B3e7426DA7709186A809d47   (locked, no sweep)
            v4 PoolManager      0x000000000004444c5dc75cB358380D2e3dE08A90   (canonical)
            v4 PositionManager  0xbD216513d74C8cf14cf4747E6AaA6420Ff64ee9e   (canonical)
            Permit2             0x000000000022D473030F116dDEE9F6B43aC78BA3   (canonical)
            BURN_SINK           0x000000000000000000000000000000000000dEaD   (inert)
Upstream    Deployer EOA        0xfe76f05a01163e5c90329a0d1a2c8e389fd0f110   (powers spent)
            Uniswap gov timelock 0x1a9C8182C09F50C8318d769245beA52c32BE35BC  (systemic)
            protocolFeeController 0x89A5D5bF00a27D55c02951E49078a5C5771051dB (systemic)
```

**Method.** Verified source pulled via Etherscan V2 (chainid 1); live state read directly from mainnet
(`eth_call` / `eth_getStorageAt` / `eth_getBalance` / `eth_getLogs`) — code describes intent, chain
describes reality, and reality is what is recorded above. Proxy status confirmed for every node
(none are proxies). Building blocks diffed against known-good upstream. This step deliberately makes
**no exploitability judgment.**

