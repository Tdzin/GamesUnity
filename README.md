# GamesUnity - libs do Teddy Loader

Repositorio consumido pelo app Teddy Loader.

## Estrutura

- `games.json` - lista de jogos exibida no loader (nome, pacote, lib, url, bundled opcional).
- `libs/libTeddyMods_Jurassic.so` - lib/menu do Jurassic Survival (`jurassic.survival.craft.z`).
- `libs/libTeddyMods_LastDay.so` - lib/menu do Last Day on Earth (`zombie.survival.craft.z`) - adicionar quando a lib do jogo estiver pronta.

Ao adicionar um jogo novo: suba a lib em `libs/` e acrescente uma entrada no `games.json`.

O loader baixa `https://raw.githubusercontent.com/Tdzin/GamesUnity/HEAD/games.json`
e `https://raw.githubusercontent.com/Tdzin/GamesUnity/HEAD/libs/<lib>`.
