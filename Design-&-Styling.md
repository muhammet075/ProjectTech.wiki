## Kleurgebruik

<img src="https://i.postimg.cc/VsntFhHh/kleurpallet.png" alt="kleur pallet" width="700px"/>

Voor mijn app Game Buddy, heb ik eerst een kleurpallet gemaakt. Ik heb als achtergrond kleur een donkergrijze kleur gebruikt. Ik gebruik donkergeel als hoofdkleur. De andere kleuren als accent kleuren. Hieronder staan de kleuren in mijn CSS, in de Root.

```css
:root{
    --wit: #ffff;
    --zwart: #000;
    --grijs: #232323;
    --lichtgrijs: #d3d3d3;
    --geel: #fdae37;
    --groen: #95e8b1;
}
```


## Mobiel design

Mijn feature heb ik alleen gemaakt voor op een mobiele weergave. De div met id app heeft een CSS propertie `max-width: 600px;`.
De body heb ik een lichtgrijze achtergrond kleur gegeven, dus als je op een desktop mijn app bekijkt dan is het maar maximaal 600 pixels breed en alles wat buiten de app valt heeft de lichtgrijze achtergrond.