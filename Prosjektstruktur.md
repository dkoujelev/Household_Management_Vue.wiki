Koden er delt opp i backend for backend, og src for frontend. Under backend ligger også unit-testing under backend/test.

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
| backend/test/Setup.js| Felles konfigurasjon for alle unit-testene |
| backend/test/clearDB.sql| SQL-statements som brukes til å nullstille testbasen før hver test. |
| src | Her ligger all frontend-kode. |
| src/router | Her ligger kode for Vue router. Router sørger for at brukeren sendes til rett side i applikasjonen |
| src/store | Her ligger Vuex data store, en Vue-plugin som holder styr på globale data i applikasjonen|
|src/components | Her ligger Vue-komponentene. Det er typisk en komponent per side i applikasjonen, men noen plasser legges komponenter inn i andre komponenter.|
|src/Dashboard.vue|Dette er toppnivå-Vue-komponenten i applikasjonen vår. Denne inneholder alle andre komponenter|