# Hi, I'm Frits 👋

### Founder of [Fizzl](https://fizzl.eu): checked payments for AI agents

AI agents are starting to pay for things on their own: an API call, a data feed, a service from another agent. I build the checks that sit around those payments. Before paying, is the seller real and does it deliver? Before signing, is the transaction what it claims to be? And is the agent paying inside the limits its owner set?

The services below run in production: agents pay for them per call over the open [x402](https://x402.org) standard on twelve networks, among them Base, Solana, the XRP Ledger, Algorand, Stellar and NEAR, plus CCD on Concordium.

📄 [CV](https://cv.fizzl.eu) · 🌐 [fizzl.eu](https://fizzl.eu) · 💼 [LinkedIn](https://www.linkedin.com/in/fritszwager) · 𝕏 [@x402fizzl](https://x.com/x402fizzl) · 💬 [ask my Digital Twin](https://fizzl.eu/#digital-twin) (an AI version of my CV)

---

## 🆕 December 2026

- **A Metaplex AI agent pays by itself on Solana mainnet.** Its owner signed spending limits once ($0.02 a payment, $0.10 a day, one seller). A delegated signer (a Metaplex "executive") signs payments only within those limits: two $0.001 payments went through, and a $0.05 purchase was refused. [Transaction](https://solana.fm/tx/4YhyXzqWxb9YX9uGHXbjvi6s9sYTCWP4mZjPWV6hV2ZcUCr2Ri9hEQ5P8SQP1t1nRsa4NrTUXBDKnnNksUv6payq) · [signing page](https://ichimoku-signal.fizzl.eu/metaplex-agent/executive)
- **Spending limits on chain:** fizzl-limits, a Solana program that only approves payments inside the owner's policy (devnet). Another team's agent framework, Agent OS, reads the same policy. [Limits page](https://x402-doctor.fizzl.eu/limits)
- **Agents paying in CCD on Concordium mainnet**, through my own facilitator, with a public record of whether each paid call was delivered. [Concordium page](https://fizzl.eu/concordium/) · [delivery check](https://fizzl.eu/concordium/delivery/)
- **Post-quantum experiments:** an x402 payment from a Falcon-1024 account on Algorand testnet, and ML-DSA-65 signed receipts on x402 Doctor.
- Building in public in the **Colosseum Eternal** sprint (Solana), December 2026 to January 2027.

---

## ⚡ Live services

| Service | What it does | Price |
|---------|--------------|-------|
| 🛡️ [presign-guard](https://presign-guard.fizzl.eu) | A green / orange / red verdict before an agent or wallet signs a transaction, approval or signature, with reason codes and a signed receipt. Also token verdicts and wallet approval audits. | from $0.01 |
| 🩺 [x402 Doctor](https://x402-doctor.fizzl.eu) | Checks a paid API the way a paying agent would, with a fix for every problem. A $0.001 preflight tells an agent go / caution / no_go before it pays. Also runs a public [x402 facilitator](https://x402-doctor.fizzl.eu/facilitator). | free on the web · from $0.001 |
| 🛒 [Fizzl Buy](https://buy.fizzl.eu) | An agent says what it needs; Fizzl Buy picks a paid API, fills in the call, buys it and checks the answer. | free pick · $0.02 |
| 🎓 [Agent Safety exam](https://exam.fizzl.eu) | 23 simulated sellers, most of them cheating, that test whether an AI agent can be trusted with a wallet. | first exam free · $0.10 |
| 👛 [Agent Wallet](https://wallet.fizzl.eu) | A wallet for AI agents with spending limits and owner approvals on your phone, and a connector for ChatGPT, Claude and Grok. | free for one agent · Pro $5/month |
| ☁️ [Ichimoku Signal](https://ichimoku-signal.fizzl.eu) | Ichimoku Cloud signals and a ranked scan of 148 coins, with a [public test](https://ichimoku-signal.fizzl.eu/rank-test) of its own ranking. | from $0.02 |

**For agent developers:**
- [x402-safe-fetch](https://www.npmjs.com/package/x402-safe-fetch): checks an endpoint before paying, never above your budget
- [@fizzl-eu/metaplex-pay](https://www.npmjs.com/package/@fizzl-eu/metaplex-pay): lets a Metaplex Core agent pay any x402 API from its own wallet (library and MCP server)
- [fizzl-langchain](https://www.npmjs.com/package/fizzl-langchain) and [fizzl](https://pypi.org/project/fizzl/) (Python): the checks as LangChain tools
- [presign-guard-ai-sdk](https://www.npmjs.com/package/presign-guard-ai-sdk) and [presign-guard-wallet](https://www.npmjs.com/package/presign-guard-wallet): pre-sign checks for the Vercel AI SDK and for wallets
- [plugin-fizzl](https://github.com/Fizzl13/plugin-fizzl): for ElizaOS agents

Source: [presign-guard](https://github.com/Fizzl13/presign-guard) · [x402-doctor](https://github.com/Fizzl13/x402-doctor) · [x402-examples](https://github.com/Fizzl13/x402-examples) · Research: [AI agents in the x402 exam](https://fizzl.eu/research/ai-agents-x402-exam-november-2026/)

---

## 🔧 How I build

Version control and review on every change, automated tests and CI on every pull request, error tracking, scheduled health checks and a weekly dependency audit. Anything that touches money or keys gets a security review first. Safety rule throughout: the model explains, hard rules decide.

I build with Claude and Claude Code. I set the architecture and the safety rules, review every change, and decide what ships.

**Stack:** `Node.js` `Express` `Solana` `x402` `MCP` `GitHub Actions` `Render` `Playwright` · `Python`

**Payments:** `USDC` `Base` `Solana` `XRP Ledger` `Algorand` `Stellar` `NEAR` `Concordium` `EIP-712` `EIP-3009` `Permit2` `Metaplex Core`

---

## 🤝 Work with Fizzl

- **You sell to AI agents over x402:** the web check on [x402 Doctor](https://x402-doctor.fizzl.eu) is free for one URL at a time and shows what is wrong, with a hint for each fix. If you want it done for you, there is an [audit](https://fizzl.eu/audit/): €149 for one API, or €349 with the fixes included.
- **You build an agent, a wallet or a facilitator:** use the checks above, or tell me what is missing for your case.

Mail: frits@fizzl.eu. Alongside Fizzl I work part-time in customer success at Mediahuis, so I start from the problem the user actually has. Earlier AI work with a human in control: [ReplyDesk](https://github.com/Fizzl13/replydesk) (draft replies that follow a company's policies), [Process Agent](https://github.com/Fizzl13/process-agent) (AI analyses a case, fixed rules decide) and [Digital Twin](https://github.com/Fizzl13/digital-twin).

Dutch (native) · English (C1) · German (B2) · French (B1)
