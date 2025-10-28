Esse método retorna um [[number]], formatado com a notação de ponto flutuante.
```
number.toFixed(index)
```
- ***index***: ele recebe um valor opcional, no qual diz quantas casas devem possuir após o ponto flutuante. Se ele não for declarado, esse numero recebe 0

```javascript
var numObj = 12345.6789;

numObj.toFixed(); // Retorna '12346': note o arredondamento, não possui nenhuma parte fracionária
numObj.toFixed(1); // Retorna '12345.7': note o arredondamento
numObj.toFixed(6); // Retorna '12345.678900': note que adicionou zeros
(1.23e20).toFixed(2); // Retorna '123000000000000000000.00'
(1.23e-10).toFixed(2); // Retorna '0.00'
(2.34).toFixed(1); // Retorna '2.3'
```