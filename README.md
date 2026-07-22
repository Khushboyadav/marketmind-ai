# MarketMind AI

**Intelligent Market Research Assistant** powered by IBM watsonx.ai Studio and IBM Granite models, built on a multi-agent AI architecture.

MarketMind AI takes raw market inputs — market data, competitor info, and customer feedback — and runs them through five specialized AI agents to produce a complete, structured market intelligence report.

---

## 🧠 Overview

Instead of one generic AI call, MarketMind AI orchestrates a pipeline of purpose-built agents, each focused on a specific part of market research:

| Agent | Role |
|---|---|
| 🧠 **Master Orchestrator** | Validates input, routes it through the pipeline, compiles the final report |
| 📊 **Market Intelligence Agent** | Market snapshot, key trends, opportunity areas |
| 🔍 **Competitor Analysis Agent** | Rival benchmarking, SWOT analysis, competitive positioning |
| 💬 **Customer Sentiment Agent** | Sentiment scoring, pain point detection, unmet needs |
| 📈 **Trend Forecasting Agent** | Demand forecasting, growth opportunities, risk factors |
| 🎯 **Strategic Recommendations Agent** | Priority actions, market entry plans, growth roadmap |

Later agents in the pipeline receive the outputs of earlier ones — for example, the Trend Forecasting Agent factors in the Market Intelligence, Competitor, and Sentiment outputs before producing its forecast, and the Strategic Recommendations Agent uses everything that came before it.

---

## 🛠️ Tech Stack

- **Backend:** Flask (Python)
- **AI Models:** IBM watsonx.ai + IBM Granite (`ibm/granite-4-h-small`), with automatic fallback to `meta-llama/llama-3-3-70b-instruct`
- **Frontend:** HTML/CSS/JS dashboard (served via Flask templates)
- **Mode switching:** Runs with live IBM Granite when credentials are provided, or in **demo mode** with rich pre-built sample content when they're not

---

## 📁 Project Structure

```
IBM_PROJECT/
├── app.py                 # Flask backend + all 5 AI agents + IBM Granite integration
├── requirements.txt        # flask, flask-cors, ibm-watsonx-ai
├── .gitignore
├── .env.example            # Template for environment variables (no real values)
└── templates/
    └── index.html          # Dashboard UI, agent visualization
```

---

## ⚙️ Setup

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

> Note: `ibm-watsonx-ai` currently requires an older `pandas` build without prebuilt wheels for some newer Python versions. If it fails to install, you can skip it and install the core requirements only:
> ```bash
> pip install flask flask-cors
> ```
> The app will automatically run in demo mode without it.

### 2. Set environment variables (optional — for live IBM Granite)

Copy `.env.example` to `.env` and fill in your real credentials, **or** set them directly in your terminal session:

**PowerShell:**
```powershell
$env:WATSONX_API_KEY = "your-api-key"
$env:WATSONX_PROJECT_ID = "your-project-id"
$env:WATSONX_URL = "your watsonx url"
```

**macOS/Linux:**
```bash
export WATSONX_API_KEY="your-api-key"
export WATSONX_PROJECT_ID="your-project-id"
export WATSONX_URL="your watsonx url"
```

> ⚠️ Never hardcode these values in `app.py` or commit a `.env` file. `.gitignore` is already configured to block this.

Without credentials, the app runs in **demo mode** with pre-built sample content — fully functional for exploring the dashboard and workflow.

### 3. Run the server

```bash
python app.py
```

Then open:
```
http://localhost:5000
```

---

## 🔌 API Endpoints

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/` | Serve the dashboard |
| `POST` | `/api/analyze` | Run the full 5-agent pipeline |
| `POST` | `/api/agent/<name>` | Run a single agent (`market` / `competitor` / `sentiment` / `forecast` / `strategy`) |
| `GET` | `/api/status` | Health check — reports whether live watsonx.ai credentials are detected |

---

## ✅ Features

- IBM watsonx.ai Studio integration
- IBM Granite model support with automatic fallback model
- Agentic, multi-agent architecture (5 collaborating agents)
- Master orchestrator that compiles a unified report
- Market intelligence, competitor SWOT, sentiment analysis, trend forecasting, and strategic recommendations
- Live dashboard with agent pipeline visualization
- Graceful demo mode when no credentials are set — no paid API calls required to explore the app
- Clean separation of backend (`app.py`) and frontend (`templates/index.html`)
- No database required

---

## 🔒 Security

- API credentials are read exclusively from environment variables — never hardcoded in source.
- `.gitignore` excludes `.env` and other credential files from version control.
- `.env.example` is provided as a safe template with placeholder values only.

If you fork or clone this repo, use your **own** IBM watsonx.ai credentials — do not reuse or share API keys.

---

## 📄 License

MIT — feel free to use, modify, and build on this project.

---

## 🙌 Acknowledgments

Built with IBM watsonx.ai Studio and IBM Granite models.
