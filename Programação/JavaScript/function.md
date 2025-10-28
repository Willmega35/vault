Uma função nada mais é que um bloco [[javascript]], no qual executa uma um procedimento , um conjunto de instruções, uma tarefa ou um calculo. No qual possar ser executado em qualquer lugar do escopo em que for chamada.

## _Definindo uma função_
Para declara uma função existe algumas maneiras. A mais simples delas é usando a palavra reservada `function` com os seguintes parâmetros:
- Nome da função
- Uma lista de argumentos separados por virgulas.
- E a instrução que deve ser inscritas entre as chaves `{ }`.
```JS
function square(numero) {
  return numero * numero;
}
```
___
Os parâmetros podem ser passados para dentro do parênteses para resgatar, ou fazer operações dentro das funções. Ele pode receber [[number|números]], [[string|texto]], [[boolean]], [[array]] e [[Objetos]].
```JS
console.log(square(5));
var square = function (n) {
  return n * n;
};
```
Nisso também a linguagem permite recursividade, ou se auto
```JS
function fatorial(n) {
  if (n == 0 || n == 1) return 1;
  else return n * fatorial(n - 1);
}
```
---
## _Escopo da Função_
As variáveis que são declaradas dentro da função não pode ser acessadas de forma nenhuma do lado de fora pois, já que elas estão destinadas somente para utilização dentro do seu escopo. Dentro do seu escopo, é possível acessar variáveis de fora do seu escopo no qual permite acessar variáveis globais, não só isso é possível como também pode acessar outras funções tanto direta como indiretamente.
```JS
// As seguintes variáveis são definidas no escopo global
var num1 = 20,
  num2 = 3,
  nome = "Chamahk";

// Esta função é definida no escopo global
function multiplica() {
  return num1 * num2;
}

multiplica(); // Retorna 60

// Um exemplo de função aninhada
function getScore() {
  var num1 = 2,
    num2 = 3;

  function add() {
    return nome + " scored " + (num1 + num2);
  }

  return add();
}

getScore(); // Retorna "Chamahk scored 5"
```

### _Escopo de Pilha_
#### Recursão
Recursão nada mais é do que uma uma função que pode se chamar para se mesmo, ou chamado de recursividade, semelhante a um laço. Ele pode executa o código varias vezes, onde necessita de uma condição (para evitar que o laço rode infinitamente).
```JS
var x = 0;
while (x < 10) {
  // "x < 10" a condição do laço
  // faça coisas
  x++;
}
```
==
```JS
function loop(x) {
  if (x >= 10)
    // "x >= 10" a condição de parada (equivalente a "!(x < 10)")
    return;
  // faça coisas
  loop(x + 1); // chamada recursiva
}
loop(0);
```
Em comparação com o laço de função, cada chamada do realizada outra recursividade. Para que elas funcione é necessário a utilização de uma boa logica para eles que eles não caia em um grande loop sem fim, para lógica maior complexidade é necessário de maior maior atenção com a pilhar para que ele não execute o ser erros.

### _Função closures_
Nos podemos passar uma função dentro de se mesmos. Elas são alinhadas dentro de si mesmo, assim como seu acesso só é possível dentro da mesma. Esse coisas são chamadas de _closures_ que é uma expressão que são variáveis livres livres em um conjunto, com um ambiente a estas variáveis. Em outras palavras quando alinhado, podendo assim herda os argumentos até o ciclo de vida da memória. Com isso a função permanece executando dentro da memoria mais tempo do que a externa. É assim que uma _closures_ criada, quando a função interna tem acesso por meio do escopo da função.
```JS
var pet = function (nome) {
    // A função externa define uma variável "nome"
    var getNome = function () {
      return nome; // A função interna tem acesso à variável "nome"  da função externa
    };

    return getNome; // Retorna a função interna, expondo-a assim para escopos externos
  },
  myPet = pet("Vivie");

myPet(); // Retorna "Vivie"
```

```JS
let createPet = function(nome){
  let sex;
  
  return {
    setName: function(newValue){
      nome = newValue;
    },
    getName: function(){
      return nome;
    },
    getSex: function(){
      return sex;
    },
    setSex: function(newSex){
      if(
        typeof newSex === 'string'&&
        (newSex.toLocaleLowerCase() === 'macho' || newSex.toLocaleLowerCase() === 'fêmea')
      ){
        sex = newSex;
      }
    }
  }
}
let pet = createPet('Toby');

pet.setName('Toby');

console.log(pet.getName());
```

### _Parâmetros de função_
No ECMAScript 6, há dois tipos de parâmetro: Os tipo padrão e o tipo rest.

#### Parâmetro padrão
Em Javascript, os parâmetros sempre são inicializados como [[undefined]]. Mas em alguns casos o ele podem iniciar com um valor já pré-definido, para casos não seja o passado quando inicializado a função. Antes era muito utilizado uma verificação para passar um valor caso ele não seja declaro ou seja [[undefined]]. 
```js
function multiplicar(a, b) {
  b = typeof b !== "undefined" ? b : 1;

  return a * b;
}

multiplicar(5); // 5
```

Mas com passar das versões do ECS, onde a verificação não é mais um ponto necessário.  
```JS
function multiplicar(a, b = 1) {
  return a * b;
}

multiplicar(5); // 5
```

#### Parâmetro [[rest]]
Esse parâmetro, serve para passar um parâmetros indefinidos de uma função como um array.
```JS
function multiplicar(multiplicador, ...args) {
  return args.map((x) => multiplicador * x);
}

var arr = multiplicar(2, 1, 2, 3);
console.log(arr); // [2, 4, 6]
```
Nesse exemplo recebemos os parâmetros de um array e multiplicamos os outros números do seguimento.


## Funções de Seta
Ou também conhecida com **arrow function**  no qual permite criar funções mais simplificada , com a expressão de função não tem seu próprio `this`, `argument`,  `super`, ou `new.target`. Esta expressão serve apenas para funções que não sejam métodos, e eles não podem ser usadas como construtor.
```JS
const materials = ["Hydrogen", "Helium", "Lithium", "Beryllium"];

console.log(materials.map((material) => material.length));
// Expected output: Array [8, 6, 7, 9]
```
