# Gietbeurt & Mestbak — installeren als app (PWA)

Deze map is een installeerbare app (PWA) die werkt op **Android én iPhone** en na het eerste bezoek **offline** werkt.

## Bestanden
- `index.html` — de app
- `manifest.webmanifest` — app-naam, icoon, kleuren
- `sw.js` — service worker (offline caching)
- `icons/` — app-iconen

## Stap 1 — online zetten (eenmalig)
Een PWA moet via **https** worden geopend om installeerbaar te zijn (niet via een bestand op de telefoon). Kies één gratis manier:

**A. GitHub Pages (aanrader, gratis)**
1. Maak een gratis account op github.com.
2. Maak een nieuwe repository, bijv. `gietbeurt`.
3. Upload alle bestanden uit deze map (inclusief de map `icons`).
4. Ga naar Settings → Pages → Source: `main` / root → Save.
5. Na ~1 minuut krijg je een adres zoals `https://jouwnaam.github.io/gietbeurt/`.

**B. Netlify Drop (nog sneller, gratis)**
1. Ga naar app.netlify.com/drop.
2. Sleep deze hele map (`gietbeurt-app`) in het venster.
3. Je krijgt direct een `https://...netlify.app`-adres.

## Stap 2 — installeren op de telefoon
Open het https-adres in de browser van de telefoon.

**Android (Chrome):** menu ⋮ → **App installeren** (of "Toevoegen aan startscherm"). De app komt als icoon tussen je apps.

**iPhone (Safari):** deelknop ⬆ → **Zet op beginscherm**. Belangrijk: op iPhone moet dit via **Safari**, niet via Chrome.

Na installatie opent de app schermvullend met eigen icoon en werkt hij offline.

## Let op — gegevensopslag
Schema's, eigen meststoffen en registraties worden **lokaal in de app** bewaard (op die telefoon). Gebruik de **Back-up (JSON)**-knoppen in de app om regelmatig een reservekopie te maken; daarmee zet je alles over naar een andere telefoon of computer via **Importeren**. Lettertypes worden bij het eerste (online) bezoek gedownload en daarna offline gebruikt.
