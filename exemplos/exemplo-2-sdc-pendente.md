# Exemplo 2 (dados 100% fictícios) — Interesse em SDC, sem confirmação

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

*(Campo "ClickUp" visível na tela do ticket Movidesk: em branco — não há
tarefa técnica envolvida, é encaminhamento comercial/SDC)*
*(Campo "Documentação externa" visível na tela: marcado como "Não")*

## Etapa 1 — Saída do `prompt/resumir-atendimento.md` (resumo factual)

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

**Observação:** gerado por IA

**Fonte de dados:**
- Contexto obtido pela leitura da conversa do chat/ticket

## Etapa 2 — Saída do `prompt/sugerir-acao-mensagem-cliente.md`

**Ação no Ticket:**
Encaminhamento comercial para o time de Sucesso do Cliente (SDC), ainda
sem confirmação de contratação. Manter o ticket aguardando o retorno do
cliente sobre a aprovação interna; sem tarefa ClickUp envolvida neste
encaminhamento.

**Sugestão de mensagem ao cliente:**

Olá, [Nome do Cliente], tudo bem?

Conforme conversamos, ficamos no aguardo do seu retorno assim que puder
verificar internamente com seus gestores, para confirmarmos a consultoria
com o nosso time de Sucesso do Cliente sobre a revisão do plano de contas.

Qualquer dúvida, fico à disposição!

## Por que este exemplo importa

O prompt de resumo (`resumir-atendimento.md`) nem precisa de um bloco
condicional dedicado a SDC — ele só registra o fato (sugestão de
consultoria, retorno do cliente pendente) na narrativa normal do
atendimento. É o `sugerir-acao-mensagem-cliente.md` quem interpreta essa
pendência comercial e aplica a **trava de direção do retorno**: como quem
precisa retornar aqui é o **cliente**, a mensagem usa "ficamos no aguardo
do seu retorno" — nunca "estamos verificando e retornaremos", que seria a
direção inversa.
