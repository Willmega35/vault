 Um objeto é uma coleção de propriedades, e uma propriedade é uma associação entre nome (ou chave) e um valor. Essa também pode ser uma [[function|função]], no qual é considerado um método do seu objeto.
As propriedades funcionam que nem  as variáveis normais do javascript ( [[number]], [[string]], [[boolean]], [[array]]), excerto pelo fato de estarem ligadas a objetos. Essas propriedades de um objeto define as suas características dele, sendo possível acessar elas pela notação de ponto.
```JS
nomeDoObjeto.nomeDaPropriedade;
```
Assim como variáveis também consegue se diferenciar entre maiúscula e minúscula e com isso você pode atribuir os valores. E para declarar um objeto, basta apenas usar a notação em string que possar receber seu valor dessa (sem os parênteses ) para poder definir a a propriedade do objeto. 
```JS
var meuCarro = new Object();
meuCarro.fabricacao = "Ford";
meuCarro.modelo = "Mustang";
meuCarro.ano = 1969;
```
Quando as propriedades não definidas em um objeto o JS define ele como [[undefined]], e não [[null]].
```JS
meuCarro.semPropriedade;
```
É possível acessar o as propriedades de um objeto, com a notação coxete. Os objetos as vezes pode ser referenciado por notação de array, podendo acessar os valores da propriedade e fazer alteração de suas propriedades.
```js
meuCarro["fabricacao"] = "Ford";
meuCarro["modelo"] = "Mustang";
meuCarro["ano"] = 1969;
```

É possível criar qualquer propriedade com string, até mesmo srtring vazias, só que pro JS essa propriedade não é identificado e considerado com invalido, aonde só pode ser acessado por notação de colchetes. Com essa notação pode é bem útil quando precisamos acessar nos quais precisamos ser acessado. 
```JS
var meuObj = new Object(),
  str = "minhaString",
  aleat = Math.random(),
  obj = new Object();

meuObj.tipo = "Sintaxe de ponto";
meuObj["data de criacao"] = "String com espaco";
meuObj[str] = "valor de String";
meuObj[aleat] = "Numero Aleatorio";
meuObj[obj] = "Objeto";
meuObj[""] = "Mesmo uma string vazia";

console.log(meuObj);
```
Também é possível de acessar esse valores, por meio de string [[Let|salvas na memoria]].
```JS
var nomeDaPropriedade = "fabricacao";
meuCarro[nomeDaPropriedade] = "Ford";

nomeDaPropriedade = "modelo";
meuCarro[nomeDaPropriedade] = "Mustang";
```
## Criando Novo Objetos
No JS possui vários objetos á declarados, mas é possível criar seus próprios objetos dentro dele. Para isso é possível criar seu objeto com seu próprio inicializado, com varias formas de criar seu próprio objetos.

### Usando inicializadores de objeto
Uma das formas mais naturais de criar um objeto é através da notação literal, ele consistente  terminologia usada por C++.
A sintaxe é:
```JS
var obj = {
  propriedade_1: valor_1, // propriedade_# pode ser um identificador...
  2: valor_2, // ou um numero...
  // ...,
  "propriedade n": valor_n,
}; // ou uma string
```
A onde no `obj`, é um novo objeto instanciado literalmente, nos quais os objeto `propriedade_1`no qual é o identificador( no qual pode ser um nome, um número, ou [[string|string literal]]), nos qual o `valor_1`, é um valor para características para esse valor é atribuída sendo para essa propriedade.

### Usando funções Construtoras
Outro modo de criar um objeto é a utilizar uma função construtora, nos quais permitia criar as propriedades por meio de parâmetros nos quais podem ser capitulados. Com isso podendo instanciar do objeto com a palavra reservada [[new]]. Com isso permite criar propriedades, modelos esperados com os valores esperados como em [[Classe|POO]].
```JS
function Carro(marca, modelo, ano) {
  this.marca = marca;
  this.modelo = modelo;
  this.ano = ano;
}
```
Nesse exemplo, podemos construir um exemplo utilizando a palavra reservada [[function]], no qual permite passar as propriedades, dentro dos parâmetros. E para criar as propriedades utilizando a palavra `this`, no qual pode depois ser acessado por meio depois que instaciado.

```JS
var meucarro = new Carro("Eagle", "Talon TSi", 1993);
```
Assim como nas [[Classe]], você instancia os objetos com a palavra `new`, no qual permite instanciar um valor nas memórias para depois serem reutilizados dentro do código.

### Usando o Método Object.create
E por fim é possível criar objeto por meio de um método [[Object.create( )]]. Esse método é ótimo pelo fato de criar uma cópia de um objeto, sem a necessidade de utilizar uma função construtora.

```JS
// Encapsulamento das propriedades e métodos de Animal
var Animal = {
  tipo: "Invertebrados", // Propriedades de valores padrão
  qualTipo: function () {
    // Método que ira mostrar o tipo de Animal
    console.log(this.tipo);
  },
};

// Cria um novo tipo de animal chamado animal1
var animal1 = Object.create(Animal);
animal1.qualTipo(); // Saída:Invertebrados

// Cria um novo tipo de animal chamado Peixes
var peixe = Object.create(Animal);
peixe.tipo = "Peixes";
peixe.qualTipo(); // Saída: Peixes
```