채우미는 **macOS 앱이 허브**가 되어 Chrome 확장(공고 인식)과 Claude Code 세션(문서 작업)을 잇고, 판정은 UI 없는 Swift 패키지(`ChaeWooMiCore`)가 맡습니다. 자체 DB는 없고 지원 정보 폴더(볼트)의 Markdown이 원천입니다.

## 구성 요소

| 구성 | 위치 | 역할 |
| --- | --- | --- |
| macOS 앱 | `app/ChaeWooMi` | 메뉴바 · 플로팅 런처(NSPanel) · 설정, 앱 소켓 서버, 중계 세션 실행 |
| Core | `app/Core` | 12.0 읽기 · 볼트 위치 · 중계 규약 · 소켓 · 등록 파일 · 쓰기 범위 · 점검 (SwiftUI · AppKit 없음) |
| Native Messaging 호스트 | `app/Host` | Chrome이 실행. Chrome(4바이트 길이 + JSON) ↔ 앱 소켓(JSON 한 줄)을 해석 없이 연결, 앱이 꺼져 있으면 실행 |
| Chrome 확장 | `extension` (WXT · MV3) | 지정 도메인에서만 동작, 앱에 연결 · 공고 메시지 거르기 |
| 메시지 예시 | `protocol/examples` | Swift · TS 테스트가 같은 JSON으로 규약 검사 |

## 연결 구조

```text
Chrome 확장 ──Native Messaging──▶ chaewoomi-host ──Unix 소켓(0600)──▶ 채우미 앱
                                   (앱 꺼져 있으면 open -g -b 로 실행)      │
                                                                           │ stdin/stdout (stream-json)
                                                                           ▼
                                                        중계 세션 (claude -p, 도구 2개)
                                                                           │ SendMessage
                                       job-analysis · resume · application 세션 (사용자가 연 세션)
```

| 통로 | 형식 | 경로 · 이름 |
| --- | --- | --- |
| 확장 → 호스트 | 4바이트 리틀 엔디언 길이 + UTF-8 JSON | 호스트 이름 `com.impine.chaewoomi`, 확장 ID `abceklimfjcabkeahgahfakmajlimbem` (manifest `key`로 고정) |
| 호스트 → 앱 | JSON 한 줄 | `~/Library/Application Support/ChaeWooMi/bridge.sock` (권한 0600) |
| 호스트 등록 | Chrome 규격 JSON | `~/Library/Application Support/Google/Chrome/NativeMessagingHosts/com.impine.chaewoomi.json` — 앱 실행 때 설치 · 점검 |
| 앱 → 중계 세션 | stream-json 사용자 메시지 | [Session Relay](%E2%9A%99%EF%B8%8F-BackEnd%E2%80%90Session-Relay) |

## 볼트 읽기 · 쓰기 범위

| 대상 | 앱이 하는 일 |
| --- | --- |
| `12.0 지원 현황.md` | 읽기만. 머리줄에 `회사` · `최근 제출일`이 있는 표를 모두 읽음 (swift-markdown) |
| `12.1 Active` · `12.2 Archive` · `11.0.0 Output` | 볼트 루트에서 4단계 깊이까지 이름으로 찾음 |
| 모달에서 편집 중인 초안 `.md` | **앱이 쓰는 유일한 볼트 파일.** `VaultWriteGuard`가 링크 · `..`를 풀어 산출물 폴더 안의 그 파일인지 확인 |
| 그 밖의 볼트 파일 | 세션 요청으로만 바뀜 |

- 조회 불가 원인(경로 아님 · 12.0 없음 · 읽기 실패 · 표 없음)을 구분해 "라벨 없음"처럼 보이지 않게 합니다
- 이력서 · 자소서 작업은 `DocumentJobLock`으로 한 번에 하나만 진행합니다

## 버린 대안

| 대안 | 버린 이유 |
| --- | --- |
| 로컬 HTTP 서버 (확장 ↔ 앱) | localhost 포트는 다른 웹페이지도 요청할 수 있어 공고 · 세션 요청 통로가 노출됨 |
| 소켓을 `FileHandle.bytes`로 읽기 | 기다리는 동안 Swift 동시성 스레드 풀을 붙잡아 연결이 여럿이면 전체가 멈춤 (0단계에서 재현) → 전용 스레드 + 시스템 `read` |
| Tauri · Electron 앱 | 비활성 플로팅 패널에 커뮤니티 플러그인 · 무거운 런타임 필요 (기술 스택 문서) |

***

<details>
<summary><b>💻 Code</b></summary>

- [Core/Vault](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Sources/ChaeWooMiCore/Vault) — `VaultLocator` · `ApplicationStatusParser` · `ApplicationStatusLoader`
- [Core/Bridge](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Sources/ChaeWooMiCore/Bridge) — `NativeMessageFraming` · `BridgeConnection` · `LineReader` · `NativeHostManifest` · `BrowserConnectionStatus` · `ExtensionConnections`
- [Core/Document](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Sources/ChaeWooMiCore/Document) — `VaultWriteGuard` · `DocumentJobLock`
- [Core/Settings](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Sources/ChaeWooMiCore/Settings) — `SettingsCheck`
- [Host/main.swift](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Host/main.swift) · [앱 BrowserBridge](https://github.com/im-pine/ChaeWooMi/blob/dev/app/ChaeWooMi/Bridge/BrowserBridge.swift) · [플로팅 패널](https://github.com/im-pine/ChaeWooMi/blob/dev/app/ChaeWooMi/Panel)
- [확장 lib](https://github.com/im-pine/ChaeWooMi/blob/dev/extension/lib) — `sites` · `protocol` · `sanitize` · `native` · `connection`
- [protocol/examples](https://github.com/im-pine/ChaeWooMi/blob/dev/protocol/examples)

</details>

<details>
<summary><b>📎 Reference</b></summary>

- [Chrome — Native messaging](https://developer.chrome.com/docs/extensions/develop/concepts/native-messaging)
- [Chrome — Manifest key](https://developer.chrome.com/docs/extensions/reference/manifest/key)
- [swiftlang/swift-markdown](https://github.com/swiftlang/swift-markdown)
- [Apple — NSPanel](https://developer.apple.com/documentation/appkit/nspanel)

</details>
