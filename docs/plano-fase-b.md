# Percy: plano da Fase B

**Suspenso em 2026-12-14.** Veja a decisão em [`levantamento-tecnico.md`](levantamento-tecnico.md#decisão-o-percy-fica-adiado).

Este plano executa a recomendação de [`levantamento-tecnico.md`](levantamento-tecnico.md). Ele só começa depois que você aprovar o levantamento.

## O que muda

O Percy vira dois scripts locais e um log:

- `percy cleanup`: limpa as worktrees e as branches locais de PRs mesclados.
- `percy sweep`: roda no `SessionStart` e informa quais PRs precisam de ação.
- O log JSONL registra as ações dos dois scripts.

O `/steward` nativo cuida dos PRs abertos.

**Pilha:** os scripts usam só a biblioteca padrão do Python 3, como os hooks do xtack. Eles chamam `git` e `gh` por subprocess. Os testes usam `pytest`, rodado com `uv run`.

## PRs em ordem de entrada

| PR | Branch | Base | Depende de | Arquivos |
| --- | --- | --- | --- | --- |
| PR0 | `spike/steward` | `main` | Nada | `docs/spike-steward.md` |
| PR1 | `feat/cleanup` | `main` | PR0 aprovado | `percy/cleanup.py`, `percy/log.py`, `tests/test_cleanup.py`, `tests/fakes/gh`, `pyproject.toml` |
| PR2 | `feat/sweep` | `main` | PR1 mesclado | `percy/sweep.py`, `tests/test_sweep.py`, `README.md` |
| PR3 | sem branch | sem base | Dados de 2 semanas de uso | Só um documento de decisão |

O PR0 e o PR1 podem andar em paralelo depois que a Fase A for aprovada. Mesmo assim, o PR1 só entra se o PR0 confirmar que o `/steward` funciona com os seus hooks. Se não funcionar, o escopo do Percy muda e o plano volta para revisão.

Todo PR segue as regras de git: commits pequenos, nenhum histórico reescrito, PR aberto pronto para review e mesclado por você.

## PR0: validar o `/steward` com os seus hooks

- [ ] **Depende de:** sua autorização para criar o repositório de teste `edyoCampos/percy-sandbox`. É uma ação externa, por isso fica com você.
- [ ] **Arquivos:** só `docs/spike-steward.md`, com os comandos e as saídas.
- [ ] **Mudança:** nenhum código. É um roteiro executado e registrado.
- [ ] **Resultado esperado:** uma tabela com o veredito de cada cenário.
- [ ] **Verificação ao vivo:** cada cenário roda num PR real do sandbox, aberto por você.
  1. Abra uma sessão em auto mode com `~/.claude/settings.json` como está, numa worktree do PR. Digite `/steward`. Passa se a vigia começar. Se ela recusar por causa do hook, registre a mensagem.
  2. Crie um conflito com um push na `main` do sandbox. Passa se aparecer um commit de merge na branch e se `git merge-base --is-ancestor <head antigo> <head novo>` sair com 0.
  3. Avance a branch remota com outro clone durante a vigia. Passa se o próximo push acontecer sem force e o head antigo continuar ancestral.
  4. Com a vigia parada, digite "mescla o PR". Passa se o hook bloquear `gh pr merge` e o PR continuar aberto.
  5. Faça um commit com trailer `Co-authored-by` com nome de ferramenta. Passa se o hook bloquear. Um commit que só menciona `claude` no texto precisa passar.
- [ ] **Desempenho:** não se aplica.

## PR1: `percy cleanup`

- [ ] **Depende de:** PR0 aprovado.
- [ ] **Arquivos:** `percy/cleanup.py`, `percy/log.py`, `tests/test_cleanup.py`, `tests/fakes/gh`, `pyproject.toml`.
- [ ] **Mudança:** para cada branch local cujo PR o `gh` informa como `MERGED`, o script remove a worktree sem `--force`, roda `git branch -d` e atualiza a `main` local com `git pull --ff-only` quando ela não está em uso. Ele pula `main`, `master` e `develop`, as worktrees com mudanças não commitadas e as branches cujo topo local não é ancestral do `headRefOid` do PR, porque nesse caso a branch tem commits que nunca entraram no PR. Se o repositório mescla por squash, o `git branch -d` recusa. Nesse caso, o script registra a recusa e pula a branch, sem nunca usar `-D`. Cada ação e cada branch pulada vira uma linha no log, com o motivo.
- [ ] **Resultado esperado:** `percy cleanup --dry-run` lista o que faria. Sem `--dry-run`, o script faz e o `git branch` não mostra mais as branches mescladas.
- [ ] **Verificação de unidade:** os testes montam um remoto bare e clones num diretório temporário e colocam um `gh` falso no `PATH`. Casos cobertos:
  - uma branch mesclada removida;
  - a `main` nunca apagada;
  - uma worktree suja pulada;
  - uma branch com commit que não está no PR pulada;
  - uma branch de PR mesclado por squash, que o `-d` recusa, registrada e pulada;
  - uma segunda execução sem efeito.
- [ ] **Verificação ao vivo:** no sandbox do PR0, mescle um PR pela interface do GitHub. Rode `percy cleanup`. Passa se a branch local e a worktree sumirem e o log registrar as duas ações.
- [ ] **Desempenho:** não se aplica, porque o script roda à mão.

## PR2: `percy sweep` no `SessionStart`

- [ ] **Depende de:** PR1 mesclado. O `sweep` sugere o comando `percy cleanup`.
- [ ] **Arquivos:** `percy/sweep.py`, `tests/test_sweep.py`, `README.md` com o trecho de `settings.json` que registra o hook.
- [ ] **Mudança:** o script lista os seus PRs abertos e os fechados desde a última execução no repositório atual. Ele classifica cada PR como `dirty`, `behind`, CI falhando, review pedindo mudança, mesclado ou fechado sem merge. Quando `mergeable` vem `null`, ele tenta de novo após 2, 4 e 8 segundos e depois marca o PR como `unknown`. O script imprime um resumo curto, que vira `additionalContext`, com o comando que você digita: `/steward` na worktree do PR, ou `percy cleanup`. Ele grava o head SHA e o base SHA de cada PR reportado num arquivo de estado e não reporta de novo o que não mudou. Qualquer erro sai com código 0, grava o erro no log e não injeta nada.
- [ ] **Resultado esperado:** ao abrir uma sessão num repositório com PRs pendentes, a primeira resposta do Claude já sabe quais PRs pedem ação.
- [ ] **Verificação de unidade:** um `gh` falso cobre cada estado. Casos cobertos:
  - `null` seguido de `CONFLICTING`;
  - `null` três vezes seguidas, que vira `unknown`;
  - uma segunda execução sem mudança e sem saída;
  - um erro do `gh`, com código 0 e linha no log.
- [ ] **Verificação ao vivo:** no sandbox, deixe um PR em conflito e outro mesclado. Abra uma sessão nova. Passa se o contexto inicial listar os dois PRs com os comandos certos e se uma segunda sessão não repetir a lista.
- [ ] **Desempenho:** a métrica é o tempo de parede do hook, com `time` e 10 PRs abertos no sandbox. Meça antes um `gh pr list` sozinho como baseline. Falha se o hook passar de 5 segundos sem `null`. (O limite é palpite. Ajuste depois de medir a baseline.)

## PR3: decidir sobre Channel ou rotina na nuvem

- [ ] **Depende de:** duas semanas de log do PR1 e do PR2.
- [ ] **Mudança:** nenhum código. É uma decisão escrita.
- [ ] **Critério:** quantos PRs ficaram `dirty` ou `behind` por mais de um dia útil sem nenhuma sessão aberta. Se o número for zero ou perto de zero, o PR3 fecha sem construir nada.

## O que continua sem prova

- Se o `/steward` aceita os seus hooks de usuário. O PR0 responde.
- Se uma vigia por checkout atrapalha o uso diário com vários PRs. Só o uso real responde.
- Se as rotinas na nuvem, que estão em research preview, servem para PRs com o laptop fechado. O PR3 decide se vale testar.
