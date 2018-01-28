## Installasjon
Household Management installeres ved å laste ned repo'en og kjøre en npm install når man står i toppnivå-mappen for prosjektet:
```
npm install
```
Dersom dette ikke fungerer, må man installere NodeJS og npm først. Dersom man selv da får feil, kan man prøve følgende:
```
npm install -f
```

## Kjøre systemet på lokal maskin
Man kan enkelt kjøre det fullstendige systemet opp på lokal PC slik:
```
npm start
```
Man kan deretter aksessere systemet ved å gå på [http://localhost:8081](http://localhost:8081)
Det npm start gjør, er å kjøre opp en lokal REST-server på port 9000, og en lokal webpack development server på port 8081.

## Bygging og kjøring av systemet i produksjon

For å klargjøre systemet for produksjon, må nettsiden først bygges:
```
npm build
```
Webpack bygger da sida og legger output i dist-mappa på rota av prosjektet. Denne mappa kan kopieres til en hvilken som helst web-tjener og hostes derfra.
For å få REST-tjenesten opp å kjøre (denne kan godt ligge på en annen maskin), kjører man:
```
npm run rest
```
