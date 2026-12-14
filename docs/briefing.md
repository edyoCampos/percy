# Percy — Briefing de Produto (Discovery) e Pedido de Levantamento Técnico

Versão: 1.0 — Consolidada (corrigida após revisão do workflow de git do time)
Autor: [PO]
Status: Aguardando levantamento técnico, estimativa e plano de execução
Nome do produto: Percy — "o vigia de PRs que não deixa nada passar."

Sobre o nome: "Percy" segue o mesmo registro do Benny — nome próprio curto, amigável, fácil de virar verbo ("o Percy sinalizou o conflito", "deixa o Percy atualizar a branch"). Foneticamente evoca "PR" (P-ercy) e carrega a ideia de um batedor que observa o terreno à frente. Alternativas consideradas: Miles (merges), Remy (remedy/correção), Otto (automação). Nome a validar com o time.

## 0. Nota de revisão (por que esta versão existe)

A versão 0.1 deste briefing continha erros conceituais graves em relação ao workflow de git do time, documentado na skill "Atualize a branch trazendo para dentro". Esta versão corrige:

- Rebase e force-push estão PROIBIDOS. O fluxo é merge-only (`git merge --no-ff origin/<base>`), com push normal, sem force.
- O Percy NUNCA mescla o PR. Quem mescla é a revisora, após CI verde.
- Push só para a branch de feature, nunca para base/stage/main.
- Resolução de conflito mantém os dois comportamentos, nunca `--ours`/`--theirs` no arquivo inteiro.
- Backup local obrigatório antes do merge e grep de atribuição de IA antes do push são etapas do workflow e agora fazem parte dos requisitos.

## 1. Resumo executivo

O Percy é um MCP Channel que observa eventos de Pull Requests (merge, close, conflito, review, falha de CI) e injeta notificações acionáveis na sessão do Claude Code, disparando workflows de correção que seguem estritamente o workflow de git do time — atualização de branch merge-only, resolução de conflitos mantendo os dois lados, resposta a reviews e limpeza pós-merge. O Percy não substitui o Claude nem os Hooks: ele é a ponte de eventos externos que o Hook, sozinho, não consegue enxergar. E ele nunca mescla o PR — apenas mantém a branch atualizada e saudável para a revisora.

## 2. Problema

Hoje, eventos de PR que acontecem fora da sessão do Claude (merge pela UI, review de colega, CI quebrando, base que avançou) não chegam ao agente. O resultado é trabalho manual e reativo: o dev precisa perceber o conflito, abrir o Claude, explicar o contexto, lembrar as regras de merge-only e repetir instruções. Isso gera retrabalho, branches órfãs, PRs parados e risco de alguém "resolver" com rebase/force por pressa.

## 3. Visão e objetivo

Transformar eventos de PR em ações de correção autônomas, rastreáveis e conformes ao workflow do time, sem que o humano precise reinjetar contexto.

Objetivos de negócio (a validar):

- Reduzir o tempo médio entre "PR ficou dirty/behind" e "PR voltou a green".
- Eliminar branches locais órfãs após merge.
- Reduzir idas e voltas em reviews (aplicar feedback de review automaticamente).
- Reduzir o risco de violação do workflow (rebase/force acidental), porque o Percy executa a skill canônica em vez de improvisar.

## 4. Não-objetivos (fora de escopo)

- Mesclar PRs. O Percy nunca chama `gh pr merge` nem a API de merge. Quem mescla é a revisora.
- Substituir o Bugbot ou o code review humano.
- Gerenciar PRs de repositórios de terceiros (só repos com permissão explícita).
- Interface gráfica própria (o Percy vive no terminal/sessão do Claude).
- Fazer rebase, reset, amend ou force-push (proibidos pelo workflow).

## 5. Casos de uso — o que o Percy observa e a ação seguinte

| Evento | Condição | Ação seguinte (workflow) |
| --- | --- | --- |
| `pull_request` | `mergeable_state: dirty` (conflito) | Atualização merge-only: `git fetch --prune`; conferir estado local/remoto; criar `backup/<branch>-<ts>`; `git checkout <branch>`; `git merge --no-ff origin/<base>`; resolver conflitos mantendo os dois lados; `git diff --check`; `git add` + commit de merge; validar; `git push origin <branch>` sem force; atualizar texto do PR se necessário; não mesclar. |
| `pull_request` | `mergeable_state: behind` | Mesmo fluxo de merge base → branch (não é rebase). |
| `pull_request_review` | Review não aprovado | Após debounce (~30s), aplicar correções em commits separados e `git push origin <branch>` sem force. |
| `workflow_run` | Falha em CI | Diagnosticar, corrigir em commit separado e `git push origin <branch>` sem force. |
| `pull_request` closed | `merged: true` | Limpeza pós-merge: deletar branch local com `-d`, remover worktree, atualizar main local. Nunca deletar main/master/develop. |
| `pull_request` closed | `merged: false` | Triagem de abandono: investigar motivo e sugerir descarte ou reformulação. |
| `push` na base (main/develop) | PRs abertos existem | Varredura de saúde: detectar PRs que ficaram behind/dirty (o GitHub não emite evento de PR quando a base avança). |

## 6. Requisitos funcionais (RF)

- RF1: Receber webhooks do GitHub via MCP Channel e injetar notificação `<channel>` na sessão ativa do Claude.
- RF2: Mapear cada evento a um workflow de correção configurável (skill/subagente), consumindo a skill canônica do time ("Atualize a branch trazendo para dentro") como instrução.
- RF3: Implementar debounce e retry para o estado `mergeable: UNKNOWN` (o GitHub demora a recalcular após push).
- RF4: Operar em dois modos: reativo (evento chega com sessão aberta) e backstop (SessionStart/PostToolUse para eventos perdidos).
- RF5: Registrar auditoria de cada evento recebido e ação tomada (log estruturado).
- RF6: O Percy nunca executa `gh pr merge` nem a API de merge do GitHub. O PR permanece aberto; a mesclagem é da revisora.
- RF7: Toda correção de conflito segue o fluxo merge-only (`git merge --no-ff origin/<base>`), com resolução mantendo os dois comportamentos e push sem force.
- RF8: Antes do push, o Percy executa as validações do time: testes, lint, build, checagem de timestamp de migração e grep de atribuição de IA no histórico (`co-authored|generated with|claude|anthropic` deve dar vazio).
- RF9: Se o push for recusado porque o remoto andou, o Percy volta ao passo 1 (fetch + conferir estado), nunca força.
- RF10: O Percy cria `backup/<branch>-<timestamp>` antes do merge e o remove com `-d` (nunca `-D`) após push confirmado e CI verde.
- RF11: O Percy nunca faz checkout, commit ou push em base/stage/main.
- RF12: Se a branch for de outra pessoa, o Percy para e confirma com o usuário antes do push.

## 7. Requisitos não-funcionais (RNF)

- Proibição de force: nenhum `push --force`, `--force-with-lease`, `reset --hard`, `commit --amend` ou rebase. Se o push for recusado, reiniciar o ciclo de conferência (passo 1 do workflow).
- Idempotência: o mesmo evento recebido duas vezes não pode disparar duas correções (dedupe por `delivery_id` do GitHub).
- Segurança: escopo mínimo de permissões (read em PRs, write apenas em branches de feature, nunca em base/stage/main); segredos fora do repositório.
- Guardrails de limpeza: nunca deletar main/master/develop; pular worktree ativo; pular branch com mudanças não commitadas; usar `git branch -d` (não `-D`).
- Resiliência: falha do Percy não pode travar a sessão do Claude (falha silenciosa + log).
- Observabilidade: métricas de eventos recebidos, ações executadas, sucesso/falha por tipo.
- Conformidade: toda ação de git do Percy deve ser rastreável à skill canônica do time; desvios geram alerta no log.

## 8. Perguntas abertas — o que precisamos do levantamento técnico

1. Onde o Percy roda? Processo local na máquina do dev, servidor compartilhado da equipe, ou ambos? Impacto em latência, custo e segurança.
2. Webhook vs. polling? Webhook exige endpoint público (túnel/ngrok?) — isso é aceitável? Ou polling da API do GitHub é suficiente para o MVP?
3. Modelo de autenticação: GitHub App (recomendado para webhooks + permissões granulares, e para bloquear a API de merge no escopo) vs. PAT? Quem gerencia e rotaciona credenciais?
4. Como o evento "acorda" o Claude? O Channel injeta na sessão ativa; e se não houver sessão ativa? Fila persistente? Spawn de sessão?
5. Qual a política de debounce/backoff para `mergeable: UNKNOWN` e para rajadas de eventos (ex: vários pushes seguidos)?
6. Como evitar loops? Uma correção do Percy gera um push, que gera novo evento — qual o circuit breaker? Limite de tentativas por PR?
7. Quais workflows entram no MVP vs. fases seguintes (sugestão: conflito dirty + limpeza pós-merge primeiro)?
8. Como testar? Ambiente de sandbox com repo de teste e eventos simulados. Como validar que o Percy não faz rebase/force nem mescla?
9. Como o Percy consome a skill canônica do time? A skill é versionada no repo; como garantir que o Percy use a versão vigente e alerte se ela mudar?
10. Como validar o grep de atribuição de IA sem bloquear commits legítimos com a palavra "claude" em contextos válidos (ex: nome de variável)?

## 9. Critérios de aceite (alto nível)

- [ ] Um PR que fica dirty dispara merge-only e volta a clean sem intervenção humana, sem rebase e sem force-push.
- [ ] Um merge pela UI do GitHub resulta em branch local removida na próxima sessão (backstop).
- [ ] Evento duplicado não gera ação duplicada (teste de idempotência).
- [ ] Falha do Percy é logada e não interrompe a sessão do Claude.
- [ ] Auditoria permite reconstruir "quem fez o quê e por quê" para cada PR.
- [ ] O Percy nunca executa `gh pr merge` nem a API de merge (verificável por log e por escopo de permissão).
- [ ] Push recusado resulta em retorno ao passo 1, nunca em force.
- [ ] Backup local é criado e removido com `-d` (verificável por log).
- [ ] Grep de atribuição de IA roda antes do push e bloqueia se encontrar.

## 10. Riscos e mitigações

| Risco | Mitigação |
| --- | --- |
| Percy forçar push ou rebase por engano | Regra explícita no Channel: merge-only, sem force; validação no script antes de qualquer push; escopo do GitHub App sem permissão de force. |
| Percy mesclar o PR indevidamente | Bloquear `gh pr merge` e a API de merge no escopo de permissões do GitHub App; regra explícita no Channel. |
| Conflito resolvido perdendo um dos lados | Instrução explícita de manter os dois comportamentos; proibição de `--ours`/`--theirs` no arquivo inteiro; revisão humana em caso de dúvida. |
| Percy apaga branch errada | Guardrails do RNF + `git branch -d` + dry-run no MVP + pular worktree ativo e mudanças não commitadas. |
| Loop de eventos (push ↔ correção) | Circuit breaker e limite de tentativas por PR. |
| Endpoint público exposto | Preferir GitHub App + túnel autenticado; validar assinatura do webhook. |
| Estado UNKNOWN gera falso negativo | Debounce + reconsulta + evento de push como gatilho secundário. |
| Custo de sessões acordadas | Batching de eventos e priorização por severidade. |
| Skill canônica muda e Percy fica desatualizado | Versionar a skill e alertar quando o hash mudar; Percy recarrega antes de executar. |
| Grep de atribuição de IA bloqueia commit legítimo | Whitelist de contextos válidos; revisão manual em caso de falso positivo. |

## 11. Fases sugeridas (a validar no planejamento)

- Fase 0 — Spike técnico: provar que um MCP Channel recebe webhook e injeta na sessão (1 evento, 1 ação), com a skill canônica do time como instrução. Validar que o Percy não faz rebase/force nem mescla.
- Fase 1 — MVP: conflito (dirty) + limpeza pós-merge, com idempotência, guardrails e backup local.
- Fase 2 — Expansão: behind, varredura por push na base, resposta a review.
- Fase 3 — Maturidade: falha de CI, triagem de abandono, métricas e dashboards.

## 12. Métricas de sucesso

- Tempo médio "PR dirty → PR clean".
- % de PRs resolvidos sem intervenção humana.
- Nº de branches órfãs por semana (meta: zero).
- Taxa de falsos positivos/ações indevidas (meta: < 1%).
- Taxa de violação do workflow (rebase/force/merge indevido) — meta: zero.

## 13. O que esperamos como entrega do levantamento técnico

- Decisões fechadas para as 10 perguntas da seção 8, com justificativa.
- Arquitetura proposta (diagrama: GitHub → Channel → sessão Claude → skill canônica → Hooks de backstop), com destaque para os pontos de bloqueio (sem force, sem merge, sem push na base).
- Estimativa por fase (esforço, dependências, riscos técnicos).
- Plano de teste (sandbox, simulação de eventos, critérios de aceite verificáveis, incluindo testes negativos de rebase/force/merge).
- Recomendação de escopo do MVP — o que cortar se o prazo apertar.
