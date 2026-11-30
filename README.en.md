# claude-env

[中文](README.md) | English

`claude-env` is a small Claude Code provider profile manager. It stores `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN`, and an optional default model for each Claude-compatible provider, then runs Claude Code through `claude --settings` to inject provider credentials at runtime via `claude-env run <name>` or shortcut commands such as `claude-<name>`.

Shortcuts do not contain URLs or tokens. Sensitive values live in the local config file, and `list` redacts tokens.

## Features

- Manage multiple Claude Code provider profiles.
- Configure an optional default model per provider.
- Update an existing provider's URL, token, default model, and auto-compact window.
- Set `CLAUDE_CODE_AUTO_COMPACT_WINDOW` (the auto-compact window) for providers with a small context window.
- Run Claude Code through `claude-env run <name> ...`.
- Suppress useless stderr notices that only apply to third-party providers.
- Upgrade with a single `claude-env upgrade` command.
- Create token-free shortcuts such as `claude-glm` and `claude-qwen`.
- Let runtime `--model` override the configured default model.
- Support Linux/macOS through `install.sh`.
- Support Windows through `install.ps1` and `.cmd` shortcuts.
- Use only the Python 3 standard library at runtime.

## Install

Linux/macOS:

```bash
curl -fsSL https://raw.githubusercontent.com/felix021/claude-env/main/install.sh | bash
```

Windows PowerShell:

```powershell
iwr https://raw.githubusercontent.com/felix021/claude-env/main/install.ps1 | iex
```

The Windows installer checks `py -3` and then `python`. If Python 3 is missing, it prints a `winget install Python.Python.3.12` instruction; it does not silently install Python for normal users.

After installation, make sure `~/.local/bin` is in `PATH`. On Windows, the installer prepends `%USERPROFILE%\.local\bin` to the user `PATH` so older shortcut commands with the same name do not win command resolution.

## Install For AI Agents

For automated agents, remote development hosts, or disposable test environments, use these non-interactive commands.

Linux/macOS:

```bash
set -e
curl -fsSL https://raw.githubusercontent.com/felix021/claude-env/main/install.sh | bash
export PATH="$HOME/.local/bin:$PATH"
claude-env --help
```

Windows PowerShell:

```powershell
$ErrorActionPreference = "Stop"
iwr https://raw.githubusercontent.com/felix021/claude-env/main/install.ps1 | iex
$env:Path = "$env:USERPROFILE\.local\bin;$env:Path"
claude-env.cmd --help
```

Agents should not write real tokens to logs, issues, pull requests, gists, or commit messages. Prefer reading provider secrets from environment variables or a secret manager.

Example:

```bash
claude-env add glm \
  --url "$PROVIDER_BASE_URL" \
  --token "$PROVIDER_TOKEN" \
  --model "glm-5-turbo" \
  -y
```

## Usage

Add a provider:

```bash
claude-env add glm \
  --url "https://provider.example/api/anthropic" \
  --token "your-token" \
  --model "glm-5-turbo"
```

If `--url` or `--token` is omitted, the command prompts interactively. Token input is hidden. If `--model` is omitted, the command also asks for an optional default model; press Enter to leave it unset and use the provider's own default model selection at runtime. The default model is stored in the `model` field of `env/settings.<name>.json`.

If the provider's real context window is smaller than what Claude Code assumes (for example a small-context model served locally), add `--auto-compact-window` to set `CLAUDE_CODE_AUTO_COMPACT_WINDOW` so auto-compact triggers early enough to stay under the provider's context limit:

```bash
claude-env add glm \
  --url "https://provider.example/api/anthropic" \
  --token "your-token" \
  --auto-compact-window 118784
```

Set this to the provider's real per-session context window (the ceiling each session may fill) — don't set it lower, and don't reserve room for the compact summary yourself. It acts as the context ceiling: Claude Code clamps the effective window to `min(model's assumed window, this value)` and auto-compacts when the session approaches `value − 33000`. Those 33000 tokens are a fixed internal buffer (~20000 output reserve + ~13000 buffer) that does not scale with the window. For example, 131072 compacts at ~98072, while 102400 compacts at ~69400.

If the provider serves several concurrent sessions from a shared context pool, use the per-session limit, not the pool total. Setting it too low makes auto-compact fire early and wastes usable context; setting it too high lets the provider overflow before compaction can help.

This setting also takes precedence over the in-session `/autocompact` command; to change it, run `claude-env update <name> --auto-compact-window <tokens>`. See `claude-env help` for the full rundown.

List profiles:

```bash
claude-env list
```

Update an existing provider (only the fields you pass are changed):

```bash
claude-env update glm \
  --url "https://new-provider.example/api/anthropic" \
  --token "new-token" \
  --model "glm-5.1" \
  --auto-compact-window 200000
```

Clear the default model or the auto-compact window:

```bash
claude-env update glm --no-model
claude-env update glm --no-auto-compact-window
```

`update` never prompts for missing fields and does not touch the shortcut itself. `env/settings.<name>.json` is saved with 2-space indentation and a trailing newline so it stays easy to read and copy.

Upgrade claude-env (downloads the latest installer and reinstalls; existing provider profiles are kept):

```bash
claude-env upgrade
```

It installs from the GitHub `main` branch by default and only upgrades: if the target version is lower than the installed one, `upgrade` restores the previous installation and exits with an error instead of silently downgrading. To downgrade on purpose, name the version explicitly:

```bash
claude-env upgrade --version 0.5.0
```

`CLAUDE_ENV_INSTALLER_URL` overrides the installer script URL and `CLAUDE_ENV_URL` overrides the source archive URL (useful for mirrors). As with `install.sh`, the upgrade executes whatever the URL provides.

Run a provider:

```bash
claude-env run glm -p "Reply with exactly: OK"
```

The command passes provider credentials via `claude --settings`, which overrides any conflicting values in `~/.claude/settings.json`.

If the `claude` executable is missing (not installed or a broken symlink), `run` prints a clear error with install instructions instead of a Python traceback.

Use the shortcut:

```bash
claude-glm -p "Reply with exactly: OK"
```

Override the default model at runtime:

```bash
claude-glm --model glm-5.1 -p "Reply with exactly: OK"
```

Remove a provider:

```bash
claude-env remove glm
```

Aliases:

```bash
claude-env rm glm
claude-env delete glm
claude-env del glm
```

## stderr Noise Suppression

With third-party providers, Claude Code prints some notices that are irrelevant to usage. `claude-env` handles them:

- `⚠ claude.ai connectors are disabled ...`: the child process is started with `ENABLE_CLAUDEAI_MCP_SERVERS=0`, so Claude Code skips loading claude.ai connectors and the warning disappears. If you export that variable yourself, your value wins.
- `[claude-code:unrecognized_model] ...` and `We're changing auto mode to no longer charge for classifier requests ...`: these have no supported switch. In headless mode (`-p` / `--print` / `--output-format` / `--input-format`), `run` filters stderr line by line and drops only these two kinds of messages; all other stderr passes through unchanged. The interactive TUI mode is not filtered.

To see the original stderr while troubleshooting:

```bash
CLAUDE_ENV_NO_STDERR_FILTER=1 claude-glm -p "say ok"
```

## File Locations

Linux/macOS:

```text
~/.local/bin/claude-env
~/.local/bin/claude-<name>
~/.local/share/claude-env/
~/.config/claude-env/providers.json
~/.config/claude-env/env/settings.<name>.json
```

Windows:

```text
%USERPROFILE%\.local\bin\claude-env.cmd
%USERPROFILE%\.local\bin\claude-<name>.cmd
%USERPROFILE%\.local\share\claude-env\
%APPDATA%\claude-env\providers.json
%APPDATA%\claude-env\env\settings.<name>.json
```

`env/settings.<name>.json` stores the URL, token, default model, and the optional `CLAUDE_CODE_AUTO_COMPACT_WINDOW`; `claude-env` tries to keep it readable and writable only by the current user where practical. `providers.json` only keeps metadata such as shortcut paths. Shortcut commands do not contain URLs or tokens. Configs from older versions are migrated automatically on install/upgrade.

## Test

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -v
```

The test suite includes a mock Anthropic-compatible provider, so `run` behavior can be verified without spending tokens or depending on real provider uptime.
