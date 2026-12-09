# herdr-tools

[Herdr](https://herdr.dev) 위에서 Claude Code 와 함께 쓰는 도구 묶음의 **설치 파일**을 두는 곳입니다.
여기에는 완성본(릴리스 파일)만 있고, 소스 코드는 없습니다. GitHub 계정이나 로그인 없이 설치할 수 있습니다.
도구를 깔면 Herdr 앱의 비공식 빌드 **herdr-plus** 가 기본으로 같이 깔립니다(이유는 아래 "herdr-plus 와 플러그인").

**소개 페이지: <https://wisgraph.github.io/herdr-tools/>** (움직이는 그림과 30초 영상이 있는 설명서)

![30초로 보는 herdr-tools: 채팅만 쓸 때 머릿속에 쌓이는 위치, 같은 화면에서 고르고 짚는 모습, 가장자리 화살표](images/herdr-tools-30s.gif)
*30초로 보기. 더 선명한 영상은 [MP4](images/herdr-tools-30s.mp4)에 있습니다.*

## 무엇이 좋아지나

**AI 가 내가 보는 곳을 같이 봅니다.** 터미널에 GUI 가 생겼을 때처럼, 글자로만 답하던 AI 가 사람과 같은 화면을 보고 그 위에서 말합니다.

- **채팅만으로는 "어디"가 머릿속에 쌓입니다.** Claude 가 "3쪽 둘째 문단의 그 문장"이라고 하면, 나는 그 말을 기억하면서 문서에서 그 자리를 찾아야 합니다. 내가 말할 때도 위치를 글로 풀어 써야 합니다.
- **내가 보고 고른 곳이 그대로 맥락이 됩니다.** 우리 도구는 Claude 가 도구의 상태를 직접 읽도록 만들었습니다. 어느 쪽을 보고 있는지, 어디를 드래그해 골랐는지 압니다. 문서 전체를 넘기는 대신 고른 곳과 보는 곳이 맥락이 되니, "이거 고쳐 줘" 한마디면 됩니다.
- **Claude 는 고치지 않고도 정확히 짚어 말합니다.** 문서를 직접 고칠 수도 있고(바뀐 곳이 표시되고 되돌릴 수 있음), 고치지 않고 어느 문장에 어떻게 바꾸자는지 노트로 남길 수도 있습니다.

MCP 로 외부 도구를 연결하는 것과는 다릅니다. MCP 는 AI 가 혼자 도구를 쓰게 하고, herdr-tools 는 AI 와 사람이 같은 화면을 함께 쓰게 합니다.
Office 문서, Excalidraw 그림, 브라우저 페이지에 같은 구조가 들어 있습니다.

**Herdr Office: 문서를 대화 옆에 띄워 같이 봅니다** ([자세히](docs/herdr-office.md))
- Claude 가 만든 보고서·슬라이드·엑셀을 "띄워 줘" 한마디로 대화 옆 패널에 엽니다. 파일을 찾아 다른 앱으로 열 일이 없습니다.
- PDF, Word, 한글(hwp·hwpx), PowerPoint, 엑셀, EPUB, 마크다운, 그림을 앱을 따로 깔지 않고 한곳에서 봅니다.
- 문서에서 글을 골라 "이거 고쳐 줘"라고 하면, 고른 글과 그 자리(쪽)가 Claude 에게 같이 넘어갑니다. 몇 쪽 몇째 줄인지 설명하지 않아도 됩니다.
- 거꾸로 Claude 가 "여기"라고 할 때 문서 위의 그 자리를 짚어 보여 줍니다.
- 슬라이드를 그리고 Word·엑셀·PowerPoint 파일이 잘 만들어졌는지 검사하는 부분은 [이음오피스](https://ieumoffice.com)의 코드를 가져와 쓴 것입니다(아래 "고마운 곳").

![왼쪽은 Claude 대화, 오른쪽 Office 패널에 고친 안내문과 노트가 보이는 모습](images/use-office.png)
*"안내문 둘째 문단을 짧게 고치고, 마감일에는 노트를 남겨 줘"라고 한 뒤의 모습입니다. 고친 문단은 노랗게, 노트는 번호로 문서 위에 남고, 위쪽에 "1 change · Before | After · Undo · ✓"가 뜹니다.*

![Claude 가 고친 곳이 오른쪽 문서 위에 표시된 모습](images/office-changes.png)
*Claude 가 문서를 고치면 바뀐 곳이 문서 위에 바로 표시됩니다. 지운 문장도 남아 보이고, Before | After 로 비교하거나 Undo 로 되돌립니다.*

![Claude 가 문서에 남긴 노트](images/office-note.png)
*Claude 가 문서의 한 곳에 노트를 남겨 "여기"를 짚어 줍니다. 번호에 마우스를 올리면 내용이 보입니다.*

**Herdr Excalidraw: 말로 설명하기 어려운 것을 그림으로 주고받습니다** ([자세히](docs/herdr-excalidraw.md))
- 구조도·흐름도를 부탁하면 Claude 가 손으로 고칠 수 있는 Excalidraw 그림으로 그려 대화 옆 Office 패널에 띄웁니다.
- 내가 그 그림을 손으로 고치거나 끼적이면 Claude 가 그것을 읽고 이어서 고칩니다. 머릿속 구조를 그려서 보여 줄 수 있습니다.
- 옵시디언 Excalidraw 파일(`.excalidraw.md`)도 그대로 읽고 고칩니다.

![모임 진행 순서를 Claude 가 Excalidraw 그림으로 그려 옆 패널에 띄운 모습](images/use-excalidraw.png)
*"모임이 어떻게 진행되는지 그림으로 그려 줘"라고 한 뒤의 모습입니다. 상자와 메모는 손으로 옮기고 고칠 수 있고, 고친 것은 파일에 그대로 남습니다.*

**Herdr Browser: Claude 가 내 눈앞에서 웹을 씁니다** ([자세히](docs/herdr-browser.md))
- Herdr 안에서 브라우저를 쓸 수 있고, Claude 가 그 브라우저에서 페이지를 열고 읽고 누르고 입력합니다. 무엇을 하는지 옆에서 바로 보입니다.
- 평소 쓰는 브라우저(Chrome 등)의 로그인을 가져와, 로그인해야 보이는 페이지도 다룹니다.
- 지금 보고 있는 페이지를 "이 페이지 정리해 줘"처럼 바로 넘깁니다. 주소를 복사해 붙일 필요가 없습니다.
- 유튜브를 보다가 지금 장면의 자막과 화면을 Claude 에게 넘겨 묻거나 노트로 정리합니다(`herdr-youtube`). (참고로 유튜브 광고는 몰래 차단해 놨어요)

![Herdr 안의 브라우저에 유튜브 검색 결과가 열린 모습](images/use-browser.png)
*"유튜브에서 '작은 것들의 신 책 리뷰'를 찾아 줘"라고 하면 Claude 가 Herdr Browser 에서 검색 결과를 엽니다. 내 화면을 빼앗지 않고 뒤쪽 탭에서 엽니다.*

![Claude 가 열어 둔 페이지를 읽고 영상 세 개를 정리한 대화](images/use-browser-chat.png)
*그리고 그 페이지를 읽어 위쪽 영상 세 개의 제목과 길이를 정리해 줍니다.*

**기본 설정(항상 깔림): Claude 세션 여러 개를 덜 신경 쓰고 돌립니다**
- 세션마다 Claude 가 묻는 것(권한 요청·선택지·질문)을 Asks 패널에 모아 한곳에서 답합니다. 어느 탭이 기다리는지 찾아다니지 않아도 됩니다.
- 안 쓰는 세션은 재워서 메모리를 돌려받고, 다시 누르면 하던 대화로 이어서 깨어납니다(아래 "재우기·깨우기").
- 맥을 다시 켜도 끊긴 Claude 세션이 알아서 이어집니다.

**herdr-plus: 위 화면들이 Herdr 안에 뜨게 합니다**
- 브라우저, Office 패널의 웹 페이지·Excalidraw 그림은 공식 Herdr 로는 띄울 수 없어 herdr-plus 위에서 돕니다. 도구를 하나라도 고르면
  같이 깔립니다. 아래 "herdr-plus 와 플러그인" 참고.

## 준비

- Apple silicon 맥(M1 이후), macOS 14 이상
- 인터넷 연결
- Claude Code 를 쓸 Claude 계정(설치 뒤 `claude` 를 처음 실행할 때 로그인)

## 설치

**1. 터미널을 엽니다.** (Spotlight 에서 "터미널")

**2. 아래 한 줄을 붙여 넣고 Enter.**

```sh
curl -fsSLO https://github.com/wisgraph/herdr-tools/releases/download/current/bootstrap.sh && bash bootstrap.sh
```

**3. 깔 도구를 고릅니다.** 번호를 띄어 쓰고 Enter. 그냥 Enter 는 전부입니다.

```
     1) Herdr Browser       Herdr 안에서 쓰는 브라우저
     2) Herdr Office        대화 옆 문서 패널 (PDF, 오피스 문서, 한글, EPUB, 마크다운)
     3) Herdr Excalidraw    그림 같이 그리기
   어느 것을 골라도 herdr-plus(이 도구들의 화면을 Herdr 안에 띄우는 Herdr 앱 빌드)가 같이 깔립니다.
   번호: 2 3
```

> **herdr-plus 는 기본으로 깔립니다.** 어느 도구를 골라도 같이 깔리고, 설치가 끝나면 공식 Herdr 창 대신 herdr-plus 창이 열립니다.
> herdr-plus 는 공식 Herdr 에 플러그인 자리만 더해 다시 빌드한 비공식 앱입니다(아래 "herdr-plus 와 플러그인").
> 터미널과 설정은 공식 앱과 같이 쓰고, 공식 앱으로 돌아가려면 `herdr-plus official` 을 실행합니다.

**4. 중간에 두 번 손이 갑니다.** 이미 있는 것은 건너뛰므로 둘 다 안 나올 수도 있습니다.
- Command Line Tools 설치 창이 뜨면 '설치'를 누릅니다(몇 분 걸립니다).
- Homebrew 가 암호를 물으면 이 맥의 로그인 암호를 넣습니다(입력해도 화면에 안 보입니다).

나머지(Homebrew, Node, bun, 공식 Herdr 앱, Claude Code, 고른 도구, 레이아웃)는 알아서 설치합니다.
끝나면 Herdr 안의 터미널에서 `claude` 를 실행해 로그인하면 됩니다.

### 묻지 않고 고르기

```sh
bash bootstrap.sh --tools office,excalidraw    # browser, office, excalidraw 중 쉼표로. all = 전부
bash bootstrap.sh --dry-run                    # 무엇을 할지만 보고 아무것도 바꾸지 않음
```

## 처음 써 보기

명령어를 외울 필요는 없습니다. 도구마다 Claude 가 쓰는 스킬이 같이 깔려서, Claude 에게 말로 부탁하면 됩니다.

- **Herdr Office**
  - "방금 만든 보고서 띄워 줘", "다운로드 폴더의 제안서.pdf 열어 줘": 대화 오른쪽 패널에 열립니다.
  - 문서에서 글을 드래그해 고른 채 "이거 더 짧게 고쳐 줘": Claude 가 고른 글과 그 자리를 보고 고칩니다.
  - "결론이 어디 있어?": Claude 가 문서 위의 그 자리를 짚어 줍니다.
- **Herdr Excalidraw**
  - "이 프로젝트 구조를 그림으로 그려 줘": 그림이 Office 패널에 뜹니다. 상자를 옮기거나 선을 그어 고친 뒤
    "내가 고친 대로 정리해 줘"라고 하면 이어서 고칩니다.
- **Herdr Browser**
  - "브라우저에서 ○○ 사이트 열어서 요금표 정리해 줘": Claude 가 Herdr 안의 브라우저에서 열고 읽습니다.
  - 보고 있는 페이지에서 "이 페이지 요약해 줘", 유튜브를 보다가 "지금 나오는 내용 정리해 줘".
  - 로그인이 풀린 사이트가 있으면 "Chrome 로그인 가져와 줘". 처음에는 키체인 창이 뜨니 '허용'을 누르세요.

## 재우기·깨우기

Claude 세션을 여러 개 띄워 두면 메모리를 많이 씁니다. 당장 안 쓰는 세션은 재워 두세요.

- **재우기:** 사이드바에서 스페이스 이름 앞의 아바타(글자가 든 색 사각형)를 누르면 그 스페이스의 Claude 가 꺼지고
  메모리가 돌아옵니다. 대화 기록은 그대로 남습니다.
- **잠든 모습:** 아바타가 흐려지고 모서리에 `z` 가 붙습니다. 재운 스페이스는 목록 맨 아래 "잠자는 스페이스 N" 한 줄로
  접힙니다. 그 줄을 누르면 펴집니다.
- **깨우기:** 잠든 아바타를 다시 누르면 하던 대화를 이어서 Claude 가 켜집니다(`claude --resume`). 스페이스도 원래 자리로 돌아갑니다.
- **걱정하지 않아도 되는 것:** 일하는 중이거나 내 승인을 기다리는 Claude 는 눌러도 끄지 않습니다. 끝나면 몇 개를 끄고
  몇 개를 건너뛰었는지 알림이 뜹니다.
- 맥을 다시 켜도 끊긴 Claude 세션은 알아서 이어서 켜집니다.

## 문제가 생기면

Herdr 안의 Claude 에게 그대로 말해 보세요. "Excalidraw 그림이 패널에 안 떠, 고쳐 줘"처럼 무엇이 안 되는지 말하면
Claude 가 설치된 도구와 기록을 살펴보고 해결해 줍니다.

## 업데이트

```sh
bash ~/.local/share/herdr-tools/herdr-setup/bootstrap.sh
```

처음에 고른 도구만 새 판으로 받습니다. 고른 것을 바꾸려면 `--tools` 를 붙입니다(예: `--tools all`).
이미 깔린 도구를 빼도 지우지는 않습니다. 지우려면:
- Herdr Browser·Herdr Office·Herdr Excalidraw: `bash ~/.local/share/herdr-tools/<도구>/install.sh --uninstall`
- herdr-plus: `herdr-plus official` 로 공식 앱으로 돌아간 뒤 `~/Applications/herdr-plus.app` 을 휴지통에

## 설치되는 것

| 도구 | 하는 일 | 필요한 것 |
|---|---|---|
| herdr-plus | 공식 Herdr 에 플러그인 자리를 더한 비공식 빌드(아래 "herdr-plus 와 플러그인"). 도구를 하나라도 고르면 같이 깔립니다 | 공식 Herdr(자동 설치) |
| Herdr Browser | Herdr 안에서 쓰는 브라우저, `herdr-browser`·`herdr-youtube` 명령과 Claude 스킬 | |
| Herdr Office | 대화 옆 문서 패널, `office` 명령과 스킬 | Node 22 이상(자동 설치) |
| Herdr Excalidraw | 그림을 같이 그리는 `excal` 명령과 스킬. 그림은 Office 패널에 뜹니다 | bun(자동 설치). 그림을 패널에서 보고 손으로 그리려면 Office |
| 기본 설정(항상) | 사이드바·탭바 모드, 세션 복구, 레이아웃, 단축키 | |

## herdr-plus 와 플러그인

Herdr 의 모드(사이드바·패널 같은 화면 확장)는 Herdr 가 주는 부품(글, 상자, 목록, 그림)으로만 화면을 그립니다.
그래서 공식 Herdr 안에서는 웹 페이지처럼 브라우저 엔진이 그려야 하는 화면을 띄울 수 없습니다.

**herdr-plus** 는 공식 Herdr 에 **플러그인을 끼울 자리**를 더해 다시 빌드한 앱입니다. 플러그인은 맥에 들어 있는 화면 부품
(웹 페이지는 Safari 와 같은 WebKit)으로 그린 화면을 Herdr 패널 안에 넣어 줍니다.

![herdr-plus, 플러그인, 도구가 이어지는 모습](images/excalidraw-drawing.png)
*Herdr Excalidraw 로 Claude 에게 그려 달라고 한 그림입니다.*

- 그 밖의 화면·단축키·설정·모드는 공식 앱과 같습니다. 설정 폴더도 공식 앱과 같이 씁니다.
- 터미널은 공식 Herdr 의 터미널 서버가 그대로 들고 있어서, herdr-plus 와 공식 앱을 오가도 열린 터미널과 Claude 세션이 이어집니다.
- 공식 앱이 먼저 깔려 있어야 합니다(설치가 알아서 깝니다). 둘을 동시에 띄우지는 않습니다: `herdr-plus` 는 공식 창을 닫고 열리고,
  `herdr-plus official` 은 공식 앱으로 돌아갑니다.
- 플러그인 말고 더한 것: 패널 하나를 창 전체로 키웠다 되돌리기(Office 에서 책을 크게 볼 때), 모드 화면 그리기가 잠깐 늦어
  끊기면 경고 대신 다시 그리기.

**플러그인**

| 플러그인 | 같이 깔리는 도구 | 하는 일 | 공식 앱으로 돌아가면(`herdr-plus official`) |
|---|---|---|---|
| herdr-browser | Herdr Browser | Herdr 안에서 쓰는 브라우저. 탭, 주소창, 다운로드, 로그인 유지. Claude 가 `herdr-browser` 명령으로 페이지를 열고 읽고 누르고 입력합니다 | Herdr Browser 를 쓸 수 없습니다 |
| herdr-page | Herdr Office | Office 패널 안에서 웹 페이지, HTML 파일, Excalidraw 그림을 보여 줍니다. Excalidraw 그림을 손으로 그리고 고치는 화면도 이것입니다 | 그 파일은 패널에 "웹 페이지를 보여 줄 수 없어요"라고 뜹니다. PDF·한글·오피스 문서·마크다운·EPUB 은 그대로 열립니다 |

- herdr-page 는 Office 를 설치할 때 그 맥에서 빌드합니다.
- Herdr Excalidraw 의 `excal` 명령(Claude 가 그림을 읽고 그리고 PNG 로 보는 것)은 공식 앱에서도 돕니다.
  사람이 그림을 패널에서 보고 손으로 그리는 데만 herdr-plus 가 필요합니다.

## 내 맘대로 고쳐 쓰기

- 업데이트해도 남는 것: Herdr 설정·테마·단축키(설치는 없는 키만 더함), 손으로 바꾼 레이아웃, 모드 설정, 직접 만든 모드·스킬·CLAUDE.md.
- 설치된 도구 폴더(`~/.local/share/herdr-tools/<도구>`) 안의 파일을 직접 고치면 다음 업데이트에 새 판으로 바뀝니다.
  모드를 고쳐 쓰려면 복제해서 다른 이름으로 쓰세요(`herdr-app do mod.clone`).

## 고마운 곳

- **[이음오피스(IeumOffice)](https://ieumoffice.com)** ([pblsketch/ieumoffice](https://github.com/pblsketch/ieumoffice)):
  워드·엑셀·파워포인트·PDF·한글을 한 창에서 열고 고치는 무료 오픈소스 오피스입니다. Herdr Office 는 이음오피스를 많이 참고했고,
  슬라이드 엔진과 문서 검사 코드를 가져와 Herdr 안에서 돌도록 옮겼습니다. AI 와 같이 문서를 다루는 오피스가 궁금하다면 꼭 써 보세요.
  이음오피스는 Mainfunc, Inc. 의 [GenOffice](https://github.com/genspark-ai/genoffice) 를 바탕으로 만들어졌습니다(둘 다 Apache-2.0).
- **[Herdr](https://herdr.dev)**: 모든 도구가 그 위에서 돕니다. herdr-plus 는 Herdr(Apache-2.0)를 다시 빌드한 것입니다.
- **[Better Files](https://github.com/munza/herdr-mods)** (Apache-2.0): Herdr Office 의 파일 목록과 뼈대가 여기서 왔습니다.
- **[Excalidraw](https://excalidraw.com)** (MIT): Herdr Excalidraw 가 그대로 씁니다. 그리기 요령은 [excalidraw-mcp](https://github.com/excalidraw/excalidraw-mcp)(MIT)의 안내를 따랐습니다.
- 쓴 코드와 라이선스는 각 묶음의 NOTICE, THIRD-PARTY-NOTICES 에 모두 적혀 있습니다.

## 알아 둘 것

- **herdr-plus 는 공식 Herdr 가 아닙니다.** Herdr 를 바탕으로 몇 가지를 고쳐 다시 빌드한 것이고, Herdr 팀이 만들거나
  지원하지 않습니다. Apple 공증을 받았습니다. 공식 앱으로 돌아가려면 `herdr-plus official`.
- **플러그인은 앱과 같은 권한으로 돕니다.** herdr-plus 는 `~/.config/herdr-app/native-plugins/` 의 플러그인을 서명 확인 없이 읽습니다
  (각 맥에서 빌드하는 플러그인이 있어서). 여기서 깐 것 말고 믿을 수 없는 플러그인은 넣지 마세요.
- 각 묶음 안에 라이선스와 고지(LICENSE, NOTICE, THIRD-PARTY-NOTICES)가 들어 있습니다. herdr-plus 묶음에는 원본에서 바꾼
  내용(CHANGES.patch)도 들어 있습니다.
- 릴리스 `current` 의 `<이름>.version` 이 지금 설치되는 판입니다. 도구마다 최근 몇 판의 묶음이 릴리스로 남아 있습니다.
