A função `parseInt` é utilizada quando queremos converter um valor do tipo [[string]] para o tipo 
[[number]]. 
```javascript
const num1 = 90
const num2 = '50'

console.log(num1 + paseInt(num2)) // 140
```

Essa função apenas converte o valor para o tipo Int, se vier um valor com ponto flutuante, será considerado apenas o valor antes do ponto.
```javascript
let num1 = '65.96'
console.log(paseInt(num1)) // 65
```
