# Strict DSA Instructor

> Algorithms or Nothing.

Strict DSA Instructor is an AI-powered learning assistant designed to help users understand Data Structures and Algorithms (DSA). It provides focused explanations through a conversational interface powered by Google Gemini.

**Live Demo:** [strict-dsa-instructor.vercel.app](https://strict-dsa-instructor.vercel.app/)

## Features

- Interactive AI chat for DSA questions.
- Explanations of data structures, algorithms, and problem-solving concepts.
- A strict, DSA-focused instructor persona.
- Responsive dark-themed interface.
- FastAPI REST API with interactive API documentation and a health endpoint.
- Single-domain deployment of the frontend and backend on Vercel.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React, Tailwind CSS, Lucide React |
| Backend | Python, FastAPI, Uvicorn |
| AI | Google Gemini API, Google Gen AI SDK |
| Deployment | Vercel Services |
| Additional infrastructure | Docker, Kubernetes |

## Project Structure

```text
Strict-DSA-Instructor/
├── backend/          # FastAPI application and Python dependencies
├── frontend/         # React application and static assets
├── k8s/              # Kubernetes deployment manifests
├── vercel.json       # Single-project Vercel service configuration
└── README.md
```

## Local Setup

Prerequisites: Git, Python 3.12+, Node.js, npm, and a Google Gemini API key.

### 1. Clone the Repository

```powershell
git clone https://github.com/tejasbhagat47/Strict-DSA-Instructor.git
cd Strict-DSA-Instructor
```

Downloads the source code and opens the project directory.

### 2. Start the Backend

Open a terminal in the repository root.

```powershell
cd backend
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

Creates a virtual environment and installs the Python dependencies.

Create a file named `.env` inside `backend/`:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Keep this key private. Never commit the real key to GitHub.

```powershell
.\venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

Starts the FastAPI server at [http://127.0.0.1:8000](http://127.0.0.1:8000). On macOS/Linux, use `venv/bin/python` instead of `.\venv\Scripts\python.exe`.

### 3. Start the Frontend

Open another terminal in the repository root.

```powershell
cd frontend
npm ci
```

Installs the frontend dependencies using the lock file.

Create a file named `.env.local` inside `frontend/`:

```env
REACT_APP_API_URL=http://127.0.0.1:8000
```

```powershell
npm start
```

Starts the React development server at [http://localhost:3000](http://localhost:3000).

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/health` | Checks whether the API is running |
| POST | `/chat` | Sends a DSA question to Gemini and returns an AI reply |
| GET | `/docs` | Opens the interactive FastAPI documentation |

Example request body for `POST /chat`:

```json
{
  "message": "Explain binary search."
}
```

## Deployment on Vercel

The application uses Vercel Services to deploy React and FastAPI in a single project under one domain. The root `vercel.json` defines the services and routes API requests to the backend.

1. Import the GitHub repository into Vercel.
2. Keep the root directory set to the repository root (`./`).
3. Select the **Services** application preset.
4. Add `GEMINI_API_KEY` as a server-side environment variable.
5. Deploy and test the live chat.

The deployed backend health endpoint is [strict-dsa-instructor.vercel.app/health](https://strict-dsa-instructor.vercel.app/health).

## Author

[Tejas Bhagat](https://github.com/tejasbhagat47)
