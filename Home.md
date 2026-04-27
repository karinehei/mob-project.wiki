# mob-project Wiki

Tervetuloa projektin wikiin. Tämä dokumentaatio kokoaa yhteen arkkitehtuurin, kehityksen peruskäytännöt, datamallin sekä laadunvarmistuksen.

## Sisällysluettelo

- [Arkkitehtuuri](Architecture)
- [UI-design: Arviointiflow (MVP) + Väritys/typografia/spacing](UI-design-Arviointiflow-MVP)
- [Käännökset (i18n)](Kaannokset-i18n)
- [Vaatimuskartta (Task -> toteutus)](Vaatimuskartta-Task)
- [Release checklist](Release-Checklist)
- [Tuotantovalmius](Production-Readiness)
- [Kehitysympäristö ja ajaminen](Setup-and-Development)
- [Data ja Firebase](Data-and-Firebase)
- [Testaus ja CI](Testing-and-CI)
- [Julkaisu GitHub Wikiin](Publishing-to-GitHub-Wiki)

## Projektin tarkoitus

`mob-project` on React Native -pohjainen Android-prototyyppi aistinvaraisen arvioinnin tiedonkeruuseen. Sovellus sisältää:

- tutkimussession ja kyselyjen hallinnan
- näytteiden arvioinnin mobiilikäytössä
- tulosten tallennuksen Cloud Firestoreen
- testit ja CI-putken laadun varmistamiseksi

## Nopea aloitus

```bash
npm install
npm start
npm run android
```

Lisätiedot löytyvät sivulta [Kehitysympäristö ja ajaminen](Setup-and-Development).

