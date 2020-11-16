## Estrutura Básica
* A tag de formulário `<form>` pode aceitar vários tipos de atributos, com os quais poderemos, por exemplo, configurar como o formulário irá enviar as informações digitadas para o servidor.

_Exemplo:_

```html
<form>
  <!-- campos do formulario -->
</form>
```

## accept-charset
* É utilizado para definir qual o charset será utilizado pelo formulário. Por exemplo: utf-8

_Exemplo:_

```html
<form accept-charset="utf-8"></form>
```

## autocomplete
* Utilizado para sugerir valores para o que estamos digitando, com base em valores que foram digitados anteriormente. 

_Exemplo:_

```html
<form autocomplete="on">
  <input type="text" name="email">
</form>
```

## action
* Este atributo especifica para onde os dados do formulário serão enviados. Normalmente será o link de uma página no servidor:

_Exemplo:_

```html
<form action="http://www.servidor.com.br/cadastro/usuario.php"></form>
```

## method
* Especifica o método do HTTP que será utilizado para a submissão (get ou post).

_Exemplo:_

```html
<form action="http://www.servidor.com.br/cadastro/usuario.php" method="post"></form>
```

## enctype
* Especifica quando os dados do formulário precisam ser codificados antes de serem enviados ao servidor.
* Esse parâmetro só funciona para métodos do tipo POST

_Exemplo:_

```html
<form action="http://www.servidor.com.br/cadastro/usuario.php" method="post" enctype="multipart/form-data"></form>
```

## novalidate
* Impede a validação dos campos antes da submissão.

_Exemplo:_

```html
<form novalidate></form>
```

## target
* Assim como na tag <a>, o target indica onde a página de destino será aberta.

_Exemplo:_

```html
<form target="_blank"></form>
```

## Inputs de Texto e Text Area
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












