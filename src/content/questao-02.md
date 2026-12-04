## 1. Enunciado

Em qual dos intervalos abaixo está o valor da expressão:

$$
X=\frac{2}{\sqrt{5}-\sqrt{3}}-\frac{2}{\sqrt[3]{2}}
$$

- (A) 0 e 2
- (B) 2 e 4
- (C) 4 e 6
- (D) 6 e 8
- (E) 8 e 10

## 2. Estratégia de resolução

A expressão apresenta dois denominadores irracionais.

Utilizaremos duas técnicas de racionalização:

- Multiplicação pelo conjugado, na primeira fração.
- Complementação do radical, na segunda fração.

## 3. Resolução passo a passo

### Passo 1 — Racionalizar a primeira fração

Multiplicamos o numerador e o denominador pelo conjugado:

$$
\frac{2}{\sqrt{5}-\sqrt{3}}
\cdot
\frac{\sqrt{5}+\sqrt{3}}{\sqrt{5}+\sqrt{3}}
$$

Utilizando o produto notável:

$$
(a-b)(a+b)=a^2-b^2
$$

Obtemos:

$$
\frac{2(\sqrt{5}+\sqrt{3})}{5-3}
$$

Simplificando:

$$
\boxed{\sqrt{5}+\sqrt{3}}
$$

### Passo 2 — Racionalizar a segunda fração

Multiplicamos o numerador e o denominador por uma raiz cúbica de 4:

$$
\frac{2}{\sqrt[3]{2}}
\cdot
\frac{\sqrt[3]{4}}{\sqrt[3]{4}}
$$

$$
=\frac{2\sqrt[3]{4}}{\sqrt[3]{8}}
$$

Como a raiz cúbica de 8 é igual a 2:

$$
\boxed{\frac{2}{\sqrt[3]{2}}=\sqrt[3]{4}}
$$

### Passo 3 — Reunir os resultados

Substituindo as duas expressões racionalizadas:

$$
X=\sqrt{5}+\sqrt{3}-\sqrt[3]{4}
$$

### Passo 4 — Determinar o valor aproximado

Utilizando as aproximações:

| Radical | Valor aproximado |
| --- | ---: |
| $\sqrt{5}$ | 2,236 |
| $\sqrt{3}$ | 1,732 |
| $\sqrt[3]{4}$ | 1,587 |

Portanto:

$$
X\approx2{,}236+1{,}732-1{,}587
$$

$$
X\approx2{,}381
$$

Logo:

$$
\boxed{2<X<4}
$$

### Representação gráfica do resultado

![Reta numérica destacando o intervalo entre 2 e 4](/matematica-comentada/diagramas/questao-02-intervalo.svg)

*Figura 1 — Representação do intervalo numérico que contém o resultado da expressão.*

> **Gabarito: alternativa B.**

## 4. Conhecimentos exigidos

| Conteúdo | Aplicação |
| --- | --- |
| Radiciação | Manipulação dos radicais |
| Produtos notáveis | Multiplicação pelo conjugado |
| Potenciação | Complementação do radical |
| Frações | Simplificação das expressões |
| Inequações | Identificação do intervalo |

## 5. Solução rápida para concurso

Podemos resolver a questão sem calcular aproximações decimais.

Após racionalizar os denominadores:

$$
X=\sqrt{5}+\sqrt{3}-\sqrt[3]{4}
$$

Sabemos que:

$$
\sqrt{5}>2
$$

Também sabemos que:

$$
\sqrt{3}>\sqrt[3]{4}
$$

Essa última desigualdade pode ser demonstrada elevando ambos os membros à sexta potência:

$$
(\sqrt{3})^6=27
$$

$$
(\sqrt[3]{4})^6=16
$$

Portanto:

$$
X>2
$$

Por outro lado:

$$
\sqrt{5}<3
$$

$$
\sqrt{3}<2
$$

$$
\sqrt[3]{4}>1
$$

Consequentemente:

$$
X<3+2-1=4
$$

Reunindo os resultados:

$$
\boxed{2<X<4}
$$

## 6. Revisão teórica complementar

### 6.1 — Racionalização de denominadores

Racionalizar consiste em eliminar radicais do denominador de uma fração, sem modificar seu valor.

### Caso I — Raiz quadrada simples

Para $a>0$:

$$
\frac{1}{\sqrt{a}}
=
\frac{\sqrt{a}}{a}
$$

Exemplo:

$$
\frac{3}{\sqrt{7}}
=
\frac{3\sqrt{7}}{7}
$$

### Caso II — Diferença entre radicais

Para radicandos não negativos e distintos:

$$
\frac{1}{\sqrt{a}-\sqrt{b}}
=
\frac{\sqrt{a}+\sqrt{b}}{a-b}
$$

O conjugado permite transformar uma diferença de radicais em uma diferença de quadrados.

### Caso III — Raízes de índice superior

Para $a>0$ e índice inteiro $n\geq2$:

$$
\frac{1}{\sqrt[n]{a}}
=
\frac{\sqrt[n]{a^{n-1}}}{a}
$$

Exemplo:

$$
\frac{1}{\sqrt[3]{5}}
=
\frac{\sqrt[3]{25}}{5}
$$

### 6.2 — Expoentes fracionários

Os radicais podem ser representados como potências:

$$
\sqrt[n]{a}=a^{\frac{1}{n}}
$$

Assim, para bases positivas, podemos utilizar as propriedades da potenciação para simplificar expressões com radicais.

Por exemplo:

$$
\frac{2}{\sqrt[3]{2}}
=
2^{1-\frac13}
=
2^{\frac23}
=
\sqrt[3]{4}
$$

## 7. Correlação com outras áreas

### Matemática aplicada à engenharia

A manipulação de radicais é frequentemente necessária em problemas de geometria, eletricidade e hidráulica.

Como exemplo, considere a equação da área de uma seção circular:

$$
A=\frac{\pi D^2}{4}
$$

Isolando o diâmetro:

$$
D=\sqrt{\frac{4A}{\pi}}
$$

Essa relação permite determinar o diâmetro correspondente a uma área de seção transversal conhecida.

Trata-se de uma relação geométrica, não de um método completo de dimensionamento hidráulico.

## 8. Exercício complementar

Racionalize a seguinte expressão:

$$
\frac{4}{\sqrt{7}-\sqrt{3}}
$$

<details>
<summary>Mostrar resolução</summary>

Multiplicando pelo conjugado:

$$
\frac{4(\sqrt{7}+\sqrt{3})}{7-3}
$$

Simplificando:

$$
\boxed{\sqrt{7}+\sqrt{3}}
$$

</details>

## 9. O que o examinador realmente queria avaliar?

A capacidade de reconhecer propriedades algébricas que simplificam uma expressão aparentemente complexa.

Não é necessário utilizar calculadora para resolver o problema.

O domínio das propriedades dos radicais, combinado com a análise de desigualdades, permite identificar rigorosamente o intervalo correto.