# CodeForge Online IDE

A full-stack online compiler and IDE supporting multiple programming languages with real-time collaboration features.

## 🎯 Features

- **Multi-Language Support**: C, C++, Python, Java
- **Code Execution**: Run code in isolated Docker containers
- **Real-time Collaboration**: Socket.IO for instant code sync
- **Authentication**: Supabase authentication system
- **Light/Dark Theme**: System preference detection with CSS variables
- **Monaco Editor**: Professional code editor with syntax highlighting
- **Output Panels**: Real-time output, error tracking, and input handling

## 🏗️ Project Structure

```
Online Compiler/
├── Backend/                  # FastAPI + Flask-SocketIO servers
│   ├── main.py              # FastAPI server (port 8000)
│   ├── socket_server.py     # Socket.IO server (port 5000)
│   ├── docker_runner.py     # Code execution with Docker
│   ├── db.py                # Database operations
│   ├── ai_helper.py         # AI code explanation
│   └── requirements.txt      # Python dependencies
├── Frontend/                 # Next.js React application
│   ├── pages/
│   │   ├── _app.js          # App wrapper with theme.css
│   │   ├── index.js         # Main IDE component
│   │   ├── login.js         # Authentication
│   │   └── signup.js        # Registration
│   ├── hooks/
│   │   └── useTheme.js      # Theme management hook
│   ├── lib/
│   │   ├── socket.js        # Socket.IO client
│   │   └── supabaseClient.js # Supabase client
│   ├── styles/
│   │   └── theme.css        # Global theme variables
│   ├── package.json         # Node dependencies
│   └── .env.local           # Frontend env vars
├── Docker/                   # Code execution environment
│   └── Dockerfile           # Multi-language code runner
└── Backend/.env             # Backend env vars (secrets)
```

## 🚀 Quick Start (Local Development)

### Prerequisites
- Python 3.11+ with virtual environment
- Node.js 16+
- Docker (for code execution)

### Setup Backend

```bash
cd Backend
python -m venv .venv
.venv\Scripts\activate  # Windows
source .venv/bin/activate  # macOS/Linux

pip install -r requirements.txt
python main.py  # FastAPI on port 8000
```

In another terminal:
```bash
cd Backend
python socket_server.py  # Socket.IO on port 5000
```

### Setup Frontend

```bash
cd Frontend
npm install
npm run dev  # Next.js on port 3000
```

Visit: **http://localhost:3000**

## 📦 Deployment Guide

### Option 1: Vercel + Railway (Recommended)

#### Frontend Deployment (Vercel)
```bash
# 1. Push to GitHub
git add .
git commit -m "Initial commit"
git push -u origin main

# 2. Go to vercel.com
# 3. Click "New Project" → Import your GitHub repo
# 4. Set environment variables:
NEXT_PUBLIC_BACKEND_URL=https://your-railway-url:8000
NEXT_PUBLIC_SOCKET_URL=https://your-railway-url:5000
NEXT_PUBLIC_SUPABASE_URL=your-supabase-url
NEXT_PUBLIC_SUPABASE_KEY=your-public-key

# 5. Deploy (automatic on push to main)
```

#### Backend Deployment (Railway)
```bash
# 1. Go to railway.app
# 2. Create new project → Deploy from GitHub
# 3. Select your repository
# 4. Create two services:
#    - Service 1: python main.py (FastAPI)
#    - Service 2: python socket_server.py (Socket.IO)
# 5. Set environment variables for each service:

# For main.py service:
SUPABASE_URL=your-supabase-url
SUPABASE_KEY=your-key
OPENAI_API_KEY=your-key
PORT=8000

# For socket_server.py service:
SUPABASE_URL=your-supabase-url
SUPABASE_KEY=your-key
OPENAI_API_KEY=your-key
PORT=5000

# 6. Railway auto-generates public URLs
```

### Option 2: DigitalOcean App Platform

```bash
# 1. Go to digitalocean.com
# 2. Create App Platform project
# 3. Connect GitHub repo
# 4. Create services for:
#    - Frontend (Next.js)
#    - Backend (FastAPI)
#    - Socket (Flask-SocketIO)
# 5. Set environment variables
# 6. Deploy
```

## 🔐 Environment Variables

### Backend/.env (Keep Private)
```
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-private-key
OPENAI_API_KEY=sk-proj-xxxxx
PORT=8000
```

### Frontend/.env.local (Keep Private)
```
NEXT_PUBLIC_BACKEND_URL=http://localhost:8000
NEXT_PUBLIC_SOCKET_URL=http://localhost:5000
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_KEY=your-public-key
```

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Frontend | Next.js 16, React 18, Monaco Editor, Socket.IO |
| Backend | FastAPI, Flask-SocketIO, Uvicorn |
| Database | Supabase (PostgreSQL) |
| Auth | Supabase Auth |
| Real-time | Socket.IO (WebSocket) |
| Code Execution | Docker |
| Code Editor | Monaco Editor |
| Styling | CSS Variables (Light/Dark Theme) |

## 🐳 Docker Setup (For Code Execution)

The project uses Docker to safely execute user code. Make sure Docker is installed:

```bash
# Build the code-runner image
docker build -t code-runner ./Docker

# Or run directly (image pulls from registry)
docker run code-runner
```

## 📝 API Endpoints

### FastAPI (Port 8000)
- `POST /run` - Execute code
- `POST /explain` - AI code explanation
- `GET /history/{user_id}` - Get user code history

### Socket.IO (Port 5000)
- `join` - Join collaboration room
- `code_change` - Broadcast code changes
- `run_code` - Execute code with live output
- `send_input` - Send stdin to running process

## 🔄 Development Workflow

```bash
# 1. Make changes
git checkout -b feature/my-feature

# 2. Test locally
# Frontend: npm run dev
# Backend: python main.py

# 3. Commit and push
git add .
git commit -m "feat: add new feature"
git push origin feature/my-feature

# 4. Create Pull Request on GitHub
# 5. Merge to main branch
# 6. Auto-deploy to Vercel/Railway
```

## 📊 Recommended Deployment Stack

| Service | Platform | Cost |
|---------|----------|------|
| Frontend | Vercel | Free |
| Backend | Railway | ~$5-10/month |
| Database | Supabase | Free (included) |
| DNS | Cloudflare | Free |
| **Total** | - | **~$5-10/month** |

## 🐛 Troubleshooting

### Port Already in Use
```bash
# Find and kill process on port
lsof -i :8000  # macOS/Linux
netstat -ano | findstr :8000  # Windows
```

### Docker Issues
```bash
# Ensure Docker daemon is running
docker ps

# Build image if not exists
docker build -t code-runner ./Docker
```

### Socket.IO Connection Issues
- Verify Socket.IO server is running on port 5000
- Check CORS settings in socket_server.py
- Ensure frontend connects to correct socket URL

## 📞 Support

For issues and questions:
1. Check existing GitHub issues
2. Create a new issue with detailed description
3. Include screenshots and error logs

## 📄 License

MIT License - Feel free to use for personal and commercial projects.

---

**Ready to deploy?** Follow the [Deployment Guide](#-deployment-guide) above!
