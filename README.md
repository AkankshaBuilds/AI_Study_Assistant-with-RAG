🤖 AI Study Assistant with RAG

An AI-powered study assistant that answers students' questions using information retrieved from their uploaded study materials. The project combines Retrieval-Augmented Generation (RAG) with FAISS vector search, sentence embeddings, and Google Gemini to provide context-based answers from PDF documents.

🚀 Features

- 📄 Upload study material in PDF format
- 🔤 Extract text from PDF documents
- ✂️ Split extracted text into smaller chunks
- 🧠 Convert text chunks into vector embeddings
- 🔎 Retrieve the most relevant chunks using FAISS
- 🤖 Generate answers using Google Gemini
- 📚 Answers are based on the uploaded study material
- 🎓 Useful for students preparing from notes, textbooks, and study documents

🏗️ Project Workflow

                PDF Study Material
                       │
                       ▼
                Text Extraction
                       │
                       ▼
                  Text Chunking
                       │
                       ▼
                Text Embeddings
                       │
                       ▼
                 FAISS Index
                       │
                       │
Student Question ──────┤
                       ▼
              Question Embedding
                       │
                       ▼
             Similarity Search
                       │
                       ▼
             Relevant Text Chunks
                       │
                       ▼
                Google Gemini
                       │
                       ▼
                Final Answer

🛠️ Technologies Used

- Python
- Google Colab
- PyPDF2 – PDF text extraction
- Sentence Transformers – text embeddings
- FAISS – vector similarity search
- Google Gemini API – answer generation
- NumPy – numerical/vector operations

🧠 What is RAG?

Retrieval-Augmented Generation (RAG) is a technique that combines information retrieval with generative AI.

Instead of asking the AI to answer only from its general knowledge, the system first searches the uploaded study material for relevant information and then provides that information to the language model as context.

In this project:

Question
   ↓
Find relevant information from PDF
   ↓
Give retrieved information to Gemini
   ↓
Generate answer using that context

This helps the assistant answer questions specifically from the student's study material.

📂 Project Structure

AI-Study-Assistant-RAG/
│
├── AI_Study_Assistant_RAG.ipynb
├── AI_Study_Assistant_Test_Material.pdf
└── README.md

⚙️ Installation

Install the required packages in Google Colab:

pip install -q PyPDF2
pip install -q sentence-transformers
pip install -q faiss-cpu
pip install -q -U google-genai

🔑 Gemini API Setup

The project uses the Google Gemini API.

For security, do not write your API key directly inside the notebook or upload it to GitHub.

In Google Colab, store the key as:

GEMINI_API_KEY

Then access it securely:

from google.colab import userdata
from google import genai

api_key = userdata.get("GEMINI_API_KEY")
client = genai.Client(api_key=api_key)

▶️ How to Run

1. Open "AI_Study_Assistant_RAG.ipynb" in Google Colab.
2. Install the required Python libraries.
3. Configure your Gemini API key using Colab Secrets.
4. Run the PDF upload cell.
5. Upload your study material PDF.
6. Extract the PDF text.
7. Split the text into chunks.
8. Generate embeddings.
9. Create the FAISS vector index.
10. Enter a study question.
11. Retrieve the most relevant chunks.
12. Send the retrieved context to Gemini.
13. View the generated answer.

🧪 Example

Input

What are the three types of machine learning?

Retrieved Information

The system searches the uploaded PDF and retrieves the relevant chunks containing information about machine learning.

AI Output

The three common types of machine learning are:

1. Supervised Learning
2. Unsupervised Learning
3. Reinforcement Learning

🎯 Use Cases

This project can be useful for:

- 📖 College study materials
- 📝 Revision notes
- 📚 Textbooks
- 🎓 Exam preparation
- 📄 Lecture PDFs
- 🧑‍🎓 Personal study assistants

🔮 Future Improvements

Possible improvements include:

- 🌐 Web-based user interface
- 💬 Chat-style conversation interface
- 📑 Support for multiple PDFs
- 🗣️ Voice-based questions
- 📝 Automatic quiz generation
- ❓ MCQ generation from study material
- 📊 Student progress tracking
- 💾 Persistent vector database
- 📱 Mobile-friendly interface
- 📌 Source/chunk references with every answer

📸 Demo

Add screenshots of:

1. PDF upload
2. Extracted text
3. Chunk creation
4. FAISS vector search
5. User question
6. Retrieved chunks
7. Final AI-generated answer

📌 Project Status

Completed – Working Prototype ✅

The current version successfully demonstrates the complete RAG pipeline:

PDF → Text Extraction → Chunking → Embeddings
→ FAISS Retrieval → Gemini → Answer

👩‍💻 Author

Akanksha Dahatonde

AIML Engineering Student

⭐ Future Vision

The goal is to develop this prototype into a complete AI-powered learning platform that can help students understand their own study materials, revise important concepts, and prepare for examinations more efficiently.
