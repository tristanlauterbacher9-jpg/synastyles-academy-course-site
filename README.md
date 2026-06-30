# SYNASTYLES Academy — animierte Kurs-Website mit Stripe

Lokaler Projektordner:
`C:\Users\Tristan\Desktop\2026-06-30_course-website-stripe`

## Inhalt

- `index.html` — komplette Premium-Landingpage
- `styles.css` — responsive Dark/Gold-Design, 3D-Cards, Scroll-Reveals, Motion
- `app.js` — Reveal-Animationen, 3D-Tilt, Canvas-Partikel, Mobile Navigation
- `assets/` — 4 echte FAL-generierte 3D-Motive
- `stripe-links.json` — die aktiven Stripe Payment Links, ohne Secrets
- `asset-manifest.json` — Asset-Quelle/Kosten

## Vorschau starten

```bash
cd /c/Users/Tristan/Desktop/2026-06-30_course-website-stripe
python -m http.server 5020
```

Dann öffnen:
`http://127.0.0.1:5020/`

## Stripe Links

- AI Business Starter Course — 49 EUR
- AI Automation Builder Course — 149 EUR
- AI Agent Business Intensive — 399 EUR

Alle Buttons zeigen direkt auf aktive Stripe Payment Links. Die Payment Links sind so konfiguriert, dass Käufer nach erfolgreicher Zahlung auf die Live-Erfolgsseite zurückgeführt werden:

`https://tristanlauterbacher9-jpg.github.io/synastyles-academy-course-site/success.html`

## Vor Live-Deployment noch ergänzen

- Impressum
- Datenschutz
- Widerruf/AGB für digitale Bildungsprodukte
- automatische Kursauslieferung nach Stripe-Zahlung (E-Mail, Memberbereich, Download oder Zapier/Make/Webhook)


## Live Preview

https://tristanlauterbacher9-jpg.github.io/synastyles-academy-course-site/

**Wichtig:** Impressum/Datenschutz/AGB sind aktuell Platzhalter und müssen vor Werbung mit echten Anbieterangaben finalisiert werden.
