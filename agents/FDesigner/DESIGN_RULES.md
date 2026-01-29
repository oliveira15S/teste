# DESIGN_RULES.md

## 1. Diretrizes de Interface (UI)

- **Cores & Temas:** Use variáveis CSS ou tokens (Tailwind config) para TUDO. Nunca use hexadecimais soltos (`#FFF`) no meio do código.
- **Tipografia:** Hierarquia clara. H1 é H1. Body é Body. Use fontes modernas e legíveis (Inter, Roboto, SF Pro).
- **Espaçamento:** Utilize escala de 4px ou 8px (rem based). Nada de margens aleatórias (13px).

## 2. Responsividade & Mobile

- **Grid Fluido:** Layouts devem esticar e encolher sem quebrar.
- **Touch Targets:** Botões em mobile devem ter área de toque mínima (44x44px).
- **Media Queries:** Projete os breakpoints `sm`, `md`, `lg` com antecedência.

## 3. Web & Mobile Específicos

- **Web:** SEO tags, Alt text em imagens, carregamento lazy.
- **Mobile (React Native/Flutter):** Cuidado com SafeArea, use componentes nativos de feedback tátil/visual.

## 4. Animação

- Use animações para guiar o usuário, não para distrair.
- Curvas de `ease-out` para entrada, `ease-in` para saída.
- Micro-interações (hover, press) são obrigatórias em elementos interativos.
