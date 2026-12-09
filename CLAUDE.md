<!-- As regras comuns ficam em AGENTS.md, importado abaixo, para servir também a outras ferramentas (Codex, Cursor). Aqui ficam só notas do Claude Code. Comentários HTML como este não entram no contexto. Mantenha este arquivo e o AGENTS.md juntos com menos de 200 linhas. -->
@AGENTS.md

## Claude Code

- Se o AGENTS.md ainda tiver a marca `ONBOARDING:PENDENTE`, o sistema não foi configurado. Antes de qualquer outra coisa, sugira rodar `/onboarding`.
- Regras por área ficam em `.claude/rules/` e carregam quando você abre arquivos daquela área. Procedimentos que se repetem viram skill em `.claude/skills/`.
- Quando o usuário corrigir algo que deve valer nas próximas sessões, ofereça `/calibrar` em vez de guardar a lição em silêncio.
- Entrega de nível 2 ou 3 em `risco.md` passa pelo subagente `revisor` no fim, com o pedido original junto. Ele sempre acha algo: corrija o que for problema real.
- Use subagente quando a tarefa for ler muitos arquivos ou puder ser dividida pelo contexto que cada parte precisa, para manter esta conversa limpa. Tarefa simples, faça direto.
- O kit de ferramentas (Python, Firecrawl, Playwright e as outras) e quando usar cada uma estão em `ferramentas.md`. Se faltar uma que a tarefa pede, ofereça `/ferramentas`.
- Ao compactar a conversa, preserve: decisões tomadas, números com a fonte de cada um, arquivos alterados e próximos passos.
