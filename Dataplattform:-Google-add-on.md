En add-on for Google sheets og forms for å sende data til Dataplattform.

## Hvordan bruker du det?
Installer den her: [Google workspace marketplace](https://workspace.google.com/marketplace/app/dataplattform/754607022705)
1. Åpne sheets/forms med data du ønsker sendt
2. Trykk på utvidelser
3. Åpne Dataplattform
4. Velg filnavn
5. Trykk videre, i sheets kan man velge å bare sende markerte data ved å avhuke "Post data kun fra den aktive seleksjonen?"
6. Når du ønsker å sende inn dataene trykker du "Fullfør" 

## Repo
Github repoet: https://github.com/knowit/Dataplattform-GSuite-Addon

## Endring av nøkler og api-gateways
Google app script filen ligger i dataplattform driven, og den kan åpnes i google sitt app script UI. Alle kode endringer gjøres slik som beskrevet i repoet, mens endring av konfig gjøres i UI'et. Bare eier av filen har mulighet til å endre disse verdiene. Man finner disse verdiene i det gamle UI'et ved å velge Fil -> Prosjektegenskaper -> Skriptegenskaper