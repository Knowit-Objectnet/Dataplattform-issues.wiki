Denne guiden viser deg hvordan du kan deploye _alle_ tjenestene som Dataplattform bruker i din egen sandbox. Versjonen av Dataplattform du setter opp vil speile dev-miljøet.  Merk at om du følger denne guiden vil du ikke få en _fullverdig_ versjon av Dataplattform kjørende i sandboxen din -- det vil blant annet mangle autentisering- og autoriseringsflyt som du finner på for eksempel new-dev.dataplattform.knowit.no -- men til de fleste utviklingsformål vil den nesten-fullverdige versjonen du setter opp her fungere helt fint. 

Men det første du bør gjør er å sette opp en billing alert på miljøet, det kan være greit å sette opp en grense på f.eks 10-20 $ så kan du få en melding fort dersom du skulle ha satt opp noen ressurser som bruker mye penger.
https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/monitor_estimated_charges_with_cloudwatch.html
Følger du denne guiden vil det være mulig å sette opp en SNS-topic som sender deg en epost om de estimerte kostnadene skulle bli høyere en terskelen,


# Forutsetninger
Forutsetningene for å følge denne guiden er at du har fått tilgang til din egen AWS-sandbox og dev-miljøet vårt(Begge deler kan du be om ved å posten en melding #drift på slack.), samt at du har satt opp utviklingsverktøyene som beskrevet i [quick starten](https://github.com/knowit/Dataplattform-issues/wiki/Dataplattform:-Quick-start). I tillegg har du din egen kopi av `main`-branchen lokalt. Alle kommandoene som er nevnt her kjøres fra rotmappa i prosjektet.

Før du begynner trenger du å ha installert `Docker` og ha dette kjørende i bakgrunnen. Eksempel på installering i macOS:
```console
brew install --cask docker
```
(Ovenstående er ikke nok på Mac.  Jeg tror denne installerer Docker i /Applications evt i en eller annen startup folder slik at du må logge ut eller logge inn.  Jeg endte opp med å laste ned en .dmg fra docker.com og kjøre denne.  Du må få en Docker bruker fra #drift også.)

I tillegg trenger du å installere `Yarn`. Eksempel på installering i macOS:
```console
brew install yarn
```

Eksempel på installering / oppdatering av `Yarn` i Windows med WSL:
```console
curl --compressed -o- -L https://yarnpkg.com/install.sh | bash
```

Sjekk at versjon 1.22.19 (eller nyere) ble installert ved å kjøre følgende:
```console
yarn --version
```


# Lage IAM-bruker

**NB**: Bruker skal opprettes i din egen sandbox!

* Åpne konsollet til sandboxen din i AWS og gå inn på **IAM** -> **Users** og trykk på **Add users**. 
* Gi brukeren navnet `dev-deploy-bot` og huk av for *Access key - Programmatic access*. Trykk på **Next**.
* Trykk på *Attach existing policies directly*, og huk av *AdministratorAccess*.
* Trykk **Next** og **Create user** til du er ferdig, og lagre *Access key ID* og *Secret access key*
* Konfigurer AWS-kommandolinjeverktøyet til å bruke credentials som du fikk i steget over.

En bruker med AdministratorAccess er som regel ikke å anbefale siden den ikke følger prinsippet [granting of least privilege](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#grant-least-privilege), men for denne guiden er det OK. 

Har du ikke opprettet en bruker før i IAM kan du lese om dette [her](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html#id_users_create_console), og du kan finne ut hvordan du konfigurerer kommandolinjeverktøyet [her](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-config). Når du konfigurerer kommandolinjeverktøyet er det viktig at du velger `eu-central-1` som `region`. 

# Velge domene
Din versjon av Dataplattform vil kjøre på et subdomene basert på `new-dev.dataplattform.knowit.no`. For å klargjøre sandboxen din for dette kjører du kommandoen
```console
dataplattform prepare-sandbox --domain-name mittbrukernavn.new-dev.dataplattform.knowit.no
```
der du erstatter `mittbrukernavn` med ditt brukernavn. I bakgrunnen setter kommandoen opp en _Hosted Zone_, et SSL-sertifikat og noen parametre i _Parameter Store_. I tillegg opprettes en tekstfil, `my_name_servers.txt`, som skal benyttes i neste seksjon. 
Dette scriptet oppretter noen AWS-ressurser i bakgrunnen som deploy-scriptet avhenger av. Hvis kommandoen skulle feile med noe ala `KeyError: 'ResourceRecord'`, kan det være at det virker å kjøre den en gang til.


## Dersom prepare-sandbox feiler

Dersom kommandoen over ikke virker, så kan stegene også utføres manuelt:

1. Velg et domenenavn på formatet {BRUKERNAVN}.new-dev.dataplattform.knowit.no
2. Åpne AWS konsollet og gå inn på Certificate Manager. Sett region til å være `us-east-1`. Velg **Request certificate**, trykk **Next**, og fyll inn domenenavnet fra steg 1. Velg **Add another name to this certificate**, og legg til *.{BRUKERNAVN}.new-dev.dataplattform.knowit.no. Trykk **Request**.  Ta vare på IDen til det nye sertifikatet.
3. Åpne Route 53 i AWS og gå inn på *Hosted zones*. Opprett en ny public hosted zone med navnet `{BRUKERNAVN}.new-dev.dataplattform.knowit.no`.
4. Opprett en fil i rotmappa til Dataplattform prosjektet med navn `my_name_servers.txt`
5. Åpne detaljene for hosted zone som du opprettet i steg 3. Trykk **Hosted zone details**, kopier linjene under *Name servers* og lim de inn i `my_name_servers.txt`
6. Åpne Systems Manager og gå inn på *Parameter Store*.
7. Opprett en parameter med navn `/dev/routes/domain_name` og verdi lik domenenavnet fra steg 1. Denne parameteren må settes i eu-central-1 regionen.
8. Opprett en parameter med navn `/dev/USEA1/sslIdentifier` og verdi lik id'en til sertifikatet du opprettet i steg 2 (id er på formatet `certificate/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`, ikke hele arn-verdien). Denne parameteren må settes i både eu-central-1 og us-east-1 regionen.


# Konfigurere DNS-peker til sandbox
Du må nå konfigurere en DNS-peker fra dev-miljøet til din sandbox. Start med å gå inn på kion.awsapps.com/start#/ og velge AWS-kontoen `knowit-dataplattform-dev`. Inne i AWS-konsollen gjør du følgende:
1. Gå inn i _Route53_.
2. Gå inn i _Hosted zones_.
3. Trykk deg inn på _Hosted zone_ som har domenenavn `new-dev.dataplattform.knowit.no`.
4. Trykk på _Create Record_.
5. I _Record_ name-feltet skriver du `mittbrukernavn` som definert tidligere.
6. Velg _NS_ som _Record type_.
7. I _Value_-feltet limer du inn verdiene fra `my_name_servers.txt`.
8. Trykk på `Create records`.
9. Gå inn i 'Certificate Manager' under din sandbox. Pass på at region us-east-1 er valgt. Klikk på hamburger menyen til venstre og velg List Certificates. og klikk på ditt sertifikat. Trykk 'Create records in Route 53'.

I løpet av 5-10 minutter skal sertifikatet som ble opprettet av kommandoen du kjørte i forrige seksjon gå fra status _Pending validation_ til _Issued_. Dette kan du sjekke selv i sandbox-kontoen din i AWS-konsollen under tjenesten _Certificate Manager_. **NB: Sertifikatet opprettes i regionen _us-east-1_, så husk å velge riktig region når du sjekker statusen til sertifikatet**. Når sertifikatet har endret status til _Issued_ kan du gå videre til neste seksjon. 



# Lage KMS nøkkel

Flere av tjenestene bruker en KMS-nøkkel for kryptering av data. Av sikkerhetsmessige årsaker må denne nøkkelen opprettes manuelt. Her må du være på region eu-central-1 og din egen sandbox.

1. Kjør kommandoen under. Dette vil opprette en fil kalt `my_key_policy.json` 
```console
dataplattform generate-key-policy -r Level4GlueRole dev-athena-Athena-Setup-role dev-dora-ingest-role
```
2. I AWS konsollet går du inn på **Key Management Service** og trykker **Create key**
3. Nøkkelen skal være symmetrisk, av type KMS, og single-region. Trykk **Next**
4. Alias skal være _KMSBucketKey_. Trykk **Next**
5. Trykk **Next** helt til du kommer til Review-steget.
6. I feltet _Key policy_ fyller du inn innholdet i filen `my_key_policy.json`. Trykk **Finish**.
7. Kopiér nøkkel ID til nøkkelen du nettopp lagde.
8. Gå inn på **Systems Manager**, og deretter trykk på **Parameter Store**.
7. Opprett en ny parameter med navn `/dev/kms/key-id`, og verdi lik nøkkel ID som du kopierte i steg 7.



# Deploy tjenestene

## Konfigurer bøttenavn

Før du kan deploye tjenestene må du opprette en fil som heter `config.yml` i mappen `services/infrastructure/deploymentBucket`. Innholdet i denne filen skal se slik ut
```yaml
bucketName: globalt-unikt-bøttenavn
```
der du erstatter `globalt-unikt-bøttenavn` med et bøttenavn som ikke finnes i AWS fra før, ettersom [bøttenavn må være globalt unike](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html) (egentlig må bøttenavnet være unikt innenfor en partisjon, men jeg er ikke i det pedantiske hjørnet i dag.)

## Deploy tjenester

Kjør kommandoen under. Dette kan ta en stund, så la den stå å kjøre og sjekk innom av og til for å se at den ikke har feilet.
```console
dataplattform deploy -i services/infrastructure/quicksight services/infrastructure/dora-glue -s services/infrastructure services/utils services/api
``` 

For `dataplattform deploy` kommandoen brukes `-i` argumentet til å oppgi spesifikke tjenester som skal ignoreres. `-s` Kommandoen brukes til å oppgi hvilke tjenestemapper som skal deployes. Du kan lese mer om denne kommandoen i [dataplattform.cli dokumentasjonen](https://github.com/knowit/Dataplattform-issues/wiki/dataplattform.cli)
 
Grunnen til at vi gjør det på denne måten er for å unngå å deploye unødvendig mye til sandbox. Alle ingestorene ligger i tjenestemappen `services/ingestion`, så vi har valgt å la denne utebli siden det som oftest ikke er nødvendig å deploye alle ingestorer til en sandbox. Det er heller ikke nødvendig å deploye tjenestene Quicksight og Dora til sandbox, så vi har valgt å ignorere disse.


## Feilsøking ved feil

Dersom `dataplattform deploy` kommandoen feiler uten å gi deg en fornuftig feilmelding, et tips er å gå inn på **CloudFormation** konsollet i AWS. Finn stacken som er forsøkt deployet, ofte ligger den under *Failed* eller *Deleted*. Når du finner den, trykk deg inn på den og åpne *Events* fanen. Ofte finner man bedre forklaringer på problemet her.

Windows: Hvis deploy ikke returnerer noenting (bare " og deployment complete) så kan det være at den ikke liker linjeskift, kan hjelpe å fjerne "\n" fra commands i get_deployment_commands funkjsonen i deploy.py.

## Deploy en ingestor

Dersom du skal videreutvikle en ingestor, f. eks. cv-partner ingestoren, så må denne deployes etter at kommandoen over har kjørt ferdig. I tillegg må du se i [Dataplattform: Parametre i AWS](https://github.com/knowit/Dataplattform-issues/wiki/Dataplattform:-Parametre-i-AWS) om ingestoren krever at du setter inn parametre manuelt før ingestoren deployes.

Når alt er klart kjører du følgende kommando

```console
dataplattform deploy -s services/ingestion/{INGESTOR}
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