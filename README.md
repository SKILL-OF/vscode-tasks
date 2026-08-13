# vscode-tasks

A practical skill for executing and debugging VS Code tasks without confusing them with agent terminals.

## Core Rule

A command run by `run_in_terminal` is not evidence that a VS Code task works. A task is executed by VS Code's task service, in a task-owned terminal, with its own shell and environment. Validate the task through the task runner that actually launched it.

For durable processes, use a VS Code task. Use an agent terminal only for short inspection commands, never as a substitute for task ownership.

## Tool Boundaries

The available task operations are not interchangeable:

- `create_and_run_task` can create a task definition and execute it immediately in the VS Code task system. In this harness it accepts `type: "shell"`.
- `run_task` runs an already registered task by task identifier. In the observed harness it reported `Task not found` for labels visible in `.vscode/tasks.json`, while `create_and_run_task` successfully executed a newly created task. Treat that as a task-registry or reload boundary, not a command failure.
- `run_in_terminal` starts an agent-controlled terminal command. It does not validate task registration, task shell selection, task cwd, or task presentation.
- A task terminal can remain visible after completion and may be reused. That is normal task lifecycle behavior, not proof of a daemon.

Record which operation produced the evidence.

## Minimal Task

Start with a short, foreground task:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "validation: hello",
      "type": "process",
      "command": "node",
      "args": ["${workspaceFolder}/scripts/hello-world.mjs"],
      "problemMatcher": [],
      "presentation": {
        "reveal": "always",
        "panel": "dedicated",
        "showReuseMessage": false,
        "clear": true
      }
    }
  ]
}
```

Use a real project command, not an inline shell expression. Put the command in `package.json` and give it a focused test before introducing a background task.

## Shell and Path Lessons

1. `type: "process"` invokes the executable with arguments. It avoids shell quoting and metacharacter interpretation.
2. `type: "shell"` goes through the configured task shell. On Windows this may be Git Bash, PowerShell, or another configured profile; do not assume the agent terminal's shell.
3. A Windows path containing spaces or special characters can be corrupted when a shell task receives an unquoted path. Prefer `type: "process"` for Node commands and pass `${workspaceFolder}/...` as an argument.
4. The task output identifies the actual shell command. Read it. In the observed workspace, a shell task was launched by `C:\Program Files\Git\bin\bash.exe` and failed because the Windows path was transformed before Node received it.
5. `cwd` and `workspaceFolder` are separate evidence points. Print `process.cwd()`, `process.execPath`, `process.version`, `ComSpec`, `SHELL`, and `TERM` from a task probe when debugging.
6. A successful direct terminal command proves none of these task properties.

## Registry and Reload Debugging

When `run_task` reports `Task not found`:

1. Confirm the active workspace folder and the exact `.vscode/tasks.json` path.
2. Parse the JSON independently.
3. Confirm the label or task identifier in the current file.
4. Run a known pre-existing task label and a newly created task label.
5. Use `create_and_run_task` as the independent task-service check if it is available.
6. If creation/execution works but lookup fails, classify the issue as task registry staleness, workspace identity mismatch, or tool adapter mismatch.
7. Reload the task registry or window through a supported VS Code command before retrying lookup.
8. Do not “fix” a registry problem by launching the command in `run_in_terminal`.

The current harness demonstrated this exact split: `run_task` could not resolve `workspace: task hello` or `validation: hello world`, while `create_and_run_task` executed `node scripts/task-hello.mjs` and returned task-terminal output.

## Background Tasks

Only after the foreground task passes:

- Set `isBackground: true`.
- Add a problem matcher with an explicit readiness pattern.
- Use `presentation.reveal: "never"` only when readiness is already observable elsewhere.
- Prefer explicit `runOptions.runOn` only after manual execution is proven.
- Keep the process task-owned; do not launch the same daemon synchronously in an agent terminal.
- Verify startup, readiness, shutdown, and duplicate-start behavior.

A task being configured as background is not proof that it started. A terminal process being alive is not proof that VS Code owns it.

## Evidence Record

For every task wall, record:

- workspace root and `.vscode/tasks.json` path;
- task label and task type;
- task operation used (`create_and_run_task`, `run_task`, or neither);
- task terminal cwd, executable, Node version, and shell;
- exact stdout/stderr and exit code;
- whether the task registry had to be reloaded;
- whether the command was foreground or background;
- readiness and shutdown evidence for durable processes.

Use `pass`, `fail`, or `blocked`. Never convert `Task not found` into a command failure or a command success into task success.

## Anti-Patterns

- Running a long-lived process through synchronous `run_in_terminal`.
- Assuming the terminal shell and task shell are identical.
- Passing a Windows path with spaces through a shell task without verifying quoting.
- Using `run_task` before confirming that the current task registry sees the workspace file.
- Creating a background daemon before a foreground hello task passes.
- Treating a task definition that parses as evidence that the task executed.
- Treating a task process as evidence that the intended chat, window, or session was identified.

## First Validation Wall

The first acceptable milestone is boring:

1. A real `package.json` exists.
2. `npm test` passes a focused test.
3. A foreground VS Code task executes the same command.
4. Its task terminal output and exit code are captured.
5. The task environment is recorded.

Only then should task discovery, session identity, window identity, chat-pane identity, input ownership, model/profile matching, or pulse transport be investigated.
