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

## Documento HTML 5 Básico

_Exemplo:_

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <title>Título</title>
    <meta charset="UTF-8" />
</head>
<body>

</body>
</html>
```
* `<!DOCTYPE html>` - indica ao navegador que este é um documento HTML5;
* `<html>` - elemento raiz de uma página HTML;
    * `lang="pt-br"` - define o tipo de linguagem da página;
* `<head>` - elemento onde colocamos informações sobre o documento;
* `<title>` - indica o título da página. Esse título aparece na aba do navegador;
* `<meta>` - elemento opcional. Ele indica ao navegador algumas informações sobre o documento; 
* `<body>` - é o corpo do documento.

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Comentários
* Para incluir comentários utilize `<!--` para abrir o comentário e `-->` para fechar.

_Exemplo:_

```html
<!-- nada aqui será interpretado pelo navegador -->
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Negrito
* Deixa o texto em negrito. A tag semântica do negrito é: `<strong>`.

_Exemplo:_

```html
Meu texto em <b>Negrito</b>
```

_Saída:_

Meu texto em <b>Negrito</b>

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Itálico
* Deixa o texto em itálico. A tag semântica do itálico é: `<em>`.

_Exemplo:_

```html
Meu texto em <i>Itálico</i>
```

_Saída:_

Meu texto em <i>Itálico</i>

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Sublinhado
* Deixa o texto sublinhado. Indica um texto que foi inserido.

_Exemplo:_

```html
Meu texto <ins>Sublinhado</ins>
```

_Saída:_

Meu texto <ins>Sublinhado</ins>

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Riscado
* Deixa o texto riscado.

_Exemplo:_

```html
Meu texto <del>Riscado</del>
```

_Saída:_

Meu texto <del>Riscado</del>

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Pequeno
* Deixa um texto pequeno.

_Exemplo:_

```html
Meu texto <small>Pequeno</small>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Acima
* Deixa o texto um pouco acima do texto comum.

_Exemplo:_

```html
Meu texto <sup>Acima</sup>
```

_Saída:_

Meu texto <sup>Acima</sup>

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Abaixo
* Deixa o texto um pouco abaixo do texto comum.

_Exemplo:_

```html
Meu texto <sub>Abaixo</sub>
```

_Saída:_

Meu texto <sub>Abaixo</sub>

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Citação
* Marca uma citação.

_Exemplo:_

```html
Meu texto <q>Citação</q>
```

_Saída:_

Meu texto <q>Citação</q>

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Parágrafo
* Define um parágrafo.

_Exemplo:_

```html
Meu texto <p>Parágrafo</p>
```

_Saída:_

Meu texto <p>Parágrafo</p>

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Quebra de Linha
* Indica que o navegador deve pular uma linha. 

_Exemplo:_

```html
Meu texto <br />Quebra de Linha
```

_Saída:_

Meu texto <br />Quebra de Linha

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Títulos
* Define um título de um texto.
* O título principal é definido pelo `<h1>`. Caso tenha um subtítulo, utilizaremos a tag `<h2>` até o `<h6>`.
* Como H1 é o título principal e H2 indicaria o título de algum assunto de H1, a fonte de H2 é menor que H1, e assim por diante.

_Exemplo:_

```html
<h1>Meu Titulo H1</h1> 
<h2>Meu Titulo H2</h2> 
<h3>Meu Titulo H3</h3> 
```

_Saída:_

<h1>Meu Titulo H1</h1> 
<h2>Meu Titulo H2</h2> 
<h3>Meu Titulo H3</h3> 

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Linha Horizontal
* Imprime uma linha horizontal, utilizada para definir uma mudança no conteúdo.

_Exemplo:_

```html
Linha Horizontal<hr /> 
```

_Saída:_

Linha Horizontal<hr /> 

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Span
* Define uma seção no texto. Não tem efeito na formatação, utilizado muito com o CSS.

_Exemplo:_

```html
<span>Texto Span</span> 
```

_Saída:_

<span>Texto Span</span> 

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

##  Bdo
* Podemos utilizar para definir que o texto deverá ser renderizado em uma determinada direção.
* O atributo “dir” no exemplo acima tem o valor “rtl” (Right to Left - direita para esquerda), indicando que o texto será renderizado nesta direção.

_Exemplo:_

```html
<bdo dir="rtl" >Meu Texto</bdo>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#html-5---desenvolvimento-web-b%C3%A1sico)








