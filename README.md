# Chat with Multiple PDFs 🚀

Leverage the power of AI to have conversations with your PDF documents. This application allows you to upload multiple PDFs and ask natural language questions about their content, receiving intelligent answers powered by Google's Gemini API.

## Features

- 📄 **Multi-PDF Support**: Load and process multiple PDF documents simultaneously
- 🤖 **AI-Powered Responses**: Powered by Google Gemini for accurate, context-aware answers
- 🔍 **Semantic Search**: Intelligently matches your questions with relevant content from the PDFs
- 💬 **Natural Language Interface**: Ask questions in plain English without special syntax
- 🎯 **Context-Aware**: Responses are grounded in the actual content of your PDFs

## How It Works

![RAG Diagram](./assets/llm.png)

The application uses a Retrieval-Augmented Generation (RAG) pipeline:

1. **PDF Loading**: Extracts text content from multiple PDF documents
2. **Text Chunking**: Breaks down content into manageable chunks for processing
3. **Embedding Generation**: Converts text chunks into vector embeddings using Gemini
4. **Similarity Matching**: Finds the most relevant chunks based on your question
5. **Response Generation**: Uses Gemini to generate accurate answers based on matched content

## Installation

### Prerequisites

- Python 3.8 or higher
- A Google Gemini API key

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd CHAT-WITH-MULTIBLE-PDF
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure API Key**
   - Create a `.env` file in the project directory
   - Add your Google Gemini API key:
     ```
     GOOGLE_API_KEY=your_api_key_here
     ```

## Usage

1. **Start the application**
   ```bash
   streamlit run app.py
   ```

2. **Load PDFs**
   - Click the "Upload your PDFs" section
   - Select one or more PDF files to process

3. **Process Documents**
   - Click the "Start Process" button
   - Wait for the processing to complete (you'll see a "Done!" message)

4. **Ask Questions**
   - Type your questions in natural language about the PDF content
   - The app will provide relevant answers based on the loaded documents
   - Only questions related to the PDF content will receive responses

## Project Structure

```
.
├── app.py              # Main Streamlit application
├── helper.py           # Utility functions and helpers
├── requirements.txt    # Python dependencies
├── .env               # API configuration (create this file)
└── assets/            # Images and resources
    └── llm.png        # RAG architecture diagram
```

## Troubleshooting

- **API Key Error**: Ensure your `GOOGLE_API_KEY` is correctly set in the `.env` file
- **PDF Processing Issues**: Verify that the PDF files are valid and not corrupted
- **Slow Responses**: Processing time depends on PDF size and complexity

## License

This project is provided as-is for educational and personal use.
