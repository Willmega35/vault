Essa função retorna uma parte da [[string]], entre o inicio e final delas.
```javascript
String.substring(indexStart, [indexEnd]);
```
- ***indexStart***: Ele recebe um valor entre 0 e o [[String.length|comprimento da string]], para extrair os valores nos quais foram indicados.
- ***indexEnd***: Ele é um valor opcional no qual, serve para dizer até onde o valor deve ser extraído da string.
O valor Retornado é uma [[string]], com a parte especificada para extração.
```javascript
var anyString = "Mozilla";

// Mostra "Moz"
console.log(anyString.substring(0, 3));
console.log(anyString.substring(3, 0));

// Mostra "lla"
console.log(anyString.substring(4, 7));
console.log(anyString.substring(7, 4));
```
