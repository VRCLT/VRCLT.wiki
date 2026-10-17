[English](Translation-Engines) | [한국어](번역-엔진) | [日本語](翻訳エンジン) | [中文](翻译引擎)

Choose the engine under **Settings → Translation → Engine**. Keys: [API Keys](API-Keys).

vrclt supports four realtime translation engines, selected by the **Translation
engine** setting (`provider` in `config.yaml`). The choice applies to both
directions: your voice and the inbound subtitles.

| | Gemini Live (default) | Qwen3.8 LiveTranslate | gpt-realtime-translate | Soniox |
| --- | --- | --- | --- | --- |
| Provider / key | Google AI Studio (`GEMINI_API_KEY`) | Alibaba Cloud Model Studio / DashScope (`DASHSCOPE_API_KEY`) | OpenAI (`OPENAI_API_KEY`) | Soniox (`SONIOX_API_KEY`) |
| Required setup | API key only | Engine to `qwen`, API key + endpoint (workspace ID on `intl`); Qwen 3.5 also needs **My/Their spoken language** | Engine to `openai`, API key only | Engine to `soniox`, API key |
| Works in mainland China | No | Yes (`beijing` endpoint) | No | Not verified |
| Spoken-language detection | Automatic | Automatic (Qwen 3.5: **manual** — set "My/Their spoken language") | Automatic (the spoken-language settings are ignored) | Automatic; optional spoken-language hints |
| Languages | 70+ BCP-47 targets, incl. `zh-Hans`/`zh-Hant` | 29 with voice + 31 more text-only; plain `zh` only (no Simplified/Traditional split); Cantonese (`yue`) is text-only | 70+ inputs, but only **13 targets** (`en es pt fr ja ru zh de ko hi id vi it`); plain `zh` only; one target per session | 60 in vrclt; plain `zh` only; no Cantonese (`yue`) |
| Translated voice | Replicates the speaker's voice | Replicates the speaker via server-side voice cloning (`qwen.voice_clone`, default `once`); or a fixed voice with cloning off | Adapts to the speaker automatically; no voice option | Separate TTS; stock/custom voice, default `Daniel`; no automatic cloning |
| Barge-in (voice interrupts) | Yes | No — overlapping speech can queue audio | No — overlapping speech can queue audio | No — overlapping speech can queue audio |

Qwen notes:

- `qwen.model` defaults to `qwen3.8-livetranslate-flash-realtime`. It detects
  the spoken language automatically and labels subtitles by speaker, like
  Soniox. Saved configs keep the model they already have; change **Qwen
  model** to switch.
- `qwen3.5-livetranslate-flash-realtime` still works, but **requires the
  spoken language**: set it in Settings, on the Dashboard tab, or on the
  SteamVR Dashboard's **Live** page. Empty is treated as English. Qwen 3.5
  has no speaker labels.
- `zh-Hans`/`zh-Hant` targets are both sent to Qwen as `zh`.
- If the chosen target has no Qwen voice support, vrclt automatically runs the
  session text-only (chatbox/subtitles keep working).
- Endpoints: `intl` (Singapore) or `beijing`. `intl` **requires** the Model
  Studio workspace ID; `beijing` works without one (see [API Keys](API-Keys#qwen-alibaba-cloud-model-studio)).
- Voice cloning: `qwen.voice_clone: once` (default) clones the speaker's voice
  at session start — right for your own microphone and keeps audio latency
  low. `always` re-clones per response (multi-speaker audio, but synthesis
  starts noticeably later); `off` uses the model's default voice or a
  pre-cloned voice ID set in `qwen.voice` (`qwen-translate-vc-...`).

## Soniox notes

Soniox streams speech recognition and translation for both directions. When
translated voice is enabled, it also uses Soniox TTS. `voice` accepts a stock
voice name or an existing custom/cloned voice ID; it does not automatically
clone your microphone voice. Text-only pipelines do not open a TTS session.
**My/Their spoken language** can stay on Auto or provide an optional language
hint.

Speaker diarization is enabled: source text and translations stay associated
with each speaker, and subtitles display speaker numbers. These are session-local
labels, not VRChat account identities; a reconnect starts a new recognition
session. Only committed tokens are published so provisional speaker assignments
do not repeatedly rewrite chatbox text or speech. The selected TTS voice applies
to all speakers. See [Soniox speaker diarization](https://soniox.com/docs/stt/concepts/speaker-diarization)
and [available voices](https://soniox.com/docs/tts/concepts/voices).

**Keep speaker context** is on by default (`soniox.keep_speaker_context:
true`). It keeps the recognition session through short pauses and disconnects
after **60 seconds of silence** (`soniox.speaker_context_idle_sec: 60.0`).
Adjust this timeout in Settings (5–600 seconds). A longer timeout avoids more
reconnections but keeps a billable connection open longer. When Soniox is
selected, the Dashboard shows the checkbox and effective silence timeout;
the checkbox uses the same saved value as Settings. Existing saved choices
are preserved. Speaker diarization remains enabled with either choice.
Soniox bills the full connected stream, including silence and keepalive
periods, even in text-only mode.
See [Soniox keepalive billing](https://soniox.com/docs/stt/rt/connection-keepalive).
With this setting off, the connection instead uses
`audio.mic_idle_disconnect_sec` (15 seconds by default). Stopping/disabling the pipeline or
ending the captured process also closes its connection. Reconnecting starts a
new speaker context. Keeping a session open does not guarantee that one person
always receives the same speaker number; different IDs returned by Soniox are
kept separate.

This integration has local mock-server coverage; paid live Soniox calls have
not been verified.
