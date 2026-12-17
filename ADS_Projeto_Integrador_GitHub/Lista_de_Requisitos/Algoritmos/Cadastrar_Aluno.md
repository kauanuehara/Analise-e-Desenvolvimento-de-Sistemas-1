# Algoritmo — Cadastrar aluno

```text
INÍCIO
    receber nome, CPF, telefone e e-mail
    verificar se os campos obrigatórios foram preenchidos
    SE existir campo obrigatório vazio ENTÃO
        exibir "Preencha os campos obrigatórios"
    SENÃO
        verificar se já existe aluno com o mesmo CPF
        SE CPF já estiver cadastrado ENTÃO
            exibir "Já existe cadastro para este CPF"
        SENÃO
            salvar cadastro do aluno
            exibir "Aluno cadastrado com sucesso"
        FIMSE
    FIMSE
FIM
```

**Ponto a validar:** confirmar quais dados serão obrigatórios e quais regras serão utilizadas para validação de documentos e contato.
