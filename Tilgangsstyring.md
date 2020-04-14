#Tilgangsstyring

Amazon cognito brukes for å håndtere tilgangsstyring. Amazon cognito oppretter brukere med forskjellige klareringsnivåer, dette blir gjort ved å gi brukeren en IAM-rolle. I disse rollene defineres det hvilke paths brukeren har tilgang til.
F.eks. `/data/level3/*` vil være den høyeste sikkerhetsklareringen som gir tilgang til all data i level3.
Aws ordner tilgangstyringen selv slik at API-lambdaen får samme rolle som brukeren og vil få `access denied` hvis de prøver å kjøre en querie på data de ikke har tilgang til.
