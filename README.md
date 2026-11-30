# Shadow Com

**한국어** · [English](README.en.md) · [日本語](README.ja.md)

키보드와 마우스에 반응하는 3D 데스크톱 펫입니다. 고양이, 강아지, 티라노, 문어를 최대 다섯 마리까지 배치할 수 있습니다.

[처음 사용하기](#처음-사용하기) · [다른 앱에서 키 표시하기](#다른-앱에서-키-표시하기) · [내 GLB 캐릭터 적용하기](docs/custom-glb.ko.md)

## 다운로드

<!-- latest-release:start -->
**최신 버전 [v1.3.2](https://github.com/despild/shadow-com-releases/releases/tag/v1.3.2)**

| 운영체제 | 설치 파일 | 설치 방법 |
| --- | --- | --- |
| Windows | [Shadow-Com-Setup-1.3.2-x64.exe](https://github.com/despild/shadow-com-releases/releases/download/v1.3.2/Shadow-Com-Setup-1.3.2-x64.exe) | 설치 프로그램을 실행하세요. |
| macOS 13 이상 · Apple Silicon | [Shadow-Com-1.3.2-mac-arm64.zip](https://github.com/despild/shadow-com-releases/releases/download/v1.3.2/Shadow-Com-1.3.2-mac-arm64.zip) | ZIP을 풀고 앱을 응용 프로그램 폴더로 옮기세요. |
| macOS 13 이상 · Intel | [Shadow-Com-1.3.2-mac-x64.zip](https://github.com/despild/shadow-com-releases/releases/download/v1.3.2/Shadow-Com-1.3.2-mac-x64.zip) | ZIP을 풀고 앱을 응용 프로그램 폴더로 옮기세요. |
| Ubuntu | [shadow-com_1.3.2_amd64.deb](https://github.com/despild/shadow-com-releases/releases/download/v1.3.2/shadow-com_1.3.2_amd64.deb) | DEB 패키지를 설치하세요. |

### 이번 버전의 변경 사항

- 악기 모드에서 약 3분간 키보드나 마우스를 사용하지 않으면 캐릭터들이 같은 박자에 맞춰 자동으로 합주합니다. 다시 타이핑하거나 마우스를 움직이면 자동 연주가 바로 멈춥니다. 컴퓨터 모드의 캐릭터는 쉬는 동안 잠듭니다.
- **배치한 캐릭터 → 악기**에서 캐릭터마다 드럼, 일렉기타, 베이스, 키보드를 고를 수 있습니다. 평소처럼 타이핑하면 캐릭터들이 소리 없이 함께 연주합니다. 악기 모드에서는 입력 글자가 표시되지 않습니다.
- 키에 따라 드럼의 킥·스네어·클랩·심벌, 기타와 베이스의 줄과 프렛, 키보드의 건반이 달라집니다. 기타와 베이스는 앞발로 넥 아래를 받치고 줄을 짚습니다.
- 캐릭터의 시선이 마우스를 따라갑니다. 왼쪽 클릭은 고개 숙이기, 오른쪽 클릭은 몸 기울이기, 휠 클릭은 점프입니다. 일렉기타와 베이스는 오른쪽 클릭으로 이펙터 페달도 전환합니다.

[모든 릴리스 보기](https://github.com/despild/shadow-com-releases/releases)
<!-- latest-release:end -->

각 릴리스에는 설치 파일별 SHA-256이 있습니다. Windows 설치 프로그램은 코드 서명이 없으며, Mac 앱은 임시 서명되었고 Apple 공증을 받지 않았습니다.

## 처음 사용하기

1. 설치 후 앱 목록에서 **Shadow Com**을 여세요. 처음 실행하면 캐릭터와 설정 창이 함께 열립니다. **타이핑 테스트**를 누르면 미리보기에서 손발이 움직입니다.
2. **배치한 캐릭터**에서 종류를 고르고 **캐릭터 추가**를 누르세요. 같은 종류도 여러 마리 추가할 수 있습니다. 겹쳤을 때 앞에 보일 캐릭터는 화살표로 목록 위쪽으로 옮기세요. **제거**는 해당 캐릭터 한 마리에만 적용됩니다.

![고양이 두 마리와 문어 한 마리가 있는 캐릭터 목록. 각 행에 순서 변경 화살표와 제거 버튼이 있다.](docs/screenshots/characters-ko.png)

3. 목록에서 캐릭터 이름을 눌러 **몸 색상**, **컴퓨터**, **기기 모델**을 바꾸세요. 아래 화면의 문어는 MacBook Air를 사용합니다. 다른 캐릭터는 각자 고른 색과 기기를 사용합니다.
4. 미리보기를 드래그하면 시점이 회전하고, **Shift**를 누른 채 드래그하면 좌우로 기울어집니다. **배치**에서 X·Y·Z 회전과 위젯 크기를 조절할 수 있습니다. **표시 → 눌린 키 잠시 표시**에서 글자 표시를 켜거나 끄세요.
5. 설정 창을 닫고 바탕화면의 캐릭터를 원하는 위치로 드래그하세요. 캐릭터를 클릭하면 반응합니다. 설정을 다시 열려면 위젯에 마우스를 올려 설정 버튼을 누르거나 트레이 메뉴에서 **위젯 설정**을 선택하세요.

![문어의 개별 설정. 몸 색상 선택기, MacBook Air 모델, GLB 불러오기 버튼이 보인다.](docs/screenshots/edit-ko.png)

직접 만든 모델은 캐릭터 편집 화면의 **GLB 불러오기**로 적용합니다. 모델 방향, Blender 내보내기, 타이핑·수면 애니메이션 이름은 [커스텀 GLB 설정 가이드](docs/custom-glb.ko.md)에 정리했습니다.

## 다른 앱에서 키 표시하기

| 사용 환경 | 설정 방법 |
| --- | --- |
| macOS | 위젯 설정 하단의 **입력 모니터링 허용…**을 누르세요. 필요하면 **시스템 설정 → 개인정보 보호 및 보안 → 입력 모니터링**에서 Shadow Com을 허용하세요. |
| Sublime Text · Windows 및 Ubuntu | **앱 키 연결 → Sublime Text 키 연결**을 누르고 일반 문서에 입력하세요. 폴더를 묻는 경우 Sublime Text의 **Preferences → Browse Packages**로 연 폴더 안의 `User`를 선택하세요. |
| Bash · Ubuntu | **앱 키 연결 → 새 Bash 터미널에 키 연결**을 누르고 새 터미널을 여세요. 이미 열려 있는 Bash에는 `source /usr/share/shadow-com/bash/prompt.bash`로 적용할 수 있습니다. |
| Chrome · Ubuntu | **앱 키 연결 → Ubuntu 앱 접근성 켜기**를 한 번 누르세요. 이미 열린 Chrome에서 키가 보이지 않을 때만 새 탭에 `chrome://accessibility/`를 열고 **Native accessibility API support**와 **Web accessibility**를 켠 뒤 탭을 닫으세요. 다음 로그인부터는 Chrome을 평소처럼 열면 됩니다. |

Ubuntu X11에서는 확인된 편집란에서 누른 키를 표시합니다. 네이티브 Wayland에서는 Chrome 주소창의 한 글자를 표시할 수 있고, 일반 웹 문서에서는 편집 커서 움직임에 따라 캐릭터가 반응합니다. 암호 입력이 감지되면 기본 캐릭터는 눈을 감고 가리며 타이핑과 키 표시를 멈춥니다.
