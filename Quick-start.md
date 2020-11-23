På denne siden finner du det minste du trenger for å starte å utvikle på dataplattformen

## Programvare
Det første du må gjøre er å sørge for at du har korrekt programvare lastet ned og installert

### [python 3.7](https://www.python.org/downloads/)
Dataplattform bruker Python som utviklingsspråk for all AWS kode.

### [nodejs and npm](https://www.npmjs.com/get-npm)
Du kommer også til å trenge Node.js og NPM som brukes for å installere serverless og plugins til serverless (se nedenfor).

### [serverless](https://serverless.com/framework/docs/getting-started#install-via-npm), `npm install -g serverless@latest-1`
Serverless er et verktøy for å forenkle arbeidet med å sette opp skytjenester som Azure og AWS. Prosjektet bruker **versjon 1** og det er derfor viktig at du installerer med `@latest-1` som vist. Dette vil sørge for at du har nyeste utgave av V1.

### [aws-cli](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)
AWS sin CLI må vøre installert for at Serverless skal kunne deploye AWS.

## Setup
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
2. Klone repoet `git clone git@github.com:knowit/Dataplattform-version2.git`
3. Naviger deg til /.../Dataplattform-version2/templates/lambda
4. Kjør kommandoen `npm install` - Dette vil installere plugins til Serverless
5. Kjør kommandoen `sls deploy`
6. Kjør kommandoen `sls invoke -f FUNCTION` (FUNCTION finner du under functions fra forrige steg)
7. Kjør kommandoen `sls remove`
PS: Dette kan faile hvis noen andre prøver å gjennomføre dette samtidig