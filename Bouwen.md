
### click

Stap 1: Ik heb als eerste een klein stukje CSS geschreven dat later d.m.v. JS wordt geselecteerd. <br/>
Stap 2: Met de query selecter heb ik de Ankertag geslecteerd <br/>
Stap 3: Vervolgens heb ik de event 'click' eraan toegevoegd en overigens ook function () <br/>
Stap 4: Als laatst heb ik aangegeven Welke CSS ik wil laten toevoegen. <br/>


``` JS
let frontend = document.querySelector('a:nth-of-type(1)')

frontend.addEventListener('click', function(){
  frontend.classList.toggle('frontend')
})

``` 

<img width="204" alt="Scherm­afbeelding 2023-12-12 om 19 38 56" src="https://github.com/BibekMA/fix-the-flow-ui-events/assets/144009662/fb0d2544-300a-435a-bfe6-edee1c40ed69">

<img width="194" alt="Scherm­afbeelding 2023-12-12 om 19 39 03" src="https://github.com/BibekMA/fix-the-flow-ui-events/assets/144009662/555d15e5-3577-403d-84fa-06769e160e80">


### dblclick

Stap 1: Ik heb als eerste een klein stukje CSS geschreven dat later d.m.v. JS wordt geselecteerd. <br/>
Stap 2: Met de query selecter heb ik de Ankertag geslecteerd <br/>
Stap 3: Vervolgens heb ik de event 'dblclick' eraan toegevoegd, dit zorgt er voor dat op het moment dat je twee keer met linker muisknop ergens op klikt er een interactie plaats vindt <br/>
Stap 4: Als laatst heb ik aangegeven Welke CSS ik wil laten toevoegen. <br/>

<img width="180" alt="Scherm­afbeelding 2023-12-12 om 19 41 42" src="https://github.com/BibekMA/fix-the-flow-ui-events/assets/144009662/471577f0-6075-45fa-b7dc-f95122f2cda4">

<img width="221" alt="Scherm­afbeelding 2023-12-12 om 19 41 47" src="https://github.com/BibekMA/fix-the-flow-ui-events/assets/144009662/ab26f128-75b1-4fa0-b00b-5f543ad9e18f">

### Mouse over 

als eerste heb ik een klein stukje CSS geschreven, vervolgens heb ik de anker tag in html geselecteerd met Query-selector. Daarna heb ik de event erin gezet namelijk 'mouseover'. Mouse over werkt eigenlijk hetzelfde als Hover, alleen is het geschreven in JS. Er vindt dus een interactie plaats op het moment dat je met je mouse over iets heen gaat. Als laatst heb ik class list toggle eraan toegevoegd, en hiermee aangegeven welke CSS ik erin wil hebben

(het is een animatie dus kan niet echt laten zien. De animatie is Transform: rotateX(360deg);)
 
<img width="98" alt="Scherm­afbeelding 2023-12-13 om 10 18 53" src="https://github.com/BibekMA/fix-the-flow-ui-events/assets/144009662/bd5bcd45-5b60-45e9-a40c-f542788aa8a1">


### Mouse leave 

Voor mouse leave, heb ik ook als eerst de CSS geschreven, daarna de html geselecteerd met query selector, vervolgens heb ik de event erin gestopt namelijk: 'mouseleave'. Als laatste heb ik erin geschreven met classlisttoggle welke css ik erin wil hebben 

Zo ziet het eruit als je met je muis erop zit:

<img width="259" alt="Scherm­afbeelding 2023-12-13 om 10 26 54" src="https://github.com/BibekMA/fix-the-flow-ui-events/assets/144009662/de881549-29f3-4b98-b614-dc0d82c571ef">

Zo ziet het eruit als je er vanaf gaat met je muis:

<img width="247" alt="Scherm­afbeelding 2023-12-13 om 10 27 02" src="https://github.com/BibekMA/fix-the-flow-ui-events/assets/144009662/72ca8b5a-916b-40a8-bc5e-8c469ca83562">


### Keydown 

Het key down event ziet er wat anders uit, het duurde daarom ook redelijk wat tijd om te maken. Als eerste heb ik zoals altijd de html geselecteerd met qeury selector. Daarna heb ik de functie opgeschreven, alleen ziet het er hier wat anders uit, i.p.v. direct function op te schrijven na je event, had ik opgeschreven met welke knop ik de event wil laten gebeuren. Pas daarna schreef ik de function. Ook moet je document schrijven i.p.v. sprint. Vervolgens geef je aan van if event key === 1, dus als je op 1 klikt is er een event. daarna schrijf je welke CSS je wilt hebben. 

Zo ziet mijn code eruit 

``` JS
/* button 5 */
let sprint = document.querySelector('a:nth-of-type(5)') (hier wordt html geselecteerd)

document.addEventListener('keydown', key1). (hier staat de event, + key1, i.p.v. gelijk function ()

function key1(event){. (hier staat de function)
  if (event.key === "1") {. (je geeft hier aan van, als je op 1 klikt is er een event.)
    sprint.classList.toggle("btn5") (dit is de CSS die erin komt)
  }
}
```

Voordat je klikt (op 1)

<img width="186" alt="Scherm­afbeelding 2023-12-13 om 10 46 38" src="https://github.com/BibekMA/fix-the-flow-ui-events/assets/144009662/d7eace58-f4f3-42cf-b00c-bd6165d112b0">

Nadat je klikt (op 1)

<img width="182" alt="Scherm­afbeelding 2023-12-13 om 10 46 44" src="https://github.com/BibekMA/fix-the-flow-ui-events/assets/144009662/137c4ecf-8399-481d-8df7-4fecdfff6a26">

### keyup 

De keyup event lijkt heel erg op de keydown event, in je code is eigenlijk de grootste verschil de event, voor de rest ziet het er hetzelfde uit. Het verschil in de interactie is dat, met keydown vindt er een interactie plaats op het moment dat je knop inklikt, met keyup vindt de interactie pas plaats nadat je de knop loslaat.

Voordat je knop loslaat 

<img width="119" alt="Scherm­afbeelding 2023-12-13 om 10 50 36" src="https://github.com/BibekMA/fix-the-flow-ui-events/assets/144009662/430aafb1-5439-47ca-a7b1-6b88afc78772">

Nadat je knop loslaat 

<img width="110" alt="Scherm­afbeelding 2023-12-13 om 10 50 43" src="https://github.com/BibekMA/fix-the-flow-ui-events/assets/144009662/95ba7c73-c1d2-4bb4-bca3-6afb3a85ad14">





