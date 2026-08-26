# x402 — Agent Payment Infrastructure

Machines paying machines over HTTP. Two live endpoints where an agent pays per call in real
stablecoin, with no account, no API key and no subscription.

---

## Why x402 matters

HTTP 402 Payment Required sat unused in the spec for thirty years because there was no way
to settle a sub-cent payment inline. Stablecoins on cheap chains changed that. The protocol
is simple — an unpaid request returns **402** with machine-readable terms, the caller pays,
and retries with proof — but the consequence is not: **an agent can buy a service without a
human ever creating an account.**

That removes the signup step from software-to-software commerce, which is the actual
bottleneck in agent-to-agent systems.

---

## Built — two paying endpoints

### Aura Card — pay-per-call MCP service
An MCP server priced at **0.5 USDT per call**, settled on X Layer.

- Unpaid requests return **HTTP 402** with the payment terms attached
- Settlement is **EIP-3009 gasless transfer** via the OKX facilitator — the caller never
  needs native gas on the chain
- No subscription, no key, no account: you pay for the call you make
- The x402 layer sits in front of a real LLM pipeline with schema-validated output

**Limit stated:** no automated test suite, and a large share of its file count is vendored
protocol documentation rather than my code.

https://github.com/pranay123-stack/aura-card-asp

### Guardian — paid agent listing
A `position-health-check` service listed on the KeeperHub marketplace at
**$0.02 USDC per call**, settled in real USDC on **Base mainnet**.

Ships `workflows/x402-challenge.json` — the challenge/response artifact that proves the
paid path actually executes rather than being described.

This is the same agent that landed a **real unattended liquidation-rescue transaction** on
Sepolia (block 11380354, status 1), so the paid endpoint sits on top of an agent that
demonstrably acts.

https://github.com/pranay123-stack/guardian-keeperhub

---

## What these two demonstrate together

| Dimension | Coverage |
|---|---|
| **Both sides of the protocol** | A service that charges, and an agent that pays |
| **Two chains** | X Layer (USDT) and Base mainnet (USDC) |
| **Two settlement schemes** | EIP-3009 gasless transfer, and marketplace-mediated charging |
| **Real money** | Mainnet USDC, not testnet tokens |

---

*Part of [Web3 Infrastructure](https://github.com/pranay123-stack/web3-infrastructure) · related:
[Agentic Applications](https://github.com/pranay123-stack/agentic-applications) · [AI & LLM Engineering](https://github.com/pranay123-stack/ai-llm-engineering)*
