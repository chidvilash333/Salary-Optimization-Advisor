# 💰 Salary Optimization Advisor
**Authors:** Chidvilash Yeccharla (002590048) · Sanjay (002504836)  
**Course:** Northeastern University — MS in AI Final Project  

---

## ✅ Platform Recommendation: VS Code (Local)

> Use **Visual Studio Code** on your local machine (Windows or Mac).  
> This is a Flask web app — it needs a running server, which VS Code handles perfectly.  
> Do NOT use Jupyter Notebook or Google Colab (they can't run persistent web servers).

---

## 🗂 Project Structure

```
salary-advisor-flask/
│
├── app.py                    ← Main Flask application (routes)
├── requirements.txt          ← All Python dependencies
├── .env.example              ← Environment variable template
├── .env                      ← YOUR secrets (create from .env.example)
│
├── utils/
│   ├── __init__.py
│   ├── resume_parser.py      ← PDF text extraction (PyPDF2)
│   ├── salary_scraper.py     ← Web scraping (BeautifulSoup + BLS API)
│   └── llm_analyzer.py       ← Claude LLM integration (Anthropic API)
│
├── templates/
│   ├── index.html            ← Input form page
│   └── results.html          ← Report display page
│
└── static/
    ├── css/style.css         ← All styles
    └── js/
        ├── main.js           ← Form interactions + loading overlay
        └── chart.js          ← Salary distribution chart
```

---

## 🚀 Step-by-Step Setup

### STEP 1 — Install Python

Check you have Python 3.10 or 3.11:
```bash
python --version
```
If not installed, download from https://www.python.org/downloads/

---

### STEP 2 — Get your Anthropic API Key (FREE)

1. Go to https://console.anthropic.com
2. Sign up for a free account
3. Click **"API Keys"** in the sidebar
4. Click **"Create Key"** → copy the key (starts with `sk-ant-...`)

> Your Northeastern email qualifies for Claude's free tier.

---

### STEP 3 — Open the project in VS Code

1. Open **VS Code**
2. Go to **File → Open Folder** → select the `salary-advisor-flask` folder
3. Open the built-in terminal: **Terminal → New Terminal** (or Ctrl+`)

---

### STEP 4 — Create a virtual environment

In the VS Code terminal:

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Mac/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

You'll see `(venv)` appear in the terminal — that means it's active.

---

### STEP 5 — Install dependencies

```bash
pip install -r requirements.txt
```

This installs: Flask, PyPDF2, anthropic, beautifulsoup4, requests, python-dotenv

---

### STEP 6 — Set up your environment file

```bash
cp .env.example .env
```

Then open `.env` in VS Code and replace the placeholder:
```
ANTHROPIC_API_KEY=sk-ant-your-actual-key-here
FLASK_SECRET_KEY=pick-any-random-string-here
FLASK_DEBUG=True
```

---

### STEP 7 — Run the application

```bash
python app.py
```

You should see:
```
=======================================================
  💰  Salary Optimization Advisor
  Running at:  http://127.0.0.1:5000
=======================================================
```

---

### STEP 8 — Open in browser

Go to: **http://127.0.0.1:5000**

---

## 🧪 How to Use

1. Enter your **Job Title**, **Location**, and **Current Salary** (required)
2. Optionally fill in Years of Experience, Education, Industry, Skills
3. Optionally upload your **resume as a PDF**
4. Click **"Analyze My Salary"**
5. Wait ~20–30 seconds (LLM takes time)
6. View your personalized salary report

---

## 🔧 Tech Stack (Matches Proposal)

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Web framework | **Flask** | Routes, session, form handling |
| Resume parsing | **PyPDF2** | Extract text from uploaded PDF |
| Salary data | **BeautifulSoup4 + requests** | Scrape Indeed/Glassdoor |
| Official data | **BLS OEWS API** | Free govt salary database |
| LLM analysis | **Anthropic Claude API** | Resume analysis + recommendations |
| Frontend | **Jinja2 templates** | HTML/CSS/JS rendered by Flask |

---

## 💸 Cost

- **Anthropic API:** ~$0.01–$0.05 per analysis (Sonnet pricing)
- **All other APIs:** 100% free (BLS is a US government API)
- New Anthropic accounts get $5 free credits — enough for 100+ test runs

---

## 🐛 Troubleshooting

| Problem | Fix |
|---------|-----|
| `ModuleNotFoundError` | Make sure venv is active and you ran `pip install -r requirements.txt` |
| `ANTHROPIC_API_KEY not set` | Check your `.env` file has the real key |
| `Port 5000 already in use` | Change `port=5000` to `port=5001` in `app.py` |
| PDF shows "could not extract text" | The PDF may be image-scanned; analysis continues without resume |
| Salary scraping returns fallback | BeautifulSoup scraping is best-effort; official BLS data is used when possible |

---

## 📋 Stopping the Server

Press **Ctrl+C** in the terminal to stop Flask.

To deactivate the virtual environment:
```bash
deactivate
```
