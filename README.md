# Local LLM Chat

A single-page chat for a local OpenAI-compatible LLM server (Strata, llama.cpp `llama-server`, LM Studio, …),
showing tokens per second, time to first token and token counts for every answer.

**Live:** https://aiko929.github.io/local-llm-chat/

## Use

1. Paste the server address, e.g. `http://192.168.1.20:8093/v1`, and press *Verbinden*.
2. Chrome / Edge ask once for access to your local network: allow it.
3. Chat. Settings (temperature, max tokens, thinking, system prompt, API key) are under *Einstellungen*.

The address and settings stay in your browser (localStorage); nothing is sent anywhere except to your own server.

## Server requirements

- The server must allow this page's origin via CORS: `https://aiko929.github.io`.
  - Strata: add `"cors_origins": ["https://aiko929.github.io"]` to the model's run config and restart.
  - llama.cpp: `llama-server` sends CORS headers by default.
- An https page calling an http address on your LAN only works in browsers with Local Network Access
  (Chrome / Edge). Firefox and Safari block it as mixed content; `http://localhost` works everywhere.
