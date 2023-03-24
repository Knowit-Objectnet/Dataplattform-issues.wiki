Dette er ment som en guide for (selv-)onboarding av nye utviklere på Kompetansekartlegging.

## Tilganger
1. Spør i #drift-kanalen på Slack om:
* AWS-sandbox for å utvikle på Kompetansekartlegging (sandboxer gjør at hver utvikler kan utforske og teste uten å overskrive hverandre)
* Tilgang til Kompetansekartleggings AWS dev-miljø (kompetansekartlegging-dev-b)
* Å bli lagt til i [Knowit-organisasjonen](https://github.com/knowit) på GitHub (dersom du ikke allerede er medlem)

2. Spør team-lead om tilgang til "kompetansekartlegging-developers"-teamet på GitHub.

Du skal da ha tilgang til 
AWS-kontoene (sandbox og dev) blir tilgjengelig på https://kion.awsapps.com/start#/.

#### Github
Tilgang til "kompetansekartlegging-developers"-teamet på GitHub. Følg denne [guiden](https://docs.github.com/en/enterprise-server@3.0/organizations/organizing-members-into-teams/adding-organization-members-to-a-team) for å legge de til i teamet. Du trenger å vite github-brukernavn.
Dersom du ikke finner brukeren i github-organisasjonen når du søker de opp må du eller utvilkeren spørre i #drift om å legges til [knowit-org](https://github.com/knowit) på GitHub.


Det nye medlemmet burde da ha tilgang til [kanban-boardet på GitHub Projects](https://github.com/orgs/knowit/projects/11) og [wiki på Dataplattform-issues](https://github.com/knowit/Dataplattform-issues).


## AWS
Når tilgang til sandbox er i boks kan man følge [Deploy til sandbox guiden](https://github.com/knowit/Dataplattform-issues/wiki/Dataplattform:-Deploy-til-sandbox). Når man slutter i dataplattform og går over i andre prosjekter blir sandboxen slettet etter 30 dager passivitet. Meld til drift om det er behov for å beholde den lenger.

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

## TODO/Hjelp!
Dataplatform vs Kompetansekartlegging:

* Man trenger Docker for å deploye hele applikasjonen til AWS. Installerings-info ligger i [Dataplatform guide](https://github.com/knowit/Dataplattform-issues/wiki/Dataplattform:-Deploy-til-sandbox)
* For å slippe å oppdatere AWS miljøvariabler hver gang session token utgår, kan man opprette en IAM user med (f.eks.) Administrator Access i AWS-konsollen, og lage access key. NB: Ikke gjør dette i prod-miljøer!