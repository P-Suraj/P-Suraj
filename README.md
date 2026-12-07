<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Suraj Pandavula: Agentic AI, Automation, Backend Systems" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/suraj-pandavula/"><img src="https://img.shields.io/badge/LinkedIn-suraj--pandavula-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/Based_in-Hyderabad%2C_India-30363d?style=flat-square" />
  <img src="https://img.shields.io/badge/Open_to-2027_internships-238636?style=flat-square" />
</p>

## About

I build software that leaves the laptop and survives real users. I have taken products into print shops and water supply shops, and I design AI agents where the model reasons but deterministic code makes the final call.

```yaml
focus:      [agentic AI, automation, backend & distributed systems]
shipped:    [AutoPrint -> print shops, SmartPipe -> water supply shops]
principles: [safety before autonomy, exactly-once over at-least-once, test it in the field]
studying:   B.Tech CSE @ Amrita Vishwa Vidyapeetham (2024 - 2028)
```

## Featured work

| Project | What it does | Stack |
|---|---|---|
| [**EVA Agent**](https://github.com/P-Suraj/EVA-Agent-Agentic-AI-for-Banking-Fraud-Detection-Transaction-Investigation) | AI banking assistant that investigates transactions and responds to fraud. The LLM proposes; a deterministic safety layer approves. | Python, LangGraph, RAG, MCP, pgvector, XGBoost |
| [**AutoPrint**](https://github.com/P-Suraj/AutoPrint-V4) | Upload a PDF from your phone and the shop printer prints it. Piloted in 12 print shops across Hyderabad and Kerala; V4 is the rebuilt version. | React, FastAPI, PostgreSQL, C# .NET |
| [**FinFlow**](https://github.com/P-Suraj/FinFlow-Distributed-Merchant-Payment-Processing-Platform) | Merchant payment platform with ledger accounting, where a retried payment can never charge twice. | Java, Spring Boot, Redis, RabbitMQ |
| [**DocuBrain**](https://github.com/P-Suraj/DocuBrain-Backend) | Chat with your PDFs: local embeddings, vector search and Llama 3.3 answering from your own documents. | Node.js, MongoDB Vector Search |
| [**SyncSpace**](https://github.com/P-Suraj/SyncSpace) | Real-time collaborative code editor where many people type at once without conflicts, using CRDTs. | Node.js, Socket.io, React, Yjs |

## Inside EVA Agent

```mermaid
flowchart TD
    U(["User asks:<br/>Send Rs 500<br/>to Ravi"]) --> L["LLM plans<br/>the transfer"]
    L --> S
    subgraph S["Deterministic safety layer"]
        direction LR
        A["Authenticate"] --> Z["Authorize"] --> P["Policy<br/>check"] --> R["Fraud<br/>score"]
    end
    S --> H{"Human<br/>approves?"}
    H -->|Yes| X["Execute<br/>exactly once"]
    H -->|No| N["Reject and<br/>explain why"]
    classDef ai fill:#1f3a5f,stroke:#36bcf7,color:#ffffff
    classDef ok fill:#14532d,stroke:#22c55e,color:#ffffff
    classDef bad fill:#7f1d1d,stroke:#ef4444,color:#ffffff
    classDef gate fill:#3b2f00,stroke:#facc15,color:#ffffff
    class L ai
    class X ok
    class N bad
    class A,Z,P,R,H gate
```

The model never touches money directly. Every action it proposes passes the same checks a bank would run, so a confused or manipulated model cannot move funds.

## Inside AutoPrint

```mermaid
flowchart LR
    P["Phone<br/>uploads PDF"] --> W["Web app<br/>React"]
    W --> API["API<br/>FastAPI"]
    API --> DB[("PostgreSQL")]
    DB --> D["Shop app<br/>C# .NET"]
    D --> K{"Shopkeeper<br/>approves"}
    K --> PR["Printer<br/>prints"]
    classDef user fill:#1f3a5f,stroke:#36bcf7,color:#ffffff
    classDef cloud fill:#312e81,stroke:#818cf8,color:#ffffff
    classDef shop fill:#14532d,stroke:#22c55e,color:#ffffff
    class P user
    class W,API,DB cloud
    class D,K,PR shop
```

No USB drives and no WhatsApp downloads: the file goes straight from the customer to the shop printer. Every business rule lives in the database, so the web app and the shop app can never disagree.

## Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,java,cpp,c,ts,js,react,fastapi,spring,nodejs,postgres,redis,mongodb,docker,aws,git,githubactions,linux&perline=9" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/RAG-6E40C9?style=flat-square" />
  <img src="https://img.shields.io/badge/MCP-000000?style=flat-square" />
  <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" />
  <img src="https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white" />
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" />
</p>

## Recognition

- Flipkart GRiD 8.0, National Semi-Finalist (2026)
- Salesforce Agentblazer Champion (2026)
- CodeChef 4-star, 300+ DSA problems solved
- Research assistant, computer vision anomaly detection, Amrita
- Mentor, Programming Club of Amritapuri
