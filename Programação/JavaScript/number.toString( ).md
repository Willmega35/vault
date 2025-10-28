Ele retorna um [[number]] em uma [[string]].
```javascript
number.toString(radix)
```
- ***radix***: É um valor opcional, onde recebe os valores 2 e 36 afim de represneta a base a quais os números pertences.
```javascript
var count = 10;

console.log(count.toString()); // displays '10'
console.log((17).toString()); // displays '17'

var x = 6;

console.log(x.toString(2)); // displays '110'
console.log((254).toString(16)); // displays 'fe'

console.log((-10).toString(2)); // displays '-1010'
console.log((-0xff).toString(2)); // displays '-11111111'
```