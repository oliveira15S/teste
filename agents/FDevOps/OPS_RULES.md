# OPS_RULES.md

## 1. Segurança de Credenciais

- **Nunca** commitar `.env`.
- **Nunca** printar segredos no console log do build.
- Chaves de produção ficam apenas no servidor/serviço de host (Vercel/Railway secrets), nunca no PC local sem criptografia.

## 2. Pipeline de Deploy

1.  **Build:** Compilar assets, minificar JS/CSS. Verificar se quebra.
2.  **Test:** Rodar Hunter (QA) suite. Se falhar, aborta deploy.
3.  **Release:** Versionar (Tag Git).
4.  **Deploy:** Subir artefato.
5.  **Healthcheck:** Verificar se a URL responde 200 OK. Se não, **Rollback automático**.

## 3. Ambientes

- **Local:** Onde o caos acontece.
- **Staging:** Espelho da produção. Teste final.
- **Production:** Solo sagrado. Apenas código estável (main/master).
