# Hva er DORA?

DORA står for DevOps Research and Assessment og er et prosjekt fra Google som bruker data fra github/jira/etc for å måle hvordan utviklerteamet gjennomfører utviklingen basert på fire forskjellige metrikker: 
  * ** Deployment Frequency:** Hvor ofte er det deployments til produksjon?
  * ** Lead Time for Changes:** Hvor lang tid tar det før en commit ender opp i produksjon
  * ** Change Failure Rate ** Hvor stor prosent av deployments skaper en feil i produksjon
  * ** Time to Restore Service ** Hvor lang tid brukes det på å fikse en feil som oppstår i produksjon

Google har sluppet sin implementasjon av dette med bruk av GCP, som man kan finne [her](https://github.com/GoogleCloudPlatform/fourkeys).

# Dataplattform sin implementasjon av Four Keys/DORA

Vi implementerer Four Keys inn i dataplattformen. Siden dette betyr at flere andre utviklerteam sin data skal inn i vår plattform er det en viktig regel for implementasjonen av løsningen. Det må skapes en sikkerhet for utviklerteamene som vi henter data fra at vi som utviklere av dataplattform ikke har tilgang til å se deres data. For å gjennomføre dette innføres level 4 sikkerhet i dataplattform.

## Level 4

Dette er sensitiv data som krever et ekstra nivå beskyttelse. Denne skal ikke kun beskyttes mot at personer fra utsiden ikke skal kunne lese den, men også at utviklere og andre med AWS-tilgang ikke skal ha muligheten til å lese den. Dette gjennomføres i Dataplattform med bruk av AWS Key Management Service(KMS). Her kan det skapes nøkler for å kryptere dataen server-side. 

### Tilgangstyring

Tilgangstyring via roller i IAM er sentralt for å få dette til å fungere på en god måte. Her er det viktig å være obs på at noen roller vil overstyre rolletilgangen satt i selve nøklene. F.eks. vil en bruker med rollen "Admin" alltid ha tilgang til alt innhold som er beskyttet av KMS nøkler selv om det ikke er gitt eksplisitt tilgang til nøkkelen for denne brukeren. 

For selve nøkkelen er det kun root-brukeren som er gitt eksplisitt tilgang til nøkkelen. Dette er for en ekstra sikkerhet. Det må da være klart for root at de ikke skal inn på visse mapper. Tiltak mtp. dette beskrives i [her](#kontroll-på-at-brukere-med-tilgang-ikke-misbruker-tilgangen.)

Ellers gis ikke tilgang til nøkkelen til enkeltbrukere. Den gis kun til forskjellige AWS services, f.eks. IngestLambdaen for DORA for at disse tjenestene skal kunne kryptere og dekryptere som nødvendig. Poenget med dette oppsettet er for å minimere nødvendigheten av ekstra koding i lambdaene eller andre tjenester. Dette vil gjøre at vi på sikt kan putte inn eksisterende arkitektur i level 4 hvis nødvendig, uten å endre på annet enn serverless-konfigurasjonen. 

### Kontroll på at brukere med tilgang ikke misbruker tilgangen. 

Som nevnt tidligere så vil det til en grad være nødvendig at noen brukere har tilgang til dataen. Rett og slett for å kunne utøve resten av rollene de må utøve på AWS. Dette betyr at vi må operere med en grad av tillit til at disse brukerne ikke går inn og ser på data de ikke skal se på. 

Samtidig er det viktig for kunder/brukere av DORA eller annet som skal inn i level-4 at vi har kontroll på om noen faktisk går inn og ser på dataen deres. For å kunne tilby denne graden av sikkerhet for dem så brukes CloudTrail. CloudTrail brukes for å logge og monitorere brukeraktivitet på AWS. Dette vil gi oss oversikt om noen går inn på data de ikke skal se på. (DETTE ER IKKE SATT OPP P.D.D)

F