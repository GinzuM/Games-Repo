# Técnicas

Seção de técnicas de construção de jogo: o como fazer por trás do bonito e do rápido. Referência de jogo diz o que copiar; aqui fica o mecanismo.

- [`otimizacao.md`](otimizacao.md) — otimização de renderização e desempenho: Frustum Culling, Occlusion Culling, LOD e as técnicas irmãs pra jogo web e celular (pooling, atlas, batching/instancing, cache de tile, particionamento espacial, chunk/streaming, mipmap, compressão de textura, draw calls, partículas, DPR, interpolação e medição de FPS de verdade), com aplicação direta no Reino Minado, no BuddyPoke e no mini-me/Room.
- [`sprite-stacking.md`](sprite-stacking.md) — sprite stacking, o falso 3D 2.5D: fatias 2D horizontais empilhadas 1px acima com squash pro pitch 3/4, sombreamento por altura e sombra no chão; de onde vêm as fatias (MagicaVoxel `.vox`, Aseprite em camadas, 4 vistas ortográficas, slice sheet), loop de desenho em canvas, pré-render em cache pra câmera fixa, onde brilha e onde quebra, ply2d (MIT, zero WebGL) e aplicação no Reino Minado (castelo/prédios/árvores em volume sobre grade reta).
