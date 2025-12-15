# 🎓 LangGraph 101: Complete Beginner's Guide

Welcome! This guide will help you understand **everything** about LangGraph - from the structure of a lang graph project, to how each configuration works. Perfect for beginners getting started with LangChain and LangGraph.

---

## 📚 Table of Contents

1. [Project Overview](#-project-overview)
2. [The Project Structure?](#-why-this-project-structure)
3. [Package Management: UV vs PIP](#-package-management-uv-vs-pip)
4. [Environment Configuration (.env)](#-environment-configuration-env)
5. [LangSmith Configuration](#-langsmith-configuration)
6. [Model Configuration (utils/models.py)](#-model-configuration-utilsmodelspy)
7. [Utility Functions (utils/utils.py)](#-utility-functions-utilsutilspy)
8. [LangGraph Configuration (langgraph.json)](#-langgraph-configuration-langgraphjson)
9. [Project Dependencies (pyproject.toml)](#-project-dependencies-pyprojecttoml)
10. [Getting Started: Step-by-Step](#-getting-started-step-by-step)
11. [Common Issues & Solutions](#-common-issues--solutions)

---

## 🎯 Project Overview

**LangGraph from 0 to 100 by Ashan** is a hands-on tutorial repository for learning:
- **LangChain v1** - is a Framework for building LLM applications
- **LangGraph v1** - is a Framework for building agent workflows with precise control

### What Makes This Different?

Traditional agent frameworks give you limited control. LangGraph lets you:
- ✅ Define exact execution flows
- ✅ Add human-in-the-loop approvals
- ✅ Build multi-agent systems
- ✅ Handle complex production scenarios

### Learning Tracks

```
📁 notebooks/
├── 📂 LG101/           # Fundamentals
│   ├── langgraph_101.ipynb   # Your first agent
│   └── langgraph_102.ipynb   # Middleware & human-in-loop
└── 📂 LG201/           # Advanced patterns
    ├── email_agent.ipynb     # Stateful agent example
    └── multi_agent.ipynb     # Multi-agent systems
```

---

## 🏗️ Why This Project Structure?

### The Directory Layout

```
langgraph-from 0 to 100 by Ashan/
├── .env                    # 🔐 Your API keys (NEVER commit this!)
├── .python-version         # 🐍 Python version specification
├── pyproject.toml          # 📦 Project metadata & dependencies
├── uv.lock                 # 🔒 Locked dependency versions
├── langgraph.json          # ⚙️ LangGraph server configuration
├── agents/                 # 🤖 Standalone agent implementations
│   ├── __init__.py
│   ├── lg101-weather-agent.py
│   ├── email_agent.py
│   └── ...
├── utils/                  # 🛠️ Shared utilities (DRY principle!)
│   ├── __init__.py
│   ├── models.py          # 🧠 Centralized model configuration
│   └── utils.py           # 🔧 Helper functions
└── notebooks/              # 📓 Interactive learning materials
    ├── LG101/
    └── LG201/
```

### Why Separate `utils/` Directory?

**Problem Without Utils:**
```python
# ❌ Every notebook will have to repeat following:
from dotenv import load_dotenv
load_dotenv()
from langchain.chat_models import init_chat_model
model = init_chat_model("openai:o3-mini")
# ... repeat 10 times across 10 agent files / notebooks
```

**Solution With Utils:**
```python
# ✅ Every file / notebook just have to import:
from utils.models import model
# Done! No duplication, easy to switch models globally
```

**Benefits:**
1. **DRY (Don't Repeat Yourself)** - Change model once, affects all notebooks
2. **Consistency** - Everyone uses the same model configuration
3. **Easy Switching** - Switch from OpenAI to Azure in one place
4. **Beginner Friendly** - Focus on learning, not configuration

### Why Separate `agents/` Directory?

The `agents/` folder contains **production-ready** implementations that can run as services:

```bash
# Run any agent as a server
langgraph dev

# Access via API or LangGraph Studio UI
```

These aren't just examples - they're deployable agents you can use as templates for real projects.

---

## 📦 Package Management: UV vs PIP

### What is UV?
**UV** is a **next-generation Python package manager** - think of it as "pip on steroids."

Its a unified tool that replaces the functionality of `pip`, `pip-tools`, `virtualenv`, `pipx`, `poetry`, and `pyenv`. 


### What is a package manager?
A package manager helps you:
- Install libraries (like LangChain, requests)
- Manage dependencies (sub-packages those libraries need)
- Create isolated environments (so projects don't conflict)
 

### UV vs PIP Comparison

| Feature | PIP (Traditional) | UV (Modern) |
|---------|-------------------|-------------|
| **Speed** | ~30 seconds | ~2 seconds ⚡ |
| **Written in** | Python | Rust 🦀 |
| **Dependency Resolution** | Sometimes fails | Smarter resolver |
| **Lock Files** | Manual (requirements.txt) | Automatic (uv.lock) |
| **Virtual Envs** | Manual creation | Auto-managed |
| **Project Management** | Separate tools needed | All-in-one |

### Key UV Files Explained

#### 1. **`pyproject.toml`** - Project Definition

```toml
[project]
name = "LangGraph From 0 to 100 by Ashan"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "langchain>=1.0.1",
    "langgraph>=1.0.1",
    # ... more packages
]
```

**What it does:**
- Defines your project metadata
- Lists **what** packages you need
- Specifies Python version requirements
- Modern standard (replaces `setup.py`)

#### 2. **`uv.lock`** - Dependency Lock File

```
[[package]]
name = "langchain"
version = "1.0.7"
source = { registry = "https://pypi.org/simple" }
dependencies = [
    { name = "langchain-core" },
    # ... exact versions pinned
]
```

**What it does:**
- Locks **exact** versions of ALL packages (including sub-dependencies)
- Ensures reproducibility - same versions on every machine
- Like `package-lock.json` in Node.js or `Gemfile.lock` in Ruby
- Generated automatically by `uv sync`

**Why it matters:**
```
# Without lock file:
You: Install langchain 1.0.1
Friend: Install langchain 1.0.1 (but gets sub-dependency 2.0 instead of 1.5)
Result: Different behavior! 😱

# With lock file:
Both get EXACT same versions of everything ✅
```

#### 3. **`.python-version`** - Python Version Pinning

```
3.11
```

**What it does:**
- Specifies exact Python version
- Used by tools like `pyenv` or `uv python`
- Ensures team uses same Python version

### UV Commands Cheat Sheet

```bash
# Install dependencies (like pip install -r requirements.txt)
uv sync

# Add a new package
uv add package-name

# Remove a package
uv remove package-name

# Update all packages
uv lock --upgrade

# Run a command in the venv (no activation needed!)
uv run python script.py
uv run jupyter notebook

# Create/activate venv manually (usually not needed)
.venv/Scripts/Activate.ps1  # Windows PowerShell
source .venv/bin/activate    # Linux/Mac
```

### Why Use UV?

1. **10-100x Faster** - Written in Rust, not Python
2. **Better Dependency Resolution** - Solves complex dependency conflicts
3. **Automatic Lock Files** - No manual requirements.txt management
4. **All-in-One Tool** - Replaces pip, pip-tools, virtualenv, pyenv
5. **Modern Standard** - Used by major projects

---

## 🔐 Environment Configuration (.env)

The `.env` file stores **sensitive configuration** that should **never** be committed to git.

### Structure Breakdown

```bash
# ===================================
# OpenAI Configuration (Default)
# ===================================
OPENAI_API_KEY="sk-proj-..."  # Your API key from platform.openai.com
# OPENAI_BASE_URL="..."       # Optional: Custom endpoint (usually commented out)

# ===================================
# LangSmith (Monitoring/Debugging)
# ===================================
LANGSMITH_TRACING=true                           # Enable/disable tracing
LANGSMITH_ENDPOINT=https://api.smith.langchain.com  # Cloud endpoint
LANGSMITH_API_KEY=lsv2_pt_...                    # Your LangSmith API key
LANGSMITH_PROJECT=pr-sparkling-witness-78        # Project name for organizing traces

# ===================================
# Azure OpenAI (Alternative Provider)
# ===================================
AZURE_OPENAI_API_KEY="<azure-openai-api-key>"
AZURE_OPENAI_ENDPOINT="<azure-openai-endpoint>"
AZURE_OPENAI_API_VERSION=""

# ===================================
# Anthropic (Claude)
# ===================================
ANTHROPIC_API_KEY="<anthropic-api-key>"

# ===================================
# AWS Bedrock
# ===================================
AWS_ACCESS_KEY_ID=""
AWS_SECRET_ACCESS_KEY=""
AWS_REGION_NAME=""
AWS_MODEL_ARN=""

# ===================================
# Google Vertex AI
# ===================================
GOOGLE_APPLICATION_CREDENTIALS="./vertexCred.json"
```

### Important Security Notes

⚠️ **The `.env` file contains secrets!**

```bash
# ✅ Good - .env is in .gitignore
echo ".env" >> .gitignore

# ❌ BAD - Never do this!
git add .env
git commit -m "added env"  # 💀 Your API keys are now public!
```

### How Environment Variables Work

```python
# When you run code:
from dotenv import load_dotenv
load_dotenv()  # Reads .env and sets environment variables

import os
api_key = os.getenv("OPENAI_API_KEY")  # Gets the value from .env
```

---

## 📊 LangSmith Configuration

### What is LangSmith?

**LangSmith** is a platform for:
- 🔍 **Debugging** - See every LLM call, token usage, latency
- 📈 **Monitoring** - Track production agent performance
- 🧪 **Testing** - Evaluate LLM outputs
- 👥 **Collaboration** - Share traces with teammates

Think of it as **"DevTools for AI agents"** - like Chrome DevTools but for LLM applications.

### How LangSmith is Configured

#### 1. Environment Variables (`.env`)

```bash
LANGSMITH_TRACING=true                            # Turn tracing on/off
LANGSMITH_ENDPOINT=https://api.smith.langchain.com   # Where to send data
LANGSMITH_API_KEY=lsv2_pt_...                     # Your authentication key
LANGSMITH_PROJECT=pr-sparkling-witness-78         # Project for organizing traces
```

#### 2. Automatic Integration

LangChain **automatically** sends traces to LangSmith when these env vars are set:

```python
from langchain.chat_models import init_chat_model

# No extra code needed! Just having the env vars enables tracing
model = init_chat_model("openai:o3-mini")
response = model.invoke("Hello!")  # 👈 This gets traced automatically!
```

### What Gets Traced?

Every agent execution captures:
- 📝 **Inputs** - User messages, prompts
- 🔄 **Intermediate Steps** - Tool calls, model reasoning
- 📤 **Outputs** - Final responses
- ⏱️ **Performance** - Latency, token counts
- 💰 **Costs** - Estimated API costs

### Setting Up LangSmith

**Option 1: Cloud (Recommended)**

1. Visit https://smith.langchain.com
2. Sign up (free tier available)
3. Get your API key from Settings → API Keys
4. Update `.env`:
   ```bash
   LANGSMITH_API_KEY=your-actual-key-here
   LANGSMITH_TRACING=true
   ```

**Option 2: Disable (for offline work)**

```bash
# Comment out or delete LangSmith config in .env
# LANGSMITH_TRACING=true
```

### Viewing Traces

After running code:
1. Go to https://smith.langchain.com
2. Navigate to your project (e.g., "pr-sparkling-witness-78")
3. See detailed traces of every execution

**Example trace shows:**
```
User Message: "What's the weather in Colombo?"
  ├─ Model Call (OpenAI)
  │   ├─ Input tokens: 150
  │   ├─ Output: Tool call to get_weather()
  │   └─ Latency: 324ms
  ├─ Tool Execution: get_weather(lat=40.71, lon=-74.01)
  │   └─ Result: {"temp": 72, "code": 0}
  └─ Model Call (OpenAI)
      ├─ Input tokens: 180
      ├─ Output: "It's 72°F and clear in Colombo"
      └─ Latency: 298ms

Total cost: $0.0012
```

---

## 🧠 Model Configuration (utils/models.py)

### Why Centralize Model Configuration?

**Problem:** Imagine having 10 files/notebooks, and you want to switch from OpenAI to Azure:

```python
# ❌ Without centralization - edit 10 files!
# notebook1.ipynb
model = init_chat_model("openai:o3-mini")

# notebook2.ipynb
model = init_chat_model("openai:o3-mini")

# ... 8 more notebooks
```

**Solution:** One file to rule them all:

```python
# ✅ utils/models.py - edit once!
model = init_chat_model("openai:o3-mini")

# All notebooks just import:
from utils.models import model
```

### File Structure

```python
"""
Model Initialization File

This file configures the LLM model to be used throughout the application.
"""

"""Default Models"""
import os
from dotenv import load_dotenv
load_dotenv(dotenv_path="../.env", override=True)

# Safety check: Remove invalid placeholder URLs
if 'OPENAI_BASE_URL' in os.environ and '<' in os.environ['OPENAI_BASE_URL']:
    del os.environ['OPENAI_BASE_URL']

from langchain.chat_models import init_chat_model

# The model used by ALL notebooks and agents
model = init_chat_model("openai:o3-mini")

# Alternative: Anthropic's Claude
# model = init_chat_model("anthropic:claude-haiku-4-5")
```

### Switching LLM Providers

The file contains **commented-out sections** for each provider:

#### 1. **OpenAI (Default)** ✅
```python
model = init_chat_model("openai:o3-mini")
```

#### 2. **Anthropic Claude**
```python
# Uncomment this line:
model = init_chat_model("anthropic:claude-haiku-4-5")
```

#### 3. **Azure OpenAI**
```python
# Comment out the default section, uncomment:
from langchain_openai import AzureChatOpenAI

model = AzureChatOpenAI(
    azure_deployment="gpt-4o",
    streaming=True
)
```

#### 4. **AWS Bedrock**
```python
# Comment out default, uncomment:
from langchain_aws import ChatBedrockConverse

model = ChatBedrockConverse(
    aws_access_key_id=os.getenv("AWS_ACCESS_KEY_ID"),
    region_name=os.getenv("AWS_REGION_NAME"),
    model_id=os.getenv("AWS_MODEL_ARN")
)
```

#### 5. **Google Vertex AI**
```python
# Comment out default, uncomment:
model = init_chat_model("google_vertexai:gemini-2.5-flash")
```

### How Notebooks Import Models

Every notebook has this setup cell:

```python
# Add project root to Python path
import sys
from pathlib import Path
project_root = Path().resolve().parent.parent
if str(project_root) not in sys.path:
    sys.path.insert(0, str(project_root))

# Import the centralized model
from utils.models import model  # 👈 Gets model from utils/models.py

# Now `model` is ready to use!
response = model.invoke("Hello!")
```

**Why the path manipulation?**
- Notebooks are in `notebooks/LG101/` or `notebooks/LG201/`
- Utils is in `utils/` (two directories up)
- Python needs to know where to find `utils`

---

## 🔧 Utility Functions (utils/utils.py)

This file contains **reusable helper functions** used across multiple notebooks.

### Function 1: `show_graph()`

**Purpose:** Visualize LangGraph agent flows

```python
def show_graph(graph, xray=False):
    """Display a LangGraph mermaid diagram with ASCII fallback."""
    from IPython.display import Image
    try:
        return Image(graph.get_graph(xray=xray).draw_mermaid_png())
    except Exception as e:
        print(f"⚠️  Image rendering failed: {e}")
        print("\n📊 Showing ASCII diagram instead:\n")
        ascii_diagram = graph.get_graph(xray=xray).draw_ascii()
        print(ascii_diagram)
        return None
```

**What it does:**
1. Tries to render a beautiful Mermaid diagram (flowchart)
2. Falls back to ASCII art if rendering fails
3. Shows agent execution flow visually

**Usage in notebooks:**
```python
from utils.utils import show_graph

# After creating an agent:
agent = create_agent(...)
show_graph(agent)  # 👈 See the graph!
```

**Output example:**
```
    ┌────────┐
    │ START  │
    └───┬────┘
        │
    ┌───▼────────┐
    │  assistant │
    └───┬────────┘
        │
    ┌───▼────────┐
    │ tool_node  │
    └───┬────────┘
        │
    ┌───▼────┐
    │  END   │
    └────────┘
```

### Function 2: `get_engine_for_chinook_db()`

**Purpose:** Create an in-memory SQL database for testing SQL agents

```python
def get_engine_for_chinook_db():
    """Pull sql file, populate in-memory database, and create engine."""
    url = "https://raw.githubusercontent.com/.../Chinook_Sqlite.sql"
    response = requests.get(url)
    sql_script = response.text

    connection = sqlite3.connect(":memory:", check_same_thread=False)
    connection.executescript(sql_script)
    return create_engine(
        "sqlite://",
        creator=lambda: connection,
        poolclass=StaticPool,
        connect_args={"check_same_thread": False},
    )
```

**What it does:**
1. Downloads the Chinook database (music store sample data)
2. Creates an in-memory SQLite database
3. Returns a SQLAlchemy engine for querying

**Why in-memory?**
- Fast - no disk I/O
- Clean - disappears after program ends
- Perfect for demos and testing

**Used in:** LG201 notebooks for SQL agent examples

---

## ⚙️ LangGraph Configuration (langgraph.json)

This file configures the **LangGraph development server** - it lets you run agents as a service.

### File Contents

```json
{
    "dockerfile_lines": [],
    "graphs": {
      "LG101 Weather Agent": "./agents/lg101-weather-agent.py:agent",
      "Music Catalog Subagent": "./agents/music_agent.py:graph",
      "Invoice Subagent": "./agents/invoice_agent.py:graph",
      "Store Supervisor": "./agents/music_store_supervisor.py:supervisor",
      "Store Supervisor with Verification": "./agents/music_store_supervisor_with_interrupt.py:graph",
      "Memory Store Supervisor with Verification": "./agents/memory_enabled_music_store_supervisor_with_interrupt.py:agent",
      "Email Agent": "./agents/email_agent.py:graph"
    },
    "env": ".env",
    "dependencies": [
      "."
    ]
  }
```

### Configuration Breakdown

#### 1. **`graphs`** - Agent Registry

Each entry maps a **friendly name** to a **Python module path**:

```json
"LG101 Weather Agent": "./agents/lg101-weather-agent.py:agent"
```

**Format:** `"Display Name": "path/to/file.py:variable_name"`

- `./agents/lg101-weather-agent.py` - Python file
- `:agent` - Variable in that file containing the graph

**In the Python file:**
```python
# agents/lg101-weather-agent.py
agent = create_agent(...)  # 👈 This is what `:agent` refers to
```

#### 2. **`env`** - Environment File

```json
"env": ".env"
```

Tells LangGraph server to load environment variables from `.env`

#### 3. **`dependencies`**

```json
"dependencies": ["."]
```

Install the current project (`.`) as a dependency. This makes `utils/` importable.

### Using langgraph.json

**Start the development server:**
```bash
uv run langgraph dev
```

**What happens:**
1. Reads `langgraph.json`
2. Loads all agents defined in `graphs`
3. Starts a local API server at `http://127.0.0.1:2024`
4. Opens LangGraph Studio UI in your browser (hosted at LangSmith)
5. Watches for file changes and auto-reloads

**Expected output:**
```
🚀 API: http://127.0.0.1:2024
🎨 Studio UI: https://smith.langchain.com/studio/?baseUrl=http://127.0.0.1:2024
📚 API Docs: http://127.0.0.1:2024/docs
```

**Access your agents:**
```bash
# Via API
curl http://127.0.0.1:2024/runs \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"assistant_id": "LG101 Weather Agent", "input": {"messages": [...]}}'

# Or use LangGraph Studio UI in your browser (automatically opens)
```

**Benefits:**
- Test agents in a production-like environment
- Debug with visual tools
- Share agents with team members
- Build UIs that call agents via API

---

## 📋 Project Dependencies (pyproject.toml)

### Understanding pyproject.toml

This is the **modern standard** for Python project configuration (replaces `setup.py`).

```toml
[project]
name = "langgraph-101"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
requires-python = ">=3.11"

dependencies = [
    "azure-identity>=1.25.1",
    "grandalf>=0.8",
    "ipython>=9.6.0",
    "langchain>=1.0.1",
    "langchain-anthropic>=1.0.0",
    "langchain-aws>=1.1.0",
    "langchain-community>=0.4",
    "langchain-google-vertexai>=3.0.3",
    "langchain-openai>=1.0.1",
    "langgraph>=1.0.1",
    "langgraph-cli[inmem]>=0.4.4",
    "langsmith>=0.4.37",
    "notebook>=7.4.7",
    "openai>=2.6.0",
    "openevals>=0.1.0",
    "protobuf>=6.33.0",
    "python-dotenv>=1.1.1",
    "requests>=2.32.5",
]

[tool.setuptools]
packages = ["agents", "utils"]
```

### Key Dependencies Explained

#### Core LangChain/LangGraph
```toml
"langchain>=1.0.1"           # Main framework
"langgraph>=1.0.1"           # Agent workflow framework
"langchain-core>=1.0.1"      # Core abstractions (auto-installed)
"langsmith>=0.4.37"          # Monitoring/debugging
```

#### LLM Provider Integrations
```toml
"langchain-openai>=1.0.1"           # OpenAI (GPT-4, o1, etc.)
"langchain-anthropic>=1.0.0"        # Anthropic (Claude)
"langchain-aws>=1.1.0"              # AWS Bedrock
"langchain-google-vertexai>=3.0.3"  # Google Vertex AI
```

#### Development Tools
```toml
"notebook>=7.4.7"            # Jupyter notebooks
"ipython>=9.6.0"             # Interactive Python shell
"langgraph-cli[inmem]>=0.4.4"  # LangGraph dev server
```

#### Utilities
```toml
"python-dotenv>=1.1.1"       # Load .env files
"requests>=2.32.5"           # HTTP requests
"azure-identity>=1.25.1"     # Azure authentication
"grandalf>=0.8"              # Graph visualization
```

### Package Specifiers

```toml
"langchain>=1.0.1"  # Minimum version (allows 1.0.1, 1.0.2, 1.1.0, 2.0.0)
"langchain==1.0.1"  # Exact version (only 1.0.1)
"langchain~=1.0.1"  # Compatible version (allows 1.0.1, 1.0.2, but not 1.1.0)
```

**This project uses `>=`** - allows updates while maintaining minimum compatibility.

---

## 🚀 Getting Started: Step-by-Step

### Prerequisites

- ✅ Python 3.11 or higher
- ✅ Git installed
- ✅ OpenAI API key (or another LLM provider)

### Step 1: Clone the Repository

```bash
git clone https://github.com/aspriya/LangGraph-From-0-to-100.git
cd langgraph-From-0-to-100
```

### Step 2: Install UV (if not already installed)

```bash
# Windows
pip install uv

# Mac/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Step 3: Set Up Environment Variables

```bash
# Copy the example file
cp .env.example .env

# Edit .env and add your API keys
# Windows: notepad .env
# Mac/Linux: nano .env
```

**Required variables:**
```bash
OPENAI_API_KEY="your-actual-key-here"
```

**Optional (but recommended):**
```bash
LANGSMITH_API_KEY="your-langsmith-key"  # Get from https://smith.langchain.com
LANGSMITH_TRACING=true
LANGSMITH_PROJECT="my-langgraph-project"
```

### Step 4: Install Dependencies

```bash
# Install all packages
uv sync

# Activate virtual environment
# Windows PowerShell:
.venv\Scripts\Activate.ps1

# Mac/Linux:
source .venv/bin/activate
```

### Step 5: Launch Jupyter

```bash
# Option 1: Using UV (recommended)
uv run jupyter notebook

# Option 2: If venv is activated
jupyter notebook
```

### Step 6: Start Learning!

1. Navigate to `notebooks/LG101/`
2. Open `langgraph_101.ipynb`
3. Run cells sequentially (Shift + Enter)
4. Follow along with the explanations

### Step 7: Run Agents as Services (Optional)

```bash
# Start LangGraph dev server
uv run langgraph dev

# Opens at http://127.0.0.1:2024
# Studio UI automatically opens in browser via LangSmith
```

---

## 🔧 Common Issues & Solutions

### Issue 1: ModuleNotFoundError: No module named 'utils'

**Cause:** Python can't find the `utils` directory

**Solution:** Make sure the notebook has the path setup code:

```python
import sys
from pathlib import Path
project_root = Path().resolve().parent.parent
if str(project_root) not in sys.path:
    sys.path.insert(0, str(project_root))
```

**Or:** Run notebooks from the project root:
```bash
# Instead of:
cd notebooks/LG101
jupyter notebook

# Do this:
cd langgraph-101  # Project root
jupyter notebook
```

---

### Issue 2: API Connection Error

**Error:**
```
APIConnectionError: Connection error. Request URL is missing 'http://' or 'https://'
```

**Cause:** Invalid `OPENAI_BASE_URL` in `.env`

**Solution:** Comment out or remove the line:
```bash
# OPENAI_BASE_URL="<openai-base-url>"  # Comment this out!
```

---

### Issue 3: LangSmith Tracing Errors

**Error:**
```
Failed to batch ingest runs: api_url must start with 'http://' or 'https://'
```

**Cause:** Invalid `LANGSMITH_ENDPOINT` in `.env`

**Solution:** Use the correct endpoint or disable tracing:
```bash
# Option 1: Use correct endpoint
LANGSMITH_ENDPOINT=https://api.smith.langchain.com

# Option 2: Disable tracing
# LANGSMITH_TRACING=true  # Comment this out
```

---

### Issue 4: uv.lock conflicts

**Error:**
```
error: Failed to resolve dependencies
```

**Solution:** Regenerate lock file:
```bash
# Remove old lock
rm uv.lock

# Regenerate
uv sync
```

---

### Issue 5: Python Version Mismatch

**Error:**
```
This project requires Python >=3.11 but you have 3.10
```

**Solution:** Install Python 3.11+:

```bash
# Windows: Download from python.org

# Mac (with Homebrew):
brew install python@3.11

# Linux (Ubuntu):
sudo apt install python3.11
```

Then recreate the environment:
```bash
rm -rf .venv
uv sync
```

---

### Issue 6: Jupyter Kernel Not Found

**Error:** Kernel doesn't show up in Jupyter

**Solution:** Install ipykernel in the venv:
```bash
uv run python -m ipykernel install --user --name=langgraph-101
```

---

## 📚 Additional Resources

### Official Documentation
- **LangChain Docs** - https://docs.langchain.com
- **LangGraph Docs** - https://docs.langchain.com/oss/python/langgraph
- **LangSmith** - https://smith.langchain.com
- **UV Documentation** - https://docs.astral.sh/uv

### Learning Resources
- **LangChain Academy** - https://academy.langchain.com (Free courses!)
- **LangChain Blog** - https://blog.langchain.dev
- **LangChain YouTube** - Tons of tutorials and webinars

### Community
- **Discord** - https://discord.gg/langchain
- **Twitter/X** - @LangChainAI
- **GitHub Discussions** - https://github.com/langchain-ai/langchain/discussions

---

## 🎓 What You've Learned

By reading this guide, you now understand:

✅ **Project Structure** - Why directories are organized this way  
✅ **UV vs PIP** - Modern package management  
✅ **Environment Variables** - Secure configuration management  
✅ **LangSmith** - Debugging and monitoring agents  
✅ **Centralized Models** - DRY principle in action  
✅ **LangGraph Config** - Running agents as services  
✅ **Dependencies** - What each package does  
✅ **Common Issues** - How to troubleshoot problems  

---

## 🎉 Ready to Build?

You're now equipped to:

1. 🏃 **Get started** with the notebooks
2. 🔧 **Configure** your own LLM provider
3. 🐛 **Debug** using LangSmith
4. 🚀 **Deploy** agents as services
5. 📖 **Learn** advanced LangGraph patterns

**Next Steps:**
1. Open `notebooks/LG101/langgraph_101.ipynb`
2. Run through the tutorial
3. Build your first agent!

---

**Happy Learning! 🚀**

*Questions? Check the [GitHub Issues](https://github.com/langchain-ai/langgraph-101/issues) or join the [LangChain Discord](https://discord.gg/langchain)*
