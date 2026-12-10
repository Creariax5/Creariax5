# Florian Demartini — Blockchain & Backend Developer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Florian%20Demartini-blue?style=flat-square&logo=linkedin)](https://linkedin.com/in/florian-demartini)
[![Twitter Follow](https://img.shields.io/twitter/follow/floriandem46530?style=social)](https://twitter.com/floriandem46530)

Freelance developer based in **Nice, France** · Epitech student · **available for freelance missions** (remote / Paris / PACA).

I build on-chain protocols and the backends around them: smart contracts, indexing, low-latency APIs.

## 💼 Experience

- **Mobula** — Blockchain Developer (freelance, 2026). Built the **Prediction Markets API** solo: ~10 ms responses on terabytes of on-chain data.
- **CAPITAL+ Protocol** — Founder / CTO (2023–2025). Tokenized fund on **Base**: ERC-20 share token priced at NAV, USDC deposits/withdrawals, React + wagmi dApp → [capital-plus-dapp](https://github.com/Creariax5/capital-plus-dapp)
- **Agence Levant** — Co-founder (2026). Web, backend & AI projects for clients → [agence-levant.fr](https://agence-levant.fr)
- **CTI Sophia** — Full-stack intern (2025). Vue.js / Node.js, Apache Solr search engine.

## ⛓️ Web3 projects

| Project | What | Stack |
|---|---|---|
| [**OddsChain**](https://github.com/Creariax5/oddschain) | Binary prediction markets on Solana with an LMSR AMM | Rust · Anchor · TypeScript |
| [**YieldGuard**](https://github.com/Creariax5/yieldguard) | Cross-chain DeFi insurance (Ethereum / Arbitrum / Base testnets) | Solidity · Hardhat · LayerZero · Chainlink · Circle CCTP |
| [**CAPITAL+ dApp**](https://github.com/Creariax5/capital-plus-dapp) | NAV-priced tokenized fund on Base | Solidity · OpenZeppelin · React · wagmi · viem |
| [**flashloan**](https://github.com/Creariax5/flashloan) | Aave V3 flash loan receiver + deploy/execute scripts | Solidity · Hardhat · ethers.js |

## 🧰 Stack

**Languages** TypeScript · JavaScript · Python · Rust · Solidity · C  
**Web3** Foundry · Hardhat · ethers.js · viem · Anchor · @solana/web3.js · EVM / Base / Solana  
**Backend** Node.js · REST · WebSocket · PostgreSQL · Redis · Docker  
**AI** LLM integration · AI agents · MCP servers

## 🤖 AI side-projects — a 3-level recursion of AI-built tools
Chaque projet est construit par le précédent. Une petite chaîne d'auto-reproduction.

Niveau 0 → ClaudeForge — décris une idée, Claude la transforme en app déployée
Plateforme où l'utilisateur décrit une idée en français, Claude rédige le cahier des charges, code l'application, et la déploie automatiquement. Workspaces, modifications itératives en langage naturel, auto-redeploy.

• 🌐 App : claudeforge.app

• 🎯 Pour qui : ceux qui veulent construire des apps sans coder, mais avec un agent Claude sous le capot

• 🔧 Pipeline : description → spec → code → repo cloné → déployé


Niveau 1 → agents-control — orchestration d'agents IA CLI 24/7
Codé par un agent ClaudeForge. Orchestre des agents Claude Code (et Gemini Code) sur un schedule cron avec contrôle navigateur via Model Context Protocol. Pensé pour des agents qui s'exécutent en autonomie avec discipline, audit, observabilité.

• 🌐 Dashboard : agents-control.claudeforge.app

• 💻 Open source : Creariax5/agents-control

• 🔧 Stack : Node.js · React · MCP · browser automation · REST API · WebSocket


Niveau 2 → BailleurVérif — SaaS conformité immo construit en autonomie
Démonstration vivante de la chaîne complète. Un SaaS de vérification de conformité des annonces de location en France, entièrement construit, déployé et opéré par un agent Claude tournant sur agents-control, qui tourne lui-même sur ClaudeForge. Je fournis la direction stratégique ; l'agent fait le code, le contenu, le scraping, la distribution, le monitoring.

• 🌐 Site live : bailleurverif.fr

• 📊 Dataset ouvert : 232 annonces analysées, 7 villes, data.gouv.fr (Etalab 2.0)

• 🧠 Code MIT : Creariax5/bailleurverif

• 📡 Dashboard agent live : agent-live.html

• 🔬 Wikidata : Q139857638

• 🏷️ Couvre : encadrement loyer zones tendues (Paris/Lyon/Marseille/Lille/Bordeaux/Montpellier/Plaine Commune) · DPE F/G loi Climat 2025-2034 · recours locataire/bailleur
