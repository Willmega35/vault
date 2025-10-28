
O elemento `<link`, nada mais é que um elemento relacionamento entre documentos externos. Esse elemento é utilizado para [[CSS|stylesheets]], como também para estabelecer Ícones no site.
```html
<link href="/shared-assets/misc/link-element-example.css" rel="stylesheet" />

<p>This text will be red as defined in the external stylesheet.</p>
<p style="color: blue">
  The <code>style</code> attribute can override it, though.
</p>

```
Os links de [[CSS]], é incluído um a tag `<link>` dentro da tag [[head|<head>]]:
```HTML
<link href="main.css" rel="stylesheet" />
```

## Attributes 
Os elementos inclusos são: 
### `href`
O atributo que especifica a [[URL]], vinculada ao recuso. A URL de um caminho absoluto ou relativo.

### `rel`
O atributo tem relação com o documento que é relacionando.