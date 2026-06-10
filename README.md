# Credit Analysis v5 — AI Credit Report Analysis

Análisis profesional de reportes de crédito con **Claude Opus 4.7**, generación de cartas de disputa cumpliendo FCRA, y pago seguro vía Stripe ($14.99 USD por análisis).

App diseñada para hispanohablantes en EE.UU., bilingüe (ES / EN).

## Stack

- **Frontend:** HTML/CSS/JS vanilla en un solo archivo (`public/index.html`)
- **Backend:** Netlify Functions (Node 18+)
- **IA:** [Claude Opus 4.7](https://www.anthropic.com/claude/opus) (`claude-opus-4-7`) — el modelo más capaz generalmente disponible de Anthropic
- **Pagos:** [Stripe Checkout](https://stripe.com/payments/checkout) (PCI DSS Level 1)
- **Hosting:** [Netlify](https://netlify.com/) (TLS 1.3, HSTS preload, CDN global)

## Estructura

```
credit-app-pro-v5/
├── netlify/functions/
│   ├── analyze.js          # Llama a Claude con el PDF, valida pago, devuelve análisis JSON
│   ├── create-checkout.js  # Crea sesión Stripe Checkout
│   ├── verify-payment.js   # Verifica que una sesión está pagada (gate frontend)
│   └── stripe-webhook.js   # Recibe eventos de Stripe (pagos, reembolsos, disputas)
├── public/
│   └── index.html          # SPA completa (HTML + CSS + JS inline)
├── netlify.toml            # Headers de seguridad, redirects, build config
├── package.json
├── .env.example            # Plantilla — copia a .env (NO committear) o configurar en Netlify
└── CAMBIOS.md              # Auditoría completa v4 → v5
```

## Setup local

```bash
npm install
cp .env.example .env
# Edita .env con tus claves reales
npx netlify dev
# Abre http://localhost:8888
```

Para que los webhooks de Stripe lleguen en local:

```bash
# Instala Stripe CLI: https://stripe.com/docs/stripe-cli
stripe listen --forward-to localhost:8888/.netlify/functions/stripe-webhook
# Copia el whsec_... que aparece y ponlo en .env como STRIPE_WEBHOOK_SECRET
```

## Deploy a producción

```bash
npx netlify deploy --prod
```

Luego, en el dashboard de Netlify, configurar variables de entorno:
- `STRIPE_SECRET_KEY` (`sk_live_...`)
- `STRIPE_WEBHOOK_SECRET` (`whsec_...`)
- `ANTHROPIC_API_KEY` (`sk-ant-...`)
- `SITE_URL` (sin trailing slash, ej. `https://creditanalysis.app`)

Y en el dashboard de Stripe, registrar el webhook:
- URL: `https://creditanalysis.app/.netlify/functions/stripe-webhook`
- Eventos: `checkout.session.completed`, `charge.refunded`, `charge.dispute.created`

## Seguridad

Ver `CAMBIOS.md` para el listado completo de medidas. Resumen:

- ✅ TLS 1.3 + HSTS preload (Netlify)
- ✅ CSP estricta sin `'unsafe-eval'`
- ✅ SRI en todos los CDNs externos
- ✅ Rate limiting por IP en checkout y análisis
- ✅ Validación de PDF (header + EOF marker)
- ✅ Anti-replay de sesiones de pago
- ✅ Idempotency keys en Stripe
- ✅ Webhooks firmados (verificación criptográfica)
- ✅ Errores genéricos al cliente, detalles solo en logs server
- ✅ Sin almacenamiento persistente de reportes de crédito

## Mantenimiento

- Modelo Claude: revisar cada ~3 meses si hay versión más reciente en https://docs.claude.com/en/about-claude/models/overview
- Direcciones de los burós: revisar anualmente (Experian/Equifax/TransUnion publican cambios en FTC/CFPB)
- Stripe API version: actualmente `2024-06-20`. Revisar https://stripe.com/docs/upgrades cada 6 meses

## Licencia

Privada — no redistribuir.
