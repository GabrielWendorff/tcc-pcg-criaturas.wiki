# Como Executar e Testar

Requer **Godot 4.7**. Os exemplos usam `godot` como nome do executável.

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
| E | falar e confirmar |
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

Há dois modos, porque no Godot 4.7 scripts rodados com `-s` não enxergam autoloads:

```bash
# regra pura
godot --headless --path . -s res://tools/test_batalha.gd
godot --headless --path . -s res://tools/test_gerador.gd
godot --headless --path . -s res://tools/test_dialogo.gd
godot --headless --path . -s res://tools/test_equipamento.gd
godot --headless --path . -s res://tools/test_mundo.gd
godot --headless --path . -s res://tools/test_pesca.gd
godot --headless --path . -s res://tools/test_tutorial.gd
godot --headless --path . -s res://tools/test_economia.gd       # preços, lojas e kit coerentes
godot --headless --path . -s res://tools/test_arte_criaturas.gd # encaixes e recorte dos traços

# com cena e autoloads
godot --headless --path . res://tools/test_encontro.tscn
godot --headless --path . res://tools/test_pesca_integracao.tscn
godot --headless --path . res://tools/test_chegada.tscn        # a chegada de ônibus e o pulo
godot --headless --path . res://tools/test_arco.tscn           # o jogo de ponta a ponta

# critérios de balanceamento
godot --headless --path . -s res://tools/simular_batalha.gd -- --seeds 200
```

**Problemas conhecidos:** `test_interacao` aborta sob `-s`, `test_bolsa` não compila e `test_save` falha
em "autoload registrado", também efeito do `-s`. A correção está no [Roteiro](Roteiro).

## Exportar

Precisa dos modelos de exportação do Godot 4.7 e de um `export_presets.cfg`, que hoje fica fora do
repositório. Esse arquivo também é o que deixa de fora as imagens de referência locais
(`autoral/_*`): quem montar o CI precisa repetir esse filtro.

```bash
godot --headless --path . --export-release "Linux" exports/linux/rpg-pcg.x86_64
godot --headless --path . --export-release "Windows" exports/windows/rpg-pcg.exe
godot --headless --path . --export-debug "Linux" exports/debug/linux/rpg-pcg-debug.x86_64
godot --headless --path . --export-debug "Windows" exports/debug/windows/rpg-pcg-debug.exe
```

| Build | F2, F3, F4 | Uso |
|---|---|---|
| entrega | não | aula e playtest |
| debug | sim | demonstração e diagnóstico |
