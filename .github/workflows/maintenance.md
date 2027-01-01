# Fluxo: manutenção

## Gatilho e classificação

Use para alteração interna, atualização de dependência ou melhoria técnica. Mudança local e reversível com critérios claros usa registro mínimo. Mudança de arquitetura, migração, dependência relevante, infraestrutura ou compatibilidade usa SDD completo e aprovação humana prévia.

## Papéis

Arquiteto-Chefe coordena. Acione Desenvolvedor para código, DevOps para pipeline/ambiente/infraestrutura, Qualidade conforme risco de regressão e UX/UI para interface. CEO participa apenas quando houver prioridade, risco ou decisão estratégica.

## Etapas

1. Arquiteto-Chefe registra motivação, resultado esperado, critérios, atribuição de escrita e, no fluxo completo, cria `.sdd/changes/<id>/` como único escritor de `proposal.md`, `design.md` e `tasks.md`.
2. Obtém aprovação humana para mudanças relevantes e atribui áreas sem sobreposição aos especialistas operacionais.
3. Especialistas implementam dentro das atribuições e relatam verificações e desvios.
4. Qualidade verifica critérios e regressões quando necessário; achados retornam pelo Arquiteto-Chefe ao responsável.
5. Arquiteto-Chefe atualiza especificações somente se contrato ou comportamento documentado mudou, consolida evidências e encaminha para aceite humano; mudanças SDD completas são arquivadas.

## Parada

Pausar se aparecer alteração de comportamento, migração, dependência, infraestrutura ou impacto de compatibilidade não previsto; encaminhar decisão estratégica ao CEO e aprovação à pessoa responsável.
