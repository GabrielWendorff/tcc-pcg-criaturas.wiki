# Arquitetura

Quatro camadas alimentadas por uma seed. A separação principal é entre o que é fixo em toda
partida e o que a seed produz.

```mermaid
flowchart TB
    S([Seed do mundo])
    subgraph C1["Camada 1: Núcleo Autoral (fixo)"]
        A1[Mapas, NPCs, diálogos, guardiões, lojas, chegada]
    end
    subgraph C2["Camada 2: Gerador de Criaturas"]
        A2[Tabelas condicionadas] --> A3[Bestiário de ~100 criaturas]
    end
    subgraph C3["Camada 3: Ambientação"]
        A4[Vegetação, bolsas perdidas, pontos de interesse]
    end
    subgraph C4["Camada 4: Apresentação"]
        A5[Menu, exploração, encontro, batalha, pesca, lojas, diálogo]
    end
    S --> A2
    S --> A4
    A1 --> A5
    A3 --> A5
    A4 --> A5
    A3 -->|bestiário condiciona| A4
    A3 -->|equipes de guardião e iniciais| A1
```

| Camada | Pasta | Muda com a seed? |
|---|---|---|
| 1. Núcleo Autoral | `autoral/` | não; a exceção declarada é a equipe do guardião, lida do bestiário |
| 2. Gerador de Criaturas | `procedural/creatures/`, `data/` | sim |
| 3. Ambientação | `procedural/ambiance/` | sim, condicionada ao bestiário |
| 4. Apresentação | `presentation/` | não gera nada; só lê |

`sistemas/` guarda o que vive fora de qualquer cena: `Save`, `Opcoes`, `Bolsa`, `RegistroSessao`, `Audio` e
`ControlesToque`, os únicos autoloads. A régua para entrar ali é o tempo de vida maior que o da cena.

## Diagrama C4

### Nível 1: contexto

```mermaid
flowchart TB
    J(["Jogador<br/>joga no navegador, no celular ou no PC"])
    A(["Autor<br/>escreve código, tabelas e conteúdo"])
    subgraph S["Sistema: RPG PCG - Coerência Semântica"]
        JG["Jogo Godot<br/>gera o bestiário pela seed e roda a partida"]
    end
    GH["GitHub<br/>código, Wiki e GitHub Actions"]
    IT["itch.io<br/>hospeda as builds públicas"]
    J -->|joga| IT
    IT -->|serve a build Web| JG
    A -->|push e PR| GH
    GH -->|CI: testes, gdlint, builds; butler publica| IT
```

### Nível 2: containers

```mermaid
flowchart TB
    subgraph B["Navegador ou PC do jogador"]
        P["Página do itch.io<br/>HTML + script de recarga do WebGL"]
        E["Motor Godot 4.7<br/>WebAssembly ou binário nativo"]
        PCK["Pacote do jogo (.pck)<br/>GDScript, JSON de tabelas, arte gerada"]
        U[("user://<br/>saves em 3 slots, opções, log JSONL<br/>IndexedDB no navegador")]
        P --> E
        E --> PCK
        E <--> U
    end
    subgraph CI["GitHub Actions"]
        T["testes: 22 suítes headless"]
        L["analise-estatica: gdlint"]
        BD["builds: Linux, Windows, Web"]
        PB["publicar-itch: butler push"]
        T --> BD --> PB
    end
    PB -->|html5, windows, linux| P
```

### Nível 3: componentes do jogo

```mermaid
flowchart LR
    subgraph Autoloads["sistemas/ (autoloads)"]
        SV[Save] --- OP[Opcoes] --- BO[Bolsa] --- RS[RegistroSessao] --- AU[Audio] --- CT[ControlesToque]
    end
    subgraph Gerador["procedural/creatures/"]
        TP[TabelasProbabilidade] --> GC[GeradorCriaturas] --> CR[Criatura]
        CR --> NC[NotaCoerencia]
    end
    subgraph Jogo["presentation/"]
        MU[Mundo] --> GE[GerenciadorEncontro]
        MU --> PE[GerenciadorPesca]
        GE --> MB[MotorBatalha]
        GE --> RA[RaridadeSorteio]
        MU --> TB[Telas: bestiário, bolsa, loja, pausa]
    end
    GC --> GE
    NC --> RA
    CT -.->|botões de controle virtuais| Jogo
    SV <--> MU
```

O nível 4 (código) é o próprio repositório: cada módulo tem um README, listados abaixo.

## Mapa do código

```
autoral/        mapas (vila e fábrica), NPCs, diálogos, tutoriais, guardiões, lojas, cutscenes
arte/           máscaras indexadas, shader de paleta, cenário, interface
data/           tabelas do modelo (raiz) e balanceamento de jogo (captura/, pesca/, batalha/, itens/, economia/)
procedural/
  creatures/    gerador (v1 e v2), tabelas, métricas, nota por criatura, paleta
  ambiance/     Camada 3: vegetação e bolsas perdidas pela seed
presentation/
  exploracao/   mundo, jogador, câmera, HUD, pausa
  encontro/     roteiro, captura, tela de batalha
  batalha/      regra de combate e telas do arco
  chegada/      a abertura com o ônibus
  loja/         compra com gold
  pesca/ dialogo/ tutorial/ equipamento/ bolsa/ mapa/ menu/
sistemas/       save, opções, bolsa, log de sessão, áudio, controles de toque
tools/          testes, simulador, geradores de arte e mapa
docs/           GDD, plano, pendências, mudanças estruturais
```

## Regras que organizam o código

**A mecânica lê o modelo; o modelo não conhece a mecânica.** Captura, pesca e batalha derivam
seus números dos atributos já sorteados, sem nenhuma tabela por espécie. Nenhuma delas altera o
bestiário, e por isso as métricas continuam medindo o mesmo objeto.

```mermaid
flowchart LR
    G[GeradorCriaturas] --> C[Criatura]
    C --> AF[AfinidadeCriatura: evasão na captura]
    C --> PP[PerfilPesca: como nada]
    C --> FC[FichaCombate: stats e golpes]
    C --> R[CreatureSpriteRenderer: o que se vê]
```

**Regra pura em `regras/`.** Cada módulo separa a regra, sem cena e testável sem abrir o jogo, da
apresentação. O `MotorBatalha` resolve um turno e devolve eventos; quem desenha só os percorre.

**Números em JSON.** Tabelas de probabilidade e balanceamento ficam em `data/`, não no código,
para calibrar sem recompilar nada. As tabelas do modelo ficam na raiz de `data/`, separadas do
balanceamento de jogo: uma mudança em `data/batalha/` não afeta a geração.

**Seed sempre explícita.** Nenhuma chamada a `randi()` ou `randf()` globais. Cada sistema tem seu
próprio RNG, semeado a partir da seed do mundo com um deslocamento.

**Um dono da tela por vez.** Encontro, conversa, mapa, pausa, pesca, loja, chegada e telas do arco
disputam a mesma entrada. Nenhum conhece os outros: todos consultam uma lista única em `mundo.gd`. A
chegada, por exemplo, não abre a escolha da criatura: emite um sinal, e o mundo abre a tela e responde.

**Trocar de mapa é carregar sem disco.** Pisar numa porta usa o mesmo caminho de carregar um save, só
que sem ler o arquivo. Não há um segundo caminho de montagem de cena para manter.

**Save por índice.** O save guarda o índice da criatura, a seed e o modelo do gerador, e não os atributos, que são
recalculados na carga. É RF03 virando formato de arquivo.

## Documentação por módulo

Cada módulo tem um README com o detalhe:
[gerador](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/procedural/creatures/README.md) ·
[tabelas](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/data/README.md) ·
[exploração](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/exploracao/README.md) ·
[encontro](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/encontro/README.md) ·
[batalha](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/batalha/README.md) ·
[pesca](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/pesca/README.md) ·
[lojas](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/loja/README.md) ·
[chegada](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/chegada/README.md) ·
[menu](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/menu/README.md) ·
[diálogo](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/dialogo/README.md) ·
[sistemas](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/sistemas/README.md) ·
[arte](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/arte/README.md)
