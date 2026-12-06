# lull releases

Binary releases of **lull**, a command-line tool that reads a coding agent's session transcript on
your machine and shows where the session's wall-clock time went.

Site: https://vannt-dev.github.io/lull/

This repository holds release files only. The source code is not public.

## What it reports

- Five buckets that always add up to 100%: model, tool runs, waiting on you, hand-approved
  calls, and away. Idle time beyond the away threshold (15 minutes by default) counts as away,
  so a session left open overnight does not read as hours of work.
- Repeated commands (shell commands and MCP calls), and denied calls that were tried again.
- The longest idle gaps, each with a reason.

It reads Claude Code transcripts (`~/.claude/projects/<project>/<session>.jsonl`) and Codex
rollouts (`~/.codex/sessions/**/*.jsonl.zst`). Everything runs locally: lull makes no network
requests and sends nothing anywhere.

## Install

1. Open the [latest release](https://github.com/vannt-dev/lull-releases/releases/latest).
2. Download the archive for your system: Windows, macOS or Linux, amd64 or arm64.
3. Check it against `checksums.txt`, for example `sha256sum -c checksums.txt --ignore-missing`.
4. Unpack it and put `lull` (`lull.exe` on Windows) somewhere on your `PATH`.

## Use

```
lull                       # newest Claude Code session
lull --session <path>      # a specific .jsonl or .jsonl.zst
lull --away-threshold 10m  # idle beyond this counts as away (default 15m)
lull --json                # machine-readable output
lull --version
```

The table labels are in Vietnamese.

## Licence

lull is free to use, personal or commercial, and may be shared as the unmodified release archives.
See [LICENSE](LICENSE). It includes third-party software under its own licences:
[THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES). Both files are also inside every release archive.

## Feedback

Open an issue in this repository.
