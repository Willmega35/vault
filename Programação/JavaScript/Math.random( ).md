Esse [[Math|método]], retorna um valor entre `0` e `1`, no qual pode ser dimencionado para valores nos quais queira trabalhar.
```JS
Math.random()
```
Ele um pseudo-aleatorio, entre e `0` e `1`, com o `1` sendo excluso.

## Gerando número aleatório
```JS
function getRandom() {
  return Math.random();
}
```
## Gerando número aleatório entre dois valores
Nesse exemplo mostra como retornar dois valores esperados. 
```JS
function getRandomArbitrary(min, max) {
  return Math.random() * (max - min) + min;
}
```
O valor retornado será maior ou igual a `min`, e menor que `max`.

## Gerando número inteiro aleatório  entre dois valores
Este exemplo retorna um numero inteiro definidos.
```JS
function getRandomInt(min, max) {
  min = Math.ceil(min);
  max = Math.floor(max);
  return Math.floor(Math.random() * (max - min) + min);
}
```
O valor a ser retornado será menor que `min`, e será menor que `max`.