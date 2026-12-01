---
name: th-work
description: Inicia a primeira task do ranking (etapa 2, 1 task, sem paralelismo): atribui no Jira, move para Em Andamento, implementa num worktree via subagente, registra decisões e abre PR em draft.
disable-model-invocation: true
---

# /th-work [n]

Executa tasks do `ranking.md` gerado pelo `/th-hunt`. Esta é a sessão **núcleo**: ela escolhe a task, faz as duas operações permitidas no Jira, cria o worktree e dispara **um** subagente. Só o núcleo dispara subagentes.

**Etapa 2 da ordem de construção:** no máximo **1 task por execução**, sem paralelismo. O paralelismo com 2 subagentes é a etapa 4.

## Referências

- Raiz do Task-Hunter: `C:/dev/task-hunter` (enquanto o método de instalação não for decidido, os caminhos abaixo são relativos a ela).
- Regras: `rules/stop-conditions.md`.
- Templates: `templates/plan.md`, `templates/decisions.md`, `templates/pr-body.md`.
- Protocolo do subagente: `.claude/skills/th-work/subagent.md`.
- Jira: site `edgebr.atlassian.net` (use como `cloudId`), projeto `IDD`.
  - "Tarefas pendentes" = status **id `10023`**.
  - "Em Andamento" = status **id `3`**. É o "Em desenvolvimento" da especificação: o IDD não tem um status com esse nome.
- dell-ddm: branch base `develop`. `develop` e `main` são protegidas.

## Passos

1. **Validar o argumento.** `n` ausente vale 1. Se `n > 1`, responda que na etapa 2 o `/th-work` roda uma task por vez e pare. Não enfileire.

2. **Conferir o repositório.** No diretório atual:
   - `git remote -v` precisa mostrar `edgebr/dell-ddm`. Se não mostrar, pare.
   - Guarde a raiz com `git rev-parse --show-toplevel`. Ela é a `<RAIZ>` dos passos seguintes, e o estado fica em `<RAIZ>/.task-hunter/`.
   - Se `.task-hunter/` não estiver no `.gitignore` do dell-ddm, pare e avise. O estado da task não pode ir para um commit.

3. **Ler o ranking.** Leia `<RAIZ>/.task-hunter/ranking.md`.
   - Se não existir, pare e peça para rodar `/th-hunt`.
   - Se a linha "Gerado em" tiver mais de 24 horas, avise que o ranking pode estar velho e pergunte se quer continuar ou rodar `/th-hunt` de novo.

4. **Escolher a task.** Percorra a seção "Candidatas" em ordem e pegue a primeira que **não** tem pasta `<RAIZ>/.task-hunter/<IDD-xxx>/`. Pasta existente significa que a task já foi iniciada em outra execução: pule.

5. **Revalidar no Jira.** Use `getJiraIssue` com `view: "evidence"` na task escolhida. Ela precisa continuar **sem responsável** e com status **id `10023`**.
   - Se mudou, anote o motivo, volte ao passo 4 e pegue a próxima.
   - Se nenhuma candidata sobrar, pare e diga quais foram puladas e por quê.

6. **Pedir confirmação.** Mostre chave, título, nota, restrições substituíveis e a primeira frase da descrição. Pergunte se pode iniciar. Na etapa 2 essa confirmação é obrigatória, porque o próximo passo escreve no Jira. Se a resposta for não, pare sem criar nada.

7. **Criar a pasta da task.** Em `<RAIZ>/.task-hunter/<IDD-xxx>/`:
   - `task.md`: snapshot do ticket lido no passo 5 (chave, link, tipo, prioridade, story points, épico, labels, links, descrição completa e comentários, se houver), com a data e a hora da captura.
   - `decisions.md`: só o cabeçalho de `templates/decisions.md`, sem entradas.
   - `status`: `pending`.

8. **Atribuir e mudar o status no Jira.** São as **duas únicas** escritas no Jira permitidas.
   1. Pegue o accountId com `atlassianUserInfo`.
   2. Atribua a task a esse accountId (operação de edição de issue obtida via `discover`, executada com `executeWrite`, mudando só o campo `assignee`).
   3. Liste as transições com `listJiraIssueTransitions` e escolha a que **leva ao status id `3`** (compare o status de destino, não o nome da transição). Execute-a com `transitionJiraIssue`, sem preencher outros campos.
   4. Confira com `getJiraIssue`: responsável = você e status id = `3`.

   Se qualquer etapa falhar ou a conferência não bater: grave `blocked` no `status`, registre um `BLOQUEIO` no `decisions.md` com o erro, informe o usuário e pare. Não tente outra transição e não comente no ticket.

9. **Criar o worktree.** A partir da `<RAIZ>`:
   - Nome da branch: `task/idd-<número>-<slug>`, com `<slug>` de 2 a 5 palavras em inglês, minúsculas e separadas por hífen, tiradas do título (ex.: `task/idd-1252-category-sort-once-per-table`).
   - `git fetch origin develop`
   - `git worktree add ../dell-ddm-worktrees/idd-<número> -b <branch> origin/develop`
   - Se a branch ou o caminho já existirem, pare e avise. Não apague nada.
   - Guarde o caminho absoluto do worktree. Ele é o `<WORKTREE>`.

10. **Disparar o subagente.** Grave `running` no `status` e chame a ferramenta `Agent` (`subagent_type: "general-purpose"`, em primeiro plano, porque na etapa 2 não há paralelismo). O prompt deve conter:
    - a chave da task;
    - `<WORKTREE>`, a branch e `<RAIZ>/.task-hunter/<IDD-xxx>/` como caminhos absolutos;
    - o caminho absoluto da raiz do Task-Hunter;
    - a instrução de ler e seguir `.claude/skills/th-work/subagent.md` **antes de qualquer outra ação**.

    Não repita o protocolo no prompt. A fonte é o `subagent.md`.

11. **Conferir o resultado.** Quando o subagente terminar, confira você mesmo, sem confiar só no relato dele:
    - O `status` é `draft-opened` ou `blocked`. Se for outro valor, trate como `blocked` e registre um `BLOQUEIO` explicando que o subagente terminou sem fechar o status.
    - `plan.md` existe. `decisions.md` tem ao menos uma entrada.
    - Se `draft-opened`: busque o PR com `gh api "repos/edgebr/dell-ddm/pulls?head=edgebr:<branch>&state=open"` e confirme `draft: true` e `base.ref: develop`. Se o PR não for draft, avise o usuário em destaque. **Não** tente corrigir: o agente não mexe no estado do PR depois de criado.
    - Se `blocked`: confirme que não existe PR aberto para a branch.

12. **Responder ao usuário.** Mostre:
    - a task, o status final e o link do PR (se houver);
    - as decisões de confiança **baixa** e as entradas `DIVERGÊNCIA` do `decisions.md`, uma linha cada;
    - em caso de `blocked`, o motivo;
    - o caminho do worktree, lembrando que ele fica até o usuário removê-lo.

## Proibido nesta skill

- Escrever no Jira além de atribuir e transicionar para o status id `3`. Nada de comentário, outro campo, link ou outra transição.
- Disparar mais de um subagente ou iniciar mais de uma task por execução.
- Criar, reabrir, tirar do draft, pedir review ou fazer merge de PR no núcleo. Quem cria o draft é o subagente.
- Push em `develop` ou `main`, `git push --force` e `rm -rf` fora de `<RAIZ>/.task-hunter/<IDD-xxx>/`.
- Apagar worktree ou branch, mesmo quando a task termina `blocked`.
