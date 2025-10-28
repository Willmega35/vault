É uma propriedade `length` e representa um inteiro de 32-bits sem sinal, que especifica o número de elementos em um array.
```JS
arr.length
```
Ele retorna uma length é um inteiro com um sinal positivo e valor menor que 2 elevado na 32ª potência(232)

```JS
var numbers = [1, 2, 3, 4, 5];

for (var i = 0; i < numbers.length; i++) {
  numbers[i] *= 2;
}
// numbers is now [2, 4, 6, 8, 10]
```
