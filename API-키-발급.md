[English](API-Keys) | [한국어](API-키-발급) | [日本語](APIキーの取得) | [中文](获取-API-密钥)

**연결 설정 → 번역 엔진**에서 사용할 서비스의 API 키를 입력하세요. 상대방 자막에 다른 엔진을 선택했다면 그 엔진의 키도 입력해야 합니다. 키는 PC의 설정 파일에 저장됩니다.

Qwen은 키를 발급받은 지역과 워크스페이스에 맞춰 설정하세요.

## Gemini (Google AI Studio)

1. [Google AI Studio → API Keys](https://aistudio.google.com/apikey)를 열고 Google 계정으로
   로그인합니다.
2. **Create API key**를 누릅니다.

   ![Google AI Studio API Keys 화면](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-keys.png)

3. 키 이름을 정하고 프로젝트를 고른 뒤 **Create key**를 누릅니다. 프로젝트가 없으면
   AI Studio가 새로 만들어 줍니다.

   ![새 키 만들기](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-create.png)

4. 키를 복사합니다. `AIza`로 시작합니다.

## Qwen (Alibaba Cloud Model Studio)

Qwen은 중국 본토처럼 Google 서비스를 쓸 수 없는 곳에서도 동작합니다. 키는 지역에 묶여
있습니다. 국제(싱가포르) 키는 `intl` 서버에서만, 중국 본토
([bailian.console.aliyun.com](https://bailian.console.aliyun.com/)) 키는 `beijing`
서버에서만 동작합니다. 아래는 국제 콘솔 기준입니다.

1. [Alibaba Cloud Model Studio](https://modelstudio.console.alibabacloud.com/)에 로그인해
   **API Key**를 엽니다. 위쪽 지역이 **Singapore**인지 확인합니다.
2. **Create API Key**를 누릅니다.

   ![Model Studio API Key 화면](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/qwen-keys.png)

3. **Default Workspace**와 **All** 권한을 그대로 두고 **OK**를 누릅니다. 새 키는 한 번만
   표시되므로 바로 복사합니다.

   ![Create API Key 창](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/qwen-create.png)

4. 위쪽 **Default Workspace** 메뉴를 열어 **workspace ID**(`ws-`로 시작)를 복사합니다.
   `intl` 서버에는 꼭 필요합니다.

   ![워크스페이스 메뉴의 workspace ID](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/qwen-workspace.png)

## OpenAI

1. [OpenAI Platform](https://platform.openai.com/api-keys)에 로그인해 **API keys**를 엽니다.
2. **Create new secret key**를 누릅니다.

   ![OpenAI API keys 화면](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-keys.png)

3. 필요하면 키 이름을 정하고, 프로젝트는 그대로 둔 채 **Create secret key**를 누릅니다.
   키(`sk-`로 시작)는 한 번만 표시되므로 바로 복사합니다.

   ![Create new secret key 창](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-create.png)

## Soniox

1. [Soniox 콘솔](https://console.soniox.com)에 로그인해 **My First Project**나 사용할
   프로젝트를 엽니다. 프로젝트 지역은 **United States**여야 합니다. VRCLT는 미국 서버를
   사용합니다([Soniox 지역 안내](https://soniox.com/docs/data-residency)).

   ![Soniox 콘솔](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/soniox-dashboard.png)

2. **API keys**를 열고 **Create API key**를 누릅니다.

   ![Soniox API keys 화면](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/soniox-keys.png)

3. 키 이름을 정하고 **Full access**를 그대로 둔 채 **Create API key**를 누른 뒤 키를
   복사합니다.

   ![Create API key 창](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/soniox-create.png)

4. **Billing**에서 잔액을 확인하고 필요하면 충전합니다. 요금은
   [API 요금표](https://soniox.com/pricing)를 확인하세요. 무료 크레딧은 콘솔에 표시되는
   조건에 따릅니다.

[VRCLT 2.0](https://github.com/VRCLT/VRCLT/blob/v2.0.0/README.ko.md)
