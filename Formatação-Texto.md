# Índice

[1. Operadores Aritméticos](#operadores-aritm%C3%A9ticos)

[2. Operador de Concatenação](#operador-de-concatena%C3%A7%C3%A3o) 

[3. Operadores de Comparação](#operadores-de-compara%C3%A7%C3%A3o) 

[4. Operadores Lógicos](#operadores-l%C3%B3gicos)

[5. Operador Ternário](#operador-tern%C3%A1rio)

[6. Tabela Verdade](#tabela-verdade)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)

***

## Documento HTML 5 Básico

_Exemplo:_

```
<!DOCTYPE html>
<html>
<head>
    <title>Título</title>
    <meta charset="utf-8" />
</head>
<body>

</body>
</html>
```
* `<!DOCTYPE html>` - indica ao navegador que este é um documento HTML5;
* `<html>` - elemento raiz de uma página HTML;
* `<head>` - elemento onde colocamos informações sobre o documento;
* `<title>` - indica o título da página. Esse título aparece na aba do navegador;
* `<meta>` - elemento opcional. Ele indica ao navegador algumas informações sobre o documento; 
* `<body>` - é o corpo do documento.

## Comentários
* Para incluir comentários utilize `<!--` para abrir o comentário e `-->` para fechar.

_Exemplo:_

```
<!-- nada aqui será interpretado pelo navegador -->
```

## Negrito
* Deixa o texto em negrito. A tag semântica do negrito é: `<strong>`.

_Exemplo:_

```
Meu texto em <b>Negrito</b>
```

_Saída:_

Meu texto em <b>Negrito</b>

## Itálico
* Deixa o texto em itálico. A tag semântica do itálico é: `<em>`.

_Exemplo:_

```
Meu texto em <i>Itálico</i>
```

_Saída:_

Meu texto em <i>Itálico</i>

## Sublinhado
* Deixa o texto sublinhado. Indica um texto que foi inserido.

_Exemplo:_

```
Meu texto <ins>Sublinhado</ins>
```

_Saída:_

Meu texto <ins>Sublinhado</ins>

## Riscado
* Deixa o texto riscado.

_Exemplo:_

```
Meu texto <del>Riscado</del>
```

_Saída:_

Meu texto <del>Riscado</del>

## Pequeno
* Deixa um texto pequeno.

_Exemplo:_

```
Meu texto <small>Pequeno</small>
```

## Acima
* Deixa o texto um pouco acima do texto comum.

_Exemplo:_

```
Meu texto <sup>Acima</sup>
```

_Saída:_

Meu texto <sup>Acima</sup>

## Abaixo
* Deixa o texto um pouco abaixo do texto comum.

_Exemplo:_

```
Meu texto <sub>Abaixo</sub>
```

_Saída:_

Meu texto <sub>Abaixo</sub>

## Citação
* Marca uma citação.

_Exemplo:_

```
Meu texto <q>Citação</q>
```

_Saída:_

Meu texto <q>Citação</q>

## Parágrafo
* Define um parágrafo.

_Exemplo:_

```
Meu texto <p>Parágrafo</p>
```

_Saída:_

Meu texto <p>Parágrafo</p>

## Quebra de Linha
* Indica que o navegador deve pular uma linha. 

_Exemplo:_

```
Meu texto <br />Quebra de Linha
```

_Saída:_

Meu texto <br />Quebra de Linha

## Títulos
* Define um título de um texto.
* O título principal é definido pelo `<h1>`. Caso tenha um subtítulo, utilizaremos a tag `<h2>` até o `<h6>`.
* Como H1 é o título principal e H2 indicaria o título de algum assunto de H1, a fonte de H2 é menor que H1, e assim por diante.

_Exemplo:_

```
<h1>Meu Titulo H1</h1> 
<h2>Meu Titulo H2</h2> 
<h3>Meu Titulo H3</h3> 
```

_Saída:_

<h1>Meu Titulo H1</h1> 
<h2>Meu Titulo H2</h2> 
<h3>Meu Titulo H3</h3> 

## Linha Horizontal
* Imprime uma linha horizontal, utilizada para definir uma mudança no conteúdo.

_Exemplo:_

```
Linha Horizontal<hr /> 
```

_Saída:_

Linha Horizontal<hr /> 

## Span
* Define uma seção no texto. Não tem efeito na formatação, utilizado muito com o CSS.

_Exemplo:_

```
<span>Texto Span</span> 
```

_Saída:_

<span>Texto Span</span> 

##  Bdo
* Podemos utilizar para definir que o texto deverá ser renderizado em uma determinada direção.
* O atributo “dir” no exemplo acima tem o valor “rtl” (Right to Left - direita para esquerda), indicando que o texto será renderizado nesta direção.

_Exemplo:_

```
<bdo dir="rtl" >Meu Texto</bdo>
```





