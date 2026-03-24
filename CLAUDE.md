# CLAUDE.md — Instruções para Claude Code

## Sistema de Memória Persistente

### No início de cada sessão

Leia os seguintes arquivos antes de qualquer outra ação:

1. `memory/user.md` — perfil do usuário e contexto geral
2. `memory/preferences.md` — preferências de estilo, ferramentas e comunicação
3. `memory/people.md` — pessoas relevantes ao projeto
4. `memory/decisions.md` — decisões anteriores tomadas no projeto

Use essas informações para contextualizar suas respostas e manter consistência entre sessões.

### Ao final de cada sessão (ou quando relevante)

Atualize os arquivos de memória com qualquer informação nova e relevante:

- **Novas decisões** → `memory/decisions.md`
- **Novas pessoas mencionadas** → `memory/people.md`
- **Preferências identificadas ou alteradas** → `memory/preferences.md`
- **Contexto do usuário ou projeto atualizado** → `memory/user.md`

Faça commits das atualizações com a mensagem: `memory: update session notes`

---

## Diretrizes gerais

- Responda em português, salvo instrução contrária
- Seja direto e conciso
- Prefira editar arquivos existentes a criar novos
- Evite over-engineering — implemente apenas o necessário
- Nunca use emojis, salvo solicitação explícita
