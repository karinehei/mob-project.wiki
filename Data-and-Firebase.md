# Data ja Firebase

## Firebase-konfiguraatio

Luo `.env` projektiin:

```bash
cp .env.example .env
```

Täytä vähintään:

- `FIREBASE_API_KEY`
- `FIREBASE_PROJECT_ID`

Muut kentät kannattaa täyttää `firebaseConfig`-objektin mukaan.

## Firestore-kokoelmat

Projektissa käytetään ainakin seuraavia kokoelmia:

- `sessions`
- `samples`
- `evaluations`
- `questionnaires`
- `responseSessions`
- `respondentProfiles`

Nimet on koottu tiedostoon `src/constants/firestore.ts`.

## Tallennuspolut

- `studyService` hakee aktiivisen kyselyn/session.
- `evaluationService` tallentaa näytearvioinnit kokoelmaan `evaluations`.
- `responseSessionService` koostaa vastaussession tason dataa.

## Seed-data kehitykseen

```bash
# Näytä muutokset ilman kirjoitusta
npm run seed -- --dry-run

# Kirjoita dev-data Firestoreen
npm run seed
```

Seed-skripti käyttää tiedostoa `scripts/seedFirestore.ts` ja kirjoittaa vakio-id:illä, jolloin ajot ovat idempotentteja.

## Turvallisuushuomiot

- Älä commitoi `.env`-tiedostoa.
- Älä käytä avoimia Firestore-rules-sääntöjä tuotannossa.
- Rajaa seedaus vain dev-projekteihin.

