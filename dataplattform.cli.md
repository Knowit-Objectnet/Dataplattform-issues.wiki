En pakke for samling av alle kommandolinjeverktøy

### Legge til en parameter i [System Manager Parameter store](https://eu-central-1.console.aws.amazon.com/systems-manager/parameters/?region=eu-central-1&tab=Table)
`dataplattform add-ssm `

### Legge til mange parametere i [System Manager Parameter store](https://eu-central-1.console.aws.amazon.com/systems-manager/parameters/?region=eu-central-1&tab=Table)

`dataplattform configure --stage {STAGE} --config-file {CONFIG_FILE}`

#### Argumenter

- `config-file`: En hierarkisk yaml-fil som inneholder alle SSM-parametere på formatet `stage -> service_name -> parameter_name`. Alle parametere skal være definert i [Wikien](https://github.com/knowit/Dataplattform-issues/wiki/Parametre-i-AWS).
- `stage`: Hvilke parametere fra config-filen som skal oppdateres.


