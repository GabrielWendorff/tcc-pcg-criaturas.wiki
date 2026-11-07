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

Na seed de teste, 100 criaturas são geradas em menos de 2 ms, e a informação mútua entre
primários e derivados fica de 33 a 181 vezes acima da de um sorteio independente
([Métricas de Coerência](Metricas-de-Coerencia)).

## Estado do projeto

| Parte | Estado |
|---|---|
| Gerador de criaturas e métricas | funcionando; versão 2 planejada |
| Exploração, encontro, captura e pesca | funcionando |
| Abertura com a chegada de ônibus e a escolha da primeira criatura | funcionando |
| Gold e 3 lojas | funcionando |
| Batalha, vitória e derrota | funcionando, com 2 guardiões (Dulce e Otávio); faltam o Anselmo e o duelo final |
| Arte de garras, escamas, asas e nadadeiras | desenhada, cada traço no seu encaixe |
| Ambientação gerada pela seed (Camada 3) | ainda não implementada |
| Build pública | prevista; só há builds locais |

O detalhe e as datas estão no [Roteiro](Roteiro).

## Páginas

- [Visão Geral](Visao-Geral): problema, referencial teórico e contribuição
- [Requisitos](Requisitos): RF01 a RF08 e o estado de cada um
- [Arquitetura](Arquitetura): as 4 camadas e como o código se organiza
- [Gerador de Criaturas](Gerador-de-Criaturas): o algoritmo
- [Métricas de Coerência](Metricas-de-Coerencia): como a hipótese é testada
- [Batalha e Arco do Jogo](Batalha-e-Arco-do-Jogo): combate, guardiões, vitória e derrota
- [Mundo e Conteúdo](Mundo-e-Conteudo): menu, chegada de ônibus, lojas, fábrica e arte
- [Decisões Técnicas](Decisoes-Tecnicas): o que foi decidido e por quê
- [Como Executar e Testar](Como-Executar-e-Testar): rodar, testar e exportar
- [Roteiro](Roteiro): o que falta até a entrega
