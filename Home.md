Velkommen til Dataplattform wiki!
Dette er en wiki som inneholder informasjon om flere forskjellige prosjekter under Dataplattform-prosjekt paraplyen. 
- Dataplattform 
  * En dataplattform skrevet i python ved bruk av Serverless-framework og AWS komponenter
- Folk webapp 
  * En SPA hosted i AWS som bruker Dataplattforms API som kilde
- Kompetansekartleggings app 
  * En web-applikasjon som samler inn ansattes svar på en kompetansekartlegging. CDK er brukt for backend og React for frontend. Web-applikasjonen er tilbudt mange av Objectnet sine søsterselskaper, slik at de også kan kartlegge egen kompetanse.
- DORA 
  * En AWS implementasjon av [Four Keys Metrics](https://github.com/GoogleCloudPlatform/fourkeys) for at team kan måle seg selv
- Teknologitradar app
  * En visualisering av av teknologi trender og Objectnet.fagledelses vurdering av disse verktøy, metoder ol. [Teknologiradar](https://teknologiradar-objectnet.knowit.no/index.html)
- OKR-tracker
  * Et GCP implementert prosjekt med master hos Oslo Kommune hvor vi har lastet ned en kopi. [okr.knowit.no]
- SneppySence
  * En Iot-dings som vi setter sammen og som kan utplasseres som flere enheter for å måle noen parametre som lys, lyd, luftkvalitet, temeratur, mm. Leverer dataene til AWS-skyen, for mulig videre behandling.


## Onboarding rekkefølge for Dataplattform Python Backend
I forbindelse med onboarding bør man velge ut en av enten dataplattform eller en av appene som start for onboarding. Man trenger ikke både dataplattform og en eller flere apper for å kjøre i sandboks.
* [[Dataplattform: Onboarding Dataplattform Python Backend]]
* [[Dataplattform: Quick start]]
* [[Dataplattform: Tjenester og sammenhenger]]
* [[Dataplattform: Arkitektur]]
* [Folk.knowit.no](https://github.com/knowit/Dataplattform-issues/wiki/Folk-webapp:-Authorization-to-Dev-Environment)
* [Kompetanse.knowit.no](https://github.com/knowit/Dataplattform-issues/wiki/Kompetansekartlegging:-Deploy-til-Sandbox-(CDK))
* [Worklog](https://github.com/knowit/Dataplattform-issues/projects/5)
* [Backlog](https://github.com/knowit/Dataplattform-issues/projects/6)

## Offboarding
Her er de aktiviteter som skal utføres før man er ferdig i DataPlattForm prosjektet og starter i nytt prosjekt [Offboarding](https://github.com/knowit/Dataplattform-issues/wiki/Felles:-Off-boarding-fra-Dataplattform-prosjekt).
### Miljøer
Vi har to forskjellige miljøer.
* Prod
* Dev

Dev er på en AWS-account, mens Prod er på en account der ikke alle utviklerne har tilgang til og som blir deployet ved en merge til master på github. Det har ikke vært prioritert å lage et test-miljø. 


### Repoer
* [Dataplattform](https://github.com/knowit/Dataplattform)
* [Dataplattform-GSuite-Addon](https://github.com/knowit/Dataplattform-GSuite-Addon)
* [Knowit Folk](https://github.com/knowit/folk-webapp)
* [Kompetansekartlegging Google Sheet](https://github.com/knowit/kompetansekartlegging)
* [Kompetansekartlegging App](https://github.com/knowit/kompetansekartlegging-app)
* [OKR-Tracer](https://github.com/knowit/okr-tracker)
* [Teknologiradar](https://github.com/knowit/teknologiradar)
* [SnappySence](https://github.com/knowit/snappysense)


### Nyttige linker og AWS ressurser
Dersom du ikke har vært borti AWS før anbefales det å gjøre litt egenstudie for å skjønne hva de ulike tjenestene gjør.
Det er nyttig å lage seg en konto på f.eks [ACloudGuru](https://acloudguru.com/). 
Abonnement kan dekkes av Knowit, føres som utlegg. Der er det oppdatert og god informasjon om de ulike AWS tjenestene vi bruker:
AWS Lambda, SNS, SQS, S3, Cognito, etc.
* [Basic aws-resources overview](https://www.youtube.com/watch?v=TkT4iFRkaZk)
* [Serverless doc](https://serverless.com/framework/docs/providers/aws/guide/serverless.yml/)
* [AWS Cloudformation doc](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html)
* [Hello world for aws-lambda serverless](https://github.com/knowit/Dataplattform-version2/blob/master/templates/lambda/serverless.yml)
* [Boto3 reference documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/index.html)