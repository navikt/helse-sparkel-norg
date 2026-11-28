# sparkel-norg [![Bygg og deploy main](https://github.com/navikt/helse-sparkel-norg/actions/workflows/main.yml/badge.svg)](https://github.com/navikt/helse-sparkel-norg/actions/workflows/main.yml)

Finner hvilket Nav-kontor som er behandlende enhet for en person.

## Hva appen gjør

Appen slår opp den geografiske tilknytningen og adressebeskyttelsen til personen, og spør Norg hvilket Nav-kontor som hører til. Den bruker den mest nøyaktige tilknytningen som finnes: bydel, kommune eller land. Spesialist bruker svaret til å vite hvilken enhet saken hører til.

Hvis Norg ikke finner et kontor, svarer appen på behovet med Nav-kontoret for oppfølging utland. REST-API-et svarer da med 404.

## Integrasjoner

- **Mottar** behovet `HentEnhet` fra Spesialist på rapiden.
- **Svarer** Spesialist på REST-kall mot `/api/behandlende-enhet`.
- **Henter** geografisk tilknytning og adressebeskyttelse fra Speed, og Nav-kontoret fra Norg2.
- **Svarer** med løsningen på rapiden.

## Historikk

Denne appen var tidligere en del av monorepoet [sparkel](https://github.com/navikt/helse-sparkelapper). Repoet er en
kopi av sparkelapper-repoet, så det er historikk (inkludert for de andre modulene i sparkelapper) tilbake til da koden
ble kopiert inn i sparkelapper. Den ble kopiert fra repoet som nå
heter https://github.com/navikt/helse-sparkel-norg-old.

## Henvendelser

Spørsmål om koden kan stilles som issues her på GitHub.

### For NAV-ansatte

Interne henvendelser kan sendes i Slack-kanalen [#sykepenger-værsågod](https://nav-it.slack.com/archives/C019637N90X)
