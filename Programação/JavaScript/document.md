É uma interface do objeto `Document`, no qual serve com uma entrada nas árvores da [[DOM (Document Object Model)|DOM]], incluindo elementos específicos e como [[body|<body>]] e o [[table|<table>]]. Podendo acessar várias funcionalidades com URL e o novos elementos do documento.
O objeto document, pode ser obtido:
- O mais comum é por meio do script do documento com objeto document
- Em um objeto iframe através da propriedade `contentDocument`
- O `responseXML` de um objeto `XMLHttpRequest`
Dependo do tipo documento ([[HTML]] ou `XML`), a diferente, métodos disponível para cada tipo.
Todo objeto `Document`, implementa a interface (e junto outras interfaces, [[NODE]], e [[EventTarget]]), tendo os principais propriedade e métodos de um documento no qual tem disponivel para cada um.

## Propriedade
...

## Metodos
### [[Document.querySelector(String selector)]]
Retorna um elemento node do documento na ordem, de acordo com o seletor.
