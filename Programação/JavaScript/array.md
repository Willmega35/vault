O array é um objeto global usados para construção de array. Ele serve para criar coleções de valores dentro da memoria
```JS
[element1, element2, ..., elementN]
new Array(element0, element1, ..., elementN)
```
- ***element1, element2, ..., elementN***: Ele são inicializado para conter, exceto no caso de quando ele inicializado é sem nenhum valor.
O array são objetos, com uma serie de métodos atrelados para operações dentro do Array, onde nem mesmo o tamanho para o javascript, já que ele pode ser alterado em qualquer mesmo se o valor for [[Const|constante]]. 

## Acessando um Array
Para acessar um array é necessário saber como é armazenado um array. Assim como [[string]], onde podemos acessar cada caracteres desse valores, nesse aqui podemos acessar cada coleção armazenada na memoria.
```JS
let valor = [ 'My name', 'let of name', 'My name Will' ]

console.log(valor1[1]) // let of name
```
O valores podem ser acessado, dependo do [[array.length|tamanho do array]] onde esse valor pode ser acessado. Mas dependo, pode ser que não exista um valor o motor do javascript devolve um [[undefined]], pois ele disse esse valor não existe ou não pode ser acessado.
```JS
const nulleOper = [1, 2, 3, 4, 5]

console.log(nulleOper[10])// undefined
```


## Analisando os tipos de uma Array
Se você pensa pensa que o valor retornado no [[Typeof]], é um typo array, não espere muito pois para o javascript ele entende que esses valor é um objeto. Para realmente retornar esse tipo, devemos utilizar um [[instanceof]], para verificar se tal valor é um array.
```javascript
const mobs = ['slime', 'Goblins', 'Orcks', 'bombs']

console.log(mobs ínstaceof Array) // true
```

## Propriedades 
### [[array.length]]
Ele retorna o tamanho do construtor do `Array`

## Metodos
### [[array.forEach( )]]
Ele percorre e execulta uma função antes em todos os elementos do Array.

### [[Array.Slice( )]]
Essa função seleciona os valores de um determinado tamanho no array.