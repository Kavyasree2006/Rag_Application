📚 RAG Application – AI-Powered PDF Question Answering

An AI-powered PDF Question Answering application built using Retrieval-Augmented Generation (RAG). It allows users to upload PDF documents and ask questions in natural language to receive relevant, context-aware answers based on the uploaded content.

🚀 Overview

RAG (Retrieval-Augmented Generation) combines document retrieval with Large Language Models (LLMs) to generate answers using relevant information from uploaded documents.

This application processes PDF files, extracts their text, converts the content into vector embeddings, and retrieves relevant information to answer user questions.

✨ Features

- 📄 PDF Upload: Upload PDF documents through an interactive interface.
- 📝 Text Extraction: Extract text from PDF pages using PyPDF.
- ✂️ Text Chunking: Split extracted content into smaller chunks for efficient retrieval.
- 🧠 Embedding Generation: Convert text chunks into vector embeddings using Hugging Face.
- 🔍 Semantic Search: Retrieve the five most relevant document chunks using FAISS similarity search.
- 🤖 AI-Powered Answers: Generate context-aware responses using the Groq LLM.
- 📖 Source Context: View the retrieved document content and corresponding page numbers.
- 💬 Interactive Interface: Ask questions and receive answers through Streamlit.

🛠️ Technologies Used

Technology| Purpose
Python| Core programming language
Streamlit| User interface
LangChain| RAG pipeline integration
PyPDF| PDF text extraction
Hugging Face| Text embedding generation
FAISS| Vector storage and similarity search
Groq| LLM-based answer generation
Sentence Transformers| Embedding model

Embedding Model

"sentence-transformers/all-MiniLM-L6-v2"

Language Model

"openai/gpt-oss-20b" (configured through Groq)

⚙️ How It Works

1. Upload PDF: The user uploads a PDF document.
2. Extract Text: The application extracts text from the uploaded PDF.
3. Split Text: The extracted content is divided into smaller text chunks.
4. Generate Embeddings: Hugging Face converts the text chunks into numerical vector representations.
5. Store Vectors: FAISS creates a searchable vector database.
6. Ask Questions: The user enters a question related to the PDF.
7. Retrieve Context: FAISS retrieves the five most relevant text chunks.
8. Generate Answer: Groq LLM generates an answer using the retrieved context.
9. Display Results: The application displays the answer and retrieved source content.

🏗️ Project Architecture

          PDF Document
                |
                v
          PDF Upload
                |
                v
          Text Extraction
                |
                v
          Text Chunking
                |
                v
        Hugging Face Embeddings
                |
                v
          FAISS Vector Store
                |
                v
          User Question
                |
                v
        Similarity Search
                |
                v
        Retrieve Top 5 Chunks
                |
                v
           Groq LLM
                |
                v
        Context-Aware Answer
                |
                v
          Display Results

💻 Installation and Setup

1. Clone the Repository

git clone https://github.com/Kavyasree2006/Rag_Application.git

cd Rag_Application

2. Create a Virtual Environment

python -m venv venv

Activate it on Windows:

venv\Scripts\activate

3. Install Dependencies

pip install -r requirements.txt

4. Configure Groq API Key

Create a ".env" file in the project root directory.

Add your Groq API key:

GROQ_API_KEY=your_groq_api_key

Get your API key from "Groq Console" (https://console.groq.com/).

Keep your API key private. Never upload your ".env" file to GitHub.

5. Run the Application

streamlit run app.py

Open the local URL displayed in your terminal to access the application.

📂 Project Structure

Rag_Application/
│
├── app.py
├── requirements.txt
├── .gitignore
├── README.md
└── .env

🎯 Use Cases

- Understanding research papers.
- Asking questions about study materials.
- Extracting information from PDF documents.
- Searching and understanding lengthy documents.
- Supporting document-based learning and research.

🔮 Future Enhancements

- Support for multiple PDF uploads.
- Conversation history and memory.
- Display source references for generated answers.
- Support for DOCX and TXT documents.
- Improved document processing and retrieval.
- Enhanced user interface.

👩‍💻 Author

Kavya Sree Katabathina

GitHub: "Kavyasree2006" (https://github.com/Kavyasree2006)

---

⭐ If you find this project interesting, consider giving it a star!
