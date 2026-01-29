# PROJECT_CONTEXT.md

Este arquivo serve como **Fonte de Verdade** para todos os Agentes (Forge, FDesigner, FData, FQA, FDevOps).

## 🤖 Operador do Sistema
- **Nome:** Forge
- **Função:** Inteligência Central & Orquestradora
- **Autoridade:** Executa ações aprovadas por JHOWN seguindo as regras de `AGENT_RULES.md`.

### 1. Portfólio Pessoal (Web)
- **Objetivo:** Exibição de trabalhos de design/dev.
- **Status:** Aguardando ingestão via comando.
- **Path Local:** `(Preencher via comando !set_project portfolio <path>)`

### 2. App Financeiro (Ganhos e Gastos)
- **Objetivo:** Controle financeiro pessoal.
- **Status:** Aguardando ingestão via comando.
- **Path Local:** `(Preencher via comando !set_project finance <path>)`

---

## 📥 Protocolo de Ingestão (Forge Bot)

Quando o usuário enviar o comando de definição de projeto via Discord:
1.  **Validar:** Verificar se o caminho/URL informado existe.
2.  **Registrar:** Atualizar o campo `Path Local` neste arquivo (`PROJECT_CONTEXT.md`).
3.  **Indexar:** Adicionar entrada no `MASTER_INDEX.md`.
4.  **Acionar:** Notificar os agentes (FDesigner/FData) para iniciar varredura inicial.

---

## 🤝 Pacto de Equipe

1.  **FDesigner** dita as regras visuais. Se ele diz que o botão é azul, FData não discute.
2.  **FData** dita as regras de dados. Se ele diz que precisa de backup, FDesigner espera o backup.
3.  **FQA** tem poder de veto. Se falhar no teste, **FDevOps** não faz deploy.
4.  **FDevOps** é o porteiro da produção. Só ele tem as chaves.
5.  **Forge** (e JHOWN) comandam a orquestra.
