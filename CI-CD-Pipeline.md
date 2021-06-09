## Hvorfor trenger vi en CI/CD pipeline?

Kort fortalt er en CI/CD pipeline en prosess som automatiserer oppgaver som testing og deployment, slik at utviklere kun skal trenge å forholde seg til selve utviklingsarbeidet. Hensikten er ikke bare å spare utviklerne for arbeid, men også skape trygghet i arbeidsprosessen.



Ved manuell deployment er det ingen ting som forhindrer menneskelige feil, og det er fort gjort å produksjonssette utestet kode. En automatisk prosess for deployment kan sørge for at kode kun deployes dersom alle tester er kjørt.


Uten en automatisk prosess for testing må utviklere selv huske på å kjøre tester lokalt på sin egen maskin før deployment. Dette er ikke bare tidkrevende, men også lite trygt da det er fort gjort å glemme eller hoppe over. I tillegg har enhver utvikler forskjellig kjøremiljø på sin egen maskin, som gjør at tester kan gi forskjellig resultat avhengig av hvem som kjører den. En automatisk testprosess kan sørge for at all kode blir testet, og at testene alltid blir kjørt med samme kjøremiljø.





## Modell og implementasjon

CI/CD flyten til Dataplattform er implementert ved bruk av Github Actions som konfigureres til å kjøre automatisk ved Github events slik som pull-requests og merge. Så denne måten kan testing og deployment skje automatisk i skyen når nye endringer legges inn.


Tjenester kan testes på fire forskjellige måter:
1. Lint
2. Unit test
3. Ende-til-ende (E2E) testing
4. Manuelle tester

Når vi automatiserer disse testene følger vi "test-pyramiden", hvor tester med lav kostnad kjøres først og ofte, mens tester med høyere kostnad kjøres sjeldnere, og kun dersom de billige testene ikke feiler.


![Test pyramid](imgs/cicd/test-triangle.png)


Flyten er implementert på følgende måte:

- Alle pull-requests til `develop` gjennomgår Lint og Unit test. For at merge skal være mulig må ingen av disse testene feile.
- Alle endringer som merges inn i `develop` blir deployet til utviklingsmiljøet i AWS. 
- Alle pull-requests til `master` gjennomgår Lint og Unit test. Dersom ingen av disse feiler vil endringene bli deployet til testmiljøet i AWS, og deretter kjøres E2E-tester på tjenestene i testmiljøet. For at merge skal være mulig må ingen av disse testene feile.
- Alle endringer som merges inn i `master` blir deployet til produksjonsmiljøet i AWS.

![CDCD pipeline 1](imgs/cicd/cicd1.png)


### Ny feature eller fix

![CICD pipeline 2](imgs/cicd/cicd2.png)


### Produksjonssetting

![CICD pipeline 3](imgs/cicd/cicd2.png)

