[English](Configuration) | [한국어](설정-레퍼런스) | [日本語](設定リファレンス) | [中文](配置参考)

Each direction can use its own engine, target language and speech filter. Soniox detects the spoken language automatically. Quit VRCLT before editing YAML manually.

`%LOCALAPPDATA%\vrclt\config.yaml`

`VRCLT_CONFIG`

- `provider`
- `inbound.provider`
- `outbound.mic_device`
- `outbound.text_only`
- `outbound.tts_gain`
- `inbound.process`
- `overlay.show_source`
- `steamvr.register`

[Example settings](https://github.com/VRCLT/VRCLT/blob/v2.0.0/config.example.yaml)

| Key | Default | Purpose |
| --- | --- | --- |
| `qwen.api_key` | `""` | DashScope API key. Empty means `DASHSCOPE_API_KEY` can be used. |
| `qwen.endpoint` | `intl` | `intl` (Singapore) or `beijing` (mainland China). Keys are region-bound. |
| `qwen.workspace_id` | `""` | Model Studio workspace ID (`maas.aliyuncs.com` domain). Required for `intl`; `beijing` may leave it empty. |
| `qwen.voice_clone` | `once` | Server-side speaker-voice cloning: `once` (session start, low latency), `always` (per response, slower), or `off`. |
| `qwen.voice` | `""` | With cloning `off`: empty = model default voice, or a pre-cloned voice ID (`qwen-translate-vc-...`). |
| `openai.api_key` | `""` | OpenAI API key. Empty means `OPENAI_API_KEY` can be used. |
| `openai.inbound_transcribe_model` | `""` | Source ASR for inbound subtitles. Empty (the default) shows the translated line only; set `gpt-realtime-whisper` and `overlay.show_source` to see the original too. Both ASR settings are billed per minute on top of the translation. |
| `openai.noise_reduction` | `near_field` | Server-side input noise reduction: `near_field` (headset), `far_field` (room mic), or empty to disable. |
| `soniox.api_key` | `""` | Soniox API key. Empty uses `SONIOX_API_KEY`. |
| `soniox.tts_model` | `tts-rt-v2` | TTS model, used only when translated voice is enabled. |
| `soniox.voice` | `Daniel` | Stock voice name, or the ID of a cloned voice (a UUID). **Clone voice…** in Settings creates one from your own sample; the live stream is not cloned automatically. |
| `soniox.keep_speaker_context` | `true` | Keeps recognition sessions through short pauses, up to `soniox.speaker_context_idle_sec` of silence; the connection remains billable. When off, uses `audio.mic_idle_disconnect_sec`. The Soniox Dashboard shows this switch and the effective timeout. Reconnecting resets speaker context. |
| `soniox.speaker_context_idle_sec` | `60.0` | Silence timeout while speaker context is enabled. Adjustable from 5 to 600 seconds in Settings; nonpositive or nonfinite values fall back to 60 seconds. |
| `outbound.target_language` | `ja` | Default BCP-47 language code for translating your speech. The UI can search the 70+ Gemini Live Translation languages. |
| `outbound.mic_device` | `""` | Microphone device name substring. Empty uses the default input. |
| `outbound.tts_device` | `CABLE Input` | Output device for translated voice and passthrough audio. |
| `outbound.tts_gain` | `1.0` | Translated-voice volume from `0.0` to `2.0` (also applies to the monitor output; raw passthrough stays at unity). |
| `outbound.text_only` | `false` | VRChat text-only mode: raw mic passthrough plus translated chatbox text. |
| `outbound.chatbox` | `true` | Sends translated text to the VRChat OSC chatbox. |
| `outbound.glossary` | `""` | Translation glossary: one `source=target` per line to pin names/terms. |
| `inbound.provider` | `""` | Subtitle engine. Empty uses the translation engine (`provider`); otherwise `gemini`, `qwen`, `openai`, or `soniox`, with that engine's own API key. |
| `inbound.target_language` | `ko` | Default BCP-47 subtitle target language. The UI can search the 70+ Gemini Live Translation languages. |
| `inbound.process` | `VRChat.exe` | Process name captured for inbound subtitles. |
| `inbound.allow_system_audio` | `false` | Per-process capture requires Windows 11 (build 20348+). Where it is unavailable, `true` captures the whole desktop instead of the selected app (other apps and your own translated voice get subtitled); `false` keeps inbound from starting. |
| `inbound.play_audio` | `false` | Plays translated inbound speech to your headphones. |
| `overlay.enabled` | `true` | Enables the SteamVR subtitle overlay. |
| `overlay.width_m` | `0.9` | Subtitle overlay width in meters. |
| `overlay.height_m` | `0.225` | Subtitle overlay height in meters. |
| `overlay.font_size` | `27` | Subtitle font size. |
| `osc.ip` | `127.0.0.1` | VRChat OSC destination IP. |
| `osc.port` | `9000` | VRChat OSC destination port. |
| `control.enabled` | `true` | Enables avatar OSC control input. |
| `control.osc_listen_port` | `9001` | Local OSC port for avatar control parameters. |
| `control.param_enabled` | `VRCLT_Enabled` | Avatar bool parameter for translation on/off. |
| `control.param_lang` | `VRCLT_Lang` | Avatar int parameter for language index. |
| `ui.lang` | `""` | UI display language. Empty means auto; valid values are `en`, `ko`, `ja`, `zh`. |
| `ui.close_action` | `tray` | Window close button behavior: `tray` or `exit`. |
| `wrist_ui.enabled` | `true` | Enables the SteamVR wrist menu. |
| `wrist_ui.hand` | `left` | Wrist that wears the menu: `left` or `right`. |

[Previous documentation (1.1)](https://github.com/VRCLT/VRCLT/wiki/Configuration/8eaebb7920d518a11da3c2f7fa0566c32e6675ae)

[VRCLT 2.0](https://github.com/VRCLT/VRCLT/blob/v2.0.0/README.md)
