## Hva testes?

Det som testes er alt av REST-ressurser på backend, og kun det. På grunn av ny sikkerhetsmekanisme for Login, måtte disse unit-testene deaktiveres i det endelige produktet. Epost-ressursen har heller ikke unit-tester, da det ikke fantes noen god mekanisme for å teste faktisk sending og mottakelse av epost på.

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

SETT INN BILDE AV RAPPORT HER

## Continuous Integration

Vi har ikke brukt continuous integration, rett og slett fordi vi besluttet å sette opp unit-tester mot egen testdatabase, noe som gjorde det vanskelig å få unit-testene til å kjøre via CI. Vi valgte heller å stille krav internt om at testene skulle kjøres før commit.