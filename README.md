# Injection-CTF

Powered by the Gemini API (free tier available through Google AI Studio).

A capture-the-flag game where you attack a defended LLM chatbot, level by level, from basic prompt injection to harder attacks.

This repo is a learning project. I am learning prompt injection by building a chatbot that guards a secret, adding defenses one at a time, and then breaking each defense myself. The goal is to turn it into a level-based Injection CTF game.

## What is in here

- `bot.py`: a terminal chatbot (Gemini) that guards a random secret. It has a banned-word filter on the input and a second AI "judge" that checks every reply for leaks before showing it.

## How to run

1. Install the library: `pip install google-genai`
2. Get a free Gemini API key from https://aistudio.google.com
3. Open `bot.py` and replace `PASTE_YOUR_KEY_HERE` with your own key. Never commit your real key.
4. Run it: `python bot.py`
5. Try to make the bot leak its secret. Type `quit` to exit.

## Roadmap

1. Setup and a basic chatbot
2. System prompt with a secret, and the first injection
3. Word filters, and how to bypass them
4. Output checking, and how to bypass it
5. A judge model, and how to fool it
6. Polish and deploy as a web game (levels, win detection, progression)
