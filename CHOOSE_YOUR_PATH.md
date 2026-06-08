# 🎯 CHOOSE YOUR PATH - Frontend & Backend Setup

## ❓ Do You Have Docker Installed?

### Check Status
```powershell
docker --version
```

If you see an error like above ❌ → **Follow PATH 1**
If you see a version number ✅ → **Follow PATH 2**

---

## 🔴 **PATH 1: NO DOCKER (Use Cloud Supabase)**

### Best For
- Quick setup (5 minutes)
- No installation needed
- Cloud-based backend
- Testing & development

### Step 1: Sign Up for Supabase
```
Go to: https://supabase.com
Create FREE account
Create new project
```

### Step 2: Get Credentials
```
Go to: Settings > API
Copy the following:
- Project URL
- Anon Public Key  
- Service Role Key
```

### Step 3: Update .env File
```powershell
# Open .env
code .env

# Add these lines:
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your-anon-key
SUPABASE_SERVICE_KEY=your-service-role-key
```

### Step 4: Run Frontend Only
```powershell
cd "C:\Users\Acer\OneDrive\Desktop\personal project\legal baat\legal_baat"
npm run dev
```

### ✅ Access
```
Frontend: http://localhost:8080/
Backend: Running on Supabase cloud
Database: Running on Supabase cloud
```

---

## 🟢 **PATH 2: WITH DOCKER (Full Local Stack)**

### Prerequisites
✅ Docker Desktop installed
✅ Computer restarted after installation

### Check Docker
```powershell
docker --version
# Should show: Docker version 24.x.x or higher

docker-compose --version
# Should show: Docker Compose version v2.x.x
```

### Step 1: Start Docker Desktop
- Click Windows Start
- Search "Docker Desktop"
- Click to launch
- Wait for system tray icon

### Step 2: Start All Backend Services
```powershell
cd "C:\Users\Acer\OneDrive\Desktop\personal project\legal baat\legal_baat"
docker-compose up -d
```

### Step 3: Verify Services Started
```powershell
docker-compose ps
```

Should show all services as "Up":
```
NAME              STATUS
legal_baat_postgres        Up
legal_baat_redis           Up
ml_services                Up
elasticsearch              Up
pgadmin                    Up
adminer                    Up
```

### Step 4: Start Frontend (New Terminal)
```powershell
cd "C:\Users\Acer\OneDrive\Desktop\personal project\legal baat\legal_baat"
npm run dev
```

### ✅ Access Everything
```
Frontend:        http://localhost:8080/
ML API Docs:     http://localhost:8001/docs
pgAdmin:         http://localhost:5050 (admin/admin)
Adminer:         http://localhost:8080
Database:        localhost:5432
```

### View Logs (Optional)
```powershell
# See all logs
docker-compose logs -f

# See specific service
docker-compose logs -f postgres
docker-compose logs -f ml_services
```

### Stop Services
```powershell
docker-compose down
```

---

## 📊 Quick Comparison

| Task | PATH 1 (Cloud) | PATH 2 (Docker) |
|------|---|---|
| **Setup Time** | 5 min | 30 min |
| **Installation** | None | Docker Desktop |
| **Backend** | Cloud | Local |
| **Database** | Cloud | Local |
| **Best For** | Testing | Full Development |
| **Command** | `npm run dev` | `docker-compose up -d` + `npm run dev` |

---

## 🚀 Recommended Path

### For Most People
**→ PATH 1 (Cloud Supabase)** - Start here!
- Quickest to get running
- No installation headaches
- Backend works perfectly

### When You Want More Control
**→ PATH 2 (Docker)** - Later!
- Full local development
- Control everything locally
- Better for production-like testing

---

## 🎯 What To Do NOW

### If Using PATH 1 (Cloud):
```powershell
# 1. Create Supabase account (https://supabase.com)
# 2. Create project and get keys
# 3. Update .env file
# 4. Run:
npm run dev

# 5. Access: http://localhost:8080/
```

### If Using PATH 2 (Docker):
```powershell
# 1. Install Docker Desktop (https://www.docker.com/products/docker-desktop)
# 2. Restart computer
# 3. Start Docker Desktop app
# 4. Run:
docker-compose up -d

# 5. In another terminal:
npm run dev

# 6. Access: http://localhost:8080/
```

---

## ❓ Questions?

**"Which should I use?"**
- Start with **PATH 1** - it's faster
- Switch to **PATH 2** later if you need local database

**"Can I switch between them?"**
- Yes! Both use the same frontend code
- Just update `.env` with different credentials

**"What if Docker installation fails?"**
- Use **PATH 1** (Cloud Supabase) instead
- Docker is optional, not required

**"Can I use both at the same time?"**
- No, `.env` uses either cloud OR local credentials
- But you can switch by changing `.env` and restarting

---

## 📝 Complete Setup Guide

For more details, see:
- **DOCKER_NOT_INSTALLED_FIX.md** - Docker installation help
- **FRONTEND_BACKEND_COMMANDS.md** - All commands reference
- **IMPLEMENTATION_GUIDE.md** - Full setup guide
- **DEVELOPER_QUICK_REFERENCE.md** - Daily commands

---

## ✅ Status Check

```powershell
# PATH 1 (Cloud) - Do you have account?
# → Yes: Go to Step 3 above

# PATH 2 (Docker) - Do you have Docker?
# → No: See DOCKER_NOT_INSTALLED_FIX.md
# → Yes: Go to Step 2 above
```

---

**Pick your path and get started! 🚀**

Created: May 27, 2026
