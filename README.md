# Winshot 1.8.0 · Screenshots for Windows

**[Download for Windows x64 · 설치 파일](https://github.com/aidopro/Winshot/releases/download/v1.8.0/Winshot-Setup-1.8.0-win-x64.exe)**  ·  [Discord](https://discord.gg/36QhcUer3P)  ·  [Release notes](https://github.com/aidopro/Winshot-Releases/releases/tag/v1.8.0)  ·  [사용 안내](사용안내.txt)

**Capture part of your screen and keep it in view.** Press `Ctrl + Shift + X`, drag around a table or a reference image, then press `F` to pin it above your other windows. You can also capture a window, a full screen or a scrolling page, mark it up and copy text with OCR.

**윈도우에서 필요한 부분을 캡처하고 다른 창 위에 띄워 두세요.** 일정표를 캡처한 다음 `F`를 누르면 메모나 엑셀로 전환해도 일정표가 그대로 보입니다. 긴 웹페이지와 가로로 넓은 표는 스크롤하며 한 장으로 만들 수 있습니다.

![Winshot captures a region, pins the itinerary above a notes window, resizes it and opens the screenshot editor](docs/capture-pin.gif)

**[Screenshot & PIN · 22.4s](https://github.com/user-attachments/assets/a2cdfca9-cd3e-4eb6-bf68-d74bf0ffc1fa)**  ·  [All-in-one tour · 48.5s](https://github.com/user-attachments/assets/66dcb913-a768-4a7b-a566-a782f6a17253)  ·  [Watch on GitHub · 영상 재생](https://github.com/aidopro/Winshot/releases/tag/v1.8.0)

*These demos use sample data, Winshot output and animated pointer movements. 예시 화면과 Winshot의 실제 처리 결과에 포인터 동작을 더했습니다.*

## Pin a screenshot · 다른 창 위에 핀 고정

| While the screenshot is pinned | 핀 사용법 |
| --- | --- |
| Drag to move | 원하는 위치로 끌어 옮깁니다. |
| Mouse wheel | 휠로 확대하거나 축소합니다. |
| `Ctrl` + wheel | 핀의 투명도를 25~100% 사이에서 조절합니다. |
| Double-click | 핀을 편집기에서 다시 열어 표시를 추가합니다. |
| `Ctrl + C` / `Ctrl + S` | 고정한 이미지를 복사하거나 파일로 저장합니다. |
| `Esc` | 선택한 핀을 닫습니다. |

## Capture modes · 화면 캡처

| Capture | 기본 단축키와 사용법 |
| --- | --- |
| Region · 영역 | `Ctrl + Shift + X`를 누르고 드래그합니다. 선택한 뒤 `Space`를 누른 채 끌면 영역이 이동합니다. |
| Window · 창 | 첫 화면에서 **창 선택**을 누르고 원하는 창을 클릭합니다. 영역을 그리기 전 `Tab`으로도 전환합니다. |
| Full screen · 전체 화면 | `Ctrl + Alt + F`로 연결한 모니터의 화면 전체를 선택합니다. |
| Last region · 직전 영역 | 영역 캡처를 시작하고 드래그하기 전에 `R`을 누릅니다. |
| Quick copy · 빠른 복사 | `Ctrl + Alt + S`로 선택한 영역을 곧바로 클립보드에 복사합니다. |
| Timer · 지연 캡처 | 설정에서 3초, 5초, 10초, 30초 중 하나를 선택하고 메뉴나 팝업을 엽니다. |
| History · 최근 기록 | `Ctrl + Alt + H`로 복사·저장·고정한 이미지를 다시 엽니다. 기록을 켜면 실행 중 최대 12개가 메모리에 남습니다. |

> `F` selects the full screen **before** you draw a region and pins the shot **after** you select one. 영역 선택 전에는 전체 화면, 선택 후에는 핀 고정입니다.

## Scrolling capture · 세로와 가로 스크롤 캡처

Choose **Scroll capture** and select the content. Scroll down a long page or right across a wide table, leaving some overlap. Click **Finish** to open the stitched screenshot.

![Vertical capture of a long page followed by horizontal capture of a wide itinerary](docs/scroll-capture.gif)

**스크롤 캡처**에서 본문 영역을 지정하고 화면의 절반 이하씩 천천히 움직이세요. 방향은 자동으로 판별하며, 시작 전에 세로 또는 가로로 지정할 수도 있습니다. 장수와 길이를 확인하고 **완료** 또는 `Ctrl + Alt + End`를 누르세요. 반복 무늬가 많거나 내용이 계속 바뀌는 곳은 이어진 부분을 확인하세요.

## Screenshot editor · 캡처와 주석 편집

| Select a region · 영역 지정 | Mark it up · 설명 추가 |
| --- | --- |
| ![Selected part of the itinerary and Winshot capture toolbar](docs/region-capture-en.png) | ![Winshot editor with an arrow, a highlight, a number, a text label and a check mark](docs/screenshot-editor-en.png) |

| Tool | 선택한 이미지에서 할 수 있는 일 |
| --- | --- |
| Draw & annotate | `P` 펜, `L` 직선, `A` 화살표, `R` 사각형, `O` 타원, `M` 형광펜, `T` 텍스트, `N` 순서 번호, `G` 기호 스탬프 |
| Spotlight & magnify | `H`로 특정 부분만 강조하고 `J`로 세부를 확대합니다. |
| Color picker & pixel ruler | `I`로 색상 코드를 복사하고 `U`로 두 점 사이 거리를 픽셀 단위로 잽니다. |
| OCR & QR | `Ctrl + T`로 이미지 속 글자를 추출하고 수정합니다. `Ctrl + Q`로 QR 코드를 읽습니다. 화면에서 바로 글자를 뽑으려면 `Ctrl + Alt + T`를 누릅니다. |
| AI cutout | `Ctrl + Shift + B`로 배경을 지우고 브러시로 가장자리를 다듬습니다. |
| Privacy | `Ctrl + M`으로 전화번호, 주소, 얼굴 등 가릴 항목을 고릅니다. `B`로 직접 모자이크하거나 `K`로 불투명하게 가립니다. **자동 인식은 누락될 수 있으니 공유 전에 직접 확인하세요.** |
| Crop, adjust & frame | `C`로 다시 자르고 `Ctrl + J`로 밝기·대비·선명도를 조정합니다. 배경 30종, 여백, 모서리, 그림자, 창 제목 표시줄을 적용할 수 있습니다. |
| Edit & export | `S`로 주석을 골라 이동·수정하고 `E`로 별도 편집기에 엽니다. `Enter`로 복사하거나 `Ctrl + S`로 PNG, JPEG, BMP, TIFF를 저장합니다. |

Screenshot editing and OCR run on your PC. OCR needs the corresponding Windows language pack. Optional web translation sends the text you confirm to Google Translate.

캡처 편집과 문자 인식은 PC 안에서 처리합니다. 웹 번역을 선택해 확인하면 텍스트가 외부로 전송됩니다. [자세한 단축키와 도구 안내](사용안내.txt) · [기능별 사용 예시](기능비교.md)

## 통합 설치판과 경량 ZIP

- [**Windows x64 통합 설치판**](https://github.com/aidopro/Winshot/releases/download/v1.8.0/Winshot-Setup-1.8.0-win-x64.exe)은 .NET 8 Desktop Runtime, FFmpeg, FFprobe를 포함합니다. 설치한 뒤 Winshot을 열고 **영역 캡처**를 누르세요. [설치 파일 검증값과 배포 안내](https://github.com/aidopro/Winshot/releases/tag/v1.8.0)
- [**경량 ZIP**](https://github.com/aidopro/Winshot-Releases/releases/download/v1.8.0/Winshot-1.8.0-win-x64.zip)은 .NET과 영상 도구를 따로 준비할 때 사용하세요. [이 저장소의 릴리스](https://github.com/aidopro/Winshot-Releases/releases/tag/v1.8.0)
- ZIP SHA-256은 `5C8A636CB78CDA6695D2D528FDD34B0C531902E15E87E5ACDB8E81476DE793D3`입니다.

<details>
<summary>경량 ZIP으로 시작하기</summary>

1. Windows 11 x64에 [.NET 8 Desktop Runtime x64](https://dotnet.microsoft.com/ko-kr/download/dotnet/8.0)를 설치합니다.
2. 릴리스의 **Assets**에서 `Winshot-1.8.0-win-x64.zip`을 받아 압축을 모두 풀고 `Winshot.exe`를 실행합니다.
3. QR 판독, 녹화와 영상 편집에는 [FFmpeg](https://ffmpeg.org/download.html)가 필요합니다. `ffmpeg.exe`와 `ffprobe.exe`가 있는 폴더를 PATH에 추가한 뒤 Winshot을 다시 시작합니다.
4. 첫 화면에서 **영역 캡처**를 누르고 필요한 부분을 드래그합니다.

</details>

## Screen recording & Winshot Studio · 녹화와 영상 편집

Record a walkthrough with click zoom, pointer effects and keystrokes. Edit the selected range, captions, background and webcam layer in Studio or send the live view to OBS.

`Ctrl + Alt + R`로 녹화 영역을 지정합니다. 클릭한 지점을 확대하고, 키 입력을 표시하거나, 스크롤하는 화면에서 인식한 번호를 모자이크할 수 있습니다. 녹화가 끝나면 Studio에서 구간과 배경, 자막, 웹캠 위치를 조절하세요.

![Winshot Studio의 자동 줌 편집과 타임라인](docs/studio-zoom.png)

[실시간 모자이크 예시](https://github.com/aidopro/Winshot-Releases/releases/download/v1.8.0/Winshot-LiveMosaic-1.8.mp4)

> [!IMPORTANT]
> 자동 모자이크는 인식하지 못한 정보를 놓칠 수 있습니다. 실제 방송 전에 예시 화면으로 시험 녹화하고 OBS에 원본 화면이 함께 노출되지 않는지 확인하세요.

## 스크롤하는 화면에서 번호만 모자이크하기

녹화 설정의 **실시간 자동 모자이크**를 켜세요. **녹화 + OBS**와 **OBS만**은 처음 선택할 때 자동으로 켜집니다. 직접 켜거나 끈 선택은 현재 녹화 설정 창에서 우선합니다. 녹화만 할 때는 필요할 때 켤 수 있습니다.

1. **항목 설정 → 번호만**을 누르면 전화번호, 주민등록번호, 운전면허번호, 계좌번호, 카드번호가 선택됩니다. 일반 날짜와 항목명은 남기고 인식한 번호와 안쪽 구분 기호를 가립니다. 이름, 주소, 이메일, 여권번호, 발급일·일련번호와 얼굴은 직접 선택하세요.
2. 모자이크 크기는 기본 14 px이며 8~32 px로 바꿀 수 있습니다. **적용**을 누르면 실시간 모자이크가 켜집니다. 녹화를 시작하면 인식한 모자이크 수가 표시됩니다.
3. OBS에서는 Winshot의 미디어 소스만 사용하세요. 원본 디스플레이 또는 창 캡처를 함께 켜면 가리지 않은 원본이 그대로 보일 수 있습니다. 실제 방송 전에 미리보기와 시험 녹화를 확인하세요.
4. 새 문서나 화면을 읽을 때는 마지막으로 검사한 화면이 잠깐 유지됩니다. 시작할 때와 문자 인식 오류가 났을 때는 준비 화면이 나옵니다. 오류가 지속되면 녹화를 중지하고 Windows의 문자 인식 언어를 확인하세요.

| 녹화 설정 | 항목 선택 |
| --- | --- |
| ![실시간 추적](docs/broadcast.png) | ![번호만 모자이크](docs/mosaic-settings.png) |

Windows 문자 인식으로 이 PC에서 처리합니다. 검사한 숫자가 위아래로 이동하면 같은 글자 모양과 화면 행을 대조하여 해당 위치에 모자이크를 옮깁니다. 새 글자가 나타나거나 화면 구성이 바뀌면 다음 검사 결과를 기다립니다. 검사 대기열에 여러 장면을 쌓지 않습니다. 화면이 빠르게 바뀌면 영상이 끊겨 보이거나 소리와 시점이 잠시 어긋날 수 있습니다. 녹화 영역을 필요한 창으로 좁히면 처리량을 줄일 수 있습니다.

실시간 가림은 화면을 확대하기 전에 적용합니다. 포인터, 별도 웹캠, 키 표시, 음성에는 적용되지 않습니다. 작거나 흐린 숫자, 화면 가장자리와 잘린 줄, 빠르게 바뀌는 내용은 인식이 누락될 수 있습니다. 민감한 화면을 전환하기 전에는 **화면 가림**으로 영상 전체를 가리고, 녹화본은 공유 전에 확인하세요.

![전화번호만 모자이크한 가상 화면](docs/tracked-phone.png)

실제 저장한 무음 예제는 릴리스에 첨부된 [Winshot-LiveMosaic-1.8.mp4](https://github.com/aidopro/Winshot-Releases/releases/download/v1.8.0/Winshot-LiveMosaic-1.8.mp4)입니다.

## 사진과 신분증

사진 편집기에서 **Ctrl + M** 또는 **Ctrl + B**를 누르세요. 처음에는 **번호만**과 **모자이크**가 선택됩니다. 가림 방식에서 직접 선택하면 검은색 덮기나 흐림도 가능합니다. **찾아서 가리기**를 누른 후 S로 위치와 크기를 조절하고 빠진 곳은 B로 보완하세요.

신분증은 서식으로 번호를 찾을 범위를 좁힙니다. 번호 줄 전체를 미리 가리지 않습니다. 인식이 잘 안 되면 카드 앞면이 수평으로 꽉 차게 영역을 잡고 **운전면허증** 또는 **주민등록증**을 지정하세요. 글자 모양을 확인할 수 없을 때는 빈칸이 그대로 남을 수 있습니다. 숫자 양 끝과 주변 항목을 확인하세요.

![가상 문서에서 번호만 선택한 결과](docs/identity-comparison.png)

## 표시 언어 선택

첫 화면 오른쪽 위 **지구본 → 표시 언어** 또는 **설정 → 표시 언어**에서 바꿉니다. 기본값은 **Windows 설정 따르기**입니다. 수동 선택은 바로 적용되고 다음 실행에도 유지됩니다. Windows 표시 언어를 변경한 경우 트레이에서 종료 후 다시 여세요. 지원하지 않는 언어는 영어로 표시합니다.

| 언어 메뉴 | Windows 표시 언어가 다음에 해당할 때 |
| --- | --- |
| 한국어 | 한국어 |
| English | 영어 및 지원하지 않는 언어 |
| 日本語 | 일본어 |
| 简体中文 | 중국어 간체, 중국 본토, 싱가포르 |
| 繁體中文 | 중국어 번체, 대만, 홍콩, 마카오 |

![언어 선택 메뉴](docs/languages.png)

![영어로 표시한 Winshot](docs/launcher-en.png)

화면 캡처, 녹화, 방송, 개인정보 가리기와 스튜디오 메뉴에 적용됩니다. OCR·음성 인식·번역할 언어는 별도입니다. 프로젝트 이름, 입력한 자막, 원본 영상과 예제 콘텐츠는 그대로 둡니다. Windows 공용 대화상자와 외부 도구의 진단은 각 시스템의 언어로 표시될 수 있습니다.

기존 설정 파일은 새 표시 언어 값이 없어도 읽을 수 있습니다. 설정 위치는 %LOCALAPPDATA%\Winshot\settings.json입니다. DisplayLanguage에는 system, ko, en, ja, zh-Hans, zh-Hant 중 하나를 저장합니다. Language는 기존 문자 인식 설정입니다. 앱 언어 전환은 네트워크를 사용하지 않습니다.

## 클릭한 지점을 녹화와 방송에서 함께 확대하기

1. **화면 녹화**에서 보여 줄 영역을 고른 뒤 **클릭 자동 줌**을 켜세요. 트레이의 **실시간 클릭 줌 · OBS 설정**으로 열어도 됩니다. 클릭하면 출력 영상만 확대되고 지정한 시간이 지나면 원래 크기로 돌아옵니다. 연달아 클릭하면 확대 상태에서 다음 위치로 이동합니다. 작업 화면 배율은 그대로입니다.
2. 처음에는 **2배 · 1.3초 · 보통**으로 시작해 보세요. 배율은 1.5~3배, 유지 시간은 0.7~3초, 전환은 3단계입니다. 일반 녹화에서 실시간 줌은 기본으로 꺼져 있습니다. 성능이 부족하면 영역을 줄이고 30fps 또는 15fps를 사용하세요.
3. **영상 출력**에서 **녹화만**, **녹화 + OBS**, **OBS만 · 파일 없음** 중 하나를 고르세요. OBS 출력은 MP4 설정에서 선택할 수 있습니다. 방송 전용은 녹화 파일과 .winptr를 생성하지 않습니다. 동시 녹화는 H.264 영상을 한 번 인코딩해서 두 곳으로 보냅니다.
4. **OBS 입력 주소 복사**를 누르고 OBS에서 **소스 추가 → 미디어 소스 → 로컬 파일 해제 → 입력**에 붙여 넣으세요. 입력 형식이 필요하면 mpegts를 사용하세요. 이 PC의 127.0.0.1로 영상만 보냅니다. 기본 포트는 48762입니다. 변경하면 주소를 다시 복사하세요. 소리는 OBS에서 설정합니다. 동시 녹화의 PC 소리·마이크 선택은 로컬 녹화 파일에만 적용됩니다.
5. **OBS에서 원본 디스플레이·윈도우 캡처를 꺼 주세요.** Winshot을 시작한 뒤 OBS 미리보기에서 클릭 줌과 가림이 보이는지 확인하고 외부 방송을 시작하세요. 원본 화면 소스에는 줌과 가림이 적용되지 않습니다. 일시 정지는 영상 전달도 멈춥니다. 방송 중 민감한 화면으로 전환할 때는 먼저 **화면 가림**을 누르고 OBS에 검은 화면이 나온 뒤 전환하세요. 소리는 계속됩니다.

![방송과 동시 녹화 설정](docs/broadcast.png)

**실시간 줌과 라이브 포인터는 녹화 영상에 남습니다.** 녹화 후 확대 시각과 배율을 수정하려면 실시간 줌을 끄고 **포인터 분리 · 자동 줌**을 사용하세요. 실시간 줌이 적용된 녹화에 **클릭 기록 · 구간 표시**를 켜면 구간과 클릭을 보존하며 스튜디오가 줌을 중복 생성하지 않습니다.

## 항상 같은 위치를 가릴 때

**고정 모자이크**에서 고정할 위치를 드래그하거나 **선택한 정보 찾기**를 사용합니다. 누르면 지워지고, **적용**을 누르면 현재 위치에 모자이크가 고정됩니다. 실시간 모자이크와 함께 쓸 수 있습니다. 고정 영역은 클릭 줌에 맞춰 커지지만 스크롤을 따라가지 않으므로 페이지가 움직일 때는 실시간 자동 모자이크를 사용하세요.

![고정 모자이크 미리보기](docs/identity-review.png)

## 녹화 중 표시한 구간을 바로 편집하기

MP4 녹화에서 **마우스 포인터**와 **포인터 분리 · 자동 줌**을 켭니다. 녹화 창의 **구간 시작**과 **구간 끝**을 눌러 필요한 장면을 표시하세요. 정지 후 첫 구간이 선택됩니다. 나머지는 시간 버튼의 **저장한 구간**에서 고릅니다. 일시 정지한 시간은 빠집니다.

![녹화 중 표시 도구](docs/recorder-mark.png)

시간 눈금을 드래그하거나 **I**와 **O**로 범위를 지정하면 원본 길이를 유지하면서 해당 부분만 반복하거나 별도 영상과 SRT로 저장할 수 있습니다. 클릭 표시를 두 번 누르면 앞뒤 2초를 선택합니다. 쉼표와 마침표로 클릭 사이를 이동합니다. **R**은 반복, **Shift + Space**는 한 번 재생, **Alt + X**는 선택 해제입니다. 구간 이름과 시간은 프로젝트에 저장됩니다. 위치는 편집 시간 기준이므로 클립을 옮기거나 재생 속도를 바꾸면 구간을 확인하세요.

![선택 범위와 반복 재생](docs/studio-range.png)

![여러 구간 저장과 선택 범위 작업](docs/studio-sections.png)

## 방송과 발표용 포인터

첫 화면 또는 트레이에서 **라이브 포인터**를 켭니다. 클릭만 표시하거나 강조 원과 잔상을 사용할 수 있습니다. 네 가지 색, 30fps·60fps 목표 갱신 속도가 있습니다. 별도 녹화를 시작하지 않으면 화면과 위치 기록을 저장하지 않습니다.

포인터만 표시하려면 녹화 설정에서 **라이브 포인터**를 켜고 **클릭 자동 줌**을 끕니다. 발표용 강조 원과 클릭 효과는 데스크톱에서도 보입니다. 녹화 중 키스트로크는 제어 창에서 확인하며 키 자막은 스튜디오에서 내보낼 때 적용합니다.

## 7.6초 예제로 시작하기

첫 화면에서 **자동 줌 체험**을 누르고 재생하세요. 여수 일정표에서 세 번 클릭한 위치를 따라 화면이 확대·이동·축소됩니다. 파란색 구간을 누르면 배율과 시간을 직접 변경할 수 있습니다. 연습용 여행 앱 화면, 포인터 경로와 키 표시는 합성 데이터이며 한국어 안내 음성은 Windows 음성 합성으로 만들었습니다. 실제 녹화는 첫 화면에서 **화면 녹화**를 선택하세요.

| 작업 | 사용하는 방법 |
| --- | --- |
| 영역 캡처 | 원하는 영역을 드래그하고 주석을 추가합니다. F로 고정하거나 Ctrl + T로 문자를 추출합니다. |
| 화면 녹화 | MP4에서 마우스 포인터와 포인터 분리를 켜고 녹화합니다. 선택한 영역의 위치 기록은 같은 폴더의 .winptr 파일로 저장됩니다. |
| 자동 줌 | 포인터를 분리한 MP4를 열면 클릭 주변에 줌 구간이 생깁니다. 자동 줌 버튼으로 다시 분석할 수 있습니다. 연속되는 클릭은 한 구간에서 따라갑니다. |
| 녹화 일시 정지 | MP4에서는 중간에 멈추고 다시 시작해도 됩니다. 저장할 때 정지 구간을 제외하고 화면과 분리 웹캠을 재인코딩 없이 연결합니다. |
| 모션 | 줌과 이동 속도를 0.25~3배로 설정하고 모션 블러 강도, 노출 시간, 줌인·줌아웃 시간을 조절합니다. |
| 키스트로크 | 녹화 전 켜면 지정 단축키가 녹화 창과 스튜디오에 표시됩니다. 9개 위치, 크기, 색과 시간 선택, 개별 숨김과 수동 추가가 가능합니다. |
| 웹캠 | 기본 합성 또는 MP4 분리 녹화를 선택합니다. 별도 트랙은 자르기·배속·정지를 따라가며 원형, 모서리, 크기, 위치, 반전과 줌인 중 축소를 바꿀 수 있습니다. |
| 시간 자막 | SRT 가져오기, 원본 음성 자동 인식, 문구와 모양 수정, SRT 저장, 영상에 자막 넣기를 지원합니다. |
| 수동 줌 | 줌 트랙의 빈 곳을 두 번 클릭합니다. 직접 중심을 정하고 배율과 전환 시간을 선택합니다. |
| 포인터 | 크기, 선명한 화살표·점·원 모양, 기울기, 잔상, 부드러운 움직임, 물결과 스포트라이트를 조절합니다. |
| 배경 | 이미지·반복 동영상·단색·그라데이션과 여백, 그림자, 모서리, 테두리를 조절합니다. 세로 영상은 9대16을 고릅니다. |
| 자동 모자이크 | 사진은 Ctrl + M, 영상은 가리기 탭에서 얼굴·개인정보를 선택합니다. 감지된 부분을 모자이크하거나 검게 덮습니다. |
| 편집과 출력 | 클립 분할과 연결, 속도, 정지, 페이드, 자막, 추가 오디오를 적용합니다. 편집 프로젝트, MP4, GIF와 SRT 자막을 저장할 수 있습니다. |

## Windows에서 사용하기

- Win + Z로 창을 배치하고 Tab을 눌러 설정 패널을 접거나 펼칠 수 있습니다. 작업 표시줄 미리보기에는 1초 전, 재생과 정지, 1초 후 버튼이 있습니다. 내보낼 때는 작업 표시줄에도 진행률이 나옵니다.
- 탐색기에서 복사한 파일을 Ctrl + V로 붙이거나 스튜디오로 끌어 놓으세요. 영상은 여러 개를 이어 붙일 수 있습니다. 배경 그림, SRT, 소리 파일은 한 번에 하나씩 불러옵니다.
- 숫자 1~8로 도구 전환, 방향키로 1/30초씩 이동, Ctrl + K로 분할, Ctrl + D로 복제, Ctrl + S로 저장, Ctrl + E로 내보냅니다. Ctrl + 휠은 커서 위치에 따라 미리보기 또는 타임라인을 확대합니다.
- 영상 손잡이는 클립 길이를, 파란색 막대는 줌의 시점과 길이를 변경합니다. 자석 버튼을 켜면 줌의 양쪽 끝이 주변 클릭과 컷 경계에 맞춰집니다. 파형은 원본 소리 기준입니다.
- 비정상 종료에 대비해 %LOCALAPPDATA%\Winshot\Recovery에 편집 정보와 원본 경로가 저장됩니다. 시작 화면의 마지막 편집 복구로 다시 열 수 있습니다. 복구본은 정상 종료 시 삭제됩니다.

## Studio와 녹화 설정 화면

![키스트로크 편집과 소리 파형](docs/studio-keys.png)

![카메라 트랙 조절](docs/studio-camera.png)

![자막 생성과 스타일 변경](docs/studio-captions.png)

![배경과 여백, 모서리 반경 고르기](docs/studio-background.png)

![클릭 효과와 마우스 크기 편집](docs/studio-pointer.png)

![영상에서 인식한 연락처의 모자이크와 수동 보완](docs/studio-mosaic.png)

| 첫 화면 | 화면 녹화 | 사진 자동 모자이크 |
| --- | --- | --- |
| ![첫 화면](docs/launcher.png) | ![녹화 설정](docs/recorder.png) | ![사진 가리기](docs/auto-mosaic.png) |

## 원본과 공유용 영상

- 포인터 분리를 사용한 MP4 원본에는 마우스가 찍히지 않습니다. .winptr와 원본을 함께 보관하고 완성된 영상을 내보내세요. 이 파일에는 선택한 영역 안의 포인터, 클릭, Windows가 제공하는 글자 커서의 이동 시각과 위치가 들어갑니다. 키스트로크는 녹화마다 선택하며 기본값은 꺼짐입니다. 켜면 선택 영역과 겹치는 활성 창에서 사용한 지정 조합과 이동 키 24종의 표시 번호와 시각을 추가합니다. 일반 입력 문자는 수집하지 않습니다. 짧은 키 입력은 누락될 수 있습니다. 화면 픽셀이나 자막에는 민감한 내용이 남을 수 있습니다.
- 기존 영상은 포인터가 이미 화면에 찍혀 있을 수 있습니다. 경로 정보가 없는 영상에서는 수동 줌이나 포인터 탭의 클릭 위치 추가를 이용하세요. GIF에 바로 녹화할 때는 포인터 분리를 사용할 수 없습니다.
- 별도 웹캠을 선택하면 .camera.mp4 및 .winshot 프로젝트가 생깁니다. 재편집 시 .winshot을 여세요. 자동 모자이크는 원본 화면을 검사하며 분리된 웹캠과 자막은 따로 확인해야 합니다.
- 개인정보는 Windows OCR과 패턴으로, 얼굴은 Windows 얼굴 감지로 찾습니다. 사람의 신원은 식별하지 않습니다. 작은 글자, 측면 얼굴, 짧게 나타났다 사라지는 정보는 검출되지 않을 수 있습니다. 검사 밀도를 높이고 필요한 구간을 직접 가리세요.
- 민감한 정보에는 검은색 가림을 권장합니다. 프로젝트 파일과 원본은 보관용입니다. 외부에 공유할 때는 내보낸 파일에서 가림을 확인하세요.
- 포인터·줌·프레임·모자이크는 미리보기와 내보내기에서 같은 합성기를 사용합니다. 편집 중에는 화면 크기와 PC 성능에 따라 해상도와 프레임 수가 달라집니다. 소리와 자막까지 확인하려면 결과 미리보기를 사용하세요.

## 실행

압축을 모두 풀고 최상위 폴더의 Winshot.exe를 실행합니다. 실행 파일, Winshot.dll, Winshot.runtimeconfig.json, Winshot.ico, u2netp.onnx를 함께 둡니다. Windows 11 x64와 Microsoft .NET 8 Desktop Runtime x64에서 시험했습니다. 첫 화면의 ‘연습하기’를 누르면 실제 화면을 캡처하지 않고 일정표 예제로 편집할 수 있습니다.

## 녹화 및 영상 작업

미리보기는 FFmpeg가 첫 프레임을 전달한 시점부터 재생됩니다. 소리는 Windows의 짧은 PCM 버퍼에서 재생합니다. 출력 장치가 없으면 영상만 재생합니다. 전체 음량과 추가 오디오의 최종 출력은 결과 미리보기로 확인하세요.

Windows SDK의 audioclient.h에 따라 IAudioClient.GetService 호출 위치를 바로잡았습니다. 화면 캡처 장치, 오디오 장치와 출력 파일 오류를 분리했습니다. 기본 경로는 gdigrab입니다. 호환 모드에서는 DPI를 인식하는 WPF 프로세스가 GDI 프레임을 FFmpeg의 표준 입력으로 보내고, 웹캠 사용 시 DirectShow 카메라의 최신 프레임을 합성합니다. 오디오 서비스 검사는 실제 녹음 시작 전에 종료됩니다.

녹화와 영상 편집에는 같은 폴더의 ffmpeg.exe와 ffprobe.exe가 필요합니다. Gyan FFmpeg 9.0.1 full build에서 검사했습니다. FFmpeg 자체는 패키지에 포함하지 않았습니다. DirectShow, gdigrab, libx264, libass, AAC, GIF, quirc 지원과 필터 그래프 파일 인수를 사용합니다. 편집 프로젝트는 JSON으로 로컬 원본 경로와 설정을 저장합니다. 내보내기 중 임시 파일을 사용하며 원본 덮어쓰기를 차단합니다.

## AI 모델

자막은 FFmpeg의 whisper 필터와 다국어 whisper.cpp GGML 모델을 선택적으로 사용합니다. 오디오가 있는 원본에서 한국어, 자동 감지, 영어, 일본어 중 언어를 고르세요. GGML 모델은 배포 ZIP에 포함하지 않았습니다. 처음 사용할 때 모델을 선택하거나 실행 파일 옆 Models 폴더에 ggml-*.bin을 넣습니다. 기존 파일을 활용할 때는 Models\whisper.path.txt에 전체 경로를 한 줄로 적을 수 있습니다. 임시 모델 사본은 한글이 들어간 경로를 지원하기 위해 사용한 뒤 삭제합니다. 자막 모델이 없어도 직접 자막을 입력하거나 SRT를 가져올 수 있습니다.

Windows.AI.MachineLearning의 로컬 세션이 U²-Net 경량 모델을 실행합니다. 입력은 320 × 320 RGB, 출력은 전경 확률 지도입니다. 편집기는 전체 해상도에서 알파를 적용하고 별도 브러시로 수정합니다. 모델 파일은 실행 파일과 같은 폴더에서 읽습니다. 패키지에서 따로 프로젝트를 복사할 때 u2netp.onnx도 복사하세요. 출처와 라이선스는 MODEL-NOTICE.txt와 U2NET-LICENSE.txt를 참고하세요.

## 참고한 프로젝트

macshot v4.4.0의 UI와 작업 흐름을 참고해 작성한 별도의 Windows 구현입니다. 원본은 sw33tLie와 기여자들이 공개한 macshot이며 GPLv3를 사용합니다. 참고한 원본의 라이선스는 [macshot-LICENSE.txt](macshot-LICENSE.txt)에 있습니다. 이 배포본에는 macshot 소스가 포함되지 않습니다. 원본 앱의 로고와 배포용 인증 정보는 포함하지 않았습니다.

- https://github.com/sw33tLie/macshot/tree/v4.4.0
- https://github.com/sw33tLie/macshot/commit/6370d0d23da3f5f73bc8074624a424a7102fcfa6
- https://github.com/sw33tLie/macshot/blob/v4.4.0/LICENSE
- https://dotnet.microsoft.com/ko-kr/download/dotnet/8.0
- https://obsproject.com/kb/media-sources
- https://ffmpeg.org/ffmpeg-formats.html#tee
- https://ffmpeg.org/ffmpeg-protocols.html#udp
- https://ffmpeg.org/download.html
- https://learn.microsoft.com/en-us/windows/apps/design/controls/navigationview
- https://learn.microsoft.com/en-us/dotnet/api/system.windows.shell.taskbariteminfo
- https://www.blackmagicdesign.com/products/davinciresolve/edit
- https://screen.studio/

화면 선택과 도구 순서는 UI/Toolbar 및 UI/Overlay, 키 배치는 Services/ToolShortcutManager, 번호 자동 증가와 그리기는 UI/Tools, 스크롤의 고정 영역 처리는 Capture/ScrollFrameMatcher와 ScrollStitcher, 녹화 구성은 Capture/RecordingConfiguration을 참고했습니다. 스튜디오의 줌과 포인터는 VideoInspectorView, VideoZoomSegment, VideoSceneGeometry, CursorMotion의 동작을 참고했습니다. Winshot은 Windows용 독자 형식으로 경로와 편집 정보를 저장합니다.
