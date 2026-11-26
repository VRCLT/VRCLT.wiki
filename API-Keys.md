[English](API-Keys) | [한국어](API-키-발급) | [日本語](APIキーの取得) | [中文](获取-API-密钥)

Open **Connections → Translation engine** and enter the key for the selected service. If subtitles use a separate engine, enter its key as well. Keys are stored locally in the settings file.

Use the workspace and endpoint that belong to your Qwen key.

## Gemini (Google AI Studio)

1. Open [Google AI Studio → API Keys](https://aistudio.google.com/apikey) and
   sign in with your Google account.
2. Click **Create API key**.

   ![Google AI Studio API Keys page](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-keys.png)

3. Name the key, choose a project, and click **Create key**. Without a project,
   AI Studio offers to create one.

   ![Create a new key](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-create.png)

4. Copy the key. It starts with `AIza`.

## Qwen (Alibaba Cloud Model Studio)

Qwen works where Google services are unavailable, for example in mainland
China. Keys belong to a region: an international (Singapore) key only works
with the `intl` endpoint, and a mainland China key from
[bailian.console.aliyun.com](https://bailian.console.aliyun.com/) only with
`beijing`. The steps below use the international console.

1. Sign in to [Alibaba Cloud Model Studio](https://modelstudio.console.alibabacloud.com/)
   and open **API Key**. The region at the top should read **Singapore**.
2. Click **Create API Key**.

   ![Model Studio API Key page](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/qwen-keys.png)

3. Keep **Default Workspace** and the **All** permission, and click **OK**.
   Copy the key right away: Model Studio shows a new key only once.

   ![Create API Key](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/qwen-create.png)

4. Open the **Default Workspace** menu at the top and copy the **workspace ID**
   (it starts with `ws-`). The `intl` endpoint requires it.

   ![Workspace ID in the workspace menu](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/qwen-workspace.png)

## OpenAI

1. Sign in to the [OpenAI Platform](https://platform.openai.com/api-keys) and
   open **API keys**.
2. Click **Create new secret key**.

   ![OpenAI API keys page](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-keys.png)

3. Optionally name the key, keep the project, and click **Create secret key**.
   Copy the key (it starts with `sk-`); OpenAI shows it only once.

   ![Create new secret key](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-create.png)

## Soniox

1. Sign in to the [Soniox Console](https://console.soniox.com) and open
   **My First Project** or your own project. Its region should be
   **United States**: VRCLT uses the US endpoints
   ([Soniox regions](https://soniox.com/docs/data-residency)).

   ![Soniox Console](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/soniox-dashboard.png)

2. Open **API keys** and click **Create API key**.

   ![Soniox API keys page](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/soniox-keys.png)

3. Name the key, keep **Full access**, click **Create API key**, and copy the
   key.

   ![Create API key](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/soniox-create.png)

4. Check the balance under **Billing** and add funds if needed. See
   [API pricing](https://soniox.com/pricing); trial credit depends on the offer
   shown in your Console.

[VRCLT 2.0](https://github.com/VRCLT/VRCLT/blob/v2.0.0/README.md)
