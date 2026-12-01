# Condições de parada

> **Status: rascunho em uso na etapa 2.** O limite de escopo é provisório e deve ser validado pelo José nas primeiras execuções do `/th-work`.

Usado pelo subagente do `/th-work`. Se qualquer condição abaixo for atingida, o subagente:

1. grava `blocked` no arquivo `status` da task;
2. registra uma entrada do tipo `BLOQUEIO` no `decisions.md`, com o motivo;
3. **não** abre PR.

| Condição | Como reconhecer |
| --- | --- |
| Descrição ambígua demais | não dá para escrever critérios de aceite no `plan.md` sem inventar requisito |
| Escopo acima do limite | **provisório:** mais de 10 arquivos fora de `tests/` ou mais de 400 linhas alteradas fora de `tests/` (`git diff --stat origin/develop`) |
| Mudança de schema ou migration | o plano exige alterar schema, migration ou dados persistidos. No dell-ddm, qualquer arquivo novo ou alterado em `backend/*/alembic/` |
| Contrato de API com outro time | muda request ou response de uma API consumida por outro time |
| Testes não rodam localmente | a suíte não sobe ou depende de ambiente real |
