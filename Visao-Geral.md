# Visão Geral

## Trade-off central

Toda decisão do projeto se situa entre três objetivos:

| | Escala | Coerência semântica | Desempenho em tempo real |
|---|---|---|---|
| Jogos comerciais | sim | não | sim |
| Trabalhos acadêmicos | não | sim | não |
| **Esta proposta** | ~100 criaturas por seed | sim, medida | geração abaixo de 2 s |

A escala aqui é modesta de propósito: o trabalho investiga se dá para ter coerência sem pagar
em desempenho, e não quantas criaturas cabem num mundo.

## Contribuição: atributos correlacionados

Os atributos derivados (porte, cor, garras, escamas, asas, nadadeiras) são sorteados com
probabilidade condicionada aos primários (elemento e animal base).

- **Fogo + Gato** tende a cores quentes e garras.
- **Água + Peixe** tende a cores frias, escamas e nadadeiras.

É uma tendência, não uma regra: a geração continua estocástica, e combinações inusitadas como
fogo + peixe existem de propósito. Nesses casos as probabilidades se adaptam, e o peixe de fogo
tem menos chance de nadadeiras que o de água.

## Referencial teórico

- **Hendrikx et al. (2013):** survey taxonômico de PCG em 6 camadas. Localiza a proposta nas
  camadas de *game bits* (sprites e paletas) e *game systems* (bestiário).
- **Togelius et al. (2011):** PCG baseado em busca, com funções de avaliação evolutivas. É a
  referência para justificar por que a proposta **não** usa busca: o custo computacional, e por
  isso opta por regras probabilísticas condicionadas.
- **Shaker, Togelius & Nelson (2016):** geração adaptativa orientada à experiência do jogador.
  A diferença é que aqui a coerência é entre atributos da criatura, e não entre conteúdo e perfil
  do jogador.

## Jogos analisados

- **Minecraft:** ruído de Perlin e geração estocástica pura.
- **No Man's Sky:** escala extrema sem coerência entre atributos, que é o problema central a
  resolver.
- **Spelunky:** templates autorais com aleatoriedade controlada, princípio adotado na camada
  autoral fixa.

## O jogo

O jogador escolhe uma seed, recebe a primeira criatura na vila, captura e pesca outras para montar
uma equipe e enfrenta guardiões. Ler o corpo da criatura importa: o que ela tem define como
luta e como escapa. O gerador é o ponto de interesse do jogo, e o resto existe para que ele seja
usado e visto.
