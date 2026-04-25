# Testaus ja CI

## Testaus paikallisesti

Suositeltu tarkistus ennen PR:ää:

```bash
npm run lint
npm run typecheck
npm run test
```

Palvelukerroksen testit sijaitsevat pääosin kansiossa `src/services/__tests__`.

## CI-putki

Workflow: `.github/workflows/ci.yml`

CI ajetaan:

- kaikissa pull requesteissa
- `main`-haaran pusheissa

CI-vaiheet:

1. `npm ci`
2. `npm run lint`
3. `npm run typecheck`
4. `npm run test`
5. Android debug build (`bash scripts/ci-assemble-debug.sh`)

## Miksi tämä on tärkeää

- lint + typecheck vähentävät regressioita jo ennen ajoa
- testit varmistavat palvelulogiikan
- Android-build varmistaa natiivin käännöskelpoisuuden

