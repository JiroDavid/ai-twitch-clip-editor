<div align="center">
  <img src="assets/logo.svg" width="160" height="160" alt="AI Twitch Clip Editor"/>

  <h1>AI Twitch Clip Editor</h1>

  <p>Convert horizontal Twitch clips into vertical 9:16 short-form videos with AI subtitles</p>

  [![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
  [![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
  [![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
  [![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logoColor=white)](https://ffmpeg.org)
  [![Whisper](https://img.shields.io/badge/Whisper-412991?style=for-the-badge&logo=openai&logoColor=white)](https://github.com/openai/whisper)
  [![Twitch](https://img.shields.io/badge/Twitch-9146FF?style=for-the-badge&logo=twitch&logoColor=white)](https://dev.twitch.tv)

</div>

---

Converts landscape Twitch clips to vertical 9:16 short-form videos. Whisper transcribes the audio, a vision model detects facecam and gameplay regions, and FFmpeg burns in the captions and handles the crop and reframe. Includes a timeline caption editor and visual crop adjustment UI.

---

## Layout modes

| Mode | Description |
|------|-------------|
| **Cropped** | Crops to centre content |
| **Fullscreen** | Letterboxes to fill the frame |
| **Stacked** | Facecam above gameplay, AI-detected regions |

---

## Features

- **Twitch integration** - OAuth login and direct URL paste
- **AI subtitles** - Whisper transcription with optional LLM refinement and profanity filtering
- **Smart crop detection** - Vision model identifies facecam and gameplay regions automatically
- **Caption editor** - Timeline-based editor to tweak captions before re-rendering
- **Crop editor** - Visual crop adjustment without re-transcribing
- **Metadata generation** - AI produces titles, hashtags, and summaries ready for upload

---

## Prerequisites

| Tool | Purpose | Install |
|------|---------|---------|
| **Python 3.10+** | Backend runtime | [python.org](https://python.org/downloads/) |
| **Node.js 18+** | Frontend runtime | [nodejs.org](https://nodejs.org/) |
| **FFmpeg** | Video processing | `sudo apt install ffmpeg` / `brew install ffmpeg` |
| **Ollama** | Local LLM and vision inference | [ollama.ai](https://ollama.ai) |

### AI models

Whisper downloads automatically on first run (~1.5 GB, `medium` model by default).

Ollama models must be pulled manually:

```bash
ollama pull llava-llama3:8b   # vision: facecam + gameplay region detection (~5 GB)
ollama pull llama3.1:8b       # text: titles, hashtags, subtitle refinement (~4.7 GB)
```

### Twitch app

Register an app at [dev.twitch.tv](https://dev.twitch.tv/console/apps) and set the OAuth redirect to `http://localhost:8000/auth/twitch/callback`.

---

## Setup

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Create `backend/.env`:

```env
TWITCH_CLIENT_ID=your_client_id_here
TWITCH_CLIENT_SECRET=your_client_secret_here
TWITCH_REDIRECT_URI=http://localhost:8000/auth/twitch/callback
FRONTEND_URL=http://localhost:3000
```

### Frontend

```bash
cd frontend
npm install
```

---

## Running

Three processes, each in its own terminal:

```bash
# Terminal 1: Ollama
ollama serve

# Terminal 2: Backend
cd backend && source .venv/bin/activate
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000

# Terminal 3: Frontend
cd frontend && npm run dev
```

Open **http://localhost:3000**

---

## Workflow

1. **Load a clip** - Twitch OAuth, paste URL, or pick a previously downloaded file
2. **Choose a layout** - Cropped, Fullscreen, or Stacked
3. **Process** - Whisper transcribes, vision model detects crop regions, FFmpeg renders
4. **Edit (optional)** - Adjust captions in the timeline editor or crop regions in the visual editor
5. **Export** - Download the final vertical MP4

### Outputs

| File | Contents |
|------|---------|
| `output.mp4` | Vertical 9:16 captioned video |
| `output.srt` / `.ass` | Subtitle files |
| `metadata.json` | AI-generated title, hashtags, summary |
| `reference.jpg` | Key frame used for crop detection |

---

## Project structure

```
ai-twitch-clip-editor/
├── backend/
│   ├── app/
│   │   ├── main.py                     # FastAPI app and CORS
│   │   ├── routes/
│   │   │   ├── auth.py                 # Twitch OAuth
│   │   │   ├── clips.py                # Clip download and resolve
│   │   │   └── jobs.py                 # Job queue and status polling
│   │   └── services/
│   │       ├── transcription.py        # Whisper + SRT/ASS generation
│   │       ├── video.py                # FFmpeg video processing
│   │       ├── layout_analysis.py      # Ollama vision: crop detection
│   │       ├── metadata_generation.py  # Ollama LLM: titles/hashtags
│   │       └── caption_refinement.py   # Ollama LLM: subtitle cleanup
│   └── storage/
│       ├── downloads/
│       └── outputs/
└── frontend/
    └── src/app/
        ├── page.tsx                    # Main app UI
        └── components/                 # Editor panels and modals
```

---

## Tech stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS v4 |
| Backend | Python, FastAPI, Uvicorn |
| Speech-to-text | faster-whisper |
| Vision + LLM | Ollama (`llava-llama3:8b`, `llama3.1:8b`) |
| Video processing | FFmpeg |
| Clip download | yt-dlp |
| Auth | Twitch OAuth2 |

---

## Troubleshooting

**FFmpeg not found**
```bash
ffmpeg -version
```
Make sure it's on PATH. On Windows, close and reopen the terminal after installing.

**Ollama not responding**
```bash
ollama serve
ollama list   # confirm llava-llama3:8b and llama3.1:8b are installed
```

**Twitch OAuth redirect fails**
Check that `TWITCH_REDIRECT_URI` in `.env` exactly matches the redirect URI in the Twitch Developer Console.

**ngrok (optional - for OAuth testing when localhost is blocked)**
```bash
ngrok http 8000
# Update TWITCH_REDIRECT_URI in .env with the ngrok URL
```
