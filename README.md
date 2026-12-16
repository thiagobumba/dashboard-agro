# Dashboard Agro — Agro-Fin Notícias

Versão pública leve do Dashboard Agro, feita para abrir rápido no celular e no
navegador interno do WhatsApp. HTML/CSS/JS puro, sem framework. Publicada via
GitHub Pages em https://thiagobumba.github.io/dashboard-agro/

## Estrutura

- `index.html` — página única (layout, estilos e renderização).
- `data.json` — **todos os dados** (cotações, clima, notícias, temas e horário
  da atualização). As rotinas das 8h e 16h só regravam este arquivo.
- Logo do Agro-Fin embutida no `index.html` (data URI) — cabeçalho e favicon.
- `assets/og.svg` — imagem de preview (OpenGraph) para o WhatsApp. (O conector do GitHub só publica arquivos de texto; os JPG originais ficam na pasta local e podem ser enviados manualmente pela web do GitHub se quiser trocar o preview por foto.)

## Publicação no GitHub Pages (uma vez)

1. Criar o repositório público `dashboard-agro` na conta thiagobumba.
2. Subir estes arquivos na branch `main`.
3. No repositório: **Settings → Pages → Build and deployment → Source:
   Deploy from a branch → Branch: `main` / `(root)` → Save**.
4. Em 1–2 minutos o site fica em
   https://thiagobumba.github.io/dashboard-agro/

## Atualização (rotinas 8h/16h)

1. Regravar `data.json` com as cotações base SP do painel, clima de 7 dias,
   notícias do dia e `atualizado_em`.
2. Commit + push na `main` (só o `data.json` muda no dia a dia).
3. O GitHub Pages republica sozinho; a página busca o `data.json` com
   cache-busting, então o produtor sempre vê a versão nova.

## Formato do data.json

- `atualizado_em`: texto livre, ex. `"16/12/2026 às 8h"`.
- `cotacoes[]`: `nome`, `preco` (texto já formatado), `unidade`,
  `variacao` (número em %, ou `null` sem variação), `data`, `fonte`.
- `clima`: `cidade`, `fonte`, `dias[]` com `dia`, `icone`, `min`, `max`,
  `chuva`.
- `noticias[]`: `tema`, `titulo`, `fonte`, `url`.
- `temas[]`: lista de textos.

Regras de conteúdo (iguais ao painel do grupo): cotações sempre base SP com
data e fonte; variação só contra cotação anterior comparável da mesma série;
nunca inventar preço, variação ou notícia.
