[English](VRChat-and-VR) | [한국어](VRChat과-VR) | [日本語](VRChat-と-VR) | [中文](VRChat-与-VR)

VRCLT in VRChat and SteamVR.

<p align="center">
<img src="https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/vr-subtitles-en.png" width="620" alt="Subtitles in SteamVR"><br><br>
<img src="https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/vr-wrist-en.png" width="300" alt="Wrist menu">&nbsp;&nbsp;
<img src="https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/vr-dashboard-en.png" width="300" alt="SteamVR Dashboard page">
</p>

Subtitles float in front of you, the wrist menu switches translation, subtitles, and languages, and the SteamVR Dashboard page holds languages, audio devices, and panel layout.

## VRChat Features

VRChat mode can use:

- OSC chatbox output for translated text
- Avatar OSC parameters such as `VRCLT_Enabled` and `VRCLT_Lang`
- SteamVR subtitle overlay for inbound subtitles
- A compact SteamVR wrist menu with **Live** and **Settings** pages. **Live** contains translation, subtitles, output/subtitle languages, connection status, separate **Voice / Text** buttons, and runtime restart. **Settings** groups UI language, subtitle size, panel movement/reset, and Soniox speaker-context retention. Gaze/grip interactions remain available
- The wrist menu defaults to **14 cm** wide with a shorter panel shape. Existing saved widths are preserved; adjust the wrist width in Settings to resize it. Widths below 16 cm now apply correctly
- SteamVR Dashboard with **Live**, **Audio**, and **Layout & app** pages (open the SteamVR menu and pick the vrclt icon). **Live** groups translation, subtitles, languages, and connection/error status; **Audio** contains microphone/voice-output selection and translated-voice volume; **Layout & app** groups panel positioning and app controls. Device changes apply shortly after the last click with a runtime restart
- The SteamVR Dashboard offers spoken-language controls for Qwen 3.5 and optional recognition hints for Soniox; the wrist menu selects translation output and subtitle languages. With Soniox selected, both VR panels show **Keep speaker context** and the effective silence timeout; the switch shares the saved setting with the PC UI. Speaker diarization stays enabled when the switch is off
- Auto-start with SteamVR: the release exe registers itself in SteamVR Settings > Startup/Overlay Apps; toggle auto-launch there or in vrclt Settings
- After updating to a new release, run the new exe once so auto-start points at the new file (the registration itself survives updates; only the recorded exe path needs that first run to refresh)
- Visible VR subtitle edit laser/cursor with corner resize handles

With `ui.mode: auto`, SteamVR features activate when SteamVR is running. Use
`ui.mode: vr` to force VR overlays or `ui.mode: desktop` to keep them disabled.
