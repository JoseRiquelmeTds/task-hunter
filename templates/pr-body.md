# Tipo da mudança
- [ ] Feature
- [ ] Bugfix
- [ ] Hotfix
- [ ] Refactor
- [ ] Documentação
- [ ] Outro (especifique)

# Propósito da PR
{{o que a task pede e o problema que resolve, em 2 a 4 linhas}}

> PR aberto em **draft** pelo Task-Hunter. Precisa de revisão humana antes de sair do draft.

# Overview das Alterações
- `{{arquivo}}`: {{o que mudou}}

# Como testar
1. `{{comando da suíte}}`
2. {{passo manual, se houver}}

Resultado da suíte: antes {{x passed, y failed}} · depois {{x passed, y failed}}. {{testes que já falhavam antes, se houver}}

# Link da Issue no Jira
[IDD-{{número}}](https://edgebr.atlassian.net/browse/IDD-{{número}})

# Decisões do agente
Principais decisões tomadas durante a execução (registro completo em `.task-hunter/IDD-{{número}}/decisions.md`, local):

- **{{título}}** ({{confiança}}): {{escolha e motivo em uma linha}}

Pontos de menor confiança, para olhar primeiro na revisão:

- {{decisão de confiança baixa ou DIVERGÊNCIA}}

# Checklist
- [ ] Código segue os padrões de estilo do projeto
- [ ] Testes foram adicionados/atualizados
- [ ] Documentação foi atualizada (se necessário)
- [ ] Mudou rota ou autenticação? `docs/auth-routes.md` regenerado (o pre-commit faz isso; sem ele, `python scripts/gen_auth_table.py --service <serviço>`)
- [ ] Não há conflitos com a branch base
- [ ] Nenhum log em INFO/DEBUG inclui conteúdo de mensagem, prompt, resposta do modelo ou contexto RAG (use ids, tamanhos, fingerprint)

# Observações Adicionais
{{limitações, o que ficou de fora, dúvidas para o revisor}}
