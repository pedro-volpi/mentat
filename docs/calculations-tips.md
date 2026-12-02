# Aritmética mental — Multiplicação

Métodos consagrados:

- Fatoração e reagrupamento.
- Reescalonamento conservando o produto.
- Método da base comum (Close-Together Method).
- Diferença de quadrados.
- Prefixos iguais e unidades complementares.
- Multiplicação por diagonais com transporte progressivo.

## 1. Fatoração e reagrupamento

Decomponha um dos fatores em fatores menores, de modo que cada multiplicação intermediária seja fácil.

$$
a(bc)=(ab)c
$$

Particularmente útil quando permite substituir uma multiplicação difícil por sucessivas multiplicações por 2, 3, 5 etc.

**Exemplos:**

$$
37\times24=37\times3\times8
=111\times8=888
$$

$$
123\times36=123\times4\times9
=492\times9=4428
$$

$$
47\times15=47\times3\times5
=141\times5=705
$$

Não vale a pena quando a fatoração é difícil de reconhecer ou produz operações intermediárias igualmente difíceis.

## 2. Reescalonamento conservando o produto

Multiplique um fator e divida o outro pela mesma constante.

$$
ab=(ka)\left(\frac bk\right)
$$

Dois objetivos possíveis:

- fabricar um fator conveniente;
- aproximar os fatores para aplicar outra técnica.

### Fabricar um fator conveniente

$$
25\times48=100\times12=1200
$$

$$
125\times384=1000\times48=48000
$$

$$
75\times124=300\times31=9300
$$

Conversões frequentes:

| Multiplicador | Operação equivalente |
|---|---|
| 5 | ×10 ÷2 |
| 25 | ×100 ÷4 |
| 50 | ×100 ÷2 |
| 75 | ×300 ÷4 |
| 125 | ×1000 ÷8 |
| 250 | ×1000 ÷4 |
| 625 | ×10000 ÷16 |

### Aproximar os fatores

O reescalonamento pode ser empregado como uma transição para a diferença de quadrados ou para o método da base comum.

$$
24\times96=48\times48=48^2
$$

$$
26\times96=52\times48
=50^2-2^2=2496
$$

$$
624\times156=312\times312
=312^2
$$

Não é necessário que o reescalonamento resolva diretamente o problema: basta que produza uma configuração mais conveniente.

## 3. Método da base comum (Close-Together Method)

Escolha uma base conveniente $B$, próxima de ambos os fatores.

$$
x=B+\Delta x,\qquad y=B+\Delta y
$$

Então:

$$
xy=B(x+y-B)+ \Delta x \Delta y
$$

Ou, equivalentemente:

$$
\boxed{xy=B(B+ \Delta x + \Delta y) + \Delta x \Delta y}
$$

A vantagem sobre a expansão distributiva convencional é reduzir o problema a apenas dois produtos: um envolvendo a base conveniente e outro envolvendo os desvios.

A base pode ser qualquer número de multiplicação fácil, não necessariamente uma potência de 10.

### Fatores abaixo da base

$$
97\times94
$$

Base 100, desvios −3 e −6.

$$
=100(97-6)+3\times6
$$

$$
=9100+18=9118
$$

### Fatores acima da base

$$
1007\times1013
$$

Base 1000, desvios +7 e +13.

$$
=1000(1007+13)+7\times13
$$

$$
=1020000+91=1020091
$$

### Fatores em lados opostos da base

$$
997\times1008
$$

$$
=1000(997+8)-3\times8
$$

$$
=1005000-24=1004976
$$

### Base arbitrária

$$
408\times407
$$

Base 400, desvios +8 e +7.

$$
=400\times415+56
$$

$$
=166000+56=166056
$$

### Encadeamento com reescalonamento

$$
672\times157
$$

Reescalonando:

$$
=336\times314
$$

Aplicando a base 300:

$$
=300\times350+36\times14
$$

$$
=105000+504=105504
$$

### Caso particular: cálculo de quadrados

Para $x=B+d$:

$$
\boxed{x^2=B(2x-B)+d^2}
$$

Equivalentemente:

$$
x^2=(x-d)(x+d)+d^2
$$

Escolha $d$ de modo que um dos fatores seja conveniente.

$$
48^2=50\times46+2^2
=2300+4=2304
$$

$$
87^2=90\times84+3^2
=7560+9=7569
$$

$$
223^2=200\times246+23^2
=49200+529=49729
$$

$$
1004^2=1000\times1008+4^2
=1008016
$$

Esta abordagem geralmente é mais econômica que desenvolver o quadrado do binômio termo a termo.

## 4. Diferença de quadrados

Quando os fatores estão próximos de um centro cujo quadrado seja conhecido ou fácil de calcular:

$$
\boxed{(m-h)(m+h)=m^2-h^2}
$$

Onde:

$$
m=\frac{x+y}{2}
$$

$$
h=\frac{|x-y|}{2}
$$

**Exemplos:**

$$
48\times52=50^2-2^2=2496
$$

$$
487\times493=490^2-3^2=240091
$$

$$
997\times1003=1000^2-3^2=999991
$$

### Padrões de reconhecimento

- Fatores próximos e de mesma paridade: centro inteiro e desvio pequeno.
- Fatores cuja soma é múltipla de 10: centro terminado em 0 ou 5.
- Fatores cuja soma é 100, 200, 1000 etc.: centro particularmente conveniente.

A técnica perde sua vantagem quando calcular os dois quadrados é mais difícil que efetuar a multiplicação original.

## 5. Prefixos iguais e unidades complementares

Generalização de um padrão ensinado por Arthur Benjamin.

Para dois números com o mesmo prefixo $a$ e unidades cuja soma seja 10:

$$
x=10a+b
$$

$$
y=10a+c
$$

$$
b+c=10
$$

Temos:

$$
\boxed{xy=100a(a+1)+bc}
$$

Multiplique o prefixo pelo seu sucessor e concatene o produto das unidades, reservando dois algarismos para este último.

**Exemplos:**

$$
43\times47
$$

$$
4\times5=20,\qquad3\times7=21
$$

$$
\boxed{2021}
$$

$$
123\times127
$$

$$
12\times13=156,\qquad3\times7=21
$$

$$
\boxed{15621}
$$

$$
1234\times1236
$$

$$
123\times124=15252,\qquad4\times6=24
$$

$$
\boxed{1525224}
$$

A multiplicação dos prefixos pode ser resolvida recursivamente por outra técnica.

### Caso particular: quadrados de números terminados em 5

$$
\boxed{(10a+5)^2=100a(a+1)+25}
$$

$$
85^2=72\,|\,25=7225
$$

$$
125^2=156\,|\,25=15625
$$

$$
995^2=9900\,|\,25=990025
$$

## 6. Multiplicação por diagonais com transporte progressivo

Método predominante nas competições de multiplicação de números grandes.

A vantagem não é algébrica, mas operacional: produzir progressivamente os algarismos definitivos do resultado, sem acumular grandes produtos parciais na memória.

### Algoritmo

Partindo da direita para a esquerda:

1. Some os produtos pertencentes à diagonal atual e o transporte anterior.
2. Registre o último algarismo como definitivo.
3. Transporte o restante para a próxima diagonal.

Para números com três algarismos:

$$
\overline{abc}\times\overline{def}
$$

As diagonais são:

| Ordem | Diagonal |
|---|---|
| 0 | $cf$ |
| 1 | $bf+ce$ |
| 2 | $af+be+cd$ |
| 3 | $ae+bd$ |
| 4 | $ad$ |

### Exemplo

$$
347\times628
$$

| Diagonal com transporte | Total | Algarismo | Transporte |
|---|---:|---:|---:|
| $7\times8$ | 56 | 6 | 5 |
| $5+4\times8+7\times2$ | 51 | 1 | 5 |
| $5+3\times8+4\times2+7\times6$ | 79 | 9 | 7 |
| $7+3\times2+4\times6$ | 37 | 7 | 3 |
| $3+3\times6$ | 21 | 21 | — |

$$
\boxed{217916}
$$

### Generalização para blocos

O algoritmo não precisa operar sobre algarismos individuais.

É possível trabalhar em base 100, agrupando dois algarismos por bloco, ou em bases ainda maiores, desde que os produtos entre blocos sejam suficientemente fáceis.

$$
1234\times5678
$$

Separe:

$$
12\,|\,34
$$

$$
56\,|\,78
$$

| Diagonal com transporte | Total | Bloco | Transporte |
|---|---:|---:|---:|
| $34\times78$ | 2652 | 52 | 26 |
| $26+12\times78+34\times56$ | 2866 | 66 | 28 |
| $28+12\times56$ | 700 | 700 | — |

$$
\boxed{700\,|\,66\,|\,52=7006652}
$$

A versão em blocos permite encadear técnicas: cada produto interno pode ser resolvido por reescalonamento, diferença de quadrados, base comum etc.

É particularmente útil quando produtos de dois algarismos já são rápidos. Caso contrário, trabalhar com algarismos individuais tende a exigir menos memória de trabalho.

## Referências

- Arthur Benjamin e Michael Shermer. Secrets of Mental Math.
  - Chapter 0: Quick Tricks.
  - Chapter 2: Mental Multiplication.
  - Chapter 8: Advanced Multiplication.
  - https://penguinrandomhousehighereducation.com/book/?isbn=9780307338402

- Daniel Timms. How to Multiply Large Numbers in Your Head.
  - https://worldmentalcalculation.com/how-to-multiply-large-numbers-in-your-head-cross-multiplication/

- Global Mental Calculation Association. Mental Calculation Skills.
  - https://mentalcalculation.org/overview/mental-calculation-skills

- Mental Calculation World Cup 2024: Results.
  - https://worldmentalcalculation.com/2024/09/20/mental-calculation-world-cup-2024-results/
