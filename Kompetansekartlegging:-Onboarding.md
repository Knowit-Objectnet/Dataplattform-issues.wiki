Dette er ment som en guide for onboarding av nye utviklere på Kompetansekartlegging. Informasjonen er i hovedsak til techleads/teamleads/utviklere på prosjektet som skal onboarde nye medarbeidere.

## Tilganger
### Ting som må ordnes av drift (#drift)
* Egen AWS-sandbox for å utvikle på Kompetansekartlegging.
   * Det er ønskelig at vi forsøker å ha egne dedikerte sandbox-miljøer for alle utviklerne for utforskning og testing.
* Tilgang til dev-miljøet i AWS (kompetansekartlegging-dev-b).

### Ting som kan ordnes av eksisterende medlem
Tilgang til "kompetansekartlegging-developers"-teamet på GitHub. Følg denne [guiden](https://docs.github.com/en/enterprise-server@3.0/organizations/organizing-members-into-teams/adding-organization-members-to-a-team) for å legge de til i teamet. Du trenger å vite github-brukernavn.
Dersom du ikke finner brukeren i github-organisasjonen når du søker de opp må du eller utvilkeren spørre i #drift om å legges til [knowit-org](https://github.com/knowit) på GitHub.


Det nye medlemmet burde da ha tilgang til [kanban-boardet på GitHub Projects](https://github.com/orgs/knowit/projects/11) og [wiki på Dataplattform-issues](https://github.com/knowit/Dataplattform-issues).


## AWS
Sandbox og dev-miljø dukker opp på https://kion.awsapps.com/start#/ når tilgang er i orden.

Sandbox-en slettes etter 30 dager passivitet, meld fra til drift om det er behov for å beholde den lenger.

Da kan man følge [Deploy til sandbox guiden](https://github.com/knowit/Dataplattform-issues/wiki/Dataplattform:-Deploy-til-sandbox).

AWS-ressurser det kan være nyttig å bli kjent med etter deploy er:
* AWS Cognito
* AWS S3
* AWS CloudFormation
* AWS IAM (erstatter AWS SSO)


## Deploy
Følg guiden her: [Deploy til sandbox](https://github.com/knowit/Dataplattform-issues/wiki/Kompetansekartlegging:-Deploy-til-Sandbox-(CDK))

## Slack-kanaler
* #kompetansekartlegging-developers
* #kompetansekartlegging-deployments

## Nyttige lenker
* Arkitektur: https://miro.com/app/board/o9J_lulC7Es=/?invite_link_id=939064822548
* Project board: https://github.com/orgs/knowit/projects/11/views/1

## TODO/Hjelp!
Dataplatform vs Kompetansekartlegging:

* Man trenger Docker for å deploye hele applikasjonen til AWS. Installerings-info ligger i [Dataplatform guide](https://github.com/knowit/Dataplattform-issues/wiki/Dataplattform:-Deploy-til-sandbox).
* For å slippe å oppdatere AWS miljøvariabler hver gang session token utgår, kan man opprette en IAM user med (f.eks.) Administrator Access i AWS-konsollen, og lage access key. NB: Ikke gjør dette i prod-miljøer!