# herdr-tools

[Herdr](https://herdr.dev) 위에서 Claude Code 와 함께 쓰는 도구 묶음의 **설치 파일**을 두는 곳입니다.
여기에는 완성본(릴리스 파일)만 있고, 소스 코드는 없습니다.

## 설치 (Apple silicon 맥)

터미널에서 한 줄:

```sh
curl -fsSLO https://github.com/wisgraph/herdr-tools/releases/download/current/bootstrap.sh && bash bootstrap.sh
```

- GitHub 계정이나 로그인은 필요 없습니다.
- 필요한 것(Command Line Tools, Homebrew, Node, bun, 공식 Herdr 앱, Claude Code)이 없으면 먼저 설치하고, 이미 있는 것은 건너뜁니다.
- 중간에 할 일은 Command Line Tools 설치 창의 '설치'와 Homebrew 가 묻는 이 맥의 암호뿐입니다.
- 무엇을 할지만 보려면 `bash bootstrap.sh --dry-run`.
- **업데이트:** `bash ~/.local/share/herdr-tools/herdr-setup/bootstrap.sh`

## 설치되는 것

| 도구 | 하는 일 |
|---|---|
| herdr-plus | Herdr 앱의 비공식 빌드(아래 참고). 브라우저·문서 칸 같은 네이티브 플러그인을 씁니다 |
| 허더 브라우저 | Herdr 안의 브라우저 칸, `herdr-browser`·`herdr-youtube` 명령과 Claude 스킬 |
| Herdr Office | 대화 옆 문서 칸(PDF, Word, Excel, PowerPoint, 한글, EPUB, Markdown, 그림), `office` 명령과 스킬 |
| 허더 엑스칼리드로 | 그림을 같이 그리는 `excal` 명령과 스킬 |
| herdr-setup | 사이드바·탭바 모드, 세션 복구 스크립트, 레이아웃, 단축키 |

## 알아 둘 것

- **herdr-plus 는 공식 Herdr 가 아닙니다.** Herdr 를 바탕으로 몇 가지를 고쳐 다시 빌드한 것이고, Herdr 팀이 만들거나
  지원하지 않습니다. Apple 공증을 받았습니다. 공식 앱으로 돌아가려면 `herdr-plus official`.
- 각 묶음 안에 라이선스와 고지(LICENSE, NOTICE, THIRD-PARTY-NOTICES)가 들어 있습니다. herdr-plus 묶음에는 원본에서 바꾼
  내용(CHANGES.patch)도 들어 있습니다.
- 릴리스 `current` 의 `<이름>.version` 이 지금 설치되는 판입니다. 도구마다 최근 몇 판의 묶음이 릴리스로 남아 있습니다.
