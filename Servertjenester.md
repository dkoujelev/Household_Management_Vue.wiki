Det ble ikke tid i prosjektet til å generere enhetlig dokumentasjon for servertjenestene. Her vises en oversikt over alle servertjenester via REST API. For mer informasjon om den enkelte tjeneste, les kommentaren i ressurs-filen under backend/REST/resources/.

OBS: Dersom du får 403 Access Denied når du forsøker å teste disse ressursene via REST-klient, er det fordi du ikke er logga inn på sida.

|Vare||
|---|---|
|POST|/rest/vare/|
|GET|/rest/vare/:id|
|GET|/rest/varer/:handleliste_id|
|PUT|/rest/vare/:vare_id|
|DEL|/rest/vare/:vare_id|

|Undergruppe||
|---|---|
|GET|/rest/undergruppe/:id|
|POST|/rest/oppdaterMedlemsskapIUndergruppe|
|GET|/rest/medlemmerIUndergruppe/:undergruppe_id|
|GET|/rest/undergrupper/|
|GET|/rest/undergrupperForKollektiv/:id|
|GET|/rest/hovedgruppenForkollektiv/:id|
|GET|/rest/undergrupperForBruker/:id|
|POST|/rest/unergruppeLegggTilBruker/:undergruppe_id|
|PUT|/rest/undergruppeFjernBruker/:undergruppe_id|
|POST|/rest/undergruppe/:bruker_id|
|PUT|/rest/undergruppe/|
|DEL|/rest/undergruppe/:id|
|GET|/rest/tilgjengeligeundergrupperforbruker/:id|


|Statistikk||
|---|---|
|POST|/rest/statistikkMestKjopteVarerUndergruppe/:undergruppe_id|
|POST|/rest/statistikkMestKjopteVarerKollektiv/:kollektiv_id|
|GET|/rest/statistikkGjeldKollektiv/:kollektiv_id|
|GET|/rest/statistikkGjeldBruker/:bruker_id|

|Notifikasjon||
|---|---|
|GET|/rest/notifikasjon/:id|
|GET|/rest/notifikasjon/:bruker_id/alle|
|GET|/rest/notifikasjon/:bruker_id/ulest|
|POST|/rest/notifikasjon/|
|PUT|/rest/notifikasjon/|
|PUT|/rest/notifikasjon/:id/les|
|PUT|/rest/notifikasjon/:bruker_id/lesalle|
|PUT|/rest/notifikasjondump/|

|Melding||
|---|---|
|POST|/rest/melding|
|GET|/rest/melding/sendt/bruker/:bruker_id|
|GET|/rest/melding/motta/bruker/:bruker_id|
|GET|/rest/melding/motta/kollektiv/:kollektiv_id|
|GET|/rest/melding/motta/brukerAlle/:bruker_id|
|DEL|/rest/melding/:melding_id|

|Gjoremal||
|---|---|
|GET|/rest/gjoremal/:id|
|GET|/rest/gjoremal/|
|POST|/rest/gjoremal/|
|PUT|/rest/gjoremal|
|DEL|/rest/gjoremal/:id|

|Login||
|---|---|
|POST|/rest/login|
|POST|/rest/logout|
|GET|/rest/loggedIn|

|Kostnad||
|---|---|
|GET|/rest/kostnad/:id|
|GET|/rest/kostnaderForHandleliste/:id|
|GET|/rest/kostnaderForUndergruppe/:id|
|POST|/rest/kostnad|
|PUT|/rest/kostnad|

|Handleliste||
|---|---|
|GET|/rest/handleliste/:id|
|POST|/rest/handleliste|
|GET|/rest/handlelisteForUndergruppe/:id|
|GET|/rest/handlelisteForBruker/:id|
|PUT|/rest/handleliste/:id|
|DEL|/rest/handleliste/:id|
|PUT|/rest/favorittHandleliste|

|Gjeld||
|---|---|
|POST|/rest/gjeld|
|GET|/rest/gjeld|
|GET|/rest/gjeld/:gjeld_id|
|GET|/rest/gjeldBrukerErSkyldig/:id|
|GET|/rest/gjeldBrukerkreverInn/:id|
|POST|/rest/gjeldSpesifisert|
|POST|/rest/settGjeldSomBetalt/:id|
|POST|/rest/settFlereGjeldSomBetalt|

|Innmelding||
|---|---|
|GET|/rest/innmelding|
|GET|/rest/soknaderForKollektiv/:id|
|GET|/rest/innmeldingerForKollektiv/:id|
|GET|/rest/invitasjonerForKollektiv/:id|
|GET|/rest/innmemlding/:kollektiv_id|
|POST|/rest/innmelding|
|PUT|/rest/innmelding|
|GET|/rest/invitasjon/:kollektiv_id|


|Gjoremalsliste||
|---|---|
|GET|/rest/gjoremalsliste/:id|
|GET|/rest/gjoremalslisterUndergruppe/:id|
|GET|/rest/gjoremalslisterKollektiv/:id|
|GET|/rest/gjoremalslisterBruker/:id|
|POST|rest/gjoremalsliste/:gruppe_id|
|PUT|/rest/gjoremalsliste|
|DEL|/rest/gjoremalsliste/:id|
|PUT|/rest/favorittGjoremalsliste|

|Epost||
|---|---|
|POST|/rest/epost|
|POST|/rest/forgottenPassword|
	

|Bruker||
|---|---|
|GET|/rest/bruker/:id|
|GET|/rest/brukerMedEpost/:epost|
|GET|/rest/bruker/|
|GET|/rest/brukerepost/:epost|
|GET|/rest/brukereIKollektiv/:kollektiv_id|
|POST|/rest/password/|
|POST| /rest/bruker/|
|PUT|/rest/bruker/|
|PUT|/rest/changePassword|

|Kollektiv||
|---|---|
|GET|/rest/kollektiv/:id|
|GET|/rest/kollektivMedNavn/:navn|
|GET|/rest/kollektiv|
|GET|/rest/kollektivForBruker/:bruker_id|
|GET|/rest/kollektivForAdmin/:id|
|GET|/rest/kollektiv/:bruker_id|
|POST|/rest/kollektiv/:bruker_id|
|POST|/rest/meldBrukerInnIKollektiv/|
|PUT|/rest/kollektiv|

