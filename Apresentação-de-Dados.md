# Índice

[1. Documento HTML 5 Básico](#documento-html-5-b%C3%A1sico)

[2. Comentários](#coment%C3%A1rios) 

[3. Negrito](#negrito) 

[4. Itálico](#it%C3%A1lico)

[5. Sublinhado](#sublinhado)

[6. Riscado](#riscado)

[7. Pequeno](#pequeno)

[8. Acima](#acima)

[9. Abaixo](#abaixo)

[10. Citação](#cita%C3%A7%C3%A3o)

[11. Parágrafo](#par%C3%A1grafo)

[12. Quebra de Linha](#quebra-de-linha)

[13. Títulos](#t%C3%ADtulos)

[13. Span](#span)

[14. Bdo](#bdo)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#html-5---desenvolvimento-web-b%C3%A1sico)

***

## Listas Ordenadas
* Indica uma lista ordenada por números ou letras. Para isso utilizamos a tag `<ol>` para criar a lista, e cada item da lista é indicado pela tag `<li>`
* Podemos passar um atributo “type” para a tag `<ol>` para indicar o tipo de ordenação que queremos.

```
type="1" - lista por números
type="A" - lista por letras maiúsculas
type="a" - lista por letras minúsculas
type="I" - lista por números romanos maiúsculos
type="i" - lista por números romanos minúsculos
```

_Exemplo:_

```html
<ol>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ol>
```

_Saída:_

<ol>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ol>

## Listas Não Ordenadas
* Indica uma lista ordenada sem números.

_Exemplo:_

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>
```

_Saída:_

<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>

## Listas de Descrição
* Essas listas são formadas pela tag `<dl>`
* O nome de um termo `<dt>`
* A descrições sobre esse termo `<dd>`

_Exemplo:_

```html
<dl>
  <dt>HTML</dt>
  <dd>- HyperText Markup Language</dd>
  <dt>CSS</dt>
  <dd>- Cascading Style Sheet</dd>
</dl>
```

_Saída:_

<dl>
  <dt>HTML</dt>
  <dd>- HyperText Markup Language</dd>
  <dt>CSS</dt>
  <dd>- Cascading Style Sheet</dd>
</dl>

## Progress e Meter
* Para representar o progresso utiliza-se a tag `<progress>`.
* Passar o valor total do progresso no atributo “max”, e o valor do progresso em “value”.

_Exemplo:_

```html
<progress value="30" max="100" ></progress>
```

_Saída:_

<progress value="30" max="100" ></progress>

