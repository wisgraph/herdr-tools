# herdr-tools

[Herdr](https://herdr.dev) 위에서 Claude Code 와 함께 쓰는 도구 묶음의 **설치 파일**을 두는 곳입니다.
여기에는 완성본(릴리스 파일)만 있고, 소스 코드는 없습니다. GitHub 계정이나 로그인 없이 설치할 수 있습니다.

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
     1) herdr-plus          Herdr 앱 비공식 빌드 (브라우저 칸에 필요, 고르지 않으면 공식 Herdr 를 씀)
     2) 허더 브라우저       Herdr 안의 브라우저 칸 (1번이 같이 깔림)
     3) Herdr Office        대화 옆 문서 칸 (PDF, 오피스 문서, 한글, EPUB, 마크다운)
     4) 허더 엑스칼리드로   그림 같이 그리기
   번호: 3 4
```

**4. 중간에 두 번 손이 갑니다.** 이미 있는 것은 건너뛰므로 둘 다 안 나올 수도 있습니다.
- Command Line Tools 설치 창이 뜨면 '설치'를 누릅니다(몇 분 걸립니다).
- Homebrew 가 암호를 물으면 이 맥의 로그인 암호를 넣습니다(입력해도 화면에 안 보입니다).

나머지(Homebrew, Node, bun, 공식 Herdr 앱, Claude Code, 고른 도구, 레이아웃)는 알아서 설치합니다.
끝나면 Herdr 안의 터미널에서 `claude` 를 실행해 로그인하면 됩니다.

### 묻지 않고 고르기

```sh
bash bootstrap.sh --tools office,excalidraw    # plus, browser, office, excalidraw 중 쉼표로. all = 전부
bash bootstrap.sh --dry-run                    # 무엇을 할지만 보고 아무것도 바꾸지 않음
```

## 업데이트

```sh
bash ~/.local/share/herdr-tools/herdr-setup/bootstrap.sh
```

처음에 고른 도구만 새 판으로 받습니다. 고른 것을 바꾸려면 `--tools` 를 붙입니다(예: `--tools all`).
이미 깔린 도구를 빼도 지우지는 않습니다. 지우려면:
- 허더 브라우저·Herdr Office·허더 엑스칼리드로: `bash ~/.local/share/herdr-tools/<도구>/install.sh --uninstall`
- herdr-plus: `herdr-plus official` 로 공식 앱으로 돌아간 뒤 `~/Applications/herdr-plus.app` 을 휴지통에

## 설치되는 것

| 도구 | 하는 일 | 필요한 것 |
|---|---|---|
| herdr-plus | Herdr 앱의 비공식 빌드(아래 참고). 브라우저 칸·웹 페이지 보기 같은 네이티브 플러그인을 씁니다 | |
| 허더 브라우저 | Herdr 안의 브라우저 칸, `herdr-browser`·`herdr-youtube` 명령과 Claude 스킬 | herdr-plus |
| Herdr Office | 대화 옆 문서 칸, `office` 명령과 스킬 | Node 22 이상(자동 설치). 웹 페이지·그림 보기는 herdr-plus |
| 허더 엑스칼리드로 | 그림을 같이 그리는 `excal` 명령과 스킬. 그림은 Office 칸에 뜹니다 | bun(자동 설치), Office 를 같이 쓰면 좋음 |
| 기본 설정(항상) | 사이드바·탭바 모드, 세션 복구, 레이아웃, 단축키 | |

## 내 맘대로 고쳐 쓰기

- 업데이트해도 남는 것: Herdr 설정·테마·단축키(설치는 없는 키만 더함), 손으로 바꾼 레이아웃, 모드 설정, 직접 만든 모드·스킬·CLAUDE.md.
- 설치된 도구 폴더(`~/.local/share/herdr-tools/<도구>`) 안의 파일을 직접 고치면 다음 업데이트에 새 판으로 바뀝니다.
  모드를 고쳐 쓰려면 복제해서 다른 이름으로 쓰세요(`herdr-app do mod.clone`).

## 알아 둘 것

- **herdr-plus 는 공식 Herdr 가 아닙니다.** Herdr 를 바탕으로 몇 가지를 고쳐 다시 빌드한 것이고, Herdr 팀이 만들거나
  지원하지 않습니다. Apple 공증을 받았습니다. 공식 앱으로 돌아가려면 `herdr-plus official`.
- 각 묶음 안에 라이선스와 고지(LICENSE, NOTICE, THIRD-PARTY-NOTICES)가 들어 있습니다. herdr-plus 묶음에는 원본에서 바꾼
  내용(CHANGES.patch)도 들어 있습니다.
- 릴리스 `current` 의 `<이름>.version` 이 지금 설치되는 판입니다. 도구마다 최근 몇 판의 묶음이 릴리스로 남아 있습니다.
