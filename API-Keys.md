[English](API-Keys) | [한국어](API-키-발급) | [日本語](APIキーの取得) | [中文](获取-API-密钥)

VRCLT needs an API key from the translation engine you use. **Gemini** is the
default and has a free tier; [Translation Engines](Translation-Engines) compares the others. The
Setup check's **Get API key** button opens the right page for the selected engine.

The screenshots show each provider's console in English. Personal details are
hidden, and red boxes mark what to click. VRCLT stores keys as plain text in
`%LOCALAPPDATA%\vrclt\config.yaml`: never share a key or that file.

- [Gemini (Google AI Studio)](#gemini-google-ai-studio)
- [Qwen (Alibaba Cloud Model Studio)](#qwen-alibaba-cloud-model-studio)
- [OpenAI](#openai)
- [Soniox](#soniox)

## Gemini (Google AI Studio)

1. Open [Google AI Studio → API Keys](https://aistudio.google.com/apikey) and
   sign in with your Google account.
2. Click **Create API key**.

   ![Google AI Studio API Keys page](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-keys.png)

3. Name the key, choose a project, and click **Create key**. Without a project,
   AI Studio offers to create one.

   ![Create a new key](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-create.png)

4. Copy the key. It starts with `AIza`.
5. In VRCLT, open **Settings → Translation**, keep **Engine** on `gemini`, paste
   the key into **Gemini API key**, and click **Save settings and restart**.

   ![Gemini API key in VRCLT](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-gemini-en.png)

The Gemini API free tier has per-minute limits that are enough for personal
use. The key can also come from the `GEMINI_API_KEY` environment variable.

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

5. In VRCLT, open **Settings → Translation** and set **Engine** to `qwen`.
   Paste the key into **Qwen API key (DashScope)**, keep **Qwen endpoint** on
   `intl` (`beijing` for a mainland key), paste the workspace ID into
   **Qwen workspace ID**, and click **Save settings and restart**.

   ![Qwen settings in VRCLT](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-qwen-en.png)

The default model, `qwen3.8-livetranslate-flash-realtime`, detects the spoken
language and labels speakers. With `qwen3.5-livetranslate-flash-realtime`,
also set **My spoken language** and **Others' spoken language**: Qwen 3.5
cannot detect them and treats an empty value as English. The `beijing`
endpoint works without a workspace ID. The key can also come from the
`DASHSCOPE_API_KEY` environment variable.

## OpenAI

1. Sign in to the [OpenAI Platform](https://platform.openai.com/api-keys) and
   open **API keys**.
2. Click **Create new secret key**.

   ![OpenAI API keys page](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-keys.png)

3. Optionally name the key, keep the project, and click **Create secret key**.
   Copy the key (it starts with `sk-`); OpenAI shows it only once.

   ![Create new secret key](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-create.png)

4. In VRCLT, open **Settings → Translation**, set **Engine** to `openai`, paste
   the key into **OpenAI API key**, and click **Save settings and restart**.

   ![OpenAI settings in VRCLT](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-openai-en.png)

API usage is billed to your OpenAI Platform account, separately from a ChatGPT
subscription. gpt-realtime-translate speaks 13 target languages; see
[Translation Engines](Translation-Engines). The key can also come from the `OPENAI_API_KEY`
environment variable.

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
5. In VRCLT, open **Settings → Translation**, set **Engine** to `soniox`, paste
   the key into **Soniox API key**, keep the defaults (`stt-rt-v6`,
   `tts-rt-v2`, voice `Daniel`), and click **Save settings and restart**.

   ![Soniox settings in VRCLT](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-soniox-en.png)

To use the `SONIOX_API_KEY` environment variable instead, leave the key field
empty and fully restart VRCLT after setting the variable. Speaker labels,
**Keep speaker context**, billing during silence, and cloning your own voice for
translated speech are explained in [Translation Engines](Translation-Engines).

## Next

Back on the Dashboard, the Setup check shows the API key as ready. Continue
with the first launch steps in [Installation](Installation).
