Man kan enkelt kjøre unit-tester slik:
```
npm test
```

Dersom man ønsker dekningsrapport på testene:
```
npm run test-with-coverage
```
Coverage report havner da under en "coverage" mappe under prosjektmappa, det er bare å åpne index.html i nettleseren for å se den.

Det som testes er alt av REST-ressurser på backend, og kun det. På grunn av ny sikkerhetsmekanisme for Login, måtte disse unit-testene deaktiveres i det endelige produktet. Epost-ressursen har heller ikke unit-tester, da det ikke fantes noen god mekanisme for å teste faktisk sending og mottakelse av epost på.