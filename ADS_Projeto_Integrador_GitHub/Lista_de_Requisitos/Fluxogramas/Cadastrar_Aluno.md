# Fluxograma — Cadastrar aluno

```mermaid
flowchart TD
    A([Início]) --> B[Informar dados do aluno]
    B --> C{Campos obrigatórios preenchidos?}
    C -- Não --> D[Solicitar preenchimento]
    D --> B
    C -- Sim --> E{CPF já cadastrado?}
    E -- Sim --> F[Exibir aviso de cadastro existente]
    F --> Z([Fim])
    E -- Não --> G[Salvar cadastro]
    G --> H[Exibir confirmação]
    H --> Z
```
