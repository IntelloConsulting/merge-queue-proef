# merge-queue-proef

Proef met de merge queue van GitHub voor PortfolioChecklist. Alleen nepinhoud: geen echte code, geen geheimen, geen persoonsgegevens.

## Wat we testen

- Of de merge queue elke PR test op de exacte combinatie met main en de PR's ervoor in de wachtrij.
- Wat er gebeurt als een PR alleen groen is en in combinatie rood (de som in `getallen/`), bij een conflict (`gedeeld.txt`) en bij een push terwijl een PR in de wachtrij staat.
- Of de SHA op main na samenvoegen gelijk is aan de kop van de groene `merge_group`-run.
- Of de lichte route voor alleen documentatie werkt in de wachtrij.

## Opbouw

| Pad | Doel |
|---|---|
| `.github/workflows/tests.yml` | check `tests`: jobs `kies`, `traag` (150 s), `som` en het oordeel `tests` |
| `.github/workflows/beveiliging.yml` | check `beveiliging`: jobs `kies`, `traag` (60 s) en het oordeel `beveiliging` |
| `docs/` | alleen documentatie; een PR die alleen hier (of in een `.md`-bestand) wijzigt, krijgt de lichte route |
| `src/a.txt`, `src/b.txt`, `src/c.txt` | losse bestanden voor PR's zonder onderlinge samenhang |
| `gedeeld.txt` | vijf regels; twee PR's op dezelfde regel geven een conflict |
| `getallen/*.txt` | één geheel getal per bestand; `som` faalt als het totaal boven 10 komt |

De workflows volgen de vorm van PortfolioChecklist (triggers, concurrency, namen van de verplichte checks), met korte wachttijden in plaats van de echte tests. `kies` schrijft per run de gebeurtenis, de ref, de commit en bij `merge_group` de basis, de kop en de commits van de groep naar de jobsamenvatting.
