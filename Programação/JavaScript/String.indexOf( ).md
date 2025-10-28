Esse método retorna o um primeiro valor da [[string]] pesquisado, com sua posição da esquerda para direita.
```javascript
String.indexOf(seachValue, [fromIndex]);
```
- ***SeachValue***: É o valor que você precisa buscar dentro de uma string, sendo retornado número da sua posição, se nenhum valor for passado nenhum valor será `undefind`.
- ***fromIndex***: Ele representa o ponto no qual deve começar a busca dentro da string.
Valor a ser retornado desse método, é o numero do indicie em que ele se encontra na string.

```javascript
const mensage = "Ola, mundo!"
console.log(mensage.indexOf('Ola')); // 0

const mensage2 = "Eu sou uma fada!"
console.log(mensage.indexOf('a', 3)); // 10
```
