Esse é um método para array, no qual executa um função a cada intereção de um array.
```JS
arr.forEach(callback(currentValue[, index, [array]][, thisArg]))
```
- **`Callback`**: Uma função para executar em cada elementos, recebendo alguns argumentos
	- *`currentValue`*: O valor atual do elemento sendo processo no array.
	- `ìndex` _Opcional_: O indicie atual sendo processo de um array.
	- *`array`* _Opcional_: O array que `forEach` que esta sendo aplicado.

- **`thisArg`** _Opcional_: Valor a ser por `this` quando executar callback.

```JS
const array1 = ["a", "b", "c"];

array1.forEach((element) => console.log(element));

// Expected output: "a"
// Expected output: "b"
// Expected output: "c"
```
