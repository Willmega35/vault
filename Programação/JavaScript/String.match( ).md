Esse método retorna o resultado de uma [[regex|expressão regular]], dentro de uma [[string]].
```javasscript
String.match(exp)
```
- ***exp***: Ele recebe uma expressão regular, no qual permite pesquisar dentro da string. Se nada for passado o ele retorna uma array com string vazia: `[""]`
Os valores retornados desse métodos são:
- Se ele for sinalizado com a flag `g`, todos os resultados correspondente, menos os valores pesquisado.
- Se não for sinalizado com `g`, apenas o primeiro grupo retorna o capturados.
```javascript
const str = "Para maiores informações, veja o Capítulo 3.4.5.1"; 
const re = /(capítulo \d+(\.\d)*)/i;
const found = str.match(re);

console.log(found);

// retorna ["Capítulo 3.4.5.1",
            "Capítulo 3.4.5.1",
            ".1",
            index: 33,
            input: "Para maiores informações, veja o Capítulo 3.4.5.1"]
```




```javascript
const str = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";
const regexp = /[A-E]/gi;
const matches_array = str.match(regexp);

console.log(matches_array);
// ['A', 'B', 'C', 'D', 'E', 'a', 'b', 'c', 'd', 'e']
```