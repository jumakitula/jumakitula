<!-- Animated Wave Header -->
<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1E293B,100:0284C7&height=210&section=header&text=Juma%20Bakari%20Kitula&fontSize=42&fontColor=F8FAFC&fontAlignY=38&desc=AI%20Engineer%20%E2%80%A2%20Autonomous%20Agent%20Swarms%20%26%20Hybrid%20RAG%20Systems&descSize=16&descAlignY=60&descColor=38BDF8&animation=fadeIn" alt="Header" />
</div>

<div align="center">
  <a href="https://jumaportfolio-sigma.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-0F172A?style=for-the-badge&logo=vercel&logoColor=38BDF8" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/juma-bakari">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://medium.com/@JumaKitula">
    <img src="https://img.shields.io/badge/Writing-12100E?style=for-the-badge&logo=medium&logoColor=white" alt="Medium" />
  </a>
  <a href="mailto:jumakitula0@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</div>

<br/>

<p align="center">
  <em>Building stateful multi-agent workflows, self-healing data pipelines, and Hybrid RAG systems where LLMs reason over semantic context while relational engines enforce hard business rules.</em>
</p>

---

### Agentic Swarm Architecture

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=14&duration=2800&pause=900&color=38BDF8&background=0F172A&center=true&vCenter=true&width=760&height=42&lines=%5BSWARM+ONLINE%5D+Supervisor+%E2%9E%94+%5BProfiler+%7C+Hybrid+RAG+%7C+Executor%5D+%E2%9E%94+Self-Healing+Gate;%5BHYBRID+RAG%5D+pgvector(top_k%3D5)+%E2%88%A9+PostgreSQL(tenant_rules)+%E2%9C%93+0+Hallucinations;%5BAWS+ETL+SWARM%5D+S3+Trigger+%E2%9E%94+LangGraph+%E2%9E%94+Auto-PySpark+%E2%9E%94+Glue+%2F+Athena" alt="Swarm Telemetry" />
</div>

<br/>

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#0F172A', 'primaryTextColor': '#F8FAFC', 'primaryBorderColor': '#38BDF8', 'lineColor': '#64748B', 'secondaryColor': '#1E293B', 'tertiaryColor': '#0F172A'}}}%%
graph LR
    A((Trigger)) --> B[<b>Supervisor</b><br/><i>LangGraph Router</i>]
    B --> C[<b>Profiler Agent</b><br/><i>Schema & Intent</i>]
    B --> D[<b>Hybrid RAG</b><br/><i>pgvector + SQL</i>]
    B --> E[<b>Worker Swarm</b><br/><i>PySpark & Tools</i>]
    C & D & E --> F{<b>Guardrail</b><br/><i>Verification</i>}
    F -->|Valid| G((Shipped))
    F -->|Drift / Error| H[<b>Healer Agent</b><br/><i>Auto-Repair</i>]
    H -.->|Retry| B
