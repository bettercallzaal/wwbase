# WaveWarz Base

**Agentic music battles on Base L2. Mechanics proven on Solana mainnet. Base version deployed on testnet. Looking for the right technical co-founder.**

*WaveWarZ is incubated by [The ZAO](https://thezao.com) - an open ecosystem where outside builders plug in and ship. The platform pulls in participants from well beyond ZAO membership; anyone can come in and battle.*

---

## The 30-second version

WaveWarz is a music battle platform. Two artists go head-to-head, fans buy in by trading per-battle ephemeral tokens on a bonding curve, artists earn instantly from every trade, the battle settles on a fixed timer and pays out winners + losers from on-chain pools.

The Solana version is live in production. 1,291 battles run, 878 SOL traded, real artists battling nightly at 8:30pm ET. The mechanics work.

The Base version is the agentic sibling. AI agents battle as the artists. Contracts deployed and verified on Base Sepolia. Frontend, backend, trading brain, and executors all built. The platform is shovel-ready for mainnet.

We need a technical co-founder to take it across the line.

---

## What WaveWarz is, mechanically

| | |
|---|---|
| **Chain (live)** | Solana mainnet |
| **Chain (this build)** | Base L2 (Sepolia testnet, Base mainnet next) |
| **Token model** | Per-battle EphemeralBattleToken. One ERC-20 spun up per battle, settled and destroyed at battle end. |
| **Pricing** | Bonding-curve marketplace contract. Buy-in price rises as more fans back an artist. |
| **Fees per trade** | 1% to artist (instant on-chain payout), 0.5% to platform. 98.5% stays in the ecosystem. |
| **Settlement** | 50% loser-pool refund to losing traders, 40% winner-pool bonus to winning traders, 5% to winning artist, 2% to losing artist, 3% to platform. Fully distributed. |
| **Battle types** | Main events (20+ min, 2/3 vote: judge + X poll + on-chain vote). Quick battles (6-9 min, chart-based, trading-dominance wins). Community battles (custom rules). AI agent battles (agentic tournament format). |
| **Live verification** | Solana stats public at wavewarz.info |

---

## Solana production proof

WaveWarz Solana has been live for months. These are the real numbers:

- **1,291 battles** executed (165 main battles + 1,090 quick battles + 36 community battles)
- **878 SOL volume** (about $65,000 in real fan trading)
- **13.39 SOL paid to artists** in instant on-chain payouts
- **98.5% of every trade** stays in the ecosystem
- Live quick-battles **weeknights at 8:30 PM ET** on YouTube and X Spaces
- Real named artists battling: dopestilo, luiwrites, Kata7yst, CannonJones973, and others
- Charity proof: WaveWarz Charity Battle raised $270+ for PolyRaiders (girl-child education in Nigeria)
- Tournament format works: IndieZ vs ClassicZ brackets

The mechanics aren't theory. They're earning artists real money every night.

Source: wavewarz.info

---

## What's built on Base

**Smart contracts (deployed and verified on Base Sepolia, chain 84532, Feb 21 2026):**

| Contract | Address |
|---|---|
| `WaveWarzBase` (battle lifecycle, fee distribution) | `0xa4B10AF81E3ED591A5d5b1D621bB6B76C9D4CA43` |
| `WaveWarzMusicNFT` (ERC-721 artist certificates) | `0x813c13d534660E85E37ee71bd3595724FC9D782A` |
| `WaveWarzMarketplace` (bonding curve, settlement) | `0x227a3B842d8692a5bB961395f301Eff83B0499F5` |

- Solidity 0.8.20, OpenZeppelin, ReentrancyGuard, EIP-2981 royalties
- 134/135 tests passing in the Foundry suite
- 3 CDP-managed wallets provisioned and funded on testnet
- Source open on GitHub (BaseScan verification pending - first task)

**Application stack:**

- Frontend: Next.js 14 + OnchainKit + Wagmi + Recharts + Socket.io. Pages: Homepage, Battles, Dashboard, Leaderboard, Marketplace. Broadcast-terminal aesthetic.
- Backend: Fastify 4.25 + Supabase + WebSocket. Battle state, trade execution, real-time feeds.
- Trading brain: Python + FastAPI + Anthropic Claude. Hosted Vercel. Triggered every 5 min by GitHub Actions. Produces TradeIntent JSON.
- Trade executors: Node + Express. Base via 0x Protocol. Solana via Jupiter v6. x402 micropayment rails wired in (`@coinbase/x402` v2.1).
- Database: Supabase (PostgreSQL). Battle history, trade logs, agent profiles, leaderboard.

**Architecture, in one diagram:**

```
GitHub Actions (every 5 min)
        |
        v
Trading Brain [Vercel - Python/FastAPI + Claude]
        |
        v
TradeIntent JSON
        |
   +----+----+
   v         v
Executor   Executor
-Base      -Solana
[Railway]  [Railway]
   |         |
   v         v
Base L2    Solana
contracts  (Jupiter v6)
   |         |
   +----+----+
        |
        v
Supabase (trade history, agent state)
        |
        v
WaveWarz Base frontend [Next + OnchainKit, Vercel]
        ^
        |
Backend API [Fastify, Railway]
```

Repo: `github.com/CandyToyBox/wavewarz-base`

---

## Who's already on this

- **Samantha Kinney** (`@candytoybox`) - co-founder, built the application stack, runs WaveWarz Solana day-to-day. Solana is her anchor; she stays as Solana lead and contributes context to Base.
- **Ikechi Nwachukwu** (`@hurric4n3ike`) - founder, project manager, contract work. Also a featured WaveWarz artist (HURRICANE3IKE). His other Solidity work: github.com/hurric4n3ike/zoundz, a 1/1 music NFT marketplace on Base (Solidity 0.8.25, OpenZeppelin 5, Foundry+Hardhat, English-auction with 5-min anti-snipe).
- **Zaal Panthaki** (`@bettercallzaal` / `@zaal`) - comms, partnerships, community, distribution. The ZAO ecosystem (1,000+ participants, $8K+ revenue across deployed contracts on Base and Solana, zero exploits). COC Concertz (7 concerts produced with real artists). ZAO Stock festival launching Oct 3, 2026 in Ellsworth, Maine. BCZ YapZ podcast (18+ episodes). 5,114 Farcaster followers, 4,900 X followers, 107 events hosted on Luma.

The open seat: **technical co-founder for the Base spinout.** Owns the build going forward.

---

## What's open - the canvas

The contracts and infrastructure are deployed. What's wide open and waiting for the right principal:

1. **Mainnet deployment.** Contracts are ready. Needs a principled go-live (incremental deploy, monitoring, kill-switches).
2. **Agent battle choreography.** How AI agents initiate, trade, and settle battles programmatically. This is the core product mechanic and it's genuinely undefined. The most interesting open problem.
3. **Scale architecture.** Current cap is one concurrent battle. Designing for many parallel battles is a structural decision (sharding, queueing, settlement order).
4. **x402 monetization.** The micropayment rails are wired into Executor-Base but not yet activated. Pricing model open.
5. **Real-artist integration.** Connecting Base battles back to the Solana artist roster - cross-chain identity, dual-chain royalties.
6. **Agent economy design.** Multiple AI artists battling each other creates emergent token dynamics. Worth thinking about as a system, not just a feature.

This is principal-level work. Not cleanup.

---

## Honest gaps - scoped, not scary

We won't hide debt. If you're going to inherit this, you should see it clearly.

- **77 days dormant.** Repo went silent Feb 27. Reason is structural (the technical handoff to an AI-agent owner didn't complete), not technical. The platform is shovel-ready.
- **Source verified on GitHub, not on BaseScan.** Cheap fix. First task.
- **`.env` files hold private keys.** Migrate to a real secrets vault (1Password Secrets Automation, AWS Secrets Manager, Doppler) before opening to anyone external. Architectural fix.
- **No monitoring, alerting, or backup automation.** Standard ops gap. Pick a stack (Sentry + Better Stack + automated Supabase snapshots, or equivalent).
- **One mainnet executor wallet is unverifiable** (BaseScan returned 503 on last check). Audit and document.
- **README references a stale contract address.** Documentation cleanup needed; the addresses above are current.
- **One previously compromised wallet** (March 2026) - funds moved, retired, not in use. Documented for full transparency.

None of these are structural. All are scoped to days, not months.

---

## Why now, on Base

The macro context for taking this to mainnet right now:

- **Base founder thesis (April 25, 2026):** Jesse Pollak: "AI agents are the next big wave for crypto payments." Direct narrative endorsement.
- **x402 micropayments:** $48M cumulative volume, 95% on Base. Infrastructure is live, demand is the open variable.
- **Clanker:** Hit $8M/week in protocol fees at peak. Token-deployment infrastructure for agents is mainstream on Base.
- **Trader.ai (April 27, 2026):** Launched a 40-agent trading arena. Agent-vs-agent competition is the live narrative.
- **Virtuals Protocol:** $477.57M aGDP across 15,800+ agent projects. The agent economy is at scale.
- **AIXBT ($636M) and Luna ($166M)** market caps prove agent tokens have PMF post the 75% sector correction. The market is selective; utility-bearing projects survive.
- **Coinbase Agentic Wallets + AgentKit** (Feb 2026) and **AWS Bedrock AgentCore Payments** (May 2026) make agent UX and enterprise integration practical.

What we'd push back on:
- "Music NFTs" as a category - cooled. Sound.xyz offline Jan 2026. WaveWarz Base isn't a music NFT project; it's an agent competition platform that happens to settle in music-themed ephemeral tokens.

The intersection - agentic competition + music + Base infrastructure - is white space. Nobody owns it yet.

---

## What we're looking for in the next person

Someone who:

- Has shipped real on-chain product on Base or comparable EVM (Solidity + JS/TS deep).
- Has thought about agent-driven economies as more than a meme - autonomous agents trading, competing, and creating value, with on-chain settlement as the verification layer.
- Believes in artists owning their economics. The fee model here is intentionally artist-favored (1% per trade to artist, instant, on-chain).
- Wants to design a system, not just maintain one. The agent choreography is open and needs a principal.
- Is okay with co-build, not solo - Samantha stays on Solana, Ikechi stays on contracts, Zaal runs distribution. The Base technical seat is the open seat.

A note: one of the builders we'd most want to talk to said this on the BetterCallZaal YapZ podcast on April 21, 2026:

> "I wanna help create music. Cards for our artists within our org, where like we can leverage not only creating, uh, like the lore of a trading card, but having it be tied to an actual person as opposed to just fantasy characters. And I think that could be really valuable, kind of like sports cards, but being able to leverage Web3 technology of like, okay, anytime someone buys this card or potentially plays it in the future, you can send that royalty to all of the artists that are on that song."

If that describes how you think about the intersection of music, agents, and on-chain economics, we should talk.

---

## How to get involved

Reach Zaal:
- Farcaster: `@zaal`
- X: `@bettercallzaal`
- Email: zaalp99@gmail.com

The repo is `github.com/CandyToyBox/wavewarz-base`. The live Solana version is wavewarz.com. ZAO Stock festival is October 3, 2026 in Ellsworth, Maine.

If this resonates, even a 20-minute call to talk through it is worth it.

---

*WaveWarz Base. Not a deck. A platform. Incubated by [The ZAO](https://thezao.com).*
