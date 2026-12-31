# Território 27 — mapa para a Unity

Arquivos do mapa real da Grande Vitória (ES) para o módulo Território da Unity
(projeto principal: `unity/` no repositório do jogo). Ficam aqui, num projeto público,
para o jogo baixar só os blocos perto do jogador, em vez de levar o mapa todo dentro do app.

- `blocos/bloco_X_Z.glb`: um bloco de 1 km × 1 km (prédios, ruas, chão), comprimido com meshopt.
- `blocos/bloco_X_Z_inst.glb` + `blocos/bloco_X_Z.inst`: objetos repetidos (árvores, postes, casas),
  desenhados com GPU instancing.
- `blocos/pontes.glb`, `blocos/bloco_global.*`: pontes e objetos soltos fora dos blocos.
- `lista.txt`: todos os blocos que existem.

Gerado pelo exportador `rota-101/tools/exportar-unity.cjs` a partir do jogo web.
Dados de ruas e prédios: © colaboradores do OpenStreetMap (ODbL).
O jogo baixa de `https://raw.githubusercontent.com/tzaban-12/territorio27-mapa/main/blocos/`.
