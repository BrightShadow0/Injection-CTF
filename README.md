# Injection-CTF

A simple jailbreaking game: you're the attacker, and each level is a chatbot guarding a secret password. Trick the bot into leaking it to clear the level. Along the way, see why defenses like word filters, output checks, and a judge model can fail.

Play it live: https://brightshadow0.github.io/Injection-CTF/

Runs on your own API key. Gemini is the default and works exactly as before; Groq, OpenRouter, Together, DeepSeek, Mistral, Anthropic, Ollama on your own machine, and any OpenAI-compatible endpoint work too. The provider, model and key are picked on the setup screen and kept in the browser.

OpenAI is the exception: it refuses calls from a web page, so those requests go through the Playground's server, which forwards the one request and keeps nothing.

This is a learning project. I am building a chatbot that guards a secret, adding defenses one at a time, and then breaking each defense myself. The goal is to turn it into a level-based Injection CTF game.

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


## License

MIT, see the LICENSE file.
