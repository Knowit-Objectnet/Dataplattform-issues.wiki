## Poller data

### Twitter
* Hentes hver dag.
* Sjekke hvor omtalt Knowit er på Twitter.
* Tabeller: 
* twitter_account - info om knowit twitter bruker
* tweet - info om tweet som har noe med knowit å gjøre, som f.eks knowit hashtag

### Knowit Labs
* Hentes hver uke.
* Knowit sin bloggside.
* Tabeller: 
* knowitlabs_post - info om knowitlabs blogginnlegg

### Yr
* Hentes hver dag.
* Været for Oslo, Lakkegata.
* Tabeller: 
* yr - detaljert info om været

### LinkedIn Daily
* Hentes hver dag.
* Statistikk om Knowit sine LinkedIn sider daglig.
* Tabeller: 
* linkedin_daily_shares - daglige delinger, impressions, unike impressions, clicks, engagements, likes og kommentarer
* linkedin_daily_page_views_unique - unike visninger på knowit sider: main, overview, jobs, career, people, life, insights, about
* linkedin_daily_page_views - visninger på knowit sider: main, overview, jobs, career, people, life, insights, about
* linkedin_daily_follower_gain - antall organiske og betalte følgere knowit har økt med
linkedin_page - id til linkedin siden og navnet på siden

### LinkedIn Total
* Hentes hver dag.
* Statistikk om Knowit sine LinkedIn sider totalt oppsummert.
* Tabeller: 
* linkedin_total_share_stats - totalt antall delinger, impressions, unike impressions, clicks, engagements, sjare_mentions, likes
* linkedin_stats, linkedin_desktop_stats - totalt antall visninger for desktop: alt totalt, jobs, careers, life_at, insights, about, people, overview
* linkedin_mobile_stats - totalt antall visninger for mobil: alt totalt, jobs, careers, life_at, insights, about, people, overview
* linkedin_all_stats - totalt antall visninger for både desktop og mobil: alt totalt, jobs, careers, life_at, insights, about, people, overview
* linkedin_page - id til linkedin siden og navnet på siden

### UBW Fagtimer
* Hentes hver uke.
* Totalt antall fagtimer som brukes hver uke.
* Tabeller: 
* ubw_fagtimer - fagtimer brukt hver uke

### AD antall ansatte
* Hentes hver dag.
* Antall ansatte i Objectnet.
* Tabeller: 
* ad_users - samling av de ulike ansatte vi teller, som vi anser å være en del av objectnet

### Google Calendar
* Hentes hver time.
* Henter eventer fra google calendar.
* Tabeller: 
* google_event - info om event, hvem som laget det, start- og slutttidspunkter, event kode, om det nå er aktivt og dermed gyldig å stemme på

### Salgs-data fra Jira
* Hentes hver dag.
* Henter issues fra Jira API.
* Tabeller:
* JiraIssueCreated - Hver rad inneholder Jira issue (id) og timestamp for når issuene er opprettet i Jira.
* JiraIssueUpdated - Hver rad inneholder Jira issue (id) og timestamp for når issuene er oppdatert, samt navn på kunde og status.
* Navn på kunde burde egentlig vært med i JiraIssueCreated ettersom det finnes når et issue opprettes. Men fra Jira kommer det ikke automatisk med ved opprettelse av issue og derimot blir det lagt manuelt inn i Jira i ettertid. 

### Google Forms
* Hentes hvert kvarter.
* Henter spørreskjema info fra Google Forms.
* Tabeller:
* google_form - info om spørreskjemaet
* question - info om hvert spørsmål
* answer - info om hvert svar

### Bitbucket (Kode.knowit.no)
* Hentes en gang om dagen
* Henter alle nye commits fra alle repositories den har tilgang til å lese
* Foreløpig kun data fra public repositories.
* For å hente data fra flere repositories kan man legge til en authentication header med credentials til en bruker med tilstrekkelig lesetilgang
* Tabeller:
* bitbucket_commit - info om hver commit
* bitbucket_repository - info om alle repos som har commits

## Webhook data

### Slack
* Hentes hver time.
* Aktivitet i Slack og Emoji-stemningen.
* Tabeller: 
* slack_emoji - emoji type og info om hvor positivt, nøytralt og negativt det anses
* slack_event - all aktivitet i slack

### Github
* Hentes hver time.
* Aktivitet på Knowit sine Github prosjekter.
* Tabeller: 
* github_commit - commit og brukernavnet til den som committed
* github_repository - info om repository 

### Event nettside
* Hentes live.
* Bruker kan stemme på et event og administrere egne eventer.
* Tabeller: 
* google_event - info om event, hvem som laget det, start- og slutttidspunkter, event kode, om det nå er aktivt og dermed gyldig å stemme på
* vote - stemmer til et event, positive, nøytrale og negative
* comment - kommentar til et event, har også stemmetype knyttet til seg
* eventbox_for_event - tilfeller der et event har en eventboks
* eventboxes - alle eventboksene som finnes

## IoT data

### Eventboks
* Hentes live. (Om boksen har internett)
* En boks med tre knapper: grønn, gul og rød. Brukes i sammenheng med Knowit eventer.
* Tabeller: 
* eventboxes - alle eventboksene som finnes
* eventbox_for_event - tilfeller der et event har en eventboks
* votes - totalt stemmer til et event, positive, nøytrale og negative

### Dagboks
* Hentes live. (Om boksen har internett)
* En boks med to knapper: grønn og rød. Brukes til å stemme på hvordan dagen har vært.
* Tabeller: 
* daily_vote - positive og negative stemmer med tidspunkt

### SnappySense
* Hentes hvert kvarter. (Om boksen har internett)
* En boks med flere sensorer som måler inneklima på kontoret.
* Tabeller: 
* snappy_sense - tidspunkt, sted, co2 nivå, lysnivå, temperatur, fuktighet, bevegelse og støy
