É um elemento [[HTML]], no qual define a linha de células do elemento numa [[table|tabela]].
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
## Notas de Uso
- O elemento `<tr>`, só pode ser utilizado com elemento filho dos elementos: [[thead|<thead>]], [[tbody|<tbody>]] e [[tfoot|<tfoot>]].
- Se o `<tr>` for um filho é ligado ao elemento [[table|<table>]], ele é implementado como elemento [[tbody]] pelo navegador.
- CSS podem acessar pseudo-classes: [[nth-of-type|:-of-type]], [[first-of-type|:first-of-type]] e [[last-of-type|:last-of-type]]. Essas pseudo-classe permite selecionar os elementos da tabela.