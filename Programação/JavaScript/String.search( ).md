O método `search` faz uma busca dentro de um [[string]], através de uma [[regex|expressão regular]].
```javascript
String.search(regx)
```
- ***regx***: É uma recebe um regex e converte ele automaticamente quando for aplicado para pesquisa.
Ele retorna um o primeiro resultado da que satisfaz as condições da expressão.
```javascript
let str = "hey JudE";
let re = /[A-Z]/g;
let reDot = /[.]/g;
console.log(str.search(re)); // retorna 4, que é o índice da primeira letra maiúscula "J"
console.log(str.search(reDot)); // retorna -1 pois não conseguiu encontrar o ponto "."
```
