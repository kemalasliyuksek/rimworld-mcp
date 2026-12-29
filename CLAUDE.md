@AGENTS.md

# Claude Code only

Shared rules are in `AGENTS.md`; only what is specific to Claude Code goes here.

- Inside the sandbox `dotnet test` fails because it cannot open a named pipe. Use `dotnet run --project mod/Tests` instead.
