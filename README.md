# LangChain Ollama Embeddings Mini Project

A practical mini project demonstrating how to generate text embeddings using **Ollama** and **LangChain**, running language models locally without requiring external APIs.

## 🎯 Project Overview

This project showcases the integration of Ollama embeddings with LangChain to:
- Generate embeddings for individual query strings
- Create embeddings for multiple documents in batch
- Leverage local language models for AI/ML applications
- Build a foundation for RAG (Retrieval Augmented Generation) systems

## 📋 Features

- **Query Embeddings**: Convert single text queries into high-dimensional vectors
- **Document Embeddings**: Process multiple documents to create embeddings in batch
- **Local Model Execution**: Run embedding models locally using Ollama (no cloud dependency)
- **LangChain Integration**: Utilize LangChain's abstraction for seamless embedding operations

## 🛠️ Tech Stack

- **Python 3.8+**
- **LangChain**: Framework for building LLM-powered applications
- **Ollama**: Local language model runtime
- **nomic-embed-text**: Embedding model (used in this project)
- **Jupyter Notebook**: Interactive development environment

## 📦 Installation & Setup

### Prerequisites
- Python 3.8 or higher
- Ollama installed and running locally ([Download Ollama](https://ollama.ai))

### Step 1: Clone the Repository
```bash
git clone https://github.com/hsachan295-source/langchain-ollama-embeddings.git
cd langchain-ollama-embeddings
```

### Step 2: Create Virtual Environment
```bash
python -m venv .venv

# On Windows
.venv\Scripts\activate

# On macOS/Linux
source .venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install langchain langchain-community ollama
```

### Step 4: Start Ollama
```bash
ollama serve
```

### Step 5: Pull the Embedding Model
```bash
ollama pull nomic-embed-text:latest
```

## 🚀 Usage

Open and run the Jupyter notebook:
```bash
jupyter notebook app.ipynb
```

Or use VS Code with Jupyter extension:
```bash
code app.ipynb
```

### Code Walkthrough

1. **Import OllamaEmbeddings**
   ```python
   from langchain_community.embeddings import OllamaEmbeddings
   ```

2. **Initialize the Embedding Model**
   ```python
   embeddings = OllamaEmbeddings(
       model="nomic-embed-text:latest"
   )
   ```

3. **Generate Query Embedding**
   ```python
   query = "Hello i am Harsh your GenAI Instructor"
   query_embedding = embeddings.embed_query(query)
   ```

4. **Generate Document Embeddings**
   ```python
   documents = [
       "Artificial Intelligence is transforming industries by automating tasks...",
       "Machine Learning is a subset of Artificial Intelligence...",
       "LangChain is a framework used to build applications powered by LLMs...",
       "Ollama allows developers to run open-source language models locally..."
   ]
   doc_embeddings = embeddings.embed_documents(documents)
   ```

5. **Check Embedding Dimension**
   ```python
   embedding_dim = len(embeddings.embed_query(query))
   # Output: 768 (for nomic-embed-text model)
   ```

## 📊 Understanding Embeddings

**What are embeddings?**
Embeddings are numerical representations of text in high-dimensional space (typically 384-1536 dimensions) that capture semantic meaning. Texts with similar meanings have vectors close to each other in this space.

**Why use embeddings?**
- Enable semantic search and similarity calculations
- Form the basis for RAG systems
- Allow clustering and classification tasks
- Support neural network training pipelines

## 🔧 Configuration Options

Modify embedding models or API endpoints:

```python
# Using different models
embeddings = OllamaEmbeddings(
    model="nomic-embed-text:latest",  # or other available models
    base_url="http://localhost:11434"   # default Ollama URL
)
```

## 📈 Next Steps & Use Cases

This foundation can be extended to:
- Build **RAG Systems**: Combine embeddings with LLMs for question-answering
- **Semantic Search**: Find similar documents using embeddings
- **Clustering**: Group documents by semantic similarity
- **Classification**: Use embeddings as features for ML models
- **Chat Applications**: Build intelligent chatbots with context awareness

## 📚 Resources

- [LangChain Documentation](https://python.langchain.com/)
- [Ollama GitHub Repository](https://github.com/ollama/ollama)
- [Embeddings Explained](https://huggingface.co/course/en/chapter5/1)
- [RAG Pattern Overview](https://python.langchain.com/docs/use_cases/question_answering/)

## 🤝 Contributing

Feel free to fork, modify, and submit pull requests for improvements!

## 📝 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

**Harsh Sachan** - GenAI Instructor  
[GitHub](https://github.com/hsachan295-source) | [LinkedIn](https://linkedin.com/in/harsh-sachan)

---

**Last Updated**: June 2026  
**Status**: Active Development
