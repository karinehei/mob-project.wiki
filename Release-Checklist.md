# Release Checklist

Tama sivu toimii viimeisen julkaisun tarkistuslistana.

## Julkaisu 0.1.0 (MVP)

### 1) Versionumero

- [x] `package.json` paivitetty -> `0.1.0`
- [x] `package-lock.json` paivitetty -> `0.1.0`

### 2) Release notes / changelog

- [x] `CHANGELOG.md` lisatty
- [x] Julkaisun paasisalto koottu kohdassa `0.1.0`

### 3) Testit

- [x] CI:ssa testit ajettu osana workflowta (`npm run test`)
- [ ] Paikallinen testiajo vahvistettu juuri ennen tagia (ymparistosta riippuva)

### 4) Buildit

- [x] CI:ssa Android debug build (`android:ci` / `assembleDebug`)
- [ ] Paikallinen release-build vahvistettu (ei pakollinen MVP:ssa)

### 5) Dokumentaatio

- [x] Wiki paivitetty (arkkitehtuuri, data, UI, i18n, vaatimuskartta)
- [x] Kaanokset/i18n dokumentoitu (`Kaannokset-i18n`)
- [x] Vaatimukset mapitettu toteutukseen (`Vaatimuskartta-Task`)
- [x] Julkaisutarkistus dokumentoitu (tama sivu)

### 6) Lisenssi ja avoimen lahdekoodin vaatimus

- [x] Projektin lisenssi: Apache-2.0 (`LICENSE`)
- [x] Riippuvuudet avoimen lahdekoodin ekosysteemista (`package.json`, `licenses.json`)

## Release notes (0.1.0) - tiivistelma

- Dynaaminen kyselymalli online-lahteesta (Firestore), UI mukautuu kysymystyyppeihin.
- Naytteiden satunnaistus per vastaussessio, blind-koodit, arviointi + taustatiedot.
- Tulosten tallennus verkkoon ja vienti standardiformaatteihin (CSV/XLS-yhteensopiva).
- FI oletuskieli + EN fallback, kayttoliittyman kielenvaihto.
- Admin-rajapinta kyselyjen luontiin/tuontiin ilman suoraa tietokantamuokkausta.

## Ennen seuraavaa releasea

- Vahvista paikallinen release-build (tarvittaessa laitekohtainen smoke test).
- Luo GitHub release/tag vastaamaan `CHANGELOG.md` versiota.
- Merkitse tahan checklistiin paivamaara ja vastuuhenkilo.

