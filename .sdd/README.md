# SDD — Spec-Driven Development

Esta pasta organiza especificações e mudanças de produto. As especificações aprovadas descrevem o comportamento vigente; mudanças relevantes registram proposta, desenho e tarefas antes da implementação. A orquestração e a classificação por risco estão descritas em `.ai/`.

## Fluxo

1. Para funcionalidades ou mudanças relevantes, crie `.sdd/changes/<id-da-mudanca>/` e copie `proposal.md`, `design.md` e `tasks.md` de `templates/`.
2. Registre problema, critérios, abordagem, impactos e tarefas. O desenho deve ser proporcional ao risco: uma decisão local pode ser registrada brevemente.
3. Obtenha aprovação humana da proposta e do desenho aplicável antes de implementar mudanças de produto, arquitetura, dados, custo ou compatibilidade. Tarefas locais e reversíveis que já estejam cobertas por critérios aprovados podem usar registro mínimo, conforme `.ai/workflows/`.
4. Execute tarefas atribuídas e registre verificações e resultados.
5. Atualize ou crie especificações afetadas em `specs/`.
6. Após revisão e aceite humano, mova a pasta SDD completa para `archive/`.

Use nomes curtos em kebab-case, por exemplo `adicionar-login`. Mantenha cada especificação focada em uma capacidade do sistema.

## Pastas

- `specs/`: comportamento atual aprovado, organizado por capacidade.
- `changes/`: mudanças em elaboração ou implementação.
- `templates/`: modelos para propostas, desenhos, tarefas e especificações.
- `archive/`: mudanças concluídas, preservadas para histórico.
