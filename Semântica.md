# Índice

[1. Div](#div)

[2. Abbr](#abbr) 

[3. Address](#address) 

[4. Article](#article) 

[5. Aside](#aside)

[6. Code](#code)

[7. Details e Summary](#details-e-summary)

[8. Dfn](#dfn)

[9. Dialog](#dialog)

[10. Footer](#footer)

[11. Header](#header)

[12. Main](#main)

[13. Nav](#nav)

[14. Section](#section)

[15. Time](#time)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#html-5---desenvolvimento-web-b%C3%A1sico)

***

## Div
* A tag `<div>` serve para alterar o estilo em partes específicas da página e posicionar objetos.
* A tag `<div>` deve sempre ser estilizada por um arquivo .css, mas para isso é preciso definir um `id` ou `class`.

### Id

_Exemplo Html:_

```html
<div id=”nome_do_id”></div>
```

* Esse tipo de div deverá ser estilizado no CSS por meio do carácter “#”.

_Exemplo CSS:_

```html
#nome_do_id{
}
```

### Class
* Esta div também pode ser definida como uma classe.

_Exemplo Html:_

```html
<div class=”nome_da_div”></div>
```

* Sendo representada em CSS pelo “.”(ponto).

_Exemplo CSS:_

```html
.nome_do_id{
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Abbr
* O Elemento HTML `<abbr>` (ou Elemento de Abreviação HTML) representa uma abreviação e opcionalmente fornece uma descrição completa para ela. Se presente, o atributo `title` deve conter a descrição completa e apenas ela.

_Exemplo:_

```html
<p>Obama é presidente dos <abbr title="Estados Unidos da América">EUA</abbr></p>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Address
* O elemento HTML `<address>` fornece informações de contato para seu ancestral `<article>` ou `<body>` mais próximo; no segundo caso, ele se aplica ao documento inteiro.
* A informação de contato fornecida por um conteúdo do elemento `<address>` pode tomar qualquer forma que é apropriada para o contexto, e pode incluir qualquer tipo de informação de contato necessária, como endereço físico, URL, email, telefone, mídia social, coordenadas geográficas, por aí vai. Deve incluir o nome da pessoa, grupo, ou organização para qual as informações de contato se referem.
* `<address>` pode ser usado em uma variedade de contextos, como fornecer informação de contato de uma empresa no header da página, ou indicar o autor de um artigo incluindo um elemento `<address>` dentro do `<article>`.

_Exemplo:_

```html
<address>
Written by <a href="mailto:webmaster@example.com">Jon Doe</a>.<br>
Visit us at:<br>
Example.com<br>
Box 564, Disneyland<br>
USA
</address>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Article
* O Elemento HTML `<article>` representa uma composição independente em um documento, página, aplicação, ou site, ou que é destinado a ser distribuido de forma independente ou reutilizável. Este poderia ser o post de um fórum, um artigo de revista ou jornal, um post de um blog, um comentário enviado por um usuário, um gadget ou widget interativos, ou qualquer outra forma de conteúdo independente.

_Exemplo:_

```html
<article>
  <h4>Um artigo realmente impressionante</h4>
  <p>Lotes de texto incrível.</p>
</article>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Aside
* O elemento HTML `<aside>` representa uma seção de uma página que consiste de conteúdo que é tangencialmente relacionado ao conteúdo do seu entorno, que poderia ser considerado separado do conteúdo. Essas seções são, muitas vezes, representadas como barras laterais. Elas muitas vezes contem explicações laterais, como a definição de um glossário; conteúdo vagamente relacionado, como avisos; a biografia do autor; ou, em aplicações web, informações de perfil ou links de blogs relacionados.

_Exemplo:_

```html
<p>Hoje o Google revelou sobre um projeto em desenvolvimento . . . . .</p>
<aside>
  Outros posts sobre Google:
  . . .
</aside>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Code
* O elemento HTML `<code>` apresenta seu conteúdo estilizado de maneira a indicar que o texto é um pequeno fragmento de código. Por padrão, o conteúdo é exibido utilizando a fonte monoespaçada.

_Exemplo HTML:_

```html
<p>The <code>push()</code> method adds one or more elements to the end of an array and returns the new length of the array.</p>
```

_Exemplo CSS:_

code {
```html
    background-color: #eee;
    border-radius: 3px;
    font-family: courier, monospace;
    padding: 0 3px;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)


## Details e Summary
* A tag `<details>` serve para acrescentar detalhes adicionais sobre algo, mas essa informação fica escondida, sendo exibida apenas quando o usuário clicar para ler.
A tag `<summary>` serve para exibir um título para o `<details>`, que ficará sempre visível.
 
_Exemplo:_

```html
<details>
  <summary>Alguns detalhes</summary>
  <p>Mais informações sobre os detalhes.</p>
</details>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Dfn
* O elemento `<dfn>` representa uma instância de definição de um termo.

_Exemplo:_

```html
<!-- Define "A Internet" -->
<p><dfn id="def-internet">A Internet</dfn> é um sistema global de redes interconectadas que usam o Internet Protocol Suite (TCP/IP) para servir bilhões de usuários no mundo todo.
</p>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Dialog
* A tão esperada tag `<dialog>` serve para criarmos modais (aquelas janelinhas que abrem em cima do conteúdo principal).
* Por padrão, o conteúdo da tag `<dialog>` fica escondido. Quando colocamos o atributo “open”, o conteúdo aparece, centralizado na tela e flutuando sobre o conteúdo.

_Exemplo:_

```html
<dialog open>
  <p>Olá para todos!</p>
</dialog>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Footer
* Define um rodapé para o documento ou seção.

_Exemplo:_

```html
<footer>
  Algumas informações de copyright ou talvez alguma informação do autor de um <article>?
</footer> 
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Header
* O elemento `<header>` representa um grupo de suporte introdutório ou navegacional. Pode conter alguns elementos de cabeçalho mas também outros elementos como um logo, seções de cabeçalho, formulário de pesquisa, e outros.

_Exemplo:_

```html
<header>
  <h1>Título da Página Principal</h1>
  <img src="mdn-logo-sm.png" alt="MDN logo">
</header>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Main
* O elemento `<main>` define o conteúdo principal dentro do `<body>` em seu documento ou aplicação. Entende-se como conteúdo principal aquele relacionado diretamente com o tópico central da página ou com a funcionalidade central da aplicação. O mesmo deverá ser único na página, ou seja, dentro do elemento `<main>` não deverão ser incluídas seções da página que sejam comuns a todo o site ou aplicação, tais como mecanismos de navegação, informações de copyright, logotipo e campos de busca (a não ser, é claro,  caso a função principal do documento seja  fazer algum tipo de busca).

_Exemplo:_

```html
<main>
  <h1>Maçãs</h1>
  <p>A maçã é a fruta pomácea da macieira.</p>
  
  <article>
    <h2>Vermelho delicioso</h2>
    <p>Estas maçãs vermelhas brilhantes são as mais comumente encontradas em muitos supermercados.</p>
    <p>... </p>
    <p>... </p>
  </article>

  <article>
    <h2>Granny Smith</h2>
    <p>Essas suculentas maçãs verdes, são um ótimo recheio para torta de maçã.</p>
    <p>... </p>
    <p>... </p>
  </article>

</main>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Nav
* O Elemento HTML de Navegação `<nav>` representa uma seção de uma página que aponta para outras páginas ou para outras áreas da página, ou seja, uma seção com links de navegação.

_Exemplo:_

```html
<nav>
  <ul>
    <li><a href="#">Página inicial</a></li>
    <li><a href="#">Sobre</a></li>
    <li><a href="#">Contato</a></li>
  </ul>
</nav> 
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Section
* O elemento HTML `<section>` representa uma seção genérica contida em um documento HTML, geralmente com um título, quando não existir um elemento semântico mais específico para representá-lo.
* Por exemplo, um menu de navegação deve estar dentro um elemento `<nav>`, mas uma lista de resultados de pesquisa ou a exibição de um mapa e seus controles não possuem elementos específicos, e podem ser colocados dentro de uma <section>.

    * Cada `<section>` deve ser identificado, geralmente incluindo um cabeçalho (elemento `<h1>-<h6>`) como um filho do elemento `<section>`.
    * Se faz sentido distribuir separadamente o conteúdo de um elemento `<section>`, use um elemento `<article>` em seu lugar.
    * Não use o elemento `<section>` como um container genérico; para isso que a `<div>` serve, especialmente quando a seção é apenas com propósito de estilização. Uma regra de ouro é ,"usar quando uma seção deve aparecer logicamente na estrutura de um documento".

_Exemplo:_

```html
<section>
  <h1>Cabeçalho</h1>
  <p>Um monte de conteúdo incrível</p>
</section>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Time
* Essa tag é utilizada no meio de textos, e define data/hora.
* Pode ser utilizado para que softwares encontrem facilmente datas nos documentos, podendo utilizá-las para melhorar pesquisas ou se oferecer para guardar aquela data em alguma agenda.
* O conteúdo da tag é o tempo apresentado ao usuário, o que ele irá ler. A tag também pode receber o atributo datetime, que representa essa mesma data/hora no formato que computadores entendam.

_Exemplo:_

```html
<p>O evento irá ocorrer em <time datetime="2017-07-07 21:00">7 de julho de 2017 às 9 da noite</time>.</p>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#html-5---desenvolvimento-web-b%C3%A1sico)

