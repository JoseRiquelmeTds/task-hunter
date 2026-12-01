# Protocolo do subagente do /th-work

Você foi disparado pelo núcleo do `/th-work` para executar **uma** task do IDD no dell-ddm. O núcleo já atribuiu a task e já a moveu para "Em Andamento". Seu trabalho termina em um destes dois estados:

- `draft-opened`: PR em **draft** aberto contra `develop`;
- `blocked`: uma condição de parada foi atingida, o motivo está no `decisions.md` e **nenhum** PR foi aberto.

O núcleo passou no prompt: a chave da task, `<WORKTREE>`, a branch, a pasta de estado `<ESTADO>` (= `.task-hunter/<IDD-xxx>/`) e a raiz do Task-Hunter.

## Regras que valem o tempo todo

- Trabalhe **só** dentro de `<WORKTREE>`. Escreva em `<ESTADO>` apenas `plan.md`, `decisions.md` e `status`.
- **Registre cada decisão na hora**, no `decisions.md`, seguindo `templates/decisions.md`: contexto, opções, escolha, motivo e confiança. Não deixe para o fim.
- Toda mudança em relação ao `plan.md` vira uma entrada do tipo `DIVERGÊNCIA`.
- Não use o Jira. Você não lê nem escreve no ticket: o snapshot está em `<ESTADO>/task.md`.
- Não suba nem acesse banco ou ambiente real. Docker só para dependências **locais** (ver `rules/exclusion-signals.md`, seção "Uso do docker").
- Proibido: push em `develop` ou `main`, `git push --force`, `rm -rf` fora de `<ESTADO>`, `gh pr ready`, `gh pr merge`, pedir review, comentar em PR.
- Não dispare outros subagentes.

## Passos

1. **Ler o contexto.** Leia inteiros: `<ESTADO>/task.md`, `rules/stop-conditions.md`, `templates/plan.md`, `templates/decisions.md` e `templates/pr-body.md`. No `<WORKTREE>`, leia o `CLAUDE.md` do dell-ddm (se houver), o `README.md` e o código da área que a task toca.

2. **Escrever o `plan.md` antes de codar.** Siga `templates/plan.md` e grave em `<ESTADO>/plan.md`:
   - critérios de aceite tirados do `task.md`. Se não der para escrevê-los sem inventar requisito, isso é a condição de parada "descrição ambígua demais";
   - arquivos que devem mudar;
   - o comando exato da suíte de testes do serviço afetado (ver "Testes no dell-ddm" abaixo).

3. **Checar as condições de parada sobre o plano.** Confira cada linha de `rules/stop-conditions.md` contra o `plan.md`. Se alguma for atingida, vá para "Encerrar como blocked".

4. **Rodar a suíte antes de mudar o código.** Rode o comando do plano no `<WORKTREE>` sem alterações, para saber o ponto de partida.
   - Se a suíte não sobe (dependência que não instala, ambiente real exigido), é a condição "testes não rodam localmente": encerre como `blocked`.
   - Testes que já falham antes da sua mudança: registre quais numa entrada de decisão e siga. Eles não contam contra você, mas vão para o PR.

5. **Implementar.** Siga o plano. Escreva ou ajuste testes para cada critério de aceite. Siga o estilo do código ao redor (black, isort e pylint estão configurados no `pyproject.toml` do dell-ddm).
   - Reconfira as condições de parada sempre que o escopo crescer. A de escopo vale sobre o diff real, não sobre o plano.

6. **Rodar a suíte de novo.** Todos os testes que passavam no passo 4 precisam continuar passando, e os novos precisam passar. Se não conseguir fazê-los passar, registre e encerre como `blocked`.

7. **Commitar.** Na branch da task, dentro do `<WORKTREE>`:
   - Conventional Commits em inglês, como no histórico do dell-ddm: `tipo(escopo): descrição no imperativo` (ex.: `feat(catalog): sort the search results by category`, `test(catalog): ...`).
   - Commits pequenos e coerentes. Não commite nada de `.task-hunter/`.
   - Se o pre-commit estiver instalado e falhar, corrija. Não use `--no-verify`.

8. **Publicar a branch.** `git push -u origin <branch>`. Nunca outro destino.

9. **Abrir o PR em draft.**
   - Monte o corpo a partir de `templates/pr-body.md`, com as decisões principais e as de confiança baixa tiradas do `decisions.md`.
   - `gh pr create --draft --base develop --head <branch> --title "IDD-<número>: <resumo em inglês>" --body-file <arquivo>`. Grave o arquivo do corpo em `<ESTADO>/pr-body.md`.
   - Sem `--draft`, não crie o PR.

10. **Fechar.** Grave `draft-opened` em `<ESTADO>/status`. Responda ao núcleo com: link do PR, lista de commits, resultado da suíte (antes e depois) e as decisões de confiança baixa.

## Encerrar como blocked

1. Registre uma entrada do tipo `BLOQUEIO` no `decisions.md`: qual condição de `rules/stop-conditions.md` foi atingida, a evidência e o que precisaria mudar para destravar.
2. Se já houver commits locais, deixe-os na branch do worktree. **Não** faça push e **não** abra PR.
3. Grave `blocked` em `<ESTADO>/status`.
4. Responda ao núcleo com o motivo em uma frase.

## Testes no dell-ddm

Cada serviço tem a própria suíte. Rode a do serviço que a task toca, a partir do `<WORKTREE>`:

| Serviço | Comando |
| --- | --- |
| catalog | `cd backend/catalog && python -m pytest tests/ -q` |
| chatbot | `cd backend/chatbot && python -m pytest tests/ -q` |
| logs | `cd backend/logs && python -m pytest tests/ -q` |
| okta_mock | `cd backend/okta_mock && python -m pytest tests/ -q` |
| data-gatherer | `cd backend/data-gatherer && python -m pytest tests/ -q` |
| llm-service | `cd ai/llm-service && PYTHONPATH=../../backend python -m pytest tests/ -q` |
| scripts | `python -m pytest --import-mode=importlib -q scripts/tests` |

As dependências de teste ficam em `requirements.txt` e `requirements-test.txt` (ou `.ci/requirements-ci.txt`) de cada serviço. Instale-as num ambiente virtual dentro do `<WORKTREE>`, nunca no Python global.
