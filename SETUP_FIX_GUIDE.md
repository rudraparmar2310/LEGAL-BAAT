# 🚀 Legal Baat AI - Quick Setup Fix Guide

## ✅ What Was Fixed

1. **npm packages** - ✅ INSTALLED
2. **Project path** - ✅ CORRECTED (was in nested legal_baat folder)
3. **Docker** - ⚠️ NEEDS INSTALLATION

---

## 📍 Correct Working Directory

```
C:\Users\Acer\OneDrive\Desktop\personal project\legal baat\legal_baat\
```

**NOT**: `C:\Users\Acer\OneDrive\Desktop\personal project\legal baat\`

---

## 🚀 Quick Start (Frontend Only - No Docker)

### Start Frontend Development Server

```powershell
cd "C:\Users\Acer\OneDrive\Desktop\personal project\legal baat\legal_baat"
npm run dev
```

**Access Frontend**: http://localhost:5173

### Available Commands

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Run linting
npm test            # Run tests
npm run type-check  # TypeScript type checking
```

---

## 🐳 Docker Setup (For Full Stack)

### Prerequisites
- Windows 10/11 Pro, Enterprise, or Education (required for Docker Desktop)
- 4GB RAM minimum
- Admin access

### Installation Steps

1. **Download Docker Desktop for Windows**
   - Visit: https://www.docker.com/products/docker-desktop
   - Click "Download for Windows"
   - Run installer

2. **Install Docker Desktop**
   - Follow installation wizard
   - Enable "WSL 2" option
   - Restart computer when prompted

3. **Verify Installation**
   ```powershell
   docker --version
   docker-compose --version
   ```

4. **Start Docker Desktop**
   - Look for Docker icon in system tray
   - Click to start the daemon
   - Wait for "Docker Desktop is running" notification

5. **Start All Services**
   ```powershell
   cd "C:\Users\Acer\OneDrive\Desktop\personal project\legal baat\legal_baat"
   docker-compose up -d
   ```

6. **Access Services**
   - Frontend: http://localhost:5173
   - ML API Docs: http://localhost:8001/docs
   - pgAdmin (Database): http://localhost:5050 (admin/admin)
   - Adminer: http://localhost:8080

---

## 🛠️ Troubleshooting

### Issue: "docker-compose: command not found"
**Solution**: 
- Install Docker Desktop (see above)
- Restart terminal after installation
- Run: `docker-compose --version`

### Issue: Docker Desktop won't install
**Solution**:
- Your Windows version might not support Docker
- Alternative: Use [Docker Toolbox](https://docs.docker.com/toolbox/overview/) or [WSL 2](https://docs.microsoft.com/en-us/windows/wsl/)

### Issue: npm scripts not working
**Solution**:
```powershell
# Clear npm cache
npm cache clean --force

# Reinstall dependencies
rm -r node_modules
npm install
```

### Issue: Port 5173 already in use
**Solution**:
```powershell
# Use different port
npm run dev -- --port 5174
```

---

## 📁 Project Structure

```
legal_baat/
├── src/                    # Frontend source (React)
├── ml_services/            # Python ML services
├── supabase/               # Database migrations
├── .github/                # CI/CD workflows
├── public/                 # Static assets
├── package.json            # npm dependencies
├── docker-compose.yml      # Docker services
├── Dockerfile.frontend     # Frontend container
├── ARCHITECTURE.md         # System design
├── IMPLEMENTATION_GUIDE.md # Development guide
├── SECURITY.md             # Security docs
└── DEPLOYMENT.md           # Deployment guide
```

---

## 📚 Next Steps

1. **Start Frontend Dev Server**
   ```bash
   npm run dev
   ```

2. **Read Documentation**
   - Start with: `IMPLEMENTATION_GUIDE.md`
   - Then: `ARCHITECTURE.md`

3. **Setup Full Stack (Optional - requires Docker)**
   - Install Docker Desktop
   - Run: `docker-compose up -d`
   - Access services on localhost

4. **Build Frontend Components**
   - Create pages in `src/pages/`
   - Create components in `src/components/`
   - Use hooks from `src/hooks/useApi.ts`

---

## 🆘 Get Help

- **Quick Reference**: See `DEVELOPER_QUICK_REFERENCE.md`
- **Setup Guide**: See `IMPLEMENTATION_GUIDE.md`
- **Architecture**: See `ARCHITECTURE.md`

---

## ✅ Status

- ✅ Frontend ready to develop: `npm run dev`
- ⚠️ Docker backend: Requires Docker Desktop installation
- ✅ Python ML services: Ready for Docker
- ✅ Database schema: Ready for migration
- ✅ All documentation: Complete

---

**Last Updated**: May 27, 2026

**Support**: Check documentation files for detailed information
