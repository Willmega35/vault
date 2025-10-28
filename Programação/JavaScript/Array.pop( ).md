é um método de [[array]], que remove um o ultimo elemento do array e retorna aquele elemento.
```JS
arr.pop()
```
O método `pop()` o ultimo elemento removido.

```JS
var meuPeixe = ["acara-bandeira", "palhaco", "mandarim", "esturjao"];

console.log(meuPeixe); // ['acara-bandeira', 'palhaco', 'mandarim', 'esturjao']

var meuPeixePop = meuPeixe.pop();

console.log(meuPeixe); // ['acara-bandeira', 'palhaco', 'mandarim' ]

console.log(meuPeixePop); // 'esturjao'
```
