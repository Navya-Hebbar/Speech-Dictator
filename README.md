# Speech Dictation Engine

A real-time speech dictation engine that produces clean, structured, grammatically correct text with low latency. The system includes a Python FastAPI backend and a React frontend.

## Features

- Real-time speech-to-text transcription using Vosk
- Filler word removal (um, uh, you know, etc.)
- Repetition detection and removal
- Grammar correction using T5-small model
- Auto-formatting with sentence segmentation and capitalization
- Tone transformation (Formal, Casual, Concise, Neutral)
- Low latency processing (target: ≤1500ms)
- WebSocket streaming support for real-time transcription

## Project Structure

```
.
├── backend/              # Python FastAPI backend
│   ├── main.py          # FastAPI application
│   ├── modules/         # Processing modules (STT, grammar, fillers, etc.)
│   ├── pipeline/        # Main processing pipeline
│   └── utils/           # Utilities (logging, latency tracking)
├── frontend/            # React frontend
│   └── vite-project/    # Vite + React application
└── README.md           # This file
```

## Quick Start

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Run automated setup:
```bash
python setup.py
```

Or manually:
```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

3. Start the server:
```bash
python main.py
```

The API will be available at `http://localhost:8000`

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend/vite-project
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The frontend will be available at `http://localhost:5173`

## Requirements

### Backend
- Python 3.8+
- Vosk speech recognition model
- spaCy English model (en_core_web_sm)
- See `backend/requirements.txt` for full dependencies

### Frontend
- Node.js 16+
- npm or yarn

## API Endpoints

- `GET /health` - Health check
- `POST /asr/stream` - Stream speech and get transcripts
- `POST /process/full` - Full pipeline processing
- `POST /process/fillers` - Remove filler words
- `POST /process/repetition` - Remove repetitions
- `POST /process/grammar` - Correct grammar
- `POST /process/tone` - Transform tone/style

API documentation available at `http://localhost:8000/docs` when the backend is running.

## Processing Pipeline

The full pipeline processes text in the following order:

1. Filler Removal - Removes disfluencies
2. Repetition Removal - Detects and removes duplicate phrases
3. Grammar Correction - Fixes grammar using T5-small model
4. Auto-Formatting - Adds punctuation and capitalization
5. Tone Transformation - Adjusts tone based on selected style

## Configuration

Backend configuration can be set via environment variables or `.env` file:
- `VOSK_MODEL_PATH` - Path to Vosk model directory
- `GRAMMAR_MODEL_NAME` - HuggingFace model name (default: "t5-small")
- `TARGET_LATENCY_MS` - Target latency in milliseconds (default: 1500)

## License

This project is part of DevForge Hackathon.

