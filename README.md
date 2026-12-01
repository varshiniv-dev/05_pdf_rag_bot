# 🤖 Ask My PDF Bot

A Retrieval-Augmented Generation (RAG) web application that allows users to upload PDF documents and ask natural-language questions grounded in the document's content.

🔗 **[Live Demo](https://05-pdf-rag-bot.streamlit.app/)**

## ✨ Features
- **PDF Text Extraction & Chunking:** Parses uploaded PDFs into searchable text segments.
- **Semantic Vector Search:** Uses `SentenceTransformers` embeddings and `FAISS` indexing to retrieve the most relevant passages.
- **Interactive UI:** Clean, responsive chat interface built with Streamlit.

## 🛠️ Tech Stack
- **Frontend/App Framework:** Streamlit
- **Language:** Python
- **Embeddings & Vector Store:** SentenceTransformers, FAISS

## 🚀 Local Setup
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd 05_pdf_rag_bot
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the application:**
   ```bash
   streamlit run app.py
   ```
