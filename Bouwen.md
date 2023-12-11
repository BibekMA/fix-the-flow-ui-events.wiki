
### click

als eerste heb ik met de qeurySelector de anker getarget
daarna heb ik de event er in gezet, namelijk 'click'
vervolgens heb ik aangegeven naar wat ik het wil veranderen.

```
let frontend = document.querySelector('a:nth-of-type(1)')

frontend.addEventListener('click', function(){
  frontend.classList.toggle('frontend')
})

``` 



