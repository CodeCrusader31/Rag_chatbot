# RAG (Retrieval-Augmented Generation) Project

A comprehensive Jupyter notebook project that demonstrates building a Retrieval-Augmented Generation (RAG) application using ChromaDB, LangChain, and Google Gemini API.

## Overview

This project showcases:
- **Vector Database Integration**: Using ChromaDB for persistent vector storage and retrieval
- **Web Data Loading**: Scraping and loading content from web pages
- **Text Embedding**: Generating embeddings using Google's Gemini embedding model
- **Semantic Search**: Retrieving relevant documents based on semantic similarity
- **LLM Integration**: Using Google Gemini 2.5 Flash for intelligent question answering
- **RAG Pipeline**: Building a complete pipeline to answer questions based on retrieved context

## Features

### Core Functionality
- **ChromaDB Integration**: Store and retrieve embeddings with persistent storage
- **Web Scraping**: Load content from web pages using LangChain's WebBaseLoader
- **Document Chunking**: Split large documents into manageable chunks with overlap
- **Semantic Search**: Query the vector database for relevant documents
- **Context-Aware QA**: Answer questions based on retrieved context
- **Prompt Engineering**: Use ChatPromptTemplate for structured prompts

### Example Use Cases
- Question answering about LocalFix services
- Service booking information retrieval
- Location and availability queries

## Setup

### Prerequisites
- Python 3.8+
- Jupyter Notebook or JupyterLab
- Google API Key with Gemini API access

### Installation

1. **Install required packages:**
   ```bash
   pip install chromadb langchain langchain-community langchain-google-genai langchain-text-splitters
   ```

2. **Set up your environment:**
   - Get your Google API key from [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Add your API key to the notebook:
     ```python
     api_key = "your-google-api-key-here"
     ```

3. **Run the notebook:**
   - Open `rag.ipynb` in Jupyter
   - Execute cells sequentially to set up the RAG pipeline

## Project Structure

```
├── rag.ipynb              # Main notebook with complete RAG implementation
├── chroma_db/             # ChromaDB persistent storage (auto-created)
├── chromadb/              # Alternative ChromaDB storage location
├── README.md              # This file
└── .gitignore             # Git ignore file
```

## Usage

### 1. Initialize ChromaDB
```python
import chromadb
client = chromadb.PersistentClient(path="./chromadb")
collection = client.create_collection(name="collection3")
```

### 2. Load and Embed Web Content
```python
from langchain_community.document_loaders import WebBaseLoader
from langchain_google_genai import GoogleGenerativeAIEmbeddings

loader = WebBaseLoader(web_paths=["https://your-url.com"])
docs = loader.load()

embeddings = GoogleGenerativeAIEmbeddings(model="models/embedding-001")
vectorstore = Chroma.from_documents(
    documents=docs,
    embedding=embeddings,
    persist_directory="./chroma_db"
)
```

### 3. Create RAG Chain
```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_google_genai import ChatGoogleGenerativeAI

prompt = ChatPromptTemplate.from_template("""
Answer the question based ONLY on the context.
Context: {context}
Question: {question}
""")

llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash", temperature=0.3)
rag_chain = ({"context": retriever, "question": ...} | prompt | llm)
```

### 4. Query the RAG System
```python
response = rag_chain.invoke("Your question here?")
print(response)
```

## Configuration

### Models Used
- **Embedding Model**: `models/embedding-001` - Google's stable embedding model
- **LLM**: `gemini-2.5-flash` - Fast, efficient model for question answering

### Parameters
- **Chunk Size**: 1000 characters
- **Chunk Overlap**: 200 characters
- **Temperature**: 0.3 (for consistent, focused responses)
- **Top Results**: 2 (from vector search)

## Key Components

### Text Splitter
- Uses `RecursiveCharacterTextSplitter` for intelligent chunking
- Maintains context with 200-character overlap

### Vector Store
- ChromaDB for persistence
- Stores documents, embeddings, and metadata

### Retriever
- Semantic search on vector embeddings
- Returns most relevant documents for queries

### LLM Chain
- Formats context and question
- Generates contextual answers
- Returns natural language responses

## Dependencies

```
chromadb>=0.4.0
langchain>=0.1.0
langchain-community>=0.1.0
langchain-google-genai>=0.1.0
langchain-text-splitters>=0.0.1
google-genai>=0.4.0
```

## Error Handling

The project includes error handling for:
- Empty or invalid documents
- Embedding generation failures
- Vector store creation issues
- API rate limits

Documents are added with validation to ensure data integrity.

## Performance Tips

1. **Batch Processing**: Add documents in batches for better performance
2. **Cache Embeddings**: Reuse embeddings for repeated queries
3. **Adjust Chunk Size**: Larger chunks for broader context, smaller for precision
4. **Temperature Control**: Adjust LLM temperature for consistency vs. creativity

## Troubleshooting

### Issue: IndexError in Chroma
- Ensure all documents have valid content
- Check that embeddings are generated successfully
- Verify document count matches embedding count

### Issue: API Rate Limits
- Add delays between API calls
- Use batching for multiple documents
- Consider using a different model

### Issue: Poor Search Results
- Adjust chunk size and overlap
- Refine your queries
- Add more training data to the vector store

## Future Enhancements

- [ ] Multi-language support
- [ ] Document metadata enrichment
- [ ] Query expansion techniques
- [ ] Hybrid search (keyword + semantic)
- [ ] Document versioning
- [ ] Analytics and logging
- [ ] Web API wrapper

## License

This project is open source and available for educational and commercial use.

## Support

For issues, questions, or contributions, please refer to the inline documentation in the notebook.

## References

- [ChromaDB Documentation](https://docs.trychroma.com/)
- [LangChain Documentation](https://python.langchain.com/)
- [Google Gemini API](https://ai.google.dev/)
- [RAG Pattern Guide](https://python.langchain.com/docs/use_cases/question_answering/)
