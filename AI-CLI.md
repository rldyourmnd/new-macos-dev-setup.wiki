# AI CLI

Module: `scripts/bootstrap/modules/technologies/ai-cli.sh`

## Installation sources

- Claude Code: official curl installer (`claude.ai`)
- OpenCode: official curl installer (`opencode.ai`)
- Gemini CLI: Homebrew formula (`gemini-cli`)
- Codex: Homebrew cask (`codex`)

## Compatibility safeguards

- Removes wrong GUI `gemini` cask if present
- Re-links `node@24` after Gemini CLI install to preserve JS runtime policy

## Verification

```bash
claude --version
opencode --version
gemini --version
codex --version
```
