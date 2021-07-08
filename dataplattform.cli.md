En pakke for samling av alle kommandolinjeverktøy

### Legge til en parameter i [System Manager Parameter store](https://eu-central-1.console.aws.amazon.com/systems-manager/parameters/?region=eu-central-1&tab=Table)
`dataplattform add-ssm `

### Legge til mange parametere i [System Manager Parameter store](https://eu-central-1.console.aws.amazon.com/systems-manager/parameters/?region=eu-central-1&tab=Table)

`dataplattform configure --stage {STAGE} --config-file {CONFIG_FILE}`

#### Argumenter

- `config-file`: En .yaml fil hvor konfigurasjon for Dataplattform defineres. Se [Konfigurasjonsfil for Dataplattform](https://github.com/knowit/Dataplattform-issues/wiki/Konfigurasjonsfil-for-Dataplattform)
- `stage`: Hvilket stage som skal konfigureres

### Deployment av Dataplattform

`dataplattform deploy --services {LIST_OF_DIRECTORIES} --stage {STAGE} --config-file {CONFIG_FILE} --aws-profile {AWS_PROFILE}`

OBS: Parameteren `aws-profile` virker foreløpig kun for deployment, og ikke for konfigurasjon av SSM-parametere. Derfor er det ikke anbefalt å bruke parameterene `config-file` og `aws-profile` samtidig

#### Argumenter

- `config-file (optional)`: En .yaml fil hvor konfigurasjon for Dataplattform defineres. Se [Konfigurasjonsfil for Dataplattform](https://github.com/knowit/Dataplattform-issues/wiki/Konfigurasjonsfil-for-Dataplattform). Default: `None`
- `stage (optional)`: Hvilket stage som skal konfigureres. Default: `dev`
- `services (optional)`: En liste av mapper hvor det skal søkes etter tjenester som skal deployes. Default: `.`
- `aws-profile (optional)`: Hvis du har konfigurert serverless med en navngitt aws-profil kan du oppgi navnet på denne her. Default: `None`
- `remove (optional)`: Hvis dette flagget er oppgitt vil alle de oppgitte tjenestene un-deployes fra aws i stedet for å deployes.




