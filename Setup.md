### Programvare
1. [python 3.7](https://www.python.org/downloads/)
2. [nodejs and npm](https://www.npmjs.com/get-npm)
3. [serverless](https://serverless.com/framework/docs/getting-started#install-via-npm), `npm install -g serverless@latest-1`
4. [aws-cli](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)

### Setup
1. Få tilgang til AWS
2. Logge inn og endre passord på nettsiden
3. kjør `aws configure` i terminalen
```
AWS Access Key ID: xxxxxxxxxxxxxxxxxxxxxxx
AWS secret Access Key: xxxxxxxxxxxxxxxxxxxxx
Default region name: eu-central-1
Default output format: json
```

### Deploy din første lambda
1. Åpne terminalen
2. Klone repoet `git clone git@github.com:knowit/Dataplattform-version2.git`
3. Naviger deg til /.../Dataplattform-version2/templates/lambda
4. Kjør kommandoen `npm install`
5. Kjør kommandoen `sls deploy`
6. Kjør kommandoen `sls invoke -f FUNCTION` (FUNCTION finner du under functions fra forrige steg)
7. Kjør kommandoen `sls remove`
PS: Dette kan faile hvis noen andre prøver å gjennomføre dette samtidig