[English](API-Keys) | [한국어](API-키-발급) | [日本語](APIキーの取得) | [中文](获取-API-密钥)

**接続設定 → 翻訳エンジン**で利用するサービスの API キーを入力します。字幕に別のエンジンを使う場合はそのキーも必要です。キーは PC の設定ファイルに保存されます。

Qwen はキーを発行したリージョンとワークスペースに合わせてください。

## Gemini (Google AI Studio)

1. [Google AI Studio → API Keys](https://aistudio.google.com/apikey) を開き、Google
   アカウントでログインします。
2. **Create API key** を押します。

   ![Google AI Studio の API Keys 画面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-keys.png)

3. キーの名前とプロジェクトを選び、**Create key** を押します。プロジェクトがない場合は
   AI Studio が作成します。

   ![新しいキーの作成](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-create.png)

4. キーをコピーします。`AIza` で始まります。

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

## OpenAI

1. [OpenAI Platform](https://platform.openai.com/api-keys) にログインし、**API keys** を
   開きます。
2. **Create new secret key** を押します。

   ![OpenAI の API keys 画面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-keys.png)

3. 必要ならキーに名前を付け、プロジェクトはそのままで **Create secret key** を押します。
   キー（`sk-` で始まる）は一度しか表示されないので、すぐにコピーします。

   ![Create new secret key 画面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-create.png)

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

[VRCLT 2.0](https://github.com/VRCLT/VRCLT/blob/v2.0.0/README.ja.md)
