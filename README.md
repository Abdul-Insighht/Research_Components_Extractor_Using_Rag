# Research Paper Components Extractor (LangChain + Gemini + Vector Search)

Automated scientific literature analyzer that parses PDF research papers and extracts structured components — **Abstract, Methodology, Dataset, Architecture, Contributions, and Limitations**.

## Key Functionalities
- **Structured Paper Decomposition**: Uses `PyPDF` + `LangChain` (`langchain-google-genai`) prompt pipelines in `main.py` to convert dense academic PDFs into structured JSON/Markdown summaries.
- **Vector-Ready Architecture**: Supports `FAISS` and `ChromaDB` retrieval workflows for multi-paper querying.

## Quick Start
```bash
git clone https://github.com/Abdul-Insighht/Research_Components_Extractor_Using_Rag.git
cd Research_Components_Extractor_Using_Rag
pip install -r requirements.txt
# Add GOOGLE_API_KEY in .env
streamlit run main.py
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)
