# Decisões Técnicas

As mudanças no modelo de geração têm registro completo em
[`docs/mudancas-estruturais.md`](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/docs/mudancas-estruturais.md).

## Modelo de geração

| Decisão | Por quê | Custo aceito |
|---|---|---|
| Regras probabilísticas condicionadas, sem busca evolutiva | geração em tempo real, com determinismo simples | não otimiza uma função de qualidade |
| Primários independentes entre si | combinações inusitadas mostram as condicionais se adaptando | fogo + peixe é tão comum quanto água + peixe |
| Modo independente como baseline pareado | a única diferença observável entre os modos é o condicionamento | manter dois caminhos no gerador |
| Informação mútua como prova, moda só como descrição | a moda tem teto imposto pelas tabelas e premia tabelas concentradas | exige n ≥ 5000 para estimar bem |
| Porte como primeiro derivado | põe o condicionamento na silhueta, a leitura mais imediata | viés suave: é a dimensão mais fraca |
| Cor derivada de (matiz, paleta), e não de uma tabela por elemento | uma cor fixa por elemento inflaria a métrica sem vir do modelo | cores menos previsíveis |
| v2 como terceiro braço, e não correção da v1 | mantém a v1 e o baseline reproduzíveis, para comparar os três | dois caminhos de geração para manter |
| Bestiário estratificado, sem rejeição | garante os 64 pares com custo linear | a comparação com a v1 deixa de ser pareada |
| Traços em cadeia, em ordem fixa | dependência entre traços sem busca | a ordem é uma escolha de autoria; condicionar mais reduz variedade |
| Nota por criatura como surpresa em bits | responde por uma criatura e pode ser mostrada ao jogador | mede a criatura com a tabela que a gerou; depende do teste cego |
| Sem veto anatômico na tela | o lugar de suprimir um apêndice é a tabela, que é medida; esconder criaria ficha em contradição com o quadro | um peixe com garras às vezes existe |

## Mecânica sobre o modelo

| Decisão | Por quê | Custo aceito |
|---|---|---|
| Captura, pesca e batalha **derivadas** da morfologia, sem tocar no gerador | custa quase nada, e bestiário e métricas ficam intactos | a mecânica herda os defeitos da distribuição de traços |
| Região filtra quem aparece, depois da geração | não é condicionamento novo dentro da criatura | essa distribuição não entra nas métricas |
| Guardiões e iniciais lidos do bestiário, por percentil de força | seed diferente muda o guardião, com dificuldade parecida | a Camada 1 passa a depender da Camada 2, e isso precisa ser declarado |
| Vantagem de elemento suave (×1,5 / ×0,75) | a disponibilidade de elementos depende da seed | escolha de elemento pesa menos |
| Sem XP nem níveis | põe o gerador no centro e evita balancear uma curva de níveis | pode parecer raso; a confirmar em playtest |
| Gold de selvagem proporcional à força da criatura | a economia também lê a saída do gerador, sem tabela por espécie | a renda varia de seed para seed |
| O que cada loja vende é autoral; o preço é balanceamento | preço único por item, calibrável num arquivo só | não há promoção nem loja mais cara |
| Bolsa começa vazia; o kit vem com a primeira criatura | dá motivo às lojas sem deixar a primeira ida ao mato sem captura | um passo a mais no começo |
| A Mirela faz o duelo final | quem abre a história a fecha, na praça | a NPC que cura também é a última adversária |
| A fábrica só abre com o selo da Dulce | fixa a ordem e a curva de dificuldade entre guardiões | menos liberdade de rota |

## Engenharia

| Decisão | Por quê | Custo aceito |
|---|---|---|
| Números em JSON, lidos por classes com padrões embutidos | calibrar sem mexer em código | validação fica por conta de testes |
| Nós montados por código, e não em `.tscn` | os dados mandam; um mapa de 96×88 em `.tscn` seria um arquivo gerado e ilegível em diff | menos uso do editor visual |
| Regra pura separada da apresentação | testar milhares de batalhas sem abrir cena | mais classes |
| Save guarda índice e seed, em JSON | nenhum campo pode contradizer o gerador; JSON é dado inerte, ao contrário de um `.tres` | recalibrar uma tabela muda as criaturas de saves antigos |
| Texto da seed convertido por FNV-1a própria | o hash da engine pode mudar entre versões e quebraria RF03 | mais um pedaço de código |
| `EquipeJogador` não é autoload | uma criatura só resolve contra o bestiário, que vive com a cena | a equipe depende do gerenciador de encontro |
| Arte gerada por scripts próprios | reprodutível e sem asset de terceiros | teto de qualidade em formas orgânicas |
| Teclas de desenvolvimento só no editor e na build de debug | a F4 força encontros e distorceria um playtest | duas builds para manter |
| Save grava o modelo do gerador; ausente lê como v1 | partida antiga não acorda com outras criaturas | a v1 precisa continuar no jogo |
| Log de sessão local, sem telemetria | atende o monitoramento sem enviar dado de quem joga | o participante precisa entregar o arquivo |
| Chegada de ônibus escrita em código, não um sistema de cutscenes | é a única cena; um interpretador genérico custaria mais que ela | uma segunda cena repetiria parte do código |
| Ônibus recortado na boca do túnel por `region_rect` | ele anda numa linha fixa da grade, então a posição na tela basta | só serve a movimento em linha reta |
| Fundo do menu é o mapa do jogo com criaturas de uma seed sorteada | mostra o ponto do trabalho na primeira tela, sem ilustração nova | custo de montar o mapa ao abrir o jogo; há um fundo de reserva |
| Nome com acento em `nome_exibido`, `config/name` sem acento | `config/name` é a pasta dos saves; mudá-lo esconderia saves antigos | dois nomes para o mesmo jogo |
| Traço só é desenhado se foi sorteado, em encaixe medido na silhueta | a tela nunca contradiz a ficha | ave sem asa e peixe sem nadadeira existem e aparecem assim |
