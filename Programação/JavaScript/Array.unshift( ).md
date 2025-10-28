O método para [[array]], no qual adiciona um ou mas elementos de um array e retorna o número de elemento, com legth atualizado.
```JS
arr.unshift([element01, ... elementN])
```
- **element01, ... elementN**: Os elementos a serem adicionados no começo do array.
E retorna uma nova propriedade `length` do objetos acima de onde o método foi chamado.

```JS
var arr = [1, 2];

arr.unshift(0); // result of call is 3, the new array length
// arr is [0, 1, 2]

arr.unshift(-2, -1); // = 5
// arr is [-2, -1, 0, 1, 2]

arr.unshift([-3]);
// arr is [[-3], -2, -1, 0, 1, 2]
```
