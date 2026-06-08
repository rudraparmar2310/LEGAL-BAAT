# 🚀 Run Frontend & Backend - Complete Commands Guide

## 📍 Working Directory

**All commands use this directory:**
```powershell
cd "C:\Users\Acer\OneDrive\Desktop\personal project\legal baat\legal_baat"
```

---

## 🎨 FRONTEND - React Dev Server

### Command
```powershell
npm run dev
```

### What It Does
- Starts Vite dev server
- Hot reload enabled (auto-refresh on code changes)
- TypeScript compilation
- Assets bundling

### Access
```
http://localhost:8080/
http://192.168.1.17:8080/ (network)
```

### Stop
Press `q` + Enter in terminal

### Logs
```
✓ Vite v5.4.19 ready
✓ Local:   http://localhost:8080/
✓ Hot Module Reload (HMR) enabled
```

---

## 🔧 BACKEND - 3 Options

### **OPTION 1: Supabase Cloud (RECOMMENDED - No Docker)**

#### Setup
1. Go to: https://supabase.com
2. Create free account
3. Create new project
4. Get credentials from Settings > API

#### Configure
```powershell
# Open .env file
code .env

# Add Supabase credentials
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your_anon_key
SUPABASE_SERVICE_KEY=your_service_key
```

#### Start
```powershell
# No command needed - already running in cloud
# Just make sure .env is configured correctly
```

#### Database Access
```powershell
# Connect to Supabase database
psql postgresql://postgres:password@db.your-project.supabase.co:5432/postgres
```

---

### **OPTION 2: Docker Compose (Full Local Stack)**

#### Prerequisites
1. **Install Docker Desktop**: https://www.docker.com/products/docker-desktop
2. Restart computer after installation
3. Start Docker Desktop (check system tray)

#### Verify Installation
```powershell
docker --version
docker-compose --version
```

#### Start All Services
```powershell
# Terminal 1: Start backend services
cd "C:\Users\Acer\OneDrive\Desktop\personal project\legal baat\legal_baat"
docker-compose up -d
```

#### What Starts
- PostgreSQL database (port 5432)
- Redis cache (port 6379)
- ML Services (port 8001)
- Elasticsearch (port 9200)
- Frontend (port 5173)
- pgAdmin (port 5050)
- Adminer (port 8080)
- Redis Commander (port 8081)

#### Access Services
```
Frontend:        http://localhost:5173
ML API Docs:     http://localhost:8001/docs
PostgreSQL:      localhost:5432
pgAdmin:         http://localhost:5050 (admin/admin)
Adminer:         http://localhost:8080
Redis:           localhost:6379
```

#### Check Status
```powershell
docker-compose ps
```

#### View Logs
```powershell
# All services
docker-compose logs

# Specific service
docker-compose logs postgres
docker-compose logs ml_services
docker-compose logs redis
```

#### Stop All Services
```powershell
docker-compose down
```

#### Stop Specific Service
```powershell
docker-compose stop postgres
docker-compose stop ml_services
```

---

### **OPTION 3: Individual Services (Advanced)**

#### Start PostgreSQL Only
```powershell
docker run -d \
  -e POSTGRES_USER=legal_baat_user \
  -e POSTGRES_PASSWORD=yourpassword \
  -e POSTGRES_DB=legal_baat_dev \
  -p 5432:5432 \
  postgres:16-alpine
```

#### Start Redis Only
```powershell
docker run -d -p 6379:6379 redis:7-alpine
```

#### Start ML Services Only
```powershell
cd ml_services
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

---

## 💻 COMPLETE SETUP - All Commands

### Terminal 1: Backend Services
```powershell
cd "C:\Users\Acer\OneDrive\Desktop\personal project\legal baat\legal_baat"
docker-compose up -d
```

### Terminal 2: Frontend Dev Server
```powershell
cd "C:\Users\Acer\OneDrive\Desktop\personal project\legal baat\legal_baat"
npm run dev
```

### Terminal 3: ML Services (Optional)
```powershell
cd "C:\Users\Acer\OneDrive\Desktop\personal project\legal baat\legal_baat\ml_services"
python main.py
```

---

## 📋 Quick Command Reference

| Task | Command |
|------|---------|
| **Start Frontend** | `npm run dev` |
| **Start Backend (Docker)** | `docker-compose up -d` |
| **Stop Backend** | `docker-compose down` |
| **View Backend Status** | `docker-compose ps` |
| **View Backend Logs** | `docker-compose logs -f` |
| **Build Frontend** | `npm run build` |
| **Lint Frontend** | `npm run lint` |
| **Test Frontend** | `npm test` |
| **Database Access** | `docker exec -it legal_baat_postgres psql -U legal_baat_user -d legal_baat_dev` |
| **ML API Docs** | `http://localhost:8001/docs` |

---

## 🎯 Recommended Setup

### For Development
```powershell
# Terminal 1: Start backend
docker-compose up -d

# Terminal 2: Start frontend
npm run dev

# Then use in browser
# Frontend: http://localhost:8080/
# ML Docs: http://localhost:8001/docs
```

### For Testing Without Docker
```powershell
# Just run frontend (uses cloud Supabase)
npm run dev

# Access: http://localhost:8080/
```

---

## 🐛 Troubleshooting

### Docker: "command not found"
```powershell
# Install Docker Desktop from https://www.docker.com/products/docker-desktop
# Restart terminal after installation
docker --version  # Should show version
```

### Port Already in Use
```powershell
# Use different port
npm run dev -- --port 5174

# Or find and kill process using port
# Get-Content (Get-NetTCPConnection -LocalPort 8080 | findstr LISTENING).OwningProcess
```

### Docker Service Won't Start
```powershell
# Check Docker Desktop is running (system tray)
# Restart Docker: docker-compose restart

# View logs
docker-compose logs
```

### Can't Connect to Database
```powershell
# Check if container is running
docker-compose ps

# Verify connection string in .env
cat .env | Select-String DATABASE_URL

# Restart database
docker-compose restart postgres
```

---

## 📊 Service Ports Reference

| Service | Port | URL |
|---------|------|-----|
| Frontend (Vite) | 8080 | http://localhost:8080 |
| ML Services (FastAPI) | 8001 | http://localhost:8001/docs |
| PostgreSQL | 5432 | localhost:5432 |
| Redis | 6379 | localhost:6379 |
| Elasticsearch | 9200 | http://localhost:9200 |
| pgAdmin | 5050 | http://localhost:5050 |
| Adminer | 8080 | http://localhost:8080 |
| Redis Commander | 8081 | http://localhost:8081 |

---

## 🔑 Environment Variables

**Required in .env:**
```env
# Frontend
VITE_SUPABASE_URL=your_url
VITE_SUPABASE_PUBLISHABLE_KEY=your_key
VITE_API_URL=http://localhost:8000

# Backend
DATABASE_URL=postgresql://legal_baat_user:password@localhost:5432/legal_baat_dev
SUPABASE_URL=your_url
SUPABASE_SERVICE_KEY=your_key

# ML Services
ML_SERVICE_URL=http://localhost:8001
```

---

## ✅ Verification Checklist

### Frontend Running?
```powershell
# Should see this:
# ✓ Vite v5.4.19 ready
# ✓ Local:   http://localhost:8080/
curl http://localhost:8080/
```

### Backend Running?
```powershell
# Check Docker containers
docker-compose ps

# Should show: postgres, redis, ml_services, etc. as "Up"
```

### Database Connected?
```powershell
# Access database
docker exec -it legal_baat_postgres psql -U legal_baat_user -d legal_baat_dev

# Run command:
SELECT COUNT(*) FROM users;

# If successful, you'll see a number
```

### ML Services Ready?
```powershell
# Visit: http://localhost:8001/docs
# Should show interactive API documentation
```

---

## 🎓 Different Development Scenarios

### Scenario 1: Frontend Only Development
```powershell
# Terminal 1: Frontend
npm run dev

# Visit: http://localhost:8080/
# Uses Supabase Cloud - no local backend needed
```

### Scenario 2: Full Stack Development
```powershell
# Terminal 1: Backend
docker-compose up -d

# Terminal 2: Frontend
npm run dev

# Visit: http://localhost:8080/
# Full local development environment
```

### Scenario 3: Backend Only Testing
```powershell
# Terminal 1: Start services
docker-compose up -d

# Terminal 2: Test API
curl http://localhost:8001/health

# Terminal 3: Access Database
docker exec -it legal_baat_postgres psql -U legal_baat_user -d legal_baat_dev
```

### Scenario 4: ML Services Only
```powershell
# Terminal 1: Start all services
docker-compose up -d

# Terminal 2: View API docs
# Visit: http://localhost:8001/docs

# Test endpoints in browser
```

---

## 📚 Next Steps

1. **Choose your setup** (Option 1, 2, or 3)
2. **Run the commands** in separate terminals
3. **Access the services** using the URLs above
4. **Check documentation** for detailed guides

---

**Status**: ✅ Ready to run frontend & backend

**Created**: May 27, 2026

**Support**: See IMPLEMENTATION_GUIDE.md for more details
