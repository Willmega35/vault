É método para [[array]], no qual retorna uma copia do novo array da posição de inicio e fim, fazendo um array original. Mas o array original não é alterado.
```JS
arr.slice([inicio [, fim]]);
```
- **`Inicio`**_(Opicional)_: 
	O indice baseado em zero  no qual é feita a extração.
	Quando os números são negativos o `inicio` indica o deslocamento em relação a sequencia do fim.
- **`Fim`**_(Opicional)_: Um indice baseado em zero o qual faz a extração do método, e extrai não incluindo fim.
Ele devolve um novo array contendo os elementos extraídos.

```JS
const animals = ["ant", "bison", "camel", "duck", "elephant"];

console.log(animals.slice(2));
// Expected output: Array ["camel", "duck", "elephant"]

console.log(animals.slice(2, 4));
// Expected output: Array ["camel", "duck"]

console.log(animals.slice(1, 5));
// Expected output: Array ["bison", "camel", "duck", "elephant"]

console.log(animals.slice(-2));
// Expected output: Array ["duck", "elephant"]
```
