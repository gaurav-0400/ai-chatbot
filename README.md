# AI Chatbot

An AI-powered conversational chatbot built with **FastAPI, Groq API, HTML, CSS, and JavaScript**. The application provides an interactive chat interface with conversational context, file attachments, and AI-generated responses.

## Live Demo

**Try the chatbot:** [AI Chatbot — Live Application](https://ai-chatbot-frontend-kxlg.onrender.com)
**Deployed on AWS:** [AI Chatbot — AWS Live Application](http://16.176.197.147/)

**Source Code:** [GitHub Repository](https://github.com/gaurav-0400/ai-chatbot)

## Overview

The AI Chatbot allows users to ask questions, continue conversations with contextual history, and upload supported files for AI-assisted analysis. The backend processes user messages and attachments, communicates with the Groq API, and returns generated responses to the frontend.

The application is deployed on Render using two separate services: a static site for the frontend and a web service for the FastAPI backend.

## Features

- **AI-Powered Conversations:** Generate responses using the Groq API and the `openai/gpt-oss-20b` model.
- **Conversational Context:** Maintain recent conversation history for follow-up questions.
- **File Attachments:** Upload supported documents, text files, source-code files, and images.
- **Document Text Extraction:** Extract text from PDF and DOCX files and supported text-based formats.
- **Image and OCR Support:** Extract readable text from images and scanned PDF pages using Tesseract OCR.
- **Interactive Chat Interface:** Display messages and formatted AI responses in a browser-based interface.
- **Dynamic Message Input:** Automatically expand the text area as the user types.
- **Keyboard Shortcuts:** Press Enter to send a message and Shift + Enter to insert a new line.
- **Attachment Preview:** Preview a selected filename and remove it before sending.
- **New Chat:** Start a fresh conversation by clearing the current chat and its in-memory history.
- **Responsive Frontend:** HTML, CSS, and JavaScript-based interface.

## Technology Stack

| Component | Technology |
|---|---|
| Backend Framework | FastAPI |
| Programming Language | Python |
| AI Model Provider | Groq API |
| Language Model | `openai/gpt-oss-20b` |
| Frontend | HTML5, CSS3, JavaScript |
| API Communication | HTTP POST, Fetch API, multipart form data |
| Request Validation | Pydantic |
| PDF Processing | PyMuPDF |
| DOCX Processing | python-docx |
| Image Processing | Pillow |
| Optical Character Recognition | Tesseract OCR, pytesseract |
| Environment Configuration | python-dotenv |
| ASGI Server | Uvicorn |
| Deployment | Render Static Site and Web Service |

## Project Architecture

```text
ai-chatbot/
│
├── main.py                 # FastAPI backend and /chat endpoint
├── requirements.txt        # Python dependencies
├── Dockerfile              # Optional container configuration
├── .dockerignore
├── .gitignore
│
└── frontend/
    ├── index.html           # Chat interface structure
    ├── style.css            # Chat interface styling
    └── script.js            # Chat interactions and API requests
```

### Architecture Overview

```text
User
  |
  v
Static Frontend (HTML, CSS, JavaScript)
  |
  | HTTP POST /chat
  | Message + History + Optional File
  v
FastAPI Backend (main.py)
  |
  +--> Validate request and conversation history
  |
  +--> Extract text from an attached file, if provided
  |
  +--> Build the conversation context
  |
  v
Groq API (GPT-OSS 20B)
  |
  v
AI-Generated Response
  |
  v
FastAPI JSON Response
  |
  v
Frontend Displays the Answer
```

## How It Works

1. **User Input:** The user enters a question in the chat interface and can optionally attach a file.
2. **Request Preparation:** JavaScript packages the message, recent conversation history, and optional file into a multipart form-data request.
3. **Backend Processing:** FastAPI receives the request through the `/chat` endpoint and validates the submitted data.
4. **File Processing:** If a file is attached, the backend extracts its text using the appropriate document-processing library or OCR.
5. **Context Construction:** The backend combines the system instructions, recent conversation history, current question, and any extracted file content.
6. **LLM Integration:** The backend sends the prepared messages to the Groq API using the configured language model.
7. **Response Handling:** FastAPI returns the generated response as JSON.
8. **Frontend Rendering:** JavaScript displays the answer in the chat interface and updates the conversation history.

## Supported File Types

The backend currently accepts the following extensions:

| Category | Supported formats |
|---|---|
| Documents | `.pdf`, `.docx` |
| Text and source code | `.txt`, `.py`, `.js`, `.html`, `.css`, `.json`, `.md` |
| Images | `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif` |

The current backend enforces a **5 MB upload limit** and limits extracted text to 30,000 characters. Image OCR and OCR for scanned PDF pages require Tesseract to be installed in the execution environment.

## Getting Started — Local Setup

### Prerequisites

Install the following before running the application:

- Python 3.10 or a compatible version supported by the project's dependencies
- Git
- A Groq API key
- Tesseract OCR for image and scanned-PDF text extraction

### 1. Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/gaurav-0400/ai-chatbot.git
cd ai-chatbot
```

### 2. Create a Virtual Environment

**Windows:**

```powershell
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Python Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure the Groq API Key

Create a `.env` file in the project root, alongside `main.py`, and add:

```env
GROQ_API_KEY=your_groq_api_key
```

Get an API key from the [Groq Console](https://console.groq.com/).

The backend loads the key using `python-dotenv` and uses it to authenticate requests to the Groq API.

### 5. Install Tesseract OCR

Tesseract is used when the application needs OCR to extract text from images or scanned PDF pages.

On Windows, install Tesseract OCR and ensure its executable is available on your system PATH. If needed, configure the `TESSERACT_CMD` environment variable with the full path to the executable.

For example:

```env
TESSERACT_CMD=C:\Program Files\Tesseract-OCR\tesseract.exe
```

Restart the terminal after changing the PATH.

### 6. Run the FastAPI Backend

From the repository root, run:

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

The backend will be available at:

```text
http://127.0.0.1:8000
```

FastAPI's interactive API documentation is available at:

```text
http://127.0.0.1:8000/docs
```

### 7. Run the Frontend

Open a second terminal and navigate to the frontend folder:

```bash
cd frontend
python -m http.server 5500
```

Open the frontend at:

```text
http://localhost:5500
```

The frontend's API request in `frontend/script.js` currently points to the deployed backend. To test the complete application locally, update the `/chat` request URL to:

```javascript
http://127.0.0.1:8000/chat
```

The backend's CORS configuration must also allow `http://localhost:5500`, which is included in the current configuration.

## Deployment on Render

The application uses separate frontend and backend services. Docker is not required for this deployment approach.

### Backend — Render Web Service

The FastAPI backend is deployed from the repository root.

- **Root directory:** Repository root
- **Build command:**

  ```bash
  pip install -r requirements.txt
  ```

- **Start command:**

  ```bash
  uvicorn main:app --host 0.0.0.0 --port $PORT
  ```

- **Environment variables:** Configure `GROQ_API_KEY` in the Render service settings. Configure Tesseract availability for OCR features.

### Frontend — Render Static Site

The frontend is deployed as a separate static site.

- **Root directory:** `frontend`
- **Publish directory:** `.`

The static site serves `index.html`, `style.css`, and `script.js` directly. The JavaScript sends requests to the deployed backend endpoint.

### Frontend–Backend Communication

The frontend and backend are hosted separately, so the frontend must use the correct backend URL. The backend must also allow the frontend's deployed origin in its CORS configuration.

After updating either service, verify the live frontend and test that requests to `/chat` return valid responses.

## Screenshots

Add screenshots of the running application to the `screenshots/` folder in the repository.

Suggested structure:

```text
screenshots/
├── chatbot-home.png
├── chatbot-response.png
├── file-attachment.png
└── document-analysis.png
```

### Chat Interface

![AI Chatbot Home Interface](screenshots/chatbot-home.png)

### AI-Generated Response

![AI Chatbot Response](screenshots/chatbot-response.png)

### File Attachment

![File Attachment Preview](screenshots/file-attachment.png)

### Document Analysis

![AI Chatbot Document Analysis](screenshots/document-analysis.png)

*Replace these image paths with your actual screenshots after capturing them from the running application.*

## API Reference

### `POST /chat`

Accepts a message, optional conversation history, and an optional file attachment using multipart form data.

**Form fields:**

| Field | Description |
|---|---|
| `message` | Current user message |
| `history` | JSON-encoded list of recent user and assistant messages |
| `file` | Optional uploaded file |

**Response format:**

```json
{
  "reply": "The AI-generated response appears here."
}
```

The endpoint returns the AI-generated reply in JSON format. Errors such as invalid input, unsupported files, oversized uploads, or upstream AI service failures are handled by the backend.

## Future Enhancements

- Add automated backend and frontend tests.
- Improve error handling and user-facing status messages.
- Add configurable model selection.
- Introduce streaming responses for real-time output.
- Improve accessibility and mobile responsiveness.
- Add automated deployment checks and monitoring.

## Author

**Gaurav Kumar**

- GitHub: [gaurav-0400](https://github.com/gaurav-0400)
- Project Repository: [AI Chatbot](https://github.com/gaurav-0400/ai-chatbot)
