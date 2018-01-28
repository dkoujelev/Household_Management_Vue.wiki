## Hva testes?

Det som testes er alt av REST-ressurser på backend, og kun det. På grunn av ny sikkerhetsmekanisme for Login, måtte disse unit-testene deaktiveres i det endelige produktet. Epost-ressursen har heller ikke unit-tester, da det ikke fantes noen god mekanisme for å teste faktisk sending og mottakelse av epost på.

## Hvordan er testene satt opp?

Testene er satt opp til å kjøre ved hjelp av Mocha og Chai. Mocha er satt opp til å starte opp en test-versjon av REST-serveren vår som kjører på port 9001 på localhost. Test-versjon av REST er satt opp til å kjøre opp mot en test SQL-database. Denne databasen nullstilles før hver test kjøres av Mocha.

Vi tester typisk ved å legge inn ressurser, manipulere dem, hente dem ut, og sjekke at det vi får ut fra REST gir mening.

## Hvordan kjører man testene?

Man kan enkelt kjøre unit-tester slik:
```
npm test
```

Dersom man ønsker dekningsrapport på testene:
```
npm run test-with-coverage
```
Coverage report havner da under en "coverage" mappe under prosjektmappa, det er bare å åpne index.html i nettleseren for å se den.

## Dekningsrapport
Her er et snapshot av siste dekningsrapport som ble kjørt 28.01.2018.

Epost lot seg ikke teste da vi ville blitt nødt til å teste faktisk sending av epost. Login lot seg vanskelig teste etter at vi fikk nye sikkerhetsmekanismer på plass i sprint 2.

Dessverre opplevde vi generelt at dekningsgraden på koden vår sank voldsomt i slutten av sprint 2, da det var veldig stort fokus på å bli ferdig i tide. Det var meningen at unit-testene skulle fullføres samtidig som ny backend-funksjonalitet, men valgene vi gjorde med oppsett av backend og test-runners gjorde at skriving av tester tok mange ganger lengre tid enn å legge inn ny funksjonalitet. Det var spesifikt utfordringer knyttet til bruk av javascript og asynkron kode i REST-laget som skapte problemer for oss.

![](images/coverage.png)

## Continuous Integration

Vi har ikke brukt continuous integration, rett og slett fordi vi besluttet å sette opp unit-tester mot egen testdatabase, noe som gjorde det vanskelig å få unit-testene til å kjøre via CI. Vi valgte heller å stille krav internt om at testene skulle kjøres før commit.