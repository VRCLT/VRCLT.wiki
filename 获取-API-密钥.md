[English](API-Keys) | [한국어](API-키-발급) | [日本語](APIキーの取得) | [中文](获取-API-密钥)

打开**连接设置 → 翻译引擎**，输入所选服务的 API 密钥。如果为字幕指定了其他引擎，也需要输入对应的密钥。密钥保存在本机设置文件中。

Qwen 的区域和工作空间应与密钥匹配。

## Gemini (Google AI Studio)

1. 打开 [Google AI Studio → API Keys](https://aistudio.google.com/apikey)，用 Google
   账号登录。
2. 点击 **Create API key**。

   ![Google AI Studio 的 API Keys 页面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-keys.png)

3. 填写密钥名称并选择项目，然后点击 **Create key**。如果没有项目，AI Studio 会帮你创建。

   ![创建新密钥](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-create.png)

4. 复制密钥，它以 `AIza` 开头。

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

## OpenAI

1. 登录 [OpenAI Platform](https://platform.openai.com/api-keys)，打开 **API keys**。
2. 点击 **Create new secret key**。

   ![OpenAI 的 API keys 页面](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-keys.png)

3. 可以给密钥命名，项目保持不变，然后点击 **Create secret key**。密钥（以 `sk-` 开头）
   只显示一次，请立即复制。

   ![Create new secret key 对话框](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-create.png)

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

[VRCLT 2.0](https://github.com/VRCLT/VRCLT/blob/v2.0.0/README.zh.md)
