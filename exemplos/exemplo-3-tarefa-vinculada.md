# Exemplo 3 (dados 100% fictícios) — Regra 9.6 Cenário 3a: Tarefa SL já vinculada, cliente como interessado

![Caminho percorrido no fluxo (destacado em verde)](../docs/fluxo-exemplo-3-tarefa-vinculada.png)

## Entrada (histórico do atendimento, resumido)

> **Cliente:** Bom dia! A gente precisava de um relatório que mostrasse o
> estoque consolidado por filial, hoje só conseguimos ver filial por
> filial separadamente.
> **Analista:** Bom dia! Deixa eu verificar aqui... Na verdade já temos uma
> solicitação de melhoria aberta pra isso, outros clientes já pediram a
> mesma coisa. Vou relacionar o seu atendimento a essa tarefa principal no
> ClickUp (SL-50219), assim você já fica dentro do mesmo acompanhamento.
> **Cliente:** Ah, que bom que já existe! Então é só aguardar?
> **Analista:** Isso, assim que tiver uma atualização o time te avisa por
> e-mail automaticamente.

*(Campo "ClickUp" no ticket do Movidesk: preenchido com `SL-50219`)*
*(Campo "Documentação externa": em branco)*

## Saída gerada pelo prompt

**Solicitação de relatório de estoque consolidado por filial**

**Categoria:** Estoque

**Demanda:**
Cliente solicitou um relatório que exiba o estoque consolidado por filial,
já que atualmente a visualização só é possível filial por filial
separadamente.

**Análise:**
Analista identificou que já existe uma solicitação de melhoria em aberto
no ClickUp para a mesma necessidade, levantada anteriormente por outros
clientes, e vinculou o atendimento atual a essa tarefa principal.

**Solução:**
1. Atendimento relacionado à tarefa de melhoria já existente no ClickUp
   (`SL-50219`), referente ao relatório de estoque consolidado por filial.

Cliente confirmou entendimento de que a demanda já está sendo acompanhada
e que receberá retorno assim que houver atualização.

**Documentação:** Não existe documentação disponível para o assunto tratado

**Métricas do Cliente e Classificação:**
- **Intenção:** Obter relatório de estoque consolidado por filial
- **Sentimento:** Satisfeito
- **Satisfação:** 9/10
- **Risco de churn:** 1/10
- **Justificativa:** Cliente reagiu positivamente ao saber que a demanda já
  estava mapeada — "Ah, que bom que já existe! Então é só aguardar?" — sem
  nenhum sinal de insatisfação.

---

**Observação:** gerado por IA

**Fonte de dados:**
- Contexto obtido pela leitura da conversa do chat/ticket

---

**Sugestão de mensagem para retorno ao cliente (Tarefa em Andamento — Interessado):**

> Olá, [Nome do Cliente], tudo bem?
>
> Passando para informar que já temos uma tarefa em aberto para tratar
> dessa demanda e você foi colocado como interessado para acompanhar o
> andamento.
>
> Qualquer dúvida, ficamos à disposição!

---

## Por que este exemplo importa

Cobre o **Cenário 3a** da regra 9.6 (nova numeração da v4): o analista já
**vinculou** o atendimento a uma tarefa técnica existente (**SL-xxxxx**)
no ClickUp, colocando o cliente como interessado. O prompt reconhece isso
e gera automaticamente a mensagem padrão de "tarefa em andamento", sem que
o analista precise redigir nada na hora.

**Importância prática (evita erro humano):** no fluxo do dia a dia, é fácil
o analista mencionar verbalmente uma tarefa ao cliente e esquecer de
formalizar isso depois — por volume de atendimentos ou pela correria do
plantão. Como o resumo gerado já registra a tarefa vinculada de forma
estruturada, o campo "ClickUp" do Movidesk fica consistente, e qualquer
analista que reabra o ticket depois já enxerga o contexto completo — sem
precisar pedir ao cliente para repetir a situação, e o cliente recebe o
feedback por e-mail de que a demanda já está sendo assistida.
