Esse método extrai o conteúdo de uma [[string]] e retorna uma nova, sem alterar o alterar a string original.
```javascript
String.slice(startIndex [, endIndex])
```
- ***startIndex***: Esse é o valor inicial no qual o ponto deve ser iniciado a extração. Se os valores forem negativos, ele verificar o valor de frente para trás.
- ***endIndex***: Ele diz até onde os valores devem ser extraidos da string.
O Valor retornado é uma nova [[string]], sem mexer no original.
```javascript
const nome = "Ricardo";

// omitindo fimSlice
console.log(nome.slice(0)); // retorna 'Ricardo'

// passando número maior que o tamanho da string
console.log(nome.slice(0, 7)); // retorna 'Ricardo'
```