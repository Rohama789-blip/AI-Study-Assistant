# StudySpace — AI Learning Workspace

StudySpace is an AI learning companion that lets students upload PDF chapters and ask questions grounded in their own study material. It uses Retrieval-Augmented Generation (RAG) to retrieve relevant passages from Chroma Cloud and generate student-friendly answers with Groq.

## Features

- Upload up to five PDF chapters
- Extract text and split it into overlapping chunks
- Semantic retrieval using ChromaDB's built-in embedding function
- Context-grounded AI answers with source filename and chunk references
- Document library with indexed document counts
- Responsive learning workspace with drag-and-drop upload
- FastAPI backend and a lightweight HTML/CSS/JavaScript frontend

## Tech stack

- Python, FastAPI, Uvicorn
- ChromaDB Cloud
- Groq API
- PyPDF
- HTML, CSS, JavaScript

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Rohama789-blip/AI-Study-Assistant.git
   cd AI-Study-Assistant
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Copy `.env.example` to `.env` and configure your credentials:

   ```env
   GROQ_API_KEY=your_groq_api_key
   GROQ_MODEL=openai/gpt-oss-120b
   CHROMA_API_KEY=your_chroma_api_key
   CHROMA_TENANT=your_chroma_tenant_id
   CHROMA_DATABASE=study-assistant
   ```

5. Start the application:

   ```bash
   uvicorn api:app --reload
   ```

6. Open http://127.0.0.1:8000.

## Deployment architecture

The frontend is hosted on Vercel and the FastAPI API is hosted on Render. The frontend reads `window.STUDYSPACE_API_URL` (set in `static/index.html`) as the backend base URL. The FastAPI service enables CORS for the separate frontend origin.

## Deploy backend on Render

A Render Blueprint is included in `render.yaml`.

1. Push this repository to GitHub.
2. In Render, choose **New → Blueprint** and select this repository.
3. Render reads `render.yaml` and creates the web service.
4. In the service's Environment settings, add the secret values for:
   - `GROQ_API_KEY`
   - `CHROMA_API_KEY`
   - `CHROMA_TENANT`
5. Keep `GROQ_MODEL` and `CHROMA_DATABASE` at their configured defaults, or change them to match your setup.
6. Deploy and wait for the `/health` check to pass.

The free Render instance may sleep when idle and can have limited memory/CPU. First-time embedding setup may take longer than later requests. Uploaded PDFs are indexed in Chroma Cloud; the local upload folder is temporary.

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Serve the StudySpace interface |
| GET | `/health` | Health and index statistics |
| GET | `/documents` | List indexed PDF documents |
| POST | `/upload` | Upload and index PDF files |
| POST | `/ask` | Ask a question against indexed material |
| DELETE | `/documents` | Remove all indexed document chunks |

## Notes

- Only text-based PDFs are supported; scanned PDFs require OCR before upload.
- Keep API credentials in environment variables. Never commit your `.env` file.
- Chroma Cloud credentials and a Groq API key are required for the full application.

---
Built with FastAPI, ChromaDB and Groq.
