# Índice

[1. Imagens](#imagens)

[2. Figure e FigureCaption](#figure-e-figurecaption) 

[3. Audio](#audio) 

[4. Video](#video)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#html-5---desenvolvimento-web-b%C3%A1sico)

***

## Imagens
* O atributo `alt` serve para descrever uma imagem. Essa descrição será exibida caso haja algum problema ao carregar a imagem.
* Para alterar as dimensões da imagem utiliza-se os atributos width e height.

_Exemplo:_

```html
<img src="html5.png" alt="Imagem" width="100" height="100" />
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/html52.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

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

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/html53.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Audio
* O atributo `controls` indica que os controles, como play/pause, devem ser exibidos.
* A tag `<source>` indica o arquivo a ser executado. Caso o navegador não reconheça um tipo de arquivo, ele irá ler o próximo.
* Outros atributos muito usados são o `autoplay`, que faz a mídia ser executada assim que for carregada, e o `loop`, que indica se a mídia deve reiniciar assim que ela acabar de ser executada.

_Exemplo:_

```html
<audio controls>
  <source src="horse.ogg" type="audio/ogg">
  <source src="horse.mp3" type="audio/mpeg">
  Your browser does not support the audio tag.
</audio>
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/audio.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Video
* A tag `<video>` funciona da mesma maneira que a tag `<audio>`, com a diferença que a tag também aceita os atributos width e height para definir largura e altura do vídeo.
* Um atributo muito usado também é o `poster`,  nele é passado o endereço de uma imagem que será exibida enquanto o vídeo carrega, ou enquanto o usuário não der Play.

_Exemplo:_

```html
<video width="320" height="240" controls>
  <source src="movie.mp4" type="video/mp4">
  <source src="movie.ogg" type="video/ogg">
</video>
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/video.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#html-5---desenvolvimento-web-b%C3%A1sico)
