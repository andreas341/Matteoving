# Mengdetrening 10. trinn

Nivådelt hoderegning i matematikk for 10. trinn. Siden har ti temaer og tre nivåer (Lett, Middels, Vanskelig). Det lages nye oppgaver hver gang, og eleven får en forklaring etter hvert svar.

Hele siden er én fil: `index.html`. Den trenger ingen installasjon og ingen server.

## Bruke den på egen PC

Dobbeltklikk på `index.html`, så åpnes den i nettleseren. Siden virker uten internett. Uten nett brukes nettleserens standardskrift i stedet for skrifttypene fra Google Fonts.

## Legge den ut med GitHub Pages

1. Lag et nytt offentlig repository på GitHub, for eksempel `mengdetrening`.
2. Last opp `index.html` (og gjerne denne `README.md`) via **Add file → Upload files**, og trykk **Commit changes**.
3. Gå til **Settings → Pages**. Under **Build and deployment** velger du **Deploy from a branch**, branch `main` og mappe `/ (root)`. Trykk **Save**.
4. Etter et minutt eller to ligger siden på `https://<brukernavn>.github.io/mengdetrening/`. Den lenken kan du gi til elevene.

## Lagring

Tellerne (riktige, besvart, på rad), fremgangstabellen, valgt nivå og tema og oppgaven eleven står på, lagres i nettleseren med `localStorage`. Alt er der fortsatt etter en oppdatering av siden eller etter at nettleseren har vært lukket.

- Lagringen gjelder én nettleser på én enhet. Bytter eleven PC eller nettleser, starter fremgangen på nytt.
- I privat vindu, eller hvis nettleserdata slettes, forsvinner fremgangen.
- Knappen **Nullstill fremgang** under «Fremgang» sletter tellerne og tabellen.
- Ingenting sendes til noen server. Læreren ser ikke elevenes resultater.
