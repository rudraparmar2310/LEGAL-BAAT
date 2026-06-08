# Legal Baat AI - Complete Implementation Guide

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Quick Start](#quick-start)
3. [Architecture](#architecture)
4. [Installation](#installation)
5. [Configuration](#configuration)
6. [Development](#development)
7. [Deployment](#deployment)
8. [API Documentation](#api-documentation)
9. [Database](#database)
10. [Testing](#testing)
11. [Contributing](#contributing)
12. [Support](#support)

---

## 🎯 Project Overview

**Legal Baat AI** is a production-grade, AI-powered LegalTech SaaS platform designed for India. It connects citizens, lawyers, and law firms through an intelligent platform powered by machine learning and NLP.

### Key Features

- 🤖 **AI Legal Chatbot** - Multilingual conversational legal guidance
- 📊 **Intelligent Classification** - Automatic legal issue categorization using NLP
- 🎯 **Smart Recommendations** - ML-powered lawyer matching
- 📄 **Document AI** - OCR, analysis, and summarization
- 💡 **Case Prediction** - Outcome and cost estimation
- 🔍 **Fraud Detection** - Anomaly detection and verification
- 📈 **Analytics** - Real-time business intelligence
- 💳 **Payment Integration** - Razorpay & Stripe support
- 🎨 **Modern UI** - Responsive, accessible design with dark mode

---

## 🚀 Quick Start

### Prerequisites

- Docker & Docker Compose
- Node.js 20+
- Python 3.11+
- PostgreSQL 15+ (or use Docker)
- Git

### Start Development Environment

```bash
# 1. Clone repository
git clone https://github.com/yourusername/legal-baat.git
cd legal-baat

# 2. Copy environment file
cp .env.example .env
# Edit .env with your configuration

# 3. Start all services with Docker
docker-compose up -d

# 4. Run database migrations
docker exec legal_baat_postgres psql -U legal_baat_user -d legal_baat_dev -f supabase/migrations/20260527100000_complete_schema.sql

# 5. Install frontend dependencies
npm install

# 6. Access applications
- Frontend: http://localhost:5173
- ML Services: http://localhost:8001/docs
- pgAdmin: http://localhost:5050
- Adminer: http://localhost:8080
```

---

## 🏗️ Architecture

### System Architecture

```
┌─────────────────────────────────────────────────────┐
│              Frontend Layer (React)                 │
│  Vite + TypeScript + Tailwind + Shadcn            │
└─────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────┐
│           API Gateway & Business Logic              │
│      Supabase Edge Functions + TypeScript           │
└─────────────────────────────────────────────────────┘
       ↙               ↓                ↘
┌─────────────┐ ┌──────────────┐ ┌──────────────┐
│ PostgreSQL  │ │ Redis Cache  │ │ ML Services  │
│  + pgvector │ │              │ │   (Python)   │
└─────────────┘ └──────────────┘ └──────────────┘
```

### Data Flow

1. **User Interface** → React frontend sends requests
2. **API Layer** → Supabase Edge Functions handle requests
3. **Business Logic** → Validation, RBAC, processing
4. **Database** → PostgreSQL with pgvector for embeddings
5. **ML Services** → Python FastAPI for NLP/ML operations
6. **Cache Layer** → Redis for performance optimization

---

## 💻 Installation

### Option 1: Docker (Recommended)

```bash
# Complete setup in one command
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### Option 2: Manual Setup

#### PostgreSQL Setup

```bash
# Create database
createdb legal_baat_dev

# Run migrations
psql legal_baat_dev < supabase/migrations/20260527100000_complete_schema.sql
```

#### Frontend Setup

```bash
npm install
npm run dev
```

#### ML Services Setup

```bash
cd ml_services
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

---

## ⚙️ Configuration

### Environment Variables

See `.env.example` for all available variables:

```bash
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/legal_baat_dev

# Supabase
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your_anon_key

# API
VITE_API_URL=http://localhost:8000/api/v1
ML_SERVICE_URL=http://localhost:8001

# Payment
RAZORPAY_KEY_ID=your_key
RAZORPAY_KEY_SECRET=your_secret

# Email
SMTP_HOST=smtp.gmail.com
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_app_password
```

### Database Configuration

```javascript
// src/integrations/supabase/client.ts
import { createClient } from '@supabase/supabase-js';

export const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_PUBLISHABLE_KEY
);
```

---

## 👨‍💻 Development

### Frontend Development

```bash
# Start dev server
npm run dev

# Run tests
npm test

# Run linting
npm run lint

# Build for production
npm run build
```

### Backend Development

The backend runs as Supabase Edge Functions. To test locally:

```bash
# Start Supabase locally
supabase start

# View functions at localhost:54321
```

### ML Services Development

```bash
cd ml_services

# Run with hot reload
python -m uvicorn main:app --reload

# API docs: http://localhost:8001/docs
```

### Database Development

```bash
# Access database
docker exec -it legal_baat_postgres psql -U legal_baat_user -d legal_baat_dev

# Create migration
supabase migration new migration_name

# Apply migrations
supabase migration push
```

---

## 🚢 Deployment

### Deployment to Railway

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login
railway login

# Link project
railway link

# Deploy
railway up
```

### Deployment to Vercel (Frontend)

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel
```

### Deployment to AWS (Production)

```bash
# Create RDS PostgreSQL
# Create ECS cluster
# Create Lambda functions for Edge Functions
# Deploy with CloudFormation

aws cloudformation create-stack \
  --stack-name legal-baat-prod \
  --template-body file://infrastructure/cloudformation.yml \
  --parameters ParameterKey=Environment,ParameterValue=production
```

### Environment-Specific Deployments

**Staging:**
```bash
git push origin develop
# Automatically deployed via CI/CD
```

**Production:**
```bash
git push origin main
# Requires approval in CI/CD
```

---

## 📚 API Documentation

### Authentication

```bash
# Register
POST /api/v1/auth/register
{
  "email": "user@example.com",
  "password": "secure_password",
  "first_name": "John",
  "last_name": "Doe",
  "phone_number": "+91-9999999999",
  "role": "citizen"
}

# Login
POST /api/v1/auth/login
{
  "email": "user@example.com",
  "password": "secure_password"
}

# Response
{
  "user": { ...user_data },
  "session": {
    "access_token": "eyJhbGc...",
    "refresh_token": "...",
    "expires_in": 3600
  }
}
```

### Lawyers

```bash
# Search lawyers
GET /api/v1/lawyers?specializations=family_law&minRating=4&limit=10

# Register as lawyer
POST /api/v1/lawyers
{
  "bar_council_number": "BAR-001",
  "bar_council_state": "Maharashtra",
  "specializations": ["family_law", "corporate_law"],
  "experience_years": 5,
  "consultation_fee": 1000
}
```

### Cases

```bash
# Create case
POST /api/v1/cases
{
  "title": "Property dispute",
  "description": "Dispute over property ownership",
  "category": "property_law",
  "priority": "high"
}

# Get cases
GET /api/v1/cases?status=open&category=property_law

# Get case details
GET /api/v1/cases/{caseId}
```

### AI Endpoints

```bash
# Classify legal issue
POST /api/ml/classify-issue
{
  "description": "My employer hasn't paid me for 2 months"
}

# Response
{
  "category": "Employment Law",
  "confidence": 0.94,
  "suggested_specializations": ["labor", "employment"]
}

# Search judgments
POST /api/ml/search-judgments
{
  "query": "property ownership dispute",
  "case_category": "property_law",
  "limit": 5
}

# Predict case outcome
POST /api/ml/predict-outcome
{
  "case_id": "abc-123",
  "case_details": { ...case_data }
}
```

### Full API Documentation

Visit `/api/docs` (Swagger) or `/api/redoc` (ReDoc) after starting the server.

---

## 🗄️ Database

### Schema Overview

**Core Tables:**
- `users` - All users
- `lawyers` - Lawyer profiles
- `cases` - Legal cases
- `consultations` - Consultations between users and lawyers
- `legal_documents` - Uploaded legal documents
- `ai_conversations` - Chat history
- `judgments` - Legal judgment database
- `payments` - Payment transactions
- `reviews` - User ratings and reviews

### Creating Migrations

```bash
# Create new migration
supabase migration new add_new_column

# This creates a new SQL file in supabase/migrations/

# Apply migration
supabase migration push
```

### Backup & Restore

```bash
# Backup database
pg_dump legal_baat_dev > backup.sql

# Restore database
psql legal_baat_dev < backup.sql

# Backup with Supabase
supabase db download --project-id YOUR_PROJECT_ID
```

---

## ✅ Testing

### Frontend Tests

```bash
# Run all tests
npm test

# Run with coverage
npm test -- --coverage

# Run specific test file
npm test -- ChatPage.test.tsx

# Run in watch mode
npm test -- --watch
```

### Backend Tests

```bash
cd ml_services

# Run pytest
pytest

# With coverage
pytest --cov=. --cov-report=html

# Specific test
pytest tests/test_classification.py::test_legal_classification
```

### Integration Tests

```bash
# Run E2E tests
npm run test:e2e

# Run specific test
npm run test:e2e -- --spec=tests/e2e/auth.spec.ts
```

---

## 🤝 Contributing

### Development Workflow

1. Fork the repository
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open Pull Request

### Code Standards

- TypeScript strict mode enabled
- ESLint for linting
- Prettier for formatting
- Type safety first
- Comprehensive comments

### Commit Conventions

```
feat: Add new feature
fix: Fix bug
docs: Update documentation
style: Code style changes
refactor: Refactor code
test: Add/update tests
chore: Maintenance tasks
```

---

## 📞 Support

### Documentation
- [Architecture Documentation](./ARCHITECTURE.md)
- [API Reference](./docs/API.md)
- [Database Schema](./docs/DATABASE.md)
- [Deployment Guide](./docs/DEPLOYMENT.md)

### Get Help

- **GitHub Issues**: Report bugs or request features
- **Discussions**: Ask questions and discuss features
- **Email**: support@legalbaat.ai
- **Slack**: Join our community Slack

### Resources

- [Supabase Documentation](https://supabase.com/docs)
- [React Documentation](https://react.dev)
- [FastAPI Documentation](https://fastapi.tiangolo.com)
- [PostgreSQL Documentation](https://www.postgresql.org/docs)

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🙏 Acknowledgments

- Built with ❤️ for India's legal system
- Powered by open-source technologies
- Special thanks to our community

---

**Last Updated:** May 27, 2026

For latest updates, visit: https://github.com/yourusername/legal-baat
