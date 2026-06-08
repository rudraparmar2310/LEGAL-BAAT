# LEGAL BAAT AI - Production-Grade Architecture

## System Overview

**LEGAL BAAT AI** is an AI-powered LegalTech SaaS platform for India that connects citizens, lawyers, and law firms using machine learning and advanced NLP.

### Core Pillars
1. **AI Legal Chatbot** - Multilingual legal guidance with RAG
2. **ML Classification** - Automatic legal issue detection
3. **Lawyer Recommendation Engine** - Intelligent lawyer matching
4. **Document AI** - OCR, analysis, summarization
5. **Case Prediction** - Outcome prediction and cost estimation
6. **Fraud Detection** - Anomaly detection system
7. **Analytics Platform** - Real-time business intelligence

---

## Technology Stack

### Frontend
- **Framework**: Vite + React 18 + TypeScript
- **Styling**: Tailwind CSS + Shadcn UI
- **State**: Zustand
- **Data Fetching**: React Query + SWR
- **Forms**: React Hook Form + Zod
- **Animations**: Framer Motion
- **Charts**: Recharts + Chart.js
- **PWA**: Service Workers for offline capability

### Backend
- **API Layer**: Supabase Edge Functions + TypeScript
- **Authentication**: Supabase Auth + JWT
- **Database**: PostgreSQL with pgvector + PostGIS
- **Caching**: Redis + Upstash
- **Queue**: Bull/BullMQ for background jobs
- **Search**: Elasticsearch for full-text search

### AI/ML Services
- **Framework**: Python + FastAPI
- **NLP**: HuggingFace Transformers + spaCy
- **Embeddings**: Sentence Transformers + pgvector
- **OCR**: Tesseract + PyMuPDF
- **LLM**: OpenAI GPT-4 + LangChain
- **ML Ops**: MLflow + DVC

### DevOps & Infrastructure
- **Containerization**: Docker + Docker Compose
- **Orchestration**: Kubernetes (production)
- **Frontend Deployment**: Vercel/Netlify
- **Backend Deployment**: Railway/Render/Supabase
- **ML Services**: Docker + AWS/GCP
- **CI/CD**: GitHub Actions
- **Monitoring**: Datadog + Sentry
- **Logging**: ELK Stack + Loggly

### Analytics
- **Data Warehouse**: BigQuery/Snowflake
- **BI Tool**: Power BI + Metabase
- **Events**: Segment/Mixpanel
- **Real-time**: Kafka for event streaming

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    CLIENT LAYER (Browser)                       │
│  React App + React Query + Zustand + Framer Motion             │
└────────────────────────┬────────────────────────────────────────┘
                         │ HTTPS/WebSocket
┌────────────────────────┴────────────────────────────────────────┐
│                    API GATEWAY LAYER                             │
│  - Rate Limiting, Auth, CORS, Compression                       │
│  - Request Routing & Load Balancing                             │
└────┬─────────────────────────┬─────────────────────────┬────────┘
     │                         │                         │
┌────┴──────────┐    ┌─────────┴────────┐    ┌─────────┴────────┐
│   REST APIs   │    │  WebSocket      │    │   GraphQL        │
│ Edge Func.    │    │  Real-time Chat │    │   Subscriptions  │
└────┬──────────┘    └─────────┬────────┘    └─────────┬────────┘
     │                         │                       │
┌────┴─────────────────────────┴───────────────────────┴────────┐
│                  BUSINESS LOGIC LAYER                          │
│  - Authentication Service                                      │
│  - User Management                                             │
│  - Lawyer Management                                           │
│  - Case Management                                             │
│  - Payment Processing                                          │
│  - Recommendation Engine                                       │
└────┬─────────────────────────┬──────────────────────────────────┘
     │                         │
┌────┴──────────────────┐  ┌───┴───────────────────────┐
│  DATABASE LAYER       │  │  AI/ML SERVICES           │
│  PostgreSQL 16+       │  │  Python FastAPI           │
│  - pgvector (search)  │  │  - NLP Models             │
│  - PostGIS (location) │  │  - ML Pipelines           │
│  - Full-text search   │  │  - Embeddings             │
└───────────────────────┘  │  - LLM Orchestration      │
                           └───────────────────────────┘
```

### Microservices Architecture

```
┌──────────────────────────────────────────────────────────┐
│                 Message Queue (Redis/Kafka)              │
└──────────────────────────────────────────────────────────┘
           ↓                    ↓                    ↓
┌─────────────────┐  ┌──────────────────┐  ┌──────────────┐
│ Chat Service    │  │ ML Pipeline      │  │ Payment      │
│ - Conversations │  │ - Classification │  │ Service      │
│ - RAG Search    │  │ - Embeddings     │  │ - Payments   │
│ - LLM Calls     │  │ - Predictions    │  │ - Webhooks   │
└─────────────────┘  └──────────────────┘  └──────────────┘
           ↓                    ↓                    ↓
      [PostgreSQL]        [Vector DB]        [Payment API]
```

---

## Database Schema (PostgreSQL)

### Core Tables

1. **users** - All platform users
2. **lawyers** - Lawyer profiles with verification
3. **law_firms** - Law firm profiles
4. **user_roles** - Role-based access control
5. **cases** - Legal cases
6. **consultations** - Lawyer-user consultations
7. **legal_documents** - Uploaded documents
8. **ai_conversations** - Chatbot conversations
9. **recommendations** - ML recommendations
10. **judgments** - Legal judgment database
11. **payments** - Payment transactions
12. **subscriptions** - User subscriptions
13. **reviews** - User-generated reviews
14. **analytics_events** - Event tracking
15. **fraud_alerts** - Fraud detection records
16. **audit_logs** - System audit trail

### Indexes & Optimization

- Full-text search indexes on legal documents
- GiST indexes for geographic queries
- Hash indexes for lookups
- Materialized views for analytics
- Partitioning for large tables (time-based)
- B-Tree indexes for range queries

---

## API Architecture

### REST API Routes

```
/api/v1/
├── auth/
│   ├── POST   /register
│   ├── POST   /login
│   ├── POST   /refresh
│   ├── POST   /logout
│   └── POST   /verify-otp
├── users/
│   ├── GET    /:id
│   ├── PUT    /:id
│   ├── POST   /profile/avatar
│   └── GET    /dashboard
├── lawyers/
│   ├── GET    / (search)
│   ├── GET    /:id
│   ├── POST   / (register lawyer)
│   ├── PUT    /:id
│   ├── POST   /:id/verify
│   └── GET    /:id/cases
├── cases/
│   ├── GET    /
│   ├── POST   /
│   ├── GET    /:id
│   ├── PUT    /:id
│   └── DELETE /:id
├── consultations/
│   ├── GET    /
│   ├── POST   / (book)
│   ├── GET    /:id
│   └── PUT    /:id/status
├── documents/
│   ├── GET    /
│   ├── POST   / (upload)
│   ├── GET    /:id
│   └── DELETE /:id
├── chat/
│   ├── POST   /messages (send)
│   ├── GET    /conversations
│   ├── GET    /conversations/:id
│   └── WS     /conversations/:id (real-time)
├── ai/
│   ├── POST   /classify-issue
│   ├── POST   /summarize-document
│   ├── POST   /extract-clauses
│   ├── POST   /predict-outcome
│   └── POST   /search-judgments
├── recommendations/
│   ├── GET    /lawyers (for case)
│   ├── GET    /cases (for lawyer)
│   └── GET    /documents
├── payments/
│   ├── POST   /create-order
│   ├── POST   /verify-payment
│   ├── GET    /history
│   └── POST   /webhook/razorpay
├── subscriptions/
│   ├── GET    /plans
│   ├── POST   /subscribe
│   ├── GET    /my-subscription
│   └── POST   /cancel
├── admin/
│   ├── GET    /users
│   ├── POST   /users/:id/verify
│   ├── GET    /analytics
│   ├── GET    /fraud-alerts
│   └── POST   /moderation/:id
└── health/
    └── GET    /ping
```

### WebSocket Events

```
chat:
- message:new
- message:typing
- message:read
- conversation:updated

consultations:
- consultation:booked
- consultation:started
- consultation:ended
- consultation:payment-received

notifications:
- notification:new
- notification:read
```

---

## Authentication Flow

### JWT-Based Authentication

1. **Registration**: User provides email/phone, password, role
2. **Verification**: OTP verification via SMS/Email
3. **JWT Generation**: Supabase generates JWT tokens
4. **Token Storage**: LocalStorage + HttpOnly cookies
5. **Refresh Logic**: Automatic token refresh via refresh endpoint
6. **Logout**: Clear tokens + invalidate session

### Multi-Role Architecture

- **Citizen** - Regular user seeking legal help
- **Lawyer** - Individual legal professional
- **Law Firm Admin** - Law firm management
- **Super Admin** - Platform administration

---

## AI/ML Pipeline Architecture

### 1. Legal Issue Classification

```
Input: "I'm not getting salary from my company"
  ↓
[Text Preprocessing]
  - Tokenization
  - Lemmatization
  - Normalization for Indian English
  ↓
[Feature Extraction]
  - TF-IDF vectors
  - Word embeddings
  - Context vectors
  ↓
[Classification Model]
  - Fine-tuned transformer (distilBERT)
  - Multi-label classification
  ↓
Output:
  - Primary Category: Employment Law
  - Confidence: 0.94
  - Sub-categories: [Wage Dispute, Labor Rights]
  - Recommended Lawyers: [list with scores]
```

### 2. RAG-Based Chatbot

```
User Query
  ↓
[Query Embedding]
  - Convert to vector using Sentence Transformers
  ↓
[Vector Search]
  - Search pgvector database
  - Retrieve relevant documents/judgments
  ↓
[Prompt Engineering]
  - Build context with retrieved documents
  - Add system prompts + guidelines
  ↓
[LLM Call]
  - OpenAI GPT-4
  - Stream response
  ↓
[Post-Processing]
  - Confidence scoring
  - Citation extraction
  - Legal disclaimer addition
  ↓
Response to User
```

### 3. Document Analysis Pipeline

```
Uploaded Document (PDF/Image)
  ↓
[OCR Processing]
  - Tesseract for Hindi/English/Regional languages
  - PyMuPDF for structured PDFs
  ↓
[Text Extraction & Cleaning]
  - Remove artifacts
  - Normalize formatting
  - Preserve structure
  ↓
[Document Classification]
  - Contract / Judgment / Petition / etc.
  ↓
[Content Analysis]
  - Clause extraction
  - Obligation detection
  - Risk identification
  ↓
[Summarization]
  - Extractive + Abstractive
  - Key points extraction
  ↓
Output:
  - Summary
  - Key Clauses
  - Risk Assessment
  - Simplified Version
```

### 4. Lawyer Recommendation Engine

```
New Case / User Requirements
  ↓
[Feature Engineering]
  - Case characteristics
  - User preferences
  - Location data
  - Language requirements
  ↓
[Scoring Algorithm]
  - Specialization match: 40%
  - Success rate: 30%
  - Availability: 15%
  - User ratings: 10%
  - Cost alignment: 5%
  ↓
[Ranking]
  - Sort by combined score
  - Apply diversity factor
  ↓
[Personalization]
  - Past interaction patterns
  - User preferences
  ↓
Output:
  - Top 5-10 recommended lawyers with scores
```

---

## Frontend Architecture

### Page Structure

**Public Pages:**
- Landing page
- About page
- For Lawyers page
- Public lawyer directory
- Pricing page

**Authenticated Pages:**
- Chat / AI Chatbot
- Cases dashboard
- Lawyer directory
- Lawyer profile
- Documents management
- Consultation booking
- Payments

**Lawyer Pages:**
- Lawyer dashboard
- Case management
- Consultation management
- Earnings
- Reviews

**Admin Pages:**
- User management
- Lawyer verification
- Analytics dashboard
- Fraud monitoring
- Moderation panel

### Component Architecture

```
src/
├── components/
│   ├── layout/
│   │   ├── Header.tsx
│   │   ├── Sidebar.tsx
│   │   ├── Footer.tsx
│   │   └── AppShell.tsx
│   ├── auth/
│   │   ├── LoginForm.tsx
│   │   ├── RegisterForm.tsx
│   │   └── OTPVerification.tsx
│   ├── chat/
│   │   ├── ChatInterface.tsx
│   │   ├── MessageList.tsx
│   │   ├── MessageInput.tsx
│   │   └── ConversationHistory.tsx
│   ├── lawyer/
│   │   ├── LawyerCard.tsx
│   │   ├── LawyerProfile.tsx
│   │   ├── LawyerForm.tsx
│   │   └── VerificationStatus.tsx
│   ├── cases/
│   │   ├── CaseList.tsx
│   │   ├── CaseCard.tsx
│   │   ├── CaseForm.tsx
│   │   └── CaseTimeline.tsx
│   ├── documents/
│   │   ├── DocumentUpload.tsx
│   │   ├── DocumentList.tsx
│   │   ├── DocumentViewer.tsx
│   │   └── DocumentAnalysis.tsx
│   ├── admin/
│   │   ├── UserManagement.tsx
│   │   ├── AnalyticsDashboard.tsx
│   │   ├── FraudMonitoring.tsx
│   │   └── ModerationPanel.tsx
│   └── ui/
│       └── [shadcn components]
├── hooks/
│   ├── useAuth.ts
│   ├── useCase.ts
│   ├── useLawyer.ts
│   ├── useChat.ts
│   ├── useDocument.ts
│   └── useAnalytics.ts
├── stores/
│   ├── authStore.ts
│   ├── caseStore.ts
│   ├── chatStore.ts
│   └── uiStore.ts
├── services/
│   ├── api.ts
│   ├── auth.ts
│   ├── chat.ts
│   ├── document.ts
│   └── analytics.ts
├── types/
│   └── index.ts
├── utils/
│   ├── format.ts
│   ├── validation.ts
│   └── constants.ts
└── pages/
    └── [pages]
```

---

## Security Architecture

### Authentication & Authorization
- JWT tokens with short expiry (15 min)
- Refresh tokens (7 days)
- Role-based access control (RBAC)
- Row-level security (RLS) in database

### Data Security
- Encryption at rest (PostgreSQL)
- Encryption in transit (TLS 1.3)
- Sensitive data masking
- Secure file handling

### API Security
- Rate limiting (100 req/min per user)
- Input validation & sanitization
- SQL injection prevention
- XSS protection
- CSRF tokens

### Compliance
- GDPR compliance
- India-specific data localization
- Indian legal compliance
- Audit logging
- Data retention policies

---

## Deployment Architecture

### Development Environment
- Docker Compose for local setup
- Supabase local development
- Python venv for ML services
- Hot reloading enabled

### Staging Environment
- Docker containers on Cloud Run
- Staging database (PostgreSQL)
- Redis for caching
- Elasticsearch for search

### Production Environment
- Kubernetes cluster
- Auto-scaling pods
- Multi-region database
- Global CDN
- Monitoring & alerting

### CI/CD Pipeline
- GitHub Actions for automation
- Automated testing
- Security scanning
- Performance testing
- Automated deployment

---

## Monitoring & Observability

### Logging
- Application logs → ELK Stack
- Database query logs → PostgreSQL
- API access logs → Nginx
- Error tracking → Sentry

### Metrics
- Response times
- Error rates
- User growth
- API usage
- Database performance

### Alerts
- High error rates
- Slow queries
- Resource exhaustion
- Security incidents
- Business metric anomalies

---

## Scalability Roadmap

### Phase 1 (MVP - 3 months)
- Basic authentication
- Chat functionality
- Lawyer directory
- Case management
- Payment integration

### Phase 2 (Growth - 6 months)
- ML classification
- Document analysis
- Advanced recommendations
- Analytics dashboard
- Mobile app

### Phase 3 (Scale - 12 months)
- Multi-language support
- Video consultation
- Video calling integration
- Advanced fraud detection
- Enterprise features

### Phase 4 (Global - 18+ months)
- International expansion
- Multi-country compliance
- Enterprise SaaS
- API marketplace
- B2B integration

---

## File Structure

```
legal-baat/
├── frontend/                    # Next.js/Vite React
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── Dockerfile
│   └── .env.example
├── backend/                     # Supabase Edge Functions
│   ├── functions/
│   ├── migrations/
│   ├── supabase/
│   └── docker-compose.yml
├── ml-services/                 # Python ML services
│   ├── services/
│   │   ├── classifier/
│   │   ├── embeddings/
│   │   ├── document_analyzer/
│   │   ├── chatbot/
│   │   └── recommendation/
│   ├── models/
│   ├── requirements.txt
│   ├── Dockerfile
│   └── docker-compose.yml
├── infrastructure/              # DevOps
│   ├── docker/
│   ├── kubernetes/
│   ├── terraform/
│   ├── ansible/
│   └── scripts/
├── analytics/                   # Power BI & Analytics
│   ├── sql/
│   ├── dashboards/
│   └── etl/
├── docs/                        # Documentation
│   ├── architecture.md
│   ├── api.md
│   ├── deployment.md
│   └── ml-models.md
└── .github/
    └── workflows/               # CI/CD
```

---

## Key Metrics

### Business KPIs
- User growth
- Lawyer growth
- Case completion rate
- Revenue per user
- Customer acquisition cost
- Lifetime value

### Technical KPIs
- API response time: < 200ms
- Database query time: < 100ms
- Error rate: < 0.1%
- Uptime: 99.9%
- ML model accuracy: > 90%

---

This architecture ensures:
✅ Scalability to millions of users
✅ Real-time capabilities
✅ AI/ML integration
✅ Security & compliance
✅ High performance
✅ Easy maintenance
✅ Cloud-ready deployment
