# Gouda H1 — Wedstrijdwidget

Een lichte, standalone widget die het wedstrijdprogramma van **GMHC Gouda H1** toont. Gebouwd met HTML, CSS en JavaScript — geen externe afhankelijkheden.

---

## Live demo

Na het volgen van de stappen hieronder is de widget live op:

```
https://<jouw-gebruikersnaam>.github.io/<repository-naam>/
```

---

## Bestanden

```
├── index.html   ← de volledige widget
└── README.md    ← deze uitleg
```

---

## Deployen via GitHub Pages

### Stap 1 — Maak een repository aan

1. Ga naar [github.com](https://github.com) en log in
2. Klik op **New repository**
3. Geef het een naam, bijv. `gmhc-widget`
4. Kies **Public** (vereist voor gratis GitHub Pages)
5. Klik op **Create repository**

### Stap 2 — Upload de bestanden

**Via de browser (eenvoudigst):**

1. Klik in je nieuwe repository op **Add file → Upload files**
2. Sleep `index.html` en `README.md` naar het uploadvenster
3. Klik op **Commit changes**

**Via de terminal (voor gevorderde gebruikers):**

```bash
git clone https://github.com/<jouw-gebruikersnaam>/<repository-naam>.git
cd <repository-naam>
cp /pad/naar/index.html .
cp /pad/naar/README.md .
git add .
git commit -m "Voeg wedstrijdwidget toe"
git push
```

### Stap 3 — Activeer GitHub Pages

1. Ga in je repository naar **Settings → Pages**
2. Kies bij **Source** de optie **Deploy from a branch**
3. Selecteer branch **main** en map **/ (root)**
4. Klik op **Save**

Na ca. 1 minuut is de widget live op:

```
https://<jouw-gebruikersnaam>.github.io/<repository-naam>/
```

---

## Widget insluiten op gmhc.nl (via iframe)

Zodra de widget live staat op GitHub Pages, kun je hem insluiten op de GMHC-website via een `<iframe>`. Plak dit in het HTML/code-blok in de LISA-editor:

```html
<iframe
  src="https://<jouw-gebruikersnaam>.github.io/<repository-naam>/"
  width="100%"
  height="700"
  frameborder="0"
  style="border: none; border-radius: 12px;">
</iframe>
```

---

## Wedstrijden bijwerken

Open `index.html` en pas het `wedstrijden`-array aan in het `<script>`-blok:

```js
const wedstrijden = [
  { datum: "29 maart",  tegenstander: "Bleiswijk H1",   tijd: "14:45", thuis: true  },
  { datum: "11 april",  tegenstander: "Waddinxveen H1", tijd: "14:45", thuis: false },
  // voeg hier nieuwe wedstrijden toe of pas bestaande aan
];
```

Sla op, commit en push — de wijziging is binnen een minuut live.

---

## Technische details

- Geen frameworks of externe bibliotheken
- Werkt in alle moderne browsers
- Responsief (past zich aan aan de breedte van het scherm)
- Filterfunctie: alle wedstrijden / thuis / uit
- Eerstvolgende wedstrijd wordt groen gemarkeerd
