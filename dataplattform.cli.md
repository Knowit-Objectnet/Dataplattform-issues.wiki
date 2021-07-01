En pakke for samling av alle kommandolinjeverktøy

### Legge til en parameter i [System Manager Parameter store](https://eu-central-1.console.aws.amazon.com/systems-manager/parameters/?region=eu-central-1&tab=Table)
`dataplattform add-ssm `

### Legge til mange parametere i [System Manager Parameter store](https://eu-central-1.console.aws.amazon.com/systems-manager/parameters/?region=eu-central-1&tab=Table)

`dataplattform configure --stage {STAGE} --config-file {CONFIG_FILE}`

#### Argumenter

- `config-file`: En hierarkisk yaml-fil som inneholder alle SSM-parametere på formatet `stage -> service -> parameter_name`
- `stage`: Hvilke parametere fra config-filen som skal oppdateres.


