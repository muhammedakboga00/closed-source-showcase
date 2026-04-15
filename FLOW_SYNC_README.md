<div align="center">

# ⚡ Flow Sync

### *Free Your Mind. Enter the Flow.*

[![Version](https://img.shields.io/badge/version-2.1.0-00C9A7?style=for-the-badge)](https://sync.justgoflow.com)
[![React](https://img.shields.io/badge/React-19-61dafb?style=for-the-badge&logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178c6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org)
[![Firebase](https://img.shields.io/badge/Firebase-12-FFCA28?style=for-the-badge&logo=firebase)](https://firebase.google.com)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite)](https://vite.dev)

**[🌐 Live Demo](https://sync.justgoflow.com)** · **[📬 Contact](https://justgoflow.com)**

</div>

---

## 📖 About the Project

**Flow Sync** is a modern task management and focus application designed to take personal productivity to the next level. It goes beyond the traditional to-do list by combining AI-generated insights, a Pomodoro timer, cognitive load tracking, and the proprietary Flow Nexus AI assistant — all in a single, seamless interface.

> **"Free your mind — let Flow Sync do the thinking."**

### 🎯 Purpose

Flow Sync is built to help users manage their daily tasks more mindfully and efficiently. The app aims to reduce mental fatigue, improve focus quality, and help users enter a state of deep work — the "flow" state.

---

## 🧑‍💻 Developer

| Field | Info |
|-------|------|
| 👤 **Name** | Muhammed Akboğa |
| 🛠️ **Role** | Software Developer, Full-Stack Web, UI/UX Designer |
| 🌐 **Website** | [justgoflow.com](https://justgoflow.com) |
| 🐙 **GitHub** | [@muhammedakboga00](https://github.com/muhammedakboga00) |
| 🎬 **YouTube** | [@muhammedakboga0](https://youtube.com/@muhammedakboga0) |
| 💼 **LinkedIn** | [muhammedakboga0](https://linkedin.com/in/muhammedakboga0) |
| 📱 **App** | [sync.justgoflow.com](https://sync.justgoflow.com) |
| 🐦 **Twitter/X** | [@justgoflow](https://twitter.com/justgoflow) |

---

## ✨ Features

### 🏠 Home Dashboard
- **Widget-based interface** — Customizable widget grid with drag-and-drop support
- **Flow Insights Widget** — AI-driven insights analyzing your daily workflow state and productivity patterns
- **Task Progress Widget** — Visual charts displaying task completion rates
- **Clock & Pomodoro Widget** — Integrated clock and Pomodoro timer
- **Cognitive Load Widget** — Tracks real-time cognitive load level
- **Momentum Widget** — Displays daily momentum and habit streaks
- **Sleep Widget** — Sleep pattern tracking
- **Storage Widget** — App storage usage overview
- **Daily Progress Chart** — Visual daily progress graph
- **Focus Mode Widget** — One-click full focus mode activation
- **Task Machine Widget** — Smart task suggestions

### ✅ Task Management
- **Sections** — Group tasks by categories and projects
- **Task categories** — Work, Learning, Health, Personal, Social, Hobbies, Finance, Chores, Other
- **Time tracking** — Assign customizable durations to each task
- **Date & timezone** — Attach dates and time zones to tasks
- **Brain Dump Bar** — A quick-capture bar accessible on every page for rapid idea and task entry

### ⏱️ Timers
- **Pomodoro Timer** — Classic 25/5 & customizable work + break cycles
- **Manual Timer** — Countdown and stopwatch modes
- **Alarm System** — Audio/visual notifications on timer completion
- **Hourly Planning** — Schedule your day in hourly time blocks

### 🔍 Focus Mode
- Full-screen, distraction-free work environment
- Active task and Pomodoro timer integration
- Quick access via keyboard shortcuts

### 🤖 Flow Nexus AI Integration
- **Flow Nexus** — The artificial intelligence hub of the app; task analysis, suggestions, and insight generation
- **Background Analytics Engine** — Continuously running advanced user behavior analysis
- Personalized recommendations that learn from your usage patterns

### 👥 Community
- Social interaction and sharing screen between users

### 👤 Profile
- User profile page (accessible without login via URL)
- Activity graph and statistics

### ⚙️ Settings & Customization
- **Theme System** — Light / Dark mode
- **Accent Color** — 18 different color options
- **Background** — Dynamic wallpapers via Unsplash integration
- **Aurora Effect** — Animated background aurora effect
- **Wooden Mode** — Alternative natural-look theme
- **Easy Read Mode** — Reduced visual complexity
- **Performance Mode** — Optimization for low-powered devices
- **Font Selection** — Inter, Playfair Display, Roboto Mono

### 🌐 Multi-Language Support
| Language | Code |
|----------|------|
| Turkish | `tr` |
| English | `en` |
| German | `de` |
| French | `fr` |
| Spanish | `es` |
| Russian | `ru` |
| Finnish | `fi` |
| Chinese | `zh` |

### 📱 PWA (Progressive Web App)
- Installable on Android, iOS, Windows, and macOS
- Offline support via Service Worker
- iOS full-screen native app experience
- Windows tile integration

---

## 🏗️ Technical Architecture

### 💻 Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| **UI Library** | React | 19.x |
| **Language** | TypeScript | 5.9.x |
| **Build Tool** | Vite | 8.x |
| **Animations** | Framer Motion | 12.x |
| **Backend / Auth** | Firebase Auth | 12.x |
| **Database** | Cloud Firestore | 4.x |
| **Styling** | Tailwind CSS | 4.x |
| **Image Processing** | react-easy-crop | 5.x |

### 📂 Project Structure

```
Flow-Sync/
├── 📁 components/
│   ├── auth/          # Login, register, username modals
│   ├── common/        # Shared components (Toast, BrainDump, Splash...)
│   ├── community/     # Community page
│   ├── focus/         # Full-screen focus mode
│   ├── home/          # Widget system and main dashboard
│   ├── hourly/        # Hourly planning view
│   ├── layout/        # Header, Sidebar, MainContent, NexusContent
│   ├── onboarding/    # Welcome, personalization, tutorial
│   ├── pomodoro/      # Pomodoro components
│   ├── profile/       # User profile
│   ├── sections/      # Section management modals
│   ├── settings/      # Settings page
│   └── tasks/         # Task creation and editing
├── 📁 contexts/       # Auth, Theme, Task, Timer, Data and Language contexts
├── 📁 hooks/          # Custom React hooks (14 total)
├── 📁 services/       # Flow Nexus services
├── 📁 translations/   # Multi-language files (8 languages)
├── 📁 utils/          # Utility functions
├── 📁 styles/         # Additional style files
├── 📁 wallpapers/     # Background wallpapers
├── App.tsx            # Root application component
├── index.tsx          # React entry point
├── index.html         # HTML template + PWA meta tags
└── vite.config.ts     # Vite configuration
```

### 🪝 Custom Hooks

| Hook | Description |
|------|-------------|
| `useAppNavigation` | Page navigation and sidebar state |
| `useAuthPage` | Login/Register form logic |
| `useModalManager` | Global modal state management |
| `useOnboarding` | User welcome flow |
| `useKeyboardShortcuts` | Keyboard shortcuts |
| `useSEO` | Dynamic SEO meta tag updates |
| `useThemeApplicator` | Theme application via CSS variables |
| `useThemePersistence` | Saving/loading theme preferences |
| `usePWA` | PWA install and update management |
| `useCognitiveLoad` | Cognitive load calculation |
| `useDailyStats` | Daily statistics calculation |
| `useVirtualList` | Virtualization for long lists |
| `useStorageSettings` | Local storage management |
| `useAsyncError` | Async error handling |

### ⚡ Performance Optimizations

- **Code Splitting** — Component-level lazy loading with `React.lazy()` + `Suspense`
- **Manual Chunking** — Vendor libraries split into separate bundles (React, Firebase Auth, Firestore, Framer Motion)
- **SVG Sprite Deferring** — Icon set loaded via `requestIdleCallback` without blocking the main thread
- **Image Optimization** — Unsplash images dynamically served with viewport-based `w=` and `q=` parameters
- **React.memo & useMemo** — Unnecessary re-renders prevented
- **Skeleton Screen** — Critical CSS-powered instant skeleton screen before JS loads
- **esbuild Minification** — Fast and efficient production build
- **CSS Code Splitting** — Per-page CSS separation

---

## 🚀 Getting Started

### Requirements

- **Node.js** ≥ 18.x
- **npm** ≥ 9.x
- A Firebase project

> [!NOTE]
> This project is hosted as a **private repository**. Source code access is available upon request — please reach out via [justgoflow.com](https://justgoflow.com).

### 1. Install dependencies

```bash
npm install
```

### 2. Start the development server

```bash
npm run dev
```

The app will be running at `http://localhost:3000`.

### 4. Production build

```bash
npm run build
```

---

## 📜 NPM Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Starts the development server (port 3000) |
| `npm run build` | Compiles TypeScript and creates the production bundle |
| `npm run preview` | Previews the production build locally |
| `npm run lint` | Runs ESLint for code quality checks |

---

## 🔒 Security

- **Firebase App Check** + **reCAPTCHA v3** integration for bot protection
- **Firebase Authentication** for secure login (Email/Password, Google OAuth)
- **Guest mode** for usage without registration
- User data is stored exclusively within their own Firestore documents

---

## 📦 Dependencies

### 🚀 Production

| Package | Version | Usage |
|---------|---------|-------|
| `react` | 19.x | UI library |
| `react-dom` | 19.x | DOM renderer |
| `firebase` | 12.x | Auth & Firestore |
| `framer-motion` | 12.x | Animations |
| `react-easy-crop` | 5.x | Profile photo cropping |

### 🛠️ Development

| Package | Version | Usage |
|---------|---------|-------|
| `vite` | 8.x | Build tool |
| `typescript` | 5.9.x | Type safety |
| `tailwindcss` | 4.x | Utility-first CSS |
| `@vitejs/plugin-react` | latest | React + Vite integration |
| `esbuild` | latest | Fast minification |

---

## 🌐 Deployment

The app is hosted on **Firebase Hosting**.

- **Live URL:** [https://sync.justgoflow.com](https://sync.justgoflow.com)
- **Platform:** Firebase Hosting
- **CDN:** Firebase Global CDN

---

## 📄 License

This project was developed by **Muhammed Akboğa**. All rights reserved.

Unauthorized copying, redistribution, or commercial use of the source code is strictly prohibited.

---

<div align="center">

**Flow Sync** — *Built with ❤️ by Muhammed Akboğa*

[sync.justgoflow.com](https://sync.justgoflow.com)

</div>
