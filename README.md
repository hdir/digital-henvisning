# Digital henvisning

Dette repoet samler arbeidsdokumentasjon for utredningen av digital henvisning
i helse- og omsorgssektoren, med utgangspunkt i Mitt sykehusvalg.

Dokumentasjonen brukes til å beskrive problem, mål, aktører, informasjonsflyt
og mulige tiltak. Den gir ikke føringer eller anbefalinger på vegne av
Helsedirektoratet.

Start med [kildeoversikten](docs/kilder.md) for å finne relevante oppdrag,
føringer og bakgrunnskilder. Kildeoversikten har lokale lenker som forutsetter
at `Digital-Forstelinje` er klonet ved siden av dette repoet.

## Bygg dokumentasjonen

Bygg lokalt fra roten av en Git-klon. MkDocs bruker Git-historikken til å vise
når dokumentasjonssidene sist ble endret.

```shell
python -m pip install -r requirements.txt
python -m mkdocs build
```

Bygget legges i `site/`. GitHub Actions-workflowen
[Digital henvisning – dokumentasjonsbygg](.github/workflows/BUILD-digital-henvisning-currentbuild.yml)
startes bare manuelt. Den bygger og legger nettstedet under `currentbuild/`
på `gh-pages`-grenen. For at nettstedet skal vises i GitHub Pages, må Pages
være satt opp til å publisere fra roten av `gh-pages`. En push med
`GITHUB_TOKEN` utløser ikke i seg selv et GitHub Pages-bygg.
