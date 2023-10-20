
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

**Zo kan je het in de code oplossen:**

`<div aria-label="Next Page">next page</div`

## Error 4: List items `<li>` are not contained within `<ul>`, `<ol>` or `<menu>` parent elements.

De list items zitten niet in een unordered list, ordered list of menu. Dat is nodig voor een screen reader.
De list items moeten dus in een parent element.

**Zo kan je het in de code oplossen:**

`<ul>`
  `<li> text </li>`
`</ul> `

# Handmatige tests 
## Een aantal handmatige tests worden in lighthouse genoemd. 

![image](https://github.com/Hadil24A/all-human-wcag-audit/assets/144008714/b672c580-a3a9-4117-ab00-eba801995ebb)

## Keyboard test

Hier test ik de toegankelijkheid met het toetsenbord. Ik gebruik de tab, spatie en pijltjes toetsen. Alles werkt goed. Bij de navigatie moet je naast de tabtoets ook de spatietoets gebruiken om de list uit te vouwen. Als de tabtoets alleen gebruikt wordt, worden alleen de buttons genoemd en dus niet de list items.

![CQrNLj2](https://github.com/Hadil24A/all-human-wcag-audit/assets/144008714/38de57c4-2339-4e45-91b7-df9aab193c61)

## Screen reader test

Ook bij de screen reader test ging alles goed. Alles werd op volgorde voorgelezen.

https://github.com/Hadil24A/all-human-wcag-audit/assets/144008714/750bbc4d-7b6e-4666-a0b3-ecb290152221

## Interactieve elements test

Interactieve elementen en butten moeten onderscheidbaar zijn van niet-interactieve elementen. Dat is in de navigatie goed te zien doordat de achtergrond van de button veranderd en het contrast groot wordt.

Active state:

![wGdBDU5](https://github.com/Hadil24A/all-human-wcag-audit/assets/144008714/c6f173ae-426d-49d8-a02b-eaad7ae4ff5f)

Hover en focus state:

![Ffx2bBE](https://github.com/Hadil24A/all-human-wcag-audit/assets/144008714/983aa36b-7437-4b01-a1c2-fc6ea6227c27)

![RYveCj5](https://github.com/Hadil24A/all-human-wcag-audit/assets/144008714/d8480914-df9b-405f-a14e-4036d9d3a84a)

Alleen de screen reader en de hover laat zien dat dit een klikbaar button is. Dat is niet genoeg.


## Headings and landmarks test

De pagina heeft een correcte heading structuur. Het begint met een h1 dan een h2 enzovoorts. De screen reader leest het dus ook goed voor. De hiërarchie klopt en er is een goede semantische structuur.





