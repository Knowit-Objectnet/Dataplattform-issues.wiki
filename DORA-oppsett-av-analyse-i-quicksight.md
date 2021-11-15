Per november 2021 så kan man ikke generere analyse via serverless/cloudformation uten at denne baserer seg på en eksisterende analyse med en ARN. På grunn av dette er det ikke satt opp gjennom serverless, men skal heller gjennomføres manuelt. 

### Row-Level-Security
Row level security settes ikke på selve analysen, men settes på data-settene som brukes for å opprette analysen. Dette betyr at man trenger ikke å tenke på dette når man setter opp analysen. 