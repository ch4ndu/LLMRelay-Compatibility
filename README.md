# LLMRelay Compatibility

This repository is the distribution point for LLMRelay provider compatibility updates.
Each update describes which versions of Codex, Claude Code and Google Antigravity
can use features already built into LLMRelay.

**Status** — Setup in progress. No compatibility catalog has been published yet.
The installed app still uses its bundled compatibility information.

## Getting an update

Once available, each [release](https://github.com/ch4ndu/LLMRelay-Compatibility/releases)
will contain a single file named `compatibility.signed.json`. It includes the
complete catalog and its signatures. Online checks and offline imports will use
the same file. You can skip intermediate releases.

An update can identify a supported version or withdraw support. Signing in,
trusting a folder and verifying project access are separate steps. An update
cannot grant project access or install a provider.

## Publishing

See [Signing and publishing](SIGNING.md) for the file format and release process.
Keep signing keys, accounts, project files and test logs out of this repository.
