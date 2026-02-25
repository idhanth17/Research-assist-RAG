🔍 Local Research Assistant with RAG

This project provides a fully offline, chat-based research assistant that leverages Retrieval-Augmented Generation (RAG) to answer questions from scientific papers and other PDF documents. The system runs entirely locally using a vector database and a CPU-friendly LLM, keeping your data private and secure.

🌟 Features

📄 Multi-PDF Support: Load and process multiple PDF files from a local directory.

🧠 Local LLM: Runs a CPU-optimized model (e.g., Gemma-2-2B-IT GGUF) locally—no API keys required.

💾 Fast Retrieval: Builds and caches a FAISS vector index for efficient document search.

💬 Interactive Chat UI: Uses Gradio for a simple and clean chat interface.

✅ Source References: Answers include citations pointing to the original document and page number.

⚙️ Configurable Paths: All paths (documents, models, index) are set in config.py using relative directories for easy portability.

🧩 How It Works

The pipeline is split into two main stages:

1️⃣ Document Ingestion & Indexing (Offline)

Load PDFs: Reads all files in the /docs folder.

Clean Text: Removes non-ASCII characters and extra whitespace.

Chunking: Splits documents into overlapping segments for better retrieval.

Embedding & Storage: Converts each chunk into embeddings (all-MiniLM-L6-v2) and saves in a FAISS index located in /faiss_index.

2️⃣ Question Answering (Online)

Retrieve: Finds relevant chunks from the FAISS index using your question.

Augment Prompt: Combines retrieved context with your question into a prompt template.

Generate Answer: Uses the local LLM to produce concise answers based only on the retrieved context.

🛠 Setup & Installation
Prerequisites

Python 3.10 – 3.12

Git

OS Tested: Windows 10/11, macOS, Linux (Ubuntu 22.04+)

1️⃣ Clone the Repository
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
cd YOUR_REPOSITORY_NAME
2️⃣ Create Project Folders
mkdir docs
mkdir models
mkdir faiss_index

docs/ → Store your PDF files

models/ → Place your GGUF LLM model here

faiss_index/ → Populated automatically on first run

3️⃣ Add Files

Add your research PDFs to docs/.

Download Gemma-2-2B-IT GGUF model (Q4_K_M recommended) and place in models/.

4️⃣ Install Dependencies
python -m venv venv      # create virtual environment

# Activate environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

pip install -r requirements.txt
5️⃣ Run the Application
python app.py

The system will first build the FAISS index (may take a few minutes).

Once ready, a Gradio server will start. Open the URL shown in the terminal (e.g., http://127.0.0.1:7860) to interact with your documents.

💻 Technology Stack

RAG Framework: LangChain

Language Model: Gemma-2 (via Llama.cpp)

Embedding Model: Sentence-Transformers (all-MiniLM-L6-v2)

Vector Database: FAISS

Frontend: Gradio

📌 Highlights

Fully local RAG pipeline with no external API calls

Modular and portable project structure

Citation-aware answers for academic or research use

Easily extensible to multiple domains, e.g., legal or financial documents