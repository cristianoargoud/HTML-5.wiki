# Índice

[1. Estrutura Básica](#estrutura-b%C3%A1sica)

[2. Accept-charset](#accept-charset) 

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

## Estrutura Básica
* A tag de formulário `<form>` pode aceitar vários tipos de atributos, com os quais poderemos, por exemplo, configurar como o formulário irá enviar as informações digitadas para o servidor.

_Exemplo:_

```html
<form>
  <!-- campos do formulario -->
</form>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## accept-charset
* É utilizado para definir qual o charset será utilizado pelo formulário. Por exemplo: utf-8

_Exemplo:_

```html
<form accept-charset="utf-8"></form>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## autocomplete
* Utilizado para sugerir valores para o que estamos digitando, com base em valores que foram digitados anteriormente. 

_Exemplo:_

```html
<form autocomplete="on">
  <input type="text" name="email">
</form>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## action
* Este atributo especifica para onde os dados do formulário serão enviados. Normalmente será o link de uma página no servidor:

_Exemplo:_

```html
<form action="http://www.servidor.com.br/cadastro/usuario.php"></form>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## method
* Especifica o método do HTTP que será utilizado para a submissão (get ou post).

_Exemplo:_

```html
<form action="http://www.servidor.com.br/cadastro/usuario.php" method="post"></form>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## enctype
* Especifica quando os dados do formulário precisam ser codificados antes de serem enviados ao servidor.
* Esse parâmetro só funciona para métodos do tipo POST

_Exemplo:_

```html
<form action="http://www.servidor.com.br/cadastro/usuario.php" method="post" enctype="multipart/form-data"></form>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## novalidate
* Impede a validação dos campos antes da submissão.

_Exemplo:_

```html
<form novalidate></form>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## target
* Assim como na tag <a>, o target indica onde a página de destino será aberta.

_Exemplo:_

```html
<form target="_blank"></form>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Inputs de Texto
* Para escrever um pequeno texto é utilizado a tag `<input />`. Note que ela não tem uma tag de fechamento, ela mesma se fecha.
* Quando não passamos o atributo "type", por padrão ele será do tipo “text”.

_Exemplo:_

```html
<input type="text" />
```
* Outras atributos podem ser utilizados são eles:
   * **placeholder** - texto que aparece quando o campo está vazio;
   * **maxlength** - quantidade máxima de caracteres;
   * **required** - indica que o campo é necessário, não permitindo submeter o formulário se o campo estiver em branco;
   * **disabled** - deixa o campo desabilitado;
   * **readonly** - impede edições no campo, permitindo apenas que o usuário leia o valor.

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Text Area
* Para permitir que o usuário escreva mais de uma linha, utilize a tag `<textarea></textarea>`
* No "textarea" pode-se passar os atributos `rows` e `cols` para indicar quantas linhas e colunas o campo irá exibir.

_Exemplo:_

```html
<textarea>Meu Texto</textarea>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Email, Search e Url
* Em dispositivos que exibem teclado na tela, como smartphones e tablets, esses tipos fazem com que o teclado exibido seja diferente. 
* O tipo “email” exibe uma tecla @.
* O tipo “url”  exibe uma tecla “.com”.

_Exemplo:_

```html
<input type="email" />
<input type="search" />
<input type="url" />
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Number
* Indica um campo do tipo número. 
* Em computadores o campo fica com botões para aumentar e diminuir o número.
* Em dispositivos com teclado virtual é exibido um teclado numérico.

_Exemplo:_

```html
<input type="number" />
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Radio Button
* Cria um Radio Button, onde pode ser selecionada apenas uma opção.
* Ambos `input` possuem o mesmo nome. Isso faz com que o navegador entenda que ambos pertencem ao mesmo campo. 

_Exemplo:_

```html
<form>
  <input type="radio" name="sexo" checked="checked" /> Homem
  <input type="radio" name="sexo" /> Mulher
</form>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## CheckBox
* o CheckBox serve para selecionar mais de uma opção.

_Exemplo:_

```html
<h2>Escolha quantas cores você desejar.</h2>
<form>
  <input type="checkbox" name="cor1" /> Azul
  <input type="checkbox" name="cor2" /> Vermelho
  <input type="checkbox" name="cor3" /> Amarelo
</form>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Date, Time, Datetime-local, Month e Week
* Serve para selecionar datas e tempo.

### Date

_Exemplo:_

```html
<input type="date" />
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/date.png)

### Time

_Exemplo:_

```html
<input type="time" />
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/time.png)

### Datetime

_Exemplo:_

```html
<input type="datetime-local" />
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/datetime.png)

### Month

_Exemplo:_

```html
<input type="month" />
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/month.png)

### Week

_Exemplo:_

```html
<input type="week" />
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/week.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Range
* Permite escolher um valor entre os valores mínimo e máximo passados.

_Exemplo:_

```html
<input type="range" min="0" max="10" />
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/range.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Color
* Abre uma paleta de cores para a seleção de uma cor.

_Exemplo:_

```html
<input type="color" />
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/color.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## File
* Permite que a seleção de um arquivo.

_Exemplo:_

```html
<input type="file" />
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/file.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Button, Submit e Reset
* Esses tipos criam um botão.

_Exemplo:_

```html
<input type="button" value="Botão" />
```
* Parâmetros Adicionais:
    * **“submit”** -  é usado para enviar o formulário.
    * **“reset”** -  serve para reiniciar o formulário. _(Cuidado, pois ao clicar o formulário inteiro será apagado!)_

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/botao.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Select e DataList
* A tag `<select>` nos permite criar uma lista onde podemos selecionar um item.
* Cada uma das opções é criada pela tag `<option>`.
* O atributo `value` da tag `<option>` é o valor a ser enviado ao servidor, e o valor escrito dentro da tag é o que será exibido ao usuário.

_Exemplo:_

```html
<select>
  <option value="html">HTML 5</option>
  <option value="css">CSS 3</option>
  <option value="js">JavaScript</option>
</select>
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/select.png)

* Com a tag `DataList` é possível um efeito parecido, mas ela funciona em conjunto com a tag `input`.
* A tag `<datalist>` também recebe um conjunto de `<option>`, mas ela também tem um id para identificá-la.

_Exemplo:_

```html
<input list="browsers" name="browser">
  <datalist id="browsers">
    <option value="Internet Explorer">
    <option value="Firefox">
    <option value="Chrome">
    <option value="Opera">
    <option value="Safari">
  </datalist>
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/datalist.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## FieldSet e Legend
* Serve para criar um campo dentro do formulário para poder melhor organizar os campos.
* A tag `<legend>` serve para dar um título à seção.

_Exemplo:_

```html
<fieldset>
  <legend>Cadastro</legend>
  Nome: <input type="text"><br>
  Email: <input type="text"><br>
</fieldset>
```
![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/fieldset.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Label
* A tag `<label>` serve para dar nomes aos campos.
* Se passar o id do `input` no atributo `“for”`, indica ao navegador que o Label é referente àquele campo. 
* Quando o usuário clicar no texto do Label, o input receberá o foco, permitindo que o usuário já entre com os dados.

_Exemplo:_

```html
<form autocomplete="on">
  <label for="email">Email</label>
  <input type="text" id="email">
</form>
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/label.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Output
* Esse campo serve para exibir a saída de alguma entrada.

_Exemplo:_

```html
<form oninput="x.value=parseInt(a.value)+parseInt(b.value)">
0 <input type="range" id="a" value="50"> 100
+
<input type="number" id="b" value="50">
=
<output name="x" for="a b"></output>
</form>
```

* Neste exemplo, foi utilizado o range e um campo de número que o usuário pode mudar à vontade.
* Conforme os valores forem alterados, o campo output exibe o resultado da soma realizada em JavaScript.

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/output.png)


[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#html-5---desenvolvimento-web-b%C3%A1sico)


