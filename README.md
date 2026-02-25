# ISU Server Infrastructure

Landing page showcasing a self-hosted AI server architecture.

## Stack

- **OpenClaw** — AI gateway with skills, sandbox, and multi-channel support
- **Ollama** — Local LLM inference (Qwen3 1.7B, CPU-only)
- **ISU-OS-API** — HTTP + WebSocket bridge for chat, audio, metrics, server control
- **Cloudflare Tunnel** — Secure HTTPS access without open ports
- **Audio Pipeline** — STT (Whisper/Google/Vosk), TTS (OpenAI/Google/Piper), Voice Cloning

## View

Open `index.html` in any browser. No build step required.

```bash
# or serve locally
python3 -m http.server 8080
```

## Tech

Bootstrap 5, jQuery, Font Awesome, JetBrains Mono. Single self-contained HTML file.
