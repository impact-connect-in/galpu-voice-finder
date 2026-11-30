<p align="center">
  <img src="https://raw.githubusercontent.com/impact-connect-in/.github/main/assets/galpu-banner.png" alt="Galpu. Ask by voice. Hear grants and fellowships." width="100%">
</p>

<p align="center">
  <img alt="Prototype" src="https://img.shields.io/badge/status-prototype-0E6B45?style=for-the-badge">
  <img alt="Python" src="https://img.shields.io/badge/python-FastAPI-0E6B45?style=for-the-badge">
  <img alt="Local speech" src="https://img.shields.io/badge/speech-runs%20locally-0E6B45?style=for-the-badge">
  <img alt="Free" src="https://img.shields.io/badge/price-free-0E6B45?style=for-the-badge">
</p>

A nonprofit worker taps one microphone, asks in their own language, and hears the best matching opportunities read back.

> *"I run a small education nonprofit in Odisha. What can I apply for this month?"*

Built for the Scaler x Wispr Flow "Build for Bharat" hackathon, Round 2. It is a self-contained prototype with no keys, no sign-up and no cost.

## 🎯 What you get

| | Feature | How it works |
|:-:|:--|:--|
| 🎙️ | Speak in your language | Hindi, Odia, Telugu, Tamil, Malayalam, Kannada, Urdu or English |
| 🔒 | Private | Speech is turned into text on your own machine |
| 🧠 | Clear matching | A plain keyword scorer: sector, state and type of opportunity |
| 🔊 | Spoken answer | Reads the top 3 matches back in your language |
| 🪪 | Cards | Official link, who can apply and the deadline |
| ✋ | Honest | If nothing matches, it says so. It never invents an answer |

## 🚀 Run it

| Step | Do this |
|:-:|:--|
| 1️⃣ | Install Docker |
| 2️⃣ | Run `docker compose up --build` |
| 3️⃣ | Open http://localhost:8000 on a phone or computer |

No `.env` file is needed. To change the speech model size, copy `.env.example` to `.env` and set `WHISPER_MODEL` (`small` is the default, `tiny` is faster on weak hardware).

## 🗂️ How it is built

| Path | What it is |
|:--|:--|
| `app/main.py` | FastAPI app: `/ask` (voice), `/ask-text` (typed), the page |
| `app/matcher.py` | Keyword scoring over the sample list |
| `app/data/opportunities.json` | 15 real sample records, read-only, each with an official link |
| `app/static/` | The single page: mic button, chat, cards |
| `Dockerfile`, `docker-compose.yml` | One image, one service, port 8000 |

## ⚠️ Honest limits

- The small CPU speech model can miss on noisy or strongly accented Hindi.
- Most sample records give no closing date, so the reply says so.
- Where a language voice is missing on the device (Odia on some phones), the reply uses a Hindi voice.
- The sample list is small on purpose. The full list will come from the Impact Connect opportunity database.

## 🤝 Help

Open an [issue](https://github.com/impact-connect-in/galpu-voice-finder/issues/new/choose) with your idea or bug. Small fixes are welcome. Easy English is fine.

Part of [Impact Connect](https://github.com/impact-connect-in). Started by **Santosh**.
