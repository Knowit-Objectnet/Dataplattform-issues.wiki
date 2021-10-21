På denne siden finner du det minste du trenger for å starte å utvikle på dataplattformen

## Programvare
Det første du må gjøre er å sørge for at du har korrekt programvare lastet ned og installert.

- En fungerende terminal.
    - Bruker du Windows må du installere [WSL](https://docs.microsoft.com/en-us/windows/wsl/install).
    - Husk at alle verktøyene som du installerer under må installeres i WSL. 

- **[Anaconda](https://www.anaconda.com/products/individual)**
    - Anaconda og det tilhørende verktøyet `conda` er den foretrukne måten å arbeide med prosjektet på. Med `conda` kan man bl.a. kontrollere hvilken Python-versjon man bruker i et virtuelt miljø.
    - Når `Anaconda` er ferdiginstallert oppretter du et nytt virtuelt miljø som du kaller hva du vil, for eksempel `dataplattform`, ved å kjøre kommandoen `conda create -n dataplattform`. Svar `y`/`yes` til alle prompts. Når det virtuelle miljøet er ferdig opprettet kan du aktivere det ved å kjøre kommandoen `conda activate dataplattform`. Installer `Python3.7` i det virtuelle miljøet ditt ved å kjøre kommandoen `conda install python==3.7`

- **[nvm](https://github.com/nvm-sh/nvm)**
    - Du kommer til å trenge `node` og `npm`. Den enkleste måten å håndtere `node`- og `npm`-installasjoner er gjennom `nvm`. 
    - Når du har installert `nvm` kan du installere en vilkårlig `node`-versjon `X` ved å kjøre `nvm install X`, og du kan bruke versjonen med kommandoen `nvm use X`. 
    - Du skal installere versjon 12. Kjør kommandoen `nvm install 12 && nvm use 12`. 

- **[serverless](https://serverless.com/framework/docs/getting-started#install-via-npm)
    - Installeres ved å kjøre kommandoen `npm install -g serverless@2.49.0`.
- **[aws-cli](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)** 
    - AWS sin CLI må være installert for at Serverless skal kunne deploye AWS.

- [AWS CDK](https://aws.amazon.com/cdk/)
    - `npm install -g aws-cdk`

## Konfigurer utviklingsmiljø
For å få en best mulig opplevelse om utvikler på dataplattform, er det viktig at utviklingsmiljøet er satt opp korrekt. Disse stegene vil sørge for at du følger best practices og at du har alt du trenger for å teste koden din. 

ENV skal settes opp inne i Dataplattform, så det første du må gjøre er å klone repoet `git clone git@github.com:knowit/Dataplattform.git`

1. **Bruk et [virtual environment](https://docs.python.org/3/library/venv.html#module-venv)** - 
Den enkleste måten å gjøre dette på er å kjøre kommandoen `python3 -m venv ENV` der `ENV` i utgangspunktet kan være hva som helst, men vi anbefaler `(ENV|env|venv)` da disse allerede finnes i vår `.gitignore`. _Dersom du velger noe annet må du passe på å legge til dette i `.gitignore`._

2. **Aktiver det virtuelle miljøet** -
Virtual environments kan aktiveres ved å navigere til mappen som inneholder det virtuelle miljøet (`ENV|env|venv`, eller det navnet du selv ga mappen), og deretter kjøre kommandoen `Scripts\activate.bat` eller `source bin/activate` hvis du bruker mac. Det virtuelle miljøet kan deaktiveres med å kjøre kommandoen `deactivate`.

3. **Installer alle pakkene** -
Etter at du har satt opp virtual environment og aktivert dette, må du installere alle pakkene du kommer til å trenge for testing. Gå tilbake til Dataplattform-mappen før du installerer. Se [[Packages]] for mer informasjon om hvordan installere pakker som er felles. Merk at enkelte av servicene kan erklære egne avhengigheter som også må installeres. Dette gjøres på vanlig måte med `pip install -r requirements.txt` eller, for test-avhengingheter, `pip install -r requirements-test.txt`.

4. **Set opp Visual Studio Code til å bruke Flake8 (Optional)** -
For at du ikke skal få problemer med lint sjekken som utføres på alle Pull Request'er, anbefales det at du bruker Flake8 til å fikse dette fortløpende. For å gjøre dette må du ha følgende innstillinger satt, enten på bruker- eller workspace-nivå:
```json
{
    "python.linting.enabled": true,
    "python.linting.flake8Enabled": true,
    "python.linting.flake8Args": [
        "--max-line-length=120"
    ],
}
```

5. **Lag en konfigurasjon for deploymentBucket** -
Deploymentbuckets må være globalt unike, så hvis du skal deploye dataplattform i din egen sandbox kan du ikke bruke default-navnet til deploymentBucket da dette allerede er i bruk. Lag derfor en yaml fil: `services/infrastructure/deploymentBucket/config.yml`. Inni denne fila skriver du `bucketName: [Legg inn et unikt navn her]`. Kjør `npm install` og deploye denne bøtta ved å kjøre `sls deploy` i mappenivået du opprettet `config.yml`. 

## Setup AWS
1. Få tilgang til AWS
2. Logge inn og endre passord på nettsiden
3. kjør `aws configure` i terminalen
```
AWS Access Key ID: xxxxxxxxxxxxxxxxxxxxxxx
AWS secret Access Key: xxxxxxxxxxxxxxxxxxxxx
Default region name: eu-central-1
Default output format: json
```

## Deploy din første lambda
1. Åpne terminalen
2. Klone repoet `git clone git@github.com:knowit/Dataplattform.git` (Om kommunikasjon med github failer - legg til [ssh-key](https://docs.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account) til din github-account.) 
3. Naviger deg til /.../Dataplattform/templates/lambda
4. Kjør kommandoen `npm install` (Dette vil installere plugins til Serverless)
5. Kjør kommandoen `sls deploy`
6. Kjør kommandoen `sls invoke -f FUNCTION` (FUNCTION finner du under functions fra forrige steg)
7. Kjør kommandoen `sls remove`
PS: Dette kan faile hvis noen andre prøver å gjennomføre dette samtidig


## Kjøre tester
1. Installer pytest med kommandoen `pip install -U pytest`
2. Sørg for at virtual environment er aktivert
3. Naviger til tjenesten du ønsker å teste, f. eks `cd services/ingestion/ubwCustomerPerResource`
4. Hvis det er første gang du tester tjenesten, sørg for at alle requirements er installert ved å kjøre kommandoen `pip install -r requirements.txt` og `pip install -r requirements-test.txt`
5. Kjør kommandoen `pytest`


## Har du fortsatt problemer med å deploye dataplattform?
1. Sjekk ut [[Deploy til sandbox]]
2. Ett av problemene som kan komme hvis man bruker Mac, må du endre fra python til python3 i noen filer siden mac har innebygd python v2.7 som en midlertidig fiks. Endre filene `services/api/documentation/serverless.yml`, `services/api/fileStorageDistribution/serverless.yml`, `services/infrastructure/cognito/serverles.yml`
Søk opp `python` og endre den til `python3`. 