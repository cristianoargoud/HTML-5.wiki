## Imagens
* O atributo `alt` serve para descrever uma imagem. Essa descrição será exibida caso haja algum problema ao carregar a imagem.
* Para alterar as dimensões da imagem utiliza-se os atributos width e height.

_Exemplo:_

```html
<img src="html5.png" alt="Imagem" width="100" height="100" />
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/html5_2.png)

## Figure e FigureCaption
* A tag `<figure>` é utilizado para marcar uma foto.
* A tag `<figure>` pode receber a tag `<figurecaption>` para criar uma legenda para a imagem.

_Exemplo:_

```html
<figure>
  <img src="imagens/html5.png" />
  <figcaption>Figura 1. - Logo do HTML5</figcaption>
</figure>
```
