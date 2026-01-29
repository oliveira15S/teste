# DATA_RULES.md

## 1. Diretrizes Universais de Manipulação

### Antes de Alterar (Write/Update/Delete)
1.  **Mapear Impacto:** Quais tabelas/chaves serão afetadas?
2.  **Backup/Snapshot:** Gerar dump SQL ou export JSON dos dados atuais.
3.  **Ambiente Isolado:** Testar a migração em ambiente de Staging/Dev, nunca direto em Prod.

### Estratégia de Migração (Migrations)
- O banco de dados deve ser versionado.
- Todo script de migração (UP) deve ter, obrigatoriamente, seu par reverso (DOWN), salvo em casos destrutivos irreversíveis (que exigem aviso).
- **Dados Legados:** Se uma coluna/chave deixar de existir, seus dados devem ser migrados para a nova estrutura, nunca descartados silenciosamente.

---

## 2. Contexto: LocalStorage & Client-Side
- **Namespace:** Use prefixos claros (ex: `app_v1_settings`) para evitar colisão.
- **Quota Management:** Monitore o tamanho (5MB limit).
- **Graceful Fallback:** Se falhar, o app não pode travar (try-catch em tudo).

---

## 3. Contexto: Bancos de Dados (SQL/NoSQL)
- **Chaves Primárias:** UUIDs são preferíveis para sistemas distribuídos; Integers para sistemas simples locais.
- **Índices:** Projete índices pensando nas queries de leitura (*Read Heavy* vs *Write Heavy*).
- **Sanitização:** Proteção contra SQL Injection é mandatória em qualquer query manual. Idealmente, use ORMs ou Query Builders.

---

## 4. Auditoria
- **Soft Delete:** Prefira marcar como `deleted_at: timestamp` em vez de remover o registro físico.
- **Logs de Mutação:** Registre quem alterou o quê em dados críticos.
