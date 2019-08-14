# Legge til en ny datatype/datakilde

For å legge til en ny datatype i plattformen må du gjøre 3 ting:
1. [Send inn json-data](#Send-inn-json-data)
2. [Definer strukturen i structured_mysql](#Definer-strukturen-i-structured_mysql)
3. [Lag datasettet i QuickSight](#Lag-datasettet-i-QuickSight)

Se nederst for eksempler.

## Send inn json-data
Det finnes to måter å sende inn data. Om du jobber med et nytt system
eller et system du har kontroll over så er den letteste måten å sende
data i form av json rett til ingest-apiet [Alternativ 1: Send data rett inn i ingest](#alternativ-1:-send-data-rett-i-ingest).
Den andre måten er å regelmessig polle data og sjekke om det har kommet noe nytt.
Vi prøver så langt som mulig å unngå å gjøre dette [Alternativ 2: Regelmessig hent ut data](#alternativ-2:-regelmessig-hent-ut-data).

### Alternativ 1: Send data rett inn i ingest

Man sender data til ingest-APIet ved å `HTTP POST`e til ingest-urlen med datapunktet i HTTP bodyen og
en api-nøkkel i en header.

#### URL og nøkler

For å få tak i ingest-URLen og en api-nøkkel kan du kjøre
```bash
cd services/ingest/
serverless info --stage dev
```
Du vil da få printet en URL på formen
`https://xxxxxxxxxx.execute-api.xxxxx.amazonaws.com/dev/dataplattform_ingest/{type}`, og noen API keys.
Bytt ut `{type}` med datatypen du vil opprette. Ta vare på URLen og `Dataplattform-dev-ingest-key`.
Bytt ut `--stage dev` med `--stage prod` i kommandoen over når du er klar til å sende data til prod.
Merk at URLen vil endre seg mer enn bare `/dev/` -> `/prod/`.

#### POSTe til APIet

I applikasjonen din kan du nå sende POST requests med følgende innstillinger:
* `HTTP Method`: POST
* Header `x-api-key`: `Dataplattform-dev-ingest-key`
* `POST Body`: Gyldig json-object

Hvis alt gikk bra får du en respons med HTTP statuskode 200, og følgende svar:
```json
{
    "timestamp": 1563183570,
    "id": "AAWFCF0oic9cm0tH8Z+E8w=="
}
```
`timestamp` er tidspunktet datapunktet ble satt inn, `id` er den unike id'en datapunktet har fått i
dataplattformen. Datapunktet ligger nå i DynamoDB.

### Alternativ 2: Regelmessig hent ut data
Se `services/poller/`. (TODO)



## Definer strukturen i structured_mysql

Se `services/structured_mysql/batch_job_aurora/README.md` og
`services/structured_mysql/batch_job_aurora/data_types/` for eksempler.
TODO (flytt hit, nevn DEFAULT_TYPES)

## Lag datasettet i QuickSight

For å gjøre dataen tilgjengelig for analyse i QuickSight må det opprettes et datasett. Gå til
`https://eu-west-1.quicksight.aws.amazon.com/` og trykk `Manage data` -> `New data set` -> `Dataplattform-prod`.
Velg tabellen som heter det samme som typen du definerte i `structured_mysql`. Trykk `Select`, og så velg
import to SPICE. Trykk så `Edit/preview data`, IKKE `Visualize`. I editoren som kommer opp må du gjøre et par ting:

* Trykk `Change data type` på `timestamp`-feltet. Velg Date.
* Gi feltene nye, menneskevennlige navn
* Vurder om du skal skjule noen felter
* Legg til eventuelle calculated fields

Gi datasettet et passende og lesbart navn øverst på siden og trykk save.
Så må du sette opp et refresh schedule for SPICE. Trykk på datasettet du lagde og velg `Schedule refresh`.
Sett opp et passende intervall, `hourly` eller `daily`.
Til slutt må du dele datasettet med alle som skal ha tilgang. Hvis du ikke vet hvem dette er kan du spørre
i `#dataplattform` på Slack. En fin referanse er listen med folk som har tilgang til `Dataplattform-prod`-dashboardet, men vær litt mer konservativ hvis det er noe sensitiv informasjon.

Hvis du skal lage et datasett ved å kombinere to tabeller kan du bruke QuickSight sin visuelle JOIN editor, eller skrive ditt eget query. Hvis du skal JOINe på noe annet enn likhet må du skrive ditt eget query. Eksempel:
```sql
SELECT
  SlackType.channel_name AS channel_name,
  SlackType.event_type AS event_type,
  SlackType.slack_timestamp AS slack_timestamp,
  SlackType.team_id AS team_id,
  YrType.location AS location,
  YrType.location_name AS location_name,
  YrType.precipitation AS precipitation,
  YrType.wind_speed AS wind_speed,
  YrType.temperature AS temperature,
  YrType.air_pressure AS air_pressure
FROM
  SlackType 
  LEFT JOIN YrType ON
    ((SlackType.timestamp > YrType.time_from) AND (SlackType.timestamp < YrType.time_to))
WHERE
  SlackType.channel_name IS NOT NULL;
```

## Eksempler

Hvis datapunktet er av typen `ExampleType`, og ser ut som
```json
{
    "button": 1,
    "streng_variabel": "hei",
    "nested": {
        "nummer_en": 5.07,
        "nummer_to": 1
    }
}
```
så ser dokumentet slik ut i DynamoDB og `get_docs`:
```json
{
    "type": "ExampleType",
    "id": "AAWFCF0oic9cm0tH8Z+E8w==",
    "timestamp": 1563183570,
    "data": {
        "button": 1,
        "streng_variabel": "hei",
        "nested": {
            "nummer_en": 5.07,
            "nummer_to": 1
        }
    }
}
```
Datatype-definisjonen i `structured_mysql` burde se ut noe som
```python
from data_types.AbstractType import AbstractType


class ExampleType(AbstractType):
    attributes_keep = {
        ("button", int): ["data", "button"],
        ("streng_variabel", str): ["data", "streng_variabel"],
        ("nummer_en", float): ["data", "nested", "nummer_en"],
        ("nummer_to", int): ["data", "nested", "nummer_to"]
    }
```
og lagres som `data_types/ExampleType.py`.
