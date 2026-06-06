# Wisp — Plan

Build plan for the **UXmaxx Hackathon (Encode Club)** — 6 weeks, kickoff **Jun 22, 2026**, outline milestone **Jun 29**, judging week 5, finale ~early Aug. See [`SPEC.md`](./SPEC.md) for the architecture and [`CORE.md`](./CORE.md) for the shared agentic-EVM core.

**Feasibility verdict up front:** *comfortable runway.* The hard parts are pre-solved by SDKs — Particle UA gives chain abstraction + gasless out of the box, EIP-7702 + Magic give the walletless login, and the agent runtime is the reusable core (already built for the campaign). The genuinely new code in this repo is **two adapter implementations + one consumer UX + one whitelisted yield action**. That is a 2–3 week core build with 3+ weeks of slack for polish (the 40%-weighted UX axis), the ZeroDev/Openfort stacking adapters, and demo production. Primary risk is *coordination* (V2 SDK migration, Magic's 7702-auth API, stacking eligibility), not engineering volume — so the plan front-loads verification in Week 1.

---

## Setup (Day 0–1, before/at kickoff)

**Accounts & keys** (store real values in local `.env` / Vercel env — never in the repo):
- [ ] Particle dashboard → create project → grab `PROJECT_ID`, `CLIENT_KEY`, `APP_ID`.
- [ ] Magic dashboard → publishable key + secret key.
- [ ] LLM provider key for the agent (per CORE.md).
- [ ] (Optional) ZeroDev project ID; Openfort keys.
- [ ] Arbitrum Sepolia test ETH (bridge Sepolia ETH via the Arbitrum bridge); a tiny amount of Arbitrum One ETH for the single mainnet proof tx.

**Repo scaffold:**
- [ ] Next.js 15 (App Router) + TS strict + Tailwind. Mirror Particle's reference stack (Next 15.5.7 / React 19 / ethers ^6.16.0) to stay on a known-good combo.
- [ ] Add deps: `@particle-network/universal-account-sdk@^1.0.24`, `@particle-network/authkit`, `ethers@^6`, `magic-sdk`, `@magic-sdk/admin`. (ZeroDev/Openfort added only when their adapters start.)
- [ ] `.env.example` with the variable **names** from SPEC §5.9 (no values). `.gitignore` covers `.env*`.
- [ ] Wire CORE.md as a workspace dependency / package; confirm `ExecutionAdapter` + `WalletAdapter` interfaces are importable.
- [ ] CI: typecheck + lint + test on PR.

**Day-1 verification spikes (de-risk before building — maps to SPEC Risks #1,#2,#3,#10):**
- [ ] `console.log(CHAIN_ID, SUPPORTED_TOKEN_TYPE)` from the installed SDK → pin the exact Arbitrum One member + token enums.
- [ ] Stand up the Particle 7702 quickstart path end-to-end on **testnet** (login → UA init → `getPrimaryAssets`) to confirm the `^1.0.24` surface matches the docs *before* writing adapters.
- [ ] Confirm Magic's EIP-7702 authorization story (first-class hook vs. fall back to AuthKit/Privy for the 7702 step). Decide signer-of-record for 7702.
- [ ] Open organizer threads: confirm **stacking eligibility** (UA + Arbitrum + Magic + ZeroDev) and the **London buildathon** dual-submission policy/window.

---

## Week-by-week

### Week 1 — Jun 22–28 · *Foundations + de-risk* → **outline due Jun 29**
**Goal:** prove the spine works; submit the outline.
- [ ] Setup + all Day-1 verification spikes above (this is the week they must happen).
- [ ] `ParticleUAExecutionAdapter`: implement `getPrimaryAssets`, `getSmartAccountOptions`, `createUniversalTransaction`, `sendTransaction` behind the core's `ExecutionAdapter`.
- [ ] `MagicEip7702WalletAdapter`: Magic login → DID verify (`@magic-sdk/admin`) → EOA `public_address` → owner; `signMessage(rootHash)` + 7702-authorization (or AuthKit fallback, per spike).
- [ ] **Vertical slice:** social login → 7702 UA on testnet → render unified USD balance → send one trivial Universal Transaction that **settles on Arbitrum Sepolia**, gasless. Screenshot/GIF it.
- [ ] **Deliverable: project outline (Jun 29)** — problem, concept (money concierge / invisible payments), UA+7702 architecture, Arbitrum settlement, stacking plan, team. Pulls directly from SPEC §1–6.

**DoD W1:** a logged-in user, with no seed phrase and no gas prompt, completes one cross-chain-sourced transaction that lands on Arbitrum Sepolia. UA track + Arbitrum bounty are now *technically proven*.

### Week 2 — Jun 29–Jul 5 · *Agent + payments*
**Goal:** the agent drives real payments.
- [ ] Register core agent tools: `read_portfolio`, `pay`. Each **builds but does not send**; returns a plain-English preview (amount, recipient, est. all-in cost in USD).
- [ ] One-tap confirmation UI → on approve, `sendTransaction` (with 7702 authorizations when required).
- [ ] Recipient resolution for `pay` (address / handle) with a hard confirm on the resolved address.
- [ ] Plain-English activity feed with optional "details" disclosure (Arbiscan link, chain) hidden by default.
- [ ] Tests on the money path: tool builds the correct tx; never auto-sends; amount/recipient/allowlist guards.

**DoD W2:** "Pay $20 to X" in chat → preview → one tap → settles on Arbitrum, gasless, value sourced from whatever the user holds. End-to-end through the agent.

### Week 3 — Jul 5–11 · *Yield action + the agentic-RWA angle* (overlaps Open House London Jul 10–12)
**Goal:** the "money concierge" feature that scores the Arbitrum/agentic narrative.
- [ ] `deposit_yield` / `withdraw_yield` tools against **one whitelisted Arbitrum stablecoin vault** (hard allowlist; show APY + all-in USD cost; single Universal Transaction).
- [ ] If a helper contract is needed, deploy it to Arbitrum Sepolia (+ note Arbitrum One address later); record Arbiscan link.
- [ ] Polish the autonomous-treasury framing for the London angle (SPEC §6); ensure the same artifact is London-submittable.
- [ ] **One small real Arbitrum One mainnet transaction** as the bounty's "deployed on Arbitrum" proof; capture tx hash + Arbiscan link in README.

**DoD W3:** all three flagship intents work (pay / put-to-work / read); one real mainnet Arbitrum tx exists; the agentic-RWA pitch is written.

### Week 4 — Jul 12–18 · *UX excellence (the 40% axis) + stacking adapters*
**Goal:** make it feel like magic; bank the extra prizes.
- [ ] UX pass: streaming agent responses, optimistic balance updates, skeleton/loading states, error states with human-readable copy, empty states, full a11y pass, mobile-responsive. **Goal: zero crypto jargon in the default flow.**
- [ ] `ZeroDevEip7702WalletAdapter` ($500 subtrack): demoable "send on Arbitrum via ZeroDev 7702 + gas sponsorship" path (`@zerodev/sdk`, `@zerodev/ecdsa-validator`).
- [ ] (Optional, if time) `OpenfortEip7702WalletAdapter` ($100 subtrack) — same adapter shape.
- [ ] Confirm Magic bonus criteria satisfied (signer vs login-only) and documented.

**DoD W4:** UX is demo-grade and jargon-free; ZeroDev path works; subtrack checkboxes (SPEC §9) green where in scope.

### Week 5 — Jul 19–25 · *Harden + submit* (**judging week**)
**Goal:** a submission that survives scrutiny.
- [ ] Bug bash on the money path; verify guards (allowlist, spend ceiling, recipient confirm, never auto-send).
- [ ] Record the **demo video** on Arbitrum Sepolia (clean, fast, shows: login with no seed phrase → one balance → "pay $20" → no gas prompt → lands on Arbitrum → "put to work").
- [ ] README: architecture diagram, UA+7702 explanation, Arbitrum addresses/tx links, "you keep full IP," license, `.env.example`.
- [ ] Final secrets sweep (no keys committed; only env-var names).
- [ ] Submit to UXmaxx; complete every box in SPEC §9 (UA + Arbitrum + Magic + ZeroDev).

**DoD W5:** submitted, all primary + secondary prize requirements met and evidenced.

### Week 6 — Jul 26–early Aug · *Buffer + finale + London*
- [ ] Slack for judging feedback / fixes; finale prep/presentation.
- [ ] If London buildathon window is open and dual-submission is allowed (confirmed W1): submit the same artifact with the agentic-RWA-on-Arbitrum pitch.

---

## Task breakdown (by component)

**This repo (Wisp's unique layer):**
1. App scaffold (Next 15 + TS strict + Tailwind + CI). — W1
2. `ParticleUAExecutionAdapter` (UA init in 7702 mode, balance, build+send tx). — W1
3. `MagicEip7702WalletAdapter` (login, DID verify, owner EOA, sign rootHash + 7702 auth). — W1
4. Consumer UX: chat surface, unified-balance view, one-tap confirm, activity feed. — W2–W4
5. Agent tool wrappers: `read_portfolio`, `pay`, `deposit_yield`, `withdraw_yield`. — W2–W3
6. Whitelisted Arbitrum yield action (+ helper contract if needed). — W3
7. `ZeroDevEip7702WalletAdapter` (subtrack). — W4
8. `OpenfortEip7702WalletAdapter` (optional subtrack). — W4
9. Demo video + README + submission. — W5

**From CORE.md (do not rebuild here):** LLM agent runtime (tool-calling + planner), the `ExecutionAdapter` / `WalletAdapter` interface definitions. If a core method is missing for an adapter, **flag to the CORE.md author** — do not patch the core in this repo.

---

## Definition of Done (prize-gated)

**Universal Accounts track (primary — must all be true):**
- UA SDK integrated with `smartAccountOptions.useEIP7702 = true`; UA is the prominent spine (unified balance + every value action is a Universal Transaction).
- The user flow has **no chain picker, no gas prompt, no seed phrase** (the 40% UX axis).
- The autonomous **agent** visibly drives the UA transactions (the 30% innovation axis).
- Public repo + demo video + written UA/7702 explanation.

**Arbitrum bounty (secondary — must all be true):**
- ≥1 transaction settles on **Arbitrum** (Sepolia for the recorded demo; one **Arbitrum One mainnet** tx as deploy proof, hash + Arbiscan in README).
- Any helper/vault contract deployed to Arbitrum with address documented.

**Magic bonus:** Magic embedded wallet is login/signer, documented (criteria confirmed in W1).
**ZeroDev subtrack:** ZeroDev 7702 adapter demoable on Arbitrum with gas sponsorship.
**Openfort subtrack (optional):** Openfort 7702 adapter + minimal demo if time allows.

**Cross-cutting "would I ship this" gates:**
- No secrets in repo (only `.env.example` names); server-only keys never reach the browser.
- Money path has tests; agent never auto-sends; allowlist + spend-ceiling + recipient-confirm enforced.
- Strict TS, error/loading/empty states, a11y, responsive.

---

## Schedule risks & buffers

- **Front-loaded de-risking:** every "unknown" (CHAIN_ID member, V2 migration, Magic 7702-auth, stacking/London eligibility) is resolved in **Week 1**, before they can derail the build.
- **Two full weeks of buffer** (W5 judging slack + W6) absorb SDK churn or a V2 migration mid-hackathon.
- **Graceful descopes** if needed, in order: drop Openfort → drop ZeroDev → drop the yield action (fall back to the "Wisp Tips" alternative in SPEC §3, which still satisfies UA + Arbitrum + Magic). The primary UA+7702+Arbitrum+agent payment flow is protected at all costs.
