# Publicação Web — GC Ranch Sorting

## Arquivos incluídos
- `index.html`: Painel de controle web (substitui o antigo `painel.html`).
- `overlay.html`: Camada transparente de overlay para transmissão (substitui o antigo `gc.html`).
- `INSTRUCOES.md`: Este guia.

## Como subir para um site
1. Coloque `index.html` e `overlay.html` na pasta raiz pública do seu site (ex.: `public_html/`, GitHub Pages, Netlify ou Vercel).
2. Acesse `https://seu-dominio.com/` para abrir o painel (`index.html`).
3. Clique em **Abrir Prévia do GC** (abre `https://seu-dominio.com/overlay.html`).

## Como usar no OBS Studio
1. No OBS, adicione uma fonte **Navegador (Browser)**.
2. Informe a URL `https://seu-dominio.com/overlay.html` (largura `1920`, altura `1080`).
3. Mantenha o painel (`index.html`) e o overlay (`overlay.html`) abertos no **mesmo navegador** no computador da transmissão para que `BroadcastChannel` e `localStorage` sincronizem instantaneamente.
