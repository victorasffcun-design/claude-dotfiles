# Claude Code Dotfiles

Configuração do Claude Code — plugins, skills e settings.

## Como usar em outro computador

1. **Instale o Claude Code** (baixe em [claude.ai/download](https://claude.ai/download))

2. **Clone este repo e copie os arquivos:**

```bash
git clone https://github.com/SEU_USUARIO/claude-dotfiles
cp claude-dotfiles/.claude/settings.json ~/.claude/settings.json
cp claude-dotfiles/.claude/installed_plugins.json ~/.claude/plugins/installed_plugins.json
cp claude-dotfiles/.claude/cartoon-3d-short.skill ~/.claude/skills/cartoon-3d-short.skill
```

> No Windows, `~/.claude` = `C:\Users\SEU_USUARIO\.claude`

3. **Abra o Claude Code** — ele detecta os plugins e instala automaticamente.

## Plugins instalados

- `superpowers` — skills de workflow (brainstorming, debugging, etc.)
- `frontend-design` — design de UI
- `code-review` — revisão de código
- `supabase` — integração Supabase
- `serena` — assistente de código
- `impeccable` — design system

## Skills customizadas

- `cartoon-3d-short.skill` — pipeline de vídeo 3D curto (Causos do Escuro)
