É um elemento [[HTML]], no qual é utilizado para receber os dados do utilizador na web, no qual se varia `type`.
```HTML
<!-- Um campo básico -->
<input type="text" name="input" value="Digite aqui" />
```

## Atributos 
Alguns atributos aplicável são:
### `name`
É o nome do controle, que recebe quando for encaminhado no submit.
### `type`
Define qual tipo de controle para o input, dizendo qual o tipo de valor será capturado. Por padrão ele sempre está em `text`.
- `button`: Transforma num botão sem função.
	<input type="button"  value="Butão"/>
- `checkbox`: Transforma numa caixa de marcação. No qual o valor retornado deve ser informado ou passado pelo `value`.
	<input type="checkbox" />
- `color`: '' num controle de para especificar as cores. Abrindo uma paleta de cores com um retorno em texto em Hexadecimal (#000000).
<input type="color" />
- `date`: '' num campo para colocar data.
<input type="date" />
- `datetime`: '' em controle parecido em `date`, mas adiciona mais um com o campo de data e hora, com base no fuso horário.
<input type="datatime" />
- `datatime-local`: '' em controle igual ao `datatime`, sem a necessidade de inseri o fuso horário.
<input type="datatime-local" />
- `email`: '' num campo para alocar o endereço de email. Nesse campo é validado para estar vazio ou possuir um único endereço de email.
<input type="email" />
- `file`: '' num campo a qual permite aceitar arquivos para serem mandados ao servidor.
<input type="file" />
- `hidden`: '' num campo oculto na _interface_, mas é lido quando mandado para o servidor.
<input type="hidden" />
- `image`: Cria um botão para submit. No qual pode ser adicionado em utilizar atributos `src` para definir a imagem, `alt` para definir um texto alternativo.
<input type="image" />
- `month`: '' num controle igual ao `date`, no qual permite adicionar só o mês e ano.
<input type="month" />
- `number`: '' em controle para adicionar números de ponto flutuante.
<input type="number" />
- `password`: '' num campo de texto com valores ocultados.
<input type="password" />
- `radios`: '' num botão de escolha. Nesse tipo, é necessário informar um `value` para ser enviado. Atributo passado com o mesmo `name` será agrupado e enviado para com apenas um selecionado. 
<input type="radios" />
- `range`: '' num controle, na qual o valor exato não é exato ou importante. Esse tipo de controle tem seguinte atributo de controle:
	- `min`: 0
	- `max`: 100
	- `value`: min + (max - min) / 2, ou `min` se `max` for menor que o `min`
	- `step`: 1
	<input type="range" />
- `resert`: '' num controle que permite apagar todos os valores do formulário.
<input type="resert" />
- `search`: '' num controle para pesquisa, e quebra de linhas são autor resolvido pelos navegadores.
<input type="search" />
- `subimit`: '' num controle no qual permite manda o formulário.
<input type="subimit" />
- `tel`: '' num controle para inserir números de telefone, podendo definir a quantidade usando
- `pattern` e `maxlength`.
<input type="tel" />
- `text`: '' num controle padrão para quando declaramos a teg de texto de uma só linha.
<input type="text" />
- `time`: '' é um controle que permite inserir o horário sem fuso horário.
<input type="time" />
- `url`: '' é um controlador no qual permite adicionar um caminho da internet. Ele pode ser vazio ou uma URL absoluta válida antes de ser enviado, e podem ser validados utilizando **pattern** e **maxlength**.
<input type="url" />
- `week`: '' é um controle para inserir uma data constituído de ano da semana e o número da semana.
<input type="week" />
### `value`
Esse é o valor do que o campo irra receber de início ou depois. Ele é um campo opcional excetos  somente no `type` *radio* ou *checkbox*.