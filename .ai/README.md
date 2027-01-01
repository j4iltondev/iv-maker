# Orquestração de desenvolvimento com IA

Esta estrutura organiza os papéis, fluxos e contexto usados por agentes de IA no desenvolvimento. As especificações e mudanças de produto continuam centralizadas em `.sdd/`.

## Estrutura

- `agents/`: responsabilidades e limites de cada agente.
- `workflows/`: sequências de trabalho, entradas, saídas e pontos de revisão.
- `prompts/`: instruções reutilizáveis chamadas pelos fluxos.
- `policies/`: regras comuns de qualidade, segurança e uso de ferramentas.
- `context/`: contexto estável do projeto; não duplique especificações aqui.
- `templates/`: modelos de handoff e relatórios entre agentes.
- `runs/`: registros de execuções, decisões e resultados. Não guardar segredos ou credenciais.

## Fluxo sugerido

1. O orquestrador recebe uma tarefa e localiza a especificação correspondente em `.sdd/specs/`.
2. O analista registra a mudança em `.sdd/changes/<id>/` usando os modelos SDD.
3. Após revisão da proposta e do desenho, o desenvolvedor implementa as tarefas aprovadas.
4. O revisor verifica a implementação contra critérios e especificações.
5. Atualize `.sdd/specs/` e arquive a mudança conforme o fluxo descrito em `.sdd/README.md`.

Agentes devem trocar resultados explícitos usando `templates/handoff.md`. O fluxo não substitui revisão humana quando ela for exigida pelo projeto.
