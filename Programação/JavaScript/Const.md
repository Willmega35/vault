Para criar valores na memoria de forma constante no [[javascript]], é utilizando a palavra resevada `const`.
```javascript
const [name] = valor 
```
- `nome`:  É o nome passado para referenciar esse valor na memória. 
- `valor`: é onde os valores da memória pode ser armazenado. Variando de [[string]], [[number]], [[boolean]], [[array]], [[Objetos]] e [[function]]. Outros tipos que também pode ter são os  [[null]], e [[symboll]]

Diferente de [[Let|let]], não podemos declara apenas o nome da função, já que ele é uma constante e necessita de um valor inicial. Com ele não é possível altera o valor com o decorrer do código, pois valores constantes, esse valores não pode ser alterados quando forem imputados.

```javascript
const name = 'Willard';
name = 'João'; // Erro
```
```Terminal
nome = 'João';
        ==^==

TypeError: Assignment to constant variable.

    at Object.<anonymous> (d:\Javascript - Node\Aula Node js\Aula 07\index.js:15:16)
    at Module._compile (node:internal/modules/cjs/loader:1469:14)
    at Module._extensions..js (node:internal/modules/cjs/loader:1548:10)
    at Module.load (node:internal/modules/cjs/loader:1288:32)
    at Module._load (node:internal/modules/cjs/loader:1104:12)
    at Function.executeUserEntryPoint [as runMain] node:internal/modules/run_main:174:12)
    at node:internal/main/run_main_module:28:49  

Node.js v20.17.0
```

```javascript
const name;
name = 'João'; // Erro
```
```Terminal
d:\Javascript - Node\Aula Node js\Aula 07\index.js:13

const name;
      ^^^^  

SyntaxError: Missing initializer in const declaration
    at wrapSafe (node:internal/modules/cjs/loader:1378:20)
    at Module._compile (node:internal/modules/cjs/loader:1428:41)
    at Module._extensions..js (node:internal/modules/cjs/loader:1548:10)
    at Module.load (node:internal/modules/cjs/loader:1288:32)
    at Module._load (node:internal/modules/cjs/loader:1104:12)
    at Function.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:174:12)

    at node:internal/main/run_main_module:28:49

  

Node.js v20.17.0
```

___
Quando utilizamos valores utilizamos `const` podemos sapara os valores de dois tipos: mutáveis e imutáveis.
Os valores imutáveis se aplica para os tipos primitivos ([[string]], [[number]], [[boolean]], [[undefined]], [[null]], [[symboll]] e etc), nos quais seus valore não pode ser alterado pelo operado `=`, mantendo o valor até o fim do processo de execução.
Os valores mutáveis são estruturas de dados, nos quais sustenta valores dentro de si. Ou seja, os valores não ele não possui a si mesmo, como também possui outros dados dentro de si. Um grande exemplo disso é quando podemos adicionar valores dentro de [[array]] sem nenhum problema.
