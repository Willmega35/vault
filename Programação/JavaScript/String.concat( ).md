Esse método concatena valores entre uma ou mais [[string]].
```javascript
String.concat(valor1,valor2, ...etc)
```
- **Valor**: recebe o valor, concatenado entre os dois valores entre uma ou mais string.
Um valor retornado, é uma nova nova string com o valor concatenado. 

```javascript
const nome = "Jorge";
const sobrenome = "Rodrigues"; 
console.log(nome.concat('', sobrenome)); // "Jorge Rodrigues"
```
