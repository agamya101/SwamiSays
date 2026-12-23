# SwamiSays

You describe something you're struggling with, and SwamiSays turns it into a 30 to 60 second vertical video narrated with a real quote from Swami Vivekananda's collected works. Built for SVA Hack.

## How it works

1. A crisis check runs first. If the message shows severe distress, the app returns Indian mental health helplines (Tele-MANAS 14416 and KIRAN 1800-599-0019) and makes no video.
2. A sentence-transformers classifier sorts the message into one of eight categories. It accepts English, Hindi and Hinglish.
3. The app picks a quote from a 13.4 MB corpus of Vivekananda's writings. Gemini only chooses the quote's ID. The text itself comes from the corpus and is checked against the source before it is shown.
4. Gemini writes a five-scene script. Without an API key, a local script generator is used instead.
5. FFmpeg renders a 720x1280 video with narration, subtitles and a quote card, in one of three themes.

Finished videos are listed on a history page, stored in SQLite.

## Built with

- Frontend: React 18, TypeScript, Vite
- Backend: Python, FastAPI, SQLite
- Text: Google Gemini 2.5 Flash, sentence-transformers (all-MiniLM-L6-v2)
- Video and speech: FFmpeg, Pillow, edge-tts, with gTTS as a fallback

## Run it

You need Python 3.10+ and Node.js 18+.

Backend:

```bash
git clone https://github.com/agamya101/SwamiSays.git
cd SwamiSays/backend
python -m venv venv
source venv/bin/activate   # on Windows: venv\Scripts\activate
pip install fastapi uvicorn pydantic python-dotenv sentence-transformers edge-tts gTTS Pillow imageio-ffmpeg google-generativeai aiohttp aiofiles pytest
python -m uvicorn server:app --port 8000 --reload
```

To use Gemini, create `backend/.env` with `GEMINI_API_KEY=your_key` before you start the server.

Frontend, in a second terminal:

```bash
cd "frontend/SVA Hack"
npm install
npm run dev
```

The app opens at `http://localhost:5173` and the API docs are at `http://localhost:8000/docs`. On Windows, `run_studio.ps1` or `run_studio.bat` starts both.

Run the tests with `pytest` from the `backend` folder.
