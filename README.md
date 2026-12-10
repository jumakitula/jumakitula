# 🐝 JUMA.EXE — Agent Swarm Runtime

```text
   ██╗██╗   ██╗███╗   ███╗ █████╗
   ██║██║   ██║████╗ ████║██╔══██╗
   ██║██║   ██║██╔████╔██║███████║
██╗ ██║██║   ██║██║╚██╔╝██║██╔══██║
╚█████╔╝╚██████╔╝██║ ╚═╝ ██║██║  ██║
 ╚════╝  ╚═════╝ ╚═╝     ╚═╝╚═╝  ╚═╝
    AGENTIC AI  ·  SWARM MODE  ·  v2.4
```

📍 Bangalore, India · 🎓 B.S. AI & Data Science @ Marwadi University  
📧 jumakitula0@gmail.com · 🔗 [LinkedIn](https://linkedin.com/in/juma-bakari) · 🌐 [Portfolio](https://linqs.in/POCvev)

```console
$ ./juma-agent --boot --swarm

  > booting runtime................ [ OK ]
  > loading LangGraph engine....... [ OK ]
  > warming tool-calling........... [ OK ]
  > dispatching agents............. [ OK ]  4 agents online
  > entering SWARM MODE............ [ 🐝 LIVE ]
```

---

## 🐝 THE SWARM — live view

> Agents continuously fly between **data sources** (top) and the **core engine** (middle), retrieving information and converging it into a single response. Below is a snapshot of the swarm mid-flight.

```text
   📦 schema      📦 prompts      📦 webhooks     📦 tenants
      │              │               │              │
      🤖             🤖              🤖             🤖
      ··▶            ··▶             ··▶            ··▶
      ····▶          ····▶           ····▶          ····▶
      ······▶        ······▶         ······▶        ·······▶
      ········▼      ········▼       ········▼      ·········▼
      ╔════════════════════════════════════════════════════════╗
      ║            🧠   C O R E   E N G I N E                  ║
      ║      LangGraph · tool-calling · human-in-the-loop      ║
      ╚══════════════════════════════╤═════════════════════════╝
                                     │
                                     ▼
                            ╔═══════════════════════╗
                            ║  📤  R E S P O N S E  ║
                            ║  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 100%  ║
                            ╚═══════════════════════╝
```

<details>
<summary>🎬 <b>REPLAY SWARM ANIMATION</b> — click to expand 5 frames</summary>

<br/>

**FRAME 1/5 — Agents idle at posts**
```text
   📦 schema      📦 prompts      📦 webhooks     📦 tenants
      │              │               │              │
      🤖             🤖              🤖             🤖
      
      ╔════════════════════════════════════════════════════════╗
      ║            🧠   C O R E   E N G I N E                  ║
      ╚════════════════════════════════════════════════════════╝
```

**FRAME 2/5 — Dispatching agents**
```text
   📦 schema      📦 prompts      📦 webhooks     📦 tenants
      │              │               │              │
      🤖             🤖              🤖             🤖
      ··▶            ··▶             ··▶            ··▶
      
      ╔════════════════════════════════════════════════════════╗
      ║            🧠   C O R E   E N G I N E                  ║
      ╚════════════════════════════════════════════════════════╝
```

**FRAME 3/5 — Agents grabbing data 📦**
```text
   📦 schema      📦 prompts      📦 webhooks     📦 tenants
      
      🤖             🤖              🤖             🤖
      ······▶        ······▶         ······▶        ·······▶
      ········▼      ········▼       ········▼      ·········▼
      ╔════════════════════════════════════════════════════════╗
      ║            🧠   C O R E   E N G I N E                  ║
      ╚════════════════════════════════════════════════════════╝
```

**FRAME 4/5 — Returning to core with payloads**
```text
   📦 schema      📦 prompts      📦 webhooks     📦 tenants
      
      🤖             🤖              🤖             🤖
   ◀··            ◀··              ◀··            ◀···
  ◀···           ◀···             ◀···           ◀····
      ╔════════════════════════════════════════════════════════╗
      ║            🧠   C O R E   E N G I N E                  ║
      ╚════════════════════════════════════════════════════════╝
```

**FRAME 5/5 — Synthesizing & delivering ✅**
```text
      ╔════════════════════════════════════════════════════════╗
      ║            🧠   C O R E   E N G I N E                  ║
      ║      4 streams converged · synthesizing response       ║
      ╚══════════════════════════════╤═════════════════════════╝
                                     │
                                     ▼
                            ╔═══════════════════════╗
                            ║  📤  R E S P O N S E  ║
                            ║  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 100%  ║
                            ╚═══════════════════════╝
```
</details>

---

## 🕸️ Swarm Topology

```mermaid
flowchart TD
    subgraph SRC["📦 Data Sources"]
        A1[📦 schema]
        A2[📦 prompts]
        A3[📦 webhooks]
        A4[📦 tenants]
    end

    subgraph SWARM["🐝 Agent Swarm"]
        AG1[🤖 Agent·A]
        AG2[🤖 Agent·B]
        AG3[🤖 Agent·C]
        AG4[🤖 Agent·D]
    end

    CORE{{🧠 CORE ENGINE<br/>LangGraph · tools · HITL}}
    OUT([📤 Response])

    A1 --> AG1 --> CORE
    A2 --> AG2 --> CORE
    A3 --> AG3 --> CORE
    A4 --> AG4 --> CORE
    CORE --> OUT

    style CORE fill:#4A90E2,color:#fff,stroke:#2C5F9E
    style OUT  fill:#50C878,color:#fff,stroke:#2E9950
    style SRC  fill:#FFF4E1,color:#8A4B00
    style SWARM fill:#EAF6FF,color:#1A5FA0
```

---

## 📡 Live Agent Feed

```console
[ 10:42:01 ] 🐝 SWARM        → dispatching 4 agents
[ 10:42:02 ] 🤖 Agent-Schema → grabbed 📦 schema (9+ file formats)
[ 10:42:03 ] 🤖 Agent-Prompt → grabbed 📦 prompt library
[ 10:42:04 ] 🤖 Agent-Hook   → grabbed 📦 webhook map
[ 10:42:05 ] 🤖 Agent-Tenant → grabbed 📦 tenant configs
[ 10:42:06 ] 🧠 CORE         → synthesizing 4 streams...
[ 10:42:07 ] 🧠 CORE         → tool_call: search_products("shoes")
[ 10:42:08 ] 🧠 CORE         → response ready
[ 10:42:09 ] 📤 OUTPUT       → delivered in 8.42s ✅
```

---

## 🧬 Swarm Hubs — where I deploy agents

| Hub | What the swarm does |
|----|---------------------|
| 🧠 **LangGraph / LangChain** | multi-agent orchestration · state graphs · tool-calling · HITL |
| ⚙️ **FastAPI + Pydantic + SQLModel** | the API backbone the swarm calls into |
| 🗄️ **PostgreSQL + pgvector + Redis** | semantic memory · fast retrieval · caching |
| ☁️ **AWS** *(Lambda · S3 · Glue · DynamoDB · Athena)* | the arena the swarm operates in |
| 🔌 **Telegram · WhatsApp · Instagram · Webhooks** | the channels agents speak on |
| 🔭 **Docker · Langfuse · CI/CD** | observability for every agent trace |

---

## 🎯 Missions — Swarm in Action

### 🛒 MISSION 01 — Multi-Tenant Sales Agent
```text
  📦 tenant_A ──🤖──▶ 🧠 CORE ──🤖──▶ 📤 WhatsApp reply
  📦 tenant_B ──🤖──▶ 🧠 CORE ──🤖──▶ 📤 Telegram reply
  📦 tenant_C ──🤖──▶ 🧠 CORE ──🤖──▶ 📤 Instagram reply
                                   ──🤖──▶ 📤 Web chat reply
```
> ONE LangGraph workflow · many businesses · YAML-configurable personas · provider-agnostic model switching.

### ☁️ MISSION 02 — Multi-Agent ETL Pipeline on AWS
```text
  📦 S3 raw ──🤖 Profiler ──▶ 🧠 LangGraph ──🤖 Engineer ──▶ 📤 Silver Parquet
                                            ──🤖 Analytics ─▶ 📤 Gold Aggregate
                                            ──🤖 Healer    ─▶ 📤 retry ↺
```
> Infers schemas across 9+ file formats · auto-generates PySpark → Glue · self-healing retries.

### 🌾 MISSION 03 — HairTool AI
```text
  📦 user_img ──🤖──▶ 🧠 CORE ──🤖──▶ 📤 hair-loss detection
```
> 🥈 Finalist · Taiwan Best AI Awards 2026.

---

## 🏆 Trophy Shelf

```text
 🥈  Taiwan Best AI Awards 2026      ──  HairTool AI (Finalist)
 🌏  Mirai Innovation Research (MIRI) ──  Osaka, Japan · 2026 (Accepted)
 🧠  Google Product Expert · Gemini   ──  Oct 2026 → Present
 🎓  Google Student Ambassador        ──  May 2026 → Nov 2026
 📜  AI Agriculture Patent            ──  Smart-agri AI system
 🥇  Genius Cup 2019                  ──  1st Runner-Up · Dar es Salaam
```

**Guilds I fly with:**
```text
 🏯 AWS User Group Rajkot      → Cloud Community Volunteer
 🏯 WordPress Dar es Salaam    → Meetup Co-Organizer
 🏯 Google Student Ambassadors → Campus Ambassador
 🏯 Gemini Community           → Product Expert
```

---

## 🕹️ Co-op Mode — Summon the swarm

Want to run a mission together?

[![LinkedIn](https://img.shields.io/badge/▶_ADD_FRIEND-LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/juma-bakari)
[![Email](https://img.shields.io/badge/✉_SEND_MESSAGE-Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jumakitula0@gmail.com)
[![Portfolio](https://img.shields.io/badge/🌐_VIEW_PORTFOLIO-linqs.in-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://linqs.in/POCvev)

---

```text
   🐝 the swarm is still running...
      agents: 4 · status: 🟢 ACTIVE · uptime: ∞
        ── "The best AI doesn't just answer — it orchestrates." ──
                        — Juma Bakari
```
