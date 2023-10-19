
# Lighthouse test voor [ASOS](https://www.asos.com/nl/dames/)

![698kUNa](https://github.com/Hadil24A/all-human-wcag-audit/assets/144008714/99db98d5-827d-48f7-9d4c-5d73e41a2d4d)

## Error 1: [aria-*] attributes do not match their roles.

De aria rollen horen niet bij de attributen. Het heeft dan geen effect of het kan de toegankelijkheid van een gedeelte uitschakelen.

**Zo kan je het in de code oplossen:**

`aria-label= "zoekbalk"`


## Error 2: Buttons do not have an accessible name.

Een screen reader leest dan "button" en niet wat de button doet. De screen reader werkt dan niet voor de button.
Dit kan gefixt worden door de button een naam te geven.

**Zo kan je het in de code oplossen:**

`<button id="text">Naam</button>`


## Error 3: Elements with visible text labels do not have matching accessible names.

De accessible name en de zichtbare text label zijn niet hetzlefde. Dat kan verwarrend zijn voor een screen reader.

**Zo kan je het in de code oplossen: **

`<div aria-label="Next Page">next page</div`

## Error 4: List items `<li>` are not contained within `<ul>`, `<ol>` or `<menu>` parent elements.

De list items zitten niet in een unordered list, ordered list of menu. Dat is nodig voor een screen reader.
De list items moeten dus in een parent element.

**Zo kan je het in de code oplossen:**

`<ul>`
  `<li> text </li>`
`</ul> `






