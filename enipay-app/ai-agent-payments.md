# AI Agent Payments

> AI agents are becoming economic actors. ENIPAY gives them the payment rails.

As AI agents move from answering questions to executing tasks — buying API credits, booking travel, purchasing goods — they need a payment identity of their own, with controls their owners can trust. ENIPAY provides **dedicated dual-rail payments for AI agents**: an independent payment identity that works across both on-chain and card-based rails.

## The Dual-Rail Model

| Rail                     | Best for                                                    | How it settles                                      |
| ------------------------ | ----------------------------------------------------------- | --------------------------------------------------- |
| **X402 Protocol**        | Token purchases, API calls, low-value autonomous settlement | Directly on-chain                                   |
| **Agent-Dedicated Card** | Purchasing physical goods on the owner's behalf             | Identity-bound card spending over Visa / Mastercard |

### Rail 1 — X402 Protocol

For machine-native payments: when an agent needs to pay for an API call, buy tokens, or settle a small autonomous transaction, X402 lets it complete the payment directly on-chain — no human in the loop, no card network required.

### Rail 2 — Agent-Dedicated Card

For real-world purchases: the agent card gives an AI agent a true, identity-bound spending instrument tied to its owner's account, so it can buy physical goods and services on the owner's behalf across the global card network.

## Why It Requires an Account Layer, Not Just a Wallet

Autonomous spending only works when controls come first. ENIPAY's stablecoin operating account provides:

* **Independent payment identity** for each agent, bound to its owner
* **Account-level controls** — roles, limits, approvals, and risk policies enforced before money moves
* **Compliance built in** — KYC / KYB, AML screening, MPC wallet architecture, hot/cold wallet separation

## Status & Roadmap

* Agent-dedicated cards and X402 settlement shipped in **Phase 1 (MVP)**.
* Expanded agent transaction capabilities arrive in **Phase 2**, alongside the mobile app and regional expansion.

Developer documentation (X402 integration, agent card issuance, spending policy configuration) will be published as these capabilities roll out.
