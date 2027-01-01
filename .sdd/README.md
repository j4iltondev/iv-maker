# SDD — Spec-Driven Development

Esta pasta organiza o desenvolvimento orientado por especificações. As especificações aprovadas descrevem o comportamento vigente do produto; cada mudança começa como uma proposta e registra seu desenho e plano antes da implementação.

## Fluxo

1. Crie `.sdd/changes/<id-da-mudanca>/` para a mudança.
2. Copie os modelos `proposal.md`, `design.md` e `tasks.md` de `templates/` para essa pasta e preencha-os.
3. Revise e aprove a proposta e o desenho antes de implementar.
4. Execute e marque as tarefas em `tasks.md`.
5. Atualize ou crie as especificações afetadas em `specs/`.
6. Ao concluir, mova a pasta da mudança para `archive/`.

Para execução com agentes, consulte `.ai/README.md`; a orquestração coordena o trabalho, enquanto este diretório permanece como fonte de verdade para especificações e mudanças.

Use nomes curtos em kebab-case, por exemplo `adicionar-login`. Mantenha cada especificação focada em uma capacidade do sistema.

## Pastas

- `specs/`: comportamento atual aprovado, organizado por capacidade.
- `changes/`: mudanças em elaboração ou implementação.
- `templates/`: modelos para manter propostas consistentes.
- `archive/`: mudanças concluídas, preservadas para histórico.
