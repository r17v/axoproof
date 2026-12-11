# AxoProof - Repository Engineering & OSS Hygiene Rules

> Single-Master Rules (`CLAUDE.md` is symlinked to this file). This is a **100% generic Open-Source repository**.

## 1. Strict Public OSS Privacy Firewall (Non-Negotiable)
- **Zero Private Data:** Keep English as the default language for OSS artifacts/messages and never commit proprietary client names, brand names, internal project names, local OS usernames, private domains, or server IP addresses in source code, tests, comments, fixtures, docs, or Git history.
- **Mandatory Privacy Scan:** Run `axoloom guard .` and confirm `0 findings` before every commit or push.

## 2. Runtime & Dependency Constraints
- **100% Python 3.10+ Stdlib Only:** Never introduce third-party `pip` runtime dependencies into core verification scripts. Preserve zero-install portability across Linux and macOS.
- **Zero Uninvited Browser Popups:** AI agents running `axoproof verify` in headless/chat sessions must pass `--format markdown` and MUST NOT pass `--open`.
- **Self-Repair Loop:** When `axoproof verify` returns `HOLD_RELEASE` (exit code `2`), diagnose and repair failing defects iteratively (up to 3 rounds) before declaring completion.

## 3. Verification Gates
```bash
ruff check . && python3 -m pytest -q
axoloom guard .
```
