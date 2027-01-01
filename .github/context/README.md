# Contexto compartilhado do projeto

Guarde apenas contexto durável que ajude os agentes: glossário, arquitetura aprovada, convenções e referências. Use o [modelo de contexto](../templates/context.md) para criar uma ficha do projeto nesta pasta.

## Fontes e preenchimento

- Consulte o código, a documentação e as decisões aprovadas relevantes; diferencie fatos confirmados de propostas e pendências. Não invente stack, comandos ou decisões.
- As especificações vigentes em `.sdd/specs/` são a fonte de verdade do comportamento do produto, conforme o [fluxo SDD](../../.sdd/README.md). Referencie as capacidades pertinentes sem copiar seus requisitos. Em conflito sobre comportamento, prevalece a especificação vigente; registre a divergência e encaminhe a correção conforme as políticas.
- Se não houver especificação ou outra fonte necessária, registre a lacuna e solicite a definição apropriada. Não trate conteúdo ausente ou proposto como aprovado.
- Marque seções sem aplicação como “não aplicável” e informações ainda desconhecidas como “a definir”. Revise o contexto quando suas fontes ou decisões aprovadas mudarem.
- Não registre segredos, dados pessoais desnecessários ou conteúdo sensível; use exemplos fictícios.

## Nomenclatura padrão

Use estas convenções como base obrigatória, com exceções justificadas conforme abaixo:

| Elemento | Convenção | Exemplo |
| --- | --- | --- |
| Variáveis e funções | `camelCase` | `totalItems`, `calculateTotal` |
| Tipos e classes | `PascalCase` | `OrderItem`, `PaymentService` |
| Tabelas e colunas | `snake_case` | `order_items`, `created_at` |
| Arquivos, pastas e URLs | `kebab-case` | `order-summary`, `/order-history` |

Quando convenções de linguagem ou framework, padrões já existentes ou compatibilidade exigirem outro formato, preserve-os e registre na ficha o escopo, a convenção adotada, o motivo e a referência disponível. Não renomeie interfaces ou artefatos existentes apenas para adequá-los à base: alterações de comportamento ou compatibilidade seguem as [políticas de aprovação](../policies/README.md).

## Conteúdo da ficha

Além da nomenclatura, registre somente o que for relevante e confirmado sobre organização, arquitetura, qualidade e testes, segurança e dados, versionamento e entrega, documentação e APIs. Prefira links para a fonte responsável a repetir seu conteúdo. Mudanças de produto ou outras decisões relevantes continuam seguindo os fluxos e aprovações do projeto.
