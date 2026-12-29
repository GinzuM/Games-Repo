# Os "10 repositórios grátis pra criar jogos profissionais" 3D — verificados um por um

Origem: reel do @ogustavohenriquex que o Ginzu mandou em 2026-12-29. O vídeo nomeia 5 repositórios e só cita a categoria dos outros 5 — a lista completa só mandando "JOGO" no comentário, e a própria legenda admite que não testaram a instalação dos 10 e que o Claude Code (a IA que o vídeo usa pra montar tudo) é pago. Ou seja: a lista é isca de engajamento, mas as peças nomeadas são reais e boas. Este documento verifica cada uma na fonte (repo oficial, licença, engine alvo, maturidade) e diz honestamente o que presta pros projetos do Ginzu — browser-first, visual PS1–PS3/low-poly/pixel art, Reino Minado, BuddyPoke Party e mini-me/Room.

**Resumo honesto antes do detalhe:** é uma lista centrada em **Godot 4 desktop**, não em web. Dos 5 nomeados, 2 já estavam no catálogo (Jolt e Recast), 2 só existem dentro do Godot (Terrain3D e Voxel Tools) e 1 é ferramenta de efeito que também exporta pra 2D (Effekseer). Pra stack atual do Ginzu, o que aproveita de verdade hoje é: Effekseer como gerador de sprite de efeito, Recast via JS/WASM se um dia houver NPC 3D andando em mapa aberto, e Jolt via WASM se um dia houver física 3D de verdade no navegador. Terrain3D e Voxel Tools são referência de técnica (clipmap, chunk, marching cubes) e porta de entrada se ele for pro Godot — não são peça pra enfiar no Reino Minado.

| # | Nomeado no vídeo | Repo oficial | Licença | Onde roda | Já estava no catálogo? |
|---|---|---|---|---|---|
| 1 | Jolt Physics | [jrouwe/JoltPhysics](https://github.com/jrouwe/JoltPhysics) | MIT | C++ nativo, Godot 4.4+, WASM via JoltPhysics.js | Sim |
| 2 | Terrain3D | [TokisanGames/Terrain3D](https://github.com/TokisanGames/Terrain3D) | MIT | Só Godot 4 (GDExtension C++) | Não — entrou agora |
| 3 | Effekseer | [effekseer/Effekseer](https://github.com/effekseer/Effekseer) | MIT (efeitos/texturas de exemplo CC0) | Editor desktop; runtime Unity/Unreal/Godot/Cocos/WebGL | Não — entrou agora |
| 4 | Voxel Tools | [Zylann/godot_voxel](https://github.com/Zylann/godot_voxel) | MIT | Só Godot 4 (módulo/GDExtension C++) | Não — entrou agora |
| 5 | Recast Navigation | [recastnavigation/recastnavigation](https://github.com/recastnavigation/recastnavigation) | zlib | C++ sem dependência; JS/WASM via recast-navigation-js | Sim |

Verificado em 2026-12-29 nos repositórios oficiais e na documentação de cada projeto.

---

## 1. Jolt Physics — física de corpo rígido nível AAA

- **O que é:** biblioteca C++ de física de corpos rígidos e detecção de colisão, pensada pra usar vários núcleos sem travar o resto do jogo. É a física de *Horizon Forbidden West* e *Death Stranding 2* — isso está no README oficial, não é exagero do reel. Autor: Jorrit Rouwe, ex-Guerrilla; palestra dele na GDC 2022 explica a arquitetura.
- **Licença/maturidade:** MIT, uso comercial livre. Projeto maduro, ativo, com amostras e documentação; simulação determinística (dá pra replicar cliente remoto só mandando os inputs, dentro dos limites documentados).
- **Onde encaixa:** no Godot 4.4+ ele já vem integrado — Project Settings → Physics → 3D → Physics Engine → Jolt Physics (projeto novo já nasce com ele, segundo a doc do Godot; alguns ajustes finos de junta não são suportados e geram aviso). Fora do Godot é biblioteca C++ pra compilar e linkar. No navegador existe o port oficial em WebAssembly (JoltPhysics.js), com demo rodando no browser.
- **Pro Ginzu:** hoje, nada direto — Reino Minado é grade 2D com A* próprio, BuddyPoke é minigame web sem física 3D pesada, mini-me é cena low-poly estática. Física AAA em WASM pesa no carregamento e no celular pra resolver problema que ele não tem. Vale guardar pra: (a) um jogo web 3D com objeto caindo/empilhando de verdade, (b) o dia em que ele abrir o Godot — aí o Jolt já está lá, de graça, sem instalar nada. Não confundir "física do Horizon" com "meu jogo vai parecer Horizon": física é uma peça, o resto é arte, animação e design.

## 2. Terrain3D — terreno editável grande no Godot

- **O que é:** sistema de terreno editável de alta performance pro Godot 4, escrito em C++ como GDExtension (funciona com build oficial do Godot, sem recompilar a engine). Esculpir montanha, pintar textura no chão, plantar árvore/folhagem com instanciamento, buraco, LOD por clipmap de geometria, terreno de dezenas de metros até dezenas de quilômetros, importação de heightmap (Gaea, Unity, Unreal, HTerrain) e modo de shader low-poly que combina com estética estilizada.
- **Licença/maturidade:** MIT, sem versão paga. Ativo desde 2023, documentação completa (terrain3d.readthedocs.io), comunidade e Discord. Pegadinha real: versão do Terrain3D casa com versão menor do Godot — atualizar o Godot costuma pedir Terrain3D correspondente.
- **Onde encaixa:** só Godot 4. Não é biblioteca web, não roda em Three.js, não entra em projeto HTML. Export web do Godot com GDExtension é caminho frágil/pesado comparado a um jogo web nativo — não é a rota browser-first do Ginzu.
- **Pro Ginzu:** como peça, só se ele fizer um jogo 3D no Godot (mundo aberto low-poly estilo PS2/PS3 é onde ele brilha). Como técnica, vale estudar: clipmap (detalhe perto, simplifica longe), pintura de textura por camada e instanciamento de folhagem são as mesmas ideias de [`tecnicas/otimizacao.md`](../tecnicas/otimizacao.md) (LOD, instancing) aplicadas a terreno. Pro Reino Minado, o "terreno" é tile 2D — nada daqui entra sem trocar de stack.

## 3. Effekseer — editor de efeito de partícula (magia, explosão, hit)

- **O que é:** editor visual de efeito de partícula feito pra jogo: monta o efeito em nós/linha do tempo (explosão, magia, rastro, impacto) e toca no jogo via runtime, ou exporta como animação 2D/sprite. Runtimes oficiais pra Unity, Unreal, Godot (plugin EffekseerForGodot4), Cocos2d-x, RPG Maker MZ e WebGL, além das APIs gráficas nativas.
- **Licença/maturidade:** MIT no editor e no runtime; texturas e efeitos de exemplo em CC0 — pode usar em jogo comercial sem royalty. Projeto antigo e mantido (release 1.80.x em 2026), editor desktop Windows/macOS/Linux. Não tem editor web nem colaboração em nuvem; pra tocar no jogo precisa instalar o runtime da engine alvo, o efeito não é arquivo solto que se autoexecuta.
- **Onde encaixa:** em qualquer engine com runtime — e, importante pro Ginzu, **exportando sprite sheet 2D** ele entra em jogo web/canvas comum, sem runtime nenhum.
- **Pro Ginzu:** é o mais aproveitável da lista hoje. Reino Minado vive de juice (acerto, escavação, dragão morrendo, tesouro abrindo): desenhar o efeito no Effekseer e exportar frames em sprite sheet dá efeito bonito sem custo de partícula em tempo real no celular — combina com a meta de 70–75 fps e com o cache de sprite de [`tecnicas/sprite-stacking.md`](../tecnicas/sprite-stacking.md). BuddyPoke idem pra efeito de minigame. Cuidado: efeito 3D volumétrico destoa de pixel art se não for desenhado na paleta/estilo do jogo; use como gerador de frame, não como estética pronta.

## 4. Voxel Tools (godot_voxel) — mundo voxel cavável no Godot

- **O que é:** módulo/extensão C++ do Zylann (Marc Gilleron) pra terreno volumétrico no Godot 4: mundo de blocos estilo Minecraft **ou** voxel suave (marching cubes/transvoxel) com caverna, túnel e saliência que o jogador cava e destrói em tempo real, geração procedural infinita por chunk/streaming, colisão integrada à física do Godot e alternativa rápida estilo Minecraft, LOD. É o que permite "cavar/destruir o mundo" que o reel mostra.
- **Licença/maturidade:** MIT, projeto sem fins lucrativos de voluntários, desde 2016, ativo (release 1.7 em 2026, pra Godot 4.5+). Não é da equipe do Godot; é módulo de terceiro — a forma de instalar (módulo compilado × GDExtension) e a versão do Godot importam, confira a doc antes.
- **Onde encaixa:** só Godot 4 desktop na prática. Voxel editável em tempo real é pesado de CPU/memória; no navegador do celular, com a stack atual, não é viável — as opções voxel web do catálogo (voxelize, noa, Luanti) são outro nível de ambição.
- **Pro Ginzu:** referência de técnica e de design, não peça. O Reino Minado já é, no fundo, um jogo de cavar tile a tile com dedução — a lição aproveitável é conceitual: chunk, streaming e "o mundo guarda o que foi cavado" (ver também [`referencias/minecraft.md`](../referencias/minecraft.md)). Se um dia ele quiser um sandbox voxel de verdade, o caminho honesto é Godot + Voxel Tools no PC, sabendo que isso abandona o browser-first.

## 5. Recast Navigation — navmesh e multidão que não tromba

- **O que é:** o conjunto padrão da indústria pra navegação 3D: **Recast** gera a navmesh automaticamente a partir da geometria da fase (voxeliza o cenário e "molda" a malha de onde dá pra andar), **Detour** faz pathfinding e consultas em runtime, **DetourTileCache** faz streaming de navmesh pra mundo grande e **DetourCrowd** move agentes com desvio local pra multidão não se atravessar. É o "inimigo acha caminho" do reel.
- **Licença/maturidade:** zlib (permissiva, uso comercial livre), C++ sem dependência nenhuma (compila com compilador C++98), documentação em recastnav.com. É código veterano usado em jogo AAA há mais de uma década — a parte "profissional" do reel aqui é verdade.
- **Onde encaixa:** qualquer engine C++; no navegador, via recast-navigation-js (WASM, com integração Three.js, gera navmesh em runtime e tem Crowd). No Godot, a navegação própria já usa a mesma ideia (navmesh + avoidance), então Recast cru é mais pra engine própria/Unity/web.
- **Pro Ginzu:** Reino Minado não precisa — grade 2D pede A* em tile, que ele já tem e é mais barato e previsível pra dedução. Recast passa a valer num jogo web 3D com NPC andando em cenário aberto (mini-me/Room se virar mundo explorável com personagem, ou um RPG 3D low-poly): aí recast-navigation-js + Three.js é a peça certa, sem inventar pathfinding 3D na mão. Custo: WASM a mais no carregamento; só traga quando houver NPC de verdade.

---

## As 5 categorias sem nome — escolha nossa, não do vídeo

O reel só cita a categoria e guarda o nome pro comentário "JOGO". **Não sabemos quais são os repositórios dele e não vamos fingir que sabemos.** Abaixo vai a melhor opção aberta verificada de cada categoria, rotulada como escolha nossa — várias já estavam no catálogo antes do reel existir.

### Textura — nossa escolha: Material Maker

[RodZill4/material-maker](https://github.com/RodZill4/material-maker), MIT, já estava no catálogo. Editor de textura procedural por nós (baseado no Godot): conecta ruído, padrão e filtro num grafo e sai material PBR (albedo, normal, roughness) e pintura em modelo 3D, exportando pra Godot/Unity/Unreal/Blender. É o "Substance Designer grátis" da prática. Pro Ginzu: útil pra textura de chão/parede de cena 3D low-poly (mini-me/Room, um futuro jogo Godot); pra pixel art do Reino Minado, textura PBR não entra — lá quem manda é sprite desenhado. Alternativa de biblioteca pronta CC0: Poly Haven/ambientCG, quando a ideia é baixar em vez de gerar.

### Animação de personagem — nossa escolha: Mesh2Motion

[Mesh2Motion/mesh2motion-app](https://github.com/Mesh2Motion/mesh2motion-app), código MIT e animações/modelos CC0 — entrou no catálogo agora. É o "Mixamo aberto": roda no navegador sem conta, importa modelo GLB, encaixa esqueleto (humano e também animal, dragão, aranha, cavalo etc.), aplica biblioteca de animações prontas e exporta GLB (e FBX) com os clipes. Pro Ginzu é a peça mais browser-first desta lista inteira: personagem low-poly do BuddyPoke/mini-me ganhando andar/correr/dançar sem riggar na mão e sem depender de conta Adobe. Limite honesto: esqueleto de tipo fixo que você ajusta arrastando junta — não é mocap nem animação autoral; pra movimento com personalidade continua valendo keyframe no Blender (Rigify, GPL, já conhecido).

### Modelo 3D mais leve — nossa escolha: meshoptimizer/gltfpack (+ glTF-Transform)

[zeux/meshoptimizer](https://github.com/zeux/meshoptimizer), MIT, já estava no catálogo, junto de [donmccurdy/glTF-Transform](https://github.com/donmccurdy/glTF-Transform), MIT. O gltfpack otimiza arquivo glTF/GLB: quantiza geometria, funde malha pra cortar draw call, comprime com codec meshopt e textura em KTX2/Basis; o glTF-Transform faz o mesmo por script/CLI em Node e no navegador (dedup, prune, quantize, meshopt). Pro Ginzu isso é ouro puro e já devia estar no pipeline: modelo do BuddyPoke e do mini-me/Room carregando rápido no celular é exatamente "modelo mais leve" — ver também compressão de textura e draw call em [`tecnicas/otimizacao.md`](../tecnicas/otimizacao.md). Pegadinha: arquivo comprimido com meshopt/KTX2 exige decoder no loader (Three.js suporta os dois); teste o carregamento, não só o tamanho.

### Terreno gerado sozinho — nossa escolha: THREE.Terrain

[IceCreamYou/THREE.Terrain](https://github.com/IceCreamYou/THREE.Terrain), MIT, já estava no catálogo. Geração procedural de terreno pra Three.js no navegador: heightmap por ruído (Perlin, Simplex, Worley, diamond-square e combinações), textura por altura, espalhar grama/objeto e seed reproduzível. É a versão web honesta da categoria: em vez de editor de terreno desktop, o terreno nasce do código na hora de jogar. Pro Ginzu: serve pra cena 3D web com paisagem (mini-me explorável, um protótipo de mundo aberto low-poly) sem asset pesado. Limite: é heightmap — sem caverna/túnel (isso é voxel, item 4) e sem a edição visual do Terrain3D; quem controla é o parâmetro do ruído.

### Criar o próprio motor — nossa escolha: raylib

[raysan5/raylib](https://github.com/raysan5/raylib), zlib, já estava no catálogo. Biblioteca C99 simples, sem dependência externa, que dá janela, desenho 2D/3D, entrada, áudio e carregamento de modelo — e **você** escreve o loop, a cena e as regras: é o caminho clássico de "fazer a própria engine" sem começar do zero absoluto. Compila pra Windows/Linux/macOS/Android e HTML5/WebAssembly. Pro Ginzu: como aprendizado de como engine funciona por dentro, é excelente; como stack de produção, troca o conforto do navegador/Vercel por toolchain C e build por plataforma — só vale se o objetivo for aprender motor, não lançar jogo rápido. Se a vontade for "motor próprio mas na web", a resposta continua sendo Three.js/Babylon do catálogo, que já são o motor.

---

## Veredito final, sem marketing

- **O reel acerta** em apontar peças profissionais reais e gratuitas de verdade (MIT/zlib, uso comercial livre) — Jolt, Recast e Effekseer são padrão de indústria, Terrain3D e Voxel Tools são o melhor do ecossistema Godot nas suas categorias.
- **O reel esconde** que a lista é Godot-desktop, que ele não testou instalar, que a IA que monta tudo é paga e que "jogo profissional" não sai de empilhar 10 repositórios: sai de escopo pequeno, arte com direção e jogo terminado — que é o que as referências deste repertório mostram jogo após jogo.
- **Pro Ginzu hoje:** Effekseer exportando sprite de efeito pro Reino Minado/BuddyPoke; Mesh2Motion pra animar personagem web sem conta; gltfpack/glTF-Transform no pipeline de modelo; Recast-js e Jolt-WASM guardados pra quando houver 3D de verdade no navegador; Terrain3D e Voxel Tools como referência e como porta pro Godot, se um dia ele quiser sair do browser.
