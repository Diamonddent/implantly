# Implantly — Case Compass · Handoff

Last updated: 1 Dec 2026 · Commit `661baf6` (branch `main`)

## 1. What it is
A dental-implant ordering app for clinics. A doctor picks teeth on a chart, sets each implant (diameter, length, phase, brand), gets a recommended kit (implant + cover screw + healing abutment, or prosthetic / multi-unit parts), reviews the cart, signs in with a clinic account, and sends the order. A separate admin panel manages orders, clinics, prices, offers, stock and settings.

## 2. Live links
| What | URL |
|---|---|
| Doctor app | https://diamonddent.github.io/implantly/ |
| Admin panel (hidden from doctors) | https://diamonddent.github.io/implantly/admin/ |
| Tracking / My orders | https://diamonddent.github.io/implantly/tracking/ |
| Invoice | https://diamonddent.github.io/implantly/invoice/?id=MD-XXXXXX |
| Old prototype (not used, can delete) | https://diamonddent.github.io/implantly/prototype/ |
| Source repo | https://github.com/Diamonddent/implantly |

## 3. Keys, logins and storage keys

### Logins
| Login | Default | Where to change |
|---|---|---|
| Admin panel password | `admin123` (any email accepted) | Admin → Settings → Change admin password (min 6 chars) |
| Clinic accounts | none by default | Admin → Clinics → create user ID + password (8-char generated) |

**Change `admin123` before giving the link to anyone.**

### Browser storage keys (localStorage / sessionStorage)
| Key | Holds |
|---|---|
| `implantly_db` | Cases and orders (`{cases:[], orders:[]}`) |
| `implantly_admin` | Admin data: password, clinics, prices, offers, coupons, order statuses, stock, settings (company, VAT %, VAT no., CR, IBAN, address, WhatsApp, email) |
| `implantly_admin_session` (sessionStorage) | Admin signed-in flag |
| `implantly_clinic_session` | Signed-in clinic `{id, name, username}` |
| `implantly_coupon` | Coupon applied to the current cart |
| `implantly_checkout` | Payment method, case reference, delivery note for the current cart |
| `implantly_currency` | `SAR` (default) or `USD` |
| `implantly_lang` | `en` (default) or `ar` |

### Environment variables
| Var | Use |
|---|---|
| `BASE_PATH` | Build-time sub-path. `/implantly` on GitHub Pages; empty for a root domain. Exposed to the app as `NEXT_PUBLIC_BASE_PATH`. |

### API keys / secrets
- **None are in the code or this zip.** The app has no server and no API keys today.
- GitHub Pages deploy uses the built-in `GITHUB_TOKEN` (Actions secret, automatic).
- Cloudflare and Supabase tokens are kept privately by the owner, not in the repo. When Supabase is added, put the project URL and **anon** key in env vars (`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`); never put the service-role key in front-end code.

## 4. Run and deploy
```bash
npm ci
npm run dev            # http://localhost:3000
BASE_PATH=/implantly npm run build   # static export to out/
```
- Push to `main` → `.github/workflows/deploy.yml` (Node 20, `npm ci`, build, publish `out/` to `gh-pages`).
- Any static host works (Cloudflare Pages, Netlify, Vercel): build command `npm run build`, output `out`, set `BASE_PATH` only if served under a sub-path.

## 5. Stack
Next.js 16 (App Router, `output: "export"`), React 19, lucide-react, sonner (toasts), clsx + tailwind-merge, qrcode. JavaScript/JSX, no TypeScript.
**No Tailwind compiler:** `app/globals.css` is the original compiled CSS. Only use classes that already exist there, or add Tailwind setup first.

## 6. Folder map
| Path | Purpose |
|---|---|
| `app/page.jsx` | Case Builder (tooth chart → recommend → kit → cart → send). ~2,700 lines, minified variable names from the rebuild. |
| `app/marketplace/page.jsx` | Browse/replace components |
| `app/tracking/page.jsx` | Track by order ID, My Orders, Reorder |
| `app/dashboard/page.jsx` | Brand analytics from real local orders |
| `app/invoice/page.jsx` | Tax invoice, ZATCA phase-1 style QR (TLV base64), Print/PDF |
| `app/admin/page.jsx` | Admin: Overview, Orders, Clinics, Prices, Offers & Coupons, Settings |
| `app/layout.jsx`, `app/manifest.js`, `public/sw.js` | Shell, PWA install, service worker |
| `components/Navbar.jsx` | Top bar (hidden on `/admin`) with language/currency switch |
| `components/LocaleSwitch.jsx` | EN/ع and SAR/$ buttons |
| `components/Localizer.jsx` | Arabic + RTL by translating rendered text |
| `components/ClinicLogin.jsx` | Clinic sign-in modal before sending an order |
| `components/OrderActions.jsx` | Invoice / WhatsApp / Email buttons |
| `lib/recommend.js` | Recommendation engine and kit generator |
| `lib/surgical-catalog.js`, `data/*.json` | Catalogue (8 systems: Astra Tech, Nobel Biocare, Straumann, MegaGen, ROOTT) |
| `lib/store.js` | Orders/cases on device, order IDs, totals, reorder, tracking |
| `lib/admin-store.js` | Admin data, `applyPricing`, coupons, clinic login |
| `lib/locale.js` | Currency (SAR at 3.75 peg), `money()`, VAT `totals()`, payment methods |
| `lib/i18n-ar.js` | Arabic dictionary (`AR`) and regex rules (`AR_RULES`) |
| `lib/notify.js` | WhatsApp (`wa.me`) and email (`mailto:`) order messages |

## 7. Business rules
- Prices are **stored in USD** and shown in SAR at 1 USD = 3.75 SAR (or USD). Admin enters prices in the currency shown; it converts on save.
- Price order: SKU price → brand implant price → category price. Then the best of: live offer, or the clinic's special discount %.
- Coupons apply in Order Summary; whole-order coupons need a code.
- VAT 15% by default (Admin → Settings). Totals = subtotal − discount + VAT.
- Order IDs: `MD-` + 6 chars from crypto random, collision-checked.
- Statuses: Pending, Confirmed, Processing, Shipped (asks courier + tracking no.), Delivered, Cancelled.
- Out-of-stock SKUs show a warning in the kit. Lot/batch per item is entered by admin and printed on the invoice.
- No patient names: only a case reference (PDPL).

## 8. Known limits (read before going live)
1. **Everything is per device.** Orders, clinics, prices and admin changes live in each browser's localStorage. A doctor on another phone will not see admin prices or their own login. **Fix: Supabase backend.**
2. **Logins are not real security.** Passwords are plaintext in localStorage; `/admin` is a public URL on a static site.
3. **WhatsApp/email are not automatic.** Buttons open the user's WhatsApp or mail app with the message ready. Automatic sending needs WhatsApp Business API (Meta approval, paid per conversation) and an email service, called from a server (Supabase Edge Function).
4. **No online payment** (Mada/Apple Pay via Moyasar or Tap not added).
5. **Invoice QR is phase-1 style only**, not ZATCA Phase 2 (Fatoora) integration.
6. Original API routes (`/api/cases`, `/api/orders`) were not in the source zip; they were replaced by on-device storage.
7. `app/page.jsx` and `app/marketplace/page.jsx` are large and use short variable names from the rebuild; split/rename when convenient.
8. Catalogue has 8 systems; the client's full brand and price list is still needed.

## 9. Next steps (recommended order)
1. Supabase (Pro $25/mo): tables `clinics`, `brands`, `systems`, `products`, `prices`, `offers`, `coupons`, `stock`, `orders`, `order_items`, `order_status`; Supabase Auth for admin and clinics; RLS so a clinic sees only its orders. Replace `lib/store.js` and `lib/admin-store.js` calls with Supabase queries.
2. Edge Function on new order / status change → email (Resend etc.) + WhatsApp Business API.
3. Host on Cloudflare Pages (free) with the client's domain.
4. Online payment (Moyasar/Tap), ZATCA Phase 2 if the client is VAT-registered.

## 10. Open questions for the client
- Whose Supabase/hosting account (yours or the client's)?
- Admin login email; WhatsApp number and order email for notifications.
- VAT number, CR, IBAN, address for invoices; VAT-registered for ZATCA?
- Full brand list and price list (Excel), per-clinic prices, delivery method (own vs SMSA/Aramex), first payment method.
