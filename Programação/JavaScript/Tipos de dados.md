O assim como qualquer linguagem, o JavaScript também possui os seus tipos dados, variando e para ser tratado, armazenados e acessado. E na linguagem existem dois tipos de dados: os tipos primitivos e os de Referência.

## Primitivo
Esse tipo de dados é não possui a sua representação por objeto, não só isso ele também é imutável não sendo possível fazer alteração quando declaro numa variável. Alguns tipos são:
- [[string]]
- [[number]]
- [[boolean]]
- [[undefined]]
- [[null]]
Um comportamento interessante que acontece quando, estamos utilizando o declaramos em uma variável e copiamos para outra, ele fica com esse valor registrado na memoria o tempo todo, mesmo se o valor inicial seja alterado com o decorrer da execução.
```JS
let a = 'A'
let b = a  // Copia

a= 'Outra coisa';
console.log(a, b);
```
Isso acontece porque o valor inicial ficar registado em outro canto da memória, e quando é alterado o primeiro, o segundo já esta registrado em outro canto da memoria sem sofre alteração.

## Referência
Os tipos de valor por referência eles trabalham de outra forma, onde eles, alocam esse valor na memória onde depois é acessado pela referência na memória. Alguns tipos são:
- [[array]]
- [[Objetos]]
- [[function]]
Assim como o exemplo anterior, quando tentamos alocar um valor 