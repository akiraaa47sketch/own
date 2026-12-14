# Neon GPS

GPS para celular feito como app web (PWA): mapa cinza no estilo minimapa de jogo, rota rosa curva a curva, voz em português, velocímetro e previsão de chegada.

- Mapa em 3D com prédios em volume e relevo (o botão 3D/2D desliga os dois em celulares mais fracos)
- Busca de endereços e estabelecimentos por nome, priorizando os mais próximos
- Atalhos de categoria: postos, farmácias, mercados, restaurantes, padarias e cafés, estacionamentos, hospitais, bancos
- Estabelecimentos aparecem no mapa; tocar num deles traça a rota

## Como usar no celular

O GPS do navegador só funciona com endereço `https://`, então o app precisa ficar hospedado num site. Duas opções grátis:

- **GitHub Pages:** em *Settings → Pages*, escolha o branch `main` e a pasta raiz. O app fica em `https://<usuário>.github.io/<repositório>/neon-gps/`.
- **Netlify Drop:** arraste a pasta `neon-gps` em app.netlify.com/drop.

Depois abra o link no celular e adicione à tela inicial (iPhone: Compartilhar → Adicionar à Tela de Início; Android: menu ⋮ → Instalar app).

## Arquivos

- `index.html`: o app inteiro (mapa, busca, rotas, navegação e voz)
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`: instalação como app
- `sw.js`: guarda o app em cache para abrir mais rápido

## Serviços usados

Mapas: OpenFreeMap / OpenStreetMap. Relevo: Mapzen Terrain Tiles (AWS). Rotas: FOSSGIS / OSRM. Busca de endereços: Nominatim. Busca de estabelecimentos por categoria: Overpass API. Todos gratuitos e sem chave, adequados para uso pessoal.
