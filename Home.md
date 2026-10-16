# ChaeWooMi (채용도우미, 채우미)

채용공고를 열면 그 회사에 **1년 안에 지원했는지** 바로 알려 주고, 이력서 · 자기소개서 작성은 **이미 열어 둔 Claude Code 세션**에 맡기는 macOS 플로팅 앱입니다. 자체 DB 없이 지원 정보 폴더(Markdown)를 읽어 상태를 계산합니다.

> 🚧 **0단계(기술 확인) 완료 시점의 문서입니다.** 1단계(재지원 주의 표시) 이후 기능은 개발하면서 보완합니다.

| 링크 | 설명 |
| --- | --- |
| [저장소 README](https://github.com/im-pine/ChaeWooMi#readme) | 개요 · 실행 방법 |
| [Figma 디자인](https://www.figma.com/design/SpgiYJtfH7M43NYAjScXI7) | 화면 시안 |
| [FigJam 플로우](https://www.figma.com/board/dX4iTL91bLhw1wFU42lLVt) | 사용자 · 시스템 흐름 |

## 목차

| 그룹 | 페이지 | 내용 |
| --- | --- | --- |
| ⚙️ BackEnd | [Architecture](%E2%9A%99%EF%B8%8F-BackEnd%E2%80%90Architecture) | 앱 · Core · 호스트 · 확장의 연결 구조, 볼트 읽기 · 쓰기 범위 |
| ⚙️ BackEnd | [Session Relay](%E2%9A%99%EF%B8%8F-BackEnd%E2%80%90Session-Relay) | 중계 세션 + 세션 간 메시지로 역할 세션에 요청 · 회신 |
| ✅ Testing | [Testing](%E2%9C%85-Testing) | 테스트 도구 · 범위 · 0단계 실측 |

## 0단계 기능 (기술 확인)

| 영역 | 기능 ID | 상태 |
| --- | --- | --- |
| 플로팅 패널 | APP-001 | 런처 표시 (카드는 1단계) |
| 볼트 · 12.0 | MAT-001 · SET-001 | 볼트 경로 지정, 12.0 표 읽기 |
| 세션 연동 | AGT-001 · AGT-002 · AGT-004 · SET-003 | 역할 세션 3종, 중계 전달 · 회신, 꺼짐 감지 |
| 브라우저 연결 | WEB-001 · SET-005 · SEC-001 · SEC-002 | Native Messaging, 지정 도메인 권한, 민감 정보 거르기 |
| 안전 · 점검 | SEC-005 · AGT-009 · SET-006 | 앱 쓰기 범위, 단일 문서 잠금, 설정 점검 |
