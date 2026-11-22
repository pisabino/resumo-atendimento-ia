# Exemplo 1 (dados 100% fictícios) — Regra 9.1: Tarefa ClickUp comentada, não vinculada

![Caminho percorrido no fluxo (destacado em verde)](../docs/fluxo-exemplo-1-tarefa-nao-vinculada.png)

## Entrada (histórico do atendimento, resumido)

> **Cliente:** Boa tarde, não consigo emitir a NF-e do pedido 00482, aparece
> um erro "Código do CFOP inválido para o estado de destino".
> **Analista:** Boa tarde! Vou verificar o cadastro fiscal do item. [...]
> Testei trocar o CFOP de 6108 para 6107 e revalidei — a nota foi emitida
> com sucesso.
> **Cliente:** Perfeito, funcionou aqui também, muito obrigado!
> **Analista:** Que bom! Vou deixar registrado por aqui. Abri a tarefa
> SUP-30842 (código de exemplo, não real) no ClickUp para o time de produto
> revisar a regra de CFOP por estado, porque pode acontecer de novo com
> outros clientes.

*(Campo "ClickUp" no ticket do Movidesk: em branco)*
*(Campo "Documentação externa": em branco)*

## Saída gerada pelo prompt

**Erro ao emitir NF-e por CFOP inválido**

**Categoria:** Fiscal

**Demanda:**
Cliente relatou erro ao emitir a NF-e do pedido 00482: "Código do CFOP
inválido para o estado de destino".

**Análise:**
Analista verificou o cadastro fiscal do item e identificou que o CFOP
cadastrado (6108) não era compatível com o estado de destino da operação.

**Solução:**
1. Alterado o CFOP do item de 6108 para 6107.
2. Revalidada a emissão da NF-e.

Resultado: nota emitida com sucesso, confirmado pelo cliente.

**Documentação:** Não existe documentação disponível para o assunto tratado

**Métricas do Cliente e Classificação:**
- **Intenção:** Corrigir CFOP inválido para emitir a NF-e do pedido
- **Sentimento:** Satisfeito
- **Satisfação:** 9/10
- **Risco de churn:** 1/10
- **Justificativa:** Cliente confirmou a resolução com "Perfeito, funcionou
  aqui também, muito obrigado!" — problema técnico pontual, resolvido na
  mesma interação.

---

**Observação:** gerado por IA — Atenção: há uma tarefa ClickUp comentada no
atendimento (SUP-30842), mas não preenchida no campo "ClickUp" do ticket.
