## Legge til en ny organisasjon i Produksjonsmiljøet.

Man trenger at en konto med superadmin rettigheter (en cognito bruker som tilhører "admin" gruppen) går til "Rediger Organisasjoner" siden.
Her trykker han "Legg til organisasjon" knappen.
### Attributtene til organisasjoner
* Navn-attributten er det navnet som blir synlig på nettsiden (F.eks. i topp-baren)
* ID-attributten er DynamoDB indeksen til organisasjonen. I neste steg må man lage cognito grupper basert på denne ID-en.
* Identifier Attribute er attributten som kommer med når brukeren logger inn første gang. Denne blir brukt av PreSignUp trigger for å koble nye kontoer opp mot organisasjonen.\ 
Denne kan enten være navnet på en provider i Cognito (Eksempel: "Google" for Knowit objectnet) eller et navn-verdi som kommer fra den fødererte id-provideren (Eksempel: "Knowit Experience Bergen" fra AzureAD-provideren til Knowit). \

## Manuell Cognito steg
Etter at en super-admin har lagt til organisasjonen på "Rediger organisasjon" siden, er man nødt til å gå til Cognito i AWS konsollet. \
I User-poolet legger man så til 3 grupper.
1. {id-attributten}
2. {id-attributten}0admin
3. {id-attributten}0groupLeader

Måten applikasjonen skiller på forskjellige organisasjoner, er ved å hente ut data og brukere som er knyttet opp mot disse cognito-gruppene.

Når organisasjonen er blitt lagt til via "Rediger organisasjoner" siden, og gruppene er blitt laget i Cognito, er det mulig for medlemmer av organisasjonen å ta i bruk Kompetansekartlegging