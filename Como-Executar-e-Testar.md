# Como Executar e Testar

**Só jogar:** [vvendorff.itch.io/tcc-coerncia-semntica](https://vvendorff.itch.io/tcc-coerncia-semntica), no
navegador (inclusive no celular) ou baixando para Windows e Linux.

Para rodar do código, é preciso o **Godot 4.7**. Os exemplos usam `godot` como nome do executável.

## Rodar

```bash
git clone https://github.com/GabrielWendorff/tcc-pcg-criaturas.git
cd tcc-pcg-criaturas
godot --headless --path . --import   # uma vez, em clone novo
godot --path .
```

O `--import` é necessário porque os arquivos de importação ficam fora do git: sem ele, nenhuma imagem
carrega e os `class_name` não resolvem.

## Controles

| Tecla | Ação |
|---|---|
| Setas ou WASD | andar e navegar nos menus |
| E | falar e confirmar; no bestiário, ver o sorteio da criatura |
| Q | roda de itens |
| F | usar o item na mão; com a vara, de frente para a água: pescar |
| B | bolsa |
| N | bestiário da seed, com marca nas capturadas |
| M | mapa |
| P | pular a chegada de ônibus ou um tutorial (pede confirmação) |
| ESC | pausa (bolsa, equipe, bestiário, opções, salvar) |
| F5 | salvar |
| F11 | tela cheia (também nas opções) |

Só no editor e na build de debug: **F2** abre o visualizador do bestiário, **F3** mostra as zonas de
encontro e **F4** força um encontro.

## Testes

```bash
GODOT=godot tools/rodar_testes.sh       # a suíte inteira; falha se um teste abortar
python3 tools/validate_tables.py        # as tabelas, fora da engine
godot --headless --path . -s res://tools/simular_batalha.gd -- --seeds 200   # balanceamento
godot --headless --path . -s res://tools/comparar_bracos.gd                  # critérios do gerador v2
```

No Godot 4.7, scripts rodados com `-s` não enxergam autoloads. Por isso os testes que tocam `Save`,
`Bolsa`, `Opcoes` ou `RegistroSessao` rodam como cena, e o script acima já chama cada um do jeito certo:

```bash
godot --headless --path . res://tools/test_arco.tscn          # o jogo de ponta a ponta
godot --headless --path . -s res://tools/test_gerador_v2.gd   # regra pura
```

O [CI](https://github.com/GabrielWendorff/tcc-pcg-criaturas/blob/master/.github/workflows/ci.yml) roda tudo isso, o `gdlint` e as builds Linux, Windows e Web. A cada merge na `master`, o job
`publicar-itch` envia as três builds ao itch.io com o butler (segredo `BUTLER_API_KEY`, variável `ITCH_ALVO`).

## Log de sessão

Cada sessão grava um arquivo JSONL em `user://logs/`, com seed, encontros, desfecho e erros de script
com a linha. Nada sai da máquina do jogador. No Linux, a pasta fica em
`~/.local/share/godot/app_userdata/RPG PCG - Coerencia Semantica/logs/`.

## Exportar

Precisa dos modelos de exportação do Godot 4.7. O `export_presets.cfg` está no repositório, e o filtro dele
deixa de fora as imagens de referência locais (`autoral/_*`).

```bash
godot --headless --path . --export-release "Linux" exports/linux/rpg-pcg.x86_64
godot --headless --path . --export-release "Windows" exports/windows/rpg-pcg.exe
godot --headless --path . --export-debug "Linux" exports/debug/linux/rpg-pcg-debug.x86_64
godot --headless --path . --export-debug "Windows" exports/debug/windows/rpg-pcg-debug.exe
godot --headless --path . --export-release "Web" exports/web/index.html
```

| Build | F2, F3, F4 | Uso |
|---|---|---|
| entrega | não | aula e playtest |
| debug | sim | demonstração e diagnóstico |
