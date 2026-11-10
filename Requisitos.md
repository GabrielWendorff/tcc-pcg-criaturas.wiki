# Requisitos

## Funcionais

| RF | Requisito | Estado | Onde |
|---|---|---|---|
| RF01 | Criação de mundo via seed | entregue | [menu e seed](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/menu/README.md) |
| RF02 | Geração automática do bestiário | entregue | [gerador](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/procedural/creatures/gerador_criaturas.gd) |
| RF03 | Reprodutibilidade total pela seed | entregue | todo sorteio usa RNG explícito; ver [testes](Como-Executar-e-Testar) |
| RF04 | Atributos correlacionados | entregue no dado e na tela: os quatro traços são desenhados e só aparecem quando sorteados | [tabelas](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/data/README.md) |
| RF05 | Exploração | entregue | [exploração](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/exploracao/README.md) |
| RF06 | Batalhas | entregue: 3 guardiões e o duelo final com a Mirela | [batalha](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/batalha/README.md) |
| RF07 | Exibição de stats e visual das criaturas | entregue: arte dos traços, bestiário da seed (tecla N) e sorteio de cada criatura (E no bestiário) | [visualizador](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/presentation/bestiario_viewer.gd) |
| RF08 | Registro de métricas de coerência semântica | entregue | [métricas](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/procedural/creatures/metricas_coerencia.gd) |

## Metas de resultado

| Meta | Estado | Medido |
|---|---|---|
| ~100 criaturas únicas por seed | atendida | 87,5 de 100 distintas em média, com limiar k=3, em 100 seeds (v2) |
| Bestiário completo em menos de 2 s | atendida | cerca de 2 ms |
| Reprodutibilidade integral pela seed | atendida | verificada por teste |
| Métricas de consistência semântica | atendida | ver [Métricas de Coerência](Metricas-de-Coerencia) |

## Requisitos do Playbook (linha de Jogos Digitais)

Situação em 09/11/2026. As datas estão no [Roteiro](Roteiro).

| Requisito | Estado |
|---|---|
| Jogo do início ao fim, com vitória e derrota | atendido |
| Wiki do repositório | em construção: esta wiki |
| GDD | v0.5 em `docs/GDD.md`; v1.0 prevista |
| Pipeline de CI/CD com build automatizado | GitHub Actions configurado: testes, simulador e builds Linux, Windows e Web |
| Análise estática | `gdlint` no CI, por enquanto só informativo |
| Monitoramento (log de erros ou telemetria) | log local de sessão e erros, em JSONL |
| Build pública | não existe ainda |
| Playtest com pelo menos 10 pessoas e relatório | não realizado |
