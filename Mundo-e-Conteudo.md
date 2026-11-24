# Mundo e Conteúdo

O que o jogador encontra fora da batalha: menu, abertura, lojas, fábrica, bestiário e a arte das
criaturas. Tudo aqui é Camada 1 (autoral) ou Camada 4 (apresentação). Nada sorteia criatura nem
altera o bestiário; onde o conteúdo depende da seed, ele **lê** o bestiário já gerado.

## Menu principal

- O fundo é a própria vila, montada do mesmo mapa do jogo. A câmera passeia devagar e algumas
  criaturas de uma seed sorteada andam pela praça. Não há ilustração nova: antes de qualquer botão,
  a primeira tela já mostra criaturas que nenhuma outra partida terá iguais.
- Se o mapa não carregar, o menu abre com o fundo desenhado antigo.
- O título e a janela mostram "RPG PCG - Coerência Semântica", com acento, lido de
  `application/config/nome_exibido`. O `config/name` continua sem acento porque é o nome da
  pasta dos saves, e mudá-lo esconderia os saves de quem já jogou.

## Abertura: a chegada de ônibus

Só em partida nova. Save carregado não repete a cena.

1. O ônibus sai de um túnel na borda oeste da vila e para na estrada, com a câmera acompanhando.
2. O jogador desce, o ônibus volta de ré para o túnel e a Mirela vem da praça.
3. Ela explica o que são as criaturas e que todo mundo tem pelo menos uma, e pergunta qual é a do
   jogador. Ao saber que ele não tem nenhuma, abre a escolha de 1 entre 3 criaturas da seed.
4. Depois da escolha, entrega o kit (5 esferas e 2 poções) e explica em poucas falas golpes,
   captura, cura na praça e a loja do Lauro.

- **P** pula a cena, com confirmação, e "Continuar" vem selecionado. Quem pula ainda escolhe a
  criatura.
- Na primeira batalha contra um selvagem, um pergaminho no topo explica o menu e, ao abrir a roda,
  os dispositivos. Aparece uma vez por partida, também para quem pulou a cena.

É uma cena escrita em código, e não um sistema de cutscenes: é a única, e um interpretador de
roteiro genérico custaria mais que ela sem ter segundo uso. O conteúdo fica em dados:

| o quê | onde |
|---|---|
| durações, textos do pulo e dicas da batalha | `autoral/cutscenes/chegada.json` |
| falas da Mirela | `autoral/dialogos/mirela.json` (nós `chegada`, `sem_criatura`, `apos_escolha`) |
| túnel, parada e caminho da Mirela | `autoral/mapas/mundo.json`, validados por `tools/mapas/gerar_mundo.py` |
| arte do túnel e do ônibus | `tools/arte/gerar_mundo_props.py` |

Detalhes no [README da chegada](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/chegada/README.md).

## Gold e lojas

A partida começa com **150 gold** e só ferramentas na bolsa. O primeiro estoque de esferas e poções
é o kit da Mirela; depois disso, tudo se compra.

| loja | vendedor | onde | vende |
|---|---|---|---|
| Armazém da Vila | Lauro | praça | dispositivos de captura e poções |
| Padaria do Bento | Bento | Distrito da Chaminé | iscas de comida e poção simples |
| Sítio da Dulce | Dulce | sítio, ao sul | iscas do campo |

| como se ganha gold | quanto |
|---|---|
| derrotar um selvagem | `6 + 0,08 × força` da criatura |
| vencer a Dulce, na primeira vez | 150 |
| vencer o Anselmo, na primeira vez | 200 |
| vencer o Otávio, na primeira vez | 250 |
| vencer a Mirela, na primeira vez | 400 |

Capturar não paga. O pagamento por selvagem lê a força que a ficha de combate deriva do corpo: uma
criatura mais forte que o gerador produziu vale mais. Quem vende o quê é autoral
(`autoral/lojas/lojas.json`), e o preço é balanceamento (`data/economia/economia.json`), igual
em toda loja que venda o item. Detalhes no [README das lojas](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/loja/README.md).

## Fábrica e Otávio

- O mapa tem **portas**. Pisar numa porta troca de mapa pelo mesmo caminho de carregar um save, sem
  tocar no disco, e salvar lá dentro recarrega lá dentro.
- A fábrica, no Distrito da Chaminé, só abre com o selo da Dulce. Isso garante a ordem dos guardiões
  e a curva de dificuldade.
- Lá dentro há chão molhado, poças e máquinas, e o Otávio espera no meio, com equipe elétrica e
  aquática no topo da força da seed (percentil 0,985).
- Os outros duelos e os números de cada um estão em [Batalha e Arco do Jogo](Batalha-e-Arco-do-Jogo).

## Bestiário e HUD

- **N**, ou a pausa, abre o bestiário da seed, com marca nas criaturas capturadas. Assim um
  playtester vê o que a seed gerou sem precisar da build de debug.
- **E**, no bestiário, troca a ficha pela vitrine do algoritmo: seed, primários, a chance que o modelo
  dava a cada derivado e a nota da criatura, coerente ou atípica.
- O objetivo atual fica num card no canto superior direito, que pisca quando muda.
- Os controles aparecem por alguns segundos e somem. Tela cheia fica nas opções e no **F11**.
- O cabeçalho do bestiário conta registradas, raras e lendárias ([Coleção e Raridade](Colecao-e-Raridade)).

## Pesca tranquila

Desde 24/11 a linha não volta sozinha: com o mouse (ou a seta) toda à direita ela fica parada, e a
isca espera o peixe. Recolher é uma decisão do jogador. A fisgada pede a mesma altura e a mesma
velocidade da sombra; as folgas valem 1,4×, a fisgada certa leva cerca de 2 s e o peixe só foge depois
de 8,3 s errando tudo. As folgas relativas entre criaturas (nadadeiras mais escorregadias, escamas mais
folgadas) continuam as de `data/pesca/perfil.json`. O minigame aceita mouse, setas, WASD, controle e
o joystick da tela.

## Celular

No navegador do celular aparecem um joystick e botões na tela (OK, VOLTAR, USAR, ITENS, MENU, BOLSA,
MAPA, BESTIÁRIO e PULAR). Cada toque vira um botão de controle virtual, e o mapa de entradas do projeto
liga botão e ação, então todas as telas respondem sem código próprio. Os controles aparecem com tela de
toque ou no primeiro toque e somem quando uma tecla é apertada. Quando o navegador descarta o WebGL da
aba em segundo plano, a página recarrega sozinha em vez de ficar preta.

## Arte das criaturas

Garras, escamas, asas e nadadeiras são desenhadas, cada uma no seu encaixe. Cada corpo declara
pontos medidos na própria silhueta, e cada peça declara o pixel que encosta neles.

| traço | onde encosta |
|---|---|
| garras | sob cada pé, com a ponta no chão |
| asas | no ombro; a asa sobe e varre para trás |
| nadadeiras | dorsal mais atrás no dorso; peitoral na lateral do tronco |
| escamas | o corpo inteiro, recortadas pela silhueta, sem tocar o contorno |

Cada traço só aparece se o gerador o sorteou. A ave e o peixe deixaram de ter asa e nadadeiras
pintadas no corpo: antes, uma ave sem o traço `asas` aparecia com asa, e a tela contradizia o dado.
O modelo generativo não mudou. Detalhes no [README da arte](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/arte/README.md).

## No trade-off

Exceto pela vitrine, que só lê as tabelas, nenhuma destas partes conhece o gerador por dentro. Por isso escala, coerência e as métricas de RF08 ficam como
estavam, e o custo de tempo real é o de desenhar. A arte é a exceção que **reforça** a coerência:
agora o que o gerador sorteia é o que se vê. Estas partes não pedem atualização da Seção 3 do
artigo. Quem pede é o gerador v2, além das figuras de criaturas, que precisam ser refeitas com a arte nova.
