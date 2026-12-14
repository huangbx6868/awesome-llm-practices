# awesome-llm-practices

**Practical LLM experience from projects that actually shipped.**

This repo collects hands-on lessons from using large language models in real
projects. It covers what worked, what didn't, and why. It isn't a list of
theoretical tips or hype. Every entry comes from day-to-day work with real
tools, both cloud LLMs and models running locally.

## Guides

| Guide | Model(s) | What it covers |
|---|---|---|
| [F5-TTS Voice Cloning Guide](f5-tts-voice-cloning-guide.md) | F5-TTS | Local text-to-speech and zero-shot voice cloning on Apple Silicon: install, scripts, subtitle-timed dubbing, resident server, pitfalls |
| [Offline Translation with Ollama](ollama-seed-x-qwen-translation-guide.md) | Seed-X-Instruct-7B, Qwen 3.5 (via Ollama) | Fully offline, portable translation setup on Mac: ZH→EN with Seed-X, EN→ZH with Qwen, batch translation, HTTP API |
| [Whisper Speech-to-Text Guide](whisper-large-v3-turbo-transcription-guide.md) | whisper-large-v3-turbo | Local audio/video transcription and subtitles (txt / srt / vtt) on Apple GPU, ~14× real-time, tips for Chinese homophone errors |

> The guides are currently written in Chinese.

## Principles

1. **Proven, not guessed.** Everything here has been used on real work.
2. **Context matters.** Each guide records the environment and versions it was tested on.
3. **Pitfalls included.** Known issues and workarounds are part of every guide.

## Contributing

Have a technique that consistently works for you? Issues and PRs are welcome.
