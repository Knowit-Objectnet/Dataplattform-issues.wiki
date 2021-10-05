Denne guiden viser deg hvordan du kan deploye _alle_ tjenestene som Dataplattform bruker i din egen sandbox. 

# Lage IAM-bruker

Opprett en bruker i IAM med _programmatic access_ og AdministratorAccess og konfigurer AWS-kommandolinjeverktøyet til å bruke credentials for denne brukeren. En bruker med AdministratorAccess er som regel ikke anbefalt å bruke i AWS siden det ikke følger [granting of least privilege](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#grant-least-privilege), men for denne guiden er det OK. 

Har du ikke opprettet en bruker før i IAM kan du lese om dette [her](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html#id_users_create_console), og du kan finne ut hvordan du konfigurerer kommandolinjeverktøyet [her](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-config). 

