이력서 · 자기소개서 초안을 검토하는 **검토 모달**과 카드 아이콘에서 시작하는 문서 한 건의 흐름입니다. 판단은 Core `DocumentWorkflow` · `AnalysisWorkflow`(상태 기계)가 하고, 앱 `DocumentController`는 그 효과(세션 요청 · 모달 열기 · 잠금 해제)만 실행합니다.

## 문서 한 건의 흐름 (AGT-006)

```text
아이콘 클릭 (이력서 · 자기소개서 → 문항 창)
    ↓  공고.md에 `## 공고 해석`이 없으면 JOB-ANALYSIS에 공고 분석 먼저 (ANL-004)
역할 세션에 초안 요청 → 초안 .md가 생기면 검토 모달
    ↓  직접 편집 · 수정 명령 (몇 번이든)
승인 · 파일 생성 → 세션에 PDF 생성 요청 → PDF가 초안보다 최신이면 완료 (DOC-025)
    또는 초안 보관 → PDF 없이 닫음, 아이콘은 `초안 있음` (DOC-024)
```

- 한 번에 문서 하나: 작업 중이면 다른 문서 아이콘은 `사용 불가`(이유 툴팁) — `DocumentJobLock` (DOC-010 · AGT-009)
- 세션이 꺼져 있으면 요청하지 않고 카드에 "세션이 꺼져 있습니다 · `claude --name …`로 여세요"를 띄운 뒤 작업을 취소합니다 (AGT-004)
- 실패(세션 실패 회신 · 완료 회신인데 결과 파일 없음)는 카드 상세에 사유 · 누락 항목과 보완 입력 · 다시 시도 (ANL-003 · AGT-008)

## 검토 모달 (DOC-017 ~ DOC-031)

| 자리 | 내용 |
| --- | --- |
| 창 | 1180×724 비활성 패널 — 브라우저 앞에 뜨고 입력칸을 누를 때만 키 창 |
| 왼쪽 | 초안 Markdown. `편집`이면 바로 파일에 저장(앱이 쓰는 유일한 볼트 파일), `잠금`이면 렌더링된 미리보기 (DOC-018) |
| 오른쪽 | 수정 명령 입력과 **내가 보낸 명령 목록 · 상태**(처리 중 / 완료 / 실패)만. 세션 답변 문장은 보이지 않음 (DOC-019 · DOC-029) |
| 오른쪽 아래 | 세션이 `[CAREER-DB 반영 요청]` 블록을 돌려주면 복사 카드 — 채우미가 CAREER-DB에 보내지 않음 (DOC-031) |
| 푸터 | `초안 보관` · `승인 · 파일 생성` 184×40 · 간격 12 · 아이콘 없음, 버튼 전체가 눌림 (DOC-023) |

- 명령을 보내면 편집 내용을 먼저 저장하고, 처리 중에는 스위치가 `잠금`으로 고정 (DOC-026). 같은 명령 연타는 1건 (DOC-027)
- 명령은 **초안 파일이 바뀐 뒤에만** 완료. 세션이 완료라고 해도 파일이 그대로면 그 명령만 실패로 표시하고 잠금을 풉니다 (DOC-020 · AGT-007)
- 세션이 초안을 고치면 왼쪽을 다시 불러옵니다 (DOC-021). 사용자가 직접 고쳤으면 다음 요청에 `사용자 직접 수정: 있음`
- 승인 전에는 PDF를 요청하지 않습니다 (DOC-022). PDF 뒤에 초안을 또 고치면 아이콘은 다시 `초안 있음` (DOC-013)
- 이력서 · 자소서는 같은 모달 컴포넌트, 초안 · 역할 · 문항은 따로 (DOC-028)

## 자기소개서 문항 창 (DOC-005 · DOC-006)

문항(붙여넣기) · 글자수 · 공백 포함을 여러 개 받아 요청에 `문항:` 목록으로 넣습니다. 세션은 문항마다 `## 1. 문항 (500자, 공백 포함)` 제목으로 답을 씁니다.

## 실측 (2026-10-17, 시험 빌드 + 임시 세션 `cwm-qa-*` haiku)

| 단계 | 시간 |
| --- | --- |
| 이력서 아이콘 → 분석 → 초안 → 모달 | 44초 |
| 수정 명령 → 파일 반영 · 완료 | 15초 |
| 승인 → PDF · 완료 아이콘 | 15초 |
| 자소서 문항 1개(500자) → 초안 + CAREER-DB 카드 | 61초 (답 482자) |

***

<details>
<summary><b>💻 Code</b></summary>

- [DocumentWorkflow.swift](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Sources/ChaeWooMiCore/Documents/DocumentWorkflow.swift) · [AnalysisWorkflow.swift](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Sources/ChaeWooMiCore/Documents/AnalysisWorkflow.swift) · [DocumentSnapshot.swift](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Sources/ChaeWooMiCore/Documents/DocumentSnapshot.swift)
- [DocumentController.swift](https://github.com/im-pine/ChaeWooMi/blob/dev/app/ChaeWooMi/Documents/DocumentController.swift) · [ReviewView.swift](https://github.com/im-pine/ChaeWooMi/blob/dev/app/ChaeWooMi/Documents/ReviewView.swift) · [QuestionsWindow.swift](https://github.com/im-pine/ChaeWooMi/blob/dev/app/ChaeWooMi/Documents/QuestionsWindow.swift)

</details>
