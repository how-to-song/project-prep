# Automatic handoff through Orca

Use this reference when the skill needs the other runtime. Orca is the transport; do not build a polling process or invoke another agent through raw terminal input.

## Resolve and load

Resolve the CLI once: use `ORCA_CLI_COMMAND` if set, otherwise `orca-dev` when `ORCA_DEV_REPO_ROOT` is set, otherwise `orca-ide` on Linux, otherwise `orca`. Reuse that executable (shown below as `ORCA`). In PowerShell invoke an executable path with `&`.

Run `ORCA skills get orchestration` and follow the returned version-matched guide. If it is unavailable, report the exact failure and stop automated handoff. Do not claim that manual handoff is automatic. Do not install software, change credentials, or restart Orca automatically.

## Coordinator

The session where the user invoked project-prep remains the coordinator, whether it is Codex or Claude. It dispatches work to the actual `codex` or `claude` runtime according to the ownership table. It may perform work assigned to its own runtime directly. Workers return to this coordinator rather than dispatching the next stage themselves. This prevents reciprocal dispatch loops.

1. Write a UTF-8 task spec outside the repository. Include absolute target path, role, plan/unit and source paths, allowed files, acceptance criteria, observed command results, unresolved issues, and the return point. Review-only tasks must prohibit edits. Implementation tasks must respect the approved scope and test ownership. No commits, pushes, or implementation during preparation.
2. Start one worker in the coordinator's target workspace:

   ```text
   ORCA orchestration worker-start --environment local --worktree current --agent claude --spec-file <absolute-spec-path> --json
   ```

   Use `--agent codex` for Codex work. If the coordinator is not in the target project's workspace, use its verified existing workspace selector instead of `current`. Do not create another worktree unless isolation is needed. Do not translate Claude model aliases into Orca provider model IDs; omit model flags unless the user selected a model. Role files supply task instructions, not automatic Orca model selection.
3. Read the receipt and follow any `next` instruction. Save Task/Dispatch identifiers in the plan or session handoff. Then end the turn while waiting. Orca wakes the coordinator with questions or `worker_done`; do not poll, run a watcher, or ask the user to copy results.
4. Workers follow the dispatch preamble to ask questions and report completion. The coordinator replies through Orca when the answer is already authorized; only unresolved user decisions go to the user.
5. A completed review task can still contain blocking findings. Read its verdict before dispatching the next phase. Send corrections to the original owner with `ORCA orchestration send --to dispatch:<dispatch_id> --subject <topic> --body-file <absolute-message-path>`. End the turn and wait for the next result.
6. Run the next role only after the previous result satisfies its gate. Do not let two workers edit the same files. Keep review read-only and use a separate verification worker for Claude complex implementation.

On failed or unknown starts, follow the receipt and the guide's recovery reference. Do not retry blindly, substitute the same runtime for the other one, or report uncertain work as complete. If the coordinator session is closed, resume using the recorded identifiers and guide rather than launching duplicate work.

## Instructions for generated AGENTS.md

Add these lines to its 작업 분담 section:

```markdown
- 자동 인계는 Orca orchestration으로 한다. 시작 세션이 조정자이고 작업자는 결과를 조정자에게 반환한다. 작업자가 다음 도구를 연쇄 호출하지 않는다.
- 다른 도구가 필요하면 orchestration 스킬을 읽는다. 없으면 ORCA_CLI_COMMAND 환경 변수의 실행 파일(미설정이면 환경에 맞는 Orca CLI)로 `skills get orchestration`을 읽고 해당 버전의 절차를 따른다.
- 조정자는 역할·프로젝트 경로·계획 단위·허용 파일·완료 조건을 담은 UTF-8 명세 파일로 실제 codex 또는 claude 작업자를 호출한다. 현재 작업공간이 대상 프로젝트일 때만 `--worktree current`를 사용한다.
- 호출 영수증을 확인한 뒤 턴을 끝내고 Orca의 결과 알림으로 재개한다. 수동 복사와 폴링을 요구하지 않는다. 실패 시 오류와 복구 지침을 따르고 중복 호출하지 않는다.
- 검토 작업 완료와 검토 승인을 구분한다. 차단 지적 해결 후 다음 역할을 호출하고 검증 결과와 작업 식별자를 계획에 기록한다.
```
