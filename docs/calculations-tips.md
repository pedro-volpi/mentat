# Mental Calculation Tips — Multiplicação

Aritmética mental de alta performance depende menos de “truques” isolados e mais de:

1. reconhecer padrões;
2. transformar o problema em uma configuração mais fácil;
3. encadear técnicas quando necessário;
4. automatizar produtos básicos e quadrados frequentes.

A ideia é semelhante à resolução de um cubo: reconhecer o estado atual e encontrar uma transição curta para um estado solucionável.

---

# 1. Decomposição distributiva

Técnica fundamental:

\[
(a+\Delta)b = ab+\Delta b
\]

\[
(a-\Delta)b = ab-\Delta b
\]

Escolha uma decomposição que torne um dos produtos trivial.

Exemplos:

\[
19\times17=(20-1)\times17=340-17=323
\]

\[
63\times99=63(100-1)=6300-63=6237
\]

\[
47\times38=47(40-2)=1880-94=1786
\]

“Arredondar e compensar”, “usar uma âncora” etc. são apenas casos particulares desta técnica.

---

# 2. Reescalonamento conservando o produto

Multiplique um fator por \(k\) e divida o outro pelo mesmo \(k\):

\[
ab=(ka)\left(\frac{b}{k}\right)
\]

Procure fabricar \(10\), \(100\), \(1000\) etc.

Exemplos:

\[
25\times48=100\times12=1200
\]

\[
125\times32=1000\times4=4000
\]

\[
35\times16=70\times8=560
\]

Casos úteis:

\[
\times5=\times10\div2
\]

\[
\times25=\times100\div4
\]

\[
\times125=\times1000\div8
\]

Essas não são técnicas independentes; são instâncias de reescalonamento.

---

# 3. Diferença de quadrados

Quando os fatores são simétricos em torno de um centro:

\[
(a-d)(a+d)=a^2-d^2
\]

Exemplos:

\[
48\times52=50^2-2^2=2496
\]

\[
97\times103=100^2-3^2=9991
\]

\[
36\times44=40^2-4^2=1584
\]

Vale especialmente a pena quando o quadrado central é conhecido de memória.

---

# 4. Quadrados próximos de uma base

Para calcular \(n^2\) próximo de um número conveniente:

\[
(a+d)^2=a^2+2ad+d^2
\]

\[
(a-d)^2=a^2-2ad+d^2
\]

Exemplos:

\[
48^2=(50-2)^2=2500-200+4=2304
\]

\[
103^2=(100+3)^2=10000+600+9=10609
\]

\[
29^2=(30-1)^2=900-60+1=841
\]

---

# 5. Multiplicação cruzada posicional

Fallback geral quando não existe estrutura melhor.

Para:

\[
(10a+b)(10c+d)
\]

temos:

\[
100ac+10(ad+bc)+bd
\]

Ou seja:

- dezenas: \(ac\);
- cruzado: \(ad+bc\);
- unidades: \(bd\).

A ideia generaliza para números maiores através de diagonais:

Para \(abc\times def\):

\[
cf
\]

\[
bf+ce
\]

\[
af+be+cd
\]

\[
ae+bd
\]

\[
ad
\]

com os respectivos transportes.

É essencialmente uma convolução dos algarismos.

---

# Padrões especiais para dois números de dois algarismos

Considere:

\[
N_1=10a+b
\]

\[
N_2=10c+d
\]

## 6. Mesma dezena + unidades somam 10

Condições:

\[
a=c
\]

\[
b+d=10
\]

Então:

\[
(10a+b)(10a+d)=100a(a+1)+bd
\]

Regra mental:

1. multiplique a dezena por sua sucessora;
2. multiplique as unidades;
3. concatene os dois resultados, reservando dois dígitos para \(bd\).

Exemplos:

\[
43\times47
\]

\[
4\times5=20,\qquad3\times7=21
\]

\[
\boxed{2021}
\]

\[
61\times69
\]

\[
6\times7=42,\qquad1\times9=09
\]

\[
\boxed{4209}
\]

**Padrão terminal de alto valor.**

---

# 7. Mesma unidade + dezenas somam 10

Condições:

\[
b=d
\]

\[
a+c=10
\]

Então:

\[
(10a+b)(10c+b)=100(ac+b)+b^2
\]

Regra mental:

1. calcule \(ac+b\);
2. calcule \(b^2\);
3. concatene, reservando dois dígitos para \(b^2\).

Exemplo:

\[
36\times76
\]

\[
3\times7+6=27
\]

\[
6^2=36
\]

\[
\boxed{2736}
\]

Outro:

\[
32\times72
\]

\[
3\times7+2=23,\qquad2^2=04
\]

\[
\boxed{2304}
\]

**Padrão terminal de alto valor.**

---

# 8. Unidades somam 10

Se:

\[
b+d=10
\]

então:

\[
N_1+N_2=10(a+c+1)
\]

Logo, a média dos dois números termina necessariamente em \(0\) ou \(5\).

Isso frequentemente permite transformar o produto em diferença de quadrados:

\[
N_1N_2=m^2-h^2
\]

onde:

\[
m=\frac{N_1+N_2}{2}
\]

\[
h=\frac{|N_1-N_2|}{2}
\]

Exemplo:

\[
43\times57
\]

\[
=50^2-7^2
\]

\[
=2500-49
\]

\[
=2451
\]

**Padrão de transição:** não resolve necessariamente sozinho, mas frequentemente leva a diferença de quadrados.

---

# 9. Mesma dezena

Se:

\[
a=c
\]

os números estão próximos e vale testar diferença de quadrados.

Exemplo:

\[
42\times48
\]

\[
=(45-3)(45+3)
\]

\[
=45^2-3^2
\]

\[
=2025-9
\]

\[
=2016
\]

A condição sozinha não gera uma fórmula terminal, mas facilita encontrar um centro comum.

---

# 10. Mesma unidade

Se:

\[
b=d
\]

então:

\[
N_1-N_2=10(a-c)
\]

A diferença entre os números é múltipla de 10, o que às vezes produz uma diferença de quadrados conveniente.

Exemplo:

\[
36\times46
\]

\[
=(41-5)(41+5)
\]

\[
=41^2-25
\]

\[
=1656
\]

Novamente: é um padrão de transição, não necessariamente uma solução direta.

---

# 11. Números somam 100

Para dois números de dois algarismos, isso ocorre tipicamente quando:

\[
a+c=9
\]

\[
b+d=10
\]

Então:

\[
N_1N_2
=
50^2-
\left(\frac{N_1-N_2}{2}\right)^2
\]

Exemplos:

\[
47\times53
\]

\[
=50^2-3^2
\]

\[
=2491
\]

\[
36\times64
\]

\[
=50^2-14^2
\]

\[
=2500-196
\]

\[
=2304
\]

Quanto mais próximos de 50, melhor.

---

# 12. Dígitos invertidos

Para:

\[
10a+b
\]

e

\[
10b+a
\]

temos:

\[
N_1+N_2=11(a+b)
\]

e:

\[
N_1-N_2=9(a-b)
\]

Isso pode produzir uma diferença de quadrados conveniente.

Exemplo:

\[
37\times73
\]

\[
\frac{37+73}{2}=55
\]

\[
\frac{73-37}{2}=18
\]

portanto:

\[
37\times73=55^2-18^2
\]

\[
=3025-324
\]

\[
=2701
\]

Não é um padrão terminal universal; é uma possível transição.

---

# Hierarquia mental

Ao encontrar uma multiplicação, procure aproximadamente nesta ordem:

1. Há reescalonamento óbvio que cria \(10\), \(100\) ou \(1000\)?
2. Os números são simétricos em torno de algum centro fácil?
3. É um quadrado próximo de uma base conhecida?
4. Há algum padrão especial de dois algarismos?
   - mesma dezena + unidades somam 10;
   - mesma unidade + dezenas somam 10;
   - unidades somam 10;
   - mesma dezena;
   - mesma unidade;
   - soma 100;
   - dígitos invertidos.
5. Algum número pode ser escrito facilmente como \(A\pm\Delta\)?
6. Se nada funcionar, use multiplicação cruzada posicional.

---

# Performance

Não existe uma técnica secreta geral muito além disso.

A maior parte do ganho posterior vem de:

\[
\boxed{\text{técnicas básicas}
+\text{reconhecimento de padrões}
+\text{encadeamento}
+\text{automatização}}
\]

Vale automatizar especialmente:

- tabuada básica;
- produtos frequentes de dois dígitos por um dígito;
- quadrados, idealmente pelo menos até \(50^2\), e progressivamente até \(100^2\);
- complementos para \(10\), \(100\) e \(1000\).

O objetivo não é descobrir uma fórmula nova para cada multiplicação, mas reconhecer rapidamente:

\[
C_{\text{atual}}
\rightarrow
C_{\text{mais simples}}
\rightarrow
\cdots
\rightarrow
C_{\text{solucionável}}.
\]

Uma técnica pode ser usada apenas para transformar o problema e imediatamente entregar o novo estado para outra técnica.
