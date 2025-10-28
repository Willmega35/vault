Para criar variáveis em [[javascript]] nos utilizamos a palavra reservada `let` .
Ela é utilizada para declara variáveis de escopo local nos quais permitindo que seja, acessada somente naquele local.

``` Javascript
let [nome] = valor 
```

- `nome`:  É o nome passado para referenciar esse valor na memória. 
- `valor`: é onde os valores da memória pode ser armazenado. Variando de [[string]], [[number]], [[boolean]], [[array]], [[Objetos]] e [[function]]. Outros tipos que também pode ter são os [[undefined]], [[null]], e [[symboll]]

Ela também pode ser utilizada para inicializar declara as variáveis, nos quais pode ser alterado no decorrer do código.
```javascript
let valorDoCarro
```
Nesse tipo de declaração ela inicia seu valor com `undefined`, que seria correspondente a nenhum valor e se for referenciado dentro do escopo.
Mas caso seja necessário, você pode alterar esse valor ao decorrer do código.
```javascript
let valorDoCarro

valorDoCarro = 1950
```
E no javascript ele possui atribuição dinâmica, no qual as variáveis se altera dependendo do valor atribuído na variável.
```javascript
let valorDoCarro

valorDoCarro = 1950 // Number

...

varlorDoCaro  = '1950,30'  // String
```
