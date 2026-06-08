# 🏛️ LEGAL BAAT AI - Production Grade LegalTech Platform

> **Build THIS like a real billion-dollar startup product** — Complete end-to-end AI-powered LegalTech SaaS platform for India

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Deployment](https://github.com/yourusername/legal-baat/workflows/CI%2FCD%20Pipeline/badge.svg)](https://github.com/yourusername/legal-baat/actions)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)](https://www.typescriptlang.org/)
[![Python](https://img.shields.io/badge/Python-3.11-green)](https://www.python.org/)

---

## 📖 Quick Navigation

| Resource | Purpose |
|----------|---------|
| 🎯 [ARCHITECTURE.md](./ARCHITECTURE.md) | Complete system design (40+ pages) |
| 🚀 [IMPLEMENTATION_GUIDE.md](./IMPLEMENTATION_GUIDE.md) | Development guide & setup |
| 🔒 [SECURITY.md](./SECURITY.md) | Security & compliance |
| 📦 [DEPLOYMENT.md](./DEPLOYMENT.md) | Deployment & operations |
| 📚 [Database Schema](./supabase/migrations/) | PostgreSQL migrations |

---

## ⚡ 30-Second Quick Start

```bash
# 1. Setup
git clone https://github.com/yourusername/legal-baat.git
cd legal-baat
cp .env.example .env

# 2. Run Everything
docker-compose up -d

# 3. Access
# Frontend: http://localhost:5173
# ML Docs: http://localhost:8001/docs
# Admin DB: http://localhost:5050
```

---

## 🎯 What You Get

### ✅ Complete Frontend
- **React 18** + TypeScript + Vite
- **Tailwind CSS** + Shadcn UI components
- **React Query** for data management
- **Zustand** for state management
- Dark mode + Responsive design
- Form validation with Zod + React Hook Form

### ✅ Complete Backend
- **Supabase Edge Functions** for APIs
- **PostgreSQL 16** with pgvector
- **JWT Authentication** with refresh tokens
- **Row-Level Security (RLS)** policies
- 20+ optimized database tables
- 50+ indexed for performance

### ✅ Complete ML/AI
- **FastAPI** microservices
- **Zero-shot classification** for legal issues
- **NLP & Named Entity Recognition**
- **Document analysis** (OCR, PDF parsing)
- **Semantic search** with pgvector
- **Fraud detection** algorithms
- **Case outcome prediction**

### ✅ Complete Infrastructure
- **Docker & Docker Compose** for local dev
- **GitHub Actions CI/CD** pipeline
- **Multi-stage Docker builds**
- **Railway/Render** ready
- **AWS CloudFormation** templates
- **Environment configuration** for all services

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────┐
│   Frontend (React + TypeScript)         │
│   Vite 5 | Tailwind | Shadcn            │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│   API Layer (Supabase Edge Functions)   │
│   JWT Auth | RBAC | Validation          │
└──────────────────┬──────────────────────┘
       ┌───────────┼───────────┐
       │           │           │
   ┌───▼──┐  ┌────▼───┐  ┌───▼──────┐
   │ PG   │  │ Cache  │  │ ML Svc   │
   │ 16   │  │ Redis  │  │ Python   │
   └──────┘  └────────┘  └──────────┘
```

---

## 📊 Database Schema

**20+ Production Tables:**
- Users, Lawyers, Law Firms
- Cases, Consultations
- Legal Documents
- AI Conversations & Messages
- Judgments & Recommendations
- Payments & Subscriptions
- Reviews & Ratings
- Fraud Alerts & Audit Logs
- Analytics & Metrics

**Advanced Features:**
- pgvector for semantic search
- PostGIS for geolocation
- JSONB for flexible data
- Materialized views for analytics
- RLS for data isolation
- Triggers for automation

---

## 🤖 AI/ML Capabilities

### Classification
```bash
POST /api/ml/classify-issue
{
  "description": "My employer hasn't paid me for 2 months"
}
→ Returns: category, confidence, suggested_specializations
```

### Document Analysis
```bash
POST /api/ml/analyze-document
{
  "file": <FormData>
}
→ Returns: OCR text, summary, key clauses, risks identified
```

### Lawyer Recommendations
```bash
POST /api/ml/recommend-lawyers
{
  "case_id": "abc-123"
}
→ Returns: Top 10 lawyers with scores
```

### Case Prediction
```bash
POST /api/ml/predict-outcome
{
  "case_details": {...}
}
→ Returns: estimated_duration, success_probability, cost_estimation
```

---

## 🔐 Security & Compliance

- ✅ JWT authentication with refresh tokens
- ✅ Row-Level Security (RLS) policies
- ✅ HTTPS/TLS encryption
- ✅ SQL injection prevention (parameterized queries)
- ✅ Rate limiting (100 req/min)
- ✅ CORS properly configured
- ✅ GDPR compliant data handling
- ✅ India data localization
- ✅ Fraud detection & anomaly detection
- ✅ Audit logging for all operations

---

## 📦 Tech Stack

### Frontend
- React 18
- TypeScript 5.0
- Vite 5
- Tailwind CSS 3
- Shadcn UI
- React Query (TanStack Query)
- Zustand
- React Router v6
- Framer Motion
- React Hook Form + Zod

### Backend
- Supabase (PostgreSQL + Edge Functions)
- Node.js 20
- TypeScript
- JWT + Supabase Auth

### ML/AI
- Python 3.11
- FastAPI
- Transformers (Huggingface)
- Sentence Transformers
- spaCy NLP
- Scikit-learn
- PyMuPDF + PyPDF2
- Tesseract OCR

### Infrastructure
- Docker & Docker Compose
- PostgreSQL 16
- Redis 7
- Elasticsearch 8
- GitHub Actions
- Railway/Render

---

## 🚀 Getting Started

### Prerequisites
```bash
# Required
- Node.js 20+
- Python 3.11+
- Docker & Docker Compose
- PostgreSQL 15+ (or use Docker)
```

### Development Setup

```bash
# 1. Clone repo
git clone https://github.com/yourusername/legal-baat.git
cd legal-baat

# 2. Environment setup
cp .env.example .env

# 3. Install dependencies
npm install
cd ml_services && pip install -r requirements.txt

# 4. Start services
docker-compose up -d

# 5. Apply database migrations
docker exec legal_baat_postgres psql -U legal_baat_user -d legal_baat_dev \
  -f /docker-entrypoint-initdb.d/20260527100000_complete_schema.sql

# 6. Start frontend
npm run dev

# 7. Access application
# Frontend: http://localhost:5173
# ML API Docs: http://localhost:8001/docs
# pgAdmin: http://localhost:5050 (admin/admin)
```

### Available Scripts

```bash
# Frontend
npm run dev          # Start dev server
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Run ESLint
npm test            # Run tests
npm run type-check  # TypeScript check

# ML Services
python main.py                    # Start ML server
python -m pytest               # Run tests
python -m pytest --cov        # With coverage

# Database
docker-compose exec postgres psql -U legal_baat_user -d legal_baat_dev
```

---

## 📚 Documentation

### Core Documentation
- [**ARCHITECTURE.md**](./ARCHITECTURE.md) - 40+ page system design document
- [**IMPLEMENTATION_GUIDE.md**](./IMPLEMENTATION_GUIDE.md) - Development setup & guidance
- [**SECURITY.md**](./SECURITY.md) - Security architecture & compliance
- [**DEPLOYMENT.md**](./DEPLOYMENT.md) - Production deployment guide

### Technical Specs
- [Database Schema](./supabase/migrations/)
- [API Endpoints](./ARCHITECTURE.md#rest-api-routes)
- [ML Microservices](./ml_services/main.py)
- [CI/CD Pipeline](./.github/workflows/ci-cd.yml)

---

## 📁 Project Structure

```
legal-baat/
├── src/                          # Frontend source
│   ├── components/               # React components
│   ├── pages/                    # Page components
│   ├── services/                 # API services
│   ├── stores/                   # Zustand stores
│   ├── hooks/                    # Custom hooks
│   ├── types/                    # TypeScript types
│   └── integrations/             # Third-party integration
├── ml_services/                  # Python ML microservices
│   ├── main.py                   # FastAPI app
│   ├── requirements.txt          # Python dependencies
│   └── Dockerfile                # ML container
├── supabase/
│   ├── migrations/               # Database migrations
│   ├── functions/                # Edge Functions
│   └── config.toml               # Supabase config
├── docker-compose.yml            # Local dev environment
├── Dockerfile.frontend           # Frontend container
├── .github/workflows/            # CI/CD pipelines
├── ARCHITECTURE.md               # System design (40+ pages)
├── IMPLEMENTATION_GUIDE.md       # Development guide
├── SECURITY.md                   # Security documentation
└── DEPLOYMENT.md                 # Deployment guide
```

---

## 🔄 CI/CD Pipeline

Automated testing, building, and deployment:

```
Push to develop/main
    ↓
Linting (ESLint, TypeScript)
    ↓
Frontend Tests (Jest)
    ↓
ML Tests (pytest)
    ↓
Security Scan (npm audit, bandit)
    ↓
Build Frontend (npm run build)
    ↓
Build Docker Images
    ↓
Deploy to Staging/Production
    ↓
Smoke Tests
    ↓
Notifications (Slack, GitHub)
```

---

## 🌍 Deployment

### Local Development
```bash
docker-compose up -d
npm run dev
# Access: http://localhost:5173
```

### Staging
```bash
git push origin develop
# Auto-deployed via CI/CD
# Access: https://staging.legalbaat.ai
```

### Production
```bash
git push origin main
# Requires approval + auto-deployed
# Access: https://legalbaat.ai
```

### Cloud Platforms
- **Railway** - Easy deployment with auto-scaling
- **AWS** - CloudFormation + ECS + Lambda
- **Google Cloud** - Cloud Run + Cloud SQL
- **Vercel** - Frontend hosting

---

## 📊 Monitoring & Analytics

- Real-time error tracking (Sentry)
- Performance monitoring
- Database query analysis
- User behavior analytics
- Fraud detection alerts
- System health dashboards

---

## 🤝 Contributing

```bash
# 1. Fork repository
git clone https://github.com/yourusername/legal-baat.git

# 2. Create feature branch
git checkout -b feature/amazing-feature

# 3. Make changes
git add .
git commit -m "feat: Add amazing feature"

# 4. Push and create PR
git push origin feature/amazing-feature
```

### Code Standards
- TypeScript strict mode
- ESLint + Prettier
- 80% test coverage minimum
- Type safety first
- Comprehensive comments

---

## 📄 License

MIT License - See [LICENSE](./LICENSE) for details

---

## 🙋 Support & Contact

- **Email**: support@legalbaat.ai
- **Issues**: GitHub Issues
- **Discussions**: GitHub Discussions
- **Status**: [status.legalbaat.ai](https://status.legalbaat.ai)

---

## 📈 Roadmap

### Phase 1 (MVP)
- ✅ Core platform architecture
- ✅ User authentication
- ✅ Lawyer matching
- ✅ Basic consultations

### Phase 2 (Growth)
- [ ] Video consultations (Jitsi/Twilio)
- [ ] Payment gateway integration
- [ ] Advanced analytics
- [ ] Mobile app

### Phase 3 (Scale)
- [ ] Multi-language support
- [ ] Advanced AI features
- [ ] Global expansion
- [ ] Partner integrations

### Phase 4 (Enterprise)
- [ ] White-label solution
- [ ] Enterprise features
- [ ] Advanced compliance
- [ ] Custom integrations

---

## 👥 Built By

A team of passionate developers and lawyers building the future of legal tech in India.

---

## 🙏 Acknowledgments

Built with ❤️ using:
- Open source technologies
- Community feedback
- Legal expertise
- Modern best practices

---

**Status**: 🟢 Production Ready

**Last Updated**: May 27, 2026

**Next Update**: June 27, 2026

---

### Quick Links
- 📖 [Full Documentation](./ARCHITECTURE.md)
- 🚀 [Deployment Guide](./DEPLOYMENT.md)
- 🔒 [Security Guide](./SECURITY.md)
- 💻 [Implementation Guide](./IMPLEMENTATION_GUIDE.md)
- 🐛 [Report Issues](https://github.com/yourusername/legal-baat/issues)
