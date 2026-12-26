# Research Paper Components Extractor (LangChain + Gemini + Vector Search)

Interactive **Streamlit** application (`main.py`) powered by **LangChain** and **Google Gemini** that ingests academic PDF papers (`pypdf`) and extracts structured research components: **Abstract, Introduction, Methodology, Dataset, Architecture, Contributions, and Limitations**.

## Key Features
- **Structured Academic Decomposition**: Uses `PromptTemplate` + `ChatGoogleGenerativeAI` in `main.py` to parse dense PDFs into clean, comparable sections.
- **Vector-Store Ready**: Includes `faiss-cpu` and `chromadb` dependencies for chunked retrieval across long manuscripts.

## Project Structure
```
Research_Components_Extractor_Using_Rag/
├── main.py             # Streamlit paper uploader, PyPDF reader & LangChain/Gemini extractor
├── requirements.txt    # langchain, langchain-google-genai, faiss-cpu, chromadb, pypdf, streamlit
└── LICENSE             # MIT License
```

## Tech Stack
Python · Streamlit · LangChain · `langchain-google-genai` · `pypdf` · FAISS · ChromaDB

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/Research_Components_Extractor_Using_Rag.git
cd Research_Components_Extractor_Using_Rag
pip install -r requirements.txt
# Set GOOGLE_API_KEY in a local .env file
streamlit run main.py
```

## Security Note
- A `.env` file with 11 non-empty lines is currently committed in the repository; rotate all exposed keys immediately and run `git rm --cached .env`.

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

## License
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)).
