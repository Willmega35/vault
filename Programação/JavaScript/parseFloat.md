A função `parseFloat()` converte um um número de ponto do tipo [[string]] para tipo [[number]].
```javascript
const num1 = 90
const num2 = '50,36'

console.log(num1 + paseFloat(num2)) // 140,36
```

Essa função converte o valor para o tipo Float que é um ponto flutuante permitindo assim aceita cassas decimais. Mais uma coisa que quando trazemos um valor sem casa decima, o javascript adiciona depois da um ponto e o zero.
```javascript
let num1 = '65'
console.log(paseFlaot(num1)) // 65.0
```
