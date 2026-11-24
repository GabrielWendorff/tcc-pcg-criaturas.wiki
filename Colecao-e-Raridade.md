# Coleção e Raridade

O que faz o jogador querer jogar mais uma vez. A referência veio de três jogos: Pokémon (o shiny raro
e completar a Pokédex), Steal an Egg do Roblox (raridades de Comum a Divino e uma coleção que rende) e
Stardew Valley (ciclo curto, pouca punição). O desenho completo e o que ficou de fora estão em
[`docs/jogabilidade.md`](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/docs/jogabilidade.md).

## A raridade é a probabilidade condicionada

Não existe tabela de raridade. A raridade de uma criatura é a **surpresa** do sorteio dela, a mesma
nota por criatura da [vitrine](Metricas-de-Coerencia): −log2 P(derivados | primários), em bits. Uma
criatura é rara porque o modelo condicionado quase nunca a produz.

| Nível | Regra | Quantas por seed (seeds de teste) |
|---|---|---|
| COMUM | surpresa abaixo do limiar de atípica (`data/modelo_v2.json`) | 88 a 90 |
| RARA | atípica: acima do limiar, cerca de 1 em 10 do modelo | 7 a 9 |
| LENDÁRIA | as 3 maiores surpresas da seed, entre as atípicas | 3 |

A ficha mostra a chance do sorteio exato: 2 elevado aos bits, como em "LENDÁRIA · 1 em 222.043".
A classificação é calculada uma vez, depois da geração, sem RNG: o bestiário de nenhuma seed muda, e
as métricas continuam medindo o mesmo objeto. A regra está em
[`RaridadeSorteio`](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/encontro/regras/raridade_sorteio.gd).

```mermaid
flowchart LR
    G[GeradorCriaturas] --> B[Bestiário da seed]
    B --> N[NotaCoerencia: surpresa em bits]
    N --> R[RaridadeSorteio: comum, rara, lendária]
    R --> E[Encontro: cartaz, som e brilho]
    R --> F[Ficha: 1 em N]
    R --> BE[Bestiário: raras e lendárias registradas]
    R --> V[Vitória: quantas lendárias faltam]
```

## No jogo

- **Encontro raro:** cartaz "CRIATURA RARA!" ou "CRIATURA LENDÁRIA!", som próprio, título na cor da
  raridade e a moldura do retrato pulsando.
- **Nova espécie:** a primeira captura de uma criatura sobe o cartaz "NOVA ESPÉCIE! BESTIÁRIO n/100".
- **Marcos:** registrar 3, 6, 10, 15, 25, 40, 60 e 100 espécies dá itens e gold, uma vez cada. Os
  números estão em `data/captura/colecao.json`.
- **Bestiário (N):** o cabeçalho conta REGISTRADAS, RARAS e LENDÁRIAS; o número das raras fica verde e
  o das lendárias dourado.
- **Vitória:** resumo da coleção, quantas lendárias ainda faltam e a opção **OUTRA SEED**, que abre o
  menu direto no jogo novo.

## Batalha: vantagem à vista

Cada golpe mostra, ao lado do nome, o selo **EFICAZ ×1.5** em verde ou **FRACO ×0.75** em vermelho
contra o adversário em campo, em todos os cartões ao mesmo tempo.

## Testes

`tools/test_colecao.gd` confere os níveis em três seeds, que raras e lendárias somam as atípicas, que
nenhuma não-lendária é mais improvável que uma lendária, o determinismo, que classificar não altera o
bestiário, os marcos e os glifos da fonte.
