Chrome 확장은 **지원 사이트 설정 파일**에 적힌 공고 페이지에서만 회사명 · 공고 원문을 읽어 채우미 앱에 보냅니다. 사이트마다 코드를 두지 않고 설정(도메인 · 주소 패턴 · 읽는 위치)으로 동작하므로, 플랫폼을 더해도 확장 코드를 고치지 않습니다.

## 지원 사이트 설정 (WEB-014)

| 항목 | 뜻 |
| --- | --- |
| `domains` | 이 도메인 · 하위 도메인에서만 동작 |
| `postingPatterns` | `경로 + 쿼리` 정규식. 맞으면 공고 페이지 (목록 · 검색은 제외) |
| `company` | `jsonLd`(JobPosting `hiringOrganization`) → `meta`(예: `og:title`의 `[회사]`) → `selectors` 순 |
| `postingText` | 공고 원문 위치 (`frames`는 같은 사이트 iframe) |
| `applyButtons` | 지원 버튼 (선택자 · 글자) |
| `completePatterns` | 지원 완료 화면 주소 (`경로 + 쿼리` 정규식, 지금은 비어 있음) |
| `completeTexts` | 지원 완료 화면 문구. 보이는 글자(`script` · `style` 제외, 공백 무시)에 있으면 완료 → 가장 최근 공고의 회사로 `applyComplete` (기본값은 추정 문구) |

- 원본은 앱 소유 `~/Library/Application Support/ChaeWooMi/sites.json` (없으면 `protocol/sites.default.json`으로 생성). 확장이 연결하면 앱이 `siteConfig` 메시지로 보내고, 확장은 검사를 통과한 설정만 저장합니다
- 기본값(사람인 · 잡코리아 · 원티드)은 2026-10-17 공개 공고 페이지 구조를 조사해 정했습니다

| 플랫폼 | 공고 주소 | 회사명 1순위 |
| --- | --- | --- |
| 사람인 | `/zf_user/jobs/(relay/)view?rec_idx=…` | JSON-LD 없음 → `og:title` `[회사]` |
| 잡코리아 | `/Recruit/GI_Read/<번호>` | JSON-LD 법인명 |
| 원티드 | `/wd/<번호>` (SPA) | JSON-LD (법인 표기 없음) |

## 권한과 등록 (SEC-001 · WEB-002)

| 항목 | 값 |
| --- | --- |
| 기본 호스트 권한 | 설정 기본값의 세 도메인 (`https://*.saramin.co.kr/*` 등) |
| 선택 권한 | `https://*/*` — 설정에 더한 사이트는 팝업 `권한 허용`을 눌러야 그 도메인만 받음 |
| API 권한 | `nativeMessaging` · `storage` · `scripting` |
| 공고 콘텐츠 스크립트 | manifest에 넣지 않고, 권한이 있는 설정 도메인에만 런타임 등록 |

## 페이지 읽기 · 보내기

| 상황 | 동작 |
| --- | --- |
| 공고 페이지 | 회사명 후보 · 제목 · 원문을 읽어 거른 뒤 `jobPage` |
| 본문을 나중에 불러오는 페이지(사람인) | 회사명이 나타날 때까지 `MutationObserver`로 최대 5초 (폴링 없음) |
| 회사명을 끝내 못 읽음 | 빈 후보로 보냄 → 앱이 수동 카드 (WEB-007) |
| SPA 주소 변경 · 다른 탭 · 탭 닫기 | `pageLeft` 후 다시 읽음, 보고 있는 탭 것만 앱에 보냄 (WEB-015) |
| 지원 버튼이 화면 오른쪽 아래 카드 자리(256×140)와 겹침 | `applyButton` (바뀔 때만) → 앱이 카드를 런처로 접음 |
| 보내기 전 거르기 (SEC-002) | 주소는 공고 식별 쿼리만, 이메일 · 전화번호 · 토큰 가림, 후보 5개 · 원문 2만 자 상한 |

## 앱 연결

- Native Messaging 호스트 `com.impine.chaewoomi`, 확장 ID는 manifest `key`로 `abceklimfjcabkeahgahfakmajlimbem` 고정
- 다시 연결하면 이전 포트를 닫고, 연결되면 보고 있는 탭의 공고를 다시 보냄
- 확장 아이콘 팝업: 앱 연결 상태(연결됨 · 미설치 · 권한 없음 · 끊김), 권한이 필요한 추가 사이트

***

<details>
<summary><b>💻 Code</b></summary>

- [lib](https://github.com/im-pine/ChaeWooMi/blob/dev/extension/lib) — `siteConfig` · `extract` · `postingWatch` · `tabPages` · `registration` · `applyButton` · `sanitize` · `protocol` · `connection`
- [entrypoints](https://github.com/im-pine/ChaeWooMi/blob/dev/extension/entrypoints) — `background` · `posting.content` · `popup`
- [가상 공고 HTML 픽스처](https://github.com/im-pine/ChaeWooMi/blob/dev/extension/tests/fixtures) · [protocol/sites.default.json](https://github.com/im-pine/ChaeWooMi/blob/dev/protocol/sites.default.json)

</details>

<details>
<summary><b>📎 Reference</b></summary>

- [WXT — Content scripts (registration: runtime)](https://wxt.dev/guide/essentials/content-scripts)
- [Chrome — scripting.registerContentScripts](https://developer.chrome.com/docs/extensions/reference/api/scripting#method-registerContentScripts)
- [Chrome — Optional permissions](https://developer.chrome.com/docs/extensions/reference/api/permissions)
- [schema.org — JobPosting](https://schema.org/JobPosting)
- 볼트 10.0.7.6 플랫폼별 공고 데이터 형식 (AI 조사)

</details>
