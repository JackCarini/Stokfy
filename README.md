# Stokfy

App de lista de compras e dispensa doméstica (PWA, funciona offline).

## O que faz

- **Lista de compras**: itens com quantidade e preço, agrupados por setor. O preço do item já vem preenchido com o último preço pago.
- **Colar lista**: cola uma mensagem (ex: do WhatsApp) e o app separa os itens por linha, mostra uma prévia e adiciona os confirmados à lista. Também aceita compartilhamento direto do WhatsApp: Compartilhar → Stokfy.
- **Dispensa**: controla o estoque da casa, estima quanto cada item dura (pelo consumo) e sugere o que recomprar.
- **Teto mensal**: orçamento do mês com gasto acumulado e restante após a lista atual.
- **Preços**: compara o preço da última compra com o anterior, item por item.
- **Histórico**: compras anteriores por mês, com total geral.
- **Backup**: exporta e importa todos os dados em JSON.
- **Offline**: os dados ficam salvos no aparelho (localStorage) e o app abre sem internet graças ao service worker.

## Como usar

Abra https://jackcarini.github.io/Stokfy/ no celular e toque em Instalar (ou "Adicionar à tela de início").

## Estrutura

- `index.html` — o app inteiro (HTML + CSS + JS)
- `manifest.json` — dados do PWA (ícones, compartilhamento)
- `pwabuilder-sw.js` — service worker (cache offline)
