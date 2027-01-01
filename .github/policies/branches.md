# Política de branches

## Fluxo

O projeto segue GitHub Flow:

1. Parta da versão atual da branch padrão, `main`, e crie uma branch para a mudança.
2. Faça as alterações e verificações pertinentes nessa branch, respeitando o escopo e as aprovações exigidas pelas [políticas comuns](README.md).
3. Abra um pull request (PR) para `main`, descrevendo a mudança, as verificações e eventuais pendências.
4. Integre a mudança por meio do PR e, quando apropriado, remova a branch de trabalho depois do merge.

Não há aprovação mínima de revisão no PR nem checks obrigatórios de CI definidos por esta política. Aprovações humanas de produto e outras aprovações previstas nas políticas comuns continuam necessárias quando aplicáveis. Mantenha os métodos de merge habilitados no repositório; esta política não escolhe um método exclusivo.

## Nomes de branches

Use um prefixo seguido de uma descrição curta em kebab-case:

| Prefixo | Uso | Exemplo |
| --- | --- | --- |
| `feature/` | Nova funcionalidade | `feature/adicionar-busca` |
| `fix/` | Correção de defeito | `fix/corrigir-validacao` |
| `chore/` | Manutenção interna | `chore/atualizar-dependencias` |
| `docs/` | Documentação | `docs/atualizar-guia` |
| `hotfix/` | Correção urgente | `hotfix/corrigir-falha` |

O prefixo `hotfix/` não dispensa PR nem aprovações exigidas.

## Proteção da branch principal

Não há regra de proteção configurada para `main`. O fluxo de PR descrito acima é uma política de trabalho, não um bloqueio imposto pelo GitHub. Verifique as configurações do repositório antes de presumir qualquer proteção.
