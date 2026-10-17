채우미는 판정 로직을 UI 없는 Core에 두고 **Swift Testing**으로, 확장 로직은 **Vitest**로 검사합니다. 테스트는 기능과 같은 PR에 넣고, PR마다 GitHub Actions가 돌립니다. 실제 Claude 세션 · 실제 사이트 · 실제 지원 기록은 테스트에서 쓰지 않습니다.

## 도구

| 도구 | 대상 | 실행 |
| --- | --- | --- |
| Swift Testing | Core: 12.0 읽기 · 볼트 위치 · 중계 규약 · 중계 프로세스 · 소켓 · 등록 파일 · 쓰기 범위 · 잠금 · 점검 · 패널 위치 | `swift test --package-path app/Core` |
| Vitest | 확장: 지정 도메인 · 민감 정보 거르기 · 메시지 규약 · 연결 상태 · 다시 연결 | `pnpm test` |
| SwiftLint · ESLint · Prettier · tsc | 함수 길이 · 복잡도 신호, 형식, 타입 | `swiftlint` · `pnpm lint` · `pnpm format` · `pnpm typecheck` |
| 시험 빌드 E2E | 번들 ID만 바꾼 앱(`…chaewoomi.qa`) + 임시 홈 · 가상 볼트 + 앱 소켓에 확장 메시지 주입 + 손쉬운 사용 API로 클릭 · 입력 · 크기 측정 + 임시 세션 `cwm-qa-*`(haiku) | 수동 스크립트 (Playwright는 도입하지 않음 — 확장 어댑터는 저장한 가상 HTML로 Vitest) |

## 테스트 데이터 · 가짜

| 대상 | 방법 |
| --- | --- |
| 볼트 | 테스트마다 임시 폴더에 가상 회사(`가상전자(주)` 등)로 12.0 · 회사 폴더 · 산출물을 만들고 지움 |
| 중계 세션 | 받는 세션 이름을 보고 정해진 `CHAEWOOMI` 사건을 출력하는 가짜 셸 스크립트 (첫 목록 지연 · 요청 번호로 늦은 응답 · 재시작을 결정적으로 재현) |
| 소켓 · 호스트 | `/tmp`의 임시 소켓으로 서버 · 연결을 직접 띄움 |
| 확장 포트 | 메시지 · 끊김을 직접 일으키는 가짜 Native Messaging 포트 |
| 규약 | `protocol/examples`를 Swift · TS 양쪽 테스트가 같이 읽음 |
| 역할 세션 (통합) | `FakeSession` — 요청을 받으면 가상 볼트에 결과 파일(`공고.md` · 초안 · PDF · 12.0 행)을 쓰고 규약대로 회신. 실패 · "완료라 하고 파일 안 씀"도 흉내 |

## 통합 테스트 (가상 볼트 + 가짜 세션)

| 테스트 | 흐름 |
| --- | --- |
| `resumeEndToEnd` | 문서 요청 → 분석 선행 → 초안 → 직접 수정 · 편집 잠금 · 수정 명령 → 승인 → PDF 감지 → 완료 |
| `coverLetterWithCareerCard` | 분석 재사용 → 문항 포함 자소서 → CAREER-DB 반영 요청은 복사 카드로만 |
| `applyEndToEnd` | 공고 → 재지원 주의 → 문서 요청 → 승인 → 지원 완료 감지 → 5초 → 12.0 기록 요청 → 재조회 (최근 제출일 · 재지원 가능일 · 비고) |
| 그 밖 | 분석 실패 · 보완 재시도, PDF 실패, 초안 보관, 명령 실패, 카운트다운 취소, 과거 날짜 직접 기록, 완료 회신인데 12.0에 없음 |

2026-10-17 dev 기준 Core 199개 · 확장 57개 통과.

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

## 2 · 3단계에서 배운 것

- 세션이 `결과=완료`라고 해도 결과 파일이 그대로인 경우가 실제로 있었습니다(같은 내용으로 고침). 회신을 넣기 전에 볼트를 다시 읽고, 그래도 그대로면 실패로 표시합니다
- 세션 목록 이름에 ` [hex]` 식별자가 붙을 때가 있어, 정확히 같은 이름 비교만으로는 열린 세션을 꺼짐으로 판정했습니다
- `.buttonStyle(.plain)` 버튼은 그려진 글자만 눌립니다. 손쉬운 사용 API로 버튼 크기를 재서(`초안 보관` 49×16) 찾았고, `contentShape`로 보이는 크기 전체를 누르는 영역으로 바꿨습니다
- `pnpm format`은 검사(`prettier --check`)만 합니다. 서식을 고치려면 `extension`에서 `npx prettier --write`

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
