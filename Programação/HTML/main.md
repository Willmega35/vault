É um elemento [[HTML]], no qual define o conteúdo principal do [[body]], no seu documento HTML. O conteúdo principal é relacionado com o tópico principal, ou com a funcionalidade principais. 
```HTML
<!-- outro conteúdo -->

<main>
  <h1>Maçãs</h1>
  <p>A maçã é a fruta pomácea da macieira.</p>

  <article>
    <h2>Vermelho delicioso</h2>
    <p>
      Estas maçãs vermelhas brilhantes são as mais comumente encontradas em
      muitos supermercados.
    </p>
    <p>...</p>
    <p>...</p>
  </article>

  <article>
    <h2>Granny Smith</h2>
    <p>
      Essas suculentas maçãs verdes, são um ótimo recheio para torta de maçã.
    </p>
    <p>...</p>
    <p>...</p>
  </article>
</main>

<!-- outro conteúdo -->
```

> [!info]
> Nota: `<main>` não pode ser filho dos elementos `<article>`, `<aside>`, `<footer>`, `<header>` ou `<nav>`
