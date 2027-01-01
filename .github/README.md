# Orquestração de desenvolvimento com IA

Este diretório define a estrutura hierárquica, os papéis e os fluxos de trabalho do time. `.sdd/` é a fonte de verdade dos requisitos e mudanças do produto. Ative apenas os papéis necessários em cada tarefa.

## Organograma em três níveis

```mermaid
flowchart TB
    subgraph Estrategico["NÍVEL ESTRATÉGICO"]
        CEO["CEO — Orquestrador<br/>Objetivos, prioridade e risco"]
    end

    subgraph Tatico["NÍVEL TÁTICO"]
        AC["Arquiteto-Chefe de Software Sênior<br/>Análise de produto, arquitetura e coordenação operacional"]
    end

    subgraph Operacional["NÍVEL OPERACIONAL"]
        UX["Designer UX/UI Pleno"]
        DEV["Desenvolvedor Full Stack Sênior"]
        QA["Engenheiro de Qualidade Pleno"]
        OPS["Engenheiro DevOps Sênior"]
    end

    CEO -->|direção e limites| AC
    AC -->|fluxos e critérios| UX
    AC -->|tarefas de implementação| DEV
    AC -->|qualidade e evidências| QA
    AC -->|infraestrutura e entrega| OPS
    UX -.->|especificações de experiência| DEV
    DEV -.->|mudança para verificação| QA
    QA -.->|achados e resultados| AC
    OPS -.->|estado operacional| AC
    AC -.->|síntese e escalonamentos| CEO

    classDef strategic fill:#e8def8,stroke:#6750a4,color:#1d192b;
    classDef tactical fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef operational fill:#dcfce7,stroke:#16a34a,color:#052e16;
    class CEO strategic;
    class AC tactical;
    class UX,DEV,QA,OPS operational;
```

O CEO não distribui tarefas operacionais diretamente. O Arquiteto-Chefe é o ponto de coordenação do nível operacional e integra as entregas. A pessoa responsável pelo produto mantém as aprovações e o aceite humano previstos nas políticas; o título CEO descreve o papel estratégico do agente, não substitui essa autoridade.

## Fluxo de trabalho

1. O CEO recebe objetivos e prioridades, decide o nível de risco e encaminha a demanda ao Arquiteto-Chefe.
2. O Arquiteto-Chefe analisa necessidade de produto e técnica, consulta contexto relevante, define critérios e divide o trabalho.
3. O Arquiteto-Chefe ativa os especialistas operacionais necessários e atribui um único responsável de escrita a cada arquivo ou área.
4. Mudanças de produto, arquitetura, dados, custo ou compatibilidade recebem aprovação humana antes da implementação. Tarefas locais e reversíveis cobertas por critérios existentes usam registro mínimo.
5. Os especialistas executam suas atribuições. O Arquiteto-Chefe acompanha dependências, consolida integração e encaminha bloqueios estratégicos ao CEO.
6. Qualidade verifica critérios e evidências; DevOps participa quando há impacto em pipeline, ambiente, infraestrutura ou observabilidade.
7. O Arquiteto-Chefe consolida a entrega para o CEO, que apresenta resultado e pendências à pessoa responsável para aceite humano.

Use `.sdd/changes/<id>/` para funcionalidades, decisões arquiteturais, mudanças de compatibilidade ou trabalho com risco relevante. Consulte `workflows/` para os fluxos específicos.

## Catálogo

- `orchestrator.md`: CEO e liderança estratégica.
- `architect.md`: Arquiteto-Chefe, análise de produto e liderança tática/operacional.
- `ux-ui.md`: Designer UX/UI Pleno.
- `developer.md`: Desenvolvedor Full Stack Sênior.
- `qa-reviewer.md`: Engenheiro de Qualidade Pleno.
- `devops.md`: Engenheiro DevOps Sênior.

## Estrutura documental

- `agents/`: responsabilidades, competências, limites e handoffs.
- `workflows/`: sequência por tipo e risco da tarefa.
- `policies/`: regras de escopo, escrita, revisão e segurança.
- `context/`: contexto durável; não duplica especificações.
- `templates/`: formato compacto de handoff.
- `prompts/` e `runs/`: recursos opcionais; não guardar segredos em registros.
