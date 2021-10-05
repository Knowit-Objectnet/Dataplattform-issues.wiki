Denne guiden viser deg hvordan du kan deploye _alle_ tjenestene som Dataplattform bruker i din egen sandbox. 

# Lage IAM-bruker

Opprett en bruker i IAM med _programmatic access_ og AdministratorAccess og konfigurer AWS-kommandolinjeverktøyet til å bruke credentials for denne brukeren. Programmatic access hukes av i det første steget av brukeropprettelsesprosessen, mens AdministratorAccess kan legges til i _permissions_-steget under _Attach existing policies directly_-fanen. En bruker med AdministratorAccess er som regel ikke å anbefale siden den ikke følger prinsippet [granting of least privilege](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#grant-least-privilege), men for denne guiden er det OK. 

Har du ikke opprettet en bruker før i IAM kan du lese om dette [her](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html#id_users_create_console), og du kan finne ut hvordan du konfigurerer kommandolinjeverktøyet [her](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-config). Når du konfigurerer kommandolinjeverktøyet er det viktig at du velger `eu-central-1` som `region`. 

# Velge domene
Dataplattformen sitt dev-miljø kjører på domenet `new-dev.dataplattform.knowit.no`. For at du skal kunne sette opp din egen versjon av Dataplattformen må du velge ditt eget subdomene og sette opp en DNS-peker fra dev-domenet til ditt eget subdomene. Et subdomene du kan bruke kan for eksempel være `mittbrukernavn.new-dev.dataplattform.knowit.no`.

Dataplattform oppretter en CloudFormation stack som heter `routes`. Denne oppretter en [Hosted Zone](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-working-with.html). 
For at den skal virke er man nødt til å opprette en parameter i Parameter Store. Dette kan man gjøre vha. kommandoen
```$ aws ssm put-parameter --type String --name /dev/routes/domain_name --value mittbrukernavn.new-dev.dataplattform.knowit.no``` 
der du erstatter `mittbrukernavn` med ditt brukernavn. 

# Sertifikater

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

# Parameter store

Parameter store er en tjeneste under Systems Manager i aws. Den bruker man til å lagre parametere utenfor kodebasen. For å kunne deploye tjenestene i dataplattformen må man sette en del av disse her. Alle parametere må legges til i **eu-central-1**. 
Det finnes en beskrivelse av de nødvendige parameterene her: [Parametere i AWS](https://github.com/knowit/Dataplattform-issues/wiki/Parametre-i-AWS)


