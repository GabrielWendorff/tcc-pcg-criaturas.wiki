# Métricas de Coerência

RF08, implementado em [`metricas_coerencia.gd`](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/procedural/creatures/metricas_coerencia.gd). São três
famílias de medida, com propósitos diferentes, mais a nota por criatura. As seções abaixo descrevem a v1,
medida em 04/11/2026 com a seed 123456789. A comparação com a v2 está em [Três braços](#três-braços).

## Informação mútua: o teste da hipótese

`I(primário; derivado)`, em bits, contra o sorteio independente. Sob independência, `I` tende a 0.
Com n=5000:

| Par | Condicionado | Independente | Razão |
|---|---|---|---|
| elemento → porte | 0,118 | 0,002 | 68× |
| elemento → paleta | 0,577 | 0,003 | 181× |
| elemento → matiz | 1,300 | 0,008 | 163× |
| elemento → cor (paleta e matiz) | 1,601 | 0,049 | 33× |
| animal → morfologia | 1,182 | 0,017 | 69× |

O porte tem a menor informação mútua porque seu viés é o mais suave. É calibração, não defeito:
endurecer a tabela aumenta a coerência da silhueta e reduz a variedade.

> **Atenção ao n.** O estimador é enviesado para cima quando há mais células que observações. Com
> n=100, até dados independentes exibem `I` alto: 1,675 bits em elemento → cor. O bestiário jogável
> tem n≈100, mas a estimativa de `I` exige n ≥ 5000.

## Coerência por moda: descritiva

Fração de criaturas cujo derivado caiu no valor mais provável da sua condicional. **O máximo não é
100%**, e sim o teto imposto pelas próprias tabelas: se `P(vermelho | fogo) = 0,40`, nenhum gerador
correto passa de cerca de 44% no matiz. Perseguir 100% destruiria a variedade.

Com n=100:

| Dimensão | Observado | Teto das tabelas | Independente |
|---|---|---|---|
| porte | 32,0% | 36,8% | 22,0% |
| paleta | 60,0% | 55,0% | 16,0% |
| matiz | 42,0% | 43,7% | 11,0% |
| morfologia | 85,8% | 85,1% | 60,0% |
| variante | 44,0% | 41,0% | 25,6% |

Valores acima do teto são oscilação de amostra em n=100. É esta a medida usada na tela de vitória,
por ser válida nesse tamanho de amostra.

## Unicidade: definição operacional

Distância de Hamming sobre o vetor de atributos: duas criaturas são distintas quando diferem em
pelo menos `k` posições. Com k=3 e n=100: **91 de 100 distintas**, nenhuma duplicata exata.

Unicidade **não** mede qualidade: descorrelacionar aumenta a dispersão, e o sorteio independente
produz mais criaturas distintas. É a coerência que separa variedade de ruído, que é o ponto do
trabalho frente a No Man's Sky.

## Nota por criatura

[`nota_coerencia.gd`](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/procedural/creatures/nota_coerencia.gd) calcula a surpresa `-log2 P(derivados | primários)`, em bits.
As outras medidas descrevem o bestiário inteiro; esta responde por uma criatura. É calculada das
tabelas e não consome RNG. Pela régua da v2, com n=5000, são atípicas 10,2% das criaturas da v2,
10,8% da v1 e 81,8% do sorteio independente.

## Três braços

Medido em 09/11/2026 com [`comparar_bracos.gd`](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/tools/comparar_bracos.gd). Informação mútua com n=5000,
média de 10 seeds.

| Medida | Independente | v1 | v2 |
|---|---|---|---|
| I(elemento; porte) | 0,003 | 0,115 | 0,126 |
| I(animal; porte) | 0,003 | 0,003 | 0,029 |
| I(elemento; paleta) | 0,004 | 0,569 | 0,570 |
| I(elemento; matiz) | 0,009 | 1,304 | 1,310 |
| I(elemento; cor) | 0,050 | 1,599 | 1,600 |
| I(animal; perfil morfológico) | 0,016 | 1,187 | **1,169** |
| I(animal; garras) | 0,001 | 0,234 | 0,292 |
| I(animal; escamas) | 0,001 | 0,414 | **0,404** |
| Sem nenhum traço | 19,7% | 12,6% | 7,0% |
| Asas e nadadeiras juntas | 5,8% | 2,6% | 1,3% |
| Pares cobertos em n=100, média | 50,6 | 50,6 | 64 em toda seed |
| Distintas em n=100, média de 100 seeds | | 84,9 | 87,5 |
| Distintas em n=5000, média de 3 seeds | | 1214 | **1186** |

**Três medidas caíram contra a v1**, em negrito, e o critério fixado antes de escrever a v2 era "sem
queda". As folgas do script (0,02 bit e 3%) foram definidas depois de ver esses números. A justificativa:
o valor exato das tabelas empata no perfil morfológico (1,1510 e 1,1513), e uma simulação externa com outro
RNG também empata no perfil e nas distintas. No Godot, a v1 mede cerca de 0,02 bit a mais do que o viés
do estimador explica; a causa não foi investigada a fundo. O registro completo está em
[`mudancas-estruturais.md`](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/docs/mudancas-estruturais.md).

## Limite destas medidas

Todas medem o bestiário **contra as próprias tabelas**, que são escritas pelo autor: mostram que o
gerador amostra fielmente e que há correlação, mas não que uma pessoa percebe as criaturas como
coerentes. Para isso está planejado um **teste cego** no playtest: pessoas tentam adivinhar o
elemento pelo sprite, comparando os três braços do gerador.

## Reproduzir

```bash
godot --headless --path . -s res://tools/test_gerador.gd
godot --headless --path . -s res://tools/test_gerador_v2.gd
godot --headless --path . -s res://tools/comparar_bracos.gd -- --unicidade   # leva minutos
godot --headless -s res://tools/exportar_bestiario.gd -- --n 5000 --out /tmp/b.json
python3 tools/analise.py /tmp/b.json --csv out/ --graficos out/
```
