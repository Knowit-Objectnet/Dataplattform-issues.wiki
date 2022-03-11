## Krav
For å kjøre kompetansekartlegging, er man nødt til å ha [npm](https://nodejs.org/en/) installert. \
Man er også nødt til å ha [AWS CLI](https://aws.amazon.com/cli/) og [CDK](https://docs.aws.amazon.com/cdk/v2/guide/work-with.html#work-with-prerequisites) installert.

## Forhåndssteg
Konfigurer en aws profil ved hjelp av AWS CLI-et som er knyttet opp mot sandbox-kontoen din. \
Dette gjøres ved `aws configure --profile {profilnavn}` 

Når man har konfigurert en AWS konto ved hjelp av AWS CLI-et, kan man bruke `export AWS_PROFILE={profilnavn}` for å si til CDK og AWS SDK at dette er kontoen du ønsker å bruke under denne sesjonen.\
Dersom man ikke bruker `export` kommandoen, vil CDK og AWS SDK bruke default profilen fra AWS CLI.

I Windows er kommandoen `set AWS_PROFILE={profilnavn}` istedet for `export`


## Backend Deploy
### Install script
Før man deployer Backend til AWS kontoen, er man nødt til å installere NPM pakkene til prosjektet. Det er flere nested NPM prosjekter som trenger at man installerer pakkene (Alle lambda funksjonene i backenden, for eksempel, har hver sine pakker). \
For å gjøre denne prosessen enklere, har vi inkludert et script i Root-mappen kalt "install.sh". Dersom man kjører dette scriptet via kommandoen `./install.sh`, vil den gå gjennom hver mappe og kjøre `npm install`.\
Dersom man ikke har lyst til å kjøre scriptet, må man kjøre `npm install` i mappene:
* frontend
* frontend-cdk
* cdk
* backend/functions/* (Altså hver under mappe i backend/functions)
* backend/presignup

### Deploy steg
1. Gjør `export AWS_PROFILE={profilnavn}` for å velge korrekt AWS konto
1. Kjør `cd cdk` for å bytte til Backend-mappen
1. Kjør `cdk bootstrap` første gangen man deployer, for å installere CDK Toolkit på AWS kontoen.
1. Åpne cdk.json og endre DEVELOPMENT_ENV til "dev" under context, og ENV til f.eks. "kstambox". (ENV burde være unikt, siden Cognito krever unike domenenavn)
1. Lag en fil kalt cdk.context.json, og legg til et felt kalt GOOGLE_ID, GOOGLE_SECRET og AZURE. \
GOOGLE_ID og GOOGLE_SECRET er henholdsvis Google App Id og Google App Secret fra Google Cloud Platform, og brukes til å sette føderert innlogging med google. \
AZURE er metadatalenken til AzureAD for føderert innlogging.
Tom cdk.context.json fil:
```
{
    "GOOGLE_ID": "",
    "GOOGLE_SECRET": "",
    "AZURE": ""
}
```
1. Kjør `npm run deploy` (Alternativt kan man bruke scriptet "deploybackend.sh" via `./deploybackend.sh`)
1. Kjør `npm run codegen` for å generere GraphQL Scriptet som blir brukt i frontend (Dette trengs ikke å gjøre hver gang, bare hvis man har endret på GraphQL schema-et)

Alternativt kan man kjøre `./deploybackend.sh full` i hovedmappen. Da kjøres både `npm run deploy` og `npm run codegen`.

## Nyttige sider
* [AWS Credentials Setup](https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/setup-credentials.html)
* [AWS CDK Docs](https://docs.aws.amazon.com/cdk/api/v2/)
* [AWS SDK Docs](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/)

