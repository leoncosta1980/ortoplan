# OrtoPlan 1.1.4

Planejador de missões de waypoints para ortofoto e 3D, com exportação KMZ (DJI WPML) para o DJI Fly (testado com DJI Lito X1 + DJI RC 2).

Desenvolvedor: Leonardo de Oliveira da Costa

## Arquivos
- `index.html` — o app inteiro
- `sw.js` — funcionamento offline (PWA)
- `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` — instalação como app

## Publicar no GitHub Pages
1. Crie um repositório público (ex.: `ortoplan`) em github.com/new.
2. Envie todos os arquivos acima para a raiz do repositório (Add file → Upload files → Commit).
3. Settings → Pages → Source: "Deploy from a branch" → Branch `main`, pasta `/ (root)` → Save.
4. Em 1–2 minutos o site fica em `https://SEU-USUARIO.github.io/ortoplan/`.

## Atualizar
Envie o novo `index.html` (e `sw.js`, se mudou) por cima dos antigos. Ao mudar o app, troque o nome do cache na 1ª linha do `sw.js` (ex.: `ortoplan-v7`) para os aparelhos baixarem a versão nova.

## Serviços externos (gratuitos, sem chave)
Esri (imagens, ruas, topográfico) · Nominatim/OSM (busca) · Open-Meteo/Copernicus GLO-90 (elevação)
