Per november 2021 så kan man ikke generere analyse via serverless/cloudformation uten at denne baserer seg på en eksisterende analyse med en ARN. På grunn av dette er det ikke satt opp gjennom serverless, men skal heller gjennomføres manuelt. 

## Dataset i DORA 

* DeploymentFrequency-id
* DeploymentsNullValues-id

# Starte på analysen

Det første man gjør er at man går til Analyses -> New Analysis.

Fra her velger man et av de opprettede datasettene. Det har ikke noe å si hvilket man velger så lenge det er en av datasettene som tilhører DORA. Velg så Create analysis.

### Row-Level-Security
Row level security settes ikke på selve analysen, men settes på data-settene som brukes for å opprette analysen. Dette betyr at man trenger ikke å tenke på dette når man setter opp analysen. 