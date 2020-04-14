# Arkitektur-v2.0

<img src="imgs/arkitektur/v2.0.jpg">

## Dataflyt
Dataen kommer inn fra toppen, enten fra IoT-devices, webhooks, eller pollers. Pollerne blir trigget gjevnlig av AWS-Cloudwatch. Disse lagrer rådataen i S3 før de behandler den og lagrer den strukturert i S3. Dette gjøres for å forsatt lagre dataen selvom det skjer en feil i prosesseringen. Etter at dataen er prosessert så er den tilgjenglig fra APIet som bruker AWS-Athena for å kjøre spørringer på dataen som om det skulle vært en SQL-database. For å få tilgang til APIet så må brukeren gjennom AWS-Cognito som gir brukeren rettigheter til å se forskjellig data.