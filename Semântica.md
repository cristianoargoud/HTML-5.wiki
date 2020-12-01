# Índice

[1. Div](#estrutura-b%C3%A1sica)

[2. Abbr](#accept-charset) 

[3. Autocomplete](#autocomplete) 

[4. Action](#action)

[5. Method](#method)

[7. Enctype](#enctype)

[8. Novalidate](#novalidate)

[9. Target](#target)

[10. Inputs de Texto](#inputs-de-texto)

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

### Div Id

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

### Div Class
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

