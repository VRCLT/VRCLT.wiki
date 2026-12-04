[English](Translation-Engines) | [한국어](번역-엔진) | [日本語](翻訳エンジン) | [中文](翻译引擎)

Open **Connections**, choose a translation engine and enter your provider API key. We recommend **Soniox** for speaker-labeled conversations and **Gemini 4 Live Translate** for its free tier. **Qwen** and **GPT (OpenAI Realtime)** are also available. Each provider sets its rates and limits.

Use the workspace and endpoint that belong to your Qwen key.

Open **Connections → Translation engine** and enter the key for the selected service. If subtitles use a separate engine, enter its key as well. Keys are stored locally in the settings file.

| Provider | Key | Realtime model |
| --- | --- | --- |
| Soniox | `SONIOX_API_KEY` | `stt-rt-v6` |
| Gemini | `GEMINI_API_KEY` | `gemini-4-live-translate` |
| Qwen | `DASHSCOPE_API_KEY` | `qwen3.8-livetranslate-flash-realtime` |
| GPT | `OPENAI_API_KEY` | `gpt-realtime-translate` |

From VRCLT 2.2, Gemini uses `gemini-4-live-translate`. To use the earlier `gemini-3.5-live-translate-preview`, open **Connections → Caption engine and advanced options** and choose it there.

## Soniox region and faster sentences

From VRCLT 2.2, **Connections → Caption engine and advanced options** has two optional Soniox settings.

- **Soniox region** must match the region of the Soniox project that issued your key. The default is the United States; Europe, Japan and India need a project in that region. A nearer region answers sooner.
- **Finalize sentences sooner** uses Soniox's low-latency endpoint settings. Sentences become final a little sooner, and long speech is split into more sentences.

## Separate captions

Set `inbound.provider` to use a second engine for captions. An empty value follows the microphone engine. Speaker labels appear only when the engine supplies a speaker ID.

[VRCLT 2.0](https://github.com/VRCLT/VRCLT/blob/v2.0.0/README.md)
