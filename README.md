# 🚀 시니어 직장인의 AI 탐구기: 구글 Antigravity 2.0 완벽 실전 가이드

<a id="top"></a>

![Last Commit](https://img.shields.io/github/last-commit/gilson0516/antigravity-guide?style=flat-square)
![Posts](https://img.shields.io/badge/연재-6편-2ea44f?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
![Antigravity](https://img.shields.io/badge/Antigravity-2.0-4285F4?style=flat-square)

> **"에이전트가 스스로 계획하고, 코딩하고, 검증하는 시대 — 내 컴퓨터 옆자리에 든든한 AI 개발 파트너를 두어 보세요!"**  
> 본 블로그는 Google I/O 2026에서 새롭게 공개된 통합 에이전트 개발 플랫폼 **구글 안티그래비티(Antigravity) 2.0**의 설치부터 데스크톱 앱·IDE·CLI 3종 세트 연동, 핵심 슬래시 명령어 활용, 자율 무인 실행 및 실무 자동화까지 단계별로 정리한 실전 연재 시리즈입니다.
>
> 🆕 **최신 업데이트 (2026-12-03)**: **[6강]** [`kordoc` 스킬 설치 방법과 스킬·MCP의 차이점 정리](guide06.md)가 공개되었습니다.

**바로가기**: [⚡ 빠른 시작](#quick-start) · [📊 시리즈 한눈에 보기](#overview) · [📚 전체 연재 목차](#toc) · [🗓️ 최근 업데이트](#changelog)

---

<a id="quick-start"></a>

## ⚡ 3단계 빠른 시작

| 단계 | 할 일 | 바로 가기 | 완료 기준 |
| :---: | :--- | :--- | :--- |
| **1** | 3종 세트 역할 이해 및 런타임 준비 | [1강 §1~§2](guide01.md#1-도구-이해-왜-3종-세트를-모두-설치해야-하는가) | Node.js LTS 및 Python 환경이 준비되었다 |
| **2** | 데스크톱 앱 · IDE · CLI 설치 | [1강 §3~§5](guide01.md#3-1단계-antigravity-20-데스크톱-앱-설치-및-첫-세팅) | 충돌 없이 3종 도구가 모두 정상 실행된다 |
| **3** | 듀얼 웰딩 워크플로우 구성 | [1강 §6](guide01.md#6-실전-검증-3종-세트-연동-점검과-듀얼-웰딩-워크플로우) | 데스크톱 앱과 IDE, CLI가 한 작업 폴더에서 연동된다 |

---

<a id="overview"></a>

## 📊 시리즈 한눈에 보기

| 구분 | 내용 |
| :--- | :--- |
| **연재 현황** | **6편** 공개 (지속 연재 중) |
| **주요 도구** | Antigravity 2.0 데스크톱 앱, Antigravity IDE, Antigravity CLI (`agy`) |
| **핵심 주제** | ① 3종 세트 환경 구축 ② 슬래시 명령어 마스터 ③ 자율 무인 실행 & 자동화 ④ 실전 프로젝트 개발 |
| **업데이트 기준** | 2026년 12월 3일 |

```mermaid
flowchart LR
    A["🌱 1강: 환경 구축<br/>3종 세트 설치 & 연동"] --> B["⚡ 2강: 슬래시 명령어<br/>/grill-me · /goal · /browser · /schedule"]
    B --> C["🎯 3강: 컨텍스트 활용<br/>@ 멘션 & 컨텍스트 엔지니어링"]
    C --> D["🧩 4강: 규칙과 스킬<br/>Rules & Skills 활용법"]
    D --> E["🔌 5강: MCP 연동<br/>kordoc 설치 & 실전 활용"]
    E --> F["⚖️ 6강: 스킬 vs MCP<br/>kordoc 스킬 설치 & 선택 기준"]
    F --> G["🚀 7강: 파이프라인<br/>실전 업무 자동화 구성 (예정)"]
```

---

<a id="toc"></a>

## 📚 전체 연재 목차

### Part 1. 기초 입문 & 환경 구축

| 회차 | 제목 | 핵심 내용 | 상태 |
| :---: | :--- | :--- | :---: |
| **1강** | [Antigravity 2.0, IDE, CLI 3종 세트 설치 및 환경 구축 완벽 가이드](guide01.md) | 4대 서피스 이해, 데스크톱·IDE·CLI 설치, `app.asar` 충돌 우회, PATH 설정, 듀얼 웰딩 워크플로우 | ✅ 공개 |
| **2강** | [실전 바이브 코딩을 위한 핵심 슬래시 명령어 마스터하기](guide02.md) | `/grill-me`, `/plan`, `/goal`, `/browser`, `/schedule`, `/compact` 활용법 및 4단계 워크플로우 | ✅ 공개 |
| **3강** | [`@` 멘션 활용법과 컨텍스트 엔지니어링](guide03.md) | 파일·폴더·터미널·이전 대화·MCP 도구 지정 및 컨텍스트 관리 4가지 원칙 | ✅ 공개 |
| **4강** | [반복 지시를 줄이는 규칙(Rules)과 스킬(Skills) 활용법](guide04.md) | `GEMINI.md`/`AGENTS.md` 규칙 작성, 점진적 공개 스킬(`SKILL.md`) 제작 및 우선순위 | ✅ 공개 |
| **5강** | [MCP 서버 연동과 실전 활용법: `kordoc` 설치부터 활용까지](guide05.md) | `mcp_config.json` 구조, `npx`·로컬 MCP 방식, `kordoc` 실제 설치 및 HWP/HWPX 활용 | ✅ 공개 |
| **6강** | [`kordoc` 스킬 설치 방법과 스킬·MCP의 차이점 정리](guide06.md) | CLI 지침서(스킬) vs 전용 서버(MCP) 차이 비교, `kordoc` 스킬 설치 및 상황별 선택 기준 | ✅ 공개 |
| **7강** | 실전 업무 자동화 파이프라인 구성하기 | 슬래시 명령어·`@` 멘션·규칙·스킬·MCP를 묶어 실전 워크플로우 완성하기 | 🔜 예정 |

> 💡 새로운 강좌가 추가될 때마다 이 목차와 상단 배지가 업데이트됩니다.

---

<a id="changelog"></a>

## 🗓️ 최근 업데이트

- **2026-12-03**: [6강 — `kordoc` 스킬 설치 방법과 스킬·MCP의 차이점 정리](guide06.md) 게시
- **2026-12-03**: [5강 — MCP 서버 연동과 실전 활용법: `kordoc` 설치부터 활용까지](guide05.md) 게시
- **2026-12-03**: [4강 — 반복 지시를 줄이는 규칙(Rules)과 스킬(Skills) 활용법](guide04.md) 게시
- **2026-12-03**: [3강 — `@` 멘션 활용법과 컨텍스트 엔지니어링](guide03.md) 게시
- **2026-12-03**: [2강 — 실전 바이브 코딩을 위한 핵심 슬래시 명령어 마스터하기](guide02.md) 게시 및 1강 문체 다듬기 반영
- **2026-12-03**: 저장소 개설 및 [1강 — Antigravity 2.0, IDE, CLI 3종 세트 설치 및 환경 구축 완벽 가이드](guide01.md) 게시

---

[⬆️ 맨 위로 이동](#top)
