# Requisitos

## Funcionais

| RF | Requisito | Estado | Onde |
|---|---|---|---|
| RF01 | Criação de mundo via seed | entregue | [menu e seed](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/menu/README.md) |
| RF02 | Geração automática do bestiário | entregue | [gerador](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/procedural/creatures/gerador_criaturas.gd) |
| RF03 | Reprodutibilidade total pela seed | entregue | todo sorteio usa RNG explícito; ver [testes](Como-Executar-e-Testar) |
| RF04 | Atributos correlacionados | entregue no dado; **escamas, asas e nadadeiras são sorteadas e medidas, mas ainda não desenhadas** | [tabelas](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/data/README.md) |
| RF05 | Exploração | entregue | [exploração](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/exploracao/README.md) |
| RF06 | Batalhas | entregue com 1 guardiã; faltam 2 guardiões e o duelo final | [batalha](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/batalha/README.md) |
| RF07 | Exibição de stats e visual das criaturas | parcial: falta a arte dos traços e a vitrine do algoritmo dentro do jogo | [visualizador](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/bestiario_viewer.gd) |
| RF08 | Registro de métricas de coerência semântica | entregue | [métricas](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/procedural/creatures/metricas_coerencia.gd) |

## Metas de resultado

| Meta | Estado | Medido |
|---|---|---|
| ~100 criaturas únicas por seed | atendida | 91 de 100 distintas com limiar k=3, seed 123456789; nenhuma duplicata exata |
| Bestiário completo em menos de 2 s | atendida | 1,59 ms |
| Reprodutibilidade integral pela seed | atendida | verificada por teste |
| Métricas de consistência semântica | atendida | ver [Métricas de Coerência](Metricas-de-Coerencia) |

## Requisitos do Playbook (linha de Jogos Digitais)

Situação em 04/11/2026. As datas estão no [Roteiro](Roteiro).

| Requisito | Estado |
|---|---|
| Jogo do início ao fim, com vitória e derrota | atendido na versão com 1 guardiã |
| Wiki do repositório | em construção: esta wiki |
| GDD | não existe ainda |
| Pipeline de CI/CD com build automatizado | não existe ainda |
| Análise estática | não existe ainda |
| Monitoramento (log de erros ou telemetria) | não existe ainda |
| Build pública | não existe ainda |
| Playtest com pelo menos 10 pessoas e relatório | não realizado |
