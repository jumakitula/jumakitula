<div align="center">
  <h1>Juma Bakari Kitula</h1>
  <p><strong>AI Engineer · Agentic Systems & Full-Stack LLM Applications</strong></p>
  <p>
    Architecting autonomous agent swarms, stateful multi-step orchestration, Hybrid RAG pipelines (vector + relational), and production AI infrastructure.
  </p>
  <p>
    <a href="https://jumaportfolio-sigma.vercel.app">
      <img src="https://img.shields.io/badge/Portfolio-12254A?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
    </a>
    <a href="https://www.linkedin.com/in/juma-bakari">
      <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="https://medium.com/@JumaKitula">
      <img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white" alt="Medium" />
    </a>
    <a href="mailto:jumakitula0@gmail.com">
      <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
  </p>
</div>

---

### Agentic Swarm Architecture (Live Orchestration Pattern)

```mermaid
flowchart LR
    Input([Incoming Event / Query]) --> Supervisor{Supervisor Router<br/>LangGraph State}
    
    Supervisor -->|Schema & Context| Profiler[Profiler Agent<br/>Metadata & Intent]
    Supervisor -->|Semantic + SQL| RAG[Hybrid RAG Agent<br/>pgvector + PostgreSQL]
    Supervisor -->|Code & Actions| Executor[Worker Swarm<br/>PySpark / Tool Calling]
    
    Profiler --> Validator{Guardrail &<br/>Schema Check}
    RAG --> Validator
    Executor --> Validator
    
    Validator -->|Pass| Output([Verified Output / HITL])
    Validator -->|Drift / Error| Healer[Healing Agent<br/>Self-Correcting Retry]
    Healer -->|Regenerated Logic| Supervisor

    style Supervisor fill:#12254A,stroke:#38bdf8,stroke-width:2px,color:#ffffff
    style Profiler fill:#1e293b,stroke:#818cf8,stroke-width:1.5px,color:#ffffff
    style RAG fill:#1e293b,stroke:#34d399,stroke-width:1.5px,color:#ffffff
    style Executor fill:#1e293b,stroke:#fbbf24,stroke-width:1.5px,color:#ffffff
    style Validator fill:#0f172a,stroke:#f472b6,stroke-width:2px,color:#ffffff
    style Healer fill:#450a0a,stroke:#f87171,stroke-width:1.5px,color:#ffffff
    style Output fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#ffffff
