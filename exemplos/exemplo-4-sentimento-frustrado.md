# Exemplo 4 (dados 100% fictícios) — Métricas de sentimento/satisfação/churn

Diferente dos exemplos 1-3 (focados nas verificações condicionais), este
cobre a **Regra 8 — Métricas do Cliente e Classificação**: o ponto em que o
prompt ajuda o analista a enxergar, de forma objetiva e baseada em citações
literais, como o atendimento realmente impactou o cliente — inclusive
quando a causa não é um bug, mas uma limitação do próprio sistema frente à
expectativa do cliente.

![Caminho percorrido no fluxo (destacado em verde) — nenhum bloco condicional acionado](../docs/fluxo-exemplo-4-sentimento-frustrado.png)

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

*(Campo "ClickUp" no ticket do Movidesk: em branco — melhoria ainda não
formalizada em tarefa)*
*(Campo "Documentação externa": em branco)*

## Saída gerada pelo prompt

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

## Por que este exemplo importa

Mostra o prompt em um cenário **sem nenhuma das verificações condicionais**
das regras 9.1 a 9.4 (nenhum bloco complementar é gerado) — útil pra
provar que o prompt não força avisos fora de contexto. O valor aqui está
inteiro na **Regra 8**: a classificação de sentimento/satisfação/churn
não é um número arbitrário, é ancorada em citações literais do cliente, o
que dá ao analista (ou ao gestor revisando depois) uma leitura objetiva de
como aquele atendimento específico repercutiu — distinguindo um problema
técnico pontual resolvido (exemplos 1 e 3, cliente satisfeito) de uma
limitação estrutural que já gerou desgaste repetido e risco real de
insatisfação contínua.
