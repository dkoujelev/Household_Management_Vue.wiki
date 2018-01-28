Det ble ikke tid i prosjektet til å generere enhetlig dokumentasjon for servertjenestene. Her vises en oversikt over alle servertjenester via REST API. For mer informasjon om den enkelte tjeneste, les kommentaren i ressurs-filen under backend/REST/resources/.

|Epost||
|---|---|
|POST|/rest/epost|
|POST|/rest/forgottenPassword|
	

|Bruker||
|---|---|
|GET|/rest/bruker/:id|
|GET|/rest/brukerMedEpost/:epost|
|POST| /rest/bruker/|
|GET|/rest/bruker/|
|GET|/rest/brukerepost/:epost|
|GET|/rest/brukereIKollektiv/:kollektiv_id|
|PUT|/rest/bruker/|
|POST|/rest/password/|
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
|PUT|/rest/kollektiv|
|POST|/rest/meldBrukerInnIKollektiv/|

