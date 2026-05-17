# 🛡️ Web3Shield AI

Multi-Agent Smart Contract Security & Rugpull Detection Platform powered by MiMo AI.

## Architecture

```
┌─────────────────────────────────────────────────┐
│                  Web3Shield AI                   │
├─────────────────────────────────────────────────┤
│  ┌──────────┐ ┌──────────┐ ┌──────────────────┐ │
│  │ Contract │ │ Rugpull  │ │ Token Economics  │ │
│  │ Scanner  │ │ Monitor  │ │ Analyzer         │ │
│  │ Agent    │ │ Agent    │ │ Agent            │ │
│  └────┬─────┘ └────┬─────┘ └───────┬──────────┘ │
│       │             │               │            │
│  ┌────┴─────────────┴───────────────┴──────────┐ │
│  │          Agent Orchestrator                  │ │
│  │          (Hermes Agent)                      │ │
│  └─────────────────┬───────────────────────────┘ │
│                    │                              │
│  ┌─────────────────┴───────────────────────────┐ │
│  │         MiMo-V2.5-Pro API                   │ │
│  │         (Long-chain Reasoning)              │ │
│  └─────────────────────────────────────────────┘ │
│                                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────────────┐ │
│  │ Threat   │ │ Report   │ │ Blockchain       │ │
│  │ Intel    │ │ Generator│ │ Data Layer       │ │
│  │ Agent    │ │ Agent    │ │ (Etherscan etc)  │ │
│  └──────────┘ └──────────┘ └──────────────────┘ │
└─────────────────────────────────────────────────┘
```

## Token Consumption Model

| Agent | Tokens/Operation | Frequency | Daily/User |
|-------|-----------------|-----------|------------|
| Contract Scanner | 800K | 10/day | 8M |
| Rugpull Monitor | 400K | Continuous (48x/day) | 19.2M |
| Token Analyzer | 500K | 5/day | 2.5M |
| Threat Intel | 125K | 24/day | 3M |
| Report Generator | 300K | 5/day | 1.5M |
| **Total** | | | **~34.2M/day** |

At 100 users: ~3.4B tokens/day → ~102B/month

## Tech Stack

- **AI Models:** MiMo-V2.5-Pro (reasoning), MiMo-V2.5 (analysis)
- **Agent Framework:** Hermes Agent
- **IDE:** Cursor + Claude Code
- **Blockchain:** Etherscan, BSCScan, Polygonscan APIs
- **Database:** PostgreSQL + Redis
- **Deploy:** Docker + Kubernetes

## Status

🚧 Development in progress — seeking MiMo API credits for production scale.

## License

MIT
