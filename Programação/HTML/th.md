É um elemento [[HTML]], na qual define as células de cabeçalho de uma [[table|tabela]]. Ele também pode com celula de dados([[td|<td>]]) e célula de cabeçalho ([[th]]) no qual utilizamos o atributo [[scope]].
```HTML
<table>
  <caption>
    Alien football stars
  </caption>
  <tr>
    <th scope="col">Player</th>
    <th scope="col">Gloobles</th>
    <th scope="col">Za'taak</th>
  </tr>
  <tr>
    <th scope="row">TR-7</th>
    <td>7</td>
    <td>4,569</td>
  </tr>
  <tr>
    <th scope="row">Khiresh Odo</th>
    <td>7</td>
    <td>7,223</td>
  </tr>
  <tr>
    <th scope="row">Mia Oolong</th>
    <td>9</td>
    <td>6,219</td>
  </tr>
</table>
```
___
## Atribute
- `scorpe`: Este atributo define as células de que é um cabeçalho é relacionado
	- `row`: O cabeçalho se relaciona com todas as células da linha a que pertence.
	- `col`: O cabeçalho se relaciona com todas as células da coluna a que pertence.
	- `rowgroup`: O cabeçalho é utilizado para relacionar todo o grupo as células.
	- `colgroup`: O cabeçalho se relaciona com todos os grupos que se relaciona as suas células.
