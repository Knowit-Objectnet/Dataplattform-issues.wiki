
## Kommando

Før du skal deploye Dataplattform i en ny AWS-konto, eller om du skal konfigurere parametere i et eksisterende oppsett, så kan du bruke [Dataplattform kommandoen](https://github.com/knowit/Dataplattform-issues/wiki/dataplattform.cli) `dataplattform configure --stage {STAGE} --config-file {PATH}`. Kommandoen vil sette alle SSM parametere som er oppgitt i config-filen.

## Filformat

Filen må være en hierarkisk yaml-fil på formatet **stage -> service -> parameter-name**. Hver parameter må ha en `Value` property, og en valgfri `Type` property som kan enten være `String`, `StringList` eller `SecureString`. Hvis `Type` ikke er oppgitt vil den bli satt til å være `String`.

**For en full liste over parametere som kan konfigureres, se [Parametere i AWS](https://github.com/knowit/Dataplattform-issues/wiki/Parametre-i-AWS)**

````
{STAGE}:
  {SERVICE}:
    {PARAMETER_NAME}:
      Value: {VALUE}
      Type: {TYPE}    # Optional (default = String)
````

### Eksempel:

````
dev:
  test-service:
    someUrl:
      Value: https://some-url.com
      Type: String
    test-1:
      Value: "This is a test 1"
      Type: SecureString
    test-2:
      Value: "This is a test 2"
    test-3:
      Value: This,is,"a","test 3"
      Type: StringList
````

Dette vil gi følgende parametere:

````
/dev/test-service/someUrl = https://some-url.com
/dev/test-service/test-1 = "This is a test 1"
/dev/test-service/test-2 = "This is a test 2"
/dev/test-service/test-3 = This,is,"a","test 3"
````