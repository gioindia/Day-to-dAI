# 🏆 Day-to-dAI: Winner of Reply Student Clash 2025

**Day-to-dAI (D2D)** is an autonomous AI agent prototype designed to solve the "Stress-Minimization Scheduling Problem". Developed for the **Reply Student Clash 2025**, the system leverages **Retrieval-Augmented Generation (RAG)** and Large Language Models (LLMs) to transform unstructured company data into optimized, day-to-day work schedules that prioritize employee mental health and prevent burnout.

---

## 📂 Project Structure
* `main.py`: Core logic for the RAG pipeline and LLM integration.
* `📂 data/`: Folder for PDF datasets containing worker profiles and task lists (e.g., `5workers50tasks.pdf`).
* `📂 docs/`: Folder for technical documentation, including the project booklet and pitch presentation.
* `prompt.txt`: The "Zero-Burnout" optimization logic and scheduling constraints.
* `.env.example`: A template for required API keys and connection strings.

---

## 🚀 Key Features
* **Zero-Burnout Policy**: An optimization algorithm that validates workloads against each worker's individual Stress Tolerance Threshold (STT).
* **Cognitive Recovery (UFT)**: Automatic insertion of 15-minute "Unallocated Focus Time" (UFT) micro-breaks following tasks with high stress levels (> 0.7).
* **Human-In-The-Loop (HITL)**: A hybrid architecture where human contribution is integrated into the final evaluation and decision stages.
* **Dynamic Interleaving**: The system automatically mixes high-complexity tasks with low-complexity ones to ensure sustainable performance.

---

## 🛠️ Installation & Setup

### 1. Prerequisites
* Python 3.8+
* MongoDB Atlas Account (with a Vector Search index) 
* OpenAI API Key 

### 2. Install Dependencies
```bash
pip install PyMuPDF tqdm sentence-transformers pymongo spacy openai python-dotenv
```

### 3. Environment Configuration
Create a .env file in the root directory (refer to .env.example).

---

## 💻 How It Works

The system operates as a sequential pipeline:
* **Ingestion**: Extracts text and structural outlines from PDF documents using PyMuPDF.
* **Vector Memory**: Chunks text into segments of ~500 characters and generates 768-dimensional semantic embeddings.
* **Vector Search**: Stores and indexes content in MongoDB Atlas Vector Search.
* **RAG Retrieval**: Retrieves the top-K relevant segments (worker skills, task details) to build context for user queries.
* **AI Reasoning**: The OpenAI Chat Completion API processes the context and query to generate the final schedule.

To run the prototype:
```bash
python main.py
```

---

## 📚 Technical Stack

* **LLM**: OpenAI GPT models for advanced reasoning.
* **Vector Database**: MongoDB Atlas with Vector Search capabilities.
* **Embeddings**: Sentence-Transformers (all-mpnet-base-v2) for semantic representation.
* **NLP**: spaCy for sentence-aware text segmentation.
* **PDF Parser**: PyMuPDF (fitz) for structured text extraction.

---

## 📈 Sample Output

The system generates a detailed table in output.txt including:
* **Worker Name**: e.g., Worker A.
* **Scheduled Item**: Task ID (e.g., T001) or UFT.
* **Estimated Duration**: Hours assigned per item.
* **Predicted Daily WSS**: Cumulative stress score for the day.
