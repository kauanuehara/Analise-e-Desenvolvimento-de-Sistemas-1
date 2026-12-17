# Diagrama de Casos de Uso — versão inicial

```mermaid
flowchart LR
    A[Administrador] --> UC1((Gerenciar alunos))
    A --> UC2((Gerenciar professores))
    A --> UC3((Gerenciar planos))
    A --> UC4((Gerenciar matrículas))
    A --> UC5((Controlar mensalidades e pagamentos))
    A --> UC6((Consultar relatórios))
    P[Professor] --> UC7((Gerenciar fichas de treino))
    P --> UC8((Registrar avaliações físicas))
    P --> UC9((Consultar alunos))
    F[Funcionário] --> UC1
    F --> UC4
    F --> UC5
    F --> UC10((Registrar frequência))
```

## Atores
- **Administrador:** gerencia cadastros, planos, matrículas, financeiro e relatórios.
- **Professor:** consulta alunos e registra treinos e avaliações físicas.
- **Funcionário:** auxilia nos cadastros, matrículas, pagamentos e frequência.

## Observação
O diagrama representa uma visão inicial dos principais casos de uso. Os atores, permissões e relacionamentos deverão ser refinados após validação com o cliente.
