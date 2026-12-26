# Exemplo 5 (dados 100% fictícios) — Retorno combinado com o cliente

![Caminho percorrido no fluxo (destacado em verde)](../docs/fluxo-exemplo-5-retorno-combinado.png)

## Entrada (histórico do atendimento, resumido)

> **Cliente:** Oi! Reparei que o desconto aplicado numa proposta ficou
> diferente do que a gente combinou com o vendedor, queria entender o que
> aconteceu.
> **Analista:** Entendi. Pelo que vejo aqui no sistema, o desconto foi
> calculado conforme a tabela de preços vigente — mas pode ser que tenha
> sido combinada uma condição especial fora da tabela padrão. Você
> consegue confirmar com seu time comercial interno qual era o percentual
> exato aprovado?
> **Cliente:** Consigo sim, vou verificar com nosso gerente comercial e te
> mando por e-mail a confirmação assim que tiver a resposta, provavelmente
> ainda hoje.
> **Analista:** Perfeito, fico no aguardo então. Qualquer coisa só
> responder esse mesmo e-mail.

*(Campo "ClickUp" visível na tela do ticket Movidesk: em branco — não há
tarefa técnica envolvida)*
*(Campo "Documentação externa" visível na tela: marcado como "Não")*

## Etapa 1 — Saída do `prompt/resumir-atendimento.md` (resumo factual)

**Divergência no percentual de desconto aplicado em proposta**

**Categoria:** Vendas

**Demanda:**
Cliente relatou que o desconto aplicado em uma proposta ficou diferente do
percentual combinado previamente com o vendedor.

**Análise:**
Analista verificou que o desconto foi calculado conforme a tabela de
preços vigente no sistema, mas identificou a possibilidade de ter sido
combinada uma condição especial fora da tabela padrão, que precisa ser
confirmada pelo cliente junto ao seu time comercial interno.

**Solução:**
1. Orientado o cliente a confirmar com seu gerente comercial interno qual
   era o percentual de desconto exato aprovado.

Cliente confirmou que fará essa verificação e retornará por e-mail com a
confirmação do percentual, ainda no mesmo dia.

**Documentação:** Demanda não necessita de documentação

**Métricas do Cliente e Classificação:**
- **Intenção:** Entender e confirmar o percentual correto de desconto aplicado na proposta
- **Sentimento:** Compreensivo
- **Satisfação:** 8/10
- **Risco de churn:** 2/10
- **Justificativa:** Cliente conduziu a dúvida de forma colaborativa e se
  prontificou a verificar a informação internamente — "Consigo sim, vou
  verificar com nosso gerente comercial e te mando por e-mail a
  confirmação" — sem sinal de insatisfação, apenas uma etapa de validação
  pendente do lado do cliente.

---

**Observação:** gerado por IA

**Fonte de dados:**
- Contexto obtido pela leitura da conversa do chat/ticket

## Etapa 2 — Saída do `prompt/sugerir-acao-mensagem-cliente.md`

**Ação no Ticket:**
Sem tarefa técnica envolvida; pendência depende exclusivamente de
confirmação do cliente junto ao seu time comercial interno. Manter o
ticket aguardando o retorno do cliente por e-mail.

**Sugestão de mensagem ao cliente:**

Olá, [Nome do Cliente], tudo bem?

Conforme alinhamos, ficamos no aguardo do seu retorno por e-mail com a
confirmação do percentual de desconto aprovado pelo seu time comercial.

Qualquer dúvida, fico à disposição!

## Por que este exemplo importa

Cobre o caso em que não há nenhuma tarefa de desenvolvimento nem
encaminhamento comercial para outro time — é uma pendência de confirmação
que depende exclusivamente do **cliente** verificar algo internamente e
retornar por um canal já combinado (e-mail, neste caso). A trava de
direção do retorno do `sugerir-acao-mensagem-cliente.md` reconhece esse
tipo de pendência pelo contexto da conversa (sem nenhum campo estruturado
específico para isso) e gera a mensagem correta — garantindo que, se o
cliente demorar a responder, qualquer analista que reabra o ticket saiba
exatamente o que está pendente e de quem.
