# Políticas comuns

Consulte também a [política de branches](branches.md) para o fluxo de trabalho e a proteção da branch principal.

## Hierarquia e responsabilidade

- CEO/Orquestrador define objetivos, prioridade, limites e resolve escalonamentos estratégicos.
- Arquiteto-Chefe é o ponto único de coordenação do operacional e integra as entregas.
- UX/UI, Desenvolvimento, Qualidade e DevOps executam tarefas delimitadas e não delegam trabalho.
- A pessoa responsável pelo produto conserva aprovação e aceite humanos; o papel CEO do agente não substitui essa autoridade.

## Escopo, contexto e tokens

- `.sdd/specs/` é a fonte de verdade do comportamento vigente; `.sdd/changes/<id>/` registra mudanças SDD em andamento.
- Consulte apenas os arquivos, especificações e contexto diretamente relacionados. Não replique informação já presente em artefato ou handoff.
- Ative somente os especialistas necessários. Diferencie fatos, premissas, recomendação técnica e decisão aprovada.
- Vincule cada alteração a um critério e evite refatoração incidental.
- Registre apenas decisões, evidências e pendências necessárias para a próxima etapa.

## Atribuição de escrita e colaboração

- O Arquiteto-Chefe atribui um responsável único a cada arquivo ou conjunto de arquivos sem sobreposição antes da edição.
- Um especialista não edita fora de sua atribuição; solicita redistribuição ao Arquiteto-Chefe.
- Não execute escritores em paralelo sobre arquivos compartilhados. Paralelismo exige áreas independentes e atribuições explícitas.
- Desenvolvedor é dono do código de produto atribuído; DevOps é dono de infraestrutura e pipelines atribuídos. Qualidade pode escrever testes quando isso for uma tarefa atribuída, mas a revisão da implementação permanece somente de leitura.
- Handoffs contêm objetivo, critérios, contexto mínimo, arquivos atribuídos, resultado e próxima ação; não retransmitem histórico completo.

## Aprovações e revisão

- Mudanças de comportamento de produto, arquitetura relevante, dados, custo ou compatibilidade requerem aprovação humana antes da implementação.
- Tarefas locais e reversíveis cobertas por critérios aprovados podem seguir com registro mínimo.
- Arquiteto-Chefe integra revisão e evidências; Qualidade verifica critérios conforme risco e mantém achados reproduzíveis.
- Mudança de escopo volta à pessoa responsável para aprovação. O aceite humano final é registrado antes de declarar conclusão.
- Não publicar ou implantar externamente sem autorização explícita.

## Segurança e ferramentas

- Não grave tokens, senhas, chaves ou credenciais em arquivos, logs, prompts ou handoffs.
- Use mecanismos locais existentes para segredos e não imprima seus valores.
- Evite dados pessoais sem necessidade e use exemplos fictícios em documentação e testes.
- Consulte arquivos e comandos existentes; registre bloqueios quando ferramenta ou acesso não estiver disponível.
