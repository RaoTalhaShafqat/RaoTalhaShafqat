Hi, I'm Talha 👋

Automation & AI Agents • Blockchain Developer • Business Informatics Student

I'm a Wirtschaftsinformatik (Business Informatics) student at TU Berlin. I build software that automates business processes, from multi-agent LLM pipelines to smart contracts.

I care about automation that can be trusted: deterministic rules where money or people are affected, LLMs where language is needed, and an audit trail for every decision.


🚀 About Me

🎓 Business Informatics student at TU Berlin

🤖 Building LLM-powered automation with Python, FastAPI and the Anthropic SDK

⚙️ Process thinking from BPMN & Camunda, now applied to AI agent workflows

💻 Building smart contracts with Solidity & Foundry

🔐 Interested in security: red-teaming AI pipelines and auditing smart contracts

🌍 Based in Berlin, Germany


🛠 Tech Stack

Automation & AI

Python • FastAPI • Pydantic • Anthropic Claude API (tool use, structured output) • scikit-learn • Multi-agent pipelines • Prompt-injection testing

Backend & Data

Python • Java • SQL • SQLite / SQLModel • DuckDB • JavaScript • Haskell

Blockchain

Solidity • Foundry • OpenZeppelin • Chainlink • Ethereum • ERC-1155

Engineering & DevOps

Git • GitHub • Docker • pytest • ruff • Maven • Gradle • BPMN • Camunda • UML


⭐ Featured Projects

🛵 Lieferly: refund-abuse triage for food-delivery support

A multi-agent support pipeline for a fictional delivery app. When a customer complains ("my food came cold"), agents check the claim against order data and complaint history, and a deterministic rules engine decides whether to pay a credit, ask for a photo, pay a smaller credit, or hand the case to a human.

Highlights

The model writes words, the code decides money: LLM agents for intake, evidence and replies; only a pure-Python rules engine sets tier and credit
GDPR Art. 22 by design: no fully automated high-impact decision; risky cases go to an admin review queue

Explainable: every decision stores its features, points, reasons and cited policy clauses in an audit log

Runs offline: mock mode for free, deterministic tests; live mode falls back safely if a model call fails

Evaluated on 1,140 synthetic complaints: 87% of honest complaints auto-approved, 0.2% false positives on a held-out set, −45% credits vs an "always pay" baseline
Red-teamed: 11 attack probes (category steering, double submit, prompt injection); all 6 leaks found are fixed or reduced, and every probe runs as a regression test

146 tests, Docker setup, chat + admin UI

Python • FastAPI • Anthropic SDK • Pydantic • SQLite • scikit-learn • pytest • Docker

🎟 CulturePass (CULTRACHAIN)

A decentralized cultural access platform where users purchase monthly NFT-based passes to museums, cinemas, concerts, and cultural venues.

Highlights

ERC-1155 ticket system

Upgradeable smart contract architecture

Venue registration & revenue tracking

Monthly pass tiers with visit limits

Built using Solidity, Foundry & OpenZeppelin

Solidity • Foundry • ERC-1155 • Upgradeable Contracts

🔐 Smart Contract Security Practice

A growing collection of security-focused Solidity exercises, testing patterns, and vulnerability research while learning professional auditing practices.

Topics

Reentrancy protection

Access control

Upgrade safety

Gas optimization

Unit testing with Foundry

☕ Java Software Engineering Projects

Collection of university projects covering algorithms, object-oriented programming, and software architecture.

Includes:

Connect Four

Supermarket Simulation

Sorting Algorithms Benchmark

Client-Server Applications

Design Patterns

Java • OOP • Algorithms


📚 Currently Learning

Workflow automation and orchestrating AI agents (n8n, Camunda, agent frameworks)

Evaluating and monitoring LLM systems in production
Smart Contract Auditing

Layer 2 Scaling (Optimism, Arbitrum, zkSync)


📈 GitHub Goals

Build production-ready automation and Web3 applications

Contribute to open-source projects

Land a Werkstudent role in Berlin in Automation / AI Engineering, Software Engineering or Blockchain


🤝 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Rao%20Talha%20Shafqat-blue?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rao-talha-shafqat-84a00142a/)
* 📫 GitHub: github.com/RaoTalhaShafqat

> *"Building software where trust is enforced by code and Automate what's routine, explain every decision, and keep a human where it matters."*
