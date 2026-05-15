# Atrå Bryggeri — website

Single-page bilingual (Norwegian Bokmål / English) marketing site for
Atrå Bryggeri, a craft brewery in pre-launch on a smallholding in Atrå,
Tinn kommune, Telemark.

## What's here

| File              | Purpose                                                   |
|-------------------|-----------------------------------------------------------|
| `index.html`      | The page. Inline JSON-LD, OG tags, all section markup.    |
| `style.css`       | Stylesheet. No framework. Mobile-first.                   |
| `images/`         | SVG logo, favicon, OG cover. See `images/README.md`.      |
| `sitemap.xml`     | Sitemap with hreflang alternates.                         |
| `robots.txt`      | Crawl config.                                             |
| `_redirects`      | Cloudflare Pages redirect rules.                          |
| `_headers`        | Cloudflare Pages security + caching headers.              |

No build step. No dependencies. Edit, commit, deploy.

## Deploying to Cloudflare Pages

1. Sign in at https://dash.cloudflare.com → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Pick this repo and the `main` (or your chosen) branch.
3. Build settings:
   - **Framework preset:** None
   - **Build command:** *(leave blank)*
   - **Build output directory:** `/`
4. Save & deploy. The site is live in ~30 seconds at `*.pages.dev`.
5. Add the custom domain `atrabryggeri.no` under the project → **Custom domains**.

## Wiring up the newsletter signup

The form in `#signup` posts standard form-encoded fields:

```
email     — required
name      — optional
lang      — "nb" | "en"
hp_field  — honeypot, must stay empty
```

Edit the `action=""` attribute on `<form id="signup-form">` in
`index.html` to point at one of:

### Option A: Cloudflare Pages Function (recommended — keeps data on Cloudflare)

```
action="/api/subscribe"
```

Then create `functions/api/subscribe.js`:

```js
export async function onRequestPost({ request, env }) {
  const form = await request.formData();
  const email = form.get('email');
  const name  = form.get('name') || '';
  const lang  = form.get('lang') || 'nb';
  const hp    = form.get('hp_field');
  if (hp) return new Response('OK', { status: 204 });
  if (!email || !/^.+@.+\..+$/.test(email)) {
    return new Response('Invalid email', { status: 400 });
  }
  // Store in KV, D1, send to Buttondown, or forward to your inbox via MailChannels.
  // Minimal example: append to a KV namespace bound as SUBSCRIBERS.
  await env.SUBSCRIBERS.put(email, JSON.stringify({ name, lang, ts: Date.now() }));
  return Response.redirect(new URL('/?subscribed=1', request.url).toString(), 303);
}
```

### Option B: Formspree (zero-code)

```
action="https://formspree.io/f/XXXXXXXX"
```

### Option C: Buttondown (newsletter platform)

```
action="https://buttondown.email/api/emails/embed-subscribe/atra"
```

Whichever you choose, update the `connect-src` and `form-action`
directives in `_headers` if needed.

## Language toggle

- Norwegian Bokmål is the default.
- Users can switch via the `NO / EN` button in the header.
- Choice persists in `localStorage` under key `atra.lang`.
- A `?lang=en` URL parameter overrides the stored preference for inbound
  links.
- The `<html lang>` attribute, `<title>`, and `<meta description>`
  update on every switch — search engines crawl one DOM but
  `hreflang` alternates in `<head>` + `sitemap.xml` point at the
  `?lang=en` variant.

## Editing content

All translatable text uses paired `data-no` / `data-en` attributes:

```html
<h2 data-no="Historien" data-en="The story">Historien</h2>
```

The element's visible text content acts as the no-JS fallback (Norwegian).
To add a new translatable string, mirror the pattern.

For form `placeholder` attributes, use `data-no-ph` / `data-en-ph`.

## Accessibility checklist

- Semantic landmarks: `<header>` / `<main>` / `<footer>` / `<nav>` / `<section>` / `<aside>`
- Skip link to `#main`
- All interactive elements keyboard reachable with visible focus
- Color contrast meets WCAG AA against the cream and slate backgrounds
- `<html lang>` updates with language toggle for screen reader pronunciation
- Decorative SVGs are `aria-hidden="true"`; meaningful SVGs have `<title>` / `<desc>`

## Future expansion (not built yet)

The brief notes this becomes an e-commerce site later. To avoid
painting ourselves in:

- Section IDs (`#story`, `#brew`, `#visit`) can become real routes
  (`/historien`, `/olet`, `/besok`) — content already chunked.
- The design system is CSS custom properties in `:root`. Lift these
  into a token file when a build step arrives.
- The bilingual pattern (data attributes + small runtime) generalises
  to per-page i18n; nothing has to change about the structure of
  individual strings.
