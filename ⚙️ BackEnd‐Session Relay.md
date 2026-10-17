채우미는 AI를 직접 부르지 않고, 사용자가 **이미 열어 둔 역할 세션**(공고 분석 · 이력서 · 자기소개서)에 요청만 전달합니다. 앱이 띄운 **중계 세션**(`claude -p`)이 Claude Code **세션 간 메시지**(`ListAgents` · `SendMessage`)로 요청을 글자 그대로 보내고 회신을 받아 옵니다. Channels는 쓰지 않습니다.

## 역할 세션

| 역할 | 기본 세션 이름 | 채우미가 보내는 요청 |
| --- | --- | --- |
| JOB-ANALYSIS | `Brain_of_Pine/JobAnalysis` | 공고 분석, 지원 기록 |
| RESUME | `Brain_of_Pine/Resume` | 이력서 초안 · 수정 · 승인 후 PDF |
| APPLICATION | `Brain_of_Pine/Application` | 자기소개서 초안(문항 · 글자수) · 수정 · 승인 후 PDF |
| CAREER-DB | — | 연결하지 않음 (반영 요청은 사용자가 복사해 전달) |

- 사용자는 `claude --name Brain_of_Pine/Resume` 또는 `/rename Brain_of_Pine/Resume`으로 세션 이름만 붙입니다. 기본 이름은 `<볼트 이름>/<역할>`이고, 설정에서 역할마다 다른 이름을 지정할 수 있습니다
- 채우미는 세션을 대신 열거나 닫지 않습니다. 목록에 이름이 없으면 **요청을 보내지 않고** `claude --name <이름>` 안내를 보입니다
- 이름은 정확히 같아야 연결로 칩니다 (`resume-old` ≠ `resume`). 목록 이름 끝에 ` [9d13a3]` 같은 짧은 식별자가 붙어 오면 식별자를 뗀 이름으로 비교하고, 보낼 때는 목록 그대로의 주소를 씁니다 (실측: 붙을 때와 안 붙을 때가 있음)
- 요청 · 회신 형식과 판정은 [Session Requests](%E2%9A%99%EF%B8%8F-BackEnd%E2%80%90Session-Requests)

## 중계 세션 실행

| 인자 | 이유 |
| --- | --- |
| `-p --input-format stream-json --output-format stream-json --verbose` | 앱이 표준 입출력으로 요청을 넣고 사건을 읽음 |
| `--name chaewoomi-relay` | 역할 세션이 회신할 주소 |
| `--model haiku` | 전달만 하므로 가벼운 모델 |
| `--settings {"crossSessionInbound":"accept"}` | `-p` 세션은 승인 창을 띄울 수 없어, 회신을 승인 없이 받음 |
| `--tools SendMessage,ListAgents` | 승인 없이 메시지를 받으므로 도구를 둘로 제한 |
| `--strict-mcp-config` | `--tools`는 기본 도구만 줄임. 이 인자가 없으면 claude.ai 커넥터(Gmail · Calendar 등) MCP 도구가 함께 실림 (0단계 실측) |
| `--append-system-prompt` | 아래 중계 규약 |

- 중계 세션은 처음 연결 확인 · 요청 때 띄우고(사용량 절약), 끝났으면 다음 요청 때 다시 띄우며, 앱 종료 때 닫습니다
- GUI 앱은 셸 PATH가 없어 `claude`를 `~/.local/bin` → `~/.claude/local` → `/opt/homebrew/bin` → `/usr/local/bin` 순서로 찾습니다

## 중계 규약

| 방향 | 메시지 | 뜻 |
| --- | --- | --- |
| 앱 → 중계 | `{"op":"send","id","to","text"}` | `to` 세션에 `text`를 글자 그대로 `SendMessage` |
| 앱 → 중계 | `{"op":"list","id"}` | `ListAgents`로 다른 세션 이름 목록 |
| 중계 → 앱 | `CHAEWOOMI {"event":"sent","id"}` / `not_sent` (+ `reason`) | 보냄 · 못 보냄 |
| 중계 → 앱 | `CHAEWOOMI {"event":"agents","id","names":[…]}` | 세션 목록 (같은 `id`로 맞춰 늦은 응답을 버림) |
| 중계 → 앱 | `CHAEWOOMI {"event":"reply","from","text"}` | 역할 세션 회신 |

- 앱은 `assistant` 글자 블록의 `CHAEWOOMI ` 줄만 읽고 `result` 줄의 중복은 무시합니다
- 같은 id의 요청이 진행 중이면 바로 거부, 응답이 없으면 60초 시간 초과, 중계가 끝나면 대기 중인 요청을 모두 실패로 끝냅니다
- **최종 판정은 회신이 아니라 볼트 파일 변화**로 합니다 (DB 없음 원칙)

## 0단계 실측 (2026-10-17, Claude Code 2.1.301, 임시 세션 `cwm-qa-*`만 사용)

| 시험 | 결과 |
| --- | --- |
| 세 역할 세션에 요청 → 회신 (Core `RelayClient` 실제 실행) | 3건 모두 회신, 보냄 확인 3.2 ~ 4.4초, 회신 8.6 ~ 11.9초, 역할 세션이 요청 id로 파일 생성 |
| 세션 목록 | 3.7 ~ 5.5초, 임시 역할 세션 3개 모두 보임 |
| RESUME 세션을 닫고 세 역할 요청 (QA-027) | RESUME은 요청 안 보냄 + 세션 열기 안내, 다른 두 세션은 회신. 닫힌 세션 입력 변화 0 |
| 없는 세션 이름 | `not_sent`, `reason: session … not found` |
| 요청 문구 | 모든 시험에서 `SendMessage` 입력이 요청과 글자 그대로 같음 |

## 아직 확인하지 않은 것

- 사용자가 터미널에서 직접 쓰는 **대화형 세션**의 수신 모습과, 작업 중일 때 메시지가 끼어드는 모습
- 역할 세션이 기본 권한 모드일 때 파일 쓰기 승인 대기 처리
- 큰 모델(Opus 등)에서의 지연

## 버린 대안

| 대안 | 버린 이유 |
| --- | --- |
| Channels | research preview, 직접 만든 채널은 세션마다 개발용 플래그 + 시작 확인 창 |
| 앱이 받은편지함 소켓에 직접 쓰기 | 외부 발신자 메시지 형식 · 회신 주소 규약이 문서화되지 않음 |
| Remote Control | 외부 앱용 API 없음 |
| 터미널 입력 주입 · `--resume` | 취약하거나 열린 세션이 아님 |

***

<details>
<summary><b>💻 Code</b></summary>

- [RelayLaunch.swift](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Sources/ChaeWooMiCore/Session/RelayLaunch.swift) — 실행 인자 · 규약 프롬프트 · 실행 파일 찾기
- [RelayProtocol.swift](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Sources/ChaeWooMiCore/Session/RelayProtocol.swift) — 요청 줄 · 사건 해석
- [RelayClient.swift](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Sources/ChaeWooMiCore/Session/RelayClient.swift) — 프로세스 · 대기 · 시간 초과
- [SessionRole.swift](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Sources/ChaeWooMiCore/Session/SessionRole.swift) · [SessionAvailability.swift](https://github.com/im-pine/ChaeWooMi/blob/dev/app/Core/Sources/ChaeWooMiCore/Session/SessionAvailability.swift) — 역할 · 이름 설정 · 꺼짐 판정 · 요청 차단
- [SessionHub.swift](https://github.com/im-pine/ChaeWooMi/blob/dev/app/ChaeWooMi/Session/SessionHub.swift) · [SessionSection.swift](https://github.com/im-pine/ChaeWooMi/blob/dev/app/ChaeWooMi/Settings/SessionSection.swift)

</details>

<details>
<summary><b>📎 Reference</b></summary>

- [Claude Code — Message your other Claude Code sessions](https://code.claude.com/docs/en/cross-session-messaging)
- [Claude Code — Headless (`claude -p`)](https://code.claude.com/docs/en/headless)
- [Claude Code — CLI reference](https://code.claude.com/docs/en/cli-reference)

</details>
