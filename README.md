<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Suraj%20Pandavula&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Agentic%20AI%20%C2%B7%20Automation%20%C2%B7%20Backend%20Systems&descAlignY=58&descSize=18" width="100%" />

<a href="https://github.com/P-Suraj"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=36BCF7&center=true&vCenter=true&width=620&lines=I+build+AI+agents+that+are+safe+with+money;I+ship+automation+that+runs+in+real+shops;Python+%C2%B7+Java+%C2%B7+C%2B%2B+%C2%B7+TypeScript;B.Tech+CSE+%40+Amrita+Vishwa+Vidyapeetham" alt="Typing intro" /></a>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-suraj--pandavula-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/suraj-pandavula/)
![Location](https://img.shields.io/badge/Hyderabad-India-FF9933?style=for-the-badge&logo=googlemaps&logoColor=white)
![Open to](https://img.shields.io/badge/Open_to-Internships_2027-2ea44f?style=for-the-badge)

</div>

---

### 🧑‍💻 About me

I like building systems that leave the laptop and survive real users. I have taken software into print shops and water supply shops, and I build AI agents where the model reasons but deterministic code decides.

```yaml
focus:      [Agentic AI, Automation, Backend & Distributed Systems]
shipping:   AutoPrint (print shops) · SmartPipe (IoT water dispensing)
principles: ["safety before autonomy", "exactly-once over at-least-once", "test it in the field"]
```

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

### 🛡️ [EVA Agent](https://github.com/P-Suraj/EVA-Agent-Agentic-AI-for-Banking-Fraud-Detection-Transaction-Investigation)
An AI banking assistant that investigates transactions and responds to fraud. The LLM proposes, a deterministic safety layer approves.

`Python` `LangGraph` `RAG` `MCP` `pgvector` `XGBoost`

</td>
<td width="50%" valign="top">

### 🖨️ [AutoPrint](https://github.com/P-Suraj/AutoPrint-V4)
Upload a PDF from your phone and the shop printer prints it. Piloted in 12 print shops across Hyderabad and Kerala; V4 is the rebuilt version.

`React` `FastAPI` `PostgreSQL` `C# .NET` `Razorpay`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 💳 [FinFlow](https://github.com/P-Suraj/FinFlow-Distributed-Merchant-Payment-Processing-Platform)
A merchant payment platform with ledger accounting, where a retried payment can never charge twice.

`Java` `Spring Boot` `Redis` `RabbitMQ` `PostgreSQL`

</td>
<td width="50%" valign="top">

### 📄 [DocuBrain](https://github.com/P-Suraj/DocuBrain-Backend)
Chat with your PDFs: local embeddings, vector search and Llama 3.3 answering from your own documents.

`Node.js` `MongoDB Vector Search` `RAG`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ✍️ [SyncSpace](https://github.com/P-Suraj/SyncSpace)
A real-time collaborative code editor where many people type at once without conflicts, using CRDTs.

`Node.js` `Socket.io` `React` `Yjs`

</td>
<td width="50%" valign="top">

### 🔗 [URL Shortener](https://github.com/P-Suraj/url-shortener)
A full-stack link shortener with Redis caching and click analytics.

`Node.js` `Express` `Redis` `MongoDB`

</td>
</tr>
</table>

## 🧠 How EVA Agent keeps AI safe around money

```mermaid
flowchart TD
    U(["User asks:<br/>Send Rs 500 to Ravi"]) --> L["LLM plans<br/>the transfer"]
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

> **The AI reasons. Deterministic code decides.** The model never touches money directly, so a confused or manipulated model cannot move funds.

## 🖨️ How AutoPrint gets a PDF from a phone to a printer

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

> No USB drives, no WhatsApp downloads: the file goes straight from the customer to the shop printer. Every business rule lives in the database, so the web app and the shop app can never disagree.

## 🛠️ Tech stack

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

## 🏆 Highlights

- 🥇 **Flipkart GRiD 8.0** National Semi-Finalist (2026)
- 🤖 **Salesforce Agentblazer Champion** 2026
- ⭐ **CodeChef 4★** · 300+ DSA problems solved
- 🔬 Research assistant in computer vision anomaly detection at Amrita
- 🧑‍🏫 Mentor at the Programming Club of Amritapuri

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer" width="100%" />
