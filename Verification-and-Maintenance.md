# Verification and Maintenance

## Full verification

```bash
zsh -ic 'python3 --version; python3.14 --version; node --version; bun --version; rustc --version; flutter doctor -v | rg "No issues found|\\[✗\\]"; claude --version; opencode --version; gemini --version; codex --version'
```

## Update flow

```bash
git pull
./install-macos.sh --start-orbstack
```

## Homebrew maintenance

```bash
brew update
brew upgrade
brew cleanup
brew outdated --json=v2
```
