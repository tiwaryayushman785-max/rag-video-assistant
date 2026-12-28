# RAG Video Assistant

A local **Retrieval-Augmented Generation (RAG)** question-answering pipeline for course videos. It extracts audio, transcribes and translates speech into timestamped English chunks, embeds them locally with Ollama, and answers user questions with pointers to the exact video timestamps.

Runs 100% locally—no external LLM API keys required.

---

## Pipeline Overview

```text
Video files (video/)
   │
   ▼  process_video.py   (FFmpeg)
MP3 audio (audio/)
   │
   ▼  chunks.py          (OpenAI Whisper large-v2, hi → en)
Timestamped JSON chunks (jsons/)
   │
   ▼  ready_chunks.py    (Ollama mxbai-embed-large + Pandas/Joblib)
Vector index (embeddings.joblib)
   │
   ▼  process_incoming   (Cosine similarity + Ollama llama3.2)
Answer with exact video timestamps (response.txt)
```

---

## Tech Stack

- **Audio Extraction:** FFmpeg
- **Speech-to-Text & Translation:** OpenAI Whisper (`large-v2`)
- **Embeddings:** Ollama (`mxbai-embed-large`)
- **Retrieval:** scikit-learn (`cosine_similarity`), NumPy, Pandas, Joblib
- **LLM Generation:** Ollama (`llama3.2`)

---

## Repository Files

| File | Purpose |
| --- | --- |
| `process_video.py` | Converts video files from `video/` into `.mp3` files in `audio/` using FFmpeg |
| `chunks.py` | Transcribes/translates `.mp3` files from Hindi to English using Whisper `large-v2` and saves timestamped segments to `jsons/` |
| `ready_chunks.py` | Calls Ollama's `mxbai-embed-large` model to embed every chunk and persists the dataframe as `embeddings.joblib` |
| `process_incoming` | Embeds a user question, retrieves the top 5 matching chunks via cosine similarity, prompts `llama3.2`, and writes the answer to `response.txt` |

---

## Prerequisites

1. **Python 3.10+** with: `openai-whisper`, `pandas`, `numpy`, `scikit-learn`, `joblib`, `requests`
2. **FFmpeg** installed and available on `PATH`
3. **Ollama** running locally on `http://localhost:11434` with:
   ```bash
   ollama pull mxbai-embed-large
   ollama pull llama3.2
   ```

---

## Usage

1. Place course videos in a `video/` folder and ensure an `audio/` folder exists.
2. Extract audio:
   ```bash
   python process_video.py
   ```
3. Generate timestamped transcripts:
   ```bash
   python chunks.py
   ```
4. Build vector embeddings:
   ```bash
   python ready_chunks.py
   ```
5. Ask a question about the course:
   ```bash
   python process_incoming
   ```
   The generated response is printed to the terminal and saved to `response.txt`.
