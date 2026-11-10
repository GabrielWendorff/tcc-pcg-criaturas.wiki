# Gerador de Criaturas

Implementado em [`gerador_criaturas.gd`](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/procedural/creatures/gerador_criaturas.gd), com as
tabelas em [`data/`](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/data/README.md).

## Fluxo

```mermaid
flowchart LR
    S([world_seed]) --> SI[seed de cada criatura]
    SI --> E[elemento]
    SI --> A[animal base]
    E --> P["porte ~ P(porte | elemento)"]
    A --> B[body_id: silhueta]
    P --> B
    E --> PA["paleta ~ P(paleta | elemento)"]
    E --> M["matiz ~ P(matiz | elemento)"]
    E --> F["traços ~ P(traço | animal, elemento)"]
    A --> F
    E --> V["variante ~ viés por elemento"]
    F --> V
```

Cada criatura recebe uma seed derivada da seed do mundo, o que isola a amostragem de uma criatura
das demais. Mesma seed, mesmo tamanho e mesmo modo produzem o mesmo bestiário, criatura por criatura.

## Atributos

| Tipo | Atributo | Valores |
|---|---|---|
| Primário | elemento | fogo, água, terra, ar, planta, elétrico, gelo, sombra |
| Primário | animal base | gato, peixe, ave, réptil, roedor, inseto, anfíbio, canino |
| Derivado | porte | compacto, médio, esbelto, alongado |
| Derivado | paleta | quente, fria, terrosa, vibrante, neutra |
| Derivado | matiz | 10 cores, de vermelho a branco |
| Derivado | morfologia | garras, escamas, asas, nadadeiras, cada uma com 4 variantes |

Os primários são sorteados de forma independente entre si. É uma escolha: fogo + peixe é tão
provável quanto água + peixe, e os casos inusitados mostram as condicionais se adaptando.

## Como cada derivado é sorteado

**Categóricos (porte, paleta, matiz):** amostragem pela distribuição condicionada ao elemento.

**Morfologia:** um evento de Bernoulli por traço, com probabilidade aditiva e limitada:

```
P(traço | animal, elemento) = clamp(base[animal][traço] + mod[elemento][traço], 0,02, 0,98)
```

O limite mantém a geração estocástica: nada é impossível nem garantido. Por exemplo,
`P(nadadeiras | peixe, água) = 0,92 + 0,20`, limitado a 0,98, e `P(nadadeiras | peixe, fogo) =
0,92 - 0,15 = 0,77`.

**Variante:** se o traço existe, o modelo é sorteado com viés do elemento. Fogo puxa garras
agressivas e terra, escamas em placas.

**Porte primeiro:** é o único derivado que muda a silhueta, e não a superfície. Por ele, o
condicionamento aparece na leitura mais imediata da criatura: um monstro de terra tende a ser
atarracado, e um de ar, esguio, antes de qualquer cor.

## Três braços

- **v2 (`CONDICIONADO_V2`):** o modelo das partidas novas (seção abaixo).
- **v1 (`CONDICIONADO`):** o fluxo descrito acima. Continua reproduzível, conferido por hash.
- **Independente:** a hipótese nula. Sorteia os derivados das distribuições **marginais**, com as
  mesmas proporções globais, mas sem correlação com os primários.

A v1 e o independente partem dos mesmos primários e consomem o RNG na mesma ordem. A comparação
entre eles é pareada, e a única diferença observável é o próprio condicionamento. A v2 troca os
primários ao estratificar, e por isso se compara com os outros por distribuição.

## Da criatura ao pixel

O par (animal, porte) indexa uma de 32 máscaras de pixel art. As máscaras não carregam cor: um
índice codifica contorno, sombra, base e brilho, e um shader aplica a rampa calculada de (matiz,
paleta). O mesmo arquivo serve a todas as criaturas, com custo de memória proporcional às silhuetas
e não às combinações de cor. É o que sustenta escala e coerência sem pagar em desempenho.

## Versão 2

Parâmetros em [`data/modelo_v2.json`](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/data/modelo_v2.json). Sem busca e sem rejeição: o custo segue
linear no número de criaturas.

- **Bestiário estratificado.** Cada par elemento×animal entra uma vez, e o restante vem dos priors.
  A ordem é embaralhada com o RNG da seed.
- **Traços em cadeia.** O sorteio segue a ordem asas, nadadeiras, garras e escamas, e cada traço
  conhece os anteriores:

```
P(traço | animal, elemento, anteriores) =
    clamp(base + mod + efeitos dos anteriores, 0,02, 0,98)
```

- **Porte pelo animal.** `P(porte | animal, elemento)` é proporcional a `viés_elemento^1,1 × fator_animal`.
- **Nota por criatura.** A surpresa `-log2 P(derivados | primários)`, em bits, calculada das tabelas.
  Acima de 14 bits, o percentil 90 da própria v2, a criatura é atípica. O jogador vê isso apertando
  E no bestiário.

O save guarda o modelo em que a partida nasceu: um save antigo continua na v1.

## Limitações conhecidas

- **Paleta e matiz não se conhecem.** Ambos dependem só do elemento, e cerca de 6,6% das criaturas
  têm cores que destoam, como paleta fria com matiz vermelho. O critério de "destoar" é uma
  definição nossa. A correção ficou fora do escopo da v2.
- **Mais condicionamento custa variedade.** Em n=5000, a v2 mede 2,3% menos criaturas distintas que a
  v1 ([Métricas de Coerência](Metricas-de-Coerencia)).
