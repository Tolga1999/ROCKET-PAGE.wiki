# Bouwen

## Slider

De slider is op een hele unieke manier gemaakt. Met `transform: rotate(-90deg);` roteren we het element en daarbinnen roteren we het weer terug zodat de browser denkt dat je naar beneden scrolt maar in werkelijkheid scrol je naar de zijkant.

Zo ziet dat er uit in de CSS:
```
.outer-wrapper {
  position: fixed;
  margin-top: -2px;
  height: 100vw;
  width: 100vh;
  transform: rotate(-90deg) translateX(-100vh); /*Roteer 90 graden*/
  transform-origin: top left;
  overflow-x: scroll;
  scroll-snap-type: y mandatory;
  overscroll-behavior: contain;
}

.all {
  display: flex;
  transform: rotate(90deg) translateY(-100vh); /*Roteer 90 graden terug*/
  transform-origin: top left;
}
```

Elk visite kaartje is een <section> element met een breedte van 33.3% op desktop, 50% op tablet en 100% op een telefoon.

Omdat alle kaartjes anders zijn hebben we CSS toegepast om de kaartjes in de sections te croppen.
```
.background_format {
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center;
}
```
Één van de interessantste en handigste dingen die we als groepje geleerd hebben op het gebied van CSS is `section:nth-child()`. Je kan zonder elke section een unieke class te geven zo toch elke sections appart stylen. Heel handig!

## De overview

Tijdens de schetsfase zijn wij met ons groepje tegen een probleem aangelopen. De pagina die wij graag wilde gaan coderen was niet overzichtelijk genoeg. Door middel van een kleine brainstorm zijn we op de 'overview' pagina gekomen. De overview is gemaakt door middel van flexbox, hier hebben wij een workshop over gehad waardoor wij dit gelijk zelf konden implementeren in onze website. Het fijne aan flexbox is is dat je eigenlijk door het stijlen van één object een volledige reeks kan stijlen en het gelijk responsive is. 