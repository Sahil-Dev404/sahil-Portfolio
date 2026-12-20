# Sahil Saini — Personal Portfolio

Welcome to the repository for my personal portfolio website. I built this site to bring my work together in one place — showcasing my background in AI/ML, research interests, hands-on engineering projects, internships, and technical toolkit, all wrapped in an interactive editorial interface.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=flat-square&logo=fastapi&logoColor=white)

---

## About Me

I'm **Sahil Saini**, an AI/ML Engineer and Researcher based in India. I enjoy exploring how machine learning models learn, reason, and solve practical problems — moving from research ideas to working, full-stack systems.

My current focus areas include:
- **Graph Neural Networks (GNNs)** and geometric deep learning
- **Deep Learning & Predictive Modeling** (multiclass pipelines, regression, feature engineering)
- **NLP & RAG Systems** (semantic search, document intelligence, verifiable citations)
- **Data Structures, Algorithms & Reasoning Trees**

Beyond research, I've completed internships as an ML Intern at **FlyRank AI** (forecasting content performance states with leakage-aware multiclass pipelines) and as an AI Intern at **IBM SkillsBuild** (building agentic AI workflows with LangGraph and n8n aligned with UN SDGs).

---

## Key Features

- **Animated Wall-Push Intro** — A custom GSAP + Lottie opening sequence where a character pushes back a black loading curtain to reveal my name, complete with progress tracking, `Escape` / button skip, replay from the navbar, and `prefers-reduced-motion` support.
- **Desk-Collage Hero** — An editorial flat-lay layout on a 44px graph-paper grid featuring a swaying lanyard ID badge, animated boarding pass with a laser-scan hover effect, interactive thruster rocket, clickable vinyl record toggle, terminal card, sneaker polaroids, vinyl social stickers, and a 2×2 lab journal board — with dedicated layouts for mobile and desktop.
- **Editorial About Section** — A monospace manifesto paired with grid-snapped interactive 3D wireframe hotspots (`torus`, `wave`).
- **Scroll-Animated Experience Timeline** — A cursive SVG path driven by Framer Motion's `useScroll` and `useSpring` that traces through my research and internship milestones as you scroll.
- **Interactive Skills Cloud** — 35 technologies organized across 7 filterable categories (*Deep Learning*, *Machine Learning*, *Data & Analytics*, *NLP*, *Web & Full-Stack*, *Languages*, *MLOps & Tools*) with brand SVG icons and subtle organic rotations.
- **Orbit Card Stack Project Showcase** — A responsive, keyboard- and touch-swipe-friendly card stack where clicking any card opens a full specification modal with architecture diagrams, step-by-step pipeline flows, metrics, highlights, tech stack breakdowns, and links to source code and live demos.
- **Contact Section & Backend API** — Direct links with one-click email copy plus a form integrated with Formspree, backed by a lightweight FastAPI service (`GET /api/health`, `POST /api/contact`).
- **Interactive Footer** — A live IST clock, quick navigation, an infinite scrolling marquee of doodle/photo cards, and a mouse-tracking star character that triggers confetti bursts and quotes when clicked.
- **Responsive Design** — Tailored mobile navigation pills, touch-swipe gestures on the project stack, and adaptive collage layouts across phone, tablet, and desktop breakpoints.

---

## Featured Projects

| Project | Focus | Highlight | Links |
| :--- | :--- | :--- | :--- |
| **Student Performance Predictor** | End-to-End ML Pipeline | R² = 0.88 (9-model benchmark) | [Code](https://github.com/Sahil-Dev404/End-to-End-Student-Performance-Indicator) · [Live](https://end-to-end-student-performance-indicator.onrender.com/) |
| **Shelf Sense — Book Recommender** | Content-Based NLP | 15K TF-IDF features | [Code](https://github.com/Sahil-Dev404/Book-Recommendation-System) · [Live](https://book-recommendation-system-l2x7.onrender.com/) |
| **SOCLens — Compliance AI** | Privacy-First Security Audit | SOC 2 Type 1 & 2 parsing | [Code](https://github.com/Sahil-Dev404/System-and-Organization-controls-2-report-info-extraction) · [Live](https://system-and-organization-controls-2.vercel.app/) |
| **FinSight — Financial RAG** | Investor Intelligence / RAG | 15.04 ms avg retrieval, 1,393 chunks | [Code](https://github.com/Sahil-Dev404/FinSight) |

---

## Tech Stack

- **Frontend:** Next.js 16 (App Router), React 19, TypeScript 5
- **Styling & Typography:** Tailwind CSS 4, PostCSS, `clsx`, `tailwind-merge`, Google Fonts (`Playfair Display`, `DM Mono`, `Instrument Sans`, `Caveat`)
- **Motion & UI Libraries:** GSAP (`@gsap/react`), Framer Motion, `lottie-web`, `lucide-react`
- **Backend:** Python 3.11, FastAPI, Uvicorn, Pydantic v2, `pydantic-settings`, `email-validator`
- **Integrations & Hosting:** Formspree (contact form submissions), Vercel (frontend), Render (backend Blueprint)

---

## Project Structure

```text
sahil-Portfolio/
├── frontend/                              # Next.js 16 App Router frontend
│   ├── app/
│   │   ├── layout.tsx                     # Root layout, fonts, metadata
│   │   ├── page.tsx                       # Entry page rendering <Home />
│   │   └── globals.css                    # Design tokens, grid texture, keyframes
│   ├── components/
│   │   ├── Home.tsx                       # Intro replay & reveal state
│   │   ├── SimplePage.tsx                 # Main section composition
│   │   ├── intro/                         # GSAP wall-push intro & Lottie character
│   │   ├── hero/                          # Desk collage hero & interactive rocket
│   │   ├── about/                         # Editorial manifesto section
│   │   ├── experience/                    # Scroll-animated SVG timeline
│   │   ├── skills/                        # Filterable technical skill cloud
│   │   ├── projects/                      # Orbit card stack & full spec modal
│   │   ├── contact/                       # Direct channels & contact form
│   │   ├── footer/                        # Live clock, marquee & star widget
│   │   ├── interactive/                   # 3D wireframe hotspots & particles
│   │   └── icons/                         # Social SVG icons
│   ├── lib/utils.ts                       # Class name helper utility
│   ├── public/                            # Images, Lottie JSONs & SVG assets
│   └── package.json                       # Frontend dependencies & scripts
├── backend/                               # FastAPI service
│   ├── app/
│   │   ├── main.py                        # App setup, CORS, router registration
│   │   ├── config.py                      # Environment-backed settings
│   │   ├── schemas.py                     # Pydantic request/response models
│   │   └── routes/
│   │       ├── health.py                  # GET /api/health
│   │       └── contact.py                 # POST /api/contact (validation endpoint)
│   ├── requirements.txt                   # Python dependencies
│   └── runtime.txt                        # Python runtime version (3.11.9)
├── render.yaml                            # Render web service Blueprint
├── DEPLOYMENT_GUIDE.md                    # Hosting architecture & notes
└── README.md
```

---

## Deployment

The repository is organized as a monorepo with separate hosting for each layer:

- **Frontend (`frontend/`):** Deployed on **Vercel** as a Next.js application.
- **Backend (`backend/`):** Configured for **Render** as a Python 3.11 web service via [`render.yaml`](render.yaml), exposing a health check at `/api/health` and CORS rules supporting Vercel preview and production origins (`https://*.vercel.app`).

---

## Connect With Me

- **LinkedIn:** [linkedin.com/in/sahil-saini-a47b40324](https://www.linkedin.com/in/sahil-saini-a47b40324/)
- **GitHub:** [github.com/Sahil-Dev404](https://github.com/Sahil-Dev404)
- **Email:** [2005sahilsaini@gmail.com](mailto:2005sahilsaini@gmail.com)

---

## Acknowledgements

- Visual and editorial inspiration drawn from interactive desk-collage layouts and wall-push intro concepts, implemented with custom components, typography, and motion tuning for my own portfolio.
- Built with open-source libraries including Next.js, Tailwind CSS, GSAP, Framer Motion, Lottie, Lucide, and FastAPI.
