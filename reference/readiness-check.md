# Step 7: Readiness check

Open the files and check them. Do not rely on your memory of creating them in earlier steps.

## Checklist

| Item | Check | If it fails |
|---|---|---|
| Design documents | Overview, requirements, and design documents exist and are not empty. | Step 3 |
| Shared instructions | CLAUDE.md references AGENTS.md; AGENTS.md required sections exist, the 기본 원칙 section matches the template word for word, and the 작업 분담 section is filled. | Steps 4, 6 |
| Plan | A plan exists in `docs/superpowers/plans/` with a first unit and Claude approval without unresolved blocking findings. | Step 5 |
| Plan values | Any value the plan set that is missing from the step 3 documents and changes behavior or external formats was confirmed by the user or is `(미정)`. | Step 5 |
| Agents | All five Claude agents in step 6 exist, and their frontmatter has `name`, `description`, `model`, `effort`, and `tools`. The verifier's `tools` has no `Write` or `Edit`. | Step 6 |
| Automatic handoff | AGENTS.md includes the coordinator and automatic dispatch instructions from `reference/auto-handoff.md`; the target Orca session can load its orchestration guide. | Step 6 |
| Unit markers | Every unit in the plan has an implementation owner, Claude test and verification owners, and an intensity; complex units have a reason. | Step 6 |
| API docs | If the user chose generation, AGENTS.md has the command, and for JavaScript `package.json` has the `docs` script. | Step 4 |
| No implementation | This session created no implementation code. | Stop and report |

If something fails, return to that step. These two items only notify the user and do not block:

- List the remaining `(미정)` items. If the test command is `(미정)`, say it must be decided in the first unit.
- If `.gitignore` does not exclude `.claude/settings.local.json`, say so. Personal settings could reach the repository. If npm was used, check `node_modules/` too.

## Finish

When the checklist passes, show the following in order and end. Do not start implementation.

**1. Commands for the user**

The user runs these in the target folder. List only paths created in this run in `git add`.

```bash
git add README.md AGENTS.md CLAUDE.md docs .claude/agents
```

```bash
git status
```

```bash
git commit -m "docs: 프로젝트 준비 문서 추가"
```

```bash
git push
```

**2. New-session guidance**

Say this in Korean:

> 구현은 **프로젝트 폴더를 연 새 세션**에서 시작하세요. 준비 대화를 이어 가면 구현의 모든 요청이 이 대화를 다시 읽어 비용이 커집니다. 상위 폴더에서 세션을 열면 `.claude/agents/`를 찾지 못합니다.

**3. Instruction to paste into the new session**

Fill in the real path and unit name.

```text
AGENTS.md를 따른다. <계획 파일 경로>의 <첫 단위 이름>부터 진행한다.
Claude test-writer가 테스트를 작성하고 예상 실패를 확인한 뒤 계획의 구현 담당자가 구현한다.
각 단위는 Claude verifier, 단계 전체는 Claude final-reviewer에게 검증받는다.
시작 세션이 조정자로서 Orca orchestration으로 codex·claude 작업자를 자동 호출하고 결과 알림으로 이어 간다. 작업자는 조정자에게 결과를 반환한다.
```

If the user chose API doc generation and the Stop hook is not registered yet, add this line:

```text
Codex는 소스 변경 뒤 `<문서 생성 명령>`을 직접 실행한다. Claude에서는 첫 소스 파일을 만든 뒤 `.claude/settings.json`에 `<문서 생성 명령>`을 Stop 훅으로 등록할지 사용자에게 묻는다. 기존 설정은 지우지 않고 합친다.
```
