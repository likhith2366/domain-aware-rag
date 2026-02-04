# Domain-Aware RAG System

A sophisticated Retrieval-Augmented Generation (RAG) system that intelligently routes queries to domain-specific knowledge bases and provides accurate answers from documents or web search fallback.

## Features

- **Multi-Domain Knowledge Base**: Separate collections for Products, Support/FAQ, and Financial information
- **Intelligent Query Routing**:
  - Primary: Vector similarity-based routing with confidence scoring
  - Fallback: LLM-powered semantic routing using GPT-4
- **Web Search Fallback**: Automatically searches the web when no relevant documents are found
- **PDF Document Processing**: Upload and process multiple PDF documents per domain
- **Cloud-Based Vector Storage**: Powered by Qdrant for scalable vector search
- **Interactive UI**: Built with Streamlit for easy document management and querying

## Architecture

```
User Query → Query Router → Domain Detection → Vector Search → Answer Generation
                                    ↓
                              (if no match)
                                    ↓
                              Web Search → LLM Response
```

### Components

1. **Query Routing**: Uses vector similarity scores to determine the most relevant domain, with LLM fallback for ambiguous queries
2. **Document Processing**: Splits PDFs into chunks using RecursiveCharacterTextSplitter (1000 chars, 200 overlap)
3. **Vector Store**: Qdrant cloud instance with separate collections for each domain
4. **LLM Integration**: OpenAI's GPT-4 for routing and answer generation
5. **Embeddings**: OpenAI's text-embedding-3-small model

## Prerequisites

- Python 3.8+
- OpenAI API key
- Qdrant Cloud account (free tier available)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd domain-aware-rag
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Configuration

You'll need to provide the following credentials in the Streamlit sidebar:

1. **OpenAI API Key**: Get it from [OpenAI Platform](https://platform.openai.com/api-keys)
2. **Qdrant URL**: Your Qdrant cloud cluster URL (e.g., `https://your-cluster.qdrant.tech`)
3. **Qdrant API Key**: Available from your Qdrant cloud dashboard

## Usage

1. Start the application:
```bash
streamlit run rag.py
```

2. Enter your API credentials in the sidebar

3. Upload documents:
   - Navigate to the appropriate tab (Products, Support, or Finance)
   - Upload one or more PDF documents
   - Wait for processing confirmation

4. Ask questions:
   - Enter your question in the text input
   - The system will automatically route to the correct domain
   - Get answers from your documents or web search fallback

## Domain Collections

### Products Collection
- Product specifications
- Feature documentation
- Product manuals
- Technical details

### Support Collection
- Customer FAQs
- Troubleshooting guides
- How-to documentation
- Support tickets

### Finance Collection
- Financial reports
- Revenue data
- Investment information
- Cost analysis

## How Query Routing Works

1. **Vector Similarity Routing**: The system searches all domains and compares relevance scores (threshold: 0.5)
2. **LLM Fallback**: If confidence is low, GPT-4 analyzes the query semantically
3. **Web Search**: If no relevant documents exist, DuckDuckGo search provides answers

## Technical Stack

- **Framework**: Streamlit
- **LLM**: OpenAI GPT-4
- **Embeddings**: OpenAI text-embedding-3-small
- **Vector DB**: Qdrant Cloud
- **Document Loader**: PyPDF
- **Orchestration**: LangChain, LangGraph
- **Agent Framework**: Agno
- **Web Search**: DuckDuckGo

## Project Structure

```
domain-aware-rag/
├── rag.py              # Main application file
├── requirements.txt    # Python dependencies
└── README.md          # This file
```

## Dependencies

- `langchain` & ecosystem: Document processing and chain orchestration
- `qdrant-client`: Vector database client
- `streamlit`: Web interface
- `pypdf`: PDF document processing
- `agno`: Agent framework for query routing
- `duckduckgo-search`: Web search fallback

## Error Handling

- Automatic fallback to web search if no documents match
- Graceful error messages for connection issues
- Validation of API credentials before processing

## Limitations

- Only supports PDF documents
- Requires internet connection for OpenAI and Qdrant
- Web search results may vary in quality
- English language optimized

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 likhith2366

## Contributing

Contributions are welcome! Here's how you can help:

### Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/your-username/domain-aware-rag.git`
3. Create a new branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Test your changes thoroughly
6. Commit with clear messages: `git commit -m "Add: description of your feature"`
7. Push to your fork: `git push origin feature/your-feature-name`
8. Open a Pull Request

### Guidelines

- Follow existing code style and conventions
- Add comments for complex logic
- Update documentation if you change functionality
- Test your changes before submitting
- Keep pull requests focused on a single feature/fix

### Ideas for Contributions

- Add support for more document formats (DOCX, TXT, etc.)
- Implement caching for improved performance
- Add unit tests and integration tests
- Improve UI/UX design
- Add multilingual support
- Enhance error handling and logging

## Support

For issues and questions:
- Open an issue on GitHub
- Provide detailed description of the problem
- Include error messages and logs if applicable
- Specify your environment (OS, Python version, etc.)
