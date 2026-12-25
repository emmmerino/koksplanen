# Köksplanen

Familjens gemensamma handlingslista, veckomeny och rättdatabas. En statisk webbapp (PWA) som hostas på GitHub Pages och synkar i realtid via Firebase Firestore. Vem som helst kan logga in med Google och får då ett eget hushåll med en egen lista. Den som vill dela listan bjuder in andra med deras e-postadress.

## Filer
- `index.html` – hela appen
- `config.js` – Firebase-konfigurationen för webbappen
- `seed.js` – starträtter som kan läggas in med en knapp under Rätter
- `firestore.rules` – vilka konton som får läsa och skriva
- `sw.js`, `manifest.webmanifest`, `icons/` – gör att appen kan läggas på hemskärmen och starta utan nät

## Hushåll
- Varje hushåll är dokumentet `households/{id}` med `members` (uid), `memberEmails` och `invites` (e-postadresser).
- All data (`items`, `dishes`, `meta`, `weeks`, `days`) ligger under hushållet, t.ex. `households/{id}/items`.
- Den som loggar in första gången går med i ett hushåll som har bjudit in hens adress, annars skapas ett nytt hushåll med starträtterna.
- Under Rätter finns rutan **Dela listan** där man bjuder in och tar bort inbjudningar.
- Familjen som använde appen innan den öppnades (adresserna i `familj()` i `firestore.rules`) har hushållet `familj`. Den gamla listan i rotsamlingarna kopieras dit första gången någon av dem loggar in och ligger sedan kvar som skrivskyddad säkerhetskopia.

## Uppsättning
1. Skapa ett Firebase-projekt. Slå på Firestore och Authentication med Google som inloggning.
2. Lägg till en webbapp i projektet och klistra in konfigurationen i `config.js`.
3. Ange familjens e-postadresser i `familj()` i `firestore.rules` och klistra in reglerna under Firestore → Regler.
4. Lägg till `<användarnamn>.github.io` under Authentication → Settings → Authorized domains.
5. Slå på GitHub Pages för repot (Settings → Pages → Deploy from branch → main / root).

## Lägga på hemskärmen
- iPhone: öppna sidan i Safari → Dela → Lägg till på hemskärmen.
- Android: öppna sidan i Chrome → ⋮ → Installera appen / Lägg till på startskärmen.

## Widget på hemskärmen (Android)
- Visar kvällens middag och resten av veckan. Appen ligger i [emmmerino/widgets](https://github.com/emmmerino/widgets) (`app/src/koksplanen/`).
- Under Rätter finns rutan **Veckomenyn på hemskärmen** (bara på Android): hämta widgeten, installera den och tryck **Koppla widgeten**.
- Widgeten får samma inloggning som webbappen och läser `days` och `dishes` i hushållet. Den ändrar ingenting.
- `?v=plan` öppnar appen direkt på veckomenyn, och `?v=plan&day=2026-12-29` öppnar rättvalet för den dagen. Det använder widgeten när man trycker på en dag.

Appen: https://emmmerino.github.io/koksplanen/
