# Resumo Automático de Atendimento com IA Generativa

Prompt estruturado (Google Gemini) que analisa o histórico completo de um
atendimento de suporte — texto, áudio e prints de tela — e gera um registro
padronizado, auditável e sem alucinação, prontos para colar de volta no
sistema de tickets.

> **Contexto:** desenvolvido para o time de suporte técnico de um ERP
> (aqui referido como **NovaTech ERP**, nome fictício — dados, domínio
> (`novatech-erp.com.br`, também fictício) e identificadores de ferramentas
> internos foram sanitizados; a lógica de negócio é a real, usada em
> produção). Projeto de portfólio da minha Pós-graduação em Automação
> Inteligente: RPA, IA e Hiperautomação (PUC Minas), ligado à minha
> transição de carreira para IA/Dados.

## Problema

Cada atendimento de suporte gerava um resumo manual no ticket — repetitivo,
inconsistente entre analistas e fácil de esquecer um passo (ex.: avisar que
havia uma tarefa pendente no board de desenvolvimento, ou que o cliente
tinha combinado retorno por outro canal). Isso consumia tempo do analista e
gerava perda de informação para quem reabria o ticket depois.

## Solução

Um prompt único, com:
- **Regra de zero alucinação** como prioridade absoluta — só registra o que
  está literalmente no texto, imagem ou áudio da conversa; nunca completa
  dados ausentes "por plausibilidade".
- **Fluxo de extração estruturado**: título, categoria, demanda, análise,
  solução, documentação, métricas de satisfação/churn com citações literais
  do cliente.
- **Verificações condicionais automáticas** — o prompt cobre 4 cenários
  distintos sem intervenção manual: (1) tarefa de desenvolvimento comentada
  na conversa mas não vinculada ao ticket; (2) tarefa já vinculada, gerando
  sugestão de retorno padrão; (3) cliente combinou retorno por outro canal;
  (4) cliente pediu para falar com outro time (sucesso do cliente) e ficou
  de retornar. Quando identificados, o prompt gera avisos e sugestões de
  mensagem — sem inventar conteúdo, só reorganizando o que já foi dito.
- **Filtragem explícita de metadados técnicos** — campos operacionais do
  ticket (fila, canal de entrada, horário de abertura, campos do formulário
  lateral) são usados só internamente para as validações condicionais;
  é proibido narrá-los no resumo final, que fica focado no problema de
  negócio e na ação técnica do analista.
- **Formato de saída rígido** (rótulos em negrito, espaçamento, listas) para
  colar direto no campo de observação do ticket sem retrabalho manual.

Duas versões do prompt estão incluídas:
- [`prompt/resumir-atendimento.md`](prompt/resumir-atendimento.md) — versão
  completa, com rastreio de tarefas de desenvolvimento/SDC (seção 9).
- [`prompt/resumir-atendimento-basico.md`](prompt/resumir-atendimento-basico.md) —
  variante simplificada, sem a camada de rastreio de tarefas, para times de
  suporte sem integração com board de tarefas.

Depois de validado no fluxo via Gemini (web), a lógica foi adaptada pelo
time para rodar também na IA de suporte interna da empresa — essa segunda
versão integrada via API não está incluída aqui (não tenho acesso a ela e
não é necessária para demonstrar a lógica, que é a mesma).

## Fluxo de decisão (BPMN)

Modelagem da lógica condicional do prompt (pool, raias e gateways, notação
BPMN 2.0 — gerado com [bpmn.io](https://bpmn.io), open source):

![Fluxo de decisão do prompt](docs/fluxo-decisao-bpmn.png)

Arquivo fonte editável: [`docs/fluxo-decisao-bpmn.bpmn`](docs/fluxo-decisao-bpmn.bpmn)
(abre em qualquer modelador BPMN 2.0 compatível, ex. Camunda Modeler).

Cada exemplo em `exemplos/` traz também o mesmo diagrama com o caminho
percorrido naquele caso destacado em verde, pra visualizar rapidamente
qual gateway/regra foi acionado sem precisar ler o prompt inteiro.

## Estrutura

```
prompt/resumir-atendimento.md         → prompt completo (c/ rastreio de tarefas), sanitizado
prompt/resumir-atendimento-basico.md  → variante simplificada, sem rastreio de tarefas
exemplos/exemplo-1-tarefa-nao-vinculada.md → regra 9.1 (tarefa ClickUp comentada, não vinculada)
exemplos/exemplo-2-sdc-pendente.md         → regra 9.4 (solicitação de SDC, retorno pendente)
exemplos/exemplo-3-tarefa-vinculada.md     → regra 9.2 (tarefa ClickUp já vinculada)
exemplos/exemplo-4-sentimento-frustrado.md → regra 8 (métricas de sentimento/satisfação/churn)
exemplos/exemplo-5-retorno-combinado.md    → regra 9.3 (cliente combinou retorno por e-mail)
docs/fluxo-decisao-bpmn.png            → diagrama BPMN da lógica condicional
docs/fluxo-decisao-bpmn.bpmn           → fonte editável do diagrama (BPMN 2.0)
```

## Exemplos

| # | Cenário | Regra do prompt demonstrada |
|---|---|---|
| 1 | Tarefa de melhoria comentada na conversa, mas não vinculada ao ticket | 9.1 |
| 2 | Cliente solicitou consultoria/SDC e ficou de retornar após aprovação interna | 9.4 |
| 3 | Demanda já atendida por tarefa existente, vinculada pelo analista | 9.2 |
| 4 | Cliente frustrado por limitação estrutural do sistema (sem gatilho condicional) | 8 |
| 5 | Cliente precisa confirmar algo internamente e retorna por e-mail | 9.3 |

Os cinco juntos cobrem as 4 verificações condicionais (9.1 a 9.4) e a
classificação objetiva de sentimento/satisfação/churn (8) em um caso onde
nenhum bloco condicional se aplica — mostrando que o prompt não gera ruído
fora de contexto.

## Resultado

- Padronização total do formato de resumo entre analistas.
- Zero retrabalho para identificar pendências esquecidas (tarefa de
  desenvolvimento sem vínculo, retorno de cliente combinado, solicitação a
  outro time) — o prompt sinaliza automaticamente.
- Base para a adaptação posterior à IA de suporte interna da empresa.

## Stack

Google Gemini (prompt engineering) · Movidesk (ticket) · ClickUp (tarefas) —
as duas últimas são ferramentas de mercado, citadas apenas pelo papel que
exercem no fluxo.

---
*Dados de exemplo são fictícios. Nenhuma informação real de clientes,
empresa ou ambiente de produção está presente neste repositório.*
