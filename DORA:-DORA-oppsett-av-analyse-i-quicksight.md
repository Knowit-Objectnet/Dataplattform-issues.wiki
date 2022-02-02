Per november 2021 så kan man ikke generere analyse via serverless/cloudformation uten at denne baserer seg på en eksisterende analyse med en ARN. På grunn av dette er det ikke satt opp gjennom serverless, men skal heller gjennomføres manuelt. 

## Dataset i DORA

* DeploymentFrequency-id
* DeploymentsNullValues-id

# Starte på analysen

Det første man gjør er at man går til Analyses -> New Analysis.

Fra her velger man et av de opprettede datasettene. Det har ikke noe å si hvilket man velger så lenge det er en av datasettene som tilhører DORA. Velg så Create analysis. Nå er analysen opprettet. For å legge inn de resterende datasettene så velger man edit-knappen til høyre for data-set oppe til venstre. Her kan man legge til ett og ett dataset.

## DeploymentFrequency-graf

For datasettet DeploymentFrequency-id så markerer man kun frequency under Fields List til venstre. Under fields list er det en oversikt over forskjellige graftyper. Her velger man Word Cloud. Da ender man opp med en ordsky med hvor ofte det deployes til det repoet. 

## DeploymentsNullValues-graf

Velg korrekt data-set fra nedtrekksmenyen oppe til venstre. I listen over Fields velger man date-column og deployments. Deployments skal være på y-aksen, mens dato på x-aksen. Her velger man graftypen "Vertical stacked bar chart" i menyen under Fields list.

## Filtrering. 

For de fleste brukere vil filtrering være unødvendig. Men for de brukerne som er tilknyttet mer enn et dashboard så vil det være nødvendig. For å opprette filtrering så går man på filter til venstre. Legger så til et filter på en vilkårlig visualisering. Man velger så at den skal filtreres på "partition_1". Etter filteret er laget så trykker man seg inn på filteret igjen. Øverst på innstillingene til filteret kan man velge "Applied to". Her oppdaterer man den så til "All applicable visuals"

### Row-Level-Security
Row level security settes ikke på selve analysen, men settes på data-settene som brukes for å opprette analysen. Dette betyr at man trenger ikke å tenke på dette når man setter opp analysen. 

## Bilde av nåværende dashboard oppsett:

![](https://github.com/knowit/Dataplattform-issues/blob/master/images/dashboard.png?raw=true)