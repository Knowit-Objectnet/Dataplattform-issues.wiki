En pakke for samling av alle kommandolinjeverktøy

### Legge til en parameter i [System Manager Parameter store](https://eu-central-1.console.aws.amazon.com/systems-manager/parameters/?region=eu-central-1&tab=Table)
`dataplattform add-ssm `

### Legge til mange parametere i [System Manager Parameter store](https://eu-central-1.console.aws.amazon.com/systems-manager/parameters/?region=eu-central-1&tab=Table)

`dataplattform configure --stage {STAGE} --config-file {CONFIG_FILE}`

#### Argumenter

- `config-file`: En .yaml fil hvor konfigurasjon for Dataplattform defineres. Se [Konfigurasjonsfil for Dataplattform](https://github.com/knowit/Dataplattform-issues/wiki/Konfigurasjonsfil-for-Dataplattform)
- `stage`: Hvilket stage som skal konfigureres

### Kjøre tester lokalt

`dataplattform test --services {LIST_OF_DIRECTORIES}`

#### Argumenter

- `s, services(optional)`: en liste av services man vil kjøre tester på. Default kjøres alle tester.

### Deployment av Dataplattform

`dataplattform deploy --services {LIST_OF_DIRECTORIES} --stage {STAGE} --config-file {CONFIG_FILE}`

#### Argumenter

- `config-file (optional)`: En .yaml fil hvor konfigurasjon for Dataplattform defineres. Se [Konfigurasjonsfil for Dataplattform](https://github.com/knowit/Dataplattform-issues/wiki/Konfigurasjonsfil-for-Dataplattform). Default: `None`
- `stage (optional)`: Hvilket stage som skal konfigureres. Default: `dev`
- `services (optional)`: En liste av mapper hvor det skal søkes etter tjenester som skal deployes. Default: `.`
- `remove (optional)`: Hvis dette flagget er oppgitt vil alle de oppgitte tjenestene un-deployes fra aws i stedet for å deployes.
- `parallel (optional)`: Hvis dette flagget er oppgitt vil tjenestene deployes/un-deployes fra aws parallelt dersom mulig. Obs, ved tvungen avslutning av scriptet kan det ligge en .txt fil i tjenesten som var i ferd med å deployes/undeployes ved avslutningen. Denne kan bare slettes.
- `ignore (optional)`: En liste av services som ikke skal deployes (ignoreres). Default: ``


