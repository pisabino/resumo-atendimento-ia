# Exemplo 3 (dados 100% fictícios) — Tarefa SL já vinculada, cliente interessado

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

*(Campo "ClickUp" visível na tela do ticket Movidesk: preenchido com `SL-50219`)*
*(Campo "Documentação externa" visível na tela: em branco)*

## Etapa 1 — Saída do `prompt/resumir-atendimento.md` (resumo factual)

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

## Etapa 2 — Saída do `prompt/sugerir-acao-mensagem-cliente.md`

**Ação no Ticket:**
Atendimento já vinculado à tarefa técnica SL-50219, existente antes deste
ticket. Não duplicar: acompanhar apenas na tarefa principal e manter o
ticket em **Andamento da solicitação** até a atualização do time técnico.

**Sugestão de mensagem ao cliente:**

Olá, [Nome do Cliente], tudo bem?

Passando para confirmar que sua solicitação já está sendo acompanhada
junto à nossa equipe técnica, e assim que houver uma atualização, entramos
em contato com você diretamente.

Qualquer dúvida, ficamos à disposição!

## Por que este exemplo importa

Aqui a **trava de direção do retorno** do `sugerir-acao-mensagem-cliente.md`
escolhe o cenário correto: como foi o **suporte** quem assumiu o
acompanhamento (tarefa já vinculada, time retorna por e-mail), a mensagem
confirma "entramos em contato com você" — e nunca "ficamos no aguardo do
seu retorno", que inverteria a responsabilidade.
