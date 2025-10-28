O `var` é primeira maneira de declara variáveis antes do [[ES6]].
Ele cria variáveis de forma global dentro do código.
```javascript
var [nome] = [valor]
```

- `nome`:  É o nome passado para referenciar esse valor na memória para ser acessada de forma global. 
- `valor`: é onde os valores da memória pode ser armazenado. Variando de [[string]], [[number]], [[boolean]], [[array]], [[Objetos]] e [[function]]. Outros tipos que também pode ter são os [[undefined]], [[null]], e [[symboll]]

Diferente de [[Let|let]] e [[Const|const]], o `var` permite redeclara variáveis de mesmo nome no mesmo utilizando a mesma palavra reservada. Outra é que dependendo dos valores que tem no escopo, a valor da variável que for declarado será o que aceito como valor para operação. 

```javascript
var nome = 'willard'
var nome = 'Karol' // ok
```

```javascript
var nome = 'willard'

if ( condicoes ){
 nome = true
}

console.log(nome);  // true

```

## Por esse motivo que ele é uma das formas de declara variáveis não mais utilizadas 