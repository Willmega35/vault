Esse método retorna retorna uma [[array]], de uma [[string]]. Ele divide todas as informações nas quais deve ser divida num array, aonde o padrão é fornecido como primeiro parametro.
```javascript
String.split(separator[, limit])
```
- ***separator***:  Essa propriedade recebe um valor como carácter, no qual deve ser procurado dentro da string. Ele recebe tanto um texto como um [[regex|expressão regular]].
- ***limit***: É um valor opcional, no qual diz quantos valores divididos devem ser retornados quando dessa operação.
O valor retornado é uma [[array]], com todos os valores divididos, em todos os caso em que o saparator ocorre na string.

```javascript
const str = 'The quick brown fox jumps over the lazy dog.';

const words = str.split(' ');
console.log(words[3]);
// Expected output: "fox"

const chars = str.split('');
console.log(chars[8]);
// Expected output: "k"
```
