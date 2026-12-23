# @fiuzakyo/ui-tailwind

## 1.1.0

### Minor Changes

- 65cb0e2: Sincronização com o Figma (2026-12-23).

  **Resumo para quem usa os pacotes** (nada quebra):

  - **Novos tokens de cor:** escala de cinza `neutral/0`–`neutral/1000` (`bg-vt-neutral-200`, `--vt-neutral-200`…), que acompanha o cinza da marca ativa e é igual no claro e no escuro, e fundos `background/section` e `background/inverse` (`bg-vt-background-section`, `bg-vt-background-inverse`).
  - **Token renomeado:** `surface/background` → `background/page` (`--vt-background-page`, `bg-vt-background-page`). O nome antigo continua funcionando como alias depreciado até a próxima major; troque quando puder. `--background` (shadcn) já aponta para o novo e o valor não mudou.
  - **Profile Card:** o rodapé (métricas + botão seguir) agora quebra linha quando o card é estreito, em vez de espremer os itens.

  <details><summary>Relatório completo do diff</summary>

  **Versão sugerida: minor** (comparado com `origin/main`)

  ### Componentes alterados

  - **Profile Card** (`components/profile-card.tsx`, `ui/skeleton.tsx`): ajuste visual (estilos, espaçamentos ou estados)

  ### Tokens

  - 🔁 `1 · Semantic Colors / surface/background` → `background/page` (o nome antigo continua como alias depreciado até a próxima major)
  - ➕ `1 · Semantic Colors / neutral/0` = `@9 · Paletas por marca/static/white` / `@9 · Paletas por marca/static/white`
  - ➕ `1 · Semantic Colors / neutral/50` = `@0 · Brand/neutral/50` / `@0 · Brand/neutral/50`
  - ➕ `1 · Semantic Colors / neutral/100` = `@0 · Brand/neutral/100` / `@0 · Brand/neutral/100`
  - ➕ `1 · Semantic Colors / neutral/200` = `@0 · Brand/neutral/200` / `@0 · Brand/neutral/200`
  - ➕ `1 · Semantic Colors / neutral/300` = `@0 · Brand/neutral/300` / `@0 · Brand/neutral/300`
  - ➕ `1 · Semantic Colors / neutral/400` = `@0 · Brand/neutral/400` / `@0 · Brand/neutral/400`
  - ➕ `1 · Semantic Colors / neutral/500` = `@0 · Brand/neutral/500` / `@0 · Brand/neutral/500`
  - ➕ `1 · Semantic Colors / neutral/600` = `@0 · Brand/neutral/600` / `@0 · Brand/neutral/600`
  - ➕ `1 · Semantic Colors / neutral/700` = `@0 · Brand/neutral/700` / `@0 · Brand/neutral/700`
  - ➕ `1 · Semantic Colors / neutral/800` = `@0 · Brand/neutral/800` / `@0 · Brand/neutral/800`
  - ➕ `1 · Semantic Colors / neutral/900` = `@0 · Brand/neutral/900` / `@0 · Brand/neutral/900`
  - ➕ `1 · Semantic Colors / neutral/950` = `@0 · Brand/neutral/950` / `@0 · Brand/neutral/950`
  - ➕ `1 · Semantic Colors / neutral/1000` = `@0 · Brand/neutral/1000` / `@0 · Brand/neutral/1000`
  - ➕ `1 · Semantic Colors / background/section` = `@0 · Brand/neutral/50` / `@0 · Brand/neutral/950`
  - ➕ `1 · Semantic Colors / background/inverse` = `@0 · Brand/neutral/1000` / `@9 · Paletas por marca/static/off-white`
  - ✏️ `0 · shadcn Theme / background`: `@1 · Semantic Colors/surface/background` → `@1 · Semantic Colors/background/page`

  ### Coleções renomeadas no Figma

  - `_Colors Primitives` → `9 · Paletas por marca` (conteúdo igual; nada muda no código)

  </details>

### Patch Changes

- Updated dependencies [65cb0e2]
  - @fiuzakyo/tokens@1.1.0

## 1.0.0

### Major Changes

- b9511d9: Primeira versão do Voltron Design System em código, sincronizada com o Figma em 27/10/2026.

  - Tokens: 640 variáveis em 12 coleções, 3 marcas (Whitelabel, Detetive Auto, Verax), temas claro e escuro, 50 estilos de texto e 16 sombras.
  - Componentes: 62 componentes do Figma (21 Atoms, 32 Molecules, 8 Organisms) em 47 arquivos de código, disponíveis como registro shadcn/ui, pacote React com Tailwind e pacote React com CSS pronto.

### Patch Changes

- Updated dependencies [b9511d9]
  - @fiuzakyo/tokens@1.0.0
