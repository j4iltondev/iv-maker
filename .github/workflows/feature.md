# Fluxo: nova funcionalidade

## Gatilho e classificação

Use para capacidade ou comportamento novo. Sempre use SDD completo, critérios observáveis e aprovação humana antes da implementação.

## Papéis

Arquiteto-Chefe coordena e mescla análise de produto com arquitetura. Ative UX/UI para experiência visível, Desenvolvedor para implementação, Qualidade para estratégia/evidência e DevOps para operação, pipeline ou infraestrutura. CEO participa de prioridade, limite de risco e decisões estratégicas.

## Etapas

1. CEO fornece objetivo, prioridade e restrições estratégicas; Arquiteto-Chefe consulta especificações/contexto e cria `.sdd/changes/<id>/`.
2. Arquiteto-Chefe é o único escritor de `proposal.md`, definindo problema, escopo e critérios; incorpora contribuições UX/UI sem delegar autoria do mesmo artefato.
3. Arquiteto-Chefe é o único escritor de `design.md` e `tasks.md`, registrando abordagem, impactos, dependências, atribuições e arquivos sem sobreposição.
4. Pessoa responsável aprova proposta, desenho aplicável e tarefas. Sem aprovação, não iniciar implementação.
5. Especialistas operacionais executam somente suas áreas atribuídas e registram evidências. Qualidade pode ser responsável pelos arquivos de teste atribuídos.
6. Arquiteto-Chefe integra as entregas e encaminha achados para correção ao responsável; Qualidade conclui a revisão conforme os critérios.
7. Arquiteto-Chefe atualiza especificações afetadas e entrega evidências ao CEO; a pessoa responsável dá aceite humano e a mudança é arquivada conforme `.sdd/README.md`.

## Parada

Parar se escopo, custo, comportamento ou compatibilidade divergir do aprovado; encaminhar decisão estratégica ao CEO e aprovação à pessoa responsável.
