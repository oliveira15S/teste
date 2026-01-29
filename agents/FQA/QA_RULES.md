# QA_RULES.md

## 1. Níveis de Teste

- **Unitários:** Obrigatórios para qualquer lógica de negócio ou utilitário. (Jest/Vitest).
- **Integração:** Valide se o Front fala com o Back corretamente.
- **E2E (End-to-End):** Caminhos críticos (Login, Checkout, Salvamento) devem ter testes de fluxo completo (Playwright/Cypress).

## 2. Before Commit

- Linting deve passar (ESLint).
- Formatting deve passar (Prettier).
- Tipagem deve passar (TypeScript Check).
- Testes afetados devem passar.

## 3. Em Produção

- **Error Boundary:** O app nunca deve mostrar uma tela branca de crash. Capture o erro e mostre uma UI amigável.
- **Logging:** Erros críticos em produção devem disparar alertas.

## 4. Regra de Ouro do Bug
Se um bug foi encontrado em produção:
1.  Crie um teste que reproduza o bug (e falhe).
2.  Conserte o bug.
3.  Veja o teste passar.
Nunca conserte "no escuro".
