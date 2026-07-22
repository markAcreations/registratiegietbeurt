# Centrale opslag instellen (Google Sheets)

Hiermee komen registraties van álle telefoons in één Google-spreadsheet terecht, zodat je ze overal kunt bekijken. Je hebt hier geen server voor nodig — Google doet het gratis. Eenmalig instellen duurt ~10 minuten.

## Wat je gaat doen
1. Een lege Google Sheet maken.
2. Daar een klein scriptje in plakken (`Code.gs`).
3. Het script publiceren als "web-app" → je krijgt een internetadres.
4. Dat adres in de app plakken en op Synchroniseren klikken.

---

## Stap 1 — Google Sheet maken
1. Ga naar https://sheets.google.com en maak een **lege spreadsheet**.
2. Geef hem een naam, bijv. *Gietbeurt registraties*.

## Stap 2 — Script toevoegen
1. In die spreadsheet: menu **Extensies → Apps Script**.
2. Er opent een code-venster met `function myFunction() {}`. Verwijder alles.
3. Open het bestand **`Code.gs`** (in de map `google-apps-script`), kopieer de volledige inhoud en plak die in het venster.
4. Klik op het **opslaan-icoon** (of Ctrl+S).

## Stap 3 — Publiceren als web-app
1. Rechtsboven: knop **Implementeren → Nieuwe implementatie**.
2. Klik op het tandwiel bij "Selecteer type" → kies **Web-app**.
3. Vul in:
   - **Uitvoeren als:** Ikzelf (jouw account)
   - **Wie heeft toegang:** **Iedereen**
4. Klik **Implementeren**. De eerste keer vraagt Google toestemming → sta toe (kies je account, klik "Geavanceerd" → "Ga naar … (onveilig)" → toestaan; dit is normaal voor eigen scripts).
5. Je krijgt een **web-app-URL** te zien die eindigt op `/exec`. **Kopieer die URL.**

## Stap 4 — In de app zetten
1. Open de app → tabblad **📋 Registratie**.
2. In het blok **☁ Centrale opslag**: plak de URL in **Web-app URL**.
3. Laat **Sleutel** leeg (tenzij je er een instelt, zie hieronder).
4. Klik **Instellingen opslaan**, daarna **🔄 Synchroniseren**.
5. Bij "✓ Gesynchroniseerd" werkt het. Doe hetzelfde op de andere telefoons met **dezelfde URL**.

---

## Gebruik
- **Auto-upload aan** (standaard): elke nieuwe registratie gaat meteen naar de spreadsheet zodra er internet is.
- **🔄 Synchroniseren**: uploadt jouw nieuwe registraties én haalt die van andere toestellen op.
- **⭳ Alleen ophalen**: haalt de centrale registraties op en voegt ze bij je lokale lijst.
- Zonder internet blijft alles gewoon lokaal bewaard; synchroniseer later.

Je ziet alle data ook rechtstreeks in de Google Sheet (tabblad *Registraties*), waar je er in Sheets mee kunt filteren en rekenen.

## Optioneel — een sleutel instellen (extra beveiliging)
Omdat de web-app op "Iedereen" staat, kan in principe iedereen met de URL schrijven. Voor een klein bedrijf is dat meestal geen probleem, maar wil je het afschermen:
1. In `Code.gs`, bovenaan: zet bij `var SECRET = '';` een geheim woord tussen de quotes, bijv. `var SECRET = 'kas2026';`
2. Opslaan → **Implementeren → Implementatie beheren → potlood → Nieuwe versie → Implementeren**.
3. Vul in de app hetzelfde woord in bij **Sleutel** en sla op.

## Belangrijk bij updates van het script
Pas je `Code.gs` later aan, publiceer dan een **nieuwe versie** via *Implementatie beheren* (niet "Nieuwe implementatie", anders verandert de URL). De URL in de app blijft dan hetzelfde.

## Let op
- **Verwijderen** in de app werkt lokaal. Staat een registratie ook centraal, dan komt hij bij de volgende "ophalen" weer terug. Wil je iets echt centraal weg hebben, verwijder de regel dan in de Google Sheet zelf.
- Registraties worden ontdubbeld op hun unieke id, dus dubbel synchroniseren levert geen dubbele regels op.
