# 💻 CodeForge Online IDE

> **A powerful, full-stack online compiler and IDE with real-time code collaboration**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Made with Next.js](https://img.shields.io/badge/Made%20with-Next.js-000000?style=flat&logo=next.js)](https://nextjs.org)
[![Python Backend](https://img.shields.io/badge/Backend-Python%2F3.11-3776ab?style=flat&logo=python)](https://www.python.org)
[![Docker Ready](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat&logo=docker)](https://www.docker.com)

## ✨ Features

- 🎯 **Multi-Language Support** - C, C++, Python, Java
- 🚀 **Instant Code Execution** - Run code in isolated Docker containers
- 🔄 **Real-time Collaboration** - Socket.IO for instant code synchronization
- 🔐 **Secure Authentication** - Supabase authentication & user sessions
- 🌓 **Theme System** - Automatic light/dark theme with system preference detection
- 📝 **Professional Editor** - Monaco Editor with syntax highlighting
- 📊 **Live Output Panels** - Real-time output, errors, and stdin handling
- 💾 **Code History** - Track and save all your compiled code
- 🤖 **AI Assistance** - Code explanation powered by OpenAI

## 📸 Screenshots

![CodeForge IDE](https://via.placeholder.com/800x400?text=CodeForge+Online+IDE)

## 🏗️ Project Structure

```
Online-Compiler/
├── 📂 Backend/                          # FastAPI & Flask-SocketIO servers
│   ├── main.py                          # FastAPI server (port 8000)
│   ├── socket_server.py                 # Socket.IO server (port 5000)
│   ├── docker_runner.py                 # Code execution in Docker containers
│   ├── db.py                            # Database operations (Supabase)
│   ├── ai_helper.py                     # AI-powered code explanations
│   └── requirements.txt                 # Python dependencies
│
├── 📂 Frontend/                         # Next.js React application
│   ├── pages/
│   │   ├── _app.js                      # App wrapper with global theme
│   │   ├── index.js                     # Main IDE component
│   │   ├── login.js                     # User login page
│   │   └── signup.js                    # User registration page
│   ├── hooks/
│   │   └── useTheme.js                  # Theme management hook
│   ├── lib/
│   │   ├── socket.js                    # Socket.IO client initialization
│   │   └── supabaseClient.js            # Supabase client setup
│   ├── styles/
│   │   └── theme.css                    # Global CSS theme variables
│   ├── package.json                     # Node.js dependencies
│   └── .env.local                       # Frontend environment variables
│
├── 📂 Docker/                           # Code execution environment
│   └── Dockerfile                       # Multi-language code runner image
│
├── 📋 README.md                         # This file
├── 📄 .gitignore                        # Git ignore rules
└── 📦 package.json                      # Root package configuration
```

## 🚀 Quick Start

### Prerequisites

- **Node.js** 16+ & npm/yarn
- **Python** 3.11+
- **Docker** (for code execution)
- **Git**

### Backend Setup

```bash
# Navigate to backend
cd Backend

# Create virtual environment
python -m venv .venv

# Activate virtual environment
# On Windows:
.venv\Scripts\activate
# On macOS/Linux:
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start FastAPI server (Terminal 1)
python main.py
# Runs on http://localhost:8000

# Start Socket.IO server (Terminal 2)
python socket_server.py
# Runs on http://localhost:5000
```

### Frontend Setup

```bash
# Navigate to frontend
cd Frontend

# Install dependencies
npm install

# Start development server
npm run dev
# Opens at http://localhost:3000
```

**Access the IDE:** Open http://localhost:3000 in your browser

## 🔐 Environment Configuration

### Backend `.env` (Keep Private - Never Commit)

```env
# Supabase Configuration
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-private-key

# OpenAI API (for AI features)
OPENAI_API_KEY=sk-proj-xxxxxxxxxxxxx

# Server Configuration
PORT=8000
```

### Frontend `.env.local` (Keep Private - Never Commit)

```env
# API URLs
NEXT_PUBLIC_BACKEND_URL=http://localhost:8000
NEXT_PUBLIC_SOCKET_URL=http://localhost:5000

# Supabase Public Configuration
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_KEY=your-public-key
```

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | Next.js 16, React 18 | Modern web framework |
| **Code Editor** | Monaco Editor | Professional code editing |
| **Real-time** | Socket.IO | WebSocket communication |
| **Backend** | FastAPI, Flask-SocketIO | REST API & WebSockets |
| **Database** | Supabase (PostgreSQL) | User data & history |
| **Authentication** | Supabase Auth | Secure user login |
| **Code Execution** | Docker | Isolated container execution |
| **AI Features** | OpenAI API | Code explanation |
| **Styling** | CSS Variables | Dynamic theme system |

## 🐳 Docker Setup (Code Execution)

```bash
# Build code-runner image
docker build -t code-runner ./Docker

# Verify Docker is running
docker ps
```

The system executes user code safely in isolated Docker containers, supporting:
- **C/C++** - GCC compiler
- **Python** - Python 3.x runtime
- **Java** - OpenJDK runtime

## 📡 API Endpoints

### FastAPI (Port 8000)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/run` | Execute code and return output |
| POST | `/explain` | Get AI explanation of code |
| GET | `/history/{user_id}` | Retrieve user's code history |

### Socket.IO Events (Port 5000)

| Event | Direction | Purpose |
|-------|-----------|---------|
| `join` | Client → Server | Join collaboration room |
| `code_change` | Bidirectional | Sync code changes in real-time |
| `run_code` | Client → Server | Execute code with live output |
| `output` | Server → Client | Stream execution output |
| `input_required` | Server → Client | Request user input |
| `send_input` | Client → Server | Send stdin to process |
| `execution_complete` | Server → Client | Signal execution finished |

## 🚀 Deployment Guide

### Frontend Deployment (Vercel)

```bash
# 1. Push to GitHub
git push origin main

# 2. Go to vercel.com and import repository
# 3. Set Root Directory: ./Frontend
# 4. Add environment variables:
#    NEXT_PUBLIC_BACKEND_URL=https://your-api.com:8000
#    NEXT_PUBLIC_SOCKET_URL=https://your-socket.com:5000
#    NEXT_PUBLIC_SUPABASE_URL=...
#    NEXT_PUBLIC_SUPABASE_KEY=...

# 5. Deploy (auto-deploys on push)
```

### Backend Deployment (Railway)

```bash
# 1. Go to railway.app
# 2. Create new project from GitHub repository
# 3. Create two services:
#    - Service 1: python main.py (FastAPI)
#    - Service 2: python socket_server.py (Socket.IO)
# 4. Set environment variables for both
# 5. Deploy
```

### Using Custom Domain (Cloudflare)

```
yourdomain.com          → Vercel frontend
api.yourdomain.com      → Railway FastAPI
socket.yourdomain.com   → Railway Socket.IO
```

## 📊 Recommended Deployment Stack

| Component | Platform | Cost/Month |
|-----------|----------|-----------|
| Frontend | Vercel | **Free** |
| Backend | Railway | **$5-10** |
| Database | Supabase | **Free** (included) |
| DNS/CDN | Cloudflare | **Free** |
| **Total** | | **$5-10/month** |

## 🔄 Development Workflow

```bash
# 1. Create feature branch
git checkout -b feature/amazing-feature

# 2. Make changes and test locally
npm run dev  # Frontend
python main.py  # Backend

# 3. Commit changes
git add .
git commit -m "feat: add amazing feature"

# 4. Push to GitHub
git push origin feature/amazing-feature

# 5. Create Pull Request on GitHub
# 6. Merge to main branch
# 7. Auto-deploy to Vercel/Railway
```

## 🐛 Troubleshooting

### Port Already in Use

```bash
# Find process using port
lsof -i :8000          # macOS/Linux
netstat -ano | findstr :8000  # Windows

# Kill process
kill -9 <PID>          # macOS/Linux
taskkill /PID <PID> /F # Windows
```

### Docker Issues

```bash
# Check Docker status
docker ps

# Rebuild image
docker build -t code-runner ./Docker

# Test execution
docker run -it code-runner python -c "print('Hello')"
```

### Socket.IO Connection Failed

- Verify Socket.IO server is running on port 5000
- Check CORS settings in `socket_server.py`
- Ensure frontend connects to correct socket URL
- Check browser console for connection errors

### Authentication Issues

- Verify Supabase credentials in `.env` files
- Check API keys are not expired
- Ensure Supabase project is active

## 📝 Features in Detail

### 🎯 Multi-Language Support
- **C/C++** - Full support with GCC compiler
- **Python** - Complete Python 3 runtime
- **Java** - OpenJDK compiler and runtime
- Language detection and syntax highlighting
- Language-specific compiler options

### 🔄 Real-time Collaboration
- Multiple users in same session
- Live code synchronization
- Instant execution results
- Shared code history

### 🌓 Theme System
- Automatic detection of OS theme preference
- Smooth transitions between themes
- CSS variables for easy customization
- Persistent user preferences

### 💾 Code History
- Automatic code saving after execution
- Browse previous executions
- Compare code versions
- User-specific history

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** changes (`git commit -m 'Add AmazingFeature'`)
4. **Push** to branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

## 📄 License

This project is licensed under the **MIT License** - see [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Rohit Kumar** - [@Rohit01030](https://github.com/Rohit01030)

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/) - React framework
- [Monaco Editor](https://microsoft.github.io/monaco-editor/) - Code editor
- [Socket.IO](https://socket.io/) - Real-time communication
- [Supabase](https://supabase.com/) - Backend as a service
- [FastAPI](https://fastapi.tiangolo.com/) - Modern Python web framework
- [OpenAI](https://openai.com/) - AI capabilities

## 📞 Support & Contact

- **Issues**: [GitHub Issues](https://github.com/Rohit01030/Online-Compiler/issues)
- **Email**: rksifir@gmail.com
- **LinkedIn**: [Rohit Kumar](https://linkedin.com/in/rohit-kumar)

## 🎯 Roadmap

- [ ] Add more programming languages (Go, Rust, TypeScript)
- [ ] Implement team workspaces
- [ ] Add code snippet library
- [ ] Create IDE extensions marketplace
- [ ] Add GitHub integration
- [ ] Implement code formatting tools
- [ ] Add performance profiling
- [ ] Create mobile app

---

**Built with ❤️ by Rohit Kumar**
