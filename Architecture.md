# Arkkitehtuuri

## Kerrosmalli

- **Presentation / UI:** `src/screens` ja `src/components` vastaavat näkymistä ja käyttäjäinteraktioista.
- **Navigation:** `src/navigation/RootNavigator` toimii navigoinnin ylätasona ja delegoi ruutupinon `AppNavigator`-tasolle.
- **Application / Service layer:** `evaluationService` ja `studyService` hoitavat validoinnin, virheenkäsittelyn sekä Firestore-operaatioiden orkestroinnin.
- **Infrastructure:** `src/firebase/firebaseApp.ts` ja `src/firebase/firestore.ts` kapseloivat Firebase SDK:n alustuksen ja tietokantayhteyden.
- **Data store:** Cloud Firestore (keskeiset kokoelmat: `sessions`, `samples`, `evaluations`; lisäksi mm. `questionnaires`, `responseSessions`).
- **DevOps & quality:** `scripts/seedFirestore.ts` alustaa dev-datan, palvelukerroksen testit validoivat toiminnallisuutta, ja CI automatisoi laadunvarmistuksen.

## Arkkitehtuurikaavio

```mermaid
flowchart TD
    User[Käyttäjä] --> Screens[Screens\nsrc/screens]
    Context[Context & Hooks\nsrc/context + src/hooks] --> Screens
    Theme[Theme\nsrc/theme] --> Components[UI-komponentit\nsrc/components]
    Components --> Screens

    Screens --> Nav[Navigation\nsrc/navigation/RootNavigator]
    Nav --> AppNav[AppNavigator\nsrc/navigation/AppNavigator]

    Screens --> Services[Application / Service layer\nsrc/services\nstudyService + evaluationService]
    Domain[Domain & Config\nsrc/types + src/constants] --> Services

    Services --> Infra[Infrastructure\nsrc/firebase/firebaseApp.ts + src/firebase/firestore.ts]
    Infra --> Firestore[(Cloud Firestore\nsessions + samples + evaluations)]

    Seed[Seed script\nscripts/seedFirestore.ts] --> Firestore
    CI[CI\n.github/workflows/ci.yml] --> Tests[Testit\nsrc/services/__tests__]
    Tests --> Services
```

## Vastuurajat

- UI-kerros ei kirjoita suoraan Firestoreen, vaan käyttää palvelukerrosta.
- Firebase-init pidetään keskitettynä infrastruktuurikerroksessa.
- Kokoelmien nimet määritellään `src/constants/firestore.ts`-tiedostossa.

