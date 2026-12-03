# [Antigravity 입문 5강] MCP 서버 연동과 실전 활용법: `kordoc` 설치부터 활용까지

지난 4강에서는 규칙(Rules)과 스킬(Skills)로 에이전트의 말투와 작업 순서를 맞추는 방법을 다루었습니다. 하지만 에이전트가 내 PC의 파일과 터미널만 다룰 수 있다면 할 수 있는 일이 제한됩니다. 아래아한글(`.hwp`, `.hwpx`) 문서를 읽거나, 블로그에 글을 올리거나, 외부 데이터베이스를 조회하려면 그에 맞는 도구를 연결해 주어야 합니다.

이때 쓰는 표준 연결 방식이 **MCP(Model Context Protocol)**입니다. 이번 5강에서는 Antigravity에 MCP 서버를 연결하는 원리를 살펴보고, 한국 직장인과 개발자에게 유용한 **`kordoc`**([chrisryugj/kordoc](https://github.com/chrisryugj/kordoc)) MCP 서버를 실제로 설치해 연동하는 과정을 정리합니다.

---

## 1. MCP 서버란 무엇인가요?

MCP는 AI 에이전트가 외부 프로그램이나 서비스와 소통할 때 쓰는 공통 규약입니다. USB 단자에 마우스나 프린터를 꽂으면 바로 쓸 수 있듯, MCP를 지원하는 도구를 설정 파일에 한 번만 등록해 두면 Antigravity가 그 도구의 기능을 자기 기능처럼 꺼내 씁니다.

Antigravity에서 MCP 설정을 관리하는 파일은 아래 경로에 있습니다.

- **전역 MCP 설정 파일**: `~/.gemini/config/mcp_config.json` (또는 심볼릭 링크 `~/.gemini/antigravity/mcp_config.json`)

이 파일의 `mcpServers` 항목에 실행할 명령어(`command`)와 인자(`args`)를 적어두면, Antigravity가 켜질 때 해당 MCP 서버를 함께 띄워 도구 목록을 불러옵니다.

---

## 2. MCP 서버를 연결하는 2가지 방식

MCP 서버는 배포 형태에 따라 크게 두 가지 방식으로 등록합니다.

| 방식 | 특징 | `mcp_config.json` 설정 예시 |
| :--- | :--- | :--- |
| **패키지 실행형 (`npx` / `uvx`)** | npm이나 PyPI에 올라온 도구를 별도 클론 없이 바로 실행 | `"command": "npx"`, `"args": ["-y", "kordoc", "mcp"]` |
| **로컬 스크립트형** | GitHub에서 직접 내려받아 `.venv` 등에 설치한 서버 실행 | `"command": "/경로/.venv/bin/python"`, `"args": ["/경로/server.py"]` |

npm에 등록된 `kordoc`은 **패키지 실행형(`npx`)**을 지원하므로, 저장소를 따로 클론하거나 파이썬 가상환경을 만들지 않아도 설정 파일 몇 줄만으로 바로 붙일 수 있습니다.

---

## 3. 실전 설치: `kordoc` MCP 서버 연결하기

`kordoc`은 HWP 3.x·5.x, HWPX, PDF, DOCX, XLSX, PPTX, 이미지 파일을 Markdown과 구조화 데이터로 바꾸고, 반대로 Markdown에서 HWPX·HWP 공문서를 만들어 주는 도구입니다. MCP 서버로 연결하면 파싱·비교·생성·검수 등 22개 도구를 Antigravity 안에서 바로 쓸 수 있습니다.

### 3.1 사전 준비: Node.js 버전 확인
`kordoc`은 **Node.js 20 이상**이 필요합니다. 터미널을 열어 버전을 먼저 확인합니다.

```bash
node -v
```

`v20.0.0` 이상(예: `v22.x`, `v24.x`)이 출력되면 준비된 것입니다.

### 3.2 방법 A: 자동 설정 명령어로 등록하기
가장 간단한 방법은 `kordoc`이 제공하는 설치 명령어를 실행하는 것입니다. 터미널에 아래 명령어를 입력하면 PC에 설치된 AI 클라이언트를 찾아 MCP 설정을 자동으로 추가합니다.

```bash
npx -y kordoc setup
```

### 3.3 방법 B: `mcp_config.json`에 수동 등록하기
자동 등록이 잡히지 않거나 기존 설정을 직접 관리하고 싶다면 `~/.gemini/config/mcp_config.json` 파일을 열어 `kordoc` 항목을 추가합니다.

```json
{
  "mcpServers": {
    "kordoc": {
      "command": "npx",
      "args": [
        "-y",
        "kordoc",
        "mcp"
      ]
    }
  }
}
```

이미 `notebooklm` 등 다른 MCP 서버가 등록되어 있다면 기존 항목 아래에 쉼표(`,`)로 이어서 `"kordoc": { ... }` 블록만 추가하면 됩니다.

### 3.4 Antigravity 재시작 및 연결 확인
설정을 저장한 뒤에는 **Antigravity를 완전히 종료했다가 다시 실행**해야 새 MCP 서버를 읽습니다. 다시 켠 뒤 채팅창에 `@`를 입력해 목록에 `kordoc`이 뜨거나, 설정의 MCP 목록에 `kordoc` 도구가 보이면 연결에 성공한 것입니다.

---

## 4. 실전 활용 예시

`kordoc` MCP가 연결되면 채팅창에서 파일만 짚어 주고 문서 작업을 시킬 수 있습니다.

### 4.1 한글(`.hwp`, `.hwpx`) 문서를 Markdown으로 읽기
```text
@kordoc 이 폴더에 있는 공고문.hwp 파일을 읽어서 핵심 일정과 지원 자격을 요약해 줘.
```
에이전트가 `kordoc`의 파싱 도구를 호출해 표 구조와 본문을 깔끔한 Markdown으로 바꾼 뒤 내용을 정리해 줍니다.

### 4.2 Markdown 보고서를 HWPX 공문서로 만들기
```text
@kordoc 방금 작성한 @report.md 내용을 공문서 보고서 양식에 맞춰 report.hwpx 파일로 만들어 줘.
```

---

## 5. MCP 연동 시 자주 막히는 점과 주의사항

1. **JSON 문법 오류**: `mcp_config.json`에 마지막 쉼표(trailing comma)가 들어가거나 따옴표가 빠지면 전체 MCP 서버가 로드되지 않습니다. 편집 후 JSON 형식이 맞는지 꼭 확인합니다.
2. **명령어 경로(`PATH`) 문제**: macOS나 Linux에서 `nvm` 등으로 Node.js를 설치했다면 GUI 앱이 `npx` 경로를 못 찾을 수 있습니다. 이때는 터미널에서 `which npx`로 나온 전체 경로(예: `/Users/사용자/.nvm/versions/node/v24.x.x/bin/npx`)를 `"command"`에 적어 줍니다.
3. **인증 파일 보안**: 외부 API를 쓰는 MCP 서버(`.env`, `client_secret.json`, `token.json` 등)를 함께 쓸 때는 인증 정보가 프로젝트 Git 저장소에 실수로 커밋되지 않도록 `.gitignore`에 반드시 제외해 두어야 합니다.

---

## 6. 맺음말 및 다음 강좌 예고

이번 5강에서는 MCP 서버의 동작 원리와 `mcp_config.json` 설정 구조, 그리고 `kordoc`을 예로 들어 실제 MCP 서버를 설치하고 활용하는 방법까지 정리했습니다. 필요한 도구를 MCP로 하나씩 연결해 두면 Antigravity 안에서 문서 작성부터 배포, 공문서 변환까지 끊김 없이 이어갈 수 있습니다.

다음 **[Antigravity 입문 6강]**에서는 지금까지 배운 슬래시 명령어, `@` 멘션, 규칙·스킬, MCP 도구를 한데 묶어 **실전 업무 자동화 파이프라인을 구성하는 방법**을 다룹니다.
