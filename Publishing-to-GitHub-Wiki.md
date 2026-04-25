# Julkaisu GitHub Wikiin

Tässä kansiossa oleva sisältö on tarkoitettu GitHub Wikissä julkaistavaksi.

## Vaihtoehto 1: käsin (suositus)

```bash
# Repojuuresta
git clone https://github.com/karinehei/mob-project.wiki.git .wiki-temp
cp docs/wiki/*.md .wiki-temp/
cd .wiki-temp
git add .
git commit -m "docs(wiki): initialize project wiki pages"
git push
```

## Vaihtoehto 2: GitHub UI

1. Avaa projektin **Wiki** GitHubissa.
2. Luo sivut samoilla nimillä kuin `docs/wiki`-kansiossa:
   - `Home`
   - `Architecture`
   - `Setup-and-Development`
   - `Data-and-Firebase`
   - `Testing-and-CI`
3. Kopioi vastaava markdown-sisältö kullekin sivulle.
4. Lisää `_Sidebar` sivuston sivupalkkia varten.

## Vinkit

- GitHub Wiki näyttää automaattisesti sivun `Home` aloitussivuna.
- Linkit toimivat helpoiten, kun sivun nimi vastaa markdown-tiedoston nimeä.
- Pidä `docs/wiki` "single source of truth" -lähteenä, jotta muutokset voi julkaista toistettavasti.

