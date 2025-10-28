O método `replace`, retorna uma nova [[string]], com alguma ou total correspondência com a [[regex|expressão regular]]. Ele pode receber tanto uma string, como um regex.
```javascript
String.replace(regex|String,   subString | function)
```
- ***regex***: Essa propriedade recebe um expressão regular na qual permite fazer uma varredura por toda string, ate achar o valor do resultado. 
- ***String***: Outro valor também é como string, e tratado com string e não é interpretado com expressão regular.
- ***function***: aqui ele pode passar uma função no qual devolve um string do valor encontrado.
- ***subString***: É o valor a ser subistituido no com o resultado regeString. 
O valor retornado, é uma nova string com com o valor padrão substituído pelo padrão.
```javascript
const paragraph = "I think Ruth's dog is cuter than your dog!";

console.log(paragraph.replace("Ruth's", 'my'));
// Expected output: "I think my dog is cuter than your dog!"

const regex = /Dog/i;
console.log(paragraph.replace(regex, 'ferret'));
// Expected output: "I think Ruth's ferret is cuter than your dog!"
```
	
