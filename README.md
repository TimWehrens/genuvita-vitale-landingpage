# Genuvita Vitale – Landingpage

Statische Landingpage für das digitale 4-Wochen-Programm „Genuvita Vitale". Reines HTML/CSS/JS, keine Build-Tools, kein Framework – kann direkt als statische Seite gehostet werden (z. B. GitHub Pages, Netlify, Vercel).

## Struktur

```
landingpage/
├── index.html      Seiteninhalt und Struktur
├── css/
│   └── styles.css  Design-Tokens, Layout, Komponenten
├── js/
│   └── main.js     Scroll-Reveal-Animation (IntersectionObserver)
└── README.md
```

## Lokal ansehen

Kein Build-Schritt nötig. Einfach `index.html` im Browser öffnen, oder lokal servieren:

```bash
python3 -m http.server 8000
# dann http://localhost:8000 öffnen
```

## Vor dem Go-Live noch zu erledigen

Im Code mit `TODO:`-Kommentaren markiert:

- **Erscheinungsdatum** (`[DATUM]`) – erscheint 3× (Hero, Preis-Sektion, FAQ)
- **Stripe-Checkout-Link** – Preis-Sektion, aktuell `href="#"`

## Deployment über GitHub Pages

1. Repo auf GitHub erstellen und Inhalt dieses Ordners pushen.
2. In den Repo-Einstellungen unter „Pages" den Branch (z. B. `main`) als Quelle wählen.
3. Seite ist danach unter `https://<username>.github.io/<repo>/` erreichbar.
