
# DeepSeek RAG Application

A Retrieval-Augmented Generation (RAG) application built with .NET 9 and Microsoft Kernel Memory, using DeepSeek models via Ollama for document processing and question answering.

## Features

- Document import and processing using Kernel Memory
- Question answering with RAG capabilities
- Integration with DeepSeek models through Ollama
- Interactive console interface
- Source citation for answers

## Prerequisites

- .NET 9 SDK
- Ollama installed and running locally
- DeepSeek model (`deepseek-r1:1.5b`) pulled in Ollama

## Setup

1. **Install Ollama**
```
   # Follow installation instructions at https://ollama.ai
```

2. **Pull DeepSeek Model**
```
   ollama pull deepseek-r1:1.5b
```

3. **Start Ollama Service**
```
   ollama serve
```
The service should be running on `http://localhost:11434`

4. **Clone and Build**
```
   git clone <your-repo-url>
   cd DeepseekRAG
   dotnet restore
   dotnet build
```

## Usage

1. **Prepare Document**
- Place your document file (e.g., `budget.txt`) in the project root directory
- The application will import and process this document for RAG

2. **Run Application**
```
   dotnet run
```

3. **Ask Questions**
- Once the document is imported, you can ask questions about its content
- The application will provide answers based on the document with source citations

## Configuration

The application is configured to use:
- **Endpoint**: `http://localhost:11434`
- **Text Model**: `deepseek-r1:1.5b` with 131,072 max tokens
- **Embedding Model**: `deepseek-r1:1.5b` with 2,048 dimensions

You can modify these settings in `Program.cs`:

```
var config = new OllamaConfig
{
    Endpoint = "http://localhost:11434",
    TextModel = new OllamaModelConfig("deepseek-r1:1.5b", 131072),
    EmbeddingModel = new OllamaModelConfig("deepseek-r1:1.5b", 2048)
};
```

## Dependencies

- Microsoft.KernelMemory.AI.Ollama (0.98.250508.3)
- Microsoft.KernelMemory.Core (0.98.250508.3)
- Microsoft.SemanticKernel (1.65.0)

## Troubleshooting

### Common Issues

1. **"File not found" Error**
   - Ensure your document file exists in the project root
   - Check file path and permissions

2. **Ollama Connection Issues**
   - Verify Ollama is running: `ollama list`
   - Check if the service is accessible at `http://localhost:11434`

3. **Model Not Found**
   - Pull the required model: `ollama pull deepseek-r1:1.5b`
   - Verify model is available: `ollama list`

### Performance Tips

- Larger documents may take longer to process
- Consider chunking very large documents
- Adjust token limits based on your model's capabilities
