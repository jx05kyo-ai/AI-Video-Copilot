# AI Video Copilot

An intelligent video editing assistant that combines the power of **Large Language Models** with **programmatic video processing**. Upload a video, describe what you want in natural language, and let the AI agent handle the rest through OpenAI-compatible Function Calling.

> Built as a portfolio project demonstrating Agent architecture, Tool Calling workflows, and production-grade Python engineering.

## Features

| Tool | Description | Output |
|------|-------------|--------|
| **Trim Video** | Cut a segment between two time points | `.mp4` |
| **Extract Audio** | Separate the audio track from a video | `.mp3` |
| **Video to GIF** | Convert a video segment to animated GIF | `.gif` |
| **Generate Video** | AI-generate a short video from a text prompt (Doubao Seedance) | `.mp4` |

Video editing operations are performed locally via MoviePy. AI video generation is powered by the Doubao Seedance model through the Volcengine Ark API.

## Architecture

```mermaid
flowchart TD
    A[User uploads video] --> B[User types natural language request]
    B --> C[Gradio UI sends to Agent Core]
    C --> D[LLM receives prompt + tool schemas]
    D --> E{LLM decides: call tool?}
    E -->|Yes| F[Agent parses tool name + arguments]
    F --> G[Tool Registry dispatches to handler]
    G --> H[MoviePy executes video operation]
    H --> I[Tool result returned to LLM]
    I --> J[LLM generates natural language reply]
    J --> K[UI displays result file + message]
    E -->|No| L[LLM responds directly<br/>clarification / unsupported feature]
    L --> K
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| LLM Integration | OpenAI SDK (Function Calling) |
| Model | Qwen (DashScope-compatible) / any OpenAI-compatible model |
| Video Generation | Doubao Seedance (Volcengine Ark API) |
| Video Processing | MoviePy |
| Web UI | Gradio Blocks |
| Configuration | python-dotenv |
| Language | Python 3.10+ |

## Project Structure

```
AI-Video-Copilot/
├── app.py                  # Gradio Web UI entry point
├── agent_core.py           # Agent loop: Function Calling workflow
├── config.py               # Configuration & logging setup
├── utils.py                # Shared validation & file helpers
├── requirements.txt        # Python dependencies
├── .env.example            # Environment variable template
├── README.md               # This file
├── tools/
│   ├── __init__.py         # Tool Registry + schema aggregation
│   ├── trim_video.py       # Trim video tool
│   ├── extract_audio.py    # Extract audio tool
│   ├── video_to_gif.py     # Video to GIF tool
│   └── generate_video.py   # AI video generation (Doubao Seedance)
├── outputs/                # Generated output files
├── uploads/                # User-uploaded video files
└── assets/                 # Static assets
```

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/your-username/AI-Video-Copilot.git
cd AI-Video-Copilot
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

> **Note:** MoviePy requires [FFmpeg](https://ffmpeg.org/) to be installed on your system.
> - macOS: `brew install ffmpeg`
> - Ubuntu: `sudo apt install ffmpeg`
> - Windows: download from [ffmpeg.org](https://ffmpeg.org/download.html) and add to PATH

### 4. Configure environment variables

```bash
cp .env.example .env
```

Edit `.env` and set your API key:

```
OPENAI_API_KEY=sk-your-actual-key
OPENAI_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
MODEL_NAME=qwen-plus
```

### 5. Run the application

```bash
python app.py
```

Open your browser at **http://localhost:7860**

## How It Works

1. **Upload** a video file via the Gradio interface.
2. **Describe** what you want in natural language (e.g., *"Cut from 10 seconds to 20 seconds"*).
3. The **LLM** analyzes your request and decides which tool to call, with what arguments.
4. The **Agent** executes the tool via the Tool Registry — no hardcoded `if/else`.
5. The **tool result** is fed back to the LLM.
6. The **LLM** generates a human-readable reply.
7. The **UI** displays the output file (video / audio / GIF) alongside the reply.

This is a strict **Function Calling** workflow — the model never pretends to complete a task.

## Adding New Tools

Adding a tool requires only three steps:

1. Create a new file in `tools/`, e.g. `tools/add_watermark.py`.
2. Implement the function with a matching signature and export a `SCHEMA` dict.
3. Register it in `tools/__init__.py`:

```python
from tools.add_watermark import add_watermark, SCHEMA as ADD_WATERMARK_SCHEMA

tool_registry["add_watermark"] = add_watermark
TOOL_SCHEMAS.append(ADD_WATERMARK_SCHEMA)
```

No changes to `agent_core.py` or `app.py` are needed.

## Error Handling

The application handles all common error scenarios and returns user-friendly messages:

- Video file not found or unsupported format
- Time range out of bounds (negative, reversed, or exceeding duration)
- Video has no audio track (for extract_audio)
- Missing or invalid API key
- OpenAI API timeout or rate limit
- FFmpeg not installed
- Unknown tool requested by LLM
- Invalid tool arguments

Errors are logged to `app.log` for debugging but never shown as raw tracebacks to the user.

## Future Extensions

Potential directions for expanding this project:

- **Stream responses** — token-by-token streaming via Gradio's streaming API
- **More tools** — video concatenation, speed change, subtitle overlay, format conversion
- **Multi-video workflows** — combine multiple uploaded videos
- **Persistent sessions** — save and restore conversation history
- **Douyin/TikTok integration** — publish edited clips directly to platforms
- **Progressive video preview** — show processing progress in real time
- **Async execution** — run long video operations in background threads

## License

MIT
