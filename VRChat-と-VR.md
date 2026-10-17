[English](VRChat-and-VR) | [한국어](VRChat과-VR) | [日本語](VRChat-と-VR) | [中文](VRChat-与-VR)

VRChat と SteamVR での VRCLT の使い方です。

<p align="center">
<img src="https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/vr-subtitles-ja.png" width="620" alt="SteamVR の字幕"><br><br>
<img src="https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/vr-wrist-ja.png" width="300" alt="手首メニュー">&nbsp;&nbsp;
<img src="https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/vr-dashboard-ja.png" width="300" alt="SteamVR ダッシュボードのページ">
</p>

字幕は目の前に浮かび、手首メニューで翻訳・字幕・言語を切り替え、SteamVR ダッシュボードのページで言語、オーディオデバイス、パネル配置を扱います。

## VRChat 機能

VRChat モードでは次の機能を使えます。

- 翻訳テキストの OSC チャットボックス出力
- `VRCLT_Enabled`、`VRCLT_Lang` などのアバター OSC パラメーター
- 受信側字幕用の SteamVR 字幕オーバーレイ
- 高さを抑えたコンパクトな SteamVR 手首メニュー。最初の **会話** ページには翻訳・字幕・出力/字幕言語・接続状態、独立した **音声 / テキスト** 選択ボタン、ランタイム再起動があります。**設定**には UI 言語・字幕サイズ・パネル移動/位置リセット・Soniox の話者コンテキスト維持をまとめています。既存の視線・グリップ操作も引き続き利用できます
- 手首メニューの既定幅は **14 cm** で、パネルの高さも抑えています。保存済みの幅は維持され、アプリ設定の手首メニュー幅から調整できます。16 cm 未満の幅も正しく反映されます
- **会話 / 音声 / 配置・アプリ** に分かれた SteamVR ダッシュボード（SteamVR メニューで vrclt アイコンを選択）。**会話**には翻訳・字幕・言語・接続/エラー状態、**音声**にはマイク・音声出力の選択と翻訳音声の音量、**配置・アプリ**にはパネル位置とアプリの操作があります。デバイス変更は最後のクリックから少し後にランタイム再起動とともに適用されます
- SteamVR ダッシュボードでは Qwen 3.5 の発話言語と Soniox の任意の認識ヒントを設定でき、手首メニューでは翻訳の出力言語と字幕言語を選択できます。Soniox 選択時は両方の VR パネルに **話者コンテキストの維持** と適用中の無音タイムアウトが表示され、PC UI と同じ保存値を使用します。このスイッチを無効にしても話者分離自体は有効です
- SteamVR 自動起動: リリース版 exe は SteamVR 設定 > スタートアップ/オーバーレイアプリに自動登録され、自動起動は SteamVR 設定または vrclt 設定で切り替えます
- 新しいバージョンに更新した後は、新しい exe を一度起動してください。登録自体は維持されますが、自動起動が参照する exe パスは初回起動時に新しいファイルへ更新されます
- VR 字幕編集 laser/cursor 表示と角ハンドルでのサイズ調整

`ui.mode: auto` では、SteamVR 実行中に VR 機能が有効になります。
VR オーバーレイを強制的に有効にするには `ui.mode: vr`、無効に保つには
`ui.mode: desktop` を使います。
