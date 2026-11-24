[English](Troubleshooting) | [한국어](문제-해결) | [日本語](トラブルシューティング) | [中文](故障排查)

Logs are in `%LOCALAPPDATA%\vrclt\logs\vrclt.log`; the **Logs/About** tab shows the latest lines.

- PC sound stopped after installing VB-Cable: Windows made `CABLE Input` the default playback device. Set your speakers or headphones as the default again (**Setup check → Open sound settings**).
- Auto setup did not change VRChat's microphone or OSC: close VRChat first. VRChat overwrites its settings when it exits, so vrclt only writes them while VRChat is closed.
- No translated voice in the target app: confirm `outbound.tts_device` is `CABLE Input` and the target app microphone is `CABLE Output`.
- No inbound subtitles: confirm the target process name matches the running app, for example `VRChat.exe` or `Discord.exe`.
- Runtime says API key is required: enter the selected engine's key in Settings or set `GEMINI_API_KEY`, `DASHSCOPE_API_KEY`, `OPENAI_API_KEY`, or `SONIOX_API_KEY`.
- Qwen key rejected or connection fails immediately: check that `qwen.endpoint` matches the key's region — `beijing` keys and `intl` keys are not interchangeable — and that the workspace ID is set when using `intl`.
- Qwen error `Voice '...' is not supported`: the literal voice `default` only works while voice cloning is enabled. Keep `qwen.voice_clone` on, or leave **Qwen voice ID** empty for the model's default voice.
- Qwen 3.5 translates from the wrong language: set **My spoken language** / **Others' spoken language** (Settings, Dashboard, or the SteamVR panel). Qwen 3.5 cannot auto-detect; empty is treated as English. Qwen 3.8 (the default model) detects it automatically.
- VR overlays do not appear: confirm SteamVR is running and `overlay.enabled` / `wrist_ui.enabled` are enabled.
- Passthrough or subtitles feel late: start from the defaults, then lower `audio.turn_end_silence_sec`, `audio.inbound_turn_end_silence_sec`, or `audio.subtitle_finalize_silence_sec` carefully if your connection is stable.
- The app takes several seconds to open: the single `.exe` unpacks itself on every start. Use the `.zip` build from the same release instead ([Installation](Installation)).
- Need a clean config: use **Reset defaults** in Settings. It resets current settings while preserving the API key, output language list, subtitle language list, UI language, window close action, and selected audio devices. After an app update, vrclt also asks once whether to do this reset.

## Soniox

**First check:** enable **Subtitles** while someone speaks in the captured app.
Look for translated subtitles and speaker numbers/colors in the Dashboard's
live preview; take turns with multiple speakers to check separation. Enable
**Translation** and speak a short sentence to check your outgoing translation.

- Authentication error (`401`): check that Soniox is selected and the key is valid for a US project.
- Balance/budget error (`402`): check the Console balance and project/organization
  monthly limits. See the [error reference](https://soniox.com/docs/api-reference/errors).
- No subtitles or audio: check the captured app/process, translation/subtitle
  switches, microphone, and output device, then inspect **Logs/About**. If text
  works but translated voice does not, also check **Text only** and voice output.
- `Soniox cannot use the selected cloned voice`: the voice in **Soniox voice** was deleted,
  belongs to another project, or failed processing. Open **Clone voice…**, pick or create a
  voice, press **Use this voice**, and save. To use a stock voice instead, type its name,
  for example `Daniel`.
- A new cloned voice shows **failed**: the clip was longer than 2 minutes or is not a
  readable audio file. Delete it and create another from a shorter or re-encoded clip.
  The steps are in [Translation Engines](Translation-Engines).
