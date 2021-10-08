# Hvordan sette opp dataplattformen til å kjøre i din AWS Sandbox

Målet med denne guiden er at man skal kunne deploye de forskjellige komponentene i Dataplattformen i sin egen AWS sandbox. Dette gjør man for å kunne teste ut forskjellige ting uten å påvirke noen av aws miljøene der andre kan bli påvirket av det man gjør. Det er også en øvelse som krever at man får en relativt god forståelse av hvordan de forskjellige komponentene henger sammen, avhengigheter på tvers av dem og hvilke andre aws funksjoner som er viktige for at ting fungerer.

## Sette opp en ny sandbox konto

Startsiden din for aws konsollet er [https://kion.awsapps.com/start#/](https://kion.awsapps.com/start#/) Her skal du ha tilgang til de forskjellige miljøene dataplattformen bruker i tillegg til en egen konto som heter Sandbox.

## Velge domene
Dataplattformen kjører på domenet dataplattform.knowit.no. For at du skal kunne sette opp din egen versjon av Dataplattformen må du velge dit eget subdomene av dette og sette opp en peker fra aws prod kontoen til din egen sandbox. Et domene du kan bruke kan f.eks være `mittbrukernavn.new-dev.dataplattform.knowit.no`.

Det finnes nå en stack som heter routes, den oppretter en hostedzone ved deployment.
For at den skal virke er man nødt til å gå i parameter store og lage et hostedzonenavn parametere må passe med formatet:
${ssm:/${self:custom.stage}/routes/domain_name} Det vil for eksempel være `/dev/routes/domain_name`

## Sertifikater

Noen av tjenestene i prosjektet er avhengig av et SSL sertifikat. Derfor må du sette opp et eget sertifikat i din aws sandbox. NB dette må gjøres i regionen **us-east-1**. 
* Bytt region til **us-east-1**
* aws console -> certificate manager
* Velg Get started under Provision certificate (public) 
* Domenenavnet burde være `mittbrukernavn.new-dev.dataplattform.knowit.no` og `*.mittbrukernavn.new-dev.dataplattform.knowit.no`
* Velg validering av sertifikatet ved hjelp av DNS og klikk deg gjennom review til du er ferdig. 
* Gå tilbake til certificate manager og se at sertifikatet ligger der og er pending validation. 

Det neste vi må gjøre er å sette opp en hosted zone i aws tjenesten Route 53. Route 53 er global. 
* create hosted zone med navnet du akkurat valgte: `mittbrukernavn.new-dev.dataplattform.knowit.no`
* Du vil se en hosted zone med to records. Den av type NS har fire verdier som ser omtrent slik ut **ns-1864.awsdns-41.co.uk.** 

Når det er gjort går du tilbake til certificate manager for å fortsette valideringen av sertifikatet. 
* Åpne sertifikatet her og trykk på knappen Create record in Route 53 og aksepter. Du skal nå ha en tredje record i din hosted zone.

Siste steg er å delegere subdomenet fra aws prod kontoen som er ansvarlig for dataplattform.knowit.no til din aws sandbox. (Her kan det være en idé å logge inn i incognito for å kunne være pålogget to steder samtidig.) 
* Logg inn i aws-kontoen **knowit-dataplattform-dev**, i prod konsollet og gå til Route 53 her. 
* Trykk på hosted zones og velg så hosted zone med navnet `new-dev.dataplattform.knowit.no`. 
* Create Record.
* Record name er ditt brukernavn slik at det matcher ditt domene. **mittbrukernavn.new-dev.dataplattform.knowit.no**
* Record type er NS 
* Value limer du inn de fire verdiene du har fra tidligere som så slik ut: **ns-1864.awsdns-41.co.uk.** 

Gå så tilbake til din egen sandbox og certificate manager og sjekk at det blir validert ila ca 10 min.

## Parameter store

Parameter store er en tjeneste under Systems Manager i aws. Den bruker man til å lagre parametere utenfor kodebasen. For å kunne deploye tjenestene i dataplattformen må man sette en del av disse her. Alle parametere må legges til i **eu-central-1**. 
Det finnes en beskrivelse av de nødvendige parameterene her: [Parametere i AWS](https://github.com/knowit/Dataplattform-issues/wiki/Parametre-i-AWS)

## Deploy-bruker

Man må lage en bruker med programmatisk tilgang til aws for å kunne deploye tjenestene med serverless.
Gå til IAM i aws konsollet og opprett en bruker. Noter deg verdien Secret access key. Gå til terminalen din og kjør aws configure. Lim så inn verdiene til brukeren du akkurat opprettet. Dette kan gjøres på litt forskjellige måter men sørg for at disse verdiene blir liggene i fila ~/.aws/credentials. 


Man må også konfigurere serverless til å kjøre med den riktige profilen for at ting skal deployes til rett konto. Dette kan konfigureres med kommandoen sls config credentials --provider aws --key [KEY] --secret [SECRET] --profile [PROFILE_NAME] --overwrite


## Tilganger

For å gi brukeren de nødvendige tilgangene må man opprette to user-groups. Hver gruppe har at maks antall tilganger på 10. Koble så brukeren til begge disse gruppene og legg til de følgende tilgangene.
* AmazonSQSFullAccess
* IAMFullAccess
* AmazonS3FullAccess
* CloudWatchFullAccess
* AmazonDynamoDBFullAccess
* AmazonAPIGatewayAdministrator
* AmazonCognitoPowerUser
* AmazonESCognitoAccess
* AWSCloudFormationFullAccess
* AWSLambda_FullAccess
* AmazonAthenaFullAccess
* AWSGlueServiceRole
* AdministratorAccess

I tillegg må man legge til en tilgang vha inline json. Denne ser slik ut:

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "events:DeleteRule",
                "events:PutTargets",
                "events:DescribeRule",
                "events:EnableRule",
                "events:PutRule",
                "events:RemoveTargets",
                "events:DisableRule"
            ],
            "Resource": "*"
        }
    ]
}


Dette kan endre seg forløpende, så hvis noe ikke funker så dobbeltsjekk at dine tilganger matcher de som brukes i aws prod miljøet.

## Installer programvare
Sjekk [Quick start](https://github.com/knowit/Dataplattform-issues/wiki/Quick-start)

## Deploy rekkefølge

1. services/infrastructure/layers/
2. api/documentation/
3. services/infrastructure/
4. api/
5. ingestion/
6. utils/?

## Documentation 

Etter første deploy av dette prosjektet er det fortsatt noe som må manuelt bygges og deployes. I package.json fila må man endre på to verdier. I deploy:dev scriptet må stringen matche med en s3 bucket som du har i din sandbox. Dette gjøres ved å bytte tallet på slutten med din egen bruker id. I postdeploy:dev scriptet må man sette inn sin egen distribusjons id. Denne finner man i konsollet under cloudfront. Her er det mulig man først må kjøre sls deploy i documentation og i distributions for at det skal dukke opp.
Den neste manuelle endringen man må gjøre er i fila webpack.config.js. Her man tilpasse konstanten API_URL slik at det matcher ditt subdomene. Og konstanten DEMO_CLIENT_ID slik at den matcher client id fra Cognito. Kjør så scriptene build, predeploy:dev, deploy:dev og postdeploy:dev.


## Cognito

I mappen services/infrastructure/cognito kjører du sls deploy for å opprette et user pool i aws Cognito. Dersom dette ikke går må du endre på variabelen UserPoolDomain.Domain i serverless.yml fila. Sett verdien til noe unikt. som f.eks Domain: ${self:custom.stage}-dataplattform-userpooldomain-mittbrukernavn. Kjør så sls deploy.

Det neste steget er å legge inn en peker i Route 53 til din nyopprettede Cloudfront distribusjon av cognito. Opprett først en record fra auth.mittbrukernavn-dev.dataplattform.knowit.no til en tilfeldig adresse. Denne skal vi senere fylle inn med en referanse til cognito. Videre må man ha en record av type A som peker fra ditt subdomene. For å gjøre dette riktig lager vi først en record med navn doc.mittbrukernavn-dev.dataplattform.knowit.no. Denne skal peke på domene navnet til Cloudfront distribusjonen til api-documentation. Du finner dette i Cloudfront konsollet. Når du nå oppretter en ny record fra mittbrukernavn-dev.dataplattform.knowit.no kan du peke det på den recorden du akkurat lagde med navnet doc.mittbrukernavn-dev.dataplattform.knowit.no

Gå så tilbake til Cognito i konsollet, velg Manage User Pools og velg din user pool. Det du nå må gjøre for å få en referanse til denne distribusjonen er å gå til Domain name og legge inn ditt eget auth domene. Domene navn skal være auth.mittbrukernavn-dev.dataplattform.knowit.no og sertifikatet er det eneste du har. Når dette er gjort vil du få et Alias target som du kan ta med inn i Route 53 og sette inn i stedet for den vilkårlige adressen du la inn på recorden auth.mittbrukernavn-dev.dataplattform.knowit.no.

For å teste at dette er satt opp riktig kan man gå inn på https://mittbrukernavn-dev.dataplattform.knowit.no/ Her har du tilgang til apiets funksjoner og ved å trykke Authorize kan du fort finne ut om du har satt opp Cognito riktig.



