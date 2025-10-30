# NIX ÓCULOS — Next.js E-commerce (scaffold)

Conteúdo incluído:
- Next.js app básico (páginas: `/` catálogo, `/cart`)
- Carrinho no cliente (React Context)
- Endpoint servidor `/api/create-checkout-session` com placeholder para Stripe
- Instruções para integrar Stripe e opções de PIX (Gerencianet / Pagar.me / Mercado Pago)
- Arquivos de exemplo e logo

## Como usar localmente

1. Instale dependências:
```bash
npm install
```

2. Defina variáveis de ambiente (exemplo `.env.local`):
```
STRIPE_SECRET_KEY=sk_test_your_key
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_your_key
```

3. Rodar em desenvolvimento:
```bash
npm run dev
```

## Deploy (gratuito / profissional)
- Recomendado: Vercel (deploy Next.js nativamente) — possui plano gratuito que serve bem lojas pequenas.
- Alternativas: Netlify (Next support), Render, Fly, Cloudflare Pages.
- Para funções server-side (criar PaymentIntents), Vercel/Render são simples.

## PIX no Brasil
Stripe oferece integração limitada para PIX — opção comum no Brasil é integrar com provedores locais como Gerencianet ou Pagar.me que oferecem API para gerar QR Code PIX. Outra opção é Mercado Pago.
No projeto deixei instruções e um endpoint de exemplo (`/api/create-pix`) — você deverá usar as credenciais do provedor escolhido e devolver ao cliente o QR string/código para pagamento.

## ZIP e próximo passo
Baixe o ZIP anexado e abra a pasta `nix-next`. Substitua as chaves Stripe e configure o provedor PIX de sua escolha. Se quiser, eu configuro a integração Stripe Checkout e um fluxo de PIX com Gerencianet (preciso das credenciais de teste).
