[README.md](https://github.com/user-attachments/files/30629805/README.md)
# ⚖️ Legal Baat - Enterprise AI-Powered LegalTech Suite

[![Frontend Build](https://img.shields.io/badge/Frontend-Vite%20%7C%20React%20%7C%20TS-61dafb?style=flat-square&logo=react)](https://react.dev)
[![Backend Compile](https://img.shields.io/badge/Backend-Spring%20Boot%203.5-6db33f?style=flat-square&logo=springboot)](https://spring.io/projects/spring-boot)
[![ML Framework](https://img.shields.io/badge/ML%20Engine-FastAPI%20%7C%20PyTorch-009688?style=flat-square&logo=fastapi)](https://fastapi.tiangolo.com)
[![Database](https://img.shields.io/badge/Database-PostgreSQL%20%7C%20Redis-4169e1?style=flat-square&logo=postgresql)](https://www.postgresql.org)
[![Author](https://img.shields.io/badge/Founder-Rudra%20Parmar-blueviolet?style=flat-square)](#👨💻-author)

Legal Baat is a complete, enterprise-grade AI-powered LegalTech platform designed to simplify judicial operations, legal consultation, document analysis, and litigation forecasting under Indian Statutory Codes.

It combines a high-performance **Vite + React + Tailwind CSS** frontend, a scalable **Spring Boot** microservice backend, and a dedicated **FastAPI Python** ML pipeline for Natural Language Processing (NLP), semantic search, and document classification.

---

## 📌 Table of Contents

- [✨ Features](#-features)
- [🏗️ Project Architecture](#️-project-architecture)
- [📂 Project Structure](#-project-structure)
- [⚙️ Tech Stack](#️-tech-stack)
- [🧠 Machine Learning Pipeline](#-machine-learning-pipeline)
- [🔄 Backend Workflow](#-backend-workflow)
- [🎨 Frontend Workflow](#-frontend-workflow)
- [📦 Dependencies](#-dependencies)
- [🚀 Installation](#-installation)
- [▶️ Running the Project](#️-running-the-project)
- [📊 Project Workflow](#-project-workflow)
- [🔥 Folder Explanation](#-folder-explanation)
- [🧩 Important Files](#-important-files)
- [💡 Future Improvements](#-future-improvements)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [👨💻 Author](#-author)

---

## ✨ Features

- **Nyaya AI Legal Chat Assistant**: Real-time legal consultations referencing relevant Indian statutes (IPC, CrPC) with full chat history, pin/unpin features, and copy-to-clipboard facilities.
- **Enterprise Legal Analytics Dashboard**: Responsive, custom Bento Grid-based dashboard tracking KPIs (Active Cases, AI Consultations, animated SVG Verification Rate, Average Response Latency, and Risk Index) with dynamic Recharts visualisations. Supports absolute **Empty States** and live API data synchronization.
- **Litigation Outcome Forecasting**: Predict case success probability, estimated trial duration, and cost ranges based on case categories, priorities, and jurisdictions using ML classification rule engines.
- **Document Triage & OCR Parsing**: Upload legal briefs (PDF, DOCX, TXT, images) to extract structured text using **Apache Tika**, perform Named Entity Recognition (NER), flag contractual risks, and compare document changes.
- **Smart Lawyer Matchmaker**: Ranks and matches clients with lawyers list in a public advocate panel directory based on specializations and match ratings.
- **Observatory Panel**: Admin dashboard monitoring container connectivity, Redis memory status, database schema stats, and LLM telemetry.

---

## 🏗️ Project Architecture

```
                 +---------------------------------------+
                 |          Vite + React Frontend        |
                 |      (State Management & Recharts)    |
                 +---------------------------------------+
                                     |
                                     v [HTTP / REST]
                 +---------------------------------------+
                 |          Spring Boot Backend          |
                 |      (Authentication & Core APIs)     |
                 +---------------------------------------+
                   /                 |                 \
                  /                  v                  \
                 v                   v                   v
      +-----------------+   +-----------------+   +-----------------+
      |  PostgreSQL DB  |   |  Redis Cache    |   |  MinIO Object   |
      | (JPA/Hibernate) |   | (Lettuce Client)|   | (File Storage)  |
      +-----------------+   +-----------------+   +-----------------+
                                     |
                                     v [OpenFeign Client]
                 +---------------------------------------+
                 |          FastAPI ML Microservice      |
                 |      (Python NLP & Embeddings Engine) |
                 +---------------------------------------+
```

---

## 📂 Project Structure

```
legal-baat/
├── legal_baat/                      # React Frontend & Python ML Services
│   ├── ml_services/                 # FastAPI Machine Learning Microservice
│   │   ├── main.py                  # ML REST Endpoints & Pipeline Controller
│   │   └── requirements.txt         # Python Dependencies
│   ├── src/                         # React Component Sources
│   │   ├── components/              # Global UI Components (Nav, Footer, AppShell)
│   │   ├── contexts/                # State Contexts (AuthContext)
│   │   ├── pages/                   # Main Views (Chat, Cases, Documents, etc.)
│   │   ├── services/                # API Client Layer (api.ts, auth.ts)
│   │   └── types/                   # TypeScript Schema Schemata (index.ts)
│   ├── package.json                 # NPM package scripts & configuration
│   ├── vite.config.ts               # Vite bundler parameters
│   └── index.html                   # HTML template entrypoint
├── legal_baat_backend/              # Spring Boot Backend Service
│   ├── src/                         # Java Source Root
│   │   ├── main/
│   │   │   ├── java/com/legalbaat/
│   │   │   │   ├── LegalBaatApplication.java   # App Main Class
│   │   │   │   ├── config/                     # Security, Redis & CORS Configs
│   │   │   │   ├── core/                       # Shared repositories and entities
│   │   │   │   └── modules/                    # Business Domain Packages
│   │   │   │       ├── ai/                     # Gemini Client & RAG Service
│   │   │   │       ├── authentication/         # Security, OTP & Mail Alerts
│   │   │   │       ├── cases/                  # Outcomes forecast controller
│   │   │   │       └── documents/              # Tika parser & MinIO service
│   │   │   └── resources/
│   │   │       ├── application.yml             # Configurations & profiles
│   │   │       └── db/migration/               # Flyway migrations
│   │   └── test/                    # JUnit Integration Test Classes
│   ├── pom.xml                      # Maven Dependencies POM
│   ├── Dockerfile                   # Docker Build Image specification
│   └── start-backend.ps1            # Auto-registry loading PowerShell script
└── docker-compose.yml               # Local Dev environment container manager
```

---

## ⚙️ Tech Stack

- **Frontend**: React 18, Vite 5, Tailwind CSS, TypeScript, Framer Motion, Recharts, Lucide Icons, Shadcn UI
- **Backend**: Spring Boot 3.5, Spring Data JPA, Spring Security (JWT), Spring Data Redis, Spring Cloud OpenFeign
- **Machine Learning**: FastAPI, PyTorch (CPU), SentenceTransformers (`all-MiniLM-L6-v2`), SpaCy (`en_core_web_sm`), Apache Tika (tika-core)
- **Deep Learning**: Transformers (Hugging Face pipelines)
- **Computer Vision**: PyTesseract OCR, Pillow
- **Reinforcement Learning**: *N/A (Planned / TODO)*
- **Simulation**: *N/A (Planned / TODO)*
- **Database**: PostgreSQL 16 (for relational schemas), pgvector (planned), Redis (for token & analytics caching)
- **APIs**: REST (Spring Controller mapping / FastAPI router endpoints)
- **Dev Tools & Deployment**: Docker, Docker Compose, Flyway DB migration, Maven 3.x, PowerShell scripting

---

## 🧠 Machine Learning Pipeline

```
[Uploaded Document / Text Input]
               │
               ▼
┌──────────────────────────────┐
│        Preprocessing         │ ──► AutoDetectParser / BodyContentHandler (Tika)
└──────────────────────────────┘
               │
               ▼
┌──────────────────────────────┐
│      Feature Extraction      │ ──► SpaCy Named Entity Recognition (NER)
└──────────────────────────────┘
               │
               ▼
┌──────────────────────────────┐
│        Vectorization         │ ──► SentenceTransformer ("all-MiniLM-L6-v2")
└──────────────────────────────┘
               │
               ▼
┌──────────────────────────────┐
│      Predictive Inference    │ ──► Case-Outcome Classifier / Similarity Rerank
└──────────────────────────────┘
               │
               ▼
[Outcome Metrics: successProbability | estimatedCost | timelineDates]
```

### ML Libraries Used:
1. **`sentence-transformers`**: Generates a 384-dimensional dense vector representing the semantics of case briefs for RAG queries.
2. **`spacy`**: Parses syntax structure to extract legal entities (dates, courts, companies, specific acts).
3. **`pytesseract` / `Pillow`**: Performs Optical Character Recognition on legal images and scanned documents.
4. **`PyPDF2` / `python-docx`**: Native binary document layout readers.

---

## 🔄 Backend Workflow

```
[Vite Frontend] ──► [Spring Controller] ──► [OpenFeign Client] ──► [FastAPI ML]
      ▲                      │                                        │
      │                      ▼                                        ▼
 [Response] ◄────── [JPA Repository] ◄─────────────────────── [Database / Cache]
```

1. **Request**: The client requests document analysis or outcome predictions.
2. **Controller**: Spring Boot intercepts the REST query, verifies JWT session credentials, and routes it to `DocumentService`/`CaseService`.
3. **ML Integration**: Spring Boot uses OpenFeign to issue a structured request to FastAPI (`http://localhost:8001`).
4. **Database & Cache**: Relational data is saved to PostgreSQL, while caching updates are pushed to Redis.
5. **Response**: Output payload is serialized into a standard `ApiResponse` wrapping JSON block and sent back to the frontend.

---

## 🎨 Frontend Workflow

- **Routing**: Client-side URL paths mapped inside [App.tsx](file:///c:/Users/Acer/OneDrive/Desktop/personal%20project/legal%20baat/legal_baat/src/App.tsx) using `react-router-dom`. Private dashboard tabs are locked under `RequireAuth` and `RequireRole` security wrappers.
- **State Management**: Authentication state is globally broadcasted via `AuthContext`, while asynchronous data fetching is handled using `@tanstack/react-query`.
- **API Communication**: The client communicates through a unified `ApiClient` wrapper using JavaScript fetch configurations.
- **Theme System**: Seamlessly integrates dark and light mode settings via `next-themes` using class-based Tailwind variables.

---

## 📦 Dependencies

| Domain | Dependency | Purpose |
| :--- | :--- | :--- |
| **Frontend** | `react-router-dom` | Browser routing management |
| **Frontend** | `recharts` | Responsive dashboard chart visualisations |
| **Frontend** | `framer-motion` | Micro-animations and layout transitions |
| **Backend** | `spring-boot-starter-data-jpa` | ORM mappings for database schemas |
| **Backend** | `spring-cloud-starter-openfeign` | Decoupled HTTP API client for ML services |
| **Backend** | `tika-core` | Document text parser |
| **ML Service** | `fastapi` | High-performance Python endpoint framework |
| **ML Service** | `sentence-transformers` | Deep learning embedding model loader |
| **ML Service** | `spacy` | Named entity parsing and keyword mapping |

---

## 🚀 Installation

### Prerequisites:
- Java JDK 21+
- Python 3.10+
- Node.js 18+
- PostgreSQL & Redis instances running locally

### Step-by-Step Setup:

1. **Clone the repository**:
   ```bash
   git clone https://github.com/RudraParmar/legal-baat.git
   cd legal-baat
   ```

2. **Configure Database & Environment**:
   - Create a local PostgreSQL database named `legal_baat`.
   - Setup your `GEMINI_API_KEY` in your Windows User Environment.

3. **Install ML dependencies**:
   ```bash
   cd legal_baat/ml_services
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   python -m spacy download en_core_web_sm
   ```

4. **Install Frontend dependencies**:
   ```bash
   cd ../
   npm install
   ```

---

## ▶️ Running the Project

Run each command in a separate terminal window:

* **Start Backend (Spring Boot)**:
  ```powershell
  cd legal_baat_backend
  .\start-backend.ps1
  ```
* **Start ML microservices (FastAPI)**:
  ```powershell
  cd legal_baat/ml_services
  .\.venv\Scripts\python.exe main.py
  ```
* **Start Frontend (Vite React)**:
  ```powershell
  cd legal_baat
  npm run dev
  ```

---

## 📊 Project Workflow

```
[Upload Case Brief] ──► [Apache Tika Extract] ──► [ML Classifier Pipeline]
                                                          │
                                                          ▼
[Interactive Dashboard] ◄── [Save & Refresh] ◄── [Generate Analytics KPI]
```

---

## 🔥 Folder Explanation

* **`legal_baat/src/components`**: Holds global UI modules (Headers, Footers, and App Shells).
* **`legal_baat/src/pages/app`**: Contains workspace pages for chat consultations, dashboard analytics, and documents.
* **`legal_baat/ml_services`**: Houses python scripts, dependencies, and FastAPI endpoints.
* **`legal_baat_backend/src/main/java/com/legalbaat/modules/ai`**: Backend services linking Spring boot with Google Gemini client endpoints.
* **`legal_baat_backend/src/main/resources/db/migration`**: SQL migration scripts defining database tables.

---

## 🧩 Important Files

- **`package.json`**: NPM configurations, build scripts, and dependencies for the frontend.
- **`pom.xml`**: Maven dependency parameters for the backend, including MinIO and Apache Tika libraries.
- **`requirements.txt`**: Declares PyTorch, SpaCy, and Transformers packages for Python ML services.
- **`start-backend.ps1`**: Automation script to kill port locks, check registry environment parameters, and start Maven compilation.
- **`application.yml`**: Centralized Spring profile configurations for dev and prod databases.

---

## 💡 Future Improvements

- [ ] **Vector Database Integration**: Add native PGVector support for robust RAG retrieval.
- [ ] **Optical Character Recognition (OCR) Upgrade**: Incorporate advanced CNN models for local scanning.
- [ ] **Reinforcement Learning Scheduler**: Optimize match algorithms via agent rewards models.

---

## 🤝 Contributing

1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.

---

## 👨💻 Author

* **Rudra Parmar** - *Founder & Lead Architect* - [GitHub Profile](https://github.com/RudraParmar)
