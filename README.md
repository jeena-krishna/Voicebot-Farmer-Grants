# 🌾 USDA Farmer Voice Assistant

> **An AI-powered real-time voice agent that helps farmers navigate USDA services, discover grants, fill forms, and access market data — all through natural conversation.**

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](./Dockerfile)
[![Azure](https://img.shields.io/badge/Azure-Cloud-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)

---

## 🏗️ System Architecture

![Architecture Diagram](images/Farmer-Voicebot.png)

The system is built around a **low-latency WebSocket pipeline** that connects speech recognition, an LLM reasoning engine, and text-to-speech synthesis into a seamless conversational loop. Farmers speak naturally and the agent performs real actions — searching grants, filling PDF forms, fetching live commodity prices, and more.

**Two-service design:**

| Service | Port | What It Does |
| --- | --- | --- |
| **Voice Agent** (Python / aiohttp) | `8080` | Orchestrates the STT → LLM → TTS pipeline, handles PDF operations, tool execution |
| **Web Interface** (Next.js / React 19) | `3000` | Modern UI with voice/text modes, live form preview, Microsoft SSO authentication |

---

## ✨ Core Capabilities

### 🎙️ Voice & Text Interaction
- **Dual input modes** — seamlessly switch between speaking and typing
- **Audio-reactive UI** with animated ripple feedback during voice input
- **Context-aware filler phrases** during tool execution (no awkward silence)
- **Configurable voice** — choose speaker, adjust rate (0.5x–2.0x)
- **Sentence-level TTS streaming** for near-instant audio response

### 📋 Intelligent Form Filling
- **Universal PDF support** — automatically understands any USDA form dropped into the `Document/` folder
- **Live PDF preview** — resizable side panel shows the form being populated in real-time
- **Voice-guided field collection** — one field at a time with validation (email, phone, ZIP, SSN, dates)
- **Auto-save** after each field update, email delivery of completed forms with chat transcript

### 📊 Market Intelligence
- **Real-time commodity prices** via USDA MARS API (corn, soybeans, and more)
- **Local grain bids** — state-specific daily reports
- **Production statistics** from NASS QuickStats — acreage, yield, historical data
- **State/county rankings** by commodity production

### 🏦 Grant & Program Discovery
- **Unified search across 139+ USDA programs** from 3 sources (FSA, Rural Development, Deadlines)
- **Relevance-scored results** with eligibility matching based on farm operation type
- **Source filtering** — narrow by FSA, RD, or deadline-based programs

### 📰 News, Alerts & Services
- **State-specific USDA press releases** and FSA news
- **Disaster declarations** and emergency program alerts
- **Service center locator** — find nearest FSA/NRCS offices by state/county

### 💾 Session Management
- **Auto-generated summaries** — on goodbye, get a 3-5 bullet recap of the conversation
- **Chat transcript PDF** generated via ReportLab and emailed automatically
- **Cloud logging** — session transcripts (JSON) saved to Azure Blob Storage
- **Privacy-first audio** — optional recording with voice-activated opt-out

---

## 🛠️ Tech Stack

| Layer | Technology |
| --- | --- |
| **Backend** | Python 3.11+ / aiohttp |
| **LLM** | Azure OpenAI Responses API (with chain-of-thought reasoning) |
| **Speech** | Azure Cognitive Services Speech SDK (STT + TTS) |
| **Frontend** | Next.js 16 / React 19 / Tailwind CSS v4 |
| **Authentication** | NextAuth.js v5 + Microsoft Entra ID (SSO) |
| **PDF Processing** | pypdf (form filling) + ReportLab (transcript generation) |
| **Storage** | Azure Blob Storage (transcripts & recordings) |
| **Caching** | cachetools (TTL-based, per-domain) |
| **Containerization** | Docker + Docker Compose |

---

## 🚀 Getting Started

### Prerequisites

- **Docker** (recommended) or Python 3.11+ & Node.js 18+
- **Azure OpenAI Service** with a Responses API compatible deployment
- **Azure Speech Service** key & region
- **Microsoft Entra ID** app registration (for SSO)
- **SMTP credentials** for form email delivery (e.g., Gmail App Password)
- **Azure Storage Account** (optional — for transcript/recording persistence)

### Setup

```bash
# Clone the repository
git clone https://github.com/jeena-krishna/Voicebot-Farmer-Grants.git
cd Voicebot-Farmer-Grants

# Configure environment
cp .env.example .env
# Edit .env with your Azure keys, auth credentials, and SMTP config
```

### Run with Docker (Recommended)

```bash
docker compose up --build
```

This spins up both services:
- **Voice Agent API** → http://localhost:8080
- **Web UI** → http://localhost:3000

### Run Locally (Development)

**Backend:**
```bash
pip install -r requirements.txt
cd src
python web_voice_agent.py
```

**Frontend:**
```bash
cd web_ui_nextjs
npm install
npm run dev
```

---

## 📁 Project Structure

```
├── docker-compose.yml          # Two-service container orchestration
├── Dockerfile                  # Multi-stage Python build (non-root)
├── requirements.txt            # Python dependencies
├── prompts/
│   └── USDA.yml                # Voice persona & system prompt
├── Document/                   # PDF forms (auto-discovered by the agent)
├── src/
│   ├── web_voice_agent.py      # WebSocket server & main orchestrator
│   ├── llm_stream.py           # Azure OpenAI Responses API integration
│   ├── stt_stream.py           # Speech-to-Text handler
│   ├── tts_stream.py           # Text-to-Speech handler
│   ├── config.py               # Environment & configuration loader
│   ├── cache_manager.py        # TTL-based caching layer
│   ├── result_formatter.py     # Tool output formatting for LLM context
│   ├── blob_storage.py         # Azure Blob Storage integration
│   └── mcp_tools/              # Model Context Protocol tool modules
│       ├── form_tools.py       # PDF form filling & email delivery
│       ├── nass_tools.py       # NASS QuickStats queries
│       ├── usda_tools.py       # AMS Market News API
│       ├── unified_programs_tools.py  # Grant & program search
│       ├── service_center_tools.py    # FSA/NRCS office locator
│       ├── news_tools.py       # Ag news & disaster alerts
│       └── utils.py            # Shared utilities
├── web_ui_nextjs/              # Next.js frontend application
│   ├── app/                    # App router (layout, pages, API routes)
│   ├── auth.ts                 # Microsoft Entra ID SSO configuration
│   ├── components/             # React components (Header, Chat, Controls, etc.)
│   ├── hooks/                  # Custom hooks (WebSocket, audio, theme)
│   └── public/
│       └── audio-processor.js  # AudioWorklet processor (16kHz PCM)
├── cache/                      # Pre-scraped USDA reference data (JSON)
└── images/                     # Architecture diagrams
```

---

## 🔒 Security & Privacy

- **Enterprise SSO** via Microsoft Entra ID — only authenticated users access the system
- **Memory-only audio processing** by default — no data retained unless explicitly enabled
- **User-controlled recording** — voice command to stop recording instantly deletes session audio
- **Local PDF handling** — forms processed within the container, deleted after email delivery
- **Non-root Docker container** with health checks (UID 1000)

---

## 📝 License

This project is for educational and demonstration purposes.
