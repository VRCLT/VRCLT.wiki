[English](API-Keys) | [한국어](API-키-발급) | [日本語](APIキーの取得) | [中文](获取-API-密钥)

VRCLT를 쓰려면 사용할 번역 엔진의 API 키가 필요합니다. 기본 엔진은 무료 사용량이 있는
**Gemini**이며, 다른 엔진은 [번역 엔진](번역-엔진)에서 비교할 수 있습니다. 설정 점검의
**API 키 받기** 버튼을 누르면 선택한 엔진의 발급 페이지가 열립니다.

캡처는 각 사이트의 영어 화면입니다. 개인 정보는 가렸고, 눌러야 할 곳은 빨간 상자로
표시했습니다. VRCLT는 키를 `%LOCALAPPDATA%\vrclt\config.yaml`에 평문으로 저장하므로
키나 이 파일을 다른 사람과 공유하지 마세요.

- [Gemini (Google AI Studio)](#gemini-google-ai-studio)
- [Qwen (Alibaba Cloud Model Studio)](#qwen-alibaba-cloud-model-studio)
- [OpenAI](#openai)
- [Soniox](#soniox)

## Gemini (Google AI Studio)

1. [Google AI Studio → API Keys](https://aistudio.google.com/apikey)를 열고 Google 계정으로
   로그인합니다.
2. **Create API key**를 누릅니다.

   ![Google AI Studio API Keys 화면](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-keys.png)

3. 키 이름을 정하고 프로젝트를 고른 뒤 **Create key**를 누릅니다. 프로젝트가 없으면
   AI Studio가 새로 만들어 줍니다.

   ![새 키 만들기](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/gemini-create.png)

4. 키를 복사합니다. `AIza`로 시작합니다.
5. VRCLT에서 **설정 → 번역·언어**를 열고 **사용할 엔진**은 `gemini` 그대로 둔 채
   **Gemini API 키**에 붙여 넣은 뒤 **설정 저장 및 재시작**을 누릅니다.

   ![VRCLT의 Gemini API 키 입력](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-gemini-ko.png)

Gemini API의 무료 티어는 분당 요청 수 제한이 있지만 개인 사용에는 충분합니다.
키는 `GEMINI_API_KEY` 환경 변수로도 지정할 수 있습니다.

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

5. VRCLT에서 **설정 → 번역·언어**를 열고 **사용할 엔진**을 `qwen`으로 바꿉니다.
   **Qwen API 키 (DashScope)**에 키를 붙여 넣고, **Qwen 서버**는 `intl`로 두고(본토
   키는 `beijing`), **Qwen 워크스페이스 ID**에 워크스페이스 ID를 붙여 넣은 뒤
   **설정 저장 및 재시작**을 누릅니다.

   ![VRCLT의 Qwen 설정](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-qwen-ko.png)

기본 모델 `qwen3.8-livetranslate-flash-realtime`은 발화 언어를 자동으로 감지하고 화자를
구분합니다. `qwen3.5-livetranslate-flash-realtime`을 쓴다면 **내 발화 언어**와
**상대 발화 언어**도 설정하세요. Qwen 3.5는 자동 감지가 없어 비워 두면 영어로 간주합니다.
`beijing` 서버는 워크스페이스 ID 없이 동작합니다. 키는 `DASHSCOPE_API_KEY` 환경 변수로도
지정할 수 있습니다.

## OpenAI

1. [OpenAI Platform](https://platform.openai.com/api-keys)에 로그인해 **API keys**를 엽니다.
2. **Create new secret key**를 누릅니다.

   ![OpenAI API keys 화면](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-keys.png)

3. 필요하면 키 이름을 정하고, 프로젝트는 그대로 둔 채 **Create secret key**를 누릅니다.
   키(`sk-`로 시작)는 한 번만 표시되므로 바로 복사합니다.

   ![Create new secret key 창](https://raw.githubusercontent.com/wiki/VRCLT/VRCLT/images/openai-create.png)

4. VRCLT에서 **설정 → 번역·언어**를 열고 **사용할 엔진**을 `openai`로 바꾼 뒤
   **OpenAI API 키**에 붙여 넣고 **설정 저장 및 재시작**을 누릅니다.

   ![VRCLT의 OpenAI 설정](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-openai-ko.png)

API 사용료는 ChatGPT 구독과 별개로 OpenAI Platform 계정에 청구됩니다.
gpt-realtime-translate가 말할 수 있는 출력 언어는 13개입니다. 자세한 내용은
[번역 엔진](번역-엔진)를 참고하세요. 키는 `OPENAI_API_KEY` 환경 변수로도 지정할 수
있습니다.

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
5. VRCLT에서 **설정 → 번역·언어**를 열고 **사용할 엔진**을 `soniox`로 바꾼 뒤
   **Soniox API 키**에 붙여 넣습니다. 기본값(`stt-rt-v6`, `tts-rt-v2`, 음성 `Daniel`)은
   그대로 두고 **설정 저장 및 재시작**을 누릅니다.

   ![VRCLT의 Soniox 설정](https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/settings-soniox-ko.png)

환경 변수 `SONIOX_API_KEY`를 쓰려면 키 칸을 비워 두고, 환경 변수를 설정한 뒤 VRCLT를
완전히 종료했다가 다시 실행합니다. 화자 표시, **무음 중 화자 구분 유지**, 무음 중 과금, 내 목소리 복제는
[번역 엔진](번역-엔진)에서 설명합니다.

## 다음 단계

대시보드로 돌아가면 설정 점검에 API 키가 준비됨으로 표시됩니다. 이어서
[설치](설치)의 첫 실행 단계를 진행하세요.
