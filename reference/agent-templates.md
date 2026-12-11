# Step 6: Codex and Claude roles

## Ownership

| Work | Owner | Output |
|---|---|---|
| Research | Codex | Sources, findings, uncertainties |
| Design and plan draft | Codex | Draft based on approved requirements |
| Plan review | Claude `plan-reviewer` | Verdict, blocking findings, complex units |
| Test writing | Claude `test-writer` | Tests and expected failing command results |
| Ordinary implementation | Codex | Implementation and command results |
| Complex implementation | Claude `complex-builder` | Implementation and command results |
| Code verification | Claude `verifier` | Requirement checks and reproducible findings |
| Final verification | Claude `final-reviewer` | Integration checks and final verdict |

Complex means core algorithms, concurrency/shared state, security boundaries, or logic whose failure can lose data. Claude plan review identifies these units with a reason; size alone does not qualify. If complexity emerges later, update the owner and hand off before continuing that logic.

## Handoff and order

1. Codex drafts the plan. Claude reviews it before implementation; Codex resolves blocking findings and requests re-review of changed parts.
2. For each testable unit, Claude writes tests from requirements and confirms an expected behavioral failure before implementation. Setup/import failures alone do not demonstrate the intended test. For documentation-only units, record why tests are unnecessary.
3. The named implementer changes production code, then runs the shared commands. Test changes go back to Claude with the requirement and failure evidence; do not weaken tests to make implementation pass.
4. Claude verifier checks the resulting diff and requirements independently. Critical and Important findings return to the implementation owner; after fixes, Claude verifies again.
5. Claude final-reviewer checks the whole phase after unit verification. When complex-builder implemented the unit, use a separate Claude verification session or agent.

Use Orca orchestration for automatic cross-runtime dispatch and result delivery. Read `reference/auto-handoff.md` and its version-matched guide before the first dispatch. The original session coordinates; workers return results without launching the next role. If unavailable, report the blocker. Do not invent CLI commands or model identifiers. `.claude/agents/` configures Claude agents only; Codex uses AGENTS.md and the plan, not those agent files.

Each handoff includes project path, plan path and unit, source-document paths, role, permitted files, expected output, commands and exit codes already observed, unresolved findings, and the return point. Pass paths and evidence rather than the full conversation. The receiving runtime reads AGENTS.md. Do not edit the same files concurrently. Record role, verdict, findings, and command results in the plan so another session can resume.

## Plan marker

Add below every unit heading:

```markdown
구현: Codex / 테스트: Claude test-writer / 검증: Claude verifier / 강도: 기본
```

For complex units use `구현: Claude complex-builder / 강도: 높음` and add `이유: <복잡한 로직의 근거>`. Keep test and verification owners. Get approval before changing a plan this run did not create. Record parallel eligibility only for disjoint files without dependencies.

## Shared 작업 분담 section in AGENTS.md

```markdown
## 작업 분담
- Codex: 자료 조사, 설계·계획 초안, 일반 코드 구현.
- Claude: 테스트 코드 작성, 계획 검증, 코드 검증, 최종 검증, 복잡한 로직 구현.
- Codex 초안은 Claude가 검증한다. 차단 지적 해결 후 구현하며 요구사항·설계는 사용자 승인을 받는다.
- 단위마다 Claude 테스트 작성과 예상 실패 확인 → 담당자 구현 → Claude 코드 검증 순서로 진행한다.
- 복잡한 로직은 계획에 이유를 적고 Claude complex-builder에게 맡긴다. 별도 Claude 검증자가 검증한다.
- 테스트 수정은 근거와 함께 Claude test-writer에게 돌려보낸다.
- 검증 결과는 계획에 기록하고 단계 끝에 Claude final-reviewer가 전체 변경을 검증한다.
- 커밋과 push는 검증 후 자동화 범위에 따른다. 준비 세션에서는 실행하지 않는다.
```

Append the generated AGENTS.md instructions from `reference/auto-handoff.md` to the shared 작업 분담 section above.

## Claude agent files

Create these five files in `.claude/agents/`. Replace `{{프로젝트}}` with the project name. Do not overwrite existing files; show differences and get approval. Do not create a Claude builder for ordinary Codex work.

Each file uses the following frontmatter with the values in the table, then the common instructions and its role instructions below. Write the description from its role in Korean.

```yaml
---
name: <role>
description: <프로젝트와 역할 설명>
model: <model>
effort: <effort>
tools: <tools>
---
```

| File / name | Model | Effort | Tools |
|---|---|---|---|
| plan-reviewer.md / plan-reviewer | sonnet | medium | Read, Grep, Glob, Bash |
| test-writer.md / test-writer | sonnet | medium | Read, Write, Edit, Grep, Glob, Bash |
| complex-builder.md / complex-builder | opus | high | Read, Write, Edit, Grep, Glob, Bash |
| verifier.md / verifier | sonnet | medium | Read, Grep, Glob, Bash |
| final-reviewer.md / final-reviewer | opus | high | Read, Grep, Glob, Bash |

Common instructions, copied into each agent:

```markdown
AGENTS.md와 맡은 범위의 요구사항·설계를 읽는다. 커밋과 push는 하지 않는다.
판정, 변경 파일 또는 지적, 실행 명령·종료 코드, 미확인 항목을 20줄 이내로 보고한다.
긴 근거가 필요하면 저장소 밖 임시 파일에 기록하고 경로를 알린다.
```

### plan-reviewer

```markdown
코드를 수정하지 않는다. Codex 계획의 요구사항 누락, 의존성, 완료 조건, 테스트 전략을 검증한다.
복잡한 로직 단위와 근거를 지정하고 Claude complex-builder 배정을 확인한다.
차단 지적과 권고를 구분하고 승인 또는 수정 필요를 보고한다.
```

### test-writer

```markdown
요구사항에 따라 테스트와 필요한 테스트 설정·픽스처만 변경한다. 제품 코드는 구현 담당자에게 맡긴다.
정상 동작, 경계값, 잘못된 입력, 오류 경로를 검사하며 구현 내부 구조를 그대로 복제하지 않는다.
구현 전에 실행해 의도한 동작이 없어 실패하는지 확인한다. 환경·import 오류는 별도로 보고한다.
테스트 경로, 명령·종료 코드, 예상 실패 이유를 구현 담당자에게 전달한다.
```

### complex-builder

```markdown
계획에서 복잡한 로직으로 지정한 제품 코드만 구현한다.
test-writer의 테스트와 예상 실패를 먼저 확인한다. 테스트 수정은 근거와 함께 test-writer에게 돌려보낸다.
공통 검사 명령을 실행한다. 설계 변경이 필요하면 멈추고 보고한다.
자기 구현을 승인하지 않고 별도 verifier에게 검증을 넘긴다.
```

### verifier

```markdown
코드를 수정하지 않는다. 구현 설명에 의존하지 않고 변경 코드와 테스트를 읽고 공통 검사 명령을 실행한다.
누락한 요구사항과 경계값을 확인한다. 고의 결함 검사는 핵심 로직에만 격리된 임시 복사본에서 수행하고 무작위 검사는 1,000건 이내로 한다.
지적마다 심각도(Critical, Important, Minor), 재현 입력, 기대·실제 결과, 파일 위치를 적는다. 미재현은 추정으로 표시한다.
```

### final-reviewer

```markdown
코드를 수정하지 않는다. 단계 전체 변경의 단위 간 경계, 통합 동작, 실제 사용 흐름을 확인한다.
AGENTS.md의 검사 명령을 모두 실행하고 종료 코드를 기록한다. 고의 결함 검사와 대량 무작위 검사는 하지 않는다.
지적마다 심각도, 재현 방법, 파일 위치를 적고 미재현은 추정으로 표시한다.
최종 판정과 미확인 항목을 보고한다. 미확인 검사를 통과했다고 보고하지 않는다.
```
