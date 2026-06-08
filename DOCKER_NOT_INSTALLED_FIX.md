# 🔧 DOCKER NOT INSTALLED - FIX GUIDE

## ❌ Problem
```
docker-compose: The term 'docker-compose' is not recognized as the name of a cmdlet, function, 
script file, or operable program.
```

**Cause**: Docker Desktop is not installed on your system.

---

## ✅ Solutions

### **SOLUTION 1: Install Docker Desktop (RECOMMENDED)**

#### Step 1: Download Docker Desktop
1. Go to: https://www.docker.com/products/docker-desktop
2. Click "Download for Windows"
3. Choose your Windows version:
   - **Windows 11**: Docker Desktop for Windows
   - **Windows 10 Pro/Enterprise**: Docker Desktop for Windows
   - **Windows 10 Home**: Use WSL 2 (see below)

#### Step 2: Install Docker Desktop
1. Open the downloaded **`Docker Desktop Installer.exe`**
2. Click through installation wizard
3. **IMPORTANT**: Check these options:
   - ✅ "Install required Windows components for WSL 2"
   - ✅ "Add Docker to PATH"
4. Click "Install"
5. **Restart your computer when prompted** (IMPORTANT!)

#### Step 3: Verify Installation
After restart, open PowerShell and run:
```powershell
docker --version
docker-compose --version
```

Should show:
```
Docker version 24.x.x
Docker Compose version v2.x.x
```

#### Step 4: Start Docker Desktop
- Click Windows Start button
- Search for "Docker Desktop"
- Click to launch
- Wait for system tray icon to show Docker is running

#### Step 5: Test Docker
```powershell
docker run hello-world
```

If successful, you'll see a message saying Docker is working!

---

### **SOLUTION 2: Use Supabase Cloud (NO Docker Needed)**

If you don't want to install Docker, use cloud Supabase:

#### Step 1: Create Supabase Account
1. Go to: https://supabase.com
2. Sign up (free)
3. Create new project

#### Step 2: Get Credentials
1. Go to Settings > API
2. Copy:
   - Project URL
   - Anon Public Key
   - Service Role Key

#### Step 3: Update .env
```powershell
# Open .env file
code .env

# Add these (from Supabase dashboard):
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your-anon-key
SUPABASE_SERVICE_KEY=your-service-role-key
```

#### Step 4: Run Frontend Only
```powershell
cd "C:\Users\Acer\OneDrive\Desktop\personal project\legal baat\legal_baat"
npm run dev
```

✅ **Access**: http://localhost:8080/

**No Docker needed - backend runs in cloud!**

---

## 🚀 After Installing Docker

### Start Backend
```powershell
cd "C:\Users\Acer\OneDrive\Desktop\personal project\legal baat\legal_baat"
docker-compose up -d
```

### Start Frontend (separate terminal)
```powershell
cd "C:\Users\Acer\OneDrive\Desktop\personal project\legal baat\legal_baat"
npm run dev
```

### Check Backend
```powershell
# See running services
docker-compose ps

# View logs
docker-compose logs -f

# Check specific service
docker-compose logs postgres
docker-compose logs ml_services
```

---

## 📋 Quick Decision Tree

```
Do you want Docker?
├─ YES → Install Docker Desktop → Run docker-compose up -d
└─ NO  → Use Supabase Cloud → Run npm run dev only
```

---

## 🆘 Common Installation Issues

### Issue: "WSL 2 installation incomplete"
**Fix**:
1. Update Windows: Windows Update > Check for updates
2. Restart computer
3. Retry Docker installation
4. If still fails, install WSL 2 manually:
   ```powershell
   wsl --install
   # Restart computer
   ```

### Issue: "Hyper-V not enabled"
**Fix**:
1. Press Windows key + R
2. Type: `OptionalFeatures.exe`
3. Check: ✅ Hyper-V
4. Click OK and restart

### Issue: Docker installed but "docker not found"
**Fix**:
```powershell
# Close PowerShell completely
# Open NEW PowerShell window
# Try again
docker --version
```

---

## 📊 Comparison: Docker vs Cloud Supabase

| Feature | Docker | Supabase Cloud |
|---------|--------|----------------|
| **Local DB** | ✅ Yes | ❌ No (cloud) |
| **Setup Time** | 30 min | 5 min |
| **Installation** | Needed | Not needed |
| **Cost** | Free | Free tier available |
| **Best For** | Full development | Quick testing |

---

## ✅ Recommended Path

1. **If you have 30 minutes**: Install Docker Desktop
2. **If you're in a hurry**: Use Supabase Cloud
3. **If you prefer simplicity**: Use Supabase Cloud

---

## 🎯 Your Next Steps

### If Installing Docker:
1. Download from https://www.docker.com/products/docker-desktop
2. Install and restart
3. Verify: `docker --version`
4. Run: `docker-compose up -d`

### If Using Supabase Cloud:
1. Sign up at https://supabase.com
2. Create project
3. Get API keys
4. Update .env
5. Run: `npm run dev`

---

## 💬 Which Path?

**I recommend**: Start with **Supabase Cloud** (no installation), then install Docker later when you want full local development.

---

## 📚 Need Help?

- **Docker Installation**: See https://docs.docker.com/desktop/install/windows-install/
- **Supabase Docs**: See https://supabase.com/docs
- **Our Guide**: See IMPLEMENTATION_GUIDE.md in your project

---

**Status**: 🔴 Docker not installed - choose a solution above

**Time to fix**: 
- Docker: ~30 minutes
- Supabase: ~5 minutes

**Recommendation**: Use Supabase Cloud for now, install Docker later
