# Índice

[1. Div](#estrutura-b%C3%A1sica)

[2. Abbr](#accept-charset) 

[3. Article](#autocomplete) 

[4. Aside](#action)

[5. Code](#method)

[7. Details e Summary](#enctype)

[8. Dfn](#novalidate)

[9. Dialog](#target)

[10. Footer](#inputs-de-texto)

[11. Text Area](#text-area)

[12. Email, Search e Url](#email-search-e-url)

[13. Number](#number)

[14. Radio Button](#radio-button)

[15. CheckBox](#checkbox)

[16. Date, Time, Datetime-local, Month e Week](#date-time-datetime-local-month-e-week)

[17. Range](#range)

[18. Color](#color)

[19. File](#file)

[20. Button, Submit e Reset](#button-submit-e-reset)

[21. Select e DataList](#select-e-datalist)

[22. FieldSet e Legend](#fieldset-e-legend)

[23. Label](#label)

[24. Output](#output)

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
