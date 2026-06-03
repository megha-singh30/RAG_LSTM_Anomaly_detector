# Financial Intelligence Agent
**RAG + LSTM Anomaly Detection**

## What this does
- Lets you upload 10-K / annual report PDFs and ask analyst-style questions (RAG)
- Detects anomalies in quarterly financial metrics using an LSTM Autoencoder
- Deployable as a Streamlit app (free on Streamlit Cloud)

## Basic steps to begin with (~15 minutes)

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Set up local LLM (free — no API key)
```bash
# Install Ollama: https://ollama.com
ollama pull mistral
```
> **Alternative:** Replace `Ollama(model="mistral")` in `rag_pipeline.py` with:
> `ChatOpenAI(model="gpt-3.5-turbo")` and set `OPENAI_API_KEY` env var

### 3. Get sample financial reports (free)
- Apple 10-K: https://investor.apple.com/sec-filings/annual-reports
- Tesla 10-K: https://ir.tesla.com/sec-filings/annual-reports
- Or search SEC EDGAR: https://www.sec.gov/cgi-bin/browse-edgar

Put PDF files in `data/reports/`

### 4. Run the app
```bash
streamlit run app.py
```

### 5. Or test the pipeline from CLI
```bash
# First: ingest your PDFs
python rag_pipeline.py "What was the total revenue?"

# Test anomaly detection (uses synthetic data)
python anomaly_detector.py
```

## Project structure
```
financial_rag_agent/
├── rag_pipeline.py       # RAG: document loading, embedding, retrieval, LLM chain
├── anomaly_detector.py   # LSTM Autoencoder for financial time-series anomalies
├── app.py                # Streamlit UI combining both
├── requirements.txt
└── data/
    ├── reports/          # Put your PDFs here
    └── chroma_db/        # Auto-created: vector store
```

## Resume bullet points (copy-paste)
> "Built RAG-based financial document intelligence system using LangChain, ChromaDB, and 
> HuggingFace embeddings; integrated LSTM Autoencoder for anomaly detection on quarterly 
> financial metrics — deployed as interactive Streamlit app"

## How to deploy FREE (Week 4 task)
1. Push to GitHub
2. Go to https://share.streamlit.io → Connect repo → Deploy
3. Add your app URL to your resume

## Extending this project
- Swap Mistral for a finance-fine-tuned LLM (FinGPT)
- Add multi-company comparison: "Compare Apple vs Microsoft revenue growth"
- Connect to Yahoo Finance API for live data ingestion
- Add SQL-based structured data retrieval alongside vector search
