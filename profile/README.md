# QuantaSplit

**Programmable spending controls and revenue sharing for agent-powered services, built on Stellar and Soroban.**

QuantaSplit connects an AI agent's service request to a policy-checked on-chain payment. Owners set spending limits and vendor permissions; service providers define recipient splits; the gateway verifies settlement before returning the paid response.

> **Project status:** open-source MVP for Stellar Testnet. The system has not been independently audited and is not intended for mainnet funds or production custody.

## How It Works

```mermaid
sequenceDiagram
    participant Agent
    participant Gateway
    participant Soroban as QuantaSplit Contract
    participant Recipients
    Agent->>Gateway: Request metered service
    Gateway-->>Agent: 402 Payment Required
    Agent->>Soroban: pay_and_split transaction
    Soroban->>Soroban: Check signer, vendor, limits, and vault
    Soroban->>Recipients: Atomic token split
    Agent->>Gateway: Retry with transaction hash
    Gateway->>Soroban: Verify successful service payment
    Gateway-->>Agent: Protected service response
```

## Components

| Repository | Responsibility |
| --- | --- |
| [quantasplit-web](https://github.com/QuantaSplit/quantasplit-web) | React wallet console for policies, services, and metering activity |
| [quantasplit-backend](https://github.com/QuantaSplit/quantasplit-backend) | Express HTTP 402 gateway and Soroban transaction verifier |
| [quantasplit-contract](https://github.com/QuantaSplit/quantasplit-contract) | Soroban policies, owner-scoped token vaults, and atomic splits |

All three implementation repositories are public. Contributions and issue reports are welcome; review the repository-specific contribution and security policies before submitting.

## MVP Scope

- Agent policy: authorized signer, per-call cap, rolling 24-hour limit, and approved vendor list.
- Service configuration: token, price, and recipient shares totaling 10,000 basis points.
- Settlement: owner-funded vault and exact-value recipient distribution in one Soroban invocation.
- Metered API: HTTP 402 challenge and verification of the confirmed contract call before response delivery.

The gateway replay cache is process-local, the sample endpoint returns demonstration data, and the dashboard's feed/allowance may be client-side estimates. These boundaries are documented in the component repositories and must be addressed before production use.

## Development

Start with each repository's README for setup and verification:

- [Web setup](https://github.com/QuantaSplit/quantasplit-web/blob/main/README.md)
- [Gateway setup and tests](https://github.com/QuantaSplit/quantasplit-backend/blob/main/README.md)
- [Contract methods and tests](https://github.com/QuantaSplit/quantasplit-contract/blob/main/README.md)

Use Testnet accounts and assets only. See each repository's `SECURITY.md` for vulnerability reporting and deployment cautions.