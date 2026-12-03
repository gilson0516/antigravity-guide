---
name: blog-publish
description: 작성한 강좌 마크다운 파일(guideXX.md)을 humanizer-kr 기준으로 다듬고, README.md 목차를 갱신해 GitHub와 Blogger에 동시에 게시할 때 사용합니다.
---

# 블로그 원고 다듬기 및 동시 배포 절차 (`blog-publish`)

사용자가 강좌 마크다운 파일(예: `guide08.md`)의 게시 또는 업데이트를 요청하면 아래 4단계를 순서대로 실행합니다.

## 1. 문체 다듬기 (`humanizer-kr`)
- 대상 파일(`guideXX.md`)을 읽고 `humanizer-kr` 스킬(`/Users/gilson/.gemini/config/skills/humanizer-kr/SKILL.md`) 기준에 따라 AI 투·과장 표현·번역투를 정리합니다.
- 모든 명령어, 파일 경로, UI 메뉴명, 단축키, 슬래시 명령어 등 사실관계는 원문 그대로 유지합니다.
- 가능하면 `audit_korean_text.py`로 문체를 점검해 의미 누락이나 어색한 표현이 없는지 확인합니다.

## 2. `README.md` 연재 목차 업데이트
`/Volumes/jgleeSSD/Antigravity/guide/README.md`에서 아래 항목을 새 강좌에 맞게 갱신합니다.
- 상단 연재 편수 배지 (`연재-N편`)
- 최신 업데이트 배너 (`🆕 최신 업데이트`)
- `시리즈 한눈에 보기` 테이블의 `연재 현황` 편수
- Mermaid 흐름도 (`flowchart LR`)에 새 강좌 및 다음 예정 강좌 반영
- `전체 연재 목차` 테이블에 새 강좌(`✅ 공개`) 및 다음 강좌(`🔜 예정`) 반영
- `최근 업데이트` 목록 최상단에 새 게시 내역 추가

## 3. GitHub 저장소 동기화
- 프로젝트 루트(`/Volumes/jgleeSSD/Antigravity/guide`)에서 수정된 `guideXX.md`와 `README.md`를 스테이징(`git add`)합니다.
- 의미 있는 커밋 메시지로 커밋한 뒤 `git push origin main`으로 `gilson0516/antigravity-guide` 저장소에 푸시합니다.

## 4. Blogger HTML 변환 및 발행 (`blogger-cli-mcp`)
- `guideXX.md`의 첫 줄 `# 제목`은 `post_to_blogger` / `update_blogger_post`의 `title` 파라미터로 분리합니다.
- 본문 마크다운을 Blogger 기본 테마에서도 깨지지 않도록 표(`<table>`), 인용문(`<blockquote>`), 코드 블록(`<pre><code>`)에 인라인 스타일이 적용된 HTML 파일로 변환해 scratch 경로에 저장합니다.
- `/Users/gilson/.gemini/mcp-servers/blogger-cli-mcp/post_history.json`을 확인해:
  - 신규 글이면 `blogger-cli-mcp`의 `post_to_blogger`(`status: "live"`, `target_blog: "default"`)로 발행합니다.
  - 이미 발행된 글의 수정이면 해당 `post_id`로 `update_blogger_post`를 호출해 업데이트합니다.

## 5. 최종 결과 보고
작업이 끝나면 아래 내용을 한국어로 간결하게 보고합니다.
- GitHub 커밋 해시 및 GitHub Pages 주소 (`https://gilson0516.github.io/antigravity-guide/`)
- Blogger 발행/업데이트된 게시물 제목, 라벨, `post_id`, 게시물 URL
