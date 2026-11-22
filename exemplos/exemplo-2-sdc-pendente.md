# Exemplo 2 (dados 100% fictícios) — Regra 9.4: Solicitação de SDC com retorno pendente

![Caminho percorrido no fluxo (destacado em verde)](../docs/fluxo-exemplo-2-sdc-pendente.png)

## Entrada (histórico do atendimento, resumido)

> **Cliente:** Oi, boa tarde! Eu queria entender melhor algumas contas do
> nosso plano de contas, acho que tem uns ajustes que precisamos fazer.
> **Analista:** Boa tarde! Posso te ajudar com dúvidas pontuais agora,
> mas pelo volume que você está descrevendo, acho que vale a pena uma
> consultoria mais detalhada com o nosso time de Sucesso do Cliente —
> eles contratam horas específicas pra revisar o plano de contas inteiro
> com vocês.
> **Cliente:** Ah, entendi. Deixa eu conversar com meus gestores aqui
> primeiro, porque isso envolve custo adicional. Depois eu retorno pra
> confirmar se vamos fechar a contratação de horas ou não.
> **Analista:** Perfeito, sem problema! Fico no aguardo então.

*(Campo "ClickUp" no ticket do Movidesk: em branco — não há tarefa de
desenvolvimento envolvida, é encaminhamento comercial/SDC)*
*(Campo "Documentação externa": marcado como "Não")*

## Saída gerada pelo prompt

**Dúvida sobre ajustes no plano de contas**

**Categoria:** Financeiro

**Demanda:**
Cliente relatou necessidade de ajustes no plano de contas e buscou
entendimento sobre pontos específicos a revisar.

**Análise:**
Analista identificou que o volume de ajustes descrito ultrapassa uma
dúvida pontual, sendo mais adequado para consultoria dedicada do time de
Sucesso do Cliente (SDC), com contratação de horas específicas para
revisão completa do plano de contas.

**Solução:**
1. Sugerida ao cliente a contratação de horas de consultoria com o time de
   Sucesso do Cliente (SDC) para revisão detalhada do plano de contas.

Cliente informou que irá conversar com seus gestores internamente antes de
decidir, devido ao custo adicional envolvido, e retornará posteriormente
para confirmar se fechará ou não a contratação.

**Documentação:** Demanda não necessita de documentação

**Métricas do Cliente e Classificação:**
- **Intenção:** Avaliar e, possivelmente, contratar consultoria de horas para revisão do plano de contas
- **Sentimento:** Compreensivo
- **Satisfação:** 8/10
- **Risco de churn:** 2/10
- **Justificativa:** Cliente recebeu bem a sugestão e respondeu de forma
  colaborativa — "Ah, entendi. Deixa eu conversar com meus gestores aqui
  primeiro" — sem sinal de insatisfação, apenas uma etapa interna de
  aprovação de custo antes de decidir.

---

**Observação:** gerado por IA — Atenção: o ticket deve aguardar o retorno
do cliente, devido à solicitação de SDC (Sucesso do Cliente).

---

**Sugestão de mensagem para retorno ao cliente (Aguardando Retorno — SDC):**

> Olá, [Nome do Cliente], tudo bem?
>
> Conforme conversamos em nosso atendimento, fico no aguardo do seu retorno
> assim que puder verificar internamente com seus gestores, para darmos
> seguimento à sua solicitação junto ao nosso time de Sucesso do Cliente
> (SDC).
>
> Quando estiver disponível, é só nos retornar por aqui ou abrir um novo
> atendimento. Qualquer dúvida, fico à disposição!

---

## Por que este exemplo importa

Diferente do Exemplo 1 (pendência técnica/ClickUp), este caso mostra a
regra 9.4 em ação: o prompt reconhece uma **intenção comercial pendente**
(contratação de horas de consultoria) a partir do contexto da conversa —
sem que o campo "ClickUp" ou qualquer campo estruturado precise ser
preenchido manualmente para isso ser detectado.

O ganho prático: se outro analista assumir esse atendimento depois, o
contexto já está consolidado no resumo — ele sabe exatamente o motivo da
pendência e não precisa pedir ao cliente para repetir a situação.
