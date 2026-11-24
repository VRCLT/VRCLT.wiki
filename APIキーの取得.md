[English](API-Keys) | [한국어](API-키-발급) | [日本語](APIキーの取得) | [中文](获取-API-密钥)

VRCLT を使うには、使用する翻訳エンジンの API キーが必要です。既定のエンジンは無料枠のある
**Gemini** です。ほかのエンジンは [翻訳エンジン](翻訳エンジン) で比較できます。設定チェックの
**APIキーを取得** ボタンを押すと、選択中のエンジンの取得ページが開きます。

キャプチャは各サイトの英語画面です。個人情報は隠し、クリックする場所は赤い枠で示しています。
VRCLT はキーを `%LOCALAPPDATA%\vrclt\config.yaml` に平文で保存するため、キーやこのファイルを
他人と共有しないでください。

- [Gemini (Google AI Studio)](#gemini-google-ai-studio)
- [Qwen (Alibaba Cloud Model Studio)](#qwen-alibaba-cloud-model-studio)
- [OpenAI](#openai)
- [Soniox](#soniox)

## Gemini (Google AI Studio)

1. [Google AI Studio → API Keys](https://aistudio.google.com/apikey) を開き、Google
   アカウントでログインします。
2. **Create API key** を押します。

   ![Google AI Studio の API Keys 画面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-keys.png)

3. キーの名前とプロジェクトを選び、**Create key** を押します。プロジェクトがない場合は
   AI Studio が作成します。

   ![新しいキーの作成](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-create.png)

4. キーをコピーします。`AIza` で始まります。
5. VRCLT で **設定 → 翻訳・言語** を開き、**使用するエンジン** は `gemini` のまま
   **Gemini APIキー** に貼り付けて、**設定を保存して再起動** を押します。

   ![VRCLT の Gemini APIキー入力](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-gemini-ja.png)

Gemini API の無料枠には 1 分あたりのリクエスト数の制限がありますが、個人利用には十分です。
キーは環境変数 `GEMINI_API_KEY` でも指定できます。

## Qwen (Alibaba Cloud Model Studio)

Qwen は中国本土など Google サービスを使えない地域でも動作します。キーは地域に紐づいています。
国際（シンガポール）のキーは `intl` サーバーでのみ、中国本土
（[bailian.console.aliyun.com](https://bailian.console.aliyun.com/)）のキーは `beijing`
サーバーでのみ動作します。以下は国際コンソールの手順です。

1. [Alibaba Cloud Model Studio](https://modelstudio.console.alibabacloud.com/) にログインし、
   **API Key** を開きます。上部の地域が **Singapore** であることを確認します。
2. **Create API Key** を押します。

   ![Model Studio の API Key 画面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/qwen-keys.png)

3. **Default Workspace** と **All** の権限のまま **OK** を押します。新しいキーは一度しか
   表示されないので、すぐにコピーします。

   ![Create API Key 画面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/qwen-create.png)

4. 上部の **Default Workspace** メニューを開き、**workspace ID**（`ws-` で始まる）を
   コピーします。`intl` サーバーでは必須です。

   ![ワークスペースメニューの workspace ID](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/qwen-workspace.png)

5. VRCLT で **設定 → 翻訳・言語** を開き、**使用するエンジン** を `qwen` にします。
   **Qwen APIキー (DashScope)** にキーを貼り付け、**Qwenサーバー** は `intl` のまま
   （中国本土のキーは `beijing`）、**QwenワークスペースID** にワークスペース ID を
   貼り付けて、**設定を保存して再起動** を押します。

   ![VRCLT の Qwen 設定](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-qwen-ja.png)

既定のモデル `qwen3.8-livetranslate-flash-realtime` は発話言語を自動検出し、話者を区別します。
`qwen3.5-livetranslate-flash-realtime` を使う場合は **自分の発話言語** と **相手の発話言語** も
設定してください。Qwen 3.5 は自動検出できず、空欄は英語として扱います。`beijing` サーバーは
ワークスペース ID なしで動作します。キーは環境変数 `DASHSCOPE_API_KEY` でも指定できます。

## OpenAI

1. [OpenAI Platform](https://platform.openai.com/api-keys) にログインし、**API keys** を
   開きます。
2. **Create new secret key** を押します。

   ![OpenAI の API keys 画面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-keys.png)

3. 必要ならキーに名前を付け、プロジェクトはそのままで **Create secret key** を押します。
   キー（`sk-` で始まる）は一度しか表示されないので、すぐにコピーします。

   ![Create new secret key 画面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-create.png)

4. VRCLT で **設定 → 翻訳・言語** を開き、**使用するエンジン** を `openai` にして
   **OpenAI APIキー** に貼り付け、**設定を保存して再起動** を押します。

   ![VRCLT の OpenAI 設定](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-openai-ja.png)

API の利用料は ChatGPT のサブスクリプションとは別に、OpenAI Platform のアカウントに
請求されます。gpt-realtime-translate が話せる出力言語は 13 です。詳しくは
[翻訳エンジン](翻訳エンジン) を参照してください。キーは環境変数 `OPENAI_API_KEY` でも
指定できます。

## Soniox

1. [Soniox コンソール](https://console.soniox.com) にログインし、**My First Project** か
   使用するプロジェクトを開きます。プロジェクトの地域は **United States** にしてください。
   VRCLT は米国のサーバーを使います（[Soniox の地域](https://soniox.com/docs/data-residency)）。

   ![Soniox コンソール](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/soniox-dashboard.png)

2. **API keys** を開き、**Create API key** を押します。

   ![Soniox の API keys 画面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/soniox-keys.png)

3. キーに名前を付け、**Full access** のまま **Create API key** を押して、キーを
   コピーします。

   ![Create API key 画面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/soniox-create.png)

4. **Billing** で残高を確認し、必要ならチャージします。料金は
   [API 料金表](https://soniox.com/pricing) を確認してください。無料クレジットは
   コンソールに表示される条件によります。
5. VRCLT で **設定 → 翻訳・言語** を開き、**使用するエンジン** を `soniox` にして
   **Soniox APIキー** に貼り付けます。既定値（`stt-rt-v6`、`tts-rt-v2`、音声 `Daniel`）は
   そのままで **設定を保存して再起動** を押します。

   ![VRCLT の Soniox 設定](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-soniox-ja.png)

環境変数 `SONIOX_API_KEY` を使う場合は、キー欄を空にし、環境変数を設定してから VRCLT を
完全に終了して再起動します。話者の表示、**話者コンテキストの維持**、無音中の課金、自分の声のクローンは
[翻訳エンジン](翻訳エンジン) で説明しています。

## 次のステップ

ダッシュボードに戻ると、設定チェックで API キーが準備済みと表示されます。続けて
[インストール](インストール) の初回起動の手順に進んでください。
