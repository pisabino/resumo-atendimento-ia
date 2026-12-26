# Exemplo 6 (dados 100% fictícios) — Contexto da Ligação (áudio anexado)

Novidade da v5 (`resumir-plus`): quando há arquivo de áudio efetivamente
anexado e ouvido, o resumo ganha um bloco **Contexto da Ligação**, e a
**Fonte de dados** passa a citar o nome literal do arquivo e uma descrição
curta do seu conteúdo — sem tags, timestamps ou nomes inventados.

![Caminho percorrido no fluxo (destacado em verde)](../docs/fluxo-exemplo-6-contexto-ligacao.png)

## Entrada (histórico do atendimento, resumido)

> **Cliente (chat):** Abri esse ticket só pra registrar, mas na verdade já
> liguei e resolvemos por telefone.
> **Analista (chat):** Isso, vou deixar a gravação anexada aqui pra
> registro.

*(Anexo de áudio: `ligacao_atendimento_0472.mp3`, ouvido integralmente)*

**Conteúdo do áudio (transcrito/ouvido pelo prompt):**
> Cliente relata que o relatório de Compras está exibindo o fornecedor
> errado em alguns pedidos. Analista pede o número de um pedido afetado,
> verifica o cadastro do fornecedor vinculado e identifica um vínculo
> trocado na importação do último lote de cadastro. Corrige o vínculo na
> hora, pede para o cliente atualizar a tela e confirmar. Cliente confirma
> que o relatório já exibe o fornecedor correto.

*(Campo "ClickUp" visível na tela do ticket Movidesk: em branco)*
*(Campo "Documentação externa": não visível na tela nesta captura)*

## Etapa 1 — Saída do `prompt/resumir-atendimento.md` (resumo factual)

**Fornecedor incorreto exibido no relatório de Compras**

**Categoria:** Compras

**Demanda:**
Cliente relatou, por ligação, que o relatório de Compras exibia o
fornecedor errado em alguns pedidos.

**Análise:**
Analista verificou o pedido informado pelo cliente e identificou um
vínculo de fornecedor trocado, originado na importação do último lote de
cadastro.

**Solução:**
1. Corrigido o vínculo de fornecedor diretamente no cadastro do pedido
   afetado.

Resultado: cliente confirmou, ainda na ligação, que o relatório passou a
exibir o fornecedor correto.

**Contexto da Ligação:**
Cliente e analista trataram o caso por telefone antes da abertura formal
do ticket, que serviu apenas para registro. A ligação cobriu a
identificação do pedido afetado, a correção do vínculo de fornecedor e a
confirmação do cliente de que o relatório já exibia o dado correto.

**Documentação:** Campo 'Documentação externa' não visível na tela para validação.

**Métricas do Cliente e Classificação:**
- **Intenção:** Corrigir fornecedor incorreto no relatório de Compras
- **Sentimento:** Satisfeito
- **Satisfação:** 9/10
- **Risco de churn:** 1/10
- **Justificativa:** Cliente confirmou a correção ainda durante a
  ligação, sem sinal de insatisfação — resolução imediata e verificada
  pelo próprio cliente.

---

**Observação:** gerado por IA

**Fonte de dados:**
- Contexto obtido pela leitura da conversa do chat/ticket
- Transcrição da gravação com o cliente - Arquivo: ligacao_atendimento_0472.mp3 - Descrição: ligação sobre fornecedor incorreto no relatório de Compras, com correção e confirmação do cliente

**Sugestões:**
- Campo 'Documentação externa' não visível na tela para validação.

## Etapa 2 — Saída do `prompt/sugerir-acao-mensagem-cliente.md`

**Ação no Ticket:**
Demanda já resolvida e confirmada pelo cliente durante a própria ligação;
sem tarefa ClickUp envolvida. Manter o ticket em **Resolver**.

*(Sem bloco de mensagem ao cliente: a confirmação já ocorreu por telefone,
sem pendência de retorno.)*

## Por que este exemplo importa

Mostra a trava de rastreabilidade de arquivos da v5: o nome do áudio é
citado **exatamente** como anexado (`ligacao_atendimento_0472.mp3`), nunca
substituído por um nome genérico como "gravacao_cliente.mp3". Mostra
também a regra de não presumir campo oculto — como o campo "Documentação
externa" não estava visível na captura analisada, o prompt não afirma que
está vazio nem preenchido, apenas sinaliza objetivamente a limitação em
**Documentação** e em **Sugestões**, em vez de arriscar um palpite.
