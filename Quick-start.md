På denne siden finner du det minste du trenger for å starte å utvikle på dataplattformen

## Programvare
Det første du må gjøre er å sørge for at du har korrekt programvare lastet ned og installert.

- En fungerende terminal.
    - Bruker du Windows må du installere [WSL](https://docs.microsoft.com/en-us/windows/wsl/install).
    - Husk at alle verktøyene som du installerer under må installeres i din valgte WSL-distro. 

- [pyenv](https://github.com/pyenv/pyenv#installation)
    - `pyenv` lar deg håndtere flere Python-versjoner på samme system på en svært enkel måte. 
    - Når `pyenv` er installert riktig skal kommandoen ```pyenv --version``` gi en output som `pyenv 2.2.0-5-g54889eb8` eller lignende. 
    - Installer `Python 3.7.12` ved å kjøre kommandoen `pyenv install 3.7.12`. 


- [nvm](https://github.com/nvm-sh/nvm)
    - Du kommer til å trenge `node` og `npm`. Den enkleste måten å håndtere `node`- og `npm`-installasjoner er gjennom `nvm`. 
    - Når du har installert `nvm` kan du installere en vilkårlig `node`-versjon `X` ved å kjøre `nvm install X`, og du kan bruke versjonen med kommandoen `nvm use X`. 
    - Du skal installere versjon 12. Kjør kommandoen `nvm install 12 && nvm use 12`. 

- [serverless](https://serverless.com/framework/docs/getting-started#install-via-npm)
    - Installeres ved å kjøre kommandoen `npm install -g serverless@2.49.0`.
- [aws-cli](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)
    - AWS sitt CLI må være installert for at Serverless skal kunne deploye til AWS.

- [AWS CDK](https://aws.amazon.com/cdk/)
    - Installeres ved å kjøre kommandoen `npm install -g aws-cdk`

## Konfigurer utviklingsmiljø
For å få en best mulig opplevelse om utvikler på dataplattform, er det viktig at utviklingsmiljøet er satt opp korrekt. Disse stegene vil sørge for at du følger best practices og at du har alt du trenger for å teste koden din. 

1. Klon repoet ved å kjøre kommandoen `git clone git@github.com:knowit/Dataplattform.git`. Om det ikke fungerer kan det hende at du mangler en SSH-nøkkel for GitHub-brukeren din. 

2. I rotmappa kjører du kommandoen `pyenv local 3.7.12` for å be `pyenv` bruke `Python 3.7.12` i prosjektet. 

3. Opprett et virtuelt miljø i rotmappa i prosjektet med `venv`: `python -m venv env`. 

4. Aktiver det virtuelle miljøet: `source env/bin/activate`. Når det virtuelle miljøet er aktivt vil du se `(env)` til venstre i terminalen din. Du kan også konfigurere IDEen eller editoren din til å bruke dette virtuelle miljøet for å få kodefullføring og lignende. 

5. Oppgrader `pip`: `pip install --upgrade pip`.

6. Installer de felles pakkene som Dataplattform benytter seg av ved å kjøre 
```console
pip install -e packages/api packages/cli packages/common packages/query packages/testing
```

7. Installer `tox` som er et testrammeverk vi benytter: `pip install tox`.

8. Kjør kommandoen `dataplattform test` i rotmappa til prosjektet for å verifisere at alt har blitt satt opp riktig. Ta deg en kopp kaffe eller te (eller noe annet du har lyst på!) og kom tilbake om 15 minutter. Dersom testene kjørte fint er alt satt opp riktig. Om du ønsker å teste enkelttjenester kan du kjøre `tox` inni en mappe der det ligger en `tox.ini`-fil. 

9. **(Optional)** Når en pull request åpnes, lintes koden som er endret. Dersom du bruker VSCode kan du konfigurere editoren din til å bruke den samme lintingen. For å gjøre dette må du ha følgende innstillinger satt, enten på bruker- eller workspace-nivå:
```json
{
    "python.linting.enabled": true,
    "python.linting.flake8Enabled": true,
    "python.linting.flake8Args": [
        "--max-line-length=120"
    ],
}
```

## Konfigurer AWS CLI
Når du har fått tilgang til AWS-miljøene våre gjennom SSO (spør teamet eller drift om hjelp dersom tilgangen ikke er på plass ennå) kan du i dev-miljøet [opprette en bruker i IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html#id_users_create_console) med programmatic access og AdministratorAccess. Når dette er gjort kan du konfigurere CLIet til å bruke nøklene til brukeren din:
```console
aws configure
```
der du velger `eu-central-1` som region og `json` som output. 

## Deploy din første lambda
1. Fra rotmappa til prosjektet navigerer du deg til `templates/lambda` i terminalen. 
2. Kjør kommandoen `npm install`. Denne kommandoen installerer bl.a. plugins til Serverless. 
3. Kjør kommandoen `sls deploy`.
4. Kjør kommandoen `sls invoke -f FUNCTION`. Navnet `FUNCTION` finner du i outputen fra forrige steg.
5. Kjør kommandoen `sls remove` for å fjerne det du har deployet. Dette kan feile om flere prøver å følge guiden samtidig. 


## Har du fortsatt problemer med å deploye dataplattform?
1. Sjekk ut [[Deploy til sandbox]]
2. Ett av problemene som kan komme hvis man bruker Mac, må du endre fra python til python3 i noen filer siden mac har innebygd python v2.7 som en midlertidig fiks. Endre filene `services/api/documentation/serverless.yml`, `services/api/fileStorageDistribution/serverless.yml`, `services/infrastructure/cognito/serverles.yml`
Søk opp `python` og endre den til `python3`. 