# LLMRelay Compatibility

This repository is the distribution point for LLMRelay provider compatibility updates.
Each update describes which versions of Codex, Claude Code and Google Antigravity
can use features already built into LLMRelay.

## Getting an update

In LLMRelay, open **Providers** and choose **Check for compatibility updates**.
The check is free. Daily checks are optional. If these controls are missing,
install a version of LLMRelay that supports signed updates and restart the service.

For an offline computer, download [compatibility.signed.json](https://github.com/ch4ndu/LLMRelay-Compatibility/releases/latest/download/compatibility.signed.json)
and choose **Import signed update…**. Each [release](https://github.com/ch4ndu/LLMRelay-Compatibility/releases)
contains the complete catalog and its signature. You can skip intermediate
releases. Each service keeps its own copy. Offline computers can miss
withdrawals. Import a current update if your copy expires.

The first catalog covers sign-in checks and the Single agent writer for the
reviewed Claude Code 2.1.352 build on Apple Silicon Macs. Use Opus 5.5 at
high effort in an isolated worktree. TRIP requires separate qualification.
Check the installed version again and verify your project before starting
a new session.

An update can identify a supported version or withdraw support. Signing in,
trusting a folder and verifying project access are separate steps. An update
cannot grant project access or install a provider.

## Publishing

See [Signing and publishing](SIGNING.md) for the file format and release process.
Keep signing keys, accounts, project files and test logs out of this repository.
