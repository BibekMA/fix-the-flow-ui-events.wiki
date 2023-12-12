
### click

stap 1: Ik heb als eerste een klein stukje CSS geschreven dat later d.m.v. JS wordt geselecteerd. <br/>
Stap 2: Met de query selecter heb ik de Ankertag geslecteerd 
Stap 3: Vervolgens heb ik de event 'click eraan toegevoegd' en overigens ook function ()
Stap 4: Als laatst heb ik aangegeven Welke CSS ik wil laten toevoegen. 


```
let frontend = document.querySelector('a:nth-of-type(1)')

frontend.addEventListener('click', function(){
  frontend.classList.toggle('frontend')
})

``` 



