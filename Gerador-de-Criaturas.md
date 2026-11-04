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

## Dois modos

- **Condicionado:** a proposta do trabalho.
- **Independente:** a hipótese nula. Sorteia os derivados das distribuições **marginais**, com as
  mesmas proporções globais, mas sem correlação com os primários.

Os dois partem dos mesmos primários e consomem o RNG na mesma ordem. A comparação é pareada, e a
única diferença observável é o próprio condicionamento.

## Da criatura ao pixel

O par (animal, porte) indexa uma de 32 máscaras de pixel art. As máscaras não carregam cor: um
índice codifica contorno, sombra, base e brilho, e um shader aplica a rampa calculada de (matiz,
paleta). O mesmo arquivo serve a todas as criaturas, com custo de memória proporcional às silhuetas
e não às combinações de cor. É o que sustenta escala e coerência sem pagar em desempenho.

## Limitações conhecidas

- **Só garras têm arte.** Escamas, asas e nadadeiras são sorteadas e medidas, e a ficha marca
  `(sem arte)` para que a tela não contradiga o dado.
- **Cobertura não garantida.** Por estimativa a partir das tabelas, 100 criaturas cobrem em média
  50,5 dos 64 pares elemento×animal.
- **Traços independentes entre si.** Cerca de 13% das criaturas não têm nenhum traço (42% dos
  roedores), e cerca de 2,4% têm asas e nadadeiras juntas.
- **Paleta e matiz não se conhecem.** Ambos dependem só do elemento, e cerca de 6,6% das criaturas
  têm cores que destoam, como paleta fria com matiz vermelho. O critério de "destoar" é uma
  definição nossa.

## Versão 2 (planejada)

Novo modo, mantendo a versão atual reproduzível para comparar três braços: independente, v1 e v2.

- Bestiário estratificado, garantindo os 64 pares elemento×animal
- Dependência entre traços, por sorteio em cadeia
- `P(porte | animal, elemento)`
- Nota de coerência por criatura, pela surpresa `-log P(derivados | primários)`

Sem busca e sem rejeição, o que preserva o argumento de custo frente a Togelius et al. (2011).
