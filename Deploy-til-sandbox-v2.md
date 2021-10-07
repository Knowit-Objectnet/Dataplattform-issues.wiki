Denne guiden viser deg hvordan du kan deploye _alle_ tjenestene som Dataplattform bruker i din egen sandbox. 

# Lage IAM-bruker

Opprett en bruker i IAM med _programmatic access_ og AdministratorAccess og konfigurer AWS-kommandolinjeverktøyet til å bruke credentials for denne brukeren. Programmatic access hukes av i det første steget av brukeropprettelsesprosessen, mens AdministratorAccess kan legges til i _permissions_-steget under _Attach existing policies directly_-fanen. En bruker med AdministratorAccess er som regel ikke å anbefale siden den ikke følger prinsippet [granting of least privilege](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#grant-least-privilege), men for denne guiden er det OK. 

Har du ikke opprettet en bruker før i IAM kan du lese om dette [her](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html#id_users_create_console), og du kan finne ut hvordan du konfigurerer kommandolinjeverktøyet [her](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-config). Når du konfigurerer kommandolinjeverktøyet er det viktig at du velger `eu-central-1` som `region`. 

# Forbered sandboxen
Din versjon av Dataplattform vil kjøre på et subdomene basert på `new-dev.dataplattform.knowit.no`. For å klargjøre sandboxen din for dette kjører du kommandoen
```console
dataplattform prepare-sandbox
```
Dette scriptet oppretter noen AWS-ressurser i bakgrunnen som deploy-scriptet avhenger av. 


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