
## Dataflyt på komponentnivå
Vi bruker en system av flere [lambdafunksjoner](https://aws.amazon.com/lambda/), [køer](https://aws.amazon.com/sqs/) og [pub/sub-topics](https://aws.amazon.com/sns/) og [S3](https://aws.amazon.com/s3/)-bøtter for å bygge opp vår pipeline for datainnhentning. 
![CVPartner data pipeline](imgs/tjenester/cv-partner-ingest-pipeline.png)

Illustrasjonen er et eksempel på hvordan man fra en datakilde henter data inn til dataplattformen. 
1. I dette eksempelet har vi brukt pipelinen definert for data som kommer fra [CVPartner](https://cv.knowit.no). Knowit Objectnet lagrer og vedlikeholder cver for alle ansatte i denne tjenesten. Dataene er tilgjengelige via et REST API med en api-nøkkel. Vi ønsker tilgjengeliggjøre denne dataen i dataplattformen for å kunne sammenstille den med 
   data fra andre fagkilder og for å enkelt kunne bruke data videre i andre applikasjoner. 
2. [Ingest Lambda](https://github.com/knowit/Dataplattform/blob/master/services/ingestion/cvPartner/cv_partner_ingest_lambda.py): En lambda funksjon er satt opp til å hente rådata fra dette REST APIet en gang i uken. 
Rådataene lagres i [S3]() i json-format. Datablobben har en entry per person.  Data som lagres av den initielle Ingest Lambdaen skal helst skal være så lite vasket som mulig, ref. rådata, slik at man i senere steg kan hente ut den data man vil ha.
Hver datakilde har sin egen filsti i S3. Rådata for CVPartner lagres under:
   
   `level-3/cvpartner/raw`

Ellers er dataene delt opp i tre nivå etter [sensitivitet](https://github.com/knowit/Dataplattform-issues/wiki/Dataplattform:-Filstruktur)
De to neste stegene er markert med paranteser fordi de ikke er felles for alle lambdasystemene, men for helheten av presentasjonen er de med.
   
3. ([Download Lambda](https://github.com/knowit/Dataplattform/blob/master/services/utils/downloadToBucket/download_to_bucket.py): Fra REST API til CVPartner er det også mulig å hente CV'er på to ulike språk (norsk/engelsk) og formater (pdf/docx).
For å gjøre disse tilgjengelige i dataplattformen har vi laget en egen lambda funksjon som er ansvarlig for å laste disse ned til en S3-bøtte for dokumentlagring. Denne lambda funksjonen kalles fra Ingest Lambda. Den er
   asynkron slik at man ikke trenger å vente på svar fra denne for å gjøre ferdig Ingest Lambda-funksjonen.)
   
4. (CVer og bilder lagres i en egen [S3 bøtte](https://github.com/knowit/Dataplattform/blob/develop/services/infrastructure/storage/serverless.yml) som resultat fra Download Lambda-funksjonen i steg 3.)

5. For å håndtere at meldinger fra Ingest Lambdaen *kan* komme kjapt etter hverandre og derfor unngå at flere lambdafunksjoner skriver til samme fil samtidig har vi innført en FIFO SQS-kø.
Hver datakilde-integrasjon har hver sin kø. Definisjonen på en kø i serverless kan man finne under `EventQueue` i [serverless-filen](https://github.com/knowit/Dataplattform/blob/develop/services/ingestion/cvPartner/serverless.yml) til cvpartner.   
Ingest Lambda-funksjonen poster en melding på køen når det blir lagret en ny rådata fil og hvor den kan blir lagret, i form av et filsti.
6. Process Lambda: Denne funksjonen har ansvar for å vaske og post-prosessere data fra råformatet json til [parquet](https://parquet.apache.org/). For person-datakildene `CVPartner`, `UBW` og `Kompetansekartleggning` brukes det en dekorator som legger til en unik UUID per person ved å sammenligner PII parametere som epost, navn eller alias fra Active Directory. På den måten blir bare data om person som er i AD lagret i datalaken.
7. Parquet data fra Process Lambda blir lagret i S3. 
`level-3/cvpartner/structured/`   
Parquet formatet er valgt på grunn av sine gode egenskaper knyttet til kompression og ytelse. 
8. Når Processor Lambda-funksjonen er ferdig med å lage parquet-filer så sender den en melding på en [topic](https://github.com/knowit/Dataplattform/blob/develop/services/infrastructure/events/serverless.yml).
Dette er en pub/sub-tjeneste som gjør at brukere at dataplattformen kan få beskjed dersom data fra en datakilde blir oppdatert. 
9. AWS Glue er en AWS mananged ETL tjeneste som vi bruker som "database" på toppen av S3. Det er ikke en database i ordets rette forstand, men den har funksjonalitet som gjør at den kan oppdage og vedlikeholde 
skjemadefinisjoner av dataene ved hjelp av [Glue Crawlers](https://docs.aws.amazon.com/glue/latest/dg/crawler-running.html). Crawlerne for dataplattform er definert i [denne filen](https://github.com/knowit/Dataplattform/blob/develop/packages/cli/dataplattform/cli/commands/register_table.py)

Når dataene er lastet inn i S3 er de i utgangspunktet klare for å brukes, men hittil er de jo bare tilgjengelige fra AWS SDK/API eller AWS consollet, som ikke gjøre at de kan brukes videre i tredjepartsapplikasjoner eller for generell datautforskining.
Vi trenger noe for å eksponere dataene ut. [Her](https://github.com/knowit/Dataplattform-issues/wiki/Dataplattform:-API) er en oversikt over hvordan APIet er laget

To prinsipper som har stått sentralt i utviklingen er [POLP - Principle of least privilege](https://en.wikipedia.org/wiki/Principle_of_least_privilege) og [RBAC - Role Based Access Control](https://docs.aws.amazon.com/cognito/latest/developerguide/role-based-access-control.html)
### POLP i dataplattform
Når man utvikler tjenester er det beste praksis for sikkerhet og informasjonskontroll og la en tjeneste kun ha tilgang til det den trenger.
Dette styrer man i AWS med det man kalle rolle og policies som man knytter til tjenesten. Det er definert helt spesifikt for hver tjeneste på API nivå om hvilke tjenester
som får lov til å bruke hvilke ressurser og hvordan. Eksempler på dette kan man se i serverless definisjonen til Ingest Lambdaen, under *IngestLambdaRole*. Der det med kode er definert hvilken S3-bøtte som lambdaen får lov å lese fra og skrive til, 
Samt at den får lov til å sette i gang Download Lambda og sende meldinger på SQS. 

### RBAC i dataplattform
Som nevnt i avsnittet om [filstruktur](https://github.com/knowit/Dataplattform-issues/wiki/Dataplattform:-Filstruktur) så lagres data etter definert sensitivitet. 
De samme mekanismene med rolle og policies kan man bruke til å sørge for POLP til de ulike filnivåene på S3. 
Hvis man da definere ulike grupper med ulik tilgang til å lese på ulike prefixes så kan man definere 
rollebasert tilgangsstyring på filnivå. 


