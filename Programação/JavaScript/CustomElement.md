Ele um dos principais recursos para criar elementos customizáveis, no qual possui o seu sua próprias funcionalidades e estilização, numa pagina [[HTML]], ao invés de conter apenas um lote único de elementos logos e alinhados.
Para criar o seu próprio elemento Basta utiliza o método `customElements.define()`:
```Javascript
customElements.define("cord-cont", WordCont, {extends: 'p'})
```
Ele recebe alguns parâmetros:
- DOMString: É essencial pois é nele que esta o nome da tag que você , vai ser escrito no código.
- Classe: E Dela que será herdado todas as configurações da sua tag customizada.
- Extends: Eles especifica exatamente de que tipo de [[Tags|tag]] ele se assemelha seja, uma div, um forms ou um Elemento H1

## Classe do Objeto
A [[Classe]] do elemento é escrito utilizando o ES 2015.
```Javascript
class WorkCont extends HTMLParagraphElement {
	constructor (){
		// Sempre chame o Metodo Super()
		super();
		
	}
}
```
Perceba que nesse primeiro momento a classe esta estendendo da classe `HTMLParagraphElement` que no caso é o elemento [[p]].
Mas para este Exemplo é simples , mas pode ser feitas mutas coisa como chamado de ciclo de vida do componente, no qual é passado um elemento anexado e renderizado por outro componente.


## Trabalhando com exemplo simples
### Custom Element Autônomus
Ele Herda de um elemento HTML padrão. É construido, simples, simples mente escrevendo um elemento HTML: `<pop-Info>`
Nesse exemplo, a imagem do ícone é uma sequencia de texto, quando ele esta em foco, ele exibe uma mensagem para o usuário.. Para começa vamos iniciar nosso javascript dessa maneira:
```Javascript
class PopInfo extends HTMLElement{
	constructor(){
		super()
	}
}
```
Nesse primeiro momento definimos o método [[Construtor()]] da Classe, e chamando o método [[super()]], para cadeia ser herdada de forma correta. No construtor o que acontece quando o Elemento É instanciado no HTML, que no caso é o shadow root, que no caso utilizamos para manipular a DOM para criar a shadow DOM.
```Javascript
// Criete shadom root
this.attachShadow({mode: "open"});

// Create {nested} span element
const wrapper = document.createElement('span');
wrapper.setAttribute('class', 'wrapper');
const icon = wrapper.appendChild(document.createElement('span'));
icon.setAttribute('class', 'icon');
icon.setAttribute('tabindex', '0');
// Insert icon from defind attribute or default icon
const img = icon.appendChild(document.createElement('img'));
img.src = hasAttribute('img')
	? this.getAttribute('img')
	: "img/defult.png";
const info = wrepper.appendChild(document.createElement('span'));
info.setAttribute('class', 'info')

// Take attribute content and put it inside the info span
info.textContent = this.getAttribute("data-text");

// Create some CSS to apply to the shadow dom
const style = document.createElement("style");
style.textContent =
  ".wrapper {" +
  // CSS truncated for brevity

  // attach the created elements to the shadow DOM
  this.shadowRoot.append(style, wrapper);
```
