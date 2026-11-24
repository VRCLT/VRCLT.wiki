[English](API-Keys) | [한국어](API-키-발급) | [日本語](APIキーの取得) | [中文](获取-API-密钥)

使用 VRCLT 需要所选翻译引擎的 API 密钥。默认引擎是有免费额度的 **Gemini**，
其他引擎可在[翻译引擎](翻译引擎)中比较。点击设置检查中的 **获取 API 密钥** 按钮，
会打开所选引擎的获取页面。

截图为各网站的英文界面。个人信息已隐藏，需要点击的位置用红框标出。VRCLT 以明文把密钥
保存在 `%LOCALAPPDATA%\vrclt\config.yaml` 中，请勿与他人分享密钥或该文件。

- [Gemini (Google AI Studio)](#gemini-google-ai-studio)
- [Qwen (Alibaba Cloud Model Studio)](#qwen-alibaba-cloud-model-studio)
- [OpenAI](#openai)
- [Soniox](#soniox)

## Gemini (Google AI Studio)

1. 打开 [Google AI Studio → API Keys](https://aistudio.google.com/apikey)，用 Google
   账号登录。
2. 点击 **Create API key**。

   ![Google AI Studio 的 API Keys 页面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-keys.png)

3. 填写密钥名称并选择项目，然后点击 **Create key**。如果没有项目，AI Studio 会帮你创建。

   ![创建新密钥](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-create.png)

4. 复制密钥，它以 `AIza` 开头。
5. 在 VRCLT 中打开 **设置 → 翻译与语言**，**使用的引擎** 保持 `gemini`，把密钥粘贴到
   **Gemini API 密钥**，然后点击 **保存设置并重启**。

   ![在 VRCLT 中填写 Gemini API 密钥](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-gemini-zh.png)

Gemini API 的免费额度有每分钟请求数限制，个人使用已经足够。也可以用环境变量
`GEMINI_API_KEY` 提供密钥。

## Qwen (Alibaba Cloud Model Studio)

Qwen 在中国大陆等无法使用 Google 服务的地区也能工作。密钥与地区绑定：国际（新加坡）密钥
只能用于 `intl` 服务器，中国大陆（[bailian.console.aliyun.com](https://bailian.console.aliyun.com/)）
的密钥只能用于 `beijing` 服务器。以下以国际控制台为例。

1. 登录 [Alibaba Cloud Model Studio](https://modelstudio.console.alibabacloud.com/)，
   打开 **API Key**。确认顶部的地区为 **Singapore**。
2. 点击 **Create API Key**。

   ![Model Studio 的 API Key 页面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/qwen-keys.png)

3. 保持 **Default Workspace** 和 **All** 权限，点击 **OK**。新密钥只显示一次，请立即复制。

   ![Create API Key 对话框](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/qwen-create.png)

4. 打开顶部的 **Default Workspace** 菜单，复制 **workspace ID**（以 `ws-` 开头）。
   `intl` 服务器必须填写。

   ![工作空间菜单中的 workspace ID](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/qwen-workspace.png)

5. 在 VRCLT 中打开 **设置 → 翻译与语言**，把 **使用的引擎** 改为 `qwen`。把密钥粘贴到
   **Qwen API 密钥 (DashScope)**，**Qwen 服务器** 保持 `intl`（中国大陆密钥选 `beijing`），
   把工作空间 ID 粘贴到 **Qwen 工作空间 ID**，然后点击 **保存设置并重启**。

   ![VRCLT 中的 Qwen 设置](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-qwen-zh.png)

默认模型 `qwen3.8-livetranslate-flash-realtime` 会自动检测说话语言并区分说话人。使用
`qwen3.5-livetranslate-flash-realtime` 时，还要设置 **我的语音语言** 和 **对方语音语言**：
Qwen 3.5 无法自动检测，留空时按英语处理。`beijing` 服务器无需工作空间 ID。也可以用环境变量
`DASHSCOPE_API_KEY` 提供密钥。

## OpenAI

1. 登录 [OpenAI Platform](https://platform.openai.com/api-keys)，打开 **API keys**。
2. 点击 **Create new secret key**。

   ![OpenAI 的 API keys 页面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-keys.png)

3. 可以给密钥命名，项目保持不变，然后点击 **Create secret key**。密钥（以 `sk-` 开头）
   只显示一次，请立即复制。

   ![Create new secret key 对话框](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-create.png)

4. 在 VRCLT 中打开 **设置 → 翻译与语言**，把 **使用的引擎** 改为 `openai`，把密钥粘贴到
   **OpenAI API 密钥**，然后点击 **保存设置并重启**。

   ![VRCLT 中的 OpenAI 设置](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-openai-zh.png)

API 费用计入 OpenAI Platform 账号，与 ChatGPT 订阅分开。gpt-realtime-translate 可输出的
语言有 13 种，详见[翻译引擎](翻译引擎)。也可以用环境变量 `OPENAI_API_KEY` 提供密钥。

## Soniox

1. 登录 [Soniox 控制台](https://console.soniox.com)，打开 **My First Project** 或你的项目。
   项目地区应为 **United States**：VRCLT 使用美国服务器
   （[Soniox 地区说明](https://soniox.com/docs/data-residency)）。

   ![Soniox 控制台](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/soniox-dashboard.png)

2. 打开 **API keys**，点击 **Create API key**。

   ![Soniox 的 API keys 页面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/soniox-keys.png)

3. 填写密钥名称，保持 **Full access**，点击 **Create API key** 并复制密钥。

   ![Create API key 对话框](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/soniox-create.png)

4. 在 **Billing** 中查看余额，必要时充值。价格见 [API 价格](https://soniox.com/pricing)；
   免费额度以控制台显示的条件为准。
5. 在 VRCLT 中打开 **设置 → 翻译与语言**，把 **使用的引擎** 改为 `soniox`，把密钥粘贴到
   **Soniox API 密钥**。默认值（`stt-rt-v6`、`tts-rt-v2`、语音 `Daniel`）保持不变，然后点击
   **保存设置并重启**。

   ![VRCLT 中的 Soniox 设置](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-soniox-zh.png)

如需改用环境变量 `SONIOX_API_KEY`，请将密钥栏留空，设置环境变量后完全退出并重新启动
VRCLT。说话人标签、**保持说话人上下文**、静音期间的计费以及克隆自己的声音，请参阅[翻译引擎](翻译引擎)。

## 下一步

回到仪表板，设置检查会显示 API 密钥已就绪。接着按照[安装](安装)中的首次启动
步骤继续。
