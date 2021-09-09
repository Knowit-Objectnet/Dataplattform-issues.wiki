# Om behandling av persondata
Dataplattformen er designet med flere tilgangsnivåer tilpasset for sensitiviteten av data, som et ledd i innbygd personvern. Men ved innføring av persondata ble det ikke gjort nye arkitektur-vurderinger med hensyn på sletting og kryptering. Dataene ble ikke lagret kryptert og vi har lagret data over tid, uten å ha noen mekanisme for å slette data om personer som hadde sluttet. Det var også innført versjonering av dataene, som ikke ble tatt hensyn til, så gamle versjoner av dataene var mulige å oppdrive selv etter tilsynelatende sletting.

Teamet jobber med en mer langsiktig plan for hvordan bedre behandle persondata, også personsensitive data, men som midlertidig grep har vi slettet all gammel data og holder på å innføre kryptering og automatisering av sletting av persondata, slik at persondata ikke blir lagret i mer enn en uke. 

Vi jobber også for å få på plass en bedre organisatorisk struktur for å kunne skille på hvilke data utviklere skal kunne jobbe med og hvilke som kun er for administratorer/driftere.

# Arkitektur for sensitive data
Starten på en implementering av sensitive data gjøres i [#481](https://github.com/knowit/Dataplattform-issues/issues/481).

(Arkitektur fra 9. September 2021)
![Sensitive data i dataplattform](https://user-images.githubusercontent.com/58101/132653853-521b3abc-d2ce-4f76-87ff-4bf63ae7b6ab.jpg)

Se [Miro-board](https://miro.com/app/board/o9J_lyfYNjg=/) for oppdatert arkitektur.

Overordnet har vi valgt å lage en Proof-of-concept med KMS-kryptering. En egen KMS-nøkkel som er koblet til en gruppe i IAM, alle tjenester vi benytter skal da kunne automatisk dekryptere data.

### Styrker
* Enkel implementasjon. AWS tar seg av all kryptering/dekryptering.
* Rot-brukere (og andre) kan ha tilgang til data ved å endre IAM-grupper, dette løses vha. CloudTrail og audit på eventuelle endringer og må følges opp.

### Svakheter
* Utfordringer for debug av kode/data i produksjon, da dataplattform-utviklere/drift ikke har tilgang til dekrypterte data i s3.
* Har ingen umiddelbar enkel støtte for sletting av data (personsensitivitet).

## Filstruktur for sensitive data
Sensitive data vil ligge under /level4/*. Alle data her er kryptert med KMS. Se også [[Filstruktur]]

## Hvordan kan vi sikre at drift/dataplattform-utviklere ikke har tilgang til data?


# TODO
- [ ] Sletting av data
- [ ] Rutiner for on/off-boarding av team-medlemmer
- [ ] ...

# Andre lenker
* [AWS KMS Best practices](https://d0.awsstatic.com/whitepapers/aws-kms-best-practices.pdf)
* [AWS Podcast om KMS](https://aws.amazon.com/podcasts/248-security-and-compliance-gdpr-special-1-aws-key-management-service/)
* [aCloud Guru lecture on KMS from Certified Security Speciality (requires an account)](https://learn.acloud.guru/course/aws-certified-security-specialty/learn/e0bc9c6d-c68b[…]0a44-5591e5b041cc/ca4866cb-7b70-33fb-d0c2-108287d5189d/watch)


