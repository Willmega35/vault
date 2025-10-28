É um método no qual verifica se o [[number]], recebeu valor é um [[NaN| NaN -> Not a Number]].
```javascript
Number.IsNaN(testValue)
```
- ***TestValue***: Você passa um valor no qual queira testar para o método.
Ele retorna um [[boolean]], dizendo se o valor é NaN.
```javascript
Number.isNaN(NaN); // true
Number.isNaN(Number.NaN); // true
Number.isNaN(0 / 0); // true
```