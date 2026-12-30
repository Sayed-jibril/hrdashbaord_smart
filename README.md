<div align="center">

# HR Analytics Dashboard Smart
### Interactive Workforce Analytics & GPT-Powered SmartBot

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)

</div>

---

### Overview

**HR Analytics Dashboard Smart** transforms multi-sheet Excel workforce spreadsheets (`DATA.xlsx`) into an interactive analytics environment. Users can filter across employee attributes, salary bands, and age cohorts, inspect live HR KPIs, and query workforce datasets in natural language through **SmartBot**.

---

### Architecture

<div align="center">
  <img src="./assets/architecture.svg?v=2" alt="HR Analytics Dashboard Architecture" width="100%" />
</div>

---

### Repository Structure

```text
hrdashbaord_smart/
├── app.py              # Flask backend & Pandas Excel/XLSX processing API
├── CHATBOT.PY          # SmartBot OpenAI conversational Q&A module
├── RUN_CHATBOT.PY      # Standalone SmartBot runner
├── DATA.xlsx           # Multi-sheet HR workforce dataset
├── index.html          # Interactive dashboard frontend
├── script.js           # Client-side charts, filtering & SmartBot UI logic
├── styles.css          # Dashboard styling
├── requirements.txt    # Python dependencies (Flask, Pandas, Gunicorn, OpenAI)
└── render.yaml         # Cloud deployment configuration
```

---

### Quick Start

```bash
git clone https://github.com/Sayed-jibril/hrdashbaord_smart.git
cd hrdashbaord_smart
pip install -r requirements.txt
python app.py
```
