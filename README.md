# Margent — Agentic AI Marketing Platform for Vietnamese Small Businesses

> **Built for GDGoC Hackathon Vietnam 2026** | Team: Bún thịt nướng

---

## 📋 Table of Contents
- [Overview](#overview)
- [The Problem](#the-problem)
- [Solution Architecture](#solution-architecture)
- [Tech Stack](#tech-stack)
- [Agent Pipeline](#agent-pipeline)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Development Roadmap](#development-roadmap)
- [Team](#team)
- [License](#license)

---

## 🎯 Overview

**Margent** is an agentic AI marketing platform built specifically for Vietnamese small business owners. Unlike generic AI writing tools, Margent starts with **strategy**, not just content — guiding owners through building a high-value offer using Alex Hormozi's proven **$100M Offers** and **$100M Leads** frameworks, then automatically generating and publishing social media content every week.

The system tracks engagement results and improves its approach over time through autonomous feedback loops, requiring only minimal, optional involvement from the business owner.

---

## 🚨 The Problem

Vietnam has **~920,000 small businesses** (98% of all registered companies), yet:

- **83%** have no one on their team with marketing expertise
- **37%** have no way to measure whether their marketing works
- Hiring a marketing agency costs **12–75M VND/month** — out of reach for most
- Global tools (Hootsuite, HubSpot) are expensive, Western-centric, and don't understand Vietnamese consumer behavior
- AI tools like ChatGPT write posts but don't help owners figure out **what to say** or **why people should buy**

**The result:** Owners post inconsistently with no strategy, no measurement, and no improvement loop.

---

## 🏗️ Solution Architecture

Margent operates in **two stages**:

### Stage 1: Guided Setup (One-time)
A human-in-the-loop onboarding flow where specialized AI agents help the owner build:

| Agent | Output |
|-------|--------|
| **Market Research Agent** | Market viability assessment (Green/Yellow/Red) |
| **Offer Builder Agent** | Complete Grand Slam Offer document |
| **Lead Magnet Agent** | Free offer designed to attract pre-buyers |
| **Knowledge Base Interview Agent** | Structured library of owner insights, stories, and expertise |

### Stage 2: Automated Weekly Cycle (Runs Autonomously)
Once setup is complete, the system runs automatically:

```
Content Engine → Social Media Posts → Metrics Collector → Strategy Analyzer → [Feedback Loop]
```

**Monthly:** The system revisits the offer and lead magnet, recombining components based on performance data.

---

## 🛠️ Tech Stack

### Core Infrastructure
| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | React (Vercel) | Owner dashboard & chatbot interface |
| **Backend API** | Python FastAPI (Google Cloud Run) | REST API, auto-scaling |
| **Task Queue** | Celery + Redis | Distributed agent workflow execution |
| **Database** | Supabase (PostgreSQL + pgvector) | Shared memory, vector search |
| **Agent Framework** | LangGraph | Stateful multi-agent orchestration |
| **Automation** | n8n | Scheduled publishing pipeline |
| **Social API** | Ayrshare | Multi-platform publishing (Facebook, TikTok, Instagram) |

### AI/ML Layer
- **Claude API** — LLM backbone for all strategic agents
- **Kie.ai** — AI image and video generation
- **Trend Bandit** — Weekly multi-armed bandit for content optimization
- **Strategy Bandit** — Monthly strategic decision optimization

---

## 🤖 Agent Pipeline

The system is built as a **pipeline of specialized AI agents**, where each agent has one job and runs autonomously:

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Market Agent   │────→│   Offer Agent   │────→│  Magnet Lead    │
│                 │     │                 │     │     Agent       │
└─────────────────┘     └─────────────────┘     └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 ↓
                    ┌─────────────────┐
                    │   Insight Agent │ ←── 10-question knowledge interview
                    │  (Generates     │     (owner provides real stories)
                    │   questions)    │
                    └─────────────────┘
                                 ↓
                    ┌─────────────────┐
                    │  Strategy Agent │ ←── Orchestrates weekly content strategy
                    │                 │
                    └────────┬────────┘
                             ↓
              ┌──────────────┼──────────────┐
              ↓              ↓              ↓
        ┌─────────┐    ┌─────────┐    ┌─────────┐
        │ Content │    │  Image  │    │  Video  │
        │  Agent  │    │  Agent  │    │  Agent  │
        └─────────┘    └─────────┘    └─────────┘
```

**Key Agentic Behaviors:**
- **Goal-Driven:** Each agent has a verifiable objective with structured output
- **Planning:** Agents validate knowledge sufficiency before proceeding; autonomously research if gaps exist
- **Autonomy:** Independent tool-calling (research, validate, generate) without step-by-step instructions
- **Human-in-the-Loop:** Strategic pause points during onboarding for owner input; fully automated after setup
- **Feedback Loop:** Performance data feeds back to continuously improve strategy

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- Node.js 18+
- Docker (for containerized deployment)
- Supabase account
- Redis Cloud or local Redis
- API keys: Anthropic (Claude), Ayrshare, Kie.ai

### Installation

```bash
# Clone the repository
git clone https://github.com/your-org/margent.git
cd margent

# Backend setup
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Frontend setup
cd ../frontend
npm install

# Environment configuration
cp .env.example .env
# Edit .env with your API keys and database credentials
```

### Running Locally

```bash
# Start Redis (if local)
redis-server

# Start Celery worker
cd backend
celery -A app.celery worker --loglevel=info

# Start FastAPI backend
uvicorn app.main:app --reload --port 8000

# Start frontend (new terminal)
cd frontend
npm run dev
```

### n8n Automation Setup
1. Deploy n8n on Hostinger VPS or locally
2. Import workflow from `automation/n8n-social-publishing.json`
3. Configure Supabase and Ayrshare credentials
4. Set Cron trigger for publishing schedule

---

## 📁 Project Structure

```
margent/
├── backend/
│   ├── app/
│   │   ├── agents/              # LangGraph agent implementations
│   │   │   ├── market_agent.py
│   │   │   ├── offer_agent.py
│   │   │   ├── magnet_agent.py
│   │   │   ├── insight_agent.py
│   │   │   ├── strategy_agent.py
│   │   │   ├── content_agent.py
│   │   │   ├── image_agent.py
│   │   │   └── video_agent.py
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   └── supabase.py
│   │   ├── api/                 # FastAPI routes
│   │   ├── models/           
│   │   │   ├── ayrshare.py
│   │   │   ├── bandit.py
│   │   │   └── kie_ai.py
│   │   ├── tasks/           
│   │   │   ├── ayrshaagent_task.py
│   │   │   └── celery_app.py 
│   │   ├── utils/
│   │   └── main.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/          # React components
│   │   ├── pages/               # Dashboard, onboarding flows
│   │   ├── lib/
│   │   ├── store/
│   │   └── hooks/
├── automation/
│   └── n8n-social-publishing.json  # n8n workflow export
├── docs/
│   └── architecture/            # System diagrams
└── README.md
```

---

## 📅 Development Roadmap

### MVP Build (Hackathon: Apr 6–17, 2026)
| Sprint | Dates | Focus | Deliverables |
|--------|-------|-------|--------------|
| Sprint 1 | Apr 6–8 | Infrastructure | Supabase schema, FastAPI skeleton, Celery+Redis, React scaffold, n8n VPS |
| Sprint 2 | Apr 9–12 | Onboarding agents + Feedback loop | Market/Offer/Magnet/Insight agents in LangGraph; Trend/Strategy Bandit |
| Sprint 3 | Apr 13–15 | Automation layer | Content/Image/Video agents; n8n → Ayrshare pipeline live |
| Sprint 4 | Apr 16–17 | Integration & demo | End-to-end testing, demo walkthrough |

### Post-Hackathon Roadmap
| Phase | Timeline | Focus |
|-------|----------|-------|
| **Closed Beta** | May–Jul 2026 | 10–20 real Vietnamese SME users; validate content quality & UX |
| **Public Launch** | Aug–Dec 2026 | Three pricing tiers live; LinkedIn & YouTube Shorts support |
| **Scale & Expand** | 2027 | B2B white-label for agencies; Zalo OA integration |

---

## 💰 Pricing Tiers (Indicative)

| Tier | Price | Includes |
|------|-------|----------|
| **Foundation** | 1,500,000₫/mo | Full onboarding (market validation, offer building, lead magnet, knowledge base). No automation. |
| **Growth** | 3,500,000₫/mo | Foundation + automated weekly cycle on 1 platform (~30 posts/mo), AI images, analytics, weekly strategy updates |
| **Scale** | 10–12M₫/mo | Growth expanded to 2 platforms (7 posts/week each) + short-form video scripts + cross-platform optimization |

---

## 👥 Team

| # | Name | Role |
|---|------|------|
| 1 | **Tran Thuy Thuy Truc** | Project Lead & AI Agent Architecture |
| 2 | **Le Nguyen Viet Dang** | Market Research & Business Analysis |
| 3 | **Nguyen Quoc Tien Dat** | n8n Automation & Technical Implementation |
| 4 | **Nguyen Dang Hien** | Pipeline Design & End-to-End Technical Stack |

---

## 📬 Contact

- **Email:** tranthuythuytruc@gmail.com
- **Phone:** (+84) 347 767 131

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Framework methodology based on **Alex Hormozi's** *$100M Offers* and *$100M Leads*
- Built for **GDGoC Hackathon Vietnam 2026**

---

**Margent** — *Strategy first. Content that converts. Improvement that compounds.*