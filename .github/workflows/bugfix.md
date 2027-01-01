# Fluxo: correção de defeito

## Gatilho e classificação

Use quando o comportamento falhar em relação ao esperado. Causa local, reversível e com critério claro usa registro mínimo. Causa que envolve arquitetura, dados, comportamento de produto ou compatibilidade usa SDD completo e aprovação humana antes de implementar.

## Papéis

Arquiteto-Chefe coordena. Desenvolvedor corrige. Acione UX/UI se mudar interação, Qualidade para risco relevante de regressão e DevOps se envolver pipeline, ambiente, infraestrutura ou observabilidade. CEO só participa de prioridade, risco ou decisão estratégica.

## Etapas

1. Arquiteto-Chefe registra resultado esperado, reprodução, critério de sucesso e atribuição de escrita. No fluxo SDD completo, é o único escritor de `proposal.md`, `design.md` e `tasks.md`.
2. Arquiteto-Chefe obtém aprovação humana quando a classificação exigir e atribui arquivos sem sobreposição ao especialista operacional pertinente.
3. O especialista corrige dentro da atribuição e relata arquivos e verificações executadas.
4. Qualidade verifica o critério e regressões relacionadas quando necessário. Achados retornam pelo Arquiteto-Chefe ao responsável da implementação.
5. Arquiteto-Chefe atualiza especificações se o comportamento normativo mudou, consolida evidências e encaminha conclusão para aceite humano.

## Parada

Pausar a parte afetada se reprodução ou resultado esperado não estiver claro, se surgir mudança de escopo ou se for preciso editar arquivos sem atribuição. Escalar ao CEO somente decisões estratégicas.
