# Lessons learned
* Som utvikler vil det være nødvendig å deployere tjenester til dev miljøet og til prod miljøet. For kunne konfigurere to profiler fra kommandolinjen må man bruke følgende kommando i AWS CLI

`aws configure --profile account1`

`aws configure --profile account2`

Man må også konfigurere serverless filene til å kunne[ bruke ulike profiler](https://serverless-stack.com/chapters/configure-multiple-aws-profiles.html). Det er også mulig at man kun skal ha mulighet til å deploye til produksjonsmiljøet ved å bruke f.eks github actions. 
* Parametre fra SSM må flyttes manuelt til produksjonsmiljøet. Det går an å undersøke om vi kan bruke en sentralisert secret manager som gjør at vi slipper å lagre secrets og andre environment variable flere steder. 
* For å få til automatisk test av deployment og invokation i skyen for webhooks-lambdas må man konfigurere test events, disse vil ofte avhenge av secrets fra SSM for å lage signerte events. Det går an å undersøke om vi kan lage test-events som ikke ligger i github, eller som kan lagres på en eller annen måte. 
* Deployment-bucket for alle lambda-tjenestene er ikke lagret som infrastukturkode, [issue](https://github.com/knowit/Dataplattform-issues/issues/391)
* Pinning av pakker bør ikke gjøres ev. må man ha en rutine for å oppgradere pakkene [issue](https://github.com/knowit/Dataplattform-issues/issues/393)
* Deployment av nytt miljø bør skje i infrastrukturkode og i følgende rekkefølge: layers -> infrastruktur -> services
* Må finne ut hvordan vi skal bruke github-actions for automatisk deploy
* Åpne spørsmål er om vi skal ha en master-branch som går til prod eller dev og om vi i så fall skal ha en feature-branch som går til dev?
