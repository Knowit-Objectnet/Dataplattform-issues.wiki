# Sende inn data til dataplattformen.

## Intro
Det finnes to måter å sende inn data. Om du jobber med et nytt system
eller et system du har kontroll over så er den letteste måten å sende
data i form av json rett til ingest-lambdaen [Alternativ 1: Send data rett inn i ingest](#alternativ-1:-send-data-rett-i-ingest). Den andre måten er å
regelmessige polle data og sjekke om det har kommet noe nytt.
Dette er ueffektivt og vi prøver så langt som mulig å unngå å gjøre dette [Alternativ 2: Regelmessig hent ut data](#alternativ-2:-regelmessig-hent-ut-data).

## Alternativ 1: Send data rett inn i ingest
Som sagt over er dette den anbefalte måten å sende inn data på.
Og er den måten du burde velge om du har mulighet til dette.
La oss si at du har en veldig simpel datatype du vil laste opp som
bare er en dings med 3 forskjellige knapper. Formatet ser dermed slik ut:
```json
{
    "button": 1
}
```
Og det er alt, verdien av button kan være forskjellige integers. Hvordan går du fram for å laste opp denne til dataplattformen?

### Hvordan sette opp?
1. 
    Hent ut API URL til vår ingest-lambda. Kjør disse commandsene:
    ```bash
    cd services/ingest
    sls info
    ```
    Og her vil du få ut et endepunkt som ser slik ut: `https://xxxxxxxxxx.execute-api.eu-central-1.amazonaws.com/dev/dataplattform_ingest/{type}`  
    Og så ser vi også at vi har fått en api key som heter `Dataplattform-dev-ingest-key`. Ta vare på den.

2. 
    Nå må vi bytte ut {type} med hva vi skal faktisk kalle den nye typen. La oss kalle denne `EventRatingType`. Dette gjør at vår ingest_url blir `https://xxxxxxxxxx.execute-api.eu-central-1.amazonaws.com/dev/dataplattform_ingest/EventRatingType`.  

3.
    Nå kan vi lage en `POST`-request til den urlen med en header `x-api-key` med verdien til api-keyen vi hentet i steg 1.
    I body så sender du dataen som json. eks:
    ```json
    {
        "button": 1
    }
    ```
    Om alt gikk bra så får du svar med timestamp nå.
    ```json
    {
        "timestamp": 1563183570
    }
    ```
4. 
    Automatiser steg 3.  
    Dette kan bli gjort på flere forskjellige måter. I noen ting som f.eks Github så kan du legge til en ny webhook og skriv inn endepunkt urlen du fikk i steg 1. 
    ![github webhook](imgs/github_webhook.png)
    Om det er du som har laget dingsen som skal sende data så kan du bare få dingsen til å gjøre steg 3 hver gang et event skjer, dette har vi gjort her `event_knapp/main/main.ino`.  
    
    Nå skal data bli lagret i DynamoDB, men før vi er ferdige må vi velge hva slags attributter vi ser på som de viktigste som vi vil ha med videre til analyse-fasen av dataplattformen.
5.  
    Eksempel på hvordan vårt EventRatingType blir seende ut i DynamoDB:
    ```json
    {
        "timestamp": 1562937807,
        "type": "EventRatingType",
        "id": "AAAAAF0oic9cm0tH8Z+E8w==",
        "data": {
            "button": 1
        }
    }
    ```
    Som vi ser her så har alt vi sendte inn til ingest-apiet kommet under "data"-objektet. Og så blir det lagt på litt mer informasjon om hva slags type event det var og når det kom inn i databasen og en tilfeldig generert ID.

    Lag en ny modul som heter de du kalte typen din. I vårt eksempel så må vi lage en modul som heter `EventRatingType.py` i mappen `lambda/batch_job_aurora/data_types/`. Denne klassen skal arve fra AbstractType slik at det eneste vi trenger å gjøre her er å definere en dictionary (attributes_keep) om hva slags attributter vi vil lagre, hvilken type det er og hvor i json dokumentet finnes den. Her er et eksempel hvor alt jeg vil lagre videre er button.

    ```python
    from data_types.AbstractType import AbstractType


    class EventRatingType(AbstractType):
        attributes_keep = {
            ("button", int): ["data", "button"]
        }
    ```
    Her ser man at jeg vil lagre data.button verdien til en kolonne som skal hete button og verdien til denne vil jeg at skal være integer.  
    Du trenger ikke å spesifisere at du vil lagre timestamp, type eller id, det skjer automatisk og for alle typer dokumenter. 
6. 
    For å gjøre at denne typen blir hentet ut automatisk av `batch_job_aurora` så kan du legge til en string i konstanten `DEFAULT_TYPES` i `services/structured_mysql/batch_job_aurora/batch_job_aurora.py`. Slik:
```json
DEFAULT_TYPES = ["GithubType", "EventRatingType", "SlackType"]
```
7. 
    Valgfrie ting.  
    Det er en del andre ting du kan gjøre også. Om dataen du sender inn inneholder sensitiv data så må du kanskje filtrere ut noen av feltene, dette kan bli gjort ved å endre filteret i `services/ingest/ingest/filters.py`.  
    En annen ting du kan gjøre er å definere en metode som heter `def accept_data(self, doc):` her kan du evaluere dokumenter for å finne ut om du vil lagre dette dokumentet eller ikke til AuroraDB.
    

## Alternativ 2: Regelmessig hent ut data
    #TODO skriv noe dokumentasjon på dette når vi vet hvordan vi burde strukturere dette.