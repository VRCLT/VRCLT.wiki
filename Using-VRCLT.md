[English](Using-VRCLT) | [한국어](사용법) | [日本語](使い方) | [中文](使用方法)

What VRCLT does, its app modes, the PC window, and how audio flows.

## Features

- Native Windows UI with Dashboard, Settings, and Logs/About tabs
- Tray menu for opening the app, opening settings, toggling translation/subtitles, and quitting
- Outbound translation: your microphone -> selected engine -> translated voice -> target app mic
- Inbound subtitles: target app audio -> selected engine -> translated subtitles
- Four translation engines: Google Gemini Live (default), Alibaba Qwen3.8 LiveTranslate, OpenAI gpt-realtime-translate, and Soniox
- A separate engine for subtitles if you want one, and Soniox voice cloning so translated speech uses your own voice
- VRChat support for OSC chatbox output, avatar OSC controls, SteamVR subtitles, and the wrist menu
- SteamVR dashboard settings panel and auto-start with SteamVR (Startup/Overlay Apps registration)
- VRC Text Only mode for sending translated chatbox text while passing your original voice through
- Discord mode with Discord process audio capture and VRChat-only features disabled
- Custom mode for capturing any other app, picked from the processes that are playing audio right now
- Low-latency raw mic passthrough with separate Gemini resampling for translation
- GitHub Releases update notification and safe config reset that keeps your API key, saved language lists, UI language, close action, and selected audio devices
- Downloadable from [VRCLT Releases](https://github.com/VRCLT/VRCLT/releases) as a single Windows exe or as a folder (zip) that starts faster
- User settings stored in `%LOCALAPPDATA%\vrclt\config.yaml`

## App Modes

| Mode | Use for | Behavior |
| --- | --- | --- |
| `vrchat` | VRChat | Captures `VRChat.exe`, enables OSC chatbox, avatar OSC control, SteamVR subtitles, and wrist UI |
| `discord` | Discord | Captures the root `Discord.exe` process tree, disables VRChat OSC/SteamVR features, keeps the native PC UI and desktop subtitles active |
| `custom` | Any other app | Captures the process you pick in Settings, keeps SteamVR subtitles and the wrist menu, disables the VRChat OSC features |

Choose a mode in Settings or pass it for one launch:

```powershell
.\vrclt.exe run --app vrchat
.\vrclt.exe run --app discord
.\vrclt.exe run --app custom
```

For VRChat text-only behavior, enable **Text only** in the Dashboard or
Settings. Your original microphone passes through to VRChat while the selected engine sends
translated text to the OSC chatbox without translated voice output.

For Discord Canary or PTB, change the Discord process name in Settings or in
`app.profiles.discord.process`.

To caption any other app - a browser, a media player, another game - switch to
**Custom** mode and set **Custom capture process** in Settings. Opening that
dropdown lists the processes that hold a Windows audio session, with the ones
playing sound right now marked and sorted first, so you never have to guess an
exe name. The same picker backs **Capture process**, which is whatever is being
captured at this moment.

## Native UI

Dashboard:

- **Simple / Full** view switch (top right). New installs start in Simple: the setup check (one line once everything is ready), the app choice (VRChat/Discord/custom) with VRChat's **Text only** switch, translation/subtitle toggles, their languages, your microphone with **Find my mic**, a mic level bar, the PC subtitle size and position, the UI language, and live subtitles. Full adds devices, the engine button, the **Translation engine** and **Subtitle engine** pickers, language-list editing, spoken languages, volume, and the window close action. Microphone lists never offer `CABLE Output`, which would only feed the translated voice back. Configurations saved before v1.0.0 keep the full view.
- **Setup check** panel with **Auto setup**, **Find my mic**, and **Install VB-Cable**; it folds to one line when everything is ready
- A compact status header shows the selected engine with a shortcut to its settings.
- Main translation, subtitle, language, and audio controls stay together. Language-list editing and less-used display/app controls open in expandable sections.
- Runtime status and connection state
- VRChat/Discord/Custom mode toggle and VRChat text-only toggle
- Translation ON/OFF
- Subtitles ON/OFF
- Global PC hotkeys for translation/subtitle toggles
- Output language and subtitle language, with searchable add controls for 70+
  Gemini Live Translation languages
- Microphone input and translated voice output device selectors, with an
  output test-tone button; Refresh devices restarts the runtime and picks up
  hot-plugged devices
- Translated-voice volume slider and a live mic level meter with the
  detection-threshold marker
- My/Their spoken language pickers: required for Qwen 3.5, optional recognition hints for Soniox; Gemini, OpenAI, and Qwen 3.8 auto-detect
- PC subtitle position, box size, and font size controls
- Live subtitle preview

Settings:

- Category navigation and search; only the selected engine's provider-specific settings are shown
- Translation engine and subtitle engine (Gemini / Qwen / OpenAI / Soniox), API keys, models,
  the Qwen endpoint/workspace, and Soniox voice cloning
- App mode and target processes
- Microphone, translated voice output, monitor output, and inbound audio device
- Default target languages and saved language lists
- Global PC hotkey settings
- Audio thresholds and VAD settings
- Reset defaults button that keeps the API key, output language list, subtitle language list, UI language, window close action, and selected audio devices
- OSC, chatbox, SteamVR overlay, and wrist UI options
- UI language and UI mode

Logs/About:

- Current config path
- Current log file path
- Recent log tail
- Log bursts update the view once per poll; catch-up reads are limited to 256 KiB, history to 2,000 lines, and incomplete lines to 64 KiB

Reconnect delays wait for the stop event directly, avoiding periodic polling and
responding immediately when the runtime stops.

Closing the window hides it to the tray. Use the tray `Quit` action to stop the
runtime and exit.

## Audio Routing

Outbound translation:

```text
microphone -> selected engine -> translated voice -> CABLE Input
                                     target app mic <- CABLE Output
```

Inbound subtitles:

```text
target app process audio -> ProcTap -> selected engine -> subtitles
```

When translation is OFF, the microphone bypasses Gemini and is sent directly to
`CABLE Input`. In VRChat **Text only**, the original microphone is always passed
through; the translation toggle controls Gemini text translation and chatbox
output.

Raw passthrough uses the captured 48 kHz microphone stream directly, while the
Gemini translation stream is resampled separately. This keeps passthrough from
waiting on the translation session and avoids unnecessary quality loss.
