# Docling FastAPI

A powerful FastAPI-based document processing service that converts various document formats (PDF, DOCX, PPTX, HTML, Markdown, AsciiDoc, and images) into multiple output formats including Markdown, HTML, JSON, YAML, and text. Built on top of [Docling](https://github.com/DS4SD/docling), this service provides a REST API for document conversion with advanced features like image extraction, table extraction, and page rendering.

## ✨ Features

- **Multi-format Support**: Process PDF, DOCX, PPTX, HTML, Markdown, AsciiDoc, and image files
- **Rich Output Formats**: Export documents to Markdown, HTML, JSON, YAML, and plain text
- **Image Extraction**: Automatically extract and save pictures and figures from documents
- **Table Extraction**: Export tables as CSV and HTML with full formatting preservation
- **Page Rendering**: Generate high-quality PNG images for each document page
- **Advanced PDF Processing**: Uses StandardPdfPipeline with PyPdfium2 backend for optimal PDF handling
- **Configurable Pipeline**: Customizable image scaling and generation options
- **RESTful API**: Easy-to-use HTTP endpoints for document processing and file downloads
- **Automatic Organization**: Creates organized output directories for each processed document

## 📋 Prerequisites

- Python 3.8 or higher
- pip (Python package installer)

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/teman67/Docling_FastAPI.git
   cd Docling_FastAPI
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install required dependencies**
   ```bash
   pip install fastapi uvicorn docling pandas pyyaml python-multipart
   ```

   The main dependencies include:
   - `fastapi` - Modern web framework for building APIs
   - `uvicorn` - ASGI server for running FastAPI
   - `docling` - Core document processing library
   - `pandas` - Data manipulation for table exports
   - `pyyaml` - YAML format support
   - `python-multipart` - For file upload handling

## 🎯 Usage

### Starting the Server

Run the FastAPI server using:

```bash
python app.py
```

The server will start on `http://0.0.0.0:8020` with hot-reload enabled.

You can also run it directly with uvicorn:

```bash
uvicorn app:app --host 0.0.0.0 --port 8020 --reload
```

### API Documentation

Once the server is running, access the interactive API documentation at:
- Swagger UI: `http://localhost:8020/docs`
- ReDoc: `http://localhost:8020/redoc`

## 📡 API Endpoints

### 1. Process Document

**Endpoint:** `POST /process/`

Upload and process a document in any supported format.

**Request:**
- Method: POST
- Content-Type: multipart/form-data
- Body: file (binary)

**Example using curl:**
```bash
curl -X POST "http://localhost:8020/process/" \
  -F "file=@/path/to/your/document.pdf"
```

**Example using Python:**
```python
import requests

url = "http://localhost:8020/process/"
file_path = "document.pdf"

with open(file_path, "rb") as file:
    response = requests.post(url, files={"file": file})

print(response.json())
```

**Response:**
```json
{
  "message": "File processed successfully",
  "processing_time": "12.34 seconds",
  "output_directory": "outputs/document",
  "files": [
    "document/document.md",
    "document/document.txt",
    "document/document.json",
    "document/document.yaml",
    "document/document-page-1.png",
    "document/document-table-1.csv",
    "..."
  ]
}
```

### 2. Download File

**Endpoint:** `GET /download/{filename}`

Download a specific processed file from the outputs directory.

**Request:**
- Method: GET
- URL Parameter: filename (path relative to outputs directory)

**Example using curl:**
```bash
curl -X GET "http://localhost:8020/download/document/document.md" \
  --output document.md
```

**Example using Python:**
```python
import requests

url = "http://localhost:8020/download/document/document.md"
response = requests.get(url)

if response.status_code == 200:
    with open("downloaded-document.md", "wb") as f:
        f.write(response.content)
    print("File downloaded successfully.")
else:
    print("Failed to download file:", response.status_code)
```

## 📁 Output Structure

When you process a document, the service creates an organized directory structure in the `outputs` folder:

```
outputs/
├── document.pdf                          # Original uploaded file
└── document/                             # Output directory (named after input file)
    ├── document.md                       # Markdown export
    ├── document.txt                      # Plain text export
    ├── document.json                     # JSON export (structured data)
    ├── document.yaml                     # YAML export (structured data)
    ├── document-with-images.md           # Markdown with embedded images (base64)
    ├── document-with-image-refs.md       # Markdown with image references
    ├── document-with-image-refs.html     # HTML with image references
    ├── document-page-1.png               # Page 1 rendered as image
    ├── document-page-2.png               # Page 2 rendered as image
    ├── document-picture-1.png            # Extracted picture 1
    ├── document-picture-2.png            # Extracted picture 2
    ├── document-table-1.csv              # Table 1 exported as CSV
    ├── document-table-1.html             # Table 1 exported as HTML
    └── document-with-image-refs_artifacts/  # Referenced images directory
        ├── image_000001_hash.png
        └── ...
```

## ⚙️ Configuration

### Pipeline Options

The service uses customizable PDF pipeline options (configured in `app.py`):

```python
pipeline_options = PdfPipelineOptions()
pipeline_options.images_scale = 2.0              # Image scaling factor (default: 2.0)
pipeline_options.generate_page_images = True     # Generate page images
pipeline_options.generate_picture_images = True  # Extract pictures from document
```

### Supported Input Formats

- **PDF** - Portable Document Format (`.pdf`)
- **DOCX** - Microsoft Word documents (`.docx`)
- **PPTX** - Microsoft PowerPoint presentations (`.pptx`)
- **HTML** - HyperText Markup Language (`.html`)
- **Markdown** - Markdown files (`.md`)
- **AsciiDoc** - AsciiDoc documents (`.adoc`)
- **Images** - Common image formats

### Server Configuration

Modify server settings in `app.py`:

```python
uvicorn.run("app:app", 
    host="0.0.0.0",     # Bind to all network interfaces
    port=8020,          # Server port
    reload=True         # Auto-reload on code changes
)
```

## 🔧 Client Example

The repository includes a sample client (`client.py`) demonstrating how to interact with the API:

```python
import requests

# Process a document
url = "http://127.0.0.1:8020/process/"
file_path = "Finit.pdf"

with open(file_path, "rb") as file:
    response = requests.post(url, files={"file": file})

print(response.json())

# Download a processed file
url = "http://127.0.0.1:8020/download/Finit/Finit.md"
response = requests.get(url)

if response.status_code == 200:
    with open("downloaded-file.md", "wb") as f:
        f.write(response.content)
    print("File downloaded successfully.")
else:
    print("Failed to download file:", response.status_code)
```

## 📊 Output Formats Explained

### Markdown (.md)
- Standard markdown format
- Clean, readable text representation
- Preserves document structure (headings, lists, etc.)
- Available in three variants:
  - Plain markdown
  - With embedded images (base64-encoded)
  - With external image references

### HTML (.html)
- Web-ready HTML format
- Preserves formatting and structure
- Supports external image references
- Can be opened directly in web browsers

### JSON (.json)
- Structured data format
- Complete document metadata
- Hierarchical representation
- Easy to parse programmatically
- Pretty-printed with 4-space indentation

### YAML (.yaml)
- Human-readable structured format
- Complete document metadata
- Alternative to JSON
- Useful for configuration-based workflows

### Text (.txt)
- Plain text export
- No formatting preservation
- Useful for text analysis
- Lightweight output

### Tables
- **CSV format**: Standard comma-separated values for spreadsheet applications
- **HTML format**: Formatted tables ready for web display

### Images
- **Page images**: Full-page PNG renders at configurable scale
- **Picture extracts**: Individual images extracted from document
- **Artifacts**: Referenced images for markdown/HTML outputs

## 🐛 Troubleshooting

### Common Issues

**Issue: Import errors when starting the server**
```
Solution: Ensure all dependencies are installed:
pip install fastapi uvicorn docling pandas pyyaml python-multipart
```

**Issue: Port 8020 already in use**
```
Solution: Change the port in app.py or kill the process using port 8020:
# On Linux/Mac
lsof -ti:8020 | xargs kill -9

# Or change the port in app.py
uvicorn.run("app:app", host="0.0.0.0", port=8021, reload=True)
```

**Issue: File upload fails with 413 error**
```
Solution: Large files may exceed default limits. Consider:
1. Increasing client timeout settings
2. Processing files in chunks
3. Adjusting FastAPI/Uvicorn payload limits
```

**Issue: Output directory not found**
```
Solution: The outputs directory is created automatically. Ensure write permissions:
chmod 755 outputs
```

**Issue: Memory errors with large PDFs**
```
Solution: Reduce image scale in pipeline options:
pipeline_options.images_scale = 1.0  # Reduce from 2.0
```

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is provided as-is for document processing tasks. Please check the [Docling library license](https://github.com/DS4SD/docling) for the underlying document processing engine.

## 🙏 Acknowledgments

- Built with [Docling](https://github.com/DS4SD/docling) by IBM Research
- Powered by [FastAPI](https://fastapi.tiangolo.com/)
- PDF processing via [PyPdfium2](https://github.com/pypdfium2-team/pypdfium2)

## 📧 Contact

For questions, issues, or suggestions, please open an issue on the [GitHub repository](https://github.com/teman67/Docling_FastAPI/issues).

---

**Happy Document Processing! 📄✨**
