# Wisp — Spec

> A consumer crypto app where the blockchain disappears. One login, one balance, zero gas, zero seed phrases — powered by Particle Network Universal Accounts in EIP-7702 mode, with an autonomous agent that moves money for you across chains. Built to run, and pay, on Arbitrum.

**Status:** Draft for async senior review. **Audience:** senior builder reviewing architecture before the build starts (hackathon kickoff Jun 22, 2026).

This repo focuses on **Wisp's unique layer**. The LLM agent runtime (tool-calling + planning), the pluggable on-chain execution adapter, and the wallet/account-abstraction adapter are the **shared agentic-EVM core described in [`CORE.md`](./CORE.md)** (authored separately, reused across Conatus / Conclave / Wisp). This spec does **not** redesign the core; it specifies the Particle Universal Accounts + EIP-7702 integration, the Arbitrum deployment, and the consumer-UX surface that sit on top of it.

---

## 1. Hackathon context

**UXmaxx Hackathon (Encode Club)** — online, 6 weeks.

| | |
|---|---|
| Kickoff | **Jun 22, 2026** |
| Project-outline milestone | **Jun 29, 2026** |
| Judging | Week 5 |
| Finale | ~early Aug 2026 |

**Prize pool ($15K+, STACKABLE — one project can win several):**

- **Universal Accounts Track (Particle Network)** — 1st **$2.5K** / 2nd $2K / 3rd $1.5K. *Primary target.*
- **General Track** — 1st $2K / 2nd $1.2K / 3rd $0.8K. Subtracks: **ZeroDev $500**, **Openfort $100**.
- **Arbitrum "Road to Open House London" bounty — $2K** (must deploy on Arbitrum). *Secondary target.*
- **Magic Labs bonus — $500** (use Magic embedded wallets). *Tertiary target.*

**Judging — Universal Accounts track (what we optimize for):**

| Criterion | Weight | How Wisp wins it |
|---|---:|---|
| **UX excellence** | **40%** | No chain picker, no gas prompt, no seed phrase, no network-switch modal. The agent does the work; the user sees one balance and plain-English actions. |
| **Prominent + innovative use of Universal Accounts + EIP-7702** | **30%** | UA is the *spine* — unified balance, cross-chain execution, gas in any token. 7702 upgrades the user's *existing* embedded EOA in place (no new address, no migration). Innovation: an **autonomous agent** driving UA transactions. |
| **Adoption potential** | **20%** | A vertical real users want (see Concept). Works on day one with a social login. |
| **Technical quality** | **10%** | Typed core, real paymaster/gas abstraction, deterministic agent tool-calls, tests on the money path. |

**Stacking thesis (why this single build qualifies for 4 prizes at once):** Particle's EIP-7702 mode officially supports **Arbitrum** as a settlement chain (Particle lists Ethereum, **Arbitrum**, Base, Optimism, Polygon, BNB Chain, Sonic, Berachain). So the *same* Universal Accounts transaction can be **routed to land on Arbitrum** — satisfying the UA track *and* the Arbitrum "deploy on Arbitrum" bounty with one architecture. Use **Magic** as the embedded-wallet/social-login signer behind the UA → claims the Magic $500 bonus. Wire the agent's account-abstraction adapter to also run a **ZeroDev** 7702 kernel path (documented, demoable) → ZeroDev $500 subtrack. (See §5 and the Submission checklist for exactly what each prize requires.)

---

## 2. Problem & target user

**Problem.** Crypto's UX tax is still brutal for normal people: pick the right chain, hold the right gas token *on that chain*, sign a seed phrase you must never lose, bridge to move value, approve, switch networks, repeat. Each step is a drop-off point. "Self-custody" today means "be your own sysadmin."

**Who we're building for.** A consumer who wants an *outcome* ("pay this person," "grow my idle stablecoins," "buy this") and does not care — should never *have* to care — which chain it happens on or where their gas comes from. They log in with email/Google. They see one dollar balance. They ask for a thing. It happens.

**The gap Wisp closes.** Chain abstraction (Particle UA) removes *chains, gas, and bridging*. EIP-7702 removes *the second wallet* — the user's existing embedded EOA becomes the smart account in place. An **agent** removes *the remaining decisions* — it plans and executes the multi-step on-chain work the user would otherwise have to think through. The blockchain becomes a Wisp: present, doing the work, invisible.

---

## 3. Concept

### Recommended build — **Wisp: an autonomous "money concierge" with invisible cross-chain payments**

A chat-first consumer app. The user types or taps an intent in plain language; an LLM agent plans it, then executes it on-chain through a Universal Account. The user never sees a chain, a gas dialog, or a seed phrase. Three flagship intents for the MVP:

1. **"Pay $20 to @alex."** Agent resolves the recipient, checks the unified balance, and sends — pulling value from wherever the user holds it (USDC on Base, ETH on Arbitrum, SOL — Particle aggregates it), **landing the payment on Arbitrum**, gas paid in the user's own tokens via UA's `universalGas`. One tap to confirm. No "which chain?", no "you need ETH for gas."
2. **"Put my idle cash to work."** Agent reads the unified balance, proposes a single yield action (deposit idle stablecoins into one whitelisted Arbitrum vault), shows expected APY and the all-in cost in dollars, and on approval executes it as one Universal Transaction. Withdraw is symmetric.
3. **"What do I have / what happened?"** Agent answers from the unified balance + a plain-English activity feed (no hashes, no chain logos unless the user expands "details").

**Why this concept wins the rubric.** It is *all UX* (40%): the agent is the interface, and the hardest crypto frictions are gone. UA + 7702 are *load-bearing and prominent* (30%): every action is a Universal Transaction on a 7702-upgraded account. It maps directly to **Arbitrum's own published example idea — "an AI app where onchain payments are invisible"** — which is the explicit dual-purpose hook (§6). And it's senior-credible: the builder's edge is agentic systems, so the differentiator is the autonomy layer, not a CRUD wallet.

**The agentic + Arbitrum angle (deliberate).** Beyond payments, intent #2's "money concierge" is a light **agentic-RWA / autonomous-treasury** story — an agent that custodies an outcome and acts on Arbitrum on the user's behalf. That framing is what scores at Arbitrum Open House London (§6), so we build it as a first-class (if narrow) MVP feature, not a bolt-on.

### Brief alternatives (documented, not chosen)

- **Wisp Tips — invisible creator tipping.** A "tip" button on any creator profile; one tap sends a micro-payment from the unified balance, gasless, lands on Arbitrum. Smaller surface, very demoable, weaker on the "innovative use" axis (no agent). Good fallback if agent scope slips.
- **Wisp Agent Wallet for AI commerce.** An agent with a spend policy that autonomously pays for API/usage (x402-style) across chains. Strongest "agentic-RWA" Arbitrum story, but highest risk in 6 weeks (policy engine + safety). Hold as a stretch / post-hackathon direction.

---

## 4. MVP features (YAGNI-tight)

In scope:

1. **Social login → embedded EOA** (Magic, or Particle AuthKit social) — no seed phrase shown, ever.
2. **EIP-7702 upgrade of that EOA → Universal Account**, in place, on first action per chain.
3. **Unified balance** in USD across chains (one number; expandable breakdown).
4. **Agent chat surface** (the shared core's runtime) with exactly **3 tools**: `pay`, `deposit_yield` (+ `withdraw_yield`), `read_portfolio`. Each tool returns a *proposed* Universal Transaction for one-tap human confirmation.
5. **Cross-chain payment** executed as a Universal Transaction, **settling on Arbitrum**, **gas abstracted** (paid in the user's tokens via `universalGas`).
6. **One whitelisted Arbitrum yield action** (deposit/withdraw a single stablecoin vault).
7. **Plain-English activity feed** with optional "details" disclosure (explorer link, chain) — invisible by default.

Explicitly **out** for MVP (see Non-goals): multiple verticals, arbitrary token swaps UI, fiat on-ramp, multi-vault optimization, autonomous (unattended) execution, mobile-native app.

---

## 5. Architecture

### 5.1 Layering

```
┌─────────────────────────────────────────────────────────────┐
│  Wisp consumer UX  (Next.js 15 App Router + Tailwind)        │  ← this repo
│  chat surface · unified-balance view · 1-tap confirm · feed  │
├─────────────────────────────────────────────────────────────┤
│  Agent runtime (LLM tool-calling + planning)                 │  ← CORE.md
│  tools: pay · deposit_yield · withdraw_yield · read_portfolio │
├──────────────────────────┬──────────────────────────────────┤
│  On-chain exec adapter    │  Wallet / AA adapter             │  ← CORE.md (interfaces)
│  (Wisp impl: Particle UA) │  (Wisp impl: Magic EOA + 7702)   │  ← this repo provides impls
├──────────────────────────┴──────────────────────────────────┤
│  Particle Universal Accounts (EIP-7702 mode)                 │
│  unified balance · cross-chain routing · gas in any token    │
│        ↳ settlement chain: ARBITRUM ONE / SEPOLIA            │
└─────────────────────────────────────────────────────────────┘
```

**Boundary contract with CORE.md.** The core defines two interfaces; Wisp ships the implementations:
- `ExecutionAdapter` → **`ParticleUAExecutionAdapter`** (wraps `UniversalAccount.createUniversalTransaction` / `sendTransaction`).
- `WalletAdapter` → **`MagicEip7702WalletAdapter`** (Magic embedded EOA as owner/signer; supplies the 7702 authorization). A second **`ZeroDevEip7702WalletAdapter`** exists for the ZeroDev subtrack (§5.6).

The agent core stays chain- and provider-agnostic; swapping Wisp's adapters for Conatus/Conclave's is a config change, not a rewrite. **Do not modify the core's interfaces here** — if a method is missing, flag it for the CORE.md author.

### 5.2 Universal Accounts — the spine

Package (verified): **`@particle-network/universal-account-sdk@^1.0.24`**, social login via **`@particle-network/authkit`**, signer/util via **`ethers@^6`**.

Initialize the UA from the embedded EOA (only the owner address is needed at construction):

```ts
import { UniversalAccount, CHAIN_ID, SUPPORTED_TOKEN_TYPE } from "@particle-network/universal-account-sdk";

const ua = new UniversalAccount({
  projectId:        process.env.NEXT_PUBLIC_PARTICLE_PROJECT_ID!,
  projectClientKey: process.env.NEXT_PUBLIC_PARTICLE_CLIENT_KEY!,
  projectAppUuid:   process.env.NEXT_PUBLIC_PARTICLE_APP_ID!,
  ownerAddress:     embeddedEoaAddress,        // from Magic / AuthKit
  smartAccountOptions: { useEIP7702: true, ownerAddress: embeddedEoaAddress }, // 7702 mode
  tradeConfig: { slippageBps: 100, universalGas: true },                       // gas in user's own tokens
});
```

- **Unified balance:** `const assets = await ua.getPrimaryAssets();` → `assets.totalAmountInUSD` plus per-token breakdown. This is the single dollar number the UI shows.
- **Smart-account addresses:** `const opts = await ua.getSmartAccountOptions();` → `opts.smartAccountAddress` (EVM), `opts.solanaSmartAccountAddress`.
- **Payment / arbitrary call (lands on Arbitrum):**

  ```ts
  const tx = await ua.createUniversalTransaction({
    chainId: CHAIN_ID.ARBITRUM_MAINNET_ONE,          // settle on Arbitrum → satisfies the bounty
    expectTokens: [{ type: SUPPORTED_TOKEN_TYPE.USDC, amount: "20" }], // value sourced from anywhere
    transactions: [{ to: recipient, data: "0x", value: "0" }],
  });
  const signature = await provider.signMessage(tx.rootHash);          // Magic / AuthKit provider
  const res = await ua.sendTransaction(tx, signature /*, authorizations */);
  ```

- **Simple transfer:** `ua.createTransferTransaction({ token: { chainId, address }, amount, receiver })` for the plain "pay" path; same sign-`rootHash` → `sendTransaction` flow.

> Source surface verified against the official web quickstart and how-to pages (see References). The exact `CHAIN_ID` member name for Arbitrum One is confirmed during Day-1 setup by logging the `CHAIN_ID` enum from the installed SDK; the quickstart demonstrates `CHAIN_ID.BASE_MAINNET` and the transfer how-to demonstrates `CHAIN_ID.ARBITRUM_MAINNET_ONE`.

### 5.3 EIP-7702 mode — the "no second wallet" trick

The 7702 path upgrades the user's *existing* embedded EOA into the smart account **in place** — no new address, no asset migration. Per Particle's reference demo, the first transaction *per chain* returns a userOp that needs a 7702 authorization; subsequent txs on that chain skip it. The loop (verified against Particle's `universal-accounts-7702` reference, stack: Next 15.5.7, React 19, `@privy-io/react-auth@^3.10.2`, `ethers@^6.16.0`, `@lifi/sdk@^3.15.4` for routing):

```ts
// pseudocode of the per-userOp authorization step (lib/eip7702.ts in the reference)
for (const userOp of tx.userOps) {
  if (userOp.eip7702Auth && !userOp.eip7702Delegated) {
    const auth = await signAuthorization({          // provider-specific hook
      contractAddress: userOp.eip7702Auth.address,
      chainId:         userOp.eip7702Auth.chainId,
      nonce:           userOp.eip7702Auth.nonce,
    });
    authorizations.push(auth);
  }
}
const res = await ua.sendTransaction(tx, signature, authorizations);
```

- Particle's reference uses **Privy**'s `useSign7702Authorization`. Wisp uses **Magic** as the signer instead (§5.4); the *shape* (sign an authorization, attach to `sendTransaction`) is identical, so the `WalletAdapter` interface hides which provider produces the authorization.
- **7702 is officially supported on Arbitrum by Particle** (Ethereum, **Arbitrum**, Base, Optimism, Polygon, BNB Chain, Sonic, Berachain) — this is precisely why one transaction satisfies both the UA track and the Arbitrum bounty.

### 5.4 Embedded wallet & social login — Magic (claims the $500 bonus)

Packages (verified): **`magic-sdk`** (browser, v33.x) for login + provider; **`@magic-sdk/admin`** (v2.x) server-side for DID-token verification on the API route.

- User logs in (email/OAuth) → Magic issues a DID token; the backend verifies it with `@magic-sdk/admin` and reads the EOA `public_address`.
- That `public_address` becomes `ownerAddress` for the UA.
- Signing the UA `rootHash` and the 7702 authorization goes through Magic's provider (`personalSign` / EIP-1193). The `MagicEip7702WalletAdapter` implements the core's `WalletAdapter` around this.
- **Fallback signer:** Particle **AuthKit** (`@particle-network/authkit`, hooks `useConnect`/`useEthereum`) is the drop-in alternative the official quickstart uses. We keep AuthKit wired behind the same adapter interface so the build is never blocked on one provider — but **Magic is the default** to claim the bonus.

### 5.5 Gasless — gas in the user's own tokens

No native-gas prompt anywhere in the UX. UA's `universalGas: true` lets fees be paid from the user's existing tokens (USDC/USDT/etc.) regardless of settlement chain; the user never has to "go get ETH on Arbitrum." This is the single most visible UX win and is enabled purely by the `tradeConfig` flag above — no separate paymaster wiring for the UA path.

### 5.6 Agent layer (via CORE.md) and the ZeroDev subtrack

- **Agent runtime** = CORE.md's LLM tool-calling + planner. Wisp registers 3–4 tools (§4). Each tool is a thin function that (a) reads state via `ParticleUAExecutionAdapter.getPrimaryAssets`, (b) **builds a Universal Transaction but does not send it**, and (c) returns a human-readable preview. **Execution requires explicit user confirmation** — the agent proposes, the human approves. This keeps "autonomy" safe for a consumer money app and is a clean story for the judges.
- **ZeroDev path ($500 subtrack):** ZeroDev ships a 7702 kernel (`@zerodev/sdk` + `@zerodev/ecdsa-validator`, viem-based; quickstart at docs.zerodev.app/sdk/getting-started/quickstart-7702). We implement `ZeroDevEip7702WalletAdapter` as an *alternative* AA path the agent can target for a self-contained "send on Arbitrum via ZeroDev 7702 + gas sponsorship" demo. Scoped as a secondary adapter so it never blocks the primary UA flow.
- **Openfort ($100 subtrack):** lowest priority; Openfort's Delegator Account is a production 7702 smart-EOA exposed over an EIP-1193 provider. If time allows, a thin `OpenfortEip7702WalletAdapter` is the same shape as the others. Flagged as optional in the plan.

### 5.7 Reference stack (this repo)

- **Frontend/runtime:** Next.js 15 (App Router) + React 19 + TypeScript (strict) + Tailwind. Matches Particle's reference stack and the builder's strengths.
- **Chain libs:** `ethers@^6` (Particle UA path); `viem` only inside the ZeroDev adapter.
- **Agent:** per CORE.md. LLM provider via env var; no keys in repo.
- **Deploy:** Vercel for the app; Arbitrum One (mainnet) + Arbitrum Sepolia (testnet) for on-chain settlement.

### 5.8 Network parameters (verified)

| Network | Chain ID | RPC | Explorer | Gas token |
|---|---:|---|---|---|
| Arbitrum One (mainnet) | **42161** | `https://arb1.arbitrum.io/rpc` | `https://arbiscan.io` | ETH |
| Arbitrum Sepolia (testnet) | **421614** | `https://sepolia-rollup.arbitrum.io/rpc` | `https://sepolia.arbiscan.io` | ETH |

Arbitrum is **EVM-equivalent**, so the whitelisted vault and any helper contract deploy with a standard EVM toolchain; no Stylus/Rust required for the MVP. Testnet ETH: bridge Sepolia ETH via the Arbitrum bridge.

### 5.9 Secrets & config (public repo — env-var references only)

Never commit keys. `.env.example` enumerates names; real values live in the local `.env` / Vercel project env. Required:

```
# Particle (Universal Accounts) — public-prefixed because used client-side
NEXT_PUBLIC_PARTICLE_PROJECT_ID=
NEXT_PUBLIC_PARTICLE_CLIENT_KEY=
NEXT_PUBLIC_PARTICLE_APP_ID=
# Magic (embedded wallet / social login)
NEXT_PUBLIC_MAGIC_PUBLISHABLE_KEY=
MAGIC_SECRET_KEY=                 # server-only, for @magic-sdk/admin DID verification
# Agent LLM provider (per CORE.md) — server-only
LLM_API_KEY=
# Settlement
NEXT_PUBLIC_DEFAULT_CHAIN_ID=42161
ARBITRUM_RPC_URL=https://arb1.arbitrum.io/rpc
ARBITRUM_SEPOLIA_RPC_URL=https://sepolia-rollup.arbitrum.io/rpc
# Optional subtrack adapters
ZERODEV_PROJECT_ID=
OPENFORT_PUBLISHABLE_KEY=
OPENFORT_SECRET_KEY=
```

`NEXT_PUBLIC_*` values are publishable client keys by design; the only true secrets (`MAGIC_SECRET_KEY`, `LLM_API_KEY`, `OPENFORT_SECRET_KEY`) are server-side and never shipped to the browser.

---

## 6. Dual-purpose note — also fits **Arbitrum Open House London**

The $2K UXmaxx Arbitrum bounty is the "Road to" feeder for the **Arbitrum Open House London Founder House (Jul 10–12, 2026)** and its separate buildathon. Wisp is **designed from day one to be submittable to both** with no architectural fork:

- **Already deploys on Arbitrum.** Settlement chain is Arbitrum One / Sepolia (§5.8); the UA `chainId` targets Arbitrum. The Open House track requires deploying on **Arbitrum or Robinhood Chain** — we satisfy the Arbitrum option natively.
- **Hits Arbitrum's own example idea.** "An AI app where onchain payments are invisible" is a published Arbitrum example prompt — that is *literally* Wisp's one-liner.
- **Agentic-RWA scoring angle.** Intent #2 (the "money concierge" / autonomous-treasury-on-Arbitrum action) is the agentic-RWA narrative that scores at Open House. We keep it a first-class MVP feature precisely so the London submission needs only a re-pitch, not a re-build.
- **Timing works.** UXmaxx kickoff Jun 22 → a working Arbitrum demo well before the Jul 10–12 Founder House; the same artifact can be carried into London.

**Action for review:** confirm the London buildathon's exact submission window and whether it accepts a project already entered in UXmaxx (dual-submission policy). Flagged in Risks.

---

## 7. Non-goals

- **No multi-vertical scope.** One vertical (money concierge / payments). No gaming, no trading desk, no NFT mint in the MVP.
- **No unattended autonomy.** The agent *proposes*; a human *confirms* every value-moving action. No background spending in v1 (that's the deliberately-deferred "Agent Wallet" alternative).
- **No custom token-swap UI / DEX aggregator UI.** Routing is delegated to UA; we don't rebuild it.
- **No fiat on-ramp / KYC** in the hackathon scope.
- **No new smart-account contracts.** We use Particle's / ZeroDev's / Openfort's audited 7702 delegators — we do not write our own account contract.
- **No native mobile app.** Responsive web only.
- **No multi-chain settlement matrix.** Arbitrum is the settlement target for the MVP (value can be *sourced* from any chain via UA; it *lands* on Arbitrum).
- **We do not redesign or fork the agentic-EVM core** (CORE.md). Wisp only supplies adapter implementations and the UX.

---

## 8. Risks & unknowns

| # | Risk / unknown | Impact | Mitigation |
|---|---|---|---|
| 1 | Exact `CHAIN_ID` member for Arbitrum One in SDK `^1.0.24` (`ARBITRUM_MAINNET_ONE` vs `ARBITRUM_ONE`). | Low | Day-1: `console.log(CHAIN_ID)` against installed pkg; pin the real member. Both transfer-how-to and quickstart confirm an Arbitrum member exists. |
| 2 | Particle Universal Accounts **V2 upgrade** is in progress (docs note a migration requiring users to withdraw funds before the new version). | Med | Pin SDK version; do all dev/demo on **testnet**; re-verify the SDK surface on Day 1 and re-pin if V2 ships mid-hackathon. |
| 3 | 7702 authorization signing with **Magic** (reference uses Privy's `useSign7702Authorization`). Magic's exact 7702-authorization API must be confirmed. | Med | Hide behind `WalletAdapter`. If Magic lacks a first-class 7702-auth hook at build time, keep **AuthKit/Privy** as the signer for the 7702 step and still surface Magic for *login* to claim the bonus — confirm Magic's bonus criteria accept login-only usage. |
| 4 | Gas-abstraction (`universalGas`) coverage/limits on Arbitrum for the specific tokens we demo. | Med | Test the exact token→Arbitrum path early; have a funded fallback token; never show a raw gas prompt. |
| 5 | Agent over-acting on a money app (wrong recipient/amount). | High | Tools never auto-send; explicit human confirm with a plain-English preview + amount + recipient; hard allowlist for the yield vault; spend ceiling per action. |
| 6 | Mainnet cost during demo (real value on Arbitrum One). | Low/Med | Record the canonical demo on **Arbitrum Sepolia**; do a single small **mainnet** tx for the "real deployment" proof required by the bounty. |
| 7 | Stacking-eligibility rules (can one project truly claim UA + Arbitrum + Magic + a subtrack simultaneously?). | Med | Confirm with Encode/Particle/Arbitrum organizers in week 1; the prize description says stackable — get it in writing. |
| 8 | London buildathon dual-submission policy + window. | Med | Confirm before week 4 (§6). |
| 9 | LLM latency/cost making "invisible UX" feel slow. | Med | Cache balance reads; stream agent responses; keep tool set tiny (3–4); pre-warm. |
| 10 | WebFetch-derived code snippets may differ slightly from the exact installed API. | Low | Treat every snippet as *shape, not gospel*; verify against the installed package + official docs on Day 1 before building on it. |

---

## 9. Submission checklist (per prize — what "done" means)

**Universal Accounts Track (primary):**
- [ ] App uses `@particle-network/universal-account-sdk` with `smartAccountOptions.useEIP7702 = true`.
- [ ] UA is *prominent*: unified USD balance shown; every value action is a Universal Transaction.
- [ ] Demonstrably no chain picker, no gas prompt, no seed phrase in the user flow (this is the 40% UX axis).
- [ ] Innovation called out: autonomous agent drives the UA transactions.
- [ ] Demo video + public repo + written submission articulating the UA + 7702 usage.

**Arbitrum "Road to Open House London" bounty ($2K):**
- [ ] At least one real transaction **settles on Arbitrum** (Sepolia for the recorded demo; one small **Arbitrum One mainnet** tx as deployment proof).
- [ ] Any helper/vault contract (if used) deployed to Arbitrum, address + Arbiscan link in README.
- [ ] Pitch frames the "invisible onchain payments / agentic" angle (matches Arbitrum's example idea).

**Magic Labs bonus ($500):**
- [ ] Magic embedded wallet (`magic-sdk` + `@magic-sdk/admin`) is the login/signer; documented in README.
- [ ] Confirm whether bonus requires Magic as *signer* or login-only (Risk #3).

**ZeroDev subtrack ($500):**
- [ ] `ZeroDevEip7702WalletAdapter` demoable: a send on Arbitrum via ZeroDev 7702 kernel with gas sponsorship.

**Openfort subtrack ($100, optional):**
- [ ] `OpenfortEip7702WalletAdapter` present + a minimal demo, *if* time allows.

**General hygiene:**
- [ ] Public repo, no secrets (only `.env.example` with names), MIT/Apache license, clear README + architecture diagram + demo video, "you keep full IP" noted.

---

## 10. References (docs used to ground this spec)

- Particle Universal Accounts — overview: https://developers.particle.network/universal-accounts/cha/overview
- Particle UA — web quickstart (AuthKit + UA, `createUniversalTransaction`, `getPrimaryAssets`, `getSmartAccountOptions`, `CHAIN_ID`, `SUPPORTED_TOKEN_TYPE`): https://developers.particle.network/universal-accounts/cha/web-quickstart
- Particle UA — provider / init how-to: https://developers.particle.network/universal-accounts/cha/how-to/provider
- Particle UA — deposit flow how-to: https://developers.particle.network/universal-accounts/cha/how-to/deposit-flow
- Particle UA — Magic embedded wallet how-to (`ownerAddress` from Magic `public_address`, sign `rootHash`): https://developers.particle.network/universal-accounts/cha/how-to/ua-magic
- Particle — EIP-7702 announcement (7702 mode, Magic/Privy/Dynamic, supported chains incl. Arbitrum): https://blog.particle.network/eip-7702/
- Particle — EIP-7702 + UA reference demo (stack + per-userOp `eip7702Auth`/`eip7702Delegated` + `sendTransaction(tx, sig, authorizations)`): https://github.com/Particle-Network/universal-accounts-7702
- `@particle-network/universal-account-sdk` on npm: https://www.npmjs.com/package/@particle-network/universal-account-sdk
- Arbitrum — chain info (chain IDs, RPCs, explorers): https://docs.arbitrum.io/for-devs/dev-tools-and-resources/chain-info
- Arbitrum — Solidity quickstart (deploy to Arbitrum Sepolia): https://docs.arbitrum.io/build-decentralized-apps/quickstart-solidity-remix
- Arbitrum — RPC endpoints/providers: https://docs.arbitrum.io/build-decentralized-apps/reference/node-providers
- ZeroDev — EIP-7702 quickstart (`@zerodev/sdk`, `@zerodev/ecdsa-validator`, viem): https://docs.zerodev.app/sdk/getting-started/quickstart-7702
- ZeroDev — 7702 examples: https://7702.zerodev.app/
- Magic — `magic-sdk` (browser): https://www.npmjs.com/package/magic-sdk
- Magic — `@magic-sdk/admin` (server DID verification): https://www.npmjs.com/package/@magic-sdk/admin
- Openfort — embedded wallet w/ smart accounts: https://www.openfort.io/embedded-wallet
- Openfort — Delegator Account (production 7702 smart EOA): https://www.openfort.io/blog/openfort-delegator-account-7702

> See **[`CORE.md`](./CORE.md)** for the shared agentic-EVM core (LLM agent runtime, `ExecutionAdapter`, `WalletAdapter`). This spec implements those adapters for Particle UA + Magic/ZeroDev/Openfort and adds the consumer-UX surface.
