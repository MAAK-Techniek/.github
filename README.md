# .github

Standaardbestanden voor alle repositories van MAAK Techniek & Proces.

| Bestand | Waarvoor |
|---|---|
| [`profile/README.md`](profile/README.md) | De openbare profielpagina van de organisatie op GitHub |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | Formulieren voor het melden van een bug of het voorstellen van een verbetering |
| [`pull_request_template.md`](pull_request_template.md) | Het standaardsjabloon voor elke pull request |
| [`SECURITY.md`](SECURITY.md) | Hoe je een beveiligingsprobleem meldt |
| [`.github/workflows/check-direct-push.yml`](.github/workflows/check-direct-push.yml) | Maakt een issue aan als er direct naar `main` wordt gepusht zonder pull request |

Repositories zonder eigen issue-templates, PR-sjabloon of `SECURITY.md` gebruiken automatisch de versies uit deze repo. De workflow geldt alleen voor deze repo zelf. Wil je hem ook in een andere repo, kopieer hem dan daarheen.

Het overzicht van onze applicaties voor medewerkers staat in [`.github-private`](https://github.com/MAAK-Techniek/.github-private).
