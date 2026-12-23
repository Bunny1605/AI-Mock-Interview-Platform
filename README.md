# AI Interview Service

AI-powered mock interview service for resume-based technical and behavioral interview preparation.

This project lets a candidate upload a resume, enter a company and role, and then receive a personalized AI interview flow. The backend generates questions based on the resume and job description, evaluates answers, and produces a final report with feedback and scoring.

## Features

- Resume upload (PDF/DOCX)
- AI-generated interview questions personalized to the resume and target role
- Technical, behavioral, and coding interview flow
- Follow-up / counter questions based on answers
- LLM-based answer evaluation
- Final interview report with strengths and improvements
- MongoDB-backed session persistence
- Optional vector DB / RAG support for richer retrieval context
- React frontend for the interview experience

## Tech stack

- Node.js + Express
- MongoDB + Mongoose
- React + Vite
- Groq / OpenAI / Gemini LLM support
- Qdrant (optional RAG layer)
- PDF / DOCX resume parsing

## Project structure

```text
ai-interview-service/
├── server.js
├── package.json
├── QUICKSTART.md
├── ARCHITECTURE.md
├── .env.example
├── .gitignore
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   └── src/
├── scripts/
├── src/
│   ├── app.js
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── services/
│   └── utils/
└── local_cache/
```

## Prerequisites

- Node.js 18+
- npm
- MongoDB instance
- LLM API key (Groq, OpenAI, or Gemini)
- Optional Docker for local Qdrant

## Setup

1. Install backend dependencies:

```bash
npm install
```

2. Install frontend dependencies:

```bash
cd frontend
npm install
```

3. Create a `.env` file in the root directory:

```env
MONGODB_URI=mongodb://127.0.0.1:27017/ai_interview_service
PORT=8000
FRONTEND_URL=http://localhost:5173

LLM_PROVIDER=groq
LLM_MODEL=llama-3.3-70b-versatile
GROQ_API_KEY=your_groq_key_here
OPENAI_API_KEY=
GEMINI_API_KEY=
LLM_API_KEY=

QDRANT_URL=http://localhost:6333
QDRANT_API_KEY=
```

## Run the app

### Start both backend and frontend together

```bash
npm run dev
```

This starts:

- backend on http://localhost:8000
- frontend on the Vite dev server

### Start backend only

```bash
npm run server
```

### Start frontend only

```bash
cd frontend
npm run dev
```

## Optional: local Qdrant

```bash
docker run -p 6333:6333 qdrant/qdrant
```

## Interview flow

1. User uploads a resume and enters company/role/email.
2. The backend extracts text from the resume.
3. The system creates an interview session in MongoDB.
4. The LLM generates personalized questions based on the role and resume.
5. The user answers questions and may receive follow-up probing questions.
6. The final report is generated with feedback and scoring.

## Main API routes

### Health

```bash
curl http://localhost:8000/health
```

### Start interview

```bash
curl -X POST http://localhost:8000/interviews/start \
  -F "file=@resume.pdf" \
  -F "email=test@example.com" \
  -F "company=ExampleCorp" \
  -F "role=Software Engineer"
```

### Get current question

```bash
curl http://localhost:8000/interviews/:sessionId/question
```

### Submit answer

```bash
curl -X POST http://localhost:8000/interviews/:sessionId/answer \
  -H "Content-Type: application/json" \
  -d '{"answer":"I designed a scalable API with caching and queue-based processing."}'
```

### Get report

```bash
curl http://localhost:8000/interviews/:sessionId/report
```

## Notes

- The project includes a Qdrant/RAG architecture, but the active app flow may have that layer temporarily disabled depending on the development state.
- The repo also contains supporting scripts for dataset and vector-ingestion tasks.

## License

This project is currently provided as-is for learning and development purposes.
