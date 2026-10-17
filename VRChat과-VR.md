[English](VRChat-and-VR) | [한국어](VRChat과-VR) | [日本語](VRChat-と-VR) | [中文](VRChat-与-VR)

VRChat과 SteamVR에서 VRCLT를 쓰는 방법입니다.

<p align="center">
<img src="https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/vr-subtitles-ko.png" width="620" alt="SteamVR 자막"><br><br>
<img src="https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/vr-wrist-ko.png" width="300" alt="손목 메뉴">&nbsp;&nbsp;
<img src="https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/vr-dashboard-ko.png" width="300" alt="SteamVR 대시보드 페이지">
</p>

자막은 눈앞에 떠 있고, 손목 메뉴로 번역·자막·언어를 바꾸며, SteamVR 대시보드 페이지에서 언어·오디오 장치·패널 배치를 다룹니다.

## VRChat 기능

VRChat 모드에서는 다음 기능을 사용할 수 있습니다.

- 번역 텍스트 OSC 챗박스 출력
- `VRCLT_Enabled`, `VRCLT_Lang` 같은 아바타 OSC 파라미터
- 인바운드 자막용 SteamVR 자막 오버레이
- 높이를 줄인 간결한 SteamVR 손목 메뉴. 첫 **대화** 화면에 번역·자막·출력/자막 언어·연결 상태와 별도의 **음성 / 텍스트** 선택 버튼, 런타임 재시작을 모았습니다. **설정**에는 UI 언어·자막 크기·패널 이동/위치 초기화·Soniox 화자 구분 유지를 배치했습니다. 기존 시선·그립 조작도 유지합니다
- 손목 메뉴 기본 너비는 **14cm**이며 패널 높이도 줄였습니다. 기존에 저장한 너비는 유지하고, 앱 설정의 손목 너비에서 원하는 크기로 조절할 수 있습니다. 16cm 미만의 너비도 정상 적용됩니다
- **대화 / 오디오 / 위치 · 앱**으로 나눈 SteamVR 대시보드(SteamVR 메뉴에서 vrclt 아이콘 선택). **대화**에는 번역·자막·언어·연결/오류 상태, **오디오**에는 마이크·음성 출력 선택과 번역 음성 볼륨, **위치 · 앱**에는 패널 위치와 앱 제어를 모았습니다. 디바이스 변경은 마지막 클릭 후 잠시 뒤 런타임 재시작과 함께 적용됩니다
- SteamVR 대시보드에서 Qwen 3.5의 발화 언어와 Soniox의 선택적 인식 힌트를 설정할 수 있으며, 손목 메뉴에서는 번역 출력 언어와 자막 언어를 선택합니다. Soniox를 선택하면 두 VR 패널 모두 **무음 중 화자 구분 유지**와 적용 중인 무음 종료 시간을 표시하며, PC UI와 같은 저장값을 사용합니다. 이 스위치를 꺼도 화자 분리 자체는 켜져 있습니다
- SteamVR 자동 시작: 릴리스 exe가 SteamVR 설정 > 시작/오버레이 앱에 자동 등록되며, 자동 시작은 SteamVR 설정 또는 vrclt 설정에서 켜고 끕니다
- 새 버전으로 업데이트한 뒤에는 새 exe를 한 번 실행해 주세요. 등록 자체는 유지되지만, 자동 시작이 가리키는 exe 경로는 첫 실행 때 새 파일로 갱신됩니다
- VR 자막 편집 laser/cursor 표시와 모서리 크기 조절 핸들

`ui.mode: auto`에서는 SteamVR이 실행 중일 때 VR 기능이 활성화됩니다. 강제로 VR
오버레이를 켜려면 `ui.mode: vr`, 끄려면 `ui.mode: desktop`을 사용합니다.
