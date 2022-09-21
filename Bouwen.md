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

De slides zijn 33.3% breed zodat er op de desktop drie naast elkaar kunnen komen.