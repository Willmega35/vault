String é um dos tipos primitivos mais utilizados dentro do javascript. para declara uma string existe 3 formas:
```javascript
let nome

nome = 'Willard'
nome = "Domingas"
nome = `Karol`  // Template string
```

O ultimo caso, ela é uma tamplate string, é uma forma de adicionar valores de outras variáveis dentro do código, permitindo adicionar valores de variáveis e logica de funções. Para isso basta apenas adicionar `${}` e dentro da chave adicione o valor ou logica para se apresentar solucionar ou mostrar. 

```javascript
let mensagem = `Ola ${nome}`
```

A strings são valores indexados. Valores indexados são valores listados dentro da string, ou seja, podemos apontar para qualquer parte do texto, como se fosse um [[array]].
```javascript
let nome = 'João'
console.log(nome[2]) // ã
```
Mas outro ponto é maior que o propria string é retornado um [[undefined]], pois não tem nada alocado na memoria.
```javascript
const umaString = 'Ola Mundo'
console.log(umaString[10])// undefined
```

___
No javascript é preciso nos podemos utilizar um operador para concatenar todos os valores. Utilizando o [[Operações|operador]] de adição isso.
```javascript
let mensage = 'Olá Humano'
let usuario = 'Julia'

console.log(mensage + '' + usuario)
```
___
Não é recomendado fazer operações em `string`, pois ele não foram feitos para isso. Mas caso algum valor venha no formato string, precisaremos converte-lo, para isso utilizamos os métodos: [[paseInt]], [[parseFloat]] e [[Number()]].

___

