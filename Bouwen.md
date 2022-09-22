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

Toen de overview pagina klaar was moest deze nog in beeld gebracht worden. Dit was heel simpel op te lossen door een link naar een andere pagina toe te voegen maar dat werkte voor ons niet mooi. Het doen was om de overview in te laten vliegen over de standaard content. Door een knop toe te voegen aan de onderkant van de pagina is het in combinatie met JS mogelijk geweest te overview pagina in te laten vliegen.

```
let openGallery = new Boolean(false);
gallery = document.querySelector('.gallery')
galleryOpenButton = document.getElementById('galleryOpenButton')
galleryCloseButton = document.getElementById('galleryCloseButton')
function menuFunction() {
    // gives true or false as value
    if(openGallery == false){
        gallery.classList.add('galleryTop')
        openGallery = true
        galleryCloseButton.style.display = "inline"
    }else{
        gallery.classList.remove('galleryTop')
        openGallery = false
        galleryOpenButton.style.display = "inline"
        galleryCloseButton.style.display = "none"
    }
}

function fotoFunction(){
    fotoPersoon = document.querySelector('.gallery')
    fotoPersoon.classList.remove('galleryTop')
    galleryOpenButton.style.display = "inline"
    
}

function fotoFunction(){
    fotoPersoon = document.querySelector('.gallery')
    fotoPersoon.classList.remove('galleryTop')
    galleryOpenButton.style.display = "inline"
    
}

function logoFunction(){
    gallery.classList.remove('galleryTop')
}
```

Het is mogelijk om in de overview een van de projecten aan te klikken. Als er op een project geklikt wordt sluit de overview automatisch en scroll je op de website naar het desbetreffende project toe. Om dit te bereiken hebben wij gebruik gemaakt van links die intern gelinkt zijn aan ID's van content op de website. Om daarbij ook de overview te sluiten wordt bij het klikken van de link ook de regel in de JS opgeroepen.

`<a class="gallery_link" href="#2" onclick="fotoFunction()">`

## Animaties

https://user-images.githubusercontent.com/112857190/191694284-1f247695-a8f1-403a-be66-c91b0daf5153.mp4

Hierboven staat een van de animaties die wij hebben toegevoegd aan onze website. Wij hebben vooral geanimeerd door middel van :hover. Om de animaties soepel te laten verlopen hebben we gezorgd dat niet alles tegelijk animeert maar dat er een animation delay en een ease in/out in zit. Op de tablet en mobiele variant kwamen wij er achter dat als je geen muis hebt je ook niet kunt hoveren, dit hebben wij getackeld door een media query te gebruiken die zorgt dat de animatie altijd aan staat als de gebruiker geen muis gebruikt. 


