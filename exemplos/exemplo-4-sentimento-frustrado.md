# Exemplo 4 (dados 100% fictícios) — Sentimento frustrado + melhoria ainda não registrada

Diferente dos exemplos 1-3 (focados em tarefas ClickUp e encaminhamentos),
este cobre a métricas do cliente (sentimento/satisfação/churn) combinadas
com uma ação de **escopo de melhoria** ainda não formalizada.

![Caminho percorrido no fluxo (destacado em verde)](../docs/fluxo-exemplo-4-sentimento-frustrado.png)

## Entrada (histórico do atendimento, resumido)

> **Cliente:** Preciso que o módulo de Vendas atualize o estoque em tempo
> real quando uma venda é feita, hoje ele só sincroniza de madrugada.
> **Analista:** Entendo a necessidade. Hoje o sistema realiza essa
> sincronização em lote, uma vez por dia — não temos integração em tempo
> real disponível nesse módulo no momento. Consigo te orientar a rodar a
> sincronização manual sempre que precisar de um número mais atualizado.
> **Cliente:** Mas isso não resolve de verdade, né? Já é a segunda vez que
> reclamo disso esse mês e continuo tendo que fazer na mão. Minha equipe
> está perdendo tempo com isso todo dia.
> **Analista:** Entendo a frustração. Vou registrar essa necessidade como
> melhoria para o time avaliar uma sincronização mais frequente.
> **Cliente:** Tá bom, mas eu preciso de uma solução, não só de registrar.

*(Campo "ClickUp" visível na tela do ticket Movidesk: em branco — melhoria
ainda não formalizada em tarefa)*
*(Campo "Documentação externa" visível na tela: em branco)*

## Etapa 1 — Saída do `prompt/resumir-atendimento.md` (resumo factual)

**Sincronização de estoque em tempo real não disponível no módulo de Vendas**

**Categoria:** Configurações

**Demanda:**
Cliente solicitou que o módulo de Vendas atualize o estoque em tempo real
a cada venda realizada, pois atualmente a sincronização ocorre apenas uma
vez por dia (em lote, de madrugada).

**Análise:**
Analista identificou que a limitação não é uma falha pontual, mas uma
característica atual da arquitetura do sistema: não há integração em
tempo real disponível para esse módulo. Cliente relatou que esta é a
segunda reclamação sobre o mesmo ponto no mês corrente.

Causa raiz: sincronização de estoque entre módulos ocorre em lote (uma vez
por dia), sem opção de tempo real disponível no sistema atualmente.

**Solução:**
1. Orientado o cliente a executar a sincronização manual sempre que
   precisar de um número de estoque mais atualizado, como contorno
   imediato.
2. Necessidade registrada para avaliação futura de sincronização mais
   frequente pelo time responsável.

Cliente não considerou a orientação como resolução definitiva do problema.

**Documentação:** Não existe documentação disponível para o assunto tratado

**Métricas do Cliente e Classificação:**
- **Intenção:** Obter atualização de estoque em tempo real no módulo de Vendas
- **Sentimento:** Frustrado / Insatisfeito
- **Satisfação:** 4/10
- **Risco de churn:** 7/10
- **Justificativa:** Cliente expressou desgaste repetido com a limitação —
  "Já é a segunda vez que reclamo disso esse mês e continuo tendo que
  fazer na mão" — e rejeitou explicitamente o encaminhamento de melhoria
  como suficiente: "Tá bom, mas eu preciso de uma solução, não só de
  registrar." Não houve agressividade, mas há sinal claro de desgaste
  recorrente e expectativa não atendida, o que eleva o risco de churn.

---

**Observação:** gerado por IA

**Fonte de dados:**
- Contexto obtido pela leitura da conversa do chat/ticket

## Etapa 2 — Saída do `prompt/sugerir-acao-mensagem-cliente.md`

**Ação no Ticket:**
Solicitação do cliente é uma melhoria (sistema não possui o recurso hoje,
sem erro envolvido), ainda não formalizada em tarefa ClickUp. Avaliar
abertura de tarefa de melhoria para sincronização de estoque mais
frequente e manter o ticket em **Escrita de #** até a tarefa ser criada,
sem resolver enquanto o cliente seguir sem retorno sobre o andamento.

**Sugestão de mensagem ao cliente:**

Olá, [Nome do Cliente], tudo bem?

Estamos registrando sua solicitação internamente junto ao time
responsável e retornaremos assim que houver uma atualização sobre a
sincronização de estoque em tempo real.

Qualquer dúvida, fico à disposição!

## Por que este exemplo importa

Mostra que a classificação de sentimento/satisfação/churn do
`resumir-atendimento.md` (ancorada em citações literais) é só metade da
história: sozinha, ela não decide o que fazer. É o
`sugerir-acao-mensagem-cliente.md` que lê o escopo (melhoria, ainda sem
tarefa) e a direção do retorno (suporte assumiu a análise) para concluir
corretamente que, mesmo com o cliente frustrado, quem deve retornar agora
é o **suporte** — evitando a mensagem errada ("ficamos no aguardo do seu
retorno") para um cliente que já fez sua parte.
