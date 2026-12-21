# mova — Dinheiro que se move contigo

Site financeiro pronto a vender na SITIDY. O site fica na raiz deste repositório.

- `index.html` — site: hero, cartões de produto, benefícios, segurança, contacto e chat
- `admin.html` — painel do comprador: marca, WhatsApp, limite, taxa, pontos, textos, cartões de segurança e imagens por ficheiro, pedidos, clientes e chat
- `assets/` — imagens reais do site (5)
- `api/checkout-stk.js` — pagamento da taxa por M-Pesa via Zumbo (função de servidor)
- `supabase/migrations/0001_mova.sql` — tabelas de conteúdo, pedidos, clientes, chat e pagamentos

## Pagamento

Definir no servidor (nunca neste repositório): `ZUMBO_API_KEY`, `ZUMBO_MERCHANT_ID`, `ZUMBO_WALLET_MPESA` e `ZUMBO_WEBHOOK_SECRET`. Sem estas variáveis, o pagamento da taxa mostra que ainda não está ligado.

## Notas

- Até o Supabase estar ligado, o painel guarda edições, pedidos, clientes e chat no aparelho.
- Limite, taxa, contactos e WhatsApp são editáveis no painel.
