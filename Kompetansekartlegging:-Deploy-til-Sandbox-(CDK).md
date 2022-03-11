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



## Nyttige sider
* [AWS Credentials Setup](https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/setup-credentials.html)
* [AWS CDK Docs](https://docs.aws.amazon.com/cdk/api/v2/)
* [AWS SDK Docs](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/)

