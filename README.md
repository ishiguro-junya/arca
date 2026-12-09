# Arca

## 🧭 AI Guideline

See [AGENTS.md](./AGENTS.md) for the AI Guidelines.

With the default Project instructions setting, Claude Code reads `AGENTS.md` directly when no project `CLAUDE.md` or `CLAUDE.local.md` applies. [Claude Code documentation](https://code.claude.com/docs/en/memory#agents-md)

To apply these guidelines across projects, run the command for your tool from the Arca repository root.
Claude Code reads user-wide instructions from `~/.claude/CLAUDE.md`.

```shell
# Codex
ln -sfn "$(pwd)/AGENTS.md" ~/.codex/AGENTS.md

# Claude Code
ln -sfn "$(pwd)/AGENTS.md" ~/.claude/CLAUDE.md
```

## 🧩 Plugins

- [imozuru](./plugins/imozuru/README.md) は、MaryCache の imozuru をベースにした、原文調査・引用照合・新着確認用の Codex プラグインです。
- [pstack](./plugins/pstack/README.md) は、Lauren Tan の pstack をベースにした、実装・検証・レビューを進行する Codex プラグインです。

## 📚 Documents

- [my-stack](./docs/my-stack.md)

## 🔗 References

- [front-end-frameworks](https://2025.stateofjs.com/en-US/libraries/front-end-frameworks/)
- [skills.sh](https://www.skills.sh/)

## ⚖️ Licence

[MIT License](LICENSE)
