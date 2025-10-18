# Working Agreements (Robin + Jarvis)

Fluxo
1) Você → Robin: descreve o que quer em linguagem simples.
2) Robin: faz até 3 perguntas, fecha o escopo e entrega a “Mensagem ao Jarvis”.
3) Você → Jarvis: cola a mensagem e solicita execução incremental com diffs.
4) Jarvis: aplica passos pequenos, instrumenta eventos, sugere commits e checklist para PR.
5) Revisão (opcional, pelo Robin) → Commit/Push → PR → Merge.

Conventional Commits
- feat: nova funcionalidade
- fix: correção
- docs: documentação
- chore: manutenção/configuração
- refactor: refatoração sem mudar comportamento
- test, ci: conforme necessário

Branches
- tipo/descricao-curta (ex.: feat/bonus-route, chore/agents-setup)

Critérios de aceitação (sempre que possível)
- O que deve aparecer e onde (arquivos/rotas).
- Como validar manualmente (3 a 5 passos).
- Eventos: page_view/cta_view/cta_click com propriedades mínimas.

Acessibilidade e UX
- Títulos, rótulos e foco corretos.
- Contraste e responsividade adequados.
- Elementos interativos com role/aria pertinentes.

PR Checklist (sugerido)
- [ ] Objetivo do PR
- [ ] Mudanças principais (bullets)
- [ ] Como validar (passo a passo)
- [ ] Eventos instrumentados (nome + props)
- [ ] Riscos e rollback
- [ ] Evidências (prints ou passos)