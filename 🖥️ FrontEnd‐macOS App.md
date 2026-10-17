채우미 앱은 메뉴바 · Dock · 화면 오른쪽 아래 플로팅 패널로 이루어진 macOS 앱입니다(Swift 6 · SwiftUI + AppKit). 브라우저 포커스를 뺏지 않는 비활성 패널에 런처 또는 카드를 보이고, 판단은 Core가 하고 앱은 표시만 합니다.

## 화면

| 화면 | 크기 (Figma 기준) | 언제 |
| --- | --- | --- |
| 런처 | 44px 원형 | 공고가 없을 때, 카드를 접었을 때, 지원 버튼이 카드 자리를 가릴 때 |
| 자동 카드 | 폭 220 | 지정 사이트 공고 — 회사명 · `재지원 주의`(최근 지원일 · 재지원 가능일) · 아이콘 3종 · 상세보기 |
| 상세 | 폭 220, 펼침 | 12.0 지원 기록 · 문서 상태 · 회사 폴더 · 산출물 열기 (작업 상태와 무관하게 항상) |
| 수동 카드 | 폭 170 | 회사명 추출 실패, Dock 우클릭 `플로팅 활성화` — 회사명 입력 · 조회 |
| 회사 선택 | 폭 280 | 후보가 여럿 · 확정 불가 — 후보(최근 지원일) + `새 회사로 추가` |
| 조회 불가 | 카드 안 | `조회 불가` + `다시 시도`, 원인 · 해결 방법은 툴팁 |
| 설정 창 | 460×640 | 볼트 · Claude Code 세션 · 브라우저 연결 · 설정 점검 |

## 패널 정책

| 항목 | 내용 |
| --- | --- |
| 비활성 플로팅 | `NSPanel` `.nonactivatingPanel` · `.floating`, 모든 데스크톱 · 전체 화면 위 |
| 키 입력 | 입력칸을 누를 때만 키 창 (`becomesKeyOnlyIfNeeded`) — 아이콘 클릭은 브라우저 입력 유지 |
| 위치 | 마우스가 있는 화면의 보이는 영역 오른쪽 아래, 여백 16. 드래그 이동 · 위치 기억 없음 |
| 크기 | 사이트와 무관하게 앱 기준. 내용이 바뀌면 다시 배치 |
| 파일 감시 | 볼트 FSEvents(0.5초 묶음) → 12.0 다시 읽고 마지막 조회 다시 |

## 아이콘 3종 (APP-012 · 013 · 017)

| 상태 | 표시 | 클릭 |
| --- | --- | --- |
| 시작 전 | 기본 | 세션 요청 (분석 · 이력서, 자기소개서는 문항 창부터) |
| 진행 중 | 작은 진행 표시 | 진행 상세 |
| 초안 있음 | 핑크 점 | 검토 모달 ([Document Review](%F0%9F%96%A5%EF%B8%8F-FrontEnd%E2%80%90Document-Review)) |
| 완료 | 초록 체크 | 결과 상세 — 새 작업 없음 |
| 실패 | 빨간 느낌표 | 사유 |
| 사용 불가 | 흐리게 | 사유 (회사 미확정 등) |

- 아이콘 안 글자 없이 툴팁(`이력서 · 완료`)과 접근성 라벨. 누르는 영역은 칸 전체(약 66×34), 상세보기 화살표 28×28
- **지원 완료 카드** (HIS-017): 확장이 지원 완료 화면을 알리면 공고 카드 위에 따로 뜬다 — 5초 카운트다운(취소 / 기록) → 기록 중 → `기록됨` 또는 실패 사유. 상세보기에는 `지원 완료 기록` 폼 ([Session Requests](%E2%9A%99%EF%B8%8F-BackEnd%E2%80%90Session-Requests))

## 메뉴바 · Dock · 자동 실행 (APP-005 · 018 · 019)

| 위치 | 항목 |
| --- | --- |
| 메뉴바 | `공고 페이지에서 자동 실행` 스위치, 플로팅 숨기기/보이기, 런처 다시 표시, 설정…(⌘,), 종료 (자동 실행이 켜져 있으면 "다음 공고에서 다시 켜집니다") |
| Dock 클릭 | 설정 창 |
| Dock 우클릭 | `플로팅 활성화` → 수동 카드 |
| 자동 실행 | 공고 진입 → 확장 연결 → Chrome이 호스트 실행 → 호스트가 꺼진 앱을 `open -g -b`로 실행. 스위치가 꺼져 있으면 실행하지 않음 |
| 첫 실행 | 볼트 경로가 없으면 설정 창을 엶 |

***

<details>
<summary><b>💻 Code</b></summary>

- [Panel](https://github.com/im-pine/ChaeWooMi/blob/dev/app/ChaeWooMi/Panel) — `FloatingPanel` · `FloatingController` · `Card/*`
- [Card](https://github.com/im-pine/ChaeWooMi/blob/dev/app/ChaeWooMi/Card) — `CardStore` · `VaultWatcher`
- [Settings](https://github.com/im-pine/ChaeWooMi/blob/dev/app/ChaeWooMi/Settings) · [AppDelegate](https://github.com/im-pine/ChaeWooMi/blob/dev/app/ChaeWooMi/AppDelegate.swift) · [Host](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Host/main.swift)

</details>

<details>
<summary><b>📎 Reference</b></summary>

- Figma: FloatingCard 90-345 · CompanySelectModal 92-257 · MenuBarMenu 92-316 · DockContextMenu 92-341 · SettingsWindow 92-360
- [Apple — NSPanel.becomesKeyOnlyIfNeeded](https://developer.apple.com/documentation/appkit/nspanel/becomeskeyonlyifneeded)
- [Apple — File System Events](https://developer.apple.com/documentation/coreservices/file_system_events)

</details>
