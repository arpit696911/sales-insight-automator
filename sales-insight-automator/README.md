## Sales Insight Automator

**Sales Insight Automator** lets you upload a sales CSV/XLSX file, generates AI-powered insights using Groq, and emails the summary to a recipient. The backend is built with FastAPI, and the project now includes Docker support, a minimal React frontend, and CI via GitHub Actions.

---

### Architecture overview

At a high level, the system is composed of:

- **Frontend (`frontend/`)**: Minimal React single-page UI for:
  - Uploading a CSV/XLSX sales file.
  - Entering a recipient email.
  - Submitting the request to the backend and showing loading/success/error states.
- **Backend (`backend/`)**: FastAPI application that:
  - Validates the uploaded file and email.
  - Parses the sales data into a pandas `DataFrame`.
  - Sends a textual representation and basic statistics to the Groq LLM for analysis.
  - Emails the generated summary to the provided recipient.
- **Containerization & Orchestration**:
  - `backend/Dockerfile` builds a Python 3.11 slim image for the FastAPI app.
  - `docker-compose.yml` runs the backend container and wires ports and environment.
- **CI/CD (`.github/workflows/ci.yml`)**:
  - Runs on pull requests to `main`.
  - Installs backend dependencies, runs `flake8` lint, and verifies the Docker build.

You can visualize the architecture as:

- **Browser (React frontend)** → HTTP POST `multipart/form-data` → **FastAPI backend** → **Groq LLM** → **Email (SMTP)**  
- Backend is containerized and exposed on port `8000`, with environment variables used for all secrets and external API credentials.

---

### Project structure

```text
sales-insight-automator
│
├── backend
│   ├── main.py
│   ├── ai_service.py
│   ├── email_service.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend
│   ├── index.html
│   ├── package.json
│   └── src/App.jsx
│
├── docker-compose.yml
├── .env.example
├── README.md
└── .github/workflows/ci.yml
```

---

### Configuration

Copy `.env.example` to `.env` in the `sales-insight-automator` root and fill in your real values:

```bash
cp .env.example .env
```

Required variables:

- **`GROQ_API_KEY`**: API key for the Groq LLM.
- **`EMAIL_USER`**: SMTP username (e.g. your Gmail address).
- **`EMAIL_PASS`**: SMTP password or app-specific password.

Additional optional SMTP settings (already supported by the backend code via `os.getenv`):

- **`SMTP_HOST`** (default: `smtp.gmail.com`)
- **`SMTP_PORT`** (default: `587`)

> Do not commit your real `.env` file—only `.env.example` should be tracked in Git.

---

### Running locally with Docker Compose

From the `sales-insight-automator` directory:

```bash
docker compose up --build
```

This will:

- Build the backend image from `backend/Dockerfile`.
- Start the FastAPI app on `http://localhost:8000`.
- Load environment variables from `.env`.

Health check:

- `GET http://localhost:8000/health` → `{"status": "ok"}`

---

### React frontend (minimal)

The minimal frontend lives in the `frontend/` directory. It uses:

- A single `index.html` page.
- `src/App.jsx` (React + Axios) loaded via script modules.
- A simple form with:
  - File input (CSV/XLSX).
  - Email input.
  - Submit button with loading, success, and error states.

To run the frontend locally (for example, on port `5173` to match the CORS settings in the backend):

```bash
cd frontend
npm install
npm run dev
```

Then open:

- `http://localhost:5173`

Submitting the form will send a `multipart/form-data` request to the backend at `http://localhost:8000/analyze`.

---

### API endpoint

- **Endpoint**: `POST /analyze`
- **Method**: `POST`
- **Content type**: `multipart/form-data`
- **Fields**:
  - **`file`**: Sales data file (`.csv` or `.xlsx`).
  - **`email`**: Recipient email address.

**Behavior**:

- Validates the email format.
- Validates that the uploaded file has a `.csv` or `.xlsx` extension.
- Parses the file into a pandas `DataFrame`.
- Generates an AI summary using Groq.
- Sends the summary to the given email using SMTP.
- Returns JSON:

```json
{
  "message": "Analysis completed and email sent successfully.",
  "email": "recipient@example.com"
}
```

Health check endpoint:

- **`GET /health`** → `{"status": "ok"}`

---

### Security measures

The application uses several basic security measures:

- **Environment variables for secrets**:
  - `GROQ_API_KEY`, `EMAIL_USER`, and `EMAIL_PASS` are loaded from the environment (e.g. via `.env`) and not hard-coded in the source.
- **File type validation**:
  - The backend only accepts `.csv` and `.xlsx` uploads.
  - Attempts to upload other file types will result in a `400` error.
- **Request size limiting**:
  - A middleware enforces a maximum upload size (configured as `MAX_UPLOAD_SIZE_MB` in `backend/main.py`).
- **CORS enabled**:
  - CORS middleware is configured to allow the local frontend origin (e.g. `http://localhost:5173`) while restricting others.
- **Containerized backend**:
  - The FastAPI app runs inside a lightweight Python 3.11 Docker container with a reproducible environment.

For production deployments, you should additionally consider:

- Using HTTPS terminations (via a reverse proxy or managed load balancer).
- Proper secret management (e.g. GitHub Actions secrets, cloud secret managers).
- Hardened Docker images and non-root runtimes.

---

### CI pipeline

GitHub Actions workflow: `.github/workflows/ci.yml`

On each pull request to `main`, the pipeline:

- Checks out the repository.
- Sets up Python 3.11.
- Installs backend dependencies (from `backend/requirements.txt`) plus `flake8`.
- Runs `flake8` linting against the backend code.
- Builds the backend Docker image to ensure the container can be built successfully.

This helps catch style issues and Docker build failures before merging changes.
Backend able to send mails <img width="1882" height="859" alt="image" src="https://github.com/user-attachments/assets/a910ac8c-8788-43d6-9aa3-3dbcc47084f6" />


