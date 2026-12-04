## 1. Enunciado adaptado

Um triângulo isósceles tem lados de medidas 5 cm, 5 cm e 8 cm. Determine, aproximadamente, a distância entre o incentro $I$ e o baricentro $G$.

(A) 0,1 cm · (B) 0,3 cm · (C) 0,5 cm · (D) 0,7 cm · (E) 0,9 cm.

## 2. Estratégia

Seja $ABC$ o triângulo, com $AB=AC=5$ e $BC=8$. Denominamos $M$ o ponto médio da base. Por simetria, a altura $AM$ também é mediana e bissetriz interna do ângulo em $A$. Os centros $I$ e $G$ estão sobre essa reta. Assim, basta determinar a distância de cada centro até a base.

## 3. Resolução passo a passo

### Passo 1 — Calcular a altura

Como $BM=MC=4$, aplicamos o teorema de Pitágoras no triângulo retângulo $ABM$:

$$
AM^2+4^2=5^2
$$

$$
h=AM=\sqrt{25-16}=3\ \text{cm}
$$

### Passo 2 — Localizar o baricentro

O baricentro divide cada mediana na razão 2:1, contando a partir do vértice. Portanto, a distância entre $G$ e a base é um terço da altura:

$$
GM=\frac{AM}{3}=1\ \text{cm}
$$

### Passo 3 — Localizar o incentro

O incentro é o centro da circunferência inscrita. A distância perpendicular entre ele e qualquer lado é o raio $r$ dessa circunferência.

A área do triângulo é

$$
S=\frac{8\cdot3}{2}=12\ \text{cm}^2.
$$

Seu semiperímetro é

$$
s=\frac{5+5+8}{2}=9\ \text{cm}.
$$

Utilizando $S=rs$, obtemos

$$
IM=r=\frac{S}{s}=\frac{12}{9}=\frac43\ \text{cm}.
$$

### Passo 4 — Calcular a distância solicitada

Os pontos estão sobre a mesma altura. Assim:

$$
IG=|IM-GM|=\left|\frac43-1\right|=\frac13\ \text{cm}.
$$

> **Gabarito: alternativa B.** A distância exata é $1/3$ cm, aproximadamente 0,3 cm.

## 4. Conhecimentos exigidos

| Conteúdo | Aplicação |
| --- | --- |
| Simetria | Identificar o alinhamento dos centros |
| Teorema de Pitágoras | Calcular a altura |
| Medianas | Localizar o baricentro |
| Bissetrizes | Localizar o incentro |
| Área e semiperímetro | Determinar o raio inscrito |

## 5. Solução rápida para concurso

$$
h=\sqrt{5^2-4^2}=3
$$

$$
GM=\frac33=1,\qquad IM=\frac{8\cdot3/2}{9}=\frac43
$$

$$
\boxed{IG=\frac13\approx0{,}3\ \text{cm}}
$$

## 6. Revisão teórica complementar

### Centros notáveis de um triângulo

| Centro | Interseção | Propriedade |
| --- | --- | --- |
| Baricentro | Medianas | Divide cada mediana em 2:1 |
| Incentro | Bissetrizes internas | Equidistante dos lados |
| Circuncentro | Mediatrizes | Equidistante dos vértices |
| Ortocentro | Alturas | Encontro das alturas |

No triângulo isósceles, esses centros pertencem ao eixo de simetria. Eles não precisam coincidir. No triângulo equilátero, os quatro coincidem.

### Por que a área é igual ao produto do raio pelo semiperímetro?

Ligando o incentro aos três vértices, dividimos o triângulo em três triângulos menores. Cada um tem como altura o mesmo raio $r$, pois a circunferência inscrita é tangente a cada lado.

$$
S=\frac{ar}{2}+\frac{br}{2}+\frac{cr}{2}=r\frac{a+b+c}{2}=rs.
$$

### Generalização para um triângulo isósceles

Se os lados iguais medem $a$ e a base mede $b$, com $0<b<2a$, então

$$
h=\sqrt{a^2-\frac{b^2}{4}},\quad S=\frac{bh}{2},\quad s=\frac{2a+b}{2}.
$$

Logo,

$$
IM=\frac{bh}{2a+b},\qquad GM=\frac h3.
$$

Subtraindo as posições:

$$
\begin{aligned}
IG&=\left|\frac{bh}{2a+b}-\frac h3\right|\\
&=\boxed{\frac{2h|b-a|}{3(2a+b)}}.
\end{aligned}
$$

Quando $a=b$, a distância é zero: o triângulo é equilátero.

### Correlação com a engenharia — centroide geométrico

O baricentro de um triângulo corresponde ao centroide de uma lâmina triangular homogênea. Esse conceito é importante para analisar a geometria de seções e localizar centros de área. Em situações reais, o centro de massa também depende da distribuição de massa. O incentro, por sua vez, permite determinar a maior circunferência que cabe no interior de um triângulo.

<details><summary>Exercício complementar: lados iguais de 10 cm e base de 16 cm</summary>

A figura é semelhante à da questão, na escala 2:1. Todas as distâncias lineares dobram; portanto, $IG=2/3$ cm.

</details>
