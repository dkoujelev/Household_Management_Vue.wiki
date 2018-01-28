På bildet under vises de viktigste delene av prosjektstrukturen vår. Tre prikker indikerer at her ligger det typisk mange flere lignende filer på samme plass.

![Prosjektstruktur](images/struktur.png)


| Fil/Mappe| Beskrivelse |
| --- | --- |
| backend | Her ligger all backend-kode. |
| backend/REST| Her ligger alt som har med REST-server å gjøre |
| backend/REST/resources| her ligger REST-ressursene, gruppert i filer for hver entitet i basen |
| backend/REST/auth.js | Egenbygd autentiserings- og autoriseringsmekanisme for REST |
| backend/REST/runserver.js | brukes til å kjøre opp alle REST-ressursene |
| backend/REST/runserver_prod.js | Kjører REST opp mot produksjons-basen |
| backend/REST/runserver_test.js | Kjører REST opp mot test-basen |
| backend/REST/server.js | Oppsett/konfigurasjon av restify |
| backend/test| Alt som har med unit-testing (vi tester kun backend) |
| |  |
| |  |
| src | Her ligger all frontend-kode. |