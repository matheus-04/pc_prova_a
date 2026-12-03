# RobuxPay — Loja demonstrativa
Adaptação escolar da base GoodPay. O catálogo e as transações são fictícios. Não é uma loja oficial Roblox, não coleta credenciais do Roblox, não processa pagamentos e não entrega Robux reais.

## Abrir
1. Extraia o ZIP e abra a pasta RobuxPay-Loja no VS Code.
2. Use Live Server em `public/index.html` (ou `python -m http.server 8000 --directory public`).
3. Conta de teste: `jogador1@example.com`, senha `123456`. Para cadastrar, utilize `jogador99@example.com` e a mesma senha de teste.

## Estrutura
- `public/index.html`: navegação, carrossel, 6 pacotes, 3 cards de vantagens, busca, ordenação e carrinho.
- `public/dashboard.html`: saldo virtual, pontos, extrato e resgate.
- `public/bootstrap/`: Bootstrap 5.3.6 local e CSS de complementos; sem dependência de CDN.
- `public/engine/index.js`: login, cadastro, carrinho, compra simulada, resgate e filtros.
- `public/engine/users.json` e `products.json`: dados fictícios iniciais.
- `public/assets/`: ilustrações vetoriais originais, logo, banners e cards.

O localStorage simula a persistência no navegador. Não é autenticação segura nem banco de dados para produção. Os preços são exemplos arbitrários e não representam preços oficiais. Para reiniciar os testes, limpe os dados locais do site.
