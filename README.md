# Agentic RAG Medical Assistant

## Overview
This project is an AI-powered medical assistant built using Retrieval-Augmented Generation (RAG) with agentic capabilities. It provides general medical guidance based on user queries about symptoms, translates responses (e.g., to Hindi), and suggests nearby hospitals using open APIs. The system leverages LangGraph for orchestration, LangChain for tools, ChromaDB for vector storage, and HuggingFace models for embeddings and translation.

**Key Components:**
- **Streamlit UI**: User-friendly interface for inputting symptoms and city, displaying responses.
- **LangGraph Agent**: Handles reasoning, tool calls, and response generation.
- **RAG Pipeline**: Retrieves relevant medical knowledge from a vector database.
- **Tools**: Medical retriever, offline translator (English ↔ Hindi), and hospital finder via OpenStreetMap.

⚠️ **Important Disclaimer**: This tool provides **general information only** and is **not a substitute for professional medical advice**. Always consult a doctor for diagnosis or emergencies.

## Features
- **Symptom-Based Guidance**: Analyzes user symptoms and provides possible causes/recommendations from a knowledge base.
- **Multilingual Support**: Translates responses to Hindi using HuggingFace's offline models.
- **Hospital Recommendations**: Fetches nearby hospitals in the user's city using Nominatim (OpenStreetMap API) – no API key required.
- **Agentic Workflow**: Uses LangGraph to decide when to call tools (e.g., retrieve info, translate, or find hospitals).
- **Vector Database**: Stores and retrieves medical knowledge using ChromaDB and HuggingFace embeddings.
- **Demo Mode**: Includes a command-line demo in `ragsystem.py` for testing.

## Technologies Used
- **Framework**: LangGraph, LangChain
- **Embeddings & Vector Store**: HuggingFace (`sentence-transformers/all-MiniLM-L6-v2`), ChromaDB
- **LLM**: OpenAI/OpenRouter (e.g., GPT-3.5-Turbo)
- **Translation**: HuggingFace (`Helsinki-NLP/opus-mt-en-hi`)
- **API**: OpenStreetMap Nominatim (for hospitals)
- **UI**: Streamlit
- **Others**: Requests, PyTorch, Transformers

## Prerequisites
- Python 3.8+
- API Keys: OpenRouter API key (for LLM) – store in `.env` as `OPENROUTER_API_KEY`.
- HuggingFace Hub access (for downloading models).

## Installation

1. **Clone the Repository**:
   ```bash
   git clone <repository-url>
   cd agentic-rag-medical-assistant
   ```

2. **Set Up Virtual Environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install Dependencies**:
   Create a `requirements.txt` with the following and install:
   ```
   streamlit
   langchain
   langchain-openai
   langchain-huggingface
   langchain-chroma
   langgraph
   chromadb
   transformers
   torch
   requests
   python-dotenv
   ```
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure Environment**:
   - Create a `.env` file:
     ```
     OPENROUTER_API_KEY=your_openrouter_api_key
     ```
   - Ensure ChromaDB directory (`./chroma_patient_assistant`) is writable.

5. **Seed Vector Database** (Optional):
   - Run `ragsystem.py` once to seed sample medical documents if the collection is empty.

## Usage

### Streamlit UI (`stream.py`)
1. Run the app:
   ```bash
   streamlit run stream.py
   ```
2. Access at `http://localhost:8501`.
3. Enter your city and query (e.g., "I have chest pain. Explain causes in Hindi and nearby hospitals.").
4. Click "Get Advice" to receive a response.

### Command-Line Demo (`ragsystem.py`)
- Run directly:
  ```bash
  python ragsystem.py
  ```
- It simulates a user query and prints the agent's response.

### Example Query
- Input: "I have chest pain. Explain possible causes in Hindi and tell me nearby hospitals in Rewa."
- Output: Translated explanation of causes + list of hospitals.

## Project Structure
- **`stream.py`**: Streamlit frontend for user interaction and displaying responses.
- **`ragsystem.py`**: Core LangGraph agent setup, tools (retriever, translator, hospital finder), and vector store configuration.
- **`main.py`**: Simple demo script for ChromaDB + HuggingFace embeddings (standalone example, not integrated).
- **`.env`**: Environment variables (e.g., API keys).
- **`chroma_patient_assistant/`**: Persisted ChromaDB directory for medical knowledge.

## How It Works
1. **User Query**: Processed via Streamlit or CLI.
2. **Agent Workflow**:
   - LLM decides tools to call (e.g., retrieve medical info on "chest pain").
   - Tools execute: Retrieve from vector DB, translate if needed, fetch hospitals.
   - Agent compiles a natural response.
3. **Response**: General advice + translations + hospital list.

## Limitations & Improvements
- **Knowledge Base**: Currently seeded with sample docs; expand by adding more medical texts to ChromaDB.
- **Translation**: Limited to English-Hindi; extend with more HuggingFace models.
- **Accuracy**: Relies on seeded data and LLM – not exhaustive or real-time.
- **Enhancements**: Add more tools (e.g., symptom checker API), user authentication, or advanced RAG techniques.

## Contributing
Contributions welcome! Fork the repo, create a branch, and submit a PR. Focus on improving tools, UI, or knowledge base.

## License
MIT License – see [LICENSE](LICENSE) for details.
