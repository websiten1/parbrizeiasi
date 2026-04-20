# CarGlass Iași — Website

Site static, modern și rapid pentru **CarGlass Iași** — montaj parbrize, lunete și geamuri laterale în Valea Lupului, Iași.

## Stack

- HTML5 semantic
- CSS3 modern (custom properties, grid, backdrop-filter, animații)
- Vanilla JavaScript (fără dependențe)
- Google Fonts: `Inter`, `Space Grotesk`, `Bebas Neue`

Zero build step, zero dependențe npm. Se poate deschide direct în browser sau deploy-a pe orice host static.

## Structură

```
carglass-iasi/
├── index.html       # pagina principală
├── styles.css       # tema dark premium + responsive
├── script.js        # scroll header, mobile nav, reveal on scroll
├── assets/          # imagini (gol deocamdată — vezi secțiunea de mai jos)
└── README.md
```

## Rulare locală

```bash
cd carglass-iasi
python3 -m http.server 8000
# deschide http://localhost:8000
```

Sau direct cu `open index.html` pe macOS.

## Secțiuni

1. **Hero** — titlu impact, CTA WhatsApp + telefon, card vizual cu "mașină în lucru"
2. **Servicii** — 6 carduri (Parbrize, Lunete, Geamuri laterale, ADAS, Ciupituri, CASCO)
3. **De ce noi** — 4 puncte diferențiatoare + stats
4. **Cum lucrăm** — proces în 4 pași
5. **Mărci** — listă mărci acceptate
6. **Galerie** — spațiu pentru poze (acum e cu placeholdere; vezi mai jos)
7. **Recenzii** — 3 testimoniale
8. **Contact** — telefon, WhatsApp, email, adresă, program
9. **Footer** — legături + copyright

## Date de contact integrate

- Telefon / WhatsApp: **0743 885 807** (+40 743 885 807)
- Email: **carglass.iasi@yahoo.com**
- Adresă: **Aleea Irisului, nr. 4, Valea Lupului, Iași, 707410**
- Website: **parbrizeiasi.ro**

Toate linkurile sunt funcționale: `tel:`, `mailto:`, `https://wa.me/...`, Google Maps.

## Următorii pași (recomandări)

### 1. Adaugă poze reale în `assets/`

Ideal: 5-7 poze reprezentative cu mașini pe care le-ați montat (Discovery, G63, BMW, Audi etc.). Înlocuiește placeholderele din galerie din `index.html`, secțiunea `.gallery`. Exemplu:

```html
<figure class="gallery__item gallery__item--tall">
  <div class="gallery__img">
    <img src="assets/g63-amg.jpg" alt="Mercedes-AMG G63 — parbriz nou" />
  </div>
  <figcaption>Mercedes-AMG G63 · Parbriz OEM + calibrare</figcaption>
</figure>
```

### 2. Logo original

Dacă ai logo-ul în format `.svg` / `.png`, pune-l în `assets/logo.svg` și înlocuiește SVG-ul din header și footer.

### 3. Recenzii reale din Facebook

Înlocuiește testimonialele din secțiunea `.reviews` cu 3 recenzii reale de pe pagina de Facebook (cu nume și text real).

### 4. Formular pe site (opțional)

Pentru contact direct pe site fără a trece prin WhatsApp, se poate adăuga un formular + un endpoint (Formspree, Resend, sau un mini serverless).

### 5. SEO & analytics

- Adaugă `robots.txt` și `sitemap.xml`
- Meta OG image (`og:image`) cu o poză reprezentativă
- Google Analytics / Plausible
- Google Business Profile link

### 6. Deploy

- **Netlify / Vercel**: drag & drop folder-ul → gata
- **Cloudflare Pages**: conectezi repo-ul → deploy automat
- **cPanel / shared hosting**: upload via FTP în root

## Design tokens

Culorile principale sunt declarate în `:root` în `styles.css`:

- `--red: #ff2b2b` — accent principal (CTA, highlights)
- `--bg: #0a0a0b` — fundal dark
- `--tape: #b4ff39` — verde neon pentru banda de mascare (detaliu vizual din hero)

Pentru rebrand rapid, schimbă doar aceste variabile.

## Accesibilitate

- Contrast text verificat pe dark
- Navigare cu tastatură funcțională
- `aria-label`-uri pe iconuri și butoane
- Respectă `prefers-reduced-motion` pentru animații (se poate extinde)
- Semantic HTML5 (`header`, `nav`, `section`, `article`, `figure`, `footer`)
