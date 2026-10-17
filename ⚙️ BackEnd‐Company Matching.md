채우미는 공고 ID · URL이 아니라 **회사명만으로** 지원 현황(12.0)을 찾습니다. 한 회사가 같은 공고를 여러 플랫폼에 올려도 같은 회사로 보기 위해서입니다. 회사명을 법인 표기 없이 정규화해 비교하고, 확정할 수 없으면 사용자가 고르게 하며, 12.0을 읽지 못하면 "라벨 없음"이 아니라 "조회 불가"로 보입니다.

## 흐름

```text
공고 페이지 ─(확장)→ 회사명 후보 [구조화 데이터 → 메타 → DOM]
   └→ 정규화 ─→ 12.0 회사 행과 비교
        ├ 한 회사로 확정 ─→ 최근 제출일 · 재지원 가능일 → 재지원 주의 / 라벨 없음
        ├ 확정 불가 ─→ 회사 선택 모달 (후보 + 새 회사로 추가)
        ├ 후보 없음 ─→ 수동 카드 (회사명 입력)
        └ 12.0 읽기 실패 ─→ 조회 불가 (원인 · 해결 방법)
```

## 정규화 (MAT-002)

| 규칙 | 예 |
| --- | --- |
| NFD(macOS 파일 이름) 한글을 먼저 NFC로 합침 | 자모로 나뉜 `가상전자` = `가상전자` |
| 전각 → 반각 | `（주）` → `(주)` |
| 법인 표기 제거 | `(주)` · `㈜` · `주식회사` · `(유)` · `㈲` · `유한회사` |
| 글자 · 숫자만 남기고 소문자 | `Virtual-Labs Inc.` = `virtual labs inc` |
| 원래 표기는 표시용으로 보존 | 카드에는 12.0에 적힌 표기 |

## 판별 (MAT-005 · 006 · 007 · APP-008)

| 경우 | 결과 |
| --- | --- |
| 정규화 키가 같은 12.0 행이 있음 | 그 회사로 확정. 행이 여럿이면 가장 최근 제출일 |
| 같은 키는 없고 한쪽이 다른 쪽을 포함(두 글자 이상) | **회사 선택** — 계열사 · 자회사는 자동으로 합치지 않음 |
| 출처(구조화 데이터 · 메타 · DOM)마다 이름이 다름 | **회사 선택** — 읽은 이름과 고를 수 있는 기존 회사 |
| 비슷한 회사도 없음 | 라벨 없음 (기록 없음) |
| 재지원 가능일 | 표 값 우선, 없으면 제출일 + 1년 (2월 29일 → 다음 해 2월 28일) |
| 재지원 주의 | 오늘(Asia/Seoul) < 재지원 가능일. 가능일 당일부터 라벨 없음 |

## 조회 불가 (MAT-013)

| 원인 | 해결 방법 |
| --- | --- |
| 볼트 폴더 없음 / 미지정 | 설정에서 볼트 폴더 선택 |
| `12.0 지원 현황.md` 없음 | 볼트 루트를 골랐는지 확인 |
| 파일을 읽을 수 없음 | 잠김 · 권한 확인 후 다시 시도 |
| 지원 기록 표 없음 | `회사` · `최근 제출일` 열이 있는 표인지 확인 |

## 회사 폴더 · 아이콘 상태 (MAT-016 · APP-012)

| 대상 | 찾는 곳 · 판정 |
| --- | --- |
| 회사 폴더 | `12.1 Active/<회사>` · `12.2 Archive/<연도>/<회사>`를 정규화 이름으로. 둘 이상이면 사용자 확인 |
| 산출물 폴더 | `11.0.0 Output/<회사> <연도>` (끝의 연도를 떼고 비교) |
| 분석 아이콘 | 회사 폴더 `공고.md`에 `## 공고 해석` 줄이 있으면 완료 |
| 이력서 · 자소서 아이콘 | 산출물 `*_이력서_*` · `*_자기소개서_*`: md만 있거나 md가 더 최신 = 초안 있음, PDF가 더 최신 = 완료 |

***

<details>
<summary><b>💻 Code</b></summary>

- [Matching](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Sources/ChaeWooMiCore/Matching) — `CompanyName` · `CompanyMatcher` · `ReapplyRule` · `CompanyLookup`
- [Card](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Sources/ChaeWooMiCore/Card) — `CardModel` · `CompanyFolders` · `TaskState`
- 테스트: [Matching](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Tests/ChaeWooMiCoreTests/Matching) · [Card](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Tests/ChaeWooMiCoreTests/Card)

</details>

<details>
<summary><b>📎 Reference</b></summary>

- 기능명세 MAT-002 · 005 · 006 · 007 · 013 · 016, APP-008 · 012 (볼트 10.0.7.2)
- [Apple — Unicode normalization (precomposedStringWithCanonicalMapping)](https://developer.apple.com/documentation/foundation/nsstring/1412645-precomposedstringwithcanonicalma)

</details>
