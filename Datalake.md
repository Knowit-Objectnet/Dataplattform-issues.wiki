Datalaken består av tre forskjellige levler som alle er definert gjennom mapper. Man kan gi en lambda tilgang til spesifikke mapper i AWS.

## Struktur
```
└──data
   ├──level-1
   |  └──yr_weather
   |     ├──raw
   |     |  └──<timestamp>.json
   |     └──structured
   |        └──<table name>
   |           ├──<partition name>
   |           |  └──partX.parq
   |           └──_metadata
   ├──level-2
   |  ├──slack
   |  ├──knowit-labs
   |  ├──linkedin
   |  ├──ubw
   |  ├──ad
   |  ├──google-calendar
   |  ├──google-forms
   |  ├──bitbucket
   |  ├──github
   |  ├──eventboks
   |  ├──dagboks
   |  ├──snappy-sense
   |  └──twitter
   └──level-3
      ├──Jira
      └──ubw
```
## SQL
For å kjøre spørringer på dataen med Amazon Athena må den lagres på en strukturert måte med metadatafiler som har oversikt over strukturen.
Metadataen blir lagret av AWS Glue. 