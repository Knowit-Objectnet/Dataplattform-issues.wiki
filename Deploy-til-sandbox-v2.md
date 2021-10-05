Denne guiden viser deg hvordan du kan deploye _alle_ tjenestene som Dataplattform bruker i din egen sandbox. 

# Lage IAM-bruker

Opprett en bruker i IAM med AdministratorAccess og konfigurer AWS-kommandolinjeverktøyet til å bruke credentials for denne brukeren. En bruker med AdministratorAccess er som regel ikke anbefalt å bruke i AWS siden det ikke følger [granting of least privilege](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#grant-least-privilege), men for denne guiden er det OK. 

