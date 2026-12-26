# Exemplo 1 (dados 100% fictícios) — Tarefa SL comentada, não vinculada

![Caminho percorrido no fluxo (destacado em verde)](../docs/fluxo-exemplo-1-tarefa-nao-vinculada.png)

## Entrada (histórico do atendimento, resumido)

> **Cliente:** Boa tarde, não consigo emitir a NF-e do pedido 00482, aparece
> um erro "Código do CFOP inválido para o estado de destino".
> **Analista:** Boa tarde! Vou verificar o cadastro fiscal do item. [...]
> Testei trocar o CFOP de 6108 para 6107 e revalidei — a nota foi emitida
> com sucesso.
> **Cliente:** Perfeito, funcionou aqui também, muito obrigado!
> **Analista:** Que bom! Vou deixar registrado por aqui. Abri a tarefa
> SL-30842 (código de exemplo, não real) no ClickUp para a equipe técnica
> revisar a regra de CFOP por estado, porque pode acontecer de novo com
> outros clientes.

*(Campo "ClickUp" visível na tela do ticket Movidesk: em branco)*
*(Campo "Documentação externa" visível na tela: em branco)*

## Etapa 1 — Saída do `prompt/resumir-atendimento.md` (resumo factual)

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
atendimento (SL-30842), mas não preenchida no campo "ClickUp" do ticket.

**Fonte de dados:**
- Contexto obtido pela leitura da conversa do chat/ticket

## Etapa 2 — Saída do `prompt/sugerir-acao-mensagem-cliente.md`

**Ação no Ticket:**
Demanda do cliente já resolvida e confirmada; falta apenas formalizar a
tarefa SL comentada pelo analista no campo "ClickUp" do ticket. Avaliar
abertura de tarefa de melhoria (revisão da regra de CFOP por estado) caso
ainda não exista uma equivalente em aberto, sem bloquear o encerramento
deste atendimento — manter em **Resolver**.

*(Sem bloco de mensagem ao cliente: a resolução já foi confirmada por ele
na própria conversa, sem pendência de retorno.)*

## Por que este exemplo importa

Mostra a separação de responsabilidades da v5: o `resumir-atendimento.md`
só registra o fato (tarefa comentada, campo vazio) na **Observação**; quem
decide o que fazer com isso — e se cabe mensagem ao cliente — é o prompt
`sugerir-acao-mensagem-cliente.md`, que aqui conclui corretamente que o
ticket já pode ser resolvido, sem gerar mensagem redundante para um
cliente que já confirmou a solução.
