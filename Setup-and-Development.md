# Kehitysympäristö ja ajaminen

## Edellytykset

- Node.js (projekti vaatii vähintään version 20)
- Android Studio + Android SDK
- Emulaattori tai USB-debugattu Android-laite

## Asennus

```bash
git clone <repo-url>
cd mob-project
npm install
```

## Sovelluksen käynnistys

Käytä kahta terminaalia:

```bash
# 1) Metro
npm start
```

```bash
# 2) Android debug
npm run android
```

## Tärkeimmät skriptit

- `npm run android` — ajaa Android-debugin
- `npm run android:wsl` — WSL-ympäristöön
- `npm run android:ci` — paikallinen CI-tyylinen Android build
- `npm run lint` — koodityylin tarkistus
- `npm run typecheck` — TypeScript-tyyppitarkistus
- `npm run test` — testit
- `npm run seed` — dev-datan seedaus Firestoreen

## Tyypillinen kehityssykli

1. Käynnistä Metro (`npm start`).
2. Aja sovellus Androidille (`npm run android`).
3. Tee muutos.
4. Aja `npm run lint && npm run typecheck && npm run test`.
5. Tee PR, jolloin CI varmistaa saman automaattisesti.

