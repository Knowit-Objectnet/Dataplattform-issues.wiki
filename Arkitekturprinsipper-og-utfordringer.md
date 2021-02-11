For å sikre god kunnskapsoverføring har gjøres et forsøk på å samle arkitekturprinsippene som det har vært tenkt av dataplattformen skal utvikles etter her og hvilke utfordringer som har stått i veien for realiseringen av disse. 

# Cloud native komponenter
Det har vært et klart ønske og en visjon om å utarbeid dataplattformen med cloud native skykomponenter og å følge en serverless tankegang så langt det lar seg gjøre. Det er har vært fokus på en løskoblet arkitektur, hvor køer og meldingsystemer har blitt brukt for at tjenestene skal kommunisere mellom hverandre. 
# CD/CI
Det har vært et klart ønske om at deployment av tjenestene skal bli mer automatisert ved release på master. En av de store utfordringene er at [felleskomponenter](https://github.com/knowit/Dataplattform/tree/master/packages/common/dataplattform/common) ikke er skilt ut i egne pakker eller repos s.a man i praksis må deploye alle tjenestene når man gjøre endringer i felleskomponentene.
Det som også har vært en hindring her er at vi ikke har fått konfigurert et dedikert produksjonsmiljø og at det ikke har blitt prioritert store arktitekturendringer. 

# Persondata
Det jobbes med å ta inn persondata fra tre ulike kilder, CVPartner, UBW og AD. De skal kobles sammen med en uuid-tabell, som inneholder fullt navn, epost og alias, lagret i DynamoDB basert på data fra AD(Active Directory). Data fra CVPartner og aggregert data fra UBW er allerede inne i dataplattformen. 


Rådata skal bare bli tatt vare på frem til neste gang man henter data for å sikre at man ikke tar vare på persondata unødvendig lenge. 
Vi tar nå inn aggregert data fra UBW, dvs. at vi ikke lagrer data om hvor mye hver ressurs jobber, men kun hvilke prosjekter de jobber på i sortert rekkefølge. Det vil være ønskelig å ha krypering av persondata og pseudonymisering når man lagrer tabellene s.a utviklerene ikke ser data om andre ansatte. For eksempel vil det være gå an å bruke en global uuid per person som er felles for alle persondata-datakilder og som man også kan kryptere. 

  