# RPG 2D com PCG e Coerência Semântica

Jogo de coleta de criaturas em que cada seed gera um bestiário próprio, com cerca de 100
criaturas cujos atributos fazem sentido entre si. Em vez de sortear cor, garras ou
nadadeiras de forma independente, o gerador sorteia esses atributos com **probabilidade
condicionada** ao elemento e ao animal base da criatura.

Trabalho de Portfólio PAC VII/VIII do Centro Universitário Católica de Santa Catarina, de
Gabriel Wendorff. Feito em Godot 4 e GDScript.

## O problema

Jogos comerciais geram conteúdo em grande escala e em tempo real, mas sem coerência entre os
atributos. Trabalhos acadêmicos alcançam coerência e qualidade, mas sem desempenho de tempo
real. Este projeto busca os três ao mesmo tempo com um mecanismo leve: tabelas de
probabilidade condicionada, sem busca evolutiva.

Cem criaturas são geradas em cerca de 2 ms, todos os 64 pares elemento×animal aparecem em toda seed, e a
informação mútua entre primários e derivados fica de 32 a 146 vezes acima da de um sorteio independente
([Métricas de Coerência](Metricas-de-Coerencia)).

## Estado do projeto

| Parte | Estado |
|---|---|
| Gerador de criaturas e métricas | versão 2 em uso, com a v1 reproduzível para comparação |
| Exploração, encontro, captura e pesca | funcionando; pesca tranquila desde 24/11 |
| Abertura com a chegada de ônibus e a escolha da primeira criatura | funcionando |
| Gold e 3 lojas | funcionando |
| Batalha, vitória e derrota | jogo completo: Dulce, Anselmo, Otávio e o duelo final com a Mirela |
| Vitrine do algoritmo no bestiário | funcionando (tecla E) |
| Raridade, nova espécie, marcos e outra seed | funcionando ([Coleção e Raridade](Colecao-e-Raridade)) |
| Testes, CI e log de sessão | 22 testes passando; GitHub Actions com testes, `gdlint`, builds e publicação; log local |
| GDD | v1.0 em [`docs/GDD.md`](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/docs/GDD.md) |
| Arte de garras, escamas, asas e nadadeiras | desenhada, cada traço no seu encaixe |
| Ambientação gerada pela seed (Camada 3) | funcionando, condicionada ao bestiário da seed |
| Áudio | música e efeitos sintetizados por script próprio |
| Build pública | **[jogar no itch.io](https://vvendorff.itch.io/tcc-coerncia-semntica)**: navegador (com joystick no celular), Windows e Linux |

O detalhe e as datas estão no [Roteiro](Roteiro).

## Páginas

- [Visão Geral](Visao-Geral): problema, referencial teórico e contribuição
- [Requisitos](Requisitos): RF01 a RF08 e o estado de cada um
- [Arquitetura](Arquitetura): as 4 camadas e como o código se organiza
- [Gerador de Criaturas](Gerador-de-Criaturas): o algoritmo
- [Métricas de Coerência](Metricas-de-Coerencia): como a hipótese é testada
- [Batalha e Arco do Jogo](Batalha-e-Arco-do-Jogo): combate, guardiões, vitória e derrota
- [Mundo e Conteúdo](Mundo-e-Conteudo): menu, chegada de ônibus, lojas, fábrica, pesca e arte
- [Coleção e Raridade](Colecao-e-Raridade): o "shiny" tirado da probabilidade condicionada
- [Decisões Técnicas](Decisoes-Tecnicas): o que foi decidido e por quê
- [Como Executar e Testar](Como-Executar-e-Testar): rodar, testar, exportar e log
- [Roteiro](Roteiro): o que falta até a entrega
