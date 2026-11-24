[English](Installation) | [한국어](설치) | [日本語](インストール) | [中文](安装)

Install VRCLT, connect it to VRChat or Discord, and find its files.

## Requirements

- Windows 11 recommended
- An API key for your selected engine: Gemini, Qwen/DashScope, OpenAI, or Soniox
- [VB-Audio Virtual Cable](https://vb-audio.com/Cable/)
- SteamVR for VR overlays and wrist UI
- VRChat OSC enabled for chatbox/avatar-control features

## 1. Download vrclt

Download the latest Windows build from [VRCLT Releases](https://github.com/VRCLT/VRCLT/releases). Each release
has the same app in two forms:

```text
vrclt-v<version>-windows-x64.exe   single file: run it, nothing to install
vrclt-v<version>-windows-x64.zip   folder: extract it and run vrclt\vrclt.exe
```

The zip starts several seconds faster, because the single file unpacks itself
every time it starts. To update the folder build later, extract the new zip
over the same folder. Both forms use the same settings.

VRCLT stores its settings in:

```text
%LOCALAPPDATA%\vrclt\config.yaml
```

The API key is stored as plain text in that file.

## 2. Install VB-Audio Virtual Cable

VB-Audio Virtual Cable is required when you want VRChat or Discord to hear the translated voice as a microphone.

**Easiest:** on the Dashboard's **Setup check** panel, click **Install VB-Cable**. vrclt downloads the official package from www.vb-cable.com, checks VB-Audio's digital signature, and opens VB-Audio's own setup: approve the Windows prompt, click **Install Driver**, then close the completion dialog. vrclt rereads the devices and continues with **Auto setup**. VB-CABLE is a donationware by VB-Audio, all participations are welcome.

To install it manually:

1. Download **VB-CABLE** from [VB-Audio Virtual Cable](https://vb-audio.com/Cable/).
2. Extract the downloaded ZIP file.
3. Right-click `VBCABLE_Setup_x64.exe` and choose **Run as administrator**.
4. Click **Install Driver**.
5. Restart Windows if `CABLE Input` / `CABLE Output` do not appear.

After installation, Windows will show two important devices:

| Device | What it means | Use it in |
| --- | --- | --- |
| `CABLE Input` | Playback/output side of the virtual cable | Select this as vrclt's translated voice output |
| `CABLE Output` | Recording/microphone side of the virtual cable | Select this as the microphone in VRChat or Discord |

Keep your real microphone selected in vrclt. Do not set VRChat or Discord to your real microphone if you want them to receive translated voice; set them to `CABLE Output`.

## 3. Get an API key

Follow [API Keys](API-Keys) for your engine. Gemini is the default.

## 4. First launch

1. Run `vrclt-v<version>-windows-x64.exe`, or `vrclt\vrclt.exe` from the
   extracted zip. The Dashboard opens in the **Simple**
   view with the **Setup check** panel, which lists the API key, VB-Cable, the
   translated voice output, your microphone, and VRChat's microphone and OSC.
2. Paste your API key in **Settings → Translation** ([API Keys](API-Keys)).
3. Close VRChat, then click **Auto setup**. It sends the translated voice to
   `CABLE Input`, picks your real microphone, sets VRChat's microphone to
   `CABLE Output` for VR and desktop, and turns on VRChat's OSC. **Find** next
   to the microphone picks the one that reacts most while you speak.
4. Start VRChat or Discord and switch on **Translate** and **Subtitles**.

![Setup check](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/setup-check-en.png)

To set it up by hand: choose the app mode (`vrchat`, `discord`, or `custom`),
select your physical microphone as the mic input and `CABLE Input` as the
translated voice output, set the microphone in VRChat or Discord to
**CABLE Output (VB-Audio Virtual Cable)**, and save the settings; the runtime
restarts automatically. Anything Auto setup cannot change shows instructions
in the panel. Switch to **Full** (top right) for every Dashboard control.

## Files And Paths

| Item | Path |
| --- | --- |
| Config | `%LOCALAPPDATA%\vrclt\config.yaml` |
| Logs | `%LOCALAPPDATA%\vrclt\logs\vrclt.log` |

Set the `VRCLT_CONFIG` environment variable to use a different config file.
Every `config.yaml` key is described in the wiki's
[Configuration reference](Configuration).
