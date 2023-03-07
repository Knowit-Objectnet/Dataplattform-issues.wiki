Dette er ment som en guide for onboarding av nye utviklere på Kompetansekartlegging. Informasjonen er i hovedsak til techleads/teamleads/utviklere på prosjektet som skal onboarde nye medarbeidere.


## Tilganger
### Ting som må ordnes av drift (#drift)
#### AWS Sandbox
* Egen sandbox for å utvikle på Kompetansekartlegging.
   * Det er ønskelig at vi forsøker å ha egne dedikerte sandbox-miljøer for alle utviklerne for utforskning og testing. Etter man har fått en slik kan man følge
[Deploy til sandbox guiden](https://github.com/knowit/Dataplattform-issues/wiki/Dataplattform:-Deploy-til-sandbox).
Når man slutter i dataplattform og går over i andre prosjekter blir sandboxen din slettet etter 30 dager passivitet. Meld til drift om det er behov for å beholde den lenger.
* Tilgang til develop-miljøet (kompetansekartlegging-dev-b).


Sandboxene er da tilgjengelig på https://kion.awsapps.com/start#/


### Ting som kan ordnes av eksisterende medlem
#### Github
Tilgang til "kompetansekartlegging-developers"-teamet på GitHub. Følg denne [guiden](https://docs.github.com/en/enterprise-server@3.0/organizations/organizing-members-into-teams/adding-organization-members-to-a-team) for å legge de til i teamet. Du trenger å vite github-brukernavn.
Dersom du ikke finner brukeren i github-organisasjonen når du søker de opp må du eller utvilkeren spørre i #drift om å legges til [knowit-org](https://github.com/knowit) på GitHub.


Det nye medlemmet burde da ha tilgang til [kanban-boardet på GitHub Projects](https://github.com/orgs/knowit/projects/11) og [wiki på Dataplattform-issues](https://github.com/knowit/Dataplattform-issues).


## AWS
Etter sanboxer er satt opp kan også være nyttig å gjøre den nye brukeren kjent med AWS gjennom https://kion.awsapps.com/start#/ om det trengs.
* AWS Cognito
* AWS S3
* AWS CloudFormation
* AWS IAM (erstatter AWS SSO)


## Deploy
Følg guiden her: [Deploy til sandbox](https://github.com/knowit/Dataplattform-issues/wiki/Kompetansekartlegging:-Deploy-til-Sandbox-(CDK))

## Kommunikasjon
* #kompetansekartlegging-developers

## TODO/Hjelp!
Dataplatform vs Kompetansekartlegging:

* Det kan hende docker må bli installert som ikke er nevnt for Kompetansekartlegging, men er i [Dataplatform guide](https://github.com/knowit/Dataplattform-issues/wiki/Dataplattform:-Deploy-til-sandbox)
* Det samme gjelder oppretting av bruker med Administrator Access i AWS IAM slik man slipper å sette inn AWS environment variables hver gang session token utgår. 