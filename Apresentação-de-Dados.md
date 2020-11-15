# Índice

[1. Listas Ordenadas](#listas-ordenadas)

[2. Listas não Ordenadas](#listas-n%C3%A3o-ordenadas) 

[3. Listas de Descrição](#listas-de-descri%C3%A7%C3%A3o) 

[4. Progress e Meter](#progress-e-meter)

[5. Table](#table)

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

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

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

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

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

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Progress e Meter
* Para representar o progresso utiliza-se a tag `<progress>`.
* Passar o valor total do progresso no atributo “max”, e o valor do progresso em “value”.

_Exemplo Progress:_

```html
<progress value="30" max="100" ></progress>
```

_Saída:_

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/meter.png)

* É possível indicar quais valores são considerados altos e baixos com os atributos "high" e "low".

_Exemplo Meter:_

```html
<meter value="30" max="100" low="40" high="90"></meter>
```

_Saída:_

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/meterlow.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)


## Table
* Para iniciar uma tabela utilizamos a tag `<table>`.
* Linhas são definidas pela tag `<tr>`.
* Dentro de cada linha temos as colunas, que são definidas pela tag `<td>`.
* Opcionalmente caso queira definir melhor a separação do cabeçalho e o corpo da tabela, pode-se utilizar as tags `<thead>` e `<tbody>`. 
* Para indicar o título de uma tabela, utiliza-se a tag `<th>` no lugar de `<td>`.

_Exemplo:_

```html
<table>
  <thead>
  <tr>
    <th>Nome</th>
    <th>Sobrenome</th>
    <th>Idade</th>
  </tr>
  </thead>
  <tbody>
  <tr>
    <td>João</td>
    <td>Silva</td>
    <td>28</td>
  </tr>
  <tr>
    <td>Maria</td>
    <td>Souza</td>
    <td>23</td>
  </tr>
  </tbody>
</table>
```

_Saída:_

<table>
  <thead>
  <tr>
    <th>Nome</th>
    <th>Sobrenome</th>
    <th>Idade</th>
  </tr>
  </thead>
  <tbody>
  <tr>
    <td>João</td>
    <td>Silva</td>
    <td>28</td>
  </tr>
  <tr>
    <td>Maria</td>
    <td>Souza</td>
    <td>23</td>
  </tr>
  </tbody>
</table>

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#html-5---desenvolvimento-web-b%C3%A1sico)

