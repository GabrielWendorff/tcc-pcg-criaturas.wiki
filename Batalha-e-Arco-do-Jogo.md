# Batalha e Arco do Jogo

Batalha 1×1 por turnos, com equipe de até 3. Serve ao encontro selvagem e ao duelo com guardião: há
um sistema de combate só. Detalhes no [README do módulo](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/batalha/README.md).

## O arco

```mermaid
flowchart TD
    A[Nova partida com seed] --> B[Mirela oferece 3 criaturas da seed]
    B --> C[Mato alto: batalhar, capturar, pescar, montar a equipe]
    C --> D[Dulce, guardiã do sítio]
    D -->|venceu| E[Selo e tela de VITÓRIA]
    D -->|equipe inteira caiu| F[Tela de DERROTA]
    C -->|equipe inteira caiu| F
    F --> G[Volta ao último save]
    G --> C
```

O jogo salva sozinho ao receber a primeira criatura e antes de cada duelo, para a derrota sempre
ter para onde voltar. A tela de vitória mostra os dados da seed e a coerência do bestiário contra
o sorteio independente da mesma seed.

Hoje só a Dulce existe, e vencê-la encerra o jogo. Anselmo, Otávio e o duelo final estão no
[Roteiro](Roteiro).

## Stats e golpes vêm do corpo

Não há tabela por espécie, e o gerador não é tocado. Quem tem garras bate mais forte porque a garra
veio de `P(garras | animal, elemento)`.

| Origem | Efeito |
|---|---|
| Fórmula de vigor | vida |
| Garras | ataque e o golpe Rasgar: forte, pode errar |
| Escamas | defesa e o golpe Couraça: sobe a defesa |
| Asas | velocidade e o golpe Rasante: age primeiro |
| Nadadeiras | esquiva e o golpe Deslize: sobe a esquiva |
| Variante do traço | escala o stat e o golpe |
| Porte | compacto: mais defesa e vida; alongado: mais velocidade |
| Elemento | um golpe próprio e a vantagem; não dá stat |

O contrapeso já existia: cada traço que fortalece também aumenta a evasão na captura. Uma criatura
sem traços é fraca, porém fácil de pegar.

## Regras

```
dano  = poder_efetivo × (ataque / defesa) × escala × vantagem × lado × variação
acerto = precisão do golpe × (1 - esquiva do alvo)
```

- **Elementos:** cada um é forte contra 2 (×1,5) e fraco contra 2 (×0,75). São valores suaves porque
  o que está disponível depende da seed, e um ×2 poderia criar um guardião quase impossível.
- **Turno:** prioridade do golpe, depois velocidade. Capturar, usar isca, usar item e trocar gastam o
  turno, e a criatura revida.
- **Captura:** a fração de vida do adversário entra na fórmula. Enfraquecer melhora a chance, mas zerar
  a vida faz a criatura fugir.
- **Vida:** persiste entre batalhas. A Mirela cura de graça e as poções funcionam na batalha e na bolsa.
- **Sem XP nem níveis:** a força vem de qual criatura se tem. A coleção é a progressão, e ler o
  bestiário é a habilidade principal.

Todos os números estão em [`data/batalha/`](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/data/batalha/balanceamento.json).

## Guardiões

O guardião é autoral: NPC, selo, elementos da região e percentil de força. A **equipe** dele vem do
bestiário da seed, escolhida por percentil. Seed diferente dá guardião diferente, com dificuldade
parecida.

## Balanceamento

[`simular_batalha.gd`](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/tools/simular_batalha.gd) joga batalhas automáticas e falha se um critério não
for atendido. Medido com 1000 seeds e 5000 batalhas:

| Critério | Meta | Medido |
|---|---|---|
| Turnos no duelo com a Dulce | 3 a 8 | 7,61 |
| Vitórias de uma equipe mediana de 3 | 55% a 80% | 77,1% |
| Criatura invencível | nenhuma | nenhuma (maior taxa: 97,5%) |
| Mesma seed e ações, mesma batalha | sim | sim |

Só com a primeira criatura, a vitória cai para cerca de 8%: capturar é necessário na prática.

A equipe do simulador é jogada por uma IA que não cura, não troca e não busca vantagem de elemento.
O número é um piso de jogabilidade, e não uma previsão de como pessoas jogam: isso depende do playtest.
