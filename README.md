# Homework Tutor — Voice-First (WhatsApp) — No Weather

Focus: homework assistance with **scaffolding + probing** and **voice automation** (voice notes in; spoken replies out).

## Features
- WhatsApp inbound **voice notes** and **text**
- **Transcription** (Whisper) → **scaffolded hint** (ChatGPT) → **voice reply** (TTS)
- One-step-at-a-time tutoring (Diagnose → Hint → Probe → Check → Next Hint)
- SQLite session logs

## Run locally
```bash
npm install
copy .env.example .env
npm run dev
```
Server runs at http://localhost:8080

## Configure .env
- `OPENAI_API_KEY` (required for transcription + replies + voice)
- `WHATSAPP_VERIFY_TOKEN` (any string you choose, e.g., ADBOXBOT)
- `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_PERMANENT_TOKEN` (from Meta WhatsApp Cloud)

## Connect to WhatsApp Cloud
1. Meta Developers → Create App (Business) → Add **WhatsApp**
2. Copy **Phone Number ID** + generate **Permanent Access Token**
3. Deploy this server to Render/Railway → get public URL
4. WhatsApp → **Webhooks** → set callback: `https://YOUR-APP/api/whatsapp/webhook` and your verify token
5. Subscribe to `messages`
6. Send a voice note to the test number → get a scaffolded **text + voice** reply
