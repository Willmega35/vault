Ele retorna um valor do carácter de uma [[string]].
```javascript
string.chatAt(index)
```
- **Index**: é referendo posição do carácter dentro da string
O valor retornado dessa é o elemento da string, sendo um carácter ou um espaço em branco.  
```javascript
const unaString = "Uma string"

unaString.charAt(5) // 's'
```
___
Algumas das vezes, quando passamos um valor maior que a [[String.length|tamanho da string]], o valor recebido será um `undefind`.
```javascript
const unaString = "Uma string"

unaString.charAt(12) // undefind
```
