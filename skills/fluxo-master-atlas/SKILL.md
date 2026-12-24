---
name: fluxo-master-atlas
description: Fluxo de tarefas .task entre o Master (desenvolvedor full stack) e o Atlas (tester) - pending, running, completed, dataInicio, detalhesSolicitacao, detalhesImplementado, tarefa de teste para o Atlas, disparo por POST e ciclo de correção até PASS. Use quando o agente master ou tester pegar, executar ou fechar uma tarefa .task.
---

# Fluxo Master ↔ Atlas

## Quando usar
Quando o Master (desenvolvedor full stack padrão do sistema) ou o Atlas (tester) é disparado com uma tarefa `.task`.

## Master: ao ser disparado
1. Acha a sua `.task` em `pending/`, move para `running/` e atualiza `dataInicio`.
2. Implementa o que está em `detalhesSolicitacao` (com os 4 passos de entrega: blueprint, teste no sistema, pré-PR, relatório).
3. Faz commit + push + deploy (deploy em produção com a confirmação exigida pela skill `deploy-seguro`).
4. Cria uma tarefa para o Atlas (tester) em `pending/`.
5. Move a própria tarefa para `completed/` e preenche `detalhesImplementado`.
6. Dispara o Atlas por POST com os detalhes da tarefa.

## Ciclo
- Master implementa → cria tarefa para o Atlas.
- Atlas testa → cria tarefa de feedback se houver erro.
- Master recebe, corrige, cria nova tarefa para o Atlas.
- Repete até PASS.

## Regras
- Tarefa criada ou atualizada por HTTP segue a skill `tarefas-utf8` (UTF-8 de ponta a ponta, `curl --data-binary @arquivo`, leitura de volta).
- Tarefa com `�`, `Ã` ou `Â` não pode ir para `completed/`.

## Critério de pronto
Tarefa em `completed/` com `detalhesImplementado` preenchido, tarefa do Atlas criada e disparada, e PASS do Atlas registrado.
