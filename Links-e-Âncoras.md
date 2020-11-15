## Links para Arquivos
* Utiliza-se a tag `href` para referenciar o link;

_Exemplo:_

```html
<a href="contato.html" >Contato</a>
<a href="sobre.html" >Sobre</a>
```

_Saída:_

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/href01.png)


## Links para Páginas
* Em href também podemos passar links de outros sites, como:

_Exemplo:_

```html
<a href="google.com" >Google</a>
```

_Saída:_

<a href="google.com" >Google</a>

* Por padrão os links sempre serão abertos na mesma aba/janela. Para abrir em uma nova aba/janela, passamos o atributo `target` com o valor “_blank”.

_Exemplo:_

```html
<a href="google.com" target="_blank" >Google</a>
```

## Download de Arquivos
* Se quisermos fazer download de algum arquivo, podemos passar o endereço do arquivo em `href` e passar para a tag `<a>` o atributo “download”.

_Exemplo:_

```html
<a download href="contatos.txt" >Download Contatos</a>
```

## Âncora
* Outro uso muito poderoso da tag <a> é a criação de âncoras na página.
* Ao clicar em um link a página irá rolar até o conteúdo marcado com a âncora.
* Para isso, basta passar um atributo “id” com um nome para o elemento que se quer localizar, e passar esse nome no href com “#”.

_Exemplo:_

```html
  <a href="#title1">Titulo do Texto </a>

  <h2 id="title1">Titulo do Texto </h2>
  <p>
    Texto exemplo para referenciar um link
  </p>
```
