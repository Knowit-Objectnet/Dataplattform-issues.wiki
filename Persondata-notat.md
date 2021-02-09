# Bakgrunn
- Mål: Lære noe og vise beste praksis (referansearkitektur) for dataplattform som støtter persondata og på sikt personsensitive data.

### Schrems II

#### Diverse linker fra Slack
- [Europarett.no seminar (20201110)](https://europarett.no/2020/11/10/apent-seminar-om-schrems-ii/)
- [(PWC) Schrems II: Hva nå med overføring av personopplysninger? (20200925)](https://www.pwc.no/no/pwc-aktuelt/schrems-ii-overfore-personopplysninger-til-usa-uten-a-bryte-loven.html?gclid=CjwKCAjwzvX7BRAeEiwAsXExo6_S4Xl-tyi4hEM1iNItqH4MbXW3tsQ1uMCQDbbVHWPUK0LJsh1HoxoCqW8QAvD_BwE&gclsrc=aw.ds)
- https://www.digi.no/artikler/dette-ma-du-vite-om-overforing-av-personopplysninger-til-utlandet-og-amerikanske-selskaper/498787?utm_source=newsletter-digidaily&utm_medium=email&utm_campaign=newsletter-2020-09-09&key=SnAPp1t8
- [Bekk - Screms II - Slutten på skyen (20201204)](https://thecloud.christmas/2020/4)

#### Riksantikvaren (via @Anders Breivik 20201206)
Vi la tolkningen fra Auth0 selv til grunn, at europeiske Auth0-data ikke overføres til USA (med noen mulige unntak som beskrevet under): [https://auth0.com/blog/schrems\-2-eu-us-privacy-shield-ruled-invalid/](https://auth0.com/blog/schrems-2-eu-us-privacy-shield-ruled-invalid/)Om man skal legge den strengeste tolkningen til grunn, at all bruk av tjenester fra amerikanske selskaper (som Auth0) eller med amerikanske selskap i eierkjeden, ville ikke bruken av Auth0 være mulig å forsvare.Riksantikvaren antar at siste ord i tolkningen der ikke er sagt, og at man inntil det gir en tydeligere konsekvens for norske offentlige virksomheter kan bruke Auth0 som planlagt.Med i vurderingene var også hvilke personopplysninger som blir registrert i Auth0, og at man tilstreber å minimere data som legger igjen der.Jeg regner med at man kommer tilbake til å vurdere dette på nytt igjen.

#### Origo
* [Digitalt Allmøte 27. januar 2019](imgs/persondata_notat/20210127-Digitalt-allmote.pdf)


#### Retningslinjer
![Konsekvensene av Schrems II - retningslinjer fra EDPB.png](imgs/persondata_notat/Konsekvensene-av-Schrems-II--retningslinjer-fra-EDPB.png)

Jeg sender dere de to veilederne som kom fra det Europeiske personvernrådet (EDPB), som avtalt:
- https://edpb.europa.eu/our-work-tools/public-consultations-art-704/2020/recommendations-012020-measures-supplement-transfer_en
- https://edpb.europa.eu/our-work-tools/our-documents/preporki/recommendations-022020-european-essential-guarantees_en

Kommentar til den første lenken:
De seks stegene man må gjennom for å håndtere konsekvensene av Schrems ll-dommen, og det er i denne veilederen de står beskrevet. I vedlegg 2 er det use cases for ulike typer overføring hvor EDPB beskriver hvilke tekniske tiltak som er å anse som tilstrekkelige og hvilke som ikke er det for å sikre personopplysningene. Vedlegget understreker at hva som er tilstrekkelig, må vurderes i hvert enkelt tilfelle, og som regel må flere, ulike typer tiltak kombineres. Veilederen er ikke uttømmende.

Kommentar til den siste lenken:
Det er krav om at man bl.a. må vurdere beskyttelsesnivået i landet personopplysningene skal overføres til. Denne veilederen tar for seg hvordan overvåkningslover skal vurderes og hvilke kriterier som vektlegges.
	
#### Foreløpig konklusjon
- Vise aktivitet og vise at vi har kontroll. 
- Mye er uklart.
- Kontaktperson i Knowit på Schrems II (rettsinformatiker) Frida Strøm Anthonisen <Frida.Anthonisen@knowit.no> (Knowit Impact)

# Implementasjon

* [Arkitektur (Miro)](https://miro.com/app/board/o9J_lXfMKb0=/)

#### Teknisk
- Sørge for at data ligger i EU og ikke flyttes
- Sikkerhet på alle nivåer (se eksempel DynamoDB)
![securing-sensitive-data-in-Amazon-DynamoDB-A.jpg](imgs/persondata_notat/securing-sensitive-data-in-Amazon-DynamoDB-A.jpg)
- Følg beste praksis og AWS-dokumentasjon på området
	- [Navigating GDPR Compliance on AWS](http://d1.awsstatic.com/whitepapers/compliance/GDPR_Compliance_on_AWS.pdf)
	- [Beste praksis S3](https://docs.aws.amazon.com/AmazonS3/latest/dev/security-best-practices.html)
	- [Beste praksis DynamoDB](https://aws.amazon.com/blogs/database/applying-best-practices-for-securing-sensitive-data-in-amazon-dynamodb/)
- Bruk av KMS-CMK i tillegg til roller/policies gir økt sikkerhet
- Se på applikasjonssikkerhet (OWSAP etc.)
- Etablere VPCer og VPC endpoints mellom tjenester.
- Etablere SecurityGroups og nettverkssikkerhet.
- Skru på DDOS-protection, Cloudtrail og vurdere verktøy som Macie etc. Se beste praksis.
- Sett "principle of least privilege" på alle utviklere og brukere
- Få opp infrastruktur som kode og CD/CI
- Få opp testmiljø med gode syntetiske testdata
- Implementerer ikke personsensitivitet nå i første omgang, men arkitekturen støtter det vha. tokenizing/pseudonymisering på sikt.
- Implementere støtte av sletting av enkelt personer/entries over alle tabeller. 

#### Links
- [Where to focus (Security, AWS, reInvent:2019)](https://aws.amazon.com/blogs/security/top-10-security-items-to-improve-in-your-aws-account/)
- [Where to focus (Security, AWS, reInvent:2020)](https://cloudacademy.com/blog/where-should-you-be-focusing-your-aws-security-efforts/)


[Klassifisering av konfidensialitet](https://docs.google.com/document/d/13_NJ-Fy6HT-q-_2zEMdMKc6YoyEtQXob0BG_ztjuGnM/edit)
* [Filstruktur i S3](https://docs.google.com/document/d/1u8COxyq89aazwhIgC1rJp4cTpNapt-mwK1ArktV3mOw/edit)
* [Bruk av KMS](https://dev.to/leehambley/using-cryptography-to-protect-pii-in-gdpr-protected-jurisdictions-29kc)

#### Organisatorisk
- #todo 
- 