# project-prep

새 프로젝트를 구현 직전까지 준비하는 Codex와 Claude Code를 함께 사용하는 스킬이다.
저장소 명령 안내, 설계 문서, `AGENTS.md`와 `CLAUDE.md`, 작업 계획, 에이전트 설정을 단계별로 진행하고, 이미 끝난 단계는 건너뛴다.
특정 언어나 프레임워크를 가정하지 않는다.

이 파일은 사람이 읽는 문서이고, 두 도구는 `SKILL.md`와 `reference/`만 따른다.

## 하는 일

| 단계 | 내용 |
|---|---|
| 1. 저장소와 README | `gh repo create` 명령과 README 초안을 보여 준다. |
| 2. clone | clone 명령을 보여 주고, 실행한 뒤 이어 간다. |
| 3. 설계 | `superpowers:brainstorming`으로 개요, 요구사항, 설계 문서를 만든다. |
| 4. 공통 지침 | `AGENTS.md`를 설계 문서에서 채우고 `CLAUDE.md`는 이를 참조한다. 근거가 없으면 `(미정)`으로 둔다. JS 프로젝트는 API 문서 자동 생성(jsdoc-to-markdown)도 묻는다. |
| 5. 작업 단위 | `superpowers:writing-plans`로 계획을 만들고, 계획이 정한 값을 사용자에게 확인받는다. |
| 6. 에이전트 | `.claude/agents/`에 `plan-reviewer`, `test-writer`, `complex-builder`, `verifier`, `final-reviewer`를 만든다. |
| 7. 준비 확인 | 점검표로 빠진 것을 찾고, 구현은 새 세션에서 시작하도록 안내한다. |

## 원칙
- 저장소 생성, clone, commit, push, 패키지 설치는 실행하지 않고 명령만 보여 준다.
- 기존 파일을 덮어쓰지 않는다. 빠진 부분만 보여 주고 승인받은 내용만 덧붙인다.
- 요구사항과 설계를 지어내지 않는다.
- 같은 세션에서 구현을 시작하지 않는다.

생성되는 에이전트와 AGENTS.md에는 비용을 줄이는 규칙이 들어 있다.
- Codex는 현재 세션 설정을 사용하고 Claude의 복잡한 로직 구현과 최종 검증은 강한 모델을 사용한다.
- 구현과 검증을 나누고, 단계 끝의 최종 리뷰는 강한 모델로 돌린다.
- 에이전트 보고는 짧게 받고, 검증은 명령의 종료 코드로 확인한다.

## 역할 분담

| 담당 | 작업 |
|---|---|
| Codex | 자료 조사, 설계·계획 초안, 일반 코드 구현 |
| Claude | 테스트 코드 작성, 계획 검증, 코드 검증, 최종 검증, 복잡한 로직 구현 |

진행 순서: Codex 초안 → Claude 계획 검증 → Claude 테스트 작성·예상 실패 확인 → 담당자 구현 → Claude 코드 검증 → 단계 전체 최종 검증.
복잡한 로직은 핵심 알고리즘, 동시성·공유 상태, 보안 경계, 데이터 손실 위험을 기준으로 계획에 이유를 적어 Claude에 배정한다.
Orca orchestration이 두 도구 사이의 작업 전달과 결과 알림을 자동 처리한다. 시작 세션이 조정자로 남아 필요한 codex·claude 작업자를 호출하고, 완료 알림을 받으면 다음 단계로 이어 간다. 사용자가 결과를 복사할 필요는 없다.
Orca 실행 환경과 두 CLI의 로그인·실행 권한이 필요하다. 연결이 실패하면 오류를 보고하고 멈춘다.

## 필요한 것
- Codex와 Claude Code: 두 CLI가 설치되고 로그인되어 있어야 한다.
- Orca: 실행 중이며 `skills get orchestration`을 지원하는 버전
- [superpowers](https://github.com/obra/superpowers) 플러그인: `brainstorming`, `writing-plans`
- `gh`: 없으면 웹 화면 안내로 대신한다.

## 설치

개인 스킬 폴더에 바로 clone한다.

macOS, Linux, Git Bash:

```bash
git clone https://github.com/how-to-song/project-prep.git ~/.claude/skills/project-prep
```

Windows PowerShell:

```powershell
git clone https://github.com/how-to-song/project-prep.git "$env:USERPROFILE\.claude\skills\project-prep"
```

Codex에도 같은 원본 폴더를 연결한다. 먼저 `~/.codex/skills` 폴더가 있어야 한다.

```bash
ln -s "<원본 경로>" ~/.codex/skills/project-prep
```

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.codex\skills\project-prep" -Target "<원본 경로>"
```

새 세션에서 Claude는 `/project-prep`, Codex는 `$project-prep`으로 호출한다.
Codex에서 직접 호출 전용으로 쓰려면 스킬 폴더의 `agents/openai.yaml` 설정을 사용한다.

### 다른 폴더에 두고 링크하기
원본을 노트 보관소처럼 다른 곳에 두고 고치려면, 스킬 폴더에는 링크만 만든다.

macOS, Linux:

```bash
ln -s "<원본 경로>" ~/.claude/skills/project-prep
```

Windows PowerShell(관리자 권한이 필요 없는 junction):

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\project-prep" -Target "<원본 경로>"
```

## 호출

```text
/project-prep
/project-prep 가계부 CSV를 요약하는 CLI
```

Claude의 `disable-model-invocation`과 Codex의 `allow_implicit_invocation: false`로 직접 호출 전용을 유지한다.
기존 프로젝트에서 부르면 끝난 단계를 건너뛰고, 중간에 멈춘 프로젝트에서 부르면 이어 간다.

## 수정

| 바꿀 내용 | 파일 |
|---|---|
| 단계 순서, 공통 규칙 | `SKILL.md` |
| 저장소 명령, README 초안 | `reference/repo-setup.md` |
| CLAUDE.md 항목 | `reference/claude-md-template.md` |
| API 문서 자동 생성(jsdoc-to-markdown, Stop 훅) | `reference/api-docs.md` |
| 자동 인계, 결과 수신, 조정자 규칙 | `reference/auto-handoff.md` |
| 에이전트, 모델, 강도 | `reference/agent-templates.md` |
| 점검표, 새 세션 지시문 | `reference/readiness-check.md` |

지시문은 영어이고, 프로젝트에 복사되는 템플릿과 사용자에게 보이는 문구는 한국어이다.
Claude 모델 설정은 `reference/agent-templates.md`에서 관리한다. Codex에는 Claude 모델 이름을 적용하지 않는다.

## 삭제

clone으로 설치했다면 폴더를 지운다.

```bash
rm -rf ~/.claude/skills/project-prep
```

**링크로 설치했다면 링크만 해제한다.** 링크 안의 내용을 지우면 원본이 함께 지워질 수 있다.

macOS, Linux:

```bash
rm ~/.claude/skills/project-prep
```

Windows:

```powershell
cmd /c rmdir "$env:USERPROFILE\.claude\skills\project-prep"
```

링크에는 `rm -rf`, `Remove-Item -Recurse`를 쓰지 않고, 탐색기에서 링크 폴더를 열어 안의 파일을 지우지 않는다.

## 검증 상태
2026-12-11: Orca 1.4.304에서 Codex 조정자가 실제 Claude 작업자를 호출하고 검토 보고를 자동 수신했다. 작업 전달·결과 수신 스모크 테스트와 읽기 전용 지침 검토를 확인했다. 전체 프로젝트 준비 흐름과 Claude 조정자 → Codex 작업자 방향은 아직 시험하지 않았다.

아래 기록은 수정 전 Claude 단독 흐름에 대한 것이다.
2026-11-09 기준이다.

- Python CLI, Go 웹 API, JavaScript CLI 예시 프로젝트로 시험했다. 서브에이전트가 `SKILL.md`를 읽고 진행하고, 사람 역할은 메인 세션이 맡았다.
- 시험에서 저장소 명령과 패키지 설치를 실행한 기록은 없었고, 기존 파일은 승인받은 내용만 덧붙었다.
- 실제 `/project-prep` 슬래시 호출로 처음부터 끝까지 진행한 시험은 아직 없다. 스킬 목록에 나타나는 것까지만 확인했다.
- 소스 파일이 이미 있는 JS 프로젝트에서 Stop 훅을 바로 등록하는 경로와, JS가 아닌 언어의 API 문서 도구 경로는 시험하지 않았다.


## 라이선스
[MIT](LICENSE)
