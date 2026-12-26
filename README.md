# Resumo Automático de Atendimento com IA Generativa

Pipeline de dois prompts de IA generativa que padroniza a documentação de
atendimentos de suporte técnico. O primeiro analisa o histórico do
atendimento — texto, áudio e capturas de tela — e produz um registro
factual e auditável, sob regra estrita de zero alucinação. O segundo
interpreta esse registro e determina a ação operacional e a mensagem ao
cliente, com validação que impede inversão de responsabilidade entre
suporte e cliente. A lógica de decisão está documentada em diagrama BPMN.

> **Contexto:** desenvolvido para o time de suporte técnico de um ERP
> (aqui referido como **NovaTech ERP**, nome fictício — dados, domínio
> (`novatech-erp.com.br`, também fictício) e identificadores de ferramentas
> internos foram sanitizados; a lógica de negócio é a real, usada em
> produção). Projeto de portfólio da minha Pós-graduação em Automação
> Inteligente: RPA, IA e Hiperautomação (PUC Minas).

## Novidades (v5)

A versão mais recente separou o que antes era um prompt único em dois,
cada um com uma responsabilidade clara:

- **`prompt/resumir-atendimento.md`** — só gera o **registro factual** do
  atendimento (o que aconteceu, por que e como foi resolvido). Não decide
  mais status de ticket nem redige mensagem ao cliente.
- **`prompt/sugerir-acao-mensagem-cliente.md`** (novo) — lê o resumo e o
  contexto do atendimento e decide a **ação operacional** (status do
  ticket, tarefa ClickUp) e, quando cabível, a **mensagem ao cliente** —
  com uma trava anti-inversão que garante que a mensagem nunca erra quem
  deveria retornar (suporte ou cliente).

Outras mudanças do prompt de resumo:
- **Contexto da Ligação:** quando há áudio de ligação efetivamente
  anexado e ouvido, um bloco novo resume participantes, motivo e desfecho
  da chamada — sem repetir o passo a passo técnico já coberto em
  **Solução**.
- **Zero invenção de nome de arquivo:** o nome de qualquer anexo citado em
  **Fonte de dados** é transcrito exatamente como veio, com descrição
  factual do conteúdo — proibido generalizar para nomes como
  "gravacao_cliente.mp3".
- **Campo não visível ≠ campo vazio:** se o formulário lateral do ticket
  não estiver visível na captura analisada, o prompt não presume que o
  campo está em branco — sinaliza objetivamente a limitação em vez de
  arriscar um palpite.

## Problema

Cada atendimento de suporte gerava um resumo manual no ticket — repetitivo,
inconsistente entre analistas e fácil de esquecer um passo (ex.: avisar que
havia uma tarefa pendente no board de desenvolvimento, ou que o cliente
tinha combinado retorno por outro canal). Isso consumia tempo do analista e
gerava perda de informação para quem reabria o ticket depois.

## Solução

**1. `prompt/resumir-atendimento.md` — registro factual**
- **Regra de zero alucinação** como prioridade absoluta — só registra o que
  está literalmente no texto, imagem, documento ou áudio da conversa;
  nunca completa dados ausentes "por plausibilidade".
- **Fluxo de extração estruturado**: título, categoria, demanda, análise,
  solução, contexto da ligação (quando há áudio), documentação, métricas
  de satisfação/churn com citações literais do cliente.
- **Filtragem explícita de metadados técnicos** — campos operacionais do
  ticket (fila, canal de entrada, horário de abertura, campos do formulário
  lateral) são usados só internamente; é proibido narrá-los no resumo
  final, que fica focado no problema de negócio e na ação técnica do
  analista.

**2. `prompt/sugerir-acao-mensagem-cliente.md` — ação e mensagem**
- Diferencia tarefa técnica (**SL-xxxxx**) de tarefa de Sucesso do Cliente
  (**SDC-xxxxx**) e decide status do ticket (**Escrita de #**, **Andamento
  da solicitação** ou **Resolver**).
- **Trava anti-inversão de retorno**: identifica se é o suporte ou o
  cliente quem deve retornar, e nunca gera a mensagem errada.
- Mensagem em linguagem simples, sem termos técnicos nem menção a
  terceiros, pronta para colar no ticket.

**Formato de saída rígido** em ambos (rótulos em negrito, espaçamento,
listas) para colar direto no campo de observação do ticket sem retrabalho
manual.

Duas versões do prompt de resumo estão incluídas:
- [`prompt/resumir-atendimento.md`](prompt/resumir-atendimento.md) — versão
  completa (v5), com os recursos descritos em "Novidades" acima.
- [`prompt/resumir-atendimento-basico.md`](prompt/resumir-atendimento-basico.md) —
  variante simplificada, sem a camada de rastreio de tarefas nem o
  complemento de áudio (ainda na versão anterior, não revisada nesta
  atualização).

Depois de validado no fluxo via Gemini (web), a lógica foi adaptada pelo
time para rodar também na IA de suporte interna da empresa — essa segunda
versão integrada via API não está incluída aqui (não tenho acesso a ela e
não é necessária para demonstrar a lógica, que é a mesma).

## Fluxo de decisão (BPMN)

Modelagem da lógica condicional dos dois prompts como uma colaboração
entre dois pools — um por prompt, com a mensagem entre eles representando
a passagem do resumo para a etapa de ação (notação BPMN 2.0, gerado com
[bpmn.io](https://bpmn.io), open source):

![Fluxo de decisão dos dois prompts](docs/fluxo-decisao-bpmn.png)

Arquivo fonte editável: [`docs/fluxo-decisao-bpmn.bpmn`](docs/fluxo-decisao-bpmn.bpmn)
(abre em qualquer modelador BPMN 2.0 compatível, ex. Camunda Modeler).

Cada exemplo em `exemplos/` traz o mesmo diagrama com o caminho percorrido
naquele caso destacado em verde nas duas pools, pra visualizar rapidamente
qual gateway de cada prompt foi acionado sem precisar ler os prompts
inteiros.

## Estrutura

```
prompt/resumir-atendimento.md              → registro factual (v5), sanitizado
prompt/sugerir-acao-mensagem-cliente.md    → ação operacional + mensagem ao cliente (novo, v5)
prompt/resumir-atendimento-basico.md       → variante simplificada (versão anterior)
exemplos/exemplo-1-tarefa-nao-vinculada.md → tarefa SL comentada, não vinculada
exemplos/exemplo-2-sdc-pendente.md         → interesse em SDC, sem confirmação
exemplos/exemplo-3-tarefa-vinculada.md     → tarefa SL já vinculada, cliente interessado
exemplos/exemplo-4-sentimento-frustrado.md → sentimento frustrado + melhoria não registrada
exemplos/exemplo-5-retorno-combinado.md    → cliente combinou retorno por e-mail
exemplos/exemplo-6-contexto-ligacao.md     → bloco "Contexto da Ligação" (áudio anexado)
docs/fluxo-decisao-bpmn.png                → diagrama BPMN da lógica condicional (v4)
docs/fluxo-decisao-bpmn.bpmn               → fonte editável do diagrama (BPMN 2.0)
```

## Exemplos

Cada exemplo mostra as duas etapas: a saída do prompt de resumo e, em
seguida, a saída do prompt de ação/mensagem.

| # | Cenário |
|---|---|
| 1 | Tarefa técnica (SL) comentada na conversa, mas não vinculada ao ticket — já resolvido, sem mensagem necessária |
| 2 | Cliente demonstrou interesse em SDC, sem confirmar contratação — aguardando retorno do cliente |
| 3 | Demanda já vinculada a tarefa técnica (SL) existente — suporte retorna ao cliente |
| 4 | Cliente frustrado por limitação estrutural, melhoria ainda não registrada — suporte assume o retorno |
| 5 | Cliente precisa confirmar algo internamente e retorna por e-mail |
| 6 | Ligação por áudio anexada: bloco "Contexto da Ligação" e rastreabilidade de arquivo |

Juntos, cobrem a separação entre fato (resumo) e decisão (ação/mensagem),
a trava anti-inversão de retorno nos dois sentidos (suporte→cliente e
cliente→suporte), e o novo recurso de áudio da v5.

## Resultado

- Padronização total do formato de resumo entre analistas.
- Zero retrabalho para identificar pendências esquecidas (tarefa de
  desenvolvimento sem vínculo, retorno de cliente combinado, solicitação a
  outro time) — os prompts sinalizam e decidem automaticamente.
- Separação de responsabilidades reduz risco de mensagem incoerente com o
  fato registrado.
- Base para a adaptação posterior à IA de suporte interna da empresa.

## Stack

Google Gemini (prompt engineering) · Movidesk (ticket) · ClickUp (tarefas) —
as duas últimas são ferramentas de mercado, citadas apenas pelo papel que
exercem no fluxo.

---
*Dados de exemplo são fictícios. Nenhuma informação real de clientes,
empresa ou ambiente de produção está presente neste repositório.*
