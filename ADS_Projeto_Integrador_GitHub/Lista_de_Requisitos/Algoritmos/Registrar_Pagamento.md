# Algoritmo — Registrar pagamento

**Objetivo:** representar a lógica inicial para registrar o pagamento de uma mensalidade.

```text
INÍCIO
    receber identificação do aluno
    localizar aluno
    SE aluno não existir ENTÃO
        exibir "Aluno não encontrado"
    SENÃO
        consultar mensalidade em aberto
        SE não houver mensalidade em aberto ENTÃO
            exibir "Não há mensalidade pendente"
        SENÃO
            receber valor pago
            receber data do pagamento
            SE valor pago for maior ou igual ao valor devido ENTÃO
                registrar pagamento
                atualizar situação da mensalidade para "Paga"
                exibir "Pagamento registrado"
            SENÃO
                registrar pagamento parcial (se permitido pela regra definida)
                manter saldo pendente
                exibir "Pagamento parcial registrado"
            FIMSE
        FIMSE
    FIMSE
FIM
```

**Ponto a validar:** a academia deverá definir se pagamentos parciais serão aceitos e como serão tratados descontos, multas e juros.
