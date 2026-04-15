<div align="center">

# 🌌 Flow Nexus AI

### *Proprietary Artificial Intelligence Platform.*

[![React](https://img.shields.io/badge/React-19-61dafb?style=for-the-badge&logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178c6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite)](https://vite.dev)

**[🌐 justgoflow.com](https://justgoflow.com)**

</div>

---

## 📖 About the Project

Flow Nexus is a comprehensive, proprietary Artificial Intelligence platform engineered from the ground up to operate as a highly capable conversational language system. Entirely designed as an alternative to public cloud models (like ChatGPT or Claude), Flow Nexus combines advanced natural language processing, real-time voice conversations, deep file analysis, and long-term memory into a single, unified AI ecosystem.

Developed entirely by Muhammed Akboğa, this application is not merely an API interface—it is framed as a complete, self-governing intelligence engine capable of deep contextual understanding, multi-language translation, and dynamic persona adaptation.

---

## 🧑‍💻 Developer & AI Architect

| Field | Info |
|---|---|
| 👤 **Name** | Muhammed Akboğa |
| 🛠️ **Role** | Software Developer, AI Developer, Systems Architecture |
| 🌐 **Website** | [justgoflow.com](https://justgoflow.com) |
| 🐙 **GitHub** | [@muhammedakboga00](https://github.com/muhammedakboga00) |
| 🎬 **YouTube** | [@muhammedakboga0](https://youtube.com/@muhammedakboga0) |
| 💼 **LinkedIn** | [muhammedakboga0](https://linkedin.com/in/muhammedakboga0) |

---

## ✨ Features

### 🧠 Flow Nexus AI Engine
- Proprietary inference pipeline constructed over a highly secure, server-side Node.js architecture
- Two distinct cognitive reasoning models: **Fast (Seri)** for rapid generative tasks, and **Deep (Derin)** for complex analytical processing
- Advanced stream-processing (SSE — Server-Sent Events) network; AI tokens are generated and emitted character by character with near-zero latency
- Tunable AI Neural Persona: Flow Nexus naturally adapts its communication style, identity definition, and cognitive constraints based on real-time system parameters
- RLHF-inspired feedback loop: User feedback directly impacts active session quality guidelines

### 🎙️ Real-Time AI Voice Synthesis
- Zero-latency bidirectional audio streaming utilizing modern WebSocket protocols directly over the Nexus AI engine
- Direct PCM audio processing (Web Audio API + AudioWorklet)
- Two exceptionally natural AI voices featuring emotional cadence: **Female (Pelin / Aoede)** and **Male (Berke / Charon)**
- Seamless background execution capability (Media Session API)
- Out-of-the-box acoustic echo cancellation, algorithmic noise suppression, and automatic gain control

### 🔐 Authentication and User Management
- Supabase Auth-powered secure credentialing system
- Identity login via Google OAuth
- Cryptographic email verification flow
- Fully isolated user data siloing to ensure rigorous data privacy

### 💬 Memory & Chat Management
- Persistent infinite-context AI chat histories mapped directly to the cloud
- Real-time multi-device cloud synchronization (`postgres_changes` subscription)
- Temporary offline-capable local storage processing for unauthorized guest interactions
- Absolute control over the model's processing stream (AbortController-based generation halting)

### 📁 Perception & Media Processing
- In-depth vision models capable of real-time image analysis (inline base64 encoding logic)
- Multi-file, multi-modal contextual understanding matrix
- Native support and intelligent text extraction for JPEG, PNG, WebP, PDF documents, and raw text files

### 🌍 Global Language Capabilities (i18n)
The Flow Nexus AI is capable of flawless conversational translation and interface support for 15 languages:

| | | | | |
|---|---|---|---|---|
| Turkish | English | French | German | Italian |
| Spanish | Portuguese | Hindi | Indonesian | Vietnamese |
| Japanese | Korean | Russian | Arabic | Simplified Chinese |

- Full RTL (right-to-left) architectural rendering for Arabic natively

### ⚙️ Deep Interface Customization
- Responsive Light / Dark / System-reactive theme integration
- 12 unique chromatic accent colors
- Typographic scaling optimized for code and text readability
- Ultra-modern transparent background rendering (Opaque Mode)
- High-fidelity haptic feedback matrices for mobile deployments

### 🎨 The Interface
- Premium Framer Motion structural transitions and routing
- Mathematical background blob generation (Animated Visuals)
- Fully adaptive DOM structure for seamless porting between mobile and desktop setups
- Intelligent AI quota and hardware load distribution algorithms

---

## 🏗️ Technical Architecture

### 📂 Overall Structure

```text
the-flow-nexus/
├── 📁 src/
│   ├── App.tsx                 # Main application component and view router
│   ├── main.tsx                # Application entry point
│   ├── index.css               # Global styles and Tailwind directives
│   ├── constants.ts            # Processing constants
│   ├── 📁 components/          # GUI components
│   │   ├── ChatInput.tsx       # Multi-modal input buffer and file uploads
│   │   ├── ChatMessageList.tsx # AI Token rendering engine
│   │   ├── Sidebar.tsx         # Session tracking sidebar
│   │   ├── SettingsView.tsx    # Neural parameters config panel
│   │   ├── 📁 VoiceChatOverlay   # Voice synthesis interface
│   │   └── 📁 AICoreVisuals      # SVG mathematical engine representations
│   ├── 📁 hooks/
│   │   ├── useAppLogic.tsx     # Application state orchestration
│   │   ├── useChatLogic.ts     # AI Engine interaction and memory states
│   │   ├── useVoiceChat.ts     # Voice synthesis WebSocket engine
│   │   └── useSpeech.ts        # Text-to-speech fallback engine
│   ├── 📁 lib/
│   │   └── supabase.ts         # Cloud DB bridge 
│   ├── 📁 i18n/                # 15-language UI mapping packages
│   └── 📁 utils/
│       └── transcriptUtils.ts  # NLP transcript parsing via Web Speech
├── server.ts                   # Secure processing core and API bridging
├── system-persona.ts           # Flow Nexus core personality training parameters
├── vite.config.ts              # Vite bundling instruction
└── package.json
```

### 🖥️ The Flow Processing Backend (server.ts)

The platform is fortified by a uniquely developed Node/Express.js core that acts as the guardian and primary distributor of the AI processing loads.

1. **AI Processing Pipeline** — Securely manages all complex parameter tuning and system instructions directly through server-side protocols, bypassing client vulnerabilities and initiating high-speed SSE token generation streams.
2. **Audio Sync Endpoint** — Exclusively issues secure cryptographic tokens required for bypassing the WebSocket gates on voice interactions.
3. **Database Bridging** (`/api/supabase/*`) — Strictly encapsulates the entire Supabase API SDK traffic back through the Node.js core to prevent malicious front-end manipulation.

---

## 🛠️ Technologies Used

### 🎨 Frontend Ecosystem
| Technology | Application |
|---|---|
| **React 19 & TypeScript 5.8** | Core framework and type-safe data handling |
| **Vite 8 & Tailwind CSS 4** | Build optimizations and mathematical styling |
| **Framer Motion 12** | Visually simulating fluid AI intelligence |

### ⚙️ Core Engineering Framework
| Technology | Application |
|---|---|
| **Express.js & Node.js** | Safe algorithmic data piping and load management |
| **Flow Nexus API** | The proprietary language model engine integration |
| **WebSockets & SSE** | Critical near-zero latency AI streaming protocols |
| **Supabase** | Lightning-fast scalable PostgreSQL memory retaining architecture |

---

## 🚀 Getting Started

### 📋 Requirements
- Node.js 18+
- Hardware capable of running intense browser-level operations.

### 🛠️ Execution

Install core module dependencies:
```bash
npm install
```

Configure your environment pipeline (Set required proprietary keys and DB URLs inside `.env`).

Initialize the dev-engine:
```bash
npm run dev
```

Build for scalable production distribution:
```bash
npm run build
```

---

## 📐 AI & Architectural Decisions

**Why a Dedicated Proxy Core?**
Running raw AI configurations directly from a client browser poses colossal security risks. By keeping the entire model instruction set locked behind a custom Express server, Flow Nexus remains impenetrable to client-sided spoofing or prompt-injection modifications, retaining full authority over constraints and memory management.

**Why SSE over WebSockets for Text?**
While real-time conversational Voice runs perfectly under WebSockets, AI token emission (text generation) heavily favors the unidirectional design of Server-Sent Events (SSE). It drops massive amounts of networking overhead, resulting in incredibly rapid visible text generation.

---

## 📄 License & Intellectual Property

The Flow Nexus AI Architecture, System Personas, and all associated interface mechanisms were designed and engineered independently by Muhammed Akboğa. All rights reserved.

---

<div align="center">

**Flow Nexus AI** — *Engineered with ❤️ by Muhammed Akboğa*

[justgoflow.com](https://justgoflow.com)

</div>
