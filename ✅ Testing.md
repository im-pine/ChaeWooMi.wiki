채우미는 판정 로직을 UI 없는 Core에 두고 **Swift Testing**으로, 확장 로직은 **Vitest**로 검사합니다. 테스트는 기능과 같은 PR에 넣고, PR마다 GitHub Actions가 돌립니다. 실제 Claude 세션 · 실제 사이트 · 실제 지원 기록은 테스트에서 쓰지 않습니다.

## 도구

| 도구 | 대상 | 실행 |
| --- | --- | --- |
| Swift Testing | Core: 12.0 읽기 · 볼트 위치 · 중계 규약 · 중계 프로세스 · 소켓 · 등록 파일 · 쓰기 범위 · 잠금 · 점검 · 패널 위치 | `swift test --package-path app/Core` |
| Vitest | 확장: 지정 도메인 · 민감 정보 거르기 · 메시지 규약 · 연결 상태 · 다시 연결 | `pnpm test` |
| SwiftLint · ESLint · Prettier · tsc | 함수 길이 · 복잡도 신호, 형식, 타입 | `swiftlint` · `pnpm lint` · `pnpm format` · `pnpm typecheck` |
| Playwright | 확장 어댑터 E2E (1단계에서 도입 예정) | — |

## 테스트 데이터 · 가짜

| 대상 | 방법 |
| --- | --- |
| 볼트 | 테스트마다 임시 폴더에 가상 회사(`가상전자(주)` 등)로 12.0 · 회사 폴더 · 산출물을 만들고 지움 |
| 중계 세션 | 받는 세션 이름을 보고 정해진 `CHAEWOOMI` 사건을 출력하는 가짜 셸 스크립트 (첫 목록 지연 · 요청 번호로 늦은 응답 · 재시작을 결정적으로 재현) |
| 소켓 · 호스트 | `/tmp`의 임시 소켓으로 서버 · 연결을 직접 띄움 |
| 확장 포트 | 메시지 · 끊김을 직접 일으키는 가짜 Native Messaging 포트 |
| 규약 | `protocol/examples`를 Swift · TS 양쪽 테스트가 같이 읽음 |

## 적용한 테스트 태그 (50.0.5)

| 태그 | 어디에 |
| --- | --- |
| `#test/입력검증` | 12.0 표 · 메시지 규약 · 세션 이름 · 설정 점검 |
| `#test/권한` · `#test/개인정보` | 앱 쓰기 범위, 확장 권한 · 민감 정보 거르기 |
| `#test/외부연동` | 중계 세션 · Native Messaging (가짜로) |
| `#test/회귀` | 리뷰에서 나온 문제마다 재현 테스트 (늦은 목록 응답, 재시작 경합, 짧은 줄 미전달, 이전 포트 사건) |

## 0단계에서 배운 것

- `FileHandle.read(upToCount:)`는 요청한 크기가 다 찰 때까지 돌아오지 않고, `FileHandle.bytes`는 기다리는 동안 동시성 스레드 풀을 붙잡습니다. 단독 실행은 통과하고 전체 실행만 멈추는 형태로 드러나, 멈춘 프로세스 스택(`sample`)으로 원인을 찾았습니다
- 회귀 테스트는 고치기 전 동작으로 되돌려 실제로 실패하는지 확인한 뒤 남깁니다. 재현하지 못한 것(중계 입력 파이프의 SIGPIPE)은 테스트로 쓰지 않고 PR에 그렇게 적었습니다

## 사람이 확인하는 것

| 항목 | 이유 |
| --- | --- |
| Chrome에 확장 로드 · 앱 연결 · 설정 화면 | 개발자 모드 확장 로드와 화면 확인은 사람이 해야 함 |
| 실제 12.0으로 파싱 | 실제 지원 기록은 저장소 · 테스트에 넣지 않음 |
| 대화형 역할 세션 수신 | 사용자가 연 세션을 시험에 쓰지 않음 |

***

<details>
<summary><b>💻 Code</b></summary>

- [app/Core/Tests](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Tests/ChaeWooMiCoreTests)
- [extension/tests](https://github.com/im-pine/ChaeWooMi/blob/dev/extension/tests)
- [.github/workflows/ci.yml](https://github.com/im-pine/ChaeWooMi/blob/dev/.github/workflows/ci.yml)

</details>

<details>
<summary><b>📎 Reference</b></summary>

- [Swift Testing](https://developer.apple.com/documentation/testing)
- [Vitest](https://vitest.dev/)
- [WXT — Testing](https://wxt.dev/guide/essentials/unit-testing)

</details>
