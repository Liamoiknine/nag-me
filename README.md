# Nag Me

Nag Me phones you during your work day to keep you on task.

It doesn't call on a timer. It calls in the morning to ask what you're getting done, calls again when something you said you'd finish is due, and does a quick review before you stop for the day. If it's running on your Mac, it also notices when you've been on YouTube or Twitter for a while. It sends a notification first, then calls if you don't get back to work.

The calls are real phone calls with an AI voice you can talk to normally. There's a small dashboard for your settings, today's commitments and a weekly scorecard. You can also text the number something like "deck, 45 min" to start a focus session.

Built with FastAPI, Twilio and the OpenAI Realtime API.

## Setup

You'll need Python 3.12+, [uv](https://docs.astral.sh/uv/), [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) (`brew install cloudflared`), a Twilio account with a phone number, and an OpenAI API key.

```bash
git clone https://github.com/Liamoiknine/nag-me
cd nag-me
uv sync
cp .env.example .env
```

Fill in `.env` with your Twilio account SID, auth token and phone number, your OpenAI key, and a password for the dashboard. Then run:

```bash
uv run python -m nagme
```

Open http://localhost:8000, add your phone number and work hours, and turn calls on. Add `--menubar` for a macOS menu bar icon.

On a Twilio trial account, Nag Me can only call your verified number, and you'll have to press a key when you pick up before the call connects.

## Tests

```bash
uv run pytest
```
