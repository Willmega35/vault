
É possível dentro do javascript realizar operações com os [[number|números]] do javascript.
- + Soma;
- - Subtração;
- * multiplicação;
- ** potenciação;
- / divisão;
- % Resto da divisão;
```javascript
const numberYears = 90 - 2012; // 1922
const totalDice = 36 + 9 + 12; // 57
```
___
Quando executa uma executa uma operação dentro do javascript é necessário entender que quando executar uma operação, ele possui o nível de procedência nelas. Os níveis são esse de cima para baixo: 
- `()` parênteses;
-  `**` Potenciação;
-  `* / %` Multiplicação, divisão e Resto da divisão;
-  `+ -` Soma e subtração;
___
Com os operadores também é possível adicionar fazer operações de incremento e decremento, nos quais fazem parte de todo o contexto logico e central. pode ser utilizado em uma função de contexto ou  em uma variável que queira.
- `+=` | `++` Incremento
-  `-=` | `--` Decremento
- `*=` Multiplicativo
```javascript
let contador = 2;
contador += 2;
contador++;
contador -=2 ;
contador--;
contador *= 2
```
Muita você precisará que esse valor seja atualizado antes que renderize, pensando nisso que eles podem ser adicionados antes do número para que a operação seja executada e o numero reba o valor, já atualizado
```javascript
let infinit = 2
console.log(infint++) // Pos processador ->  resultado: 2
console.log(++infinit) // Pré processador -> resultado: 3
```
___
No javascript quando tentamos fazer uma operação com valor do tipo string, algumas coisas pode acontecer:
- string + string: Quanto tentamos fazer uma operação de soma entre [[string|texto]], o valor é concatenado.
```javascript
let mensage = 'Olá Humano'
let usuario = 'Julia'

console.log(mensage + '' + usuario)
```

- number + string: Já com o valor tipo numérico, o javascript analisa para ver se a [[string]], possui um numero. Se possuir ele converte esse numero automaticamente, e faz a operação. Caso não ele só junta os dois números. Mas caso não seja um numero ele vai da um erro `NaN`.
```javascript
console.log(5 + '10') // 15 | 510
console.log(10 + 'ola') // NaN -> Not a Number
```

para não cometer esses tipos de erros, mais fácil utilizar os valores numéricos mesmo, convertendo-os para tipo Number. Para isso utilizamos os métodos [[paseInt]], [[parseFloat]] e [[Number()]].