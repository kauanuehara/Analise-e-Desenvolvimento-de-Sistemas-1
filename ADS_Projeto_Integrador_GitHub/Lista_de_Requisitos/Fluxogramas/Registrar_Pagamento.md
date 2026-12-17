# Fluxograma — Registrar pagamento

```mermaid
flowchart TD
    A([Início]) --> B[Informar identificação do aluno]
    B --> C{Aluno encontrado?}
    C -- Não --> D[Exibir aluno não encontrado]
    D --> Z([Fim])
    C -- Sim --> E[Consultar mensalidade]
    E --> F{Existe mensalidade pendente?}
    F -- Não --> G[Exibir que não há pendência]
    G --> Z
    F -- Sim --> H[Informar valor e data do pagamento]
    H --> I{Valor cobre o total devido?}
    I -- Sim --> J[Registrar pagamento e marcar mensalidade como paga]
    I -- Não --> K[Registrar pagamento parcial, se permitido]
    J --> L[Exibir confirmação]
    K --> L
    L --> Z
```
