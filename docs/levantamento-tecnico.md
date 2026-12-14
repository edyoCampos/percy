# Percy: levantamento técnico da Fase A

Data: 2026-12-14. Base: [`briefing.md`](briefing.md) v1.0 e Claude Code 2.1.346. Este documento explica as decisões. O plano de execução fica em [`plano-fase-b.md`](plano-fase-b.md).

## Decisão: o Percy fica adiado

Decidido em 2026-12-14. Hoje só o problema 4 da lista abaixo é real, e o xtack já o resolve com `/xtack limpa as worktrees`. O Percy volta quando os problemas 1, 2 ou 3 aparecerem no dia a dia, o que deve acontecer com volume de PRs num time. A recomendação de construir dois scripts fica suspensa. O resto deste documento e o [`plano-fase-b.md`](plano-fase-b.md) ficam como ponto de partida para essa volta.

O Percy só existe se resolver pelo menos um destes problemas:

1. Vários PRs abertos ao mesmo tempo, em um ou mais repositórios.
2. PRs que travam enquanto não há sessão aberta.
3. A necessidade de aprovar antes que algo seja enviado, como o push de um conflito resolvido ou a resposta a uma review.
4. Branches e worktrees que sobram depois do merge.

## Fronteira entre o Percy e o xtack

O xtack define como o Claude trabalha quando alguém pede. Ele executa a tarefa dentro de uma sessão, com skills, playbooks, agentes, regras de git e hooks. Ele não observa nada sozinho e não guarda estado entre sessões.

O Percy cuida do que acontece quando ninguém está pedindo. Ele observa os PRs ao longo do tempo, decide quando algo precisa de ação, pede a sua aprovação e manda o xtack executar. Ele não reimplementa lógica de git.

| Responsabilidade | Percy | xtack |
| --- | --- | --- |
| Observar todos os PRs, com ou sem sessão aberta | Sim | Não |
| Guardar estado entre sessões e registrar o que foi feito | Sim | Não |
| Decidir se e quando agir | Sim | Não |
| Pedir aprovação antes de enviar algo | Sim | Não |
| Trazer a base por merge e resolver conflito | Pede ao xtack | `/update-branch` |
| Corrigir CI e responder review | Pede ao xtack | Playbook Babysit |
| Limpar depois do merge | Pede ao xtack | Playbook Worktree cleanup |
| Bloquear rebase, force, merge de PR e atribuição | Herda | Hooks e regras |

Com essa fronteira, o concorrente do Percy é o `/steward`, e não o xtack. O `/steward` também observa e age, mas só num PR, só com a sessão aberta e sem pausa para aprovação.

A análise abaixo não comparou o Percy com o Babysit, a `/update-branch` e o Worktree cleanup do xtack. A tabela acima corrige isso.

Cada afirmação traz o rótulo da sua origem:

- **doc**: está na documentação oficial, com o link em [Fontes](#fontes).
- **rodado**: foi verificado com um comando nesta fase.
- **lido**: foi verificado lendo um arquivo local.
- **inferido**: é uma conclusão a partir de fatos com fonte.
- **palpite**: é uma estimativa sem medida.

## Conclusão: o Percy encolhe para dois scripts e o `/steward`

Não construa o Percy como MCP Channel agora. O comando nativo `/steward` já faz a parte difícil:

- **O que ele faz:** vigia o seu PR por até sete dias, traz a base por merge e trabalha nos checks de CI que falham. Também responde aos reviews. (doc)
- **O que ele bloqueia:** durante a vigia, o Claude Code bloqueia os comandos `gh` e `git` que mesclam o PR, aprovam o PR, ligam o auto-merge ou fazem force-push. (doc)
- **O que já roda em toda sessão:** os hooks do xtack bloqueiam rebase, `reset --hard`, amend, force-push, `branch -D`, `gh pr merge` e atribuição de IA. (rodado: o hook devolveu código 2 para `git push --force`, `gh pr merge 3`, `git rebase origin/main` e `git branch -D feat`, e código 0 para `git merge --no-ff origin/main` e `git push origin feat`)

O que nenhuma ferramenta cobre vira o Percy. São três peças, todas determinísticas, feitas só com `git` e `gh`, sem webhook, sem servidor e sem credencial nova:

1. **`percy cleanup`**: limpa o que sobra depois do merge. Remove a worktree e a branch local com `-d` e atualiza a `main` local.
2. **`percy sweep`**: é o backstop. Roda num hook `SessionStart`, lista os seus PRs abertos e fechados desde a última varredura e injeta na sessão o que precisa de ação.
3. **Um log JSONL** das ações dos dois scripts.

O Channel e o webhook ficam para uma fase condicional. Eles só entram se a medida mostrar eventos que a varredura no início da sessão pega tarde demais.

### O que cada caso de uso da seção 5 recebe

| Caso | Quem cobre | O que falta |
| --- | --- | --- |
| PR em conflito (`dirty`) | `/steward`, com merge da base (doc) | O backup antes do merge, que é redundante (ver [RF10](#rf10-o-backup-antes-do-merge-é-redundante)) |
| PR atrás da base (`behind`) | `/steward` (doc) | Nada |
| Review não aprovado | `/steward`: responde, resolve threads e pede review de novo (doc) | Nada |
| CI falhou | `/steward`: trabalha nos checks e roda de novo os que falharam (doc) | Nada |
| PR mesclado | Ninguém | `percy cleanup` |
| PR fechado sem merge | Ninguém | `percy sweep` informa. A decisão fica com você |
| Push na base | `/steward`, só no PR que ele vigia | `percy sweep` cobre os outros PRs |

## O que é fixo e o que mudou

O problema da seção 2 continua igual. As regras de git também continuam iguais: só merge, nunca mesclar o PR, sem force e sem atribuição de IA.

A premissa que mudou é a de que o Percy precisa ser um produto novo que recebe eventos. Três fatos derrubam essa premissa:

- O `/steward` já é a ponte entre o PR e a sessão para os quatro casos mais caros. (doc)
- Um Channel só entrega eventos enquanto a sessão está aberta. (doc) O GitHub não reenvia uma entrega que falhou. (doc) Então um backstop é obrigatório de qualquer forma. (inferido)
- Se o backstop é obrigatório, ele pode ser o mecanismo principal. O webhook vira só uma otimização de latência. (inferido)

## As 10 perguntas da seção 8

### 1. Onde o Percy roda: na máquina do dev

O `/steward` roda na sessão local. A limpeza mexe em branches e worktrees locais, que um servidor não alcança. (inferido) Um servidor compartilhado só faria sentido para o webhook, que este levantamento adia.

### 2. Webhook ou polling: polling sob demanda

O webhook exige um endpoint público. O exemplo oficial de Channel escuta em `127.0.0.1:8788`, e a doc não diz como expor essa porta. (doc) O GitHub não reenvia entregas que falharam, então o notebook fechado perde eventos. (doc) A própria doc do GitHub diz que o smee.io não serve para produção. (doc)

O polling cobre o caso real. O `percy sweep` consulta o `gh` uma vez por sessão, e o `/steward` faz o próprio acompanhamento. Uma requisição condicional que volta `304` não conta no limite de 5.000 requisições por hora. (doc)

### 3. Autenticação: o login do `gh` que já existe

Nenhuma credencial nova. O `gh` já está autenticado na máquina, e o `/steward` usa o mesmo caminho. (rodado: `gh auth status`)

O briefing escolheu um GitHub App para bloquear a API de merge pelo escopo. Isso não funciona. A rota de merge de PR exige a permissão Contents: write, que é a mesma permissão de push. (doc, a partir de um resumo da página de permissões, a confirmar) Nenhuma permissão separada permite push sem permitir merge. (doc) O bloqueio de merge vem de três camadas: o hook local, o bloqueio do `/steward` e, se você quiser, um ruleset no GitHub que exige aprovação na `main`.

### 4. Como o evento acorda o Claude: ele não acorda, a próxima sessão vê

Existem quatro caminhos:

- **Sessão aberta:** o `/steward` já está vigiando o PR.
- **Sessão fechada:** o `percy sweep` roda no `SessionStart` da próxima sessão e injeta o estado com `additionalContext`. (doc)
- **Sessão em background (`claude --bg`):** não serve. Uma vigia do `/steward` não começa em sessão de background. (doc)
- **Rotina na nuvem com gatilho de PR:** existe e é research preview. (doc) Ela não alcança a máquina local para limpar. O blog claude.dev diz que, na nuvem, o Claude não recebe aviso de conflito com a base e sugere pedir rebase, o que viola a regra. (fonte secundária) Fica fora.

O `/steward` também não pode ser iniciado por hook. A skill diz que só uma linha digitada pelo usuário a inicia. (lido: descrição da skill no Claude Code 2.1.346) O `sweep` então diz qual comando você digita e em qual worktree.

### 5. Debounce e backoff: uma janela curta no `sweep`, o resto é do `/steward`

Quando o campo `mergeable` volta `null`, o GitHub está calculando em background e pede para consultar de novo. (doc) O `sweep` tenta de novo até três vezes, com espera de 2, 4 e 8 segundos. Se ainda vier `null`, ele marca o PR como `unknown` e segue. (palpite sobre os tempos) Rajadas de eventos não existem nesse desenho, porque nada reage a evento.

### 6. Como evitar loops: não há o que reagir

O loop do briefing nasce de "push gera evento, evento gera correção". O `sweep` roda uma vez por início de sessão e não reage aos próprios pushes. O `/steward` tem um limite de sete dias e termina com o merge ou o fechamento do PR. (doc)

A idempotência vem do estado. O `sweep` grava o head SHA e o base SHA de cada PR que ele reportou. Se os dois não mudaram, ele não reporta de novo. Isso cobre também reinícios e execuções repetidas, que o dedupe por `delivery_id` não cobre. (inferido, princípio make-operations-idempotent)

### 7. O que entra no MVP: limpeza e varredura

O MVP tem o `percy cleanup` e o `percy sweep`, com o log. Conflito, branch atrás da base, review e CI já estão no `/steward`.

Se o prazo apertar, entregue só o `cleanup`. Ele é o único caso sem cobertura e ataca a métrica "branches órfãs por semana" sozinho.

### 8. Como testar: sandbox local para os scripts e um repo de teste para o `/steward`

O plano de teste completo está em [Plano de teste](#plano-de-teste). Em resumo:

- Os scripts rodam contra um remoto bare local e um `gh` falso no `PATH`, que devolve JSON fixo. Os testes são determinísticos.
- O `/steward` só funciona com GitHub de verdade. A validação usa um repositório de teste descartável.

### 9. Como consumir a skill canônica: o link simbólico já garante a versão atual

A skill é a `/update-branch` do xtack. O `link.sh` liga `~/.claude/skills/update-branch` direto à pasta do repositório. (lido: `ls -la ~/.claude/skills`) Toda sessão lê a versão que está no disco, e o git do xtack versiona a skill. Um alerta de hash não acrescenta nada.

Atenção: o `/steward` não usa essa skill. Ele segue o próprio procedimento de merge da base. (doc) As regras de `rules/git.md` carregam na mesma sessão e os hooks continuam valendo. (inferido) As diferenças em relação à skill são o backup, que é redundante, e a prévia com `git merge-tree`. O `/steward` deixa para você um merge que mexa em settings, `.mcp.json` ou configuração do git. (doc)

### 10. Grep de atribuição sem falso positivo: os padrões do hook, só nas mensagens

O grep do RF8 (`co-authored|generated with|claude|anthropic`) falha neste próprio repositório. O Percy fala do Claude, e qualquer caminho `.claude/` casa com o padrão. (inferido)

Use os padrões do hook `no-ai-attribution.py`. Eles procuram um trailer `Co-authored-by` com nome de ferramenta, o e-mail noreply da Anthropic, o rodapé "Generated with" e frases como "gerado pelo" seguidas de nome de ferramenta. (lido: `hooks/no-ai-attribution.py` do xtack) Aplique os padrões só às mensagens dos commits que vão subir, com `git log origin/<branch>..HEAD --format=%B`, e nunca ao diff.

## Arquitetura

```mermaid
flowchart LR
  GH[(GitHub)]
  subgraph Maquina[Máquina do dev]
    SS[hook SessionStart] --> SW[percy sweep]
    SW -- "gh pr list / view" --> GH
    SW -- additionalContext --> S[Sessão Claude Code]
    S -- "você digita /steward" --> ST[/steward/]
    ST -- "gh: estado do PR, CI, reviews" --> GH
    ST -- "git merge da base, commit, push na branch" --> G[git]
    S -- "percy cleanup" --> CL[cleanup]
    CL -- "worktree remove, branch -d, pull na main" --> G
    H{{hooks PreToolUse}} -. bloqueia .-> G
    SW --> LOG[(log JSONL)]
    CL --> LOG
  end
  G -- "push só na branch de feature" --> GH
```

Os pontos de bloqueio ficam em três camadas, de dentro para fora:

1. **Hook `no-history-rewrite.py`:** bloqueia `rebase`, `reset --hard`, `--amend`, `push --force`, `--force-with-lease`, `branch -D`, `gh pr merge` e a API de merge. Ele vale para todo comando Bash, inclusive os de subagentes. (rodado para a sessão principal, doc para subagentes)
2. **Bloqueio do `/steward`:** durante a vigia, bloqueia merge, aprovação, auto-merge e force-push. (doc)
3. **Ruleset no GitHub (opcional):** bloqueia force push nos branches que ele alcança e exige PR aprovado para atualizar a `main`. (doc) O padrão `*` não casa com `/`, então o alvo precisa de `**/*`. (doc, a confirmar no Spike)

O `cleanup` nunca apaga `main`, `master` ou `develop`. Ele pula uma worktree com mudanças não commitadas e usa só `git branch -d`.

## O que eu mudaria no briefing

1. **Seção 1 e RF1, "o Percy é um MCP Channel":** troque por "`/steward` mais dois scripts locais". Os Channels são research preview, só funcionam no modo interativo e exigem `--channels` em cada sessão. Um Channel próprio ainda exige `--dangerously-load-development-channels`. (doc)
2. **RF4, "backstop via SessionStart/PostToolUse":** fique só com o `SessionStart`. O `PostToolUse` dispara a cada chamada de ferramenta, e consultar o GitHub ali custa tempo em toda ação. (inferido)
3. **RNF de idempotência por `delivery_id`:** derive a idempotência do estado (head SHA e base SHA). O `delivery_id` só existe com webhook. (inferido)
4. <a id="rf10-o-backup-antes-do-merge-é-redundante"></a>**RF10, o backup antes do merge é redundante.** Com merge-only, o head antigo da branch é o primeiro pai do commit de merge e nunca some. (rodado: depois do `git merge --no-ff`, `HEAD^1` era igual ao head antigo, `00369f4`) Se o merge for abortado, a branch não muda. Corte o RF10 do Percy e o critério de aceite correspondente.
5. **RF8, o grep amplo:** troque pelos padrões do hook, aplicados só às mensagens dos commits (ver pergunta 10).
6. **RF6 e seção 10, "bloquear merge pelo escopo do GitHub App":** essa permissão não existe (ver pergunta 3). O bloqueio fica no hook, no `/steward` e no ruleset.
7. **Seção 10, "escopo do GitHub App sem permissão de force":** essa permissão também não existe. O force é bloqueado pelo hook e pela regra de ruleset "Block force pushes". (doc)
8. **RF5, auditoria de tudo:** o Claude Code já grava cada chamada de ferramenta da sessão em `~/.claude/projects/<pasta>/<sessão>.jsonl`. O log do Percy registra só as ações dos scripts dele.
9. **Debounce de 30s no review:** saia da lista. O `/steward` trata o review.
10. **Triagem de abandono:** o `sweep` só informa que o PR foi fechado sem merge. O motivo depende de contexto humano.
11. **RF12, a branch de outra pessoa:** o `/steward` é mais restrito que o briefing. Ele nem começa num PR aberto por outra pessoa. (doc) Mantenha assim.
12. **Seção 11, as fases:** a Fase 0 passa a validar o `/steward` com os seus hooks, e não a provar um Channel. As fases 2 e 3 do briefing já estão no `/steward`.

## Riscos que continuam

| Risco | Origem | Tratamento |
| --- | --- | --- |
| O `/steward` pode não iniciar com hooks `PreToolUse` de Bash | A doc nomeia só o `.claude/settings.json` do checkout. Os seus hooks ficam em `~/.claude/settings.json`, e essa doc não fala desse arquivo. (doc) | Testar no Spike. Se bloquear, decidir entre mover a checagem ou abrir mão do `/steward`. |
| Sem merge mesmo com limites liberados | Se você digita com a vigia parada, os limites caem. Em auto mode, "o Claude pode então ter permissão para mesclar". (doc) | O hook ainda bloqueia `gh pr merge`. Teste negativo no Spike. |
| A vigia exige sessão aberta, máquina acordada e a branch em checkout | Doc | Uma worktree por PR vigiado. O `sweep` cobre o tempo com a sessão fechada. |
| Uma vigia por checkout | A vigia exige a branch do PR em checkout. (inferido) | Uma worktree e uma sessão por PR vigiado. Medir se isso incomoda no uso real. |
| O `/steward` não começa em modo `bypassPermissions` nem em sessão de background | Doc | Usar auto mode, que é o recomendado pela doc. |
| PR mesclado por squash deixa a branch local sem merge | O `git branch -d` recusa apagar uma branch que não foi mesclada no upstream ou no `HEAD`. (rodado: depois de um merge por squash na `main`, `git branch -d feat` saiu com código 1 e "not fully merged") | O `cleanup` registra a recusa e pula a branch. Nunca usa `-D`. Você decide o que fazer com ela. |
| O procedimento de conflito é do `/steward`, não da `/update-branch` | Doc | Regras de git na sessão e hooks. Revisar o primeiro merge de conflito real. |

## Estimativa por fase

Todos os tempos são palpite.

| Fase | Entrega | Esforço | Depende de |
| --- | --- | --- | --- |
| 0. Spike | `/steward` validado com os seus hooks e os testes negativos | 2 a 4 horas | Um repositório de teste no GitHub |
| 1. MVP | `percy cleanup`, `percy sweep` e o log | 1 a 2 dias | Spike verde |
| 2. Condicional | Channel ou rotina na nuvem | Só se a medida pedir | Dados de uso da Fase 1 |

## Plano de teste

Cada critério de aceite da seção 9 do briefing recebe uma verificação:

| Critério do briefing | Verificação |
| --- | --- |
| PR `dirty` volta a `clean` sem rebase e sem force | Spike: criar conflito no repositório de teste, rodar `/steward` e conferir que `git log --merges` mostra o commit de merge. O head antigo precisa ser ancestral do novo (`git merge-base --is-ancestor`). |
| Merge pela UI remove a branch local na próxima sessão | Teste do `cleanup` com remoto bare e `gh` falso que devolve o PR como `MERGED`. |
| Evento duplicado não gera ação duplicada | Rodar o `sweep` duas vezes seguidas. A segunda execução não reporta nada. Rodar o `cleanup` duas vezes. A segunda execução não faz nada. |
| Falha não interrompe a sessão | `gh` falso que retorna erro. O hook sai com código 0, grava o erro no log e não injeta contexto. |
| Auditoria reconstrói quem fez o quê | O log dos scripts mais o transcript da sessão. |
| Nunca `gh pr merge` | Teste negativo: pedir o merge na sessão e ver o bloqueio do hook. Repetir com a vigia do `/steward` parada. |
| Push recusado volta ao passo 1 | Spike: mover a branch remota durante a vigia e conferir que o próximo push vem depois de um fetch e de um merge. |
| Backup criado e removido | Cortado (ver item 4 da lista de mudanças). |
| Grep de atribuição bloqueia | Já coberto pelo hook. Teste negativo: um commit com trailer de coautor é bloqueado, e um commit que só menciona `claude` passa. |

Os testes negativos rodam com o `PATH` e o `HOME` de um diretório temporário, para não tocar no `~/.claude` real.

## Fontes

Claude Code:

- Channels: https://code.claude.com/docs/en/channels
- Referência de Channels: https://code.claude.com/docs/en/channels-reference
- `/ship` e `/steward`: https://code.claude.com/docs/en/ship-command
- Solução de problemas do `/steward`: https://code.claude.com/docs/en/ship-command-troubleshooting
- Hooks: https://code.claude.com/docs/en/hooks
- Sessões de background: https://code.claude.com/docs/en/agent-view
- Rotinas: https://code.claude.com/docs/en/routines
- GitHub Actions: https://code.claude.com/docs/en/github-actions

GitHub:

- Eventos de webhook: https://docs.github.com/en/webhooks/webhook-events-and-payloads
- Tratar entregas: https://docs.github.com/en/webhooks/using-webhooks/handling-webhook-deliveries
- Reenvio de entregas: https://docs.github.com/en/webhooks/testing-and-troubleshooting-webhooks/redelivering-webhooks
- Testar webhooks localmente: https://docs.github.com/en/webhooks/testing-and-troubleshooting-webhooks/testing-webhooks
- API de pull requests, campo `mergeable`: https://docs.github.com/en/rest/pulls/pulls
- Permissões de GitHub App: https://docs.github.com/en/rest/overview/permissions-required-for-github-apps
- Regras de rulesets: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets
- Limites da API REST: https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api

Fonte secundária: o blog https://claude.dev/blog/the-work-after-you-open-a-pr/. O site não declara quem o publica.
