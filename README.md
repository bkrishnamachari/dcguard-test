# DCG Test Repo

Testing [Destructive Command Guard](https://github.com/Dicklesworthstone/destructive_command_guard) — a hook that blocks dangerous commands from AI coding agents before they execute.

## Files

- **dcg-tutorial-slides.html** — 13-slide presentation explaining what dcg does, how it works, and whether you should install it
- **dcg-playground.html** — Interactive simulator where you can type commands and see if dcg would block or allow them

## Quick Install dcg

```powershell
# Windows (PowerShell)
irm https://raw.githubusercontent.com/Dicklesworthstone/destructive_command_guard/master/install.ps1 | iex
```

```bash
# Linux/macOS/WSL
curl -fsSL "https://raw.githubusercontent.com/Dicklesworthstone/destructive_command_guard/master/install.sh" | bash -s -- --easy-mode
```

## Test It

```bash
dcg test "git reset --hard HEAD"   # BLOCKED
dcg test "rm -rf ./src"            # BLOCKED
dcg test "git status"              # ALLOWED
```
