# Otimização de jogo: culling, LOD e as técnicas irmãs

Origem: reel do @canalspawayz, "Otimizações dos Jogos Parte 1", explicando três técnicas clássicas — **Frustum Culling** (só renderiza o que está no campo de visão da câmera), **Occlusion Culling** (objeto atrás de parede não é desenhado) e **LOD / Level of Detail** (objeto longe troca por modelo simples, até virar um plano com textura). Este documento aprofunda as três e junta as irmãs que completam o repertório pra jogo web e celular, com aplicação nos projetos do Ginzu: Reino Minado (meta 70–75 fps no celular), BuddyPoke (3D web multiplayer) e mini-me/Room (Three.js).

Regra que vale pra tudo aqui: **meça antes de otimizar**. Otimização sem medição é chute com nome bonito. O gargalo pode ser CPU (lógica, draw calls, layout do DOM), GPU (pixel, shader, overdraw) ou memória (alocação e coleta de lixo travando o frame). Cada técnica abaixo ataca um gargalo específico; aplicar a errada não muda nada e ainda complica o código.

## As três do reel

### 1. Frustum Culling — não desenhar o que está fora da câmera

A câmera enxerga uma pirâmide truncada, o *frustum*: campo de visão (FOV), proporção da tela e planos near/far definem seis planos. Todo objeto tem uma caixa ou esfera envolvente (*bounding box/sphere*). Se a caixa está totalmente fora de qualquer um dos seis planos, o objeto não é enviado pra GPU. É o teste mais barato que existe e quase toda engine faz automático.

- **Unity**: automático em todo Renderer, sem setup. Dá pra apertar por camada com `Camera.layerCullDistances` (prop pequeno some antes do far plane) e esconder o corte com névoa.
- **Unreal**: automático, com *bounds* por ator; cena grande usa também distância de cull por volume.
- **Godot**: automático no renderizador 3D.
- **Three.js**: automático por objeto (`mesh.frustumCulled = true`, padrão), testando a esfera envolvente da geometria contra os seis planos. Armadilha: `InstancedMesh` é tudo-ou-nada — se uma instância está visível, desenha todas; pra campo grande de instâncias, divida em grupos espaciais ou faça culling manual das instâncias.
- **Web 2D/canvas**: o equivalente é só desenhar o que intersecta a viewport — tile fora da tela não entra no `drawImage`. É a técnica número um do Reino Minado no modo Infinito: mapa grande, câmera pequena, desenha só a janela visível mais uma margem.

Custo e armadilha: o teste é por objeto, então objeto demais ainda custa CPU; e caixa envolvente errada (animação que sai da caixa, shader que desloca vértice, partícula que voa longe) faz objeto sumir piscando na borda da tela. Correção é caixa um pouco maior, não desligar o culling.

### 2. Occlusion Culling — não desenhar o que está atrás de parede

Objeto dentro do frustum mas totalmente escondido atrás de geometria opaca também não precisa ser desenhado. Diferente do frustum, isso exige saber o que bloqueia o quê, e aí mora o custo: ou pré-calcula (bake) o que é visível de cada região, ou testa em tempo real com consultas de visibilidade na GPU/CPU.

- **Unity**: bake com Umbra — marca parede/chão como Occluder Static e o resto como Occludee Static, Window > Rendering > Occlusion Culling > Bake. Forte em interior (sala, corredor, prédio); fraco em mundo aberto, onde quase nada bloqueia nada.
- **Unreal**: occlusion por hardware com consultas, mais *precomputed visibility* em célula pra cena estática.
- **Godot 4**: rasteriza a geometria oclusora simplificada num buffer de baixa resolução na CPU (Embree) e testa a caixa de cada objeto contra ele; precisa ativar nas configurações do projeto e assar os oclusores (`OccluderInstance3D`).
- **Three.js/web**: não tem occlusion culling pronto. O equivalente prático em jogo web é desenho de trás pra frente com depth buffer (a GPU descarta pixel escondido, mas o draw call já foi pago) ou culling manual por setor/portal em mapa fechado.

Custo e armadilha: bake ocupa memória e tempo de build, objeto dinâmico não vira oclusor, e cena aberta ganha pouco ou nada. Em jogo 2D de tile visto de cima, occlusion culling quase nunca é a resposta — o que esconde tile é a borda da tela, e isso é frustum/viewport culling. Onde ele brilha é 3D fechado: quarto do Room, interior de prédio, dungeon.

### 3. LOD (Level of Detail) — longe, modelo simples

Objeto longe ocupa poucos pixels; gastar o modelo completo nele é desperdício. LOD troca a malha por versões cada vez mais simples conforme a distância ou o tamanho na tela: LOD0 completo de perto, LOD1 médio, LOD2 simples, e no limite um *billboard* — plano com textura do objeto, sempre virado pra câmera — ou some de vez (culled). Árvore em jogo de mundo aberto é o exemplo clássico: de perto é tronco e copa modelados, de longe é um plano com desenho de árvore.

- **Unity**: componente LOD Group com as malhas por nível e limiar por fração da altura da tela; transição pode ter fade cruzado pra disfarçar a troca.
- **Unreal**: LOD automático na importação, HLOD (vários objetos viram uma malha só de longe) e Nanite como evolução virtualizada dessa ideia.
- **Godot 4**: LOD automático de malha na importação e *visibility ranges* manuais por nó (trocar por impostor, esconder detalhe, fade por distância) — os dois podem coexistir.
- **Three.js**: objeto `THREE.LOD` com níveis por distância; em cena web, o uso mais comum é simplificar modelo importado e limitar detalhe de avatar/objeto decorativo.
- **2D/pixel art**: o LOD é sprite menor ou menos frames de animação quando o tile está pequeno no zoom afastado; detalhe que não lê em 24px não precisa ser desenhado em 24px.

Custo e armadilha: cada nível é um asset a mais pra produzir e manter, a troca pode "pular" na tela se o limiar estiver mal posto, e fade de transição custa transparência (overdraw). LOD resolve triângulo e pixel, não resolve draw call: mil objetos simples continuam mil chamadas — isso é batching/instancing, abaixo.

## As irmãs (web e celular)

### Object pooling — reutilizar em vez de criar e jogar fora

Criar e destruir objeto toda hora (projétil, partícula, inimigo, texto flutuante) gera lixo de memória; a coleta de lixo do JavaScript pausa o frame e aparece como engasgo. Pool mantém uma lista de objetos mortos prontos pra reaproveitar: pega, usa, devolve. Vale pra entidade de jogo e pra vetor/matriz temporária dentro do loop — nada de `new` desnecessário por frame.

### Sprite atlas / texture packing — uma imagem, muitos sprites

Juntar todos os sprites numa imagem só (atlas) permite desenhar qualquer um com recorte (`drawImage` com retângulo fonte, ou UV em WebGL) sem trocar de textura. Troca de textura quebra batch e custa; atlas é o que viabiliza batching em 2D e reduz requisição de rede. Ferramentas: TexturePacker, free-tex-packer, ou gerar o atlas no build. Cuidado com *bleeding* (vazamento da cor do sprite vizinho na borda): deixe 1–2px de respiro e extrude a borda.

### Batching e instancing — mil objetos, uma chamada

Cada objeto desenhado é um *draw call*: a CPU prepara e a GPU executa. Em celular, centenas de draw calls já pesam mais que milhões de triângulos. **Batching** junta geometria estática de mesmo material numa malha só. **Instancing** desenha N cópias da mesma geometria+material num draw call só, cada uma com sua matriz (posição/rotação/escala) e cor opcional: árvore, pedra, tile decorativo, mob repetido. Three.js: `InstancedMesh` (mesma geometria) e `BatchedMesh` (geometrias diferentes, um call, com culling por instância). Em canvas 2D, o equivalente é desenhar tudo do mesmo atlas em sequência sem trocar estado (fonte, sombra, filtro) entre um sprite e outro.

### Dirty rectangles e cache de tile — só redesenhar o que mudou

Se quase nada muda entre frames, redesenhar tudo é desperdício. **Dirty rectangle**: marca a região alterada e repinta só ela. **Cache de tile/camada**: renderiza o terreno estático uma vez num canvas fora da tela e copia a janela visível a cada frame; só unidade, efeito e HUD desenham por cima. É o coração do desempenho do Reino Minado: terreno em cache, sprite em cache, frame novo só compõe. Armadilha: cache grande demais estoura memória de celular; cache por chunk (abaixo) equilibra.

### Particionamento espacial — grid, quadtree

Pra responder "o que está perto daqui" sem varrer o mundo inteiro: divide o mapa em células (grid uniforme, o natural em jogo de tile) ou árvore de quadrantes (quadtree/octree em 3D). Colisão, IA, culling e busca de vizinho consultam só as células relevantes. No Reino Minado, a grade já é o particionamento: vizinho de tile é índice, não busca. O erro clássico é A* ou varredura de mapa inteiro por unidade por frame — caminho se calcula sob demanda e se guarda, rota impossível se lembra.

### Chunk loading e streaming — mundo grande em pedaços

Mapa grande não cabe inteiro na memória nem precisa: divide em chunks (Minecraft usa 16×16 blocos) e carrega/gera só os chunks ao redor do jogador, descarregando os distantes. Serve pra memória, pra tempo de carregamento e pra culling (chunk fora da vista nem testa objeto). Em web, streaming também é asset: baixar nível, textura e som sob demanda em vez de tudo no primeiro load.

### Mipmaps — textura em tamanhos decrescentes

Versões menores da mesma textura, geradas uma vez, pra GPU amostrar a do tamanho certo quando o objeto está longe ou inclinado. Sem mipmap, textura distante cintila (*aliasing*) e a GPU lê memória à toa. WebGL gera com `generateMipmap` (exige textura com dimensões potência de dois no WebGL1; WebGL2 relaxa). Pixel art é a exceção consciente: mipmap borra o pixel crocante, por isso sprite pixelado usa filtro nearest e, em geral, sem mipmap — decisão de arte, não descuido.

### Compressão de textura — menos memória, menos banda

Textura comprimida na GPU (ASTC, ETC2, Basis Universal/KTX2 no web) ocupa uma fração da memória e da banda de uma PNG descomprimida, e carrega mais rápido. PNG/JPG são compressão de arquivo: na GPU viram bitmap cru. Pra jogo web 3D com muita textura (BuddyPoke, Room), KTX2/Basis é o salto; pra sprite 2D pequeno, atlas enxuto resolve antes.

### Reduzir draw calls e troca de estado

Resumo prático: mesmo material junto, atlas único, instancing pra repetido, geometria estática mesclada, HUD fora do canvas do jogo quando der, e nada de sombra/filtro/gradiente do canvas por sprite (shadowBlur em canvas 2D é notoriamente caro em celular). Meça com `renderer.info.render.calls` no Three.js e com o contador de chamadas do profiler da engine.

### Limitar partículas e efeito

Partícula é overdraw puro: pixel transparente desenhado sobre pixel. Teto de partículas vivas, tamanho menor, vida curta, e efeito desligável nas opções. Juice bom é partícula certa no impacto, não nuvem permanente. O mesmo vale pra blur, brilho e pós-processamento em tela cheia no celular.

### DPR cap — resolução é o multiplicador escondido

Celular moderno tem `devicePixelRatio` 3 ou mais: canvas em resolução cheia é 9x os pixels do CSS. Limitar o DPR de renderização (1,5–2 costuma bastar) corta o custo de pixel pela metade ou mais com perda visual mínima em jogo. É a otimização de uma linha com maior retorno em web mobile — e a primeira a testar quando "no PC roda, no celular engasga".

### Lógica fixa + interpolação — simulação estável, desenho suave

Rodar a lógica em passo fixo (ex.: 30 Hz) e desenhar interpolando entre o estado anterior e o atual na taxa da tela (60/90/120 Hz) dá física e IA determinísticas sem travar a imagem na taxa da lógica. O erro oposto — limitar o desenho a 30 fps pra "economizar" — é sentido como lag pelo jogador, mesmo com a lógica leve. Reino Minado: lógica a 30 Hz, render interpolado na taxa do aparelho, meta 70–75 fps percebidos.

### Medir FPS de verdade

FPS médio esconde engasgo; o que importa é tempo de frame e o pior percentil. Ferramentas: contador de FPS opcional nas opções do próprio jogo (medindo no aparelho do jogador, não no emulador), Chrome DevTools Performance (grava 3–10s de jogo real e mostra onde o frame estourou), `renderer.info` no Three.js, profiler da Unity/Godot. Meça na cena cheia, não no menu; meça no celular alvo, não no PC de desenvolvimento; e anote o número antes e depois de cada otimização, senão não dá pra saber o que funcionou.

## Aplicação nos projetos do Ginzu

- **Reino Minado** (canvas 2D, celular, meta 70–75 fps): viewport culling no Infinito (só tile visível + margem), cache de terreno e de sprite, dirty region no HUD, selo e número proporcionais ao tile sem repaint por frame, teto de partículas, DPR limitado, lógica fixa com interpolação, contador de FPS nas opções pra medir no aparelho. Occlusion culling não se aplica (vista de cima); LOD vira detalhe de sprite conforme o zoom.
- **BuddyPoke** (3D web, avatar e minigame): frustum culling automático do Three.js, instancing pra cenário repetido, atlas/compressão de textura de roupa e acessório, LOD ou simplificação de avatar longe da câmera, teto de luz e sombra, DPR cap no celular.
- **mini-me / Room** (Three.js, cena fechada): frustum culling, geometria estática mesclada por material, textura comprimida, e o quarto como candidato natural a occlusion manual por setor se a cena crescer; LOD simples nos objetos da prateleira vistos de longe.

## Fontes

- Reel do @canalspawayz, "Otimizações dos Jogos Parte 1" (frustum culling, occlusion culling, LOD) — ponto de partida deste documento.
- Unity Manual — Occlusion Culling: https://docs.unity.cn/560/Documentation/Manual/OcclusionCulling.html
- Godot Docs — Occlusion culling: https://docs.godotengine.org/en/4.3/tutorials/3d/occlusion_culling.html
- Godot Docs — Visibility ranges (HLOD): https://docs.godotengine.org/en/4.0/tutorials/3d/visibility_ranges.html
- Godot Docs — Optimizing 3D performance: https://github.com/godotengine/godot-docs/blob/4.1/tutorials/performance/optimizing_3d_performance.rst
- Three.js — InstancedMesh: https://threejs.org/docs/#api/en/objects/InstancedMesh
