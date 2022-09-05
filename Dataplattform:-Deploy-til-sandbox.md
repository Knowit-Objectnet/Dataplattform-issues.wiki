Denne guiden viser deg hvordan du kan deploye _alle_ tjenestene som Dataplattform bruker i din egen sandbox. Versjonen av Dataplattform du setter opp vil speile dev-miljøet.  Merk at om du følger denne guiden vil du ikke få en _fullverdig_ versjon av Dataplattform kjørende i sandboxen din -- det vil blant annet mangle autentisering- og autoriseringsflyt som du finner på for eksempel new-dev.dataplattform.knowit.no -- men til de fleste utviklingsformål vil den nesten-fullverdige versjonen du setter opp her fungere helt fint. 

Men det første du bør gjør er å sette opp en billing alert på miljøet, det kan være greit å sette opp en grense på f.eks 10-20 $ så kan du få en melding fort dersom du skulle ha satt opp noen ressurser som bruker mye penger.
https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/monitor_estimated_charges_with_cloudwatch.html
Følger du denne guiden vil det være mulig å sette opp en SNS-topic som sender deg en epost om de estimerte kostnadene skulle bli høyere en terskelen,


# Forutsetninger
Forutsetningene for å følge denne guiden er at du har fått tilgang til din egen AWS-sandbox og dev-miljøet vårt(Begge deler kan du be om ved å posten en melding #drift på slack.), samt at du har satt opp utviklingsverktøyene som beskrevet i [quick starten](https://github.com/knowit/Dataplattform-issues/wiki/Quick-start). I tillegg har du din egen kopi av `develop`-branchen lokalt. Alle kommandoene som er nevnt her kjøres fra rotmappa i prosjektet. 

Før du begynner trenger du å ha installert `Docker` og ha dette kjørende i bakgrunnen. Eksempel på installering i macOS:
```console
brew install --cask docker
```

I tillegg trenger du å installere `Yarn`. Eksempel på installering i macOS:
```console
brew install yarn
```

# Lage IAM-bruker

**NB**: Bruker skal opprettes i din egen sandbox!

Opprett en bruker i IAM med _programmatic access_ og AdministratorAccess _i sandboxen din_ og konfigurer AWS-kommandolinjeverktøyet til å bruke credentials for denne brukeren. Programmatic access hukes av i det første steget av brukeropprettelsesprosessen, mens AdministratorAccess kan legges til i _permissions_-steget under _Attach existing policies directly_-fanen. En bruker med AdministratorAccess er som regel ikke å anbefale siden den ikke følger prinsippet [granting of least privilege](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#grant-least-privilege), men for denne guiden er det OK. 

Har du ikke opprettet en bruker før i IAM kan du lese om dette [her](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html#id_users_create_console), og du kan finne ut hvordan du konfigurerer kommandolinjeverktøyet [her](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-config). Når du konfigurerer kommandolinjeverktøyet er det viktig at du velger `eu-central-1` som `region`. 

# Velge domene
Din versjon av Dataplattform vil kjøre på et subdomene basert på `new-dev.dataplattform.knowit.no`. For å klargjøre sandboxen din for dette kjører du kommandoen
```console
dataplattform prepare-sandbox --domain-name mittbrukernavn.new-dev.dataplattform.knowit.no
```
der du erstatter `mittbrukernavn` med ditt brukernavn. I bakgrunnen setter kommandoen opp en _Hosted Zone_, et SSL-sertifikat og noen parametre i _Parameter Store_. I tillegg opprettes en tekstfil, `my_name_servers.txt`, som skal benyttes i neste seksjon. 
Dette scriptet oppretter noen AWS-ressurser i bakgrunnen som deploy-scriptet avhenger av. 

# Konfigurere DNS-peker til sandbox
Du må nå konfigurere en DNS-peker fra dev-miljøet til din sandbox. Start med å logge inn i dev-kontoen gjennom SSO. Inne i AWS-konsollen gjør du følgende:
1. Gå inn i _Route53_.
2. Gå inn i _Hosted zones_.
3. Trykk deg inn på _Hosted zone_ som har domenenavn `new-dev.dataplattform.knowit.no`.
4. Trykk på _Create Record_.
5. I _Record_ name-feltet skriver du `mittbrukernavn` som definert tidligere.
6. Velg _NS_ som _Record type_.
7. I _Value_-feltet limer du inn verdiene fra `my_name_servers.txt`.
8. Trykk på `Create records`. 

I løpet av 5-10 minutter skal sertifikatet som ble opprettet av kommandoen du kjørte i forrige seksjon gå fra status _Pending validation_ til _Issued_. Dette kan du sjekke selv i sandbox-kontoen din i AWS-konsollen under tjenesten _Certificate Manager_. **NB: Sertifikatet opprettes i regionen _us-east-1_, så husk å velge riktig region når du sjekker statusen til sertifikatet**. Når sertifikatet har endret status til _Issued_ kan du gå videre til neste seksjon. 

# Deploy tjenestene
Før du kan deploye tjenestene må du opprette en fil som heter `config.yml` i mappen `services/infrastructure/deploymentBucket`. Innholdet i denne filen skal se slik ut
```yaml
bucketName: globalt-unikt-bøttenavn
```
der du erstatter `globalt-unikt-bøttenavn` med et bøttenavn som ikke finnes i AWS fra før, ettersom [bøttenavn må være globalt unike](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html) (egentlig må bøttenavnet være unikt innenfor en partisjon, men jeg er ikke i det pedantiske hjørnet i dag.)
Når det er gjort kjører du kommandoen
```console
dataplattform deploy
``` 
og håper på det beste. Om det ikke går prøver du igjen. 

Når deployment-scriptet omsider er ferdig har du en nesten-fullverdig kopi av Dataplattform i din egen sandbox. Ikke dårlig!

Det er i tillegg mulig å deploye spesifikke tjenester ved bruk av `-s`. For å deploye kun `quicksight` og `kms` ville man kjørt
```console
dataplattform deploy -s services/infrastructure/quicksight services/infrastructure/kms
``` 

Hvis man ønsker å ignorere noen services kan man gjøre det ved bruk av `-i`. For å deploye alle services unntatt `quicksight` og `kms` ville man kjørt
```console
dataplattform deploy -i services/infrastructure/quicksight services/infrastructure/kms
``` 

## Database og testdata
For å legge inn tabeller i databasen må du manuelt registrere de i sandboxen din. Her er et eksempel for _ubw_customer_per_resource_:
```console
cd /dataplattform-directory/services/ingestion/ubwCustomerPerResource/

dataplattform register-table ubw_customer_per_resource
```

Dette skal lage en crawler som igjen registrerer tabellen _ubw_customer_per_resource_. Filområdet i S3 legges til tabellen som et "target" for crawleren. Denne crawleren kan da "crawle" dataene og lage metadata. Om alt gikk bra, vil du få en tilbakemelding i Json-format tilsvarende denne:
```json
{
    "status": "new",
    "name": "dev_level_3_crawler",
    "role": "arn:aws:iam::444444444444:role/dev-glue-level-3-glue-access",
    "database": "dev_level_3_database",
    "targets": [
        {
            "Path": "s3://dev-datalake-bucket-444444444444/data/level-3/ubw/customer_per_resource/structured/ubw_customer_per_resource",
            "Exclusions": [
                "*_metadata"
            ]
        }
    ]
}
```

Deretter kan følgende kommando kjøres for å oppdatere registrerte tabeller:
```console
dataplattform database -e dev -a 3 update-tables

# -e: Environment
# -a: Access level, hvor 3 vil si level 3

```

Om stegene tidligere er fulgt, vil tilbakemeldingen være noe lignende:
```text
Table update starting ...
Estimated time left: 15.0 seconds
Status: SUCCEEDED
{
    "run_time": 47.69,
    "created": 1,
    "updated": 0
}
Tables: 
[
    "ubw_customer_per_resource"
]
```

### Testdata
For å lage testdata, må det endre Json-filer som inneholder testdata for den ønskede tabellen.
Eksempelvis for _ubw_customer_per_resource_ kan man finne testdata i `/dataplattform-directory/services/ingestion/ubwCustomerPerResource/tests/test_data.json`.
Videre må endringene i mock-data deployes og lambda-funksjoner invokes med følgende kommandoer:

```console
cd /dataplattform-directory/

sls deploy --stage dev           # Deployer oppdateringene til din sandbox

sls invoke --stage dev -f mock   # Invoker lambda-funksjonen mock
```

Dersom alt gikk bra, får du en Json-respons med statuskode: 200.

Til slutt oppdateres databasen når du skriver følgende i terminalen:
```console
dataplattform database -e dev -a 3 update-tables
```

Navn på tabellene kan finnes nederst i en `*process_lambda.py`-fil. Disse skal ligge under `lib` for hver ingestion der det lages en tabell.

Om alt fungerer som normalt, skal du nå kunne se den registrerte tabellen og testdataene i [Athena](https://aws.amazon.com/athena/).