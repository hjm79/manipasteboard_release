# mani paste board

Windows에서 복사한 텍스트, 링크, 이미지와 파일을 다시 찾아 붙여넣고, 자주 쓰는 문장을 스니펫으로 빠르게 입력하는 클립보드 도구입니다.

[최신 버전 설치하기](https://github.com/hjm79/manipasteboard_release/releases/latest/download/ManiPasteBoard-Setup-x64.exe) · [릴리즈 전체 보기](https://github.com/hjm79/manipasteboard_release/releases)

> 이 저장소는 Windows 설치 파일과 사용자 안내를 제공하는 공식 공개 배포 저장소입니다. 애플리케이션 소스 코드는 포함하지 않습니다.

## 지원 환경

- Windows 10 2004 이상 또는 Windows 11
- x64 PC
- 별도의 .NET 설치 불필요
- 한국어·영어 UI
- Windows 설정에 따른 라이트·다크 모드

## 주요 기능

- `Ctrl+Shift+V`로 모든 앱에서 클립보드 이력 열기
- 화살표로 선택하고 `Enter` 또는 더블 클릭으로 이전 앱에 붙여넣기
- 텍스트, HTML·RTF, URL, 이메일, 색상, 이미지, 파일·폴더 구분
- 여러 파일을 한 번에 복사한 경우 하나의 묶음으로 보존하고 함께 복원
- 줄 합치기·나누기, 공백 제거, 사업자번호·주민번호 대시 처리
- 사용자 정규식·문자열 바꾸기·템플릿 기반 텍스트 가공
- 화면 영역 캡처와 Windows 내장 OCR 텍스트 추출
- 기하학적 기호와 이모지 키보드 선택
- 접두어 또는 직접 키로 실행하는 스니펫
- `{clipboard0}`~`{clipboard99}`, `{tab}`, `{enter}`, 날짜·시간 변수
- 클립보드 단어·줄·정규식 부분 추출

![클립보드 이력과 미리보기](images/clipboard.png)

## 설치 방법

1. [최신 설치 파일](https://github.com/hjm79/manipasteboard_release/releases/latest/download/ManiPasteBoard-Setup-x64.exe)을 다운로드합니다.
2. `ManiPasteBoard-Setup-x64.exe`를 더블 클릭합니다.
3. 설치 화면에서 `다음` → `설치` → `완료`를 누릅니다.
4. 작업 표시줄 알림 영역에 아이콘이 나타나면 `Ctrl+Shift+V`를 눌러 시작합니다.

### Windows 보안 경고가 표시될 때

GitHub 무료판에는 유료 코드 서명 인증서가 없어 처음 실행할 때 Windows SmartScreen에서 `Windows의 PC 보호` 또는 `알 수 없는 게시자` 경고가 표시될 수 있습니다.

1. 다운로드 주소가 `github.com/hjm79/manipasteboard_release`인지 확인합니다.
2. 경고 창에서 `추가 정보`를 누릅니다.
3. 파일 이름이 `ManiPasteBoard-Setup-x64.exe`인지 확인합니다.
4. `실행`을 누릅니다.

Windows Defender나 SmartScreen을 끌 필요는 없습니다. 이 공식 저장소가 아닌 다른 곳에서 받은 파일은 실행하지 마세요.

## 무료판 사용 범위

| 항목 | GitHub 무료판 |
|---|---|
| 스니펫 | 최대 3개 |
| 클립보드 이력 | 고정하지 않은 최근 25건 |
| 고정 이력 | 25건 제한과 별도로 보존 |
| 화면 캡처·OCR·텍스트 가공 | 지원 |

Microsoft Store판은 전체 스니펫과 확장된 이력 설정을 제공하는 유료 앱 및 30일 체험판으로 준비 중입니다.

## 클립보드 미리보기

| 항목 | 표시 내용 |
|---|---|
| 일반 텍스트 | 전체 본문, 줄바꿈, 내부 스크롤 |
| HTML·RTF | 일반 텍스트 내용과 원본 서식 보존 여부 |
| URL | 주소·도메인, 선택 설정 시 제목·설명·대표 이미지 |
| 이메일 | 이메일 주소와 유형 |
| 색상 | HEX, RGB, RGBA 실제 색상표 |
| 이미지·스크린샷 | 이미지와 픽셀 크기 |
| 파일·폴더 | Windows Shell 썸네일과 이름·경로 |
| OCR·스니펫 결과 | 추출·확장된 텍스트와 출처 |

PDF, Office 문서, 동영상과 음악의 내용 자체를 앱에서 재생하지는 않습니다. 파일로 복사한 경우 Windows가 제공하는 썸네일과 파일 정보가 표시됩니다.

## 스니펫 사용법

1. 앱에서 `Snippet` 탭을 엽니다.
2. `새 스니펫 만들기`를 누릅니다.
3. 이름, 입력 키와 바뀌는 문장을 입력하고 저장합니다.
4. 다른 앱에서 입력 키를 타이핑합니다.

예를 들어 입력 키가 `;as`, 바뀌는 문장이 `안녕하세요.`라면 다른 앱에서 `;as`를 입력했을 때 저장한 문장으로 변환됩니다.

```text
이메일@example.com{tab}비밀번호{enter}
[{clipboard1|word:2}] {clipboard0}
```

`{tab}`과 `{enter}`는 실제 키 입력으로 실행됩니다. `{clipboard1|word:2}`는 직전 텍스트 이력에서 공백 기준 두 번째 단어를 가져옵니다.

![스니펫 목록과 사용 화면](images/snippets.png)

![스니펫 편집 화면](images/snippet-editor.png)

## 기본 단축키

| 기능 | 기본 키 |
|---|---|
| 클립보드 이력 | `Ctrl+Shift+V` |
| 화면 캡처 | `Ctrl+Shift+S` |
| 화면 OCR | `Ctrl+Alt+Shift+T` |
| Snippet 탭 | `Ctrl+Alt+Shift+Space` |
| 기호·이모지 | `Ctrl+Alt+Shift+E` |
| 비공개 모드 | `Ctrl+Alt+Shift+P` |

단축키는 `설정 > 단축키`에서 `변경`을 누른 뒤 원하는 키 조합을 실제로 눌러 지정할 수 있습니다.

![설정 화면](images/settings.png)

## 개인정보와 저장 위치

- 클립보드 이력과 스니펫은 기본적으로 사용자 PC에만 저장됩니다.
- 링크 미리보기는 기본적으로 꺼져 있으며, 활성화할 때만 공개 HTTP·HTTPS 주소에 연결합니다.
- OCR은 Windows 내장 OCR 엔진을 사용합니다.
- 민감한 내용을 복사할 때는 비공개 모드 또는 앱 제외 설정을 사용할 수 있습니다.

## English quick start

mani paste board is a Windows clipboard history, text-processing, screenshot OCR, symbol, and snippet utility.

1. Download the [latest installer](https://github.com/hjm79/manipasteboard_release/releases/latest/download/ManiPasteBoard-Setup-x64.exe).
2. Run `ManiPasteBoard-Setup-x64.exe` and complete setup.
3. Press `Ctrl+Shift+V` to open clipboard history.
4. Select an item with the arrow keys and press `Enter`, or double-click it, to paste into the previous app.

The GitHub free edition supports up to 3 snippets and keeps the latest 25 unpinned clipboard entries. Pinned entries are preserved separately.

## 문의

- 웹사이트: [vesslo.top](https://vesslo.top)
- 개발자: [hjm79.top](https://hjm79.top)
- 오류 및 제안: [GitHub Issues](https://github.com/hjm79/manipasteboard_release/issues)

