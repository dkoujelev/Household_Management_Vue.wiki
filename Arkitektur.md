Vi valgte en forenklet lagdeling av applikasjonen vår. Frontent snakker med REST, som snakker direkte med databasen. Vi har altså ikke et Data Access-lag mellom DB og REST. Dette hadde store fordeler når det gjalt enkelthet å implementere nye ressurser på REST, men hadde også endel bakdeler i form av at koden ble vanskeligere å forstå.
[[/images/layers.png|Lag i applikasjonen]]


Sida er bygd opp med Vue-komponenter. Vue er et web-rammeverk ikke helt ulikt React.