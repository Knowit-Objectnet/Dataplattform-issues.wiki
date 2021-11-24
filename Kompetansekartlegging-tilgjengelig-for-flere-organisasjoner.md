# Bakgrunn
Vi ønsker å bredde ut bruken av kompetansekartleggingen i Knowit. Spesielt Experience Bergen er interessert, men også flere. Dessuten kan dette på sikt være aktuelt for våre kunder enten som en ekstraservice i et partnerskap eller lisenssalg. Vi har satt oss som [mål at produktet skal brukes av flere enn Objectnet internt](https://okr.knowit.no/verktoy-for-digital-transformasjon/).

I første omgang ønsker vi endre løsningen så Knowit Experience Bergen kan logge seg på via Azure AD og ha sitt eget oppsett med egen kompetansekartlegging. Vi skal beholde Objectnet sine data (og evt. pålogging, selv om Objectnet også kan logge på med AD hvis nødvendig). De forskjellige selskapene skal ikke kunne se andres data.

## Arkitektur
Dagens arkitektur for løsningen er beskrevet her:

[[/imgs/arkitektur/kompetansekartlegging-gui.png]]

## Behov for endringer (overordnet)
* Integrasjon mot Azure AD. Her må drift involveres for riktige rettigheter mot konsern-AD. Foreløpig implementerer vi manuelt, men på sikt ønsker vi oss mulighet til å dynamisk kunne legge på flere Azure ADer eller andre autentiseringskilder. Hvilken organisasjon du tilhører eksisterer i AD i dag og brukes som utgangspunkt.
* Bygge ut datamodellen slik at vi kan ha støtte for flere organisasjoner med sine egne kompetanseområder.
* Søtte ny datamodell med RBAC, slik at medlemmer av en organisasjon ikke ser andre organisasjoners data.

2. Mulighet til å ha flere organisasjoner

### Avklaringer
* Finnes nærmeste leder i AD og er det noe vi kan bruke direkte som gruppeleder? Hvordan påvirker det andre organisasjoner enn Objectnet?

# Relevante lenker

* [Github kompetansekartlegging-gui](https://github.com/knowit/kompetansekartlegging-gui/)
* [Objective Key Results](https://okr.knowit.no/verktoy-for-digital-transformasjon/)
* [Kompetansekartleggings-gui arkitektur Miro-board](https://miro.com/app/board/o9J_lulC7Es=/?invite_link_id=53065211792)
