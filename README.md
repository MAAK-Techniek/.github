# .github

Deze repo bevat de openbare profielpagina van MAAK-Techniek en de standaardbestanden die voor al onze repo's gelden.

## Wat staat waar

| Bestand | Waarvoor |
|---|---|
| [`profile/README.md`](profile/README.md) | De openbare pagina op de startpagina van de organisatie |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | Standaardformulieren voor bugs en verbeteringen |
| [`pull_request_template.md`](pull_request_template.md) | Standaardtekst voor een pull request |
| [`SECURITY.md`](SECURITY.md) | Hoe je een beveiligingsprobleem meldt |
| [`.github/workflows/`](.github/workflows) | Automatische controle, alleen voor deze repo |
| `README.md` | Deze uitleg |

De interne overzichtspagina staat in `.github-private` en is alleen zichtbaar voor leden.

## Hoe de standaard werkt

De issue-templates gelden automatisch voor elke repo van MAAK-Techniek die geen eigen map `.github/ISSUE_TEMPLATE` met bestanden heeft. Heeft een repo die wel, dan gebruikt GitHub alleen de templates van die repo.

Ook `pull_request_template.md` en `SECURITY.md` gelden voor elke repo die geen eigen versie heeft.

## Iets aanpassen

1. Pas het bestand aan. Bij een template verandert het formulier voor alle repo's die de standaard gebruiken.
2. Controleer of er geen klantnamen of interne gegevens in staan.
3. Maak een pull request naar `main`.
4. Bekijk het resultaat op de [profielpagina](https://github.com/MAAK-Techniek) of bij een nieuw issue in een repo.

Gebruik je een nieuw label in een template, maak dat label dan ook aan in de repo's. GitHub doet dat niet automatisch.

## Let op

Deze repo is openbaar, ook de geschiedenis en de issues. Interne informatie hoort hier niet.
