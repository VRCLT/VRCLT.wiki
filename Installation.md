[English](Installation) | [한국어](설치) | [日本語](インストール) | [中文](安装)

1. Close the previous version and run the Windows x64 EXE. The ZIP contains the same executable at `vrclt/vrclt.exe`. Both read your existing settings and keys from `%LOCALAPPDATA%\vrclt\config.yaml`.
2. Open **Connections**, choose a translation engine and enter your provider API key. We recommend **Soniox** for speaker-labeled conversations and **Gemini 3.5 Live Translate** for its free tier. **Qwen** and **GPT (OpenAI Realtime)** are also available. Each provider sets its rates and limits.
3. Select your microphone, the app to caption and the target languages. The **Setup checklist** shows the detected devices and opens **Auto setup**. Select **Start** to translate.

Text mode sends microphone translations to the VRChat chatbox through OSC. Incoming captions and text mode work without VB-CABLE. For translated voice, select CABLE Input as the output and CABLE Output in the receiving app. The console can also play your translated voice through your headphones and adjust its volume.

[Windows runtime (Microsoft Visual C++ x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe)

[VRCLT 2.0](https://github.com/VRCLT/VRCLT/blob/v2.0.0/README.md)
