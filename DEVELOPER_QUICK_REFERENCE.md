# 🚀 Legal Baat AI - Developer Quick Reference

**Everything you need to know to start developing**

---

## 📍 Where Everything Is

### Frontend Code
```
src/
├── components/          → React components
├── pages/              → Full page components
├── services/           → API calls & external services
├── stores/             → Zustand state management
├── hooks/              → Custom React hooks
├── types/              → TypeScript type definitions
├── integrations/       → Supabase, third-party APIs
├── lib/                → Utility functions
└── assets/             → Images, fonts, etc
```

### Backend Code
```
supabase/
├── functions/          → Edge Functions (API endpoints)
├── migrations/         → Database schema (SQL)
└── config.toml         → Supabase configuration
```

### ML Services
```
ml_services/
├── main.py             → FastAPI application
├── requirements.txt    → Python dependencies
├── Dockerfile          → Container configuration
└── tests/              → Unit tests
```

### Infrastructure
```
.github/workflows/      → CI/CD pipelines
docker-compose.yml      → Local development environment
Dockerfile.frontend     → Frontend container
.env.example            → Environment variables template
```

---

## 🎯 Common Tasks

### Start Development
```bash
# 1. First time setup
docker-compose up -d
npm install
cd ml_services && pip install -r requirements.txt

# 2. Start frontend dev server
npm run dev

# 3. ML API docs available at
http://localhost:8001/docs
```

### Add a New API Endpoint

1. **Backend (Supabase Edge Function)**
```typescript
// supabase/functions/api/index.ts
export async function handleNewFeature(req) {
  // Logic here
  return createResponse({ success: true });
}
```

2. **Frontend (API Client)**
```typescript
// src/services/api.ts
static async newFeatureEndpoint(data) {
  return this.request('/new-feature', {
    method: 'POST',
    body: data,
  });
}
```

3. **Frontend Hook**
```typescript
// src/hooks/useApi.ts
export function useNewFeature() {
  return useMutation({
    mutationFn: (data) => ApiClient.newFeatureEndpoint(data),
    onSuccess: (data) => {
      // Handle success
    },
  });
}
```

### Add a New Database Table

1. Create migration file
```bash
supabase migration new add_new_table
```

2. Write SQL
```sql
CREATE TABLE new_table (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  data JSONB,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);
```

3. Apply migration
```bash
supabase migration push
```

### Add ML Capability

1. **Add Python endpoint** (ml_services/main.py)
```python
@app.post("/api/ml/new-capability")
async def new_capability(data: dict):
    # ML logic
    return {"result": "data"}
```

2. **Call from Edge Function** (supabase/functions/api/index.ts)
```typescript
const response = await fetch('http://ml_services:8001/api/ml/new-capability', {
  method: 'POST',
  body: JSON.stringify(data),
});
```

3. **Use in Frontend**
```typescript
// Create hook in src/hooks/useApi.ts
// Use in component
const { mutate, isLoading } = useNewCapability();
```

---

## 📚 Type System

### Key Types
```typescript
// src/types/index.ts contains all types

// Common patterns
interface AuthUser {
  id: string;
  email: string;
  role: 'citizen' | 'lawyer' | 'law_firm_admin' | 'super_admin';
}

interface Case {
  id: string;
  title: string;
  category: string;
  status: 'open' | 'closed' | 'resolved';
  user_id: string;
  lawyer_id?: string;
}

// Use them in components
interface Props {
  user: AuthUser;
  case: Case;
}
```

---

## 🔌 State Management

### Using Zustand Stores
```typescript
// Access store
const { user, isAuthenticated } = useAuthStore();

// Update store
const { login } = useAuthStore();
await login(email, password);

// Multiple stores
import { useStore } from '@/stores';
const allStores = useStore();
```

---

## 🎣 API Integration

### Using React Query Hooks
```typescript
// Get data with caching
const { data, isLoading, error } = useCases({ status: 'open' });

// Mutate data
const { mutate, isLoading } = useMutation({
  mutationFn: (caseData) => createCase(caseData),
  onSuccess: () => {
    // Refetch automatically invalidated
  },
});
```

---

## 🧪 Testing

### Frontend Tests
```bash
npm test                           # Run all tests
npm test -- LoginForm.test.tsx     # Single file
npm test -- --watch                # Watch mode
npm test -- --coverage             # Coverage report
```

### ML Tests
```bash
cd ml_services
pytest                             # Run all
pytest tests/test_ml.py           # Single file
pytest --cov                       # Coverage
```

---

## 🐛 Debugging

### Frontend
```javascript
// React DevTools browser extension
// Redux/Zustand DevTools browser extension
// Console debugging
console.log('Variable:', variable);

// Error boundary catch
try {
  riskyOperation();
} catch (error) {
  captureException(error);
}
```

### Backend (Edge Functions)
```bash
# View Supabase logs
supabase functions list
supabase functions download api

# Local testing
curl -X POST http://localhost:54321/functions/v1/api
```

### ML Services
```bash
# Check logs
docker-compose logs ml_services

# Test endpoint
curl -X POST http://localhost:8001/api/ml/classify-issue \
  -H "Content-Type: application/json" \
  -d '{"description":"test"}'

# API docs at http://localhost:8001/docs
```

### Database
```sql
-- Connect to database
docker-compose exec postgres psql -U legal_baat_user -d legal_baat_dev

-- Common queries
SELECT * FROM users LIMIT 10;
SELECT COUNT(*) FROM cases WHERE status = 'open';
SELECT * FROM pg_stat_statements ORDER BY mean_time DESC LIMIT 5;
```

---

## 🔐 Authentication

### How It Works
```
1. User logs in with email/password
2. Supabase Auth returns JWT + refresh token
3. JWT stored in localStorage
4. API requests include Authorization: Bearer {token}
5. Edge Functions verify JWT
6. Database RLS policies enforce row-level security
```

### Using Auth
```typescript
// In component
const { user, login, logout } = useAuthStore();

// Or use hook
const { mutate: loginMutate } = useAuth();

// Check auth
if (!user || !isAuthenticated) {
  return <Navigate to="/login" />;
}
```

---

## 📡 Database

### Connection
```bash
# Via Docker
docker-compose exec postgres psql -U legal_baat_user -d legal_baat_dev

# Via Adminer (Web UI)
http://localhost:8080

# Via pgAdmin (Web UI)
http://localhost:5050
```

### Common Operations
```sql
-- View table
SELECT * FROM users LIMIT 10;

-- Check indexes
SELECT * FROM pg_indexes WHERE tablename = 'users';

-- Monitor performance
EXPLAIN ANALYZE SELECT * FROM cases WHERE status = 'open';

-- View constraints
\d cases
```

---

## 🚢 Deployment

### Local
```bash
docker-compose up -d
npm run dev
```

### Staging
```bash
git push origin develop
# Auto-deployed via CI/CD
# Check: https://staging.legalbaat.ai
```

### Production
```bash
git push origin main
# After approval, auto-deployed
# Check: https://legalbaat.ai
```

---

## 📊 Environment Variables

### Required for Development
```bash
# Frontend
VITE_SUPABASE_URL=your_url
VITE_SUPABASE_PUBLISHABLE_KEY=your_key
VITE_API_URL=http://localhost:8000

# Backend
SUPABASE_URL=your_url
SUPABASE_SERVICE_KEY=your_key

# ML Services
DATABASE_URL=postgresql://user:pass@localhost:5432/legal_baat_dev
ML_SERVICE_URL=http://localhost:8001
```

---

## 🔍 Code Navigation

### Find Something
```bash
# Search files
grep -r "functionName" src/

# VS Code shortcuts
Ctrl+F         # Find
Ctrl+Shift+F   # Search files
Ctrl+Shift+P   # Command palette
F2             # Rename symbol
Ctrl+G         # Go to line
```

### Common Files
```
src/types/index.ts              # All type definitions
src/services/api.ts             # All API endpoints
src/stores/index.ts             # All state stores
src/hooks/useApi.ts             # All custom hooks
ARCHITECTURE.md                 # System design
supabase/migrations/            # Database schema
ml_services/main.py             # ML endpoints
.github/workflows/ci-cd.yml    # Deployment pipeline
```

---

## 💡 Best Practices

### Do
- ✅ Use TypeScript types everywhere
- ✅ Use Zustand for global state
- ✅ Use React Query for API calls
- ✅ Keep components small and focused
- ✅ Extract logic into hooks
- ✅ Handle errors gracefully
- ✅ Log security-relevant events
- ✅ Test critical paths
- ✅ Use environment variables for config
- ✅ Review code before merging

### Don't
- ❌ Don't hardcode values
- ❌ Don't ignore TypeScript errors
- ❌ Don't mix concerns (logic + UI)
- ❌ Don't commit secrets
- ❌ Don't make API calls in render
- ❌ Don't ignore errors
- ❌ Don't create circular dependencies
- ❌ Don't use `any` type
- ❌ Don't mutate state directly
- ❌ Don't disable security features

---

## 🆘 Common Issues

### Frontend won't start
```bash
# Clear cache and node_modules
rm -rf node_modules
npm install
npm run dev
```

### Database connection error
```bash
# Verify Docker is running
docker-compose ps

# Check database
docker-compose logs postgres

# Restart database
docker-compose restart postgres
```

### ML services error
```bash
# Check Python environment
cd ml_services
python --version

# Reinstall dependencies
pip install -r requirements.txt --force-reinstall

# Restart service
docker-compose restart ml_services
```

### Port already in use
```bash
# Kill process using port
# On Mac/Linux: lsof -i :5173
# On Windows: netstat -ano | findstr :5173
# Then: kill -9 <PID>

# Or use different port
npm run dev -- --port 5174
```

---

## 📚 Documentation

| Document | Purpose |
|----------|---------|
| ARCHITECTURE.md | Complete system design (40+ pages) |
| IMPLEMENTATION_GUIDE.md | Setup & development guide |
| SECURITY.md | Security & compliance details |
| DEPLOYMENT.md | Deployment procedures |
| README_COMPLETE.md | Project overview |

---

## 👥 Team Resources

- **Code Review**: All PRs require 2 approvals
- **Branching**: feature/*, bugfix/*, release/*
- **Commits**: Conventional commits (feat:, fix:, docs:, etc)
- **Deployment**: Staging auto, Production manual
- **On-call**: See team calendar for rotation

---

## 📞 Get Help

- **Documentation**: See docs folder
- **Code**: See ARCHITECTURE.md for design decisions
- **Issues**: GitHub Issues
- **Team**: Slack channel #legal-baat-dev
- **Emergency**: PagerDuty on-call

---

**Last Updated**: May 27, 2026

**Need more help?** Check IMPLEMENTATION_GUIDE.md for detailed instructions
