# Otimização de jogo: culling, LOD e as técnicas irmãs

Origem: reel do @canalspawayz, "Otimizações dos Jogos Parte 1", explicando três técnicas clássicas — **Frustum Culling** (só renderiza o que está no campo de visão da câmera), **Occlusion Culling** (objeto atrás de parede não é desenhado) e **LOD / Level of Detail** (objeto longe troca por modelo simples, até virar um plano com textura). Terceira fonte: PéVirado (@peviradojogos), "Otimização nos Games Parte 2" — object pooling de balas ("Atirou e a bala sumiu? Ela só voltou para a fila"), instancing da floresta e iluminação assada; o aprofundamento de pooling e a seção de baked lighting vêm daí. Segunda fonte incorporada: Artur Mendes (@4rturmendes), "A Arte de OTIMIZAR Jogos" (2026-12-19, 16min25s) — a tese dele resume o assunto: otimização é fazer caber no console um jogo que não cabe, escondendo o corte onde o jogador não olha (atrás da câmera, lá longe, no disco e atrás de uma animação). Este documento aprofunda as três, junta as irmãs que completam o repertório pra jogo web e celular e aplica nos projetos do Ginzu: Reino Minado (meta 70–75 fps no celular), BuddyPoke (3D web multiplayer) e mini-me/Room (Three.js). Timestamps abaixo são do vídeo do Artur Mendes.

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

Nuance importante (vídeo, 01:07–02:19): frustum culling **não descarrega nada da memória** — só pula o desenho. O GIF famoso do documentário de Horizon Zero Dawn (mundo só dentro do cone da câmera) fez muita gente achar que o jogo apagava e recarregava o mundo a cada giro de câmera; Sean Barrett escreveu um texto só pra corrigir isso. O que sai da tela continua existindo e simulando: é por isso que dá pra bater de ré num carro atrás de você. Tem que ser assim, porque virar a câmera é instantâneo e não daria tempo de buscar o modelo de novo. Cena do Horizon tem de 500 mil a 1,5 milhão de objetos e a decisão do que desenhar leva ~2ms — é provavelmente o truque mais usado que existe (até Toy Story usava, segundo Barrett). Exceção que confirma a regra: Rage (id Software) trocava textura conforme a câmera virava (texture streaming/virtual texturing), e GTA antigo apagava entidade de verdade — isso já é outra técnica, a bolha de simulação, abaixo.

### 2. Occlusion Culling — não desenhar o que está atrás de parede

Objeto dentro do frustum mas totalmente escondido atrás de geometria opaca também não precisa ser desenhado. Diferente do frustum, isso exige saber o que bloqueia o quê, e aí mora o custo: ou pré-calcula (bake) o que é visível de cada região, ou testa em tempo real com consultas de visibilidade na GPU/CPU.

- **Unity**: bake com Umbra — marca parede/chão como Occluder Static e o resto como Occludee Static, Window > Rendering > Occlusion Culling > Bake. Forte em interior (sala, corredor, prédio); fraco em mundo aberto, onde quase nada bloqueia nada.
- **Unreal**: occlusion por hardware com consultas, mais *precomputed visibility* em célula pra cena estática.
- **Godot 4**: rasteriza a geometria oclusora simplificada num buffer de baixa resolução na CPU (Embree) e testa a caixa de cada objeto contra ele; precisa ativar nas configurações do projeto e assar os oclusores (`OccluderInstance3D`).
- **Three.js/web**: não tem occlusion culling pronto. O equivalente prático em jogo web é desenho de trás pra frente com depth buffer (a GPU descarta pixel escondido, mas o draw call já foi pago) ou culling manual por setor/portal em mapa fechado.

Custo e armadilha: bake ocupa memória e tempo de build, objeto dinâmico não vira oclusor, e cena aberta ganha pouco ou nada. Em jogo 2D de tile visto de cima, occlusion culling quase nunca é a resposta — o que esconde tile é a borda da tela, e isso é frustum/viewport culling. Onde ele brilha é 3D fechado: quarto do Room, interior de prédio, dungeon.

Versão arte-e-design da mesma ideia (vídeo, 05:30–06:20): no Crash Bandicoot do PS1, a visibilidade era pré-calculada offline (câmera em trilho) com orçamento duro de ~800 polígonos visíveis por posição no primeiro jogo. Onde estourava, a Naughty Dog colocava folha/mato na frente da câmera pra tampar o fundo — o mato em primeiro plano do Crash é oclusor disfarçado de cenário, e é mais barato que modelar o fundo. Lição web: curva, parede, árvore grande, prédio e névoa bem colocados são occlusion culling de graça; desenhar o mapa pensando no que bloqueia a vista vale tanto quanto o bake da engine. No Reino Minado, o equivalente é o castelo/pedra/mata da borda fechando a leitura do mapa sem precisar desenhar (nem simular detalhe) atrás deles.

### 3. LOD (Level of Detail) — longe, modelo simples

Objeto longe ocupa poucos pixels; gastar o modelo completo nele é desperdício. LOD troca a malha por versões cada vez mais simples conforme a distância ou o tamanho na tela: LOD0 completo de perto, LOD1 médio, LOD2 simples, e no limite um *billboard* — plano com textura do objeto, sempre virado pra câmera — ou some de vez (culled). Árvore em jogo de mundo aberto é o exemplo clássico: de perto é tronco e copa modelados, de longe é um plano com desenho de árvore.

- **Unity**: componente LOD Group com as malhas por nível e limiar por fração da altura da tela; transição pode ter fade cruzado pra disfarçar a troca.
- **Unreal**: LOD automático na importação, HLOD (vários objetos viram uma malha só de longe) e Nanite como evolução virtualizada dessa ideia.
- **Godot 4**: LOD automático de malha na importação e *visibility ranges* manuais por nó (trocar por impostor, esconder detalhe, fade por distância) — os dois podem coexistir.
- **Three.js**: objeto `THREE.LOD` com níveis por distância; em cena web, o uso mais comum é simplificar modelo importado e limitar detalhe de avatar/objeto decorativo.
- **2D/pixel art**: o LOD é sprite menor ou menos frames de animação quando o tile está pequeno no zoom afastado; detalhe que não lê em 24px não precisa ser desenhado em 24px.

Custo e armadilha: cada nível é um asset a mais pra produzir e manter, a troca pode "pular" na tela se o limiar estiver mal posto, e fade de transição custa transparência (overdraw). LOD resolve triângulo e pixel, não resolve draw call: mil objetos simples continuam mil chamadas — isso é batching/instancing, abaixo. As variações que o vídeo mostra (03:02–05:30) são onde o LOD vira repertório de verdade:

- **Proxy/HLOD de região inteira**: de longe, Vinewood Hills no GTA V (vários km², dezenas de casas) é uma peça só de ~2.500 triângulos com uma textura esticada por cima, num draw call só — num frame com mais de 4.000 comandos de desenho (dissecado por Adrian Courrèges). Não é cada casa simplificada: é o bairro inteiro virando um modelo só. É o HLOD do Unreal e o truque certo pra fundo de cena web: cidade/montanha/floresta ao longe = uma malha mesclada com textura assada, não cem objetos simples. No Room/mini-me, o "fora da janela" e a prateleira ao fundo pedem isso, não modelo completo.
- **Esconder a troca (pop-in)**: GTA V desenha o modelo entrando todo furadinho (dither/screen-door: pula pixel sim, pixel não, padrão complementar nos dois níveis) e o antialiasing temporal borra por cima, então o nível novo dissolve em vez de pular. Some a isso névoa sobre o que tem menos detalhe e histerese (limiar de ida diferente do de volta, pra não piscar parado na fronteira). Em Three.js/web sem TAA garantido, o equivalente barato é fade curto, troca longe o bastante pra ocupar poucos pixels, ou névoa/cor de fundo casando — e testar em movimento, porque screenshot parado não mostra pop-in.
- **Só o sinal, sem o objeto**: de noite e de longe, carro no GTA V é só dois faróis andando (quad com textura de luz); o carro só existe quando você chega perto — e toda luz distante corresponde a uma lâmpada real ao chegar lá, então a ilusão se sustenta. Reflexo de água é a cena desenhada de cabeça pra baixo num buffer de 240×120, disfarçado pela ondulação. Regra: efeito secundário (reflexo, sombra, brilho ao longe) roda em resolução/fidelidade muito menor que a cena principal, porque o olho não confere detalhe ali. No BuddyPoke, sombra/reflexo de avatar longe e luz decorativa entram nessa conta; no Reino Minado, brilho/efeito de tile distante idem.
- **Impostor octaédrico**: a árvore distante do Fortnite não é um billboard único — é foto do modelo tirada de muitos ângulos (o vídeo fala em 144, grade 12×12), e o shader mistura as três vistas mais próximas da direção da câmera numa plaquinha de poucos triângulos, com normal/profundidade assadas pra reluzir certo. Custa memória de atlas por modelo, então só compensa pra objeto repetido centenas de vezes (árvore, pedra, prédio). Pra web, billboard simples ou sprite 3/4 pré-renderizado costuma bastar; impostor octaédrico é pra floresta/cidade distante de verdade.

## As irmãs (web e celular)

### Object pooling — reutilizar em vez de criar e jogar fora

Criar e destruir objeto toda hora (projétil, partícula, inimigo, texto flutuante) gera lixo de memória; a coleta de lixo do JavaScript pausa o frame e aparece como engasgo. Pool mantém uma lista de objetos mortos prontos pra reaproveitar: pega, usa, devolve. Vale pra entidade de jogo e pra vetor/matriz temporária dentro do loop — nada de `new` desnecessário por frame.

É o truque da parte 2 da série "Otimização nos Games" do PéVirado (@peviradojogos, jogos indie brasileiros no navegador): "Atirou e a bala sumiu? Ela só voltou para a fila". A bala não é destruída ao acertar ou sair da tela — volta pra fila e o próximo tiro reutiliza a mesma bala. Abaixo, o aprofundamento que o reel resume em segundos.

**Por que criar bala toda hora engasga (o custo de verdade no navegador).** A 60 fps, cada frame tem 16,7 ms pra tudo: lógica, colisão, desenho. O coletor de lixo do JavaScript (V8 no Chrome/Android) é geracional: objeto novo nasce numa área jovem (nursery) e, quando ela enche, roda uma coleta menor que pausa a execução. Uma bala sozinha é barata; o problema é a rajada — explosão com 180 partículas, cada uma com vetor de velocidade, cor e closure de tempo de vida, tudo jogado fora dois segundos depois, bem no pico da ação. A coleta cai dentro do orçamento do frame e rouba 2–3 ms: o frame que levaria 14 ms leva 19, e o jogador sente o tranco. FPS médio continua bonito; é o pior percentil de tempo de frame que entrega o engasgo (ver "Medir FPS de verdade"). A disciplina que resolve tem nome: **alocação zero em regime** depois do aquecimento — código que roda todo frame ou em rajada não cria lixo; código frio (menu, loja, save, loading) pode alocar à vontade.

**Pool de projéteis em detalhe.** O desenho mínimo tem três peças: a fila de objetos livres, `acquire()` (pega um livre, marca ativo, entrega) e `release()` (desativa e devolve pra fila). O que separa pool bom de pool que vira bug:

- **Pré-alocar no carregamento (prewarm)**: crie o lote inicial durante o loading ou a transição, não no meio do tiroteio. Tamanho pelo pico simultâneo real do design — cadência da arma × vida da bala × atiradores simultâneos — com margem, não pelo chute. Pool de 64 balas pra arma que nunca passa de 12 vivas é memória parada; pool de 12 pra chefe que cospe 60 é alocação no pico.
- **Ativar/desativar em vez de criar/destruir**: objeto livre não atualiza, não desenha, não colide, não toca som e não fica referenciado em lista de gameplay. Em engine com cena (Unity/Godot/Three.js), é `SetActive(false)`/`visible = false` + sair dos sistemas; em canvas/JS puro, é a flag `active` e o loop só varre os ativos.
- **Reset de estado completo, num lugar só**: todo campo mutável volta ao valor de nascimento — posição, velocidade, dano, dono/time, tempo de vida, perfuração, alvos já atingidos (`hitTargets.clear()`), tint/opacidade, frame de animação, callback e timer. O bug clássico do pool é o estado fantasma: a bala nova herda o `piercing = true` ou o dono da vida anterior. Reset no `acquire()` (quem pega recebe limpo) ou no `release()` (quem devolve entrega limpo) — escolha um, documente, e nunca os dois pela metade.
- **Estrutura O(1) sem alocação escondida**: array único particionado por um cursor `activeCount`, com swap-remove ao liberar (o último ativo ocupa o buraco) — adquirir e liberar são O(1), sem `splice`, sem `filter` criando array novo por frame, sem `shift()` de fila. Detalhe do loop: ao liberar o índice `i` com swap-remove, **não incremente `i`**, senão o objeto que caiu no buraco pula um tick de atualização. E nada de alocação aninhada disfarçada: reutilizar a casca mas fazer `b.pos = {x, y}` ou montar string nova no `acquire()` derrota o pool — campo primitivo achatado no próprio objeto (`b.x`, `b.y`, `b.vx`).
- **Crescer sob demanda, com teto e política de estouro**: se a fila esvaziar, as opções são criar mais (cresce e fica — bom se o pico era subestimado, ruim se vaza), recusar o spawn (tiro não sai — péssimo se for o jogador), ou reciclar o mais antigo (ótimo pra partícula e texto flutuante, aceitável pra bala de inimigo, nunca pra bala do jogador). Partícula e dano flutuante: recicla o velho sem dó. Projétil do jogador: pool dimensionado pra nunca estourar.
- **Um pool por tipo, não um pool genérico**: bala, partícula, texto de dano e inimigo têm reset, tamanho e política de estouro diferentes. Pool genérico sem tipo mistura regra e esconde bug; pool pequeno e específico por entidade é mais fácil de depurar. O mesmo vale pra temporário de loop: vetor/matriz scratch reutilizado (`tmpVec.set(...)` em vez de `new THREE.Vector3()` por frame) e buffer de saída passado pelo chamador em vez de helper retornando `{x, y}` novo.

**O que merece pool e o que não merece.** Merece o que nasce e morre em rajada dentro do loop: projétil, partícula/faísca/confete, texto de dano, inimigo repetido, pickup, cápsula, voz de áudio sobreposta, buffer de consulta de colisão. Não merece o que nasce uma vez por cena ou encontro: chefe, fase, tela modal, item de loja — o churn é zero e o reset complexo só cria bug de estado sujo. Pool também não conserta gargalo de desenho: mil balas pooladas continuam mil `drawImage`/draw calls — isso é atlas + batching/instancing, abaixo. Pool ataca alocação e GC, não pixel.

**Armadilhas.**

- **Estado sujo reutilizado** (acima): o reset incompleto é o bug número um; campo novo na entidade entra no reset no mesmo commit, senão nasce fantasma.
- **Referência vazando / use-after-release**: míssil teleguiado guardando referência direta pro inimigo poolado; o inimigo morre, volta pra fila e renasce como outra coisa do outro lado do mapa — e o míssil persegue o renascido. Correção: guardar id + contador de geração (a referência só vale se a geração bater) ou limpar alvo/dono/callback no reset de quem aponta.
- **Liberação dupla**: devolver o mesmo objeto duas vezes põe ele duas vezes na fila e ele é entregue pra dois donos ao mesmo tempo. Flag `active` conferida no `release()` (e assert em build de desenvolvimento) mata a classe inteira do bug.
- **Pool gigante parado**: pré-alocar pelo pior caso imaginável segura memória e tempo de loading à toa, e em celular memória parada também é custo (pressão de GC do resto, aba descartada). Dimensione pelo pico medido, cresça sob demanda com teto, e encolha/descartes pools de fase ao trocar de cena.
- **Otimizar sem medir**: se o profile não mostra coleta caindo no frame cheio, pool é complexidade sem retorno. Meça tempo de frame e alocação (DevTools Performance/Memory) na cena de rajada antes e depois.

**Nos projetos do Ginzu.** Reino Minado: partícula de escavação/combate, texto flutuante de recurso/dano, projétil de torre/guerreiro e unidade repetida são os candidatos — com teto de partículas vivas e reciclagem do mais antigo, protegendo a meta de 70–75 fps no celular; camponês/guerreiro individual perto da câmera pode ser poolado, mas a conta agregada fora da bolha de simulação não precisa de objeto nenhum. BuddyPoke: efeito de minigame (confete, faísca, projétil de Bonk), texto flutuante e avatar temporário de bot; objeto Three.js poolado nasce uma vez e só alterna `visible`, sem criar geometria/material por spawn. Quartinho: pool quase não se aplica (um personagem, poucos objetos) — só partícula de efeito e balão de pensamento reutilizado, se um dia houver rajada; aqui, não poolar é a otimização certa.

### Sprite atlas / texture packing — uma imagem, muitos sprites

Juntar todos os sprites numa imagem só (atlas) permite desenhar qualquer um com recorte (`drawImage` com retângulo fonte, ou UV em WebGL) sem trocar de textura. Troca de textura quebra batch e custa; atlas é o que viabiliza batching em 2D e reduz requisição de rede. Ferramentas: TexturePacker, free-tex-packer, ou gerar o atlas no build. Cuidado com *bleeding* (vazamento da cor do sprite vizinho na borda): deixe 1–2px de respiro e extrude a borda.

### Batching e instancing — mil objetos, uma chamada

Cada objeto desenhado é um *draw call*: a CPU prepara e a GPU executa. Em celular, centenas de draw calls já pesam mais que milhões de triângulos. **Batching** junta geometria estática de mesmo material numa malha só. **Instancing** desenha N cópias da mesma geometria+material num draw call só, cada uma com sua matriz (posição/rotação/escala) e cor opcional: árvore, pedra, tile decorativo, mob repetido. Three.js: `InstancedMesh` (mesma geometria) e `BatchedMesh` (geometrias diferentes, um call, com culling por instância). Em canvas 2D, o equivalente é desenhar tudo do mesmo atlas em sequência sem trocar estado (fonte, sombra, filtro) entre um sprite e outro.

### Iluminação assada (baked lighting) — sombra pintada, não calculada

Terceiro truque da parte 2 do PéVirado: a sombra estática no chão muitas vezes não é calculada em tempo real — foi pintada/assada antes. Se a árvore se mover, a sombra fica pra trás, porque ela é textura, não simulação. Luz dinâmica de verdade (sol se movendo, sombra de tudo em tudo) é das coisas mais caras do frame; cenário que não se mexe não precisa pagar esse preço todo frame.

- **Lightmap**: a iluminação do cenário estático é calculada uma vez no editor/build e gravada numa textura que multiplica a cor da superfície. Unity (baked GI/lightmapping), Unreal (Lightmass, hoje opcional com Lumen) e Godot (`LightmapGI`) têm o fluxo pronto: marcar o que é estático, assar, e em runtime só amostrar textura. Personagem e objeto móvel usam luz dinâmica barata ou sonda de luz (light probe) pra casar com o fundo assado.
- **Sombra blob**: o atalho 2D/3D barato — um círculo escuro semitransparente embaixo do personagem, desenhado como sprite/quad. Não é sombra real, mas ancora o personagem no chão por quase zero custo; em pixel art e low-poly, lê melhor que sombra dinâmica serrilhada.
- **Assado na arte**: em 2D, a sombra já nasce no sprite/tile (lado sombreado do prédio 3/4, sombra da árvore no tile de grama). É o baked lighting do Reino Minado: o volume 3/4 vem pintado no sprite, e o frame só copia pixel — nenhum cálculo de luz em runtime.
- **Armadilha**: assado não reage — porta que abre, objeto que cai e ciclo dia/noite quebram a ilusão ou exigem assar variantes (dia/noite = dois lightmaps e mistura). Regra: assa o que é arquitetura e cenário fixo; o que se mexe ou muda de estado usa luz dinâmica contida ou blob. E lightmap grande é memória de textura: resolução por importância, não uniforme.

### Dirty rectangles e cache de tile — só redesenhar o que mudou

Se quase nada muda entre frames, redesenhar tudo é desperdício. **Dirty rectangle**: marca a região alterada e repinta só ela. **Cache de tile/camada**: renderiza o terreno estático uma vez num canvas fora da tela e copia a janela visível a cada frame; só unidade, efeito e HUD desenham por cima. É o coração do desempenho do Reino Minado: terreno em cache, sprite em cache, frame novo só compõe. Armadilha: cache grande demais estoura memória de celular; cache por chunk (abaixo) equilibra.

### Particionamento espacial — grid, quadtree

Pra responder "o que está perto daqui" sem varrer o mundo inteiro: divide o mapa em células (grid uniforme, o natural em jogo de tile) ou árvore de quadrantes (quadtree/octree em 3D). Colisão, IA, culling e busca de vizinho consultam só as células relevantes. No Reino Minado, a grade já é o particionamento: vizinho de tile é índice, não busca. O erro clássico é A* ou varredura de mapa inteiro por unidade por frame — caminho se calcula sob demanda e se guarda, rota impossível se lembra.

### Chunk loading e streaming — mundo grande em pedaços

Mapa grande não cabe inteiro na memória nem precisa: divide em chunks (Minecraft usa 16×16 blocos) e carrega/gera só os chunks ao redor do jogador, descarregando os distantes. Serve pra memória, pra tempo de carregamento e pra culling (chunk fora da vista nem testa objeto). Em web, streaming também é asset: baixar nível, textura e som sob demanda em vez de tudo no primeiro load.

O vídeo mostra o limite físico disso (05:30–09:06): PS1 tinha 2 MB de RAM e fase de Crash não cabia inteira — só ficava o pedaço em volta do personagem, e cada passo buscava mais um pedaço no CD, a ponto de a Sony se preocupar com o desgaste do leitor (as versões da história divergem no número de leituras, o ponto é o streaming constante). GTA III lia a cidade do disco enquanto você dirigia, com o mesmo medo de gastar o console do jogador. E streaming impõe teto de design: avião no GTA V é bem mais lento que avião de verdade porque voando o jogo não acompanha carregar a cidade embaixo (de cima, ela entra em LOD mais simples); corredor linear do Crash existe porque o streaming só previa bem uma direção. Tradução web: velocidade de câmera/personagem, tamanho do chunk e distância de pré-carga são uma conta só — se o jogador atravessa o mapa mais rápido do que a rede/disco entrega, ou limita a velocidade, ou pré-carrega mais longe, ou aceita pop-in. No Reino Minado Infinito, pan/zoom rápido pede margem de tiles pré-desenhados além da viewport; no BuddyPoke, entrar em minigame pede pré-carregar o próximo enquanto o atual ainda roda.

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

## O que o vídeo acrescenta: simulação, loading e disco

### Bolha de simulação — não simular o que ninguém vê (simulation LOD / despawn)

Frustum culling pula o desenho; a bolha de simulação pula a existência. Entidade longe ou fora da vista não roda IA, física nem colisão — ou nem existe, sendo criada na borda da bolha e apagada ao sair dela (vídeo, 02:19–03:02). No GTA III/Vice City, carro na frente aguentava até ~90 m, mas fora da vista sumia com 25 m (spawn a ~15 m atrás): olhar pra trás apagava o trânsito da frente, e speedrunner usa isso de propósito pra esvaziar a rua. No San Andreas, Obbe Vermeij pôs a correção que importa: carro precisa ficar 2 segundos fora da tela pra sumir. E carro além de ~20 m não tinha física/colisão; ao aproximar, a física ligava e dava pra ver o carro "cair" um pouquinho assentando a suspensão.

A mesma ideia em camadas é o LOD de IA: em Assassin's Creed Unity, cena com 10.000 pessoas tinha só ~40 com IA completa (autônomas, perto do jogador); o resto era boneco simples (puppet/low-res, animação barata, sem física pesada) que virava NPC completo ao entrar na multidão — trocando de camada sem o jogador notar (vídeo, 05:06–05:30).

Como aplicar sem quebrar o jogo:

- **Camadas por distância/relevância**: perto = IA+física+animação completas; médio = movimento simples sem colisão fina; longe = número/estatística ou nada. Atualizar camada distante em taxa menor (ex.: 5–10 Hz, ou só quando o jogador se aproxima) é metade do ganho.
- **Histerese e carência**: nunca apagar no instante em que sai da tela — timer de graça (os 2s do San Andreas) e limiar de saída maior que o de entrada evitam entidade piscando na borda e exploit de olhar pra trás.
- **Preservar o que o jogador lembra**: o que ele viu, danificou ou está perseguindo não some; bolha vale pra ambiente descartável (trânsito, multidão, mob de fundo), não pra estado que o jogador confere.
- **Armadilha**: física ligando na aproximação (o "tombo" do carro), NPC trocando de rosto/corpo na troca de camada e simulação distante divergindo do que o jogador encontra ao chegar. Troca de camada longe, fora da vista ou disfarçada.

Nos projetos: Reino Minado não simula guerreiro/camponês fora da região ativa em detalhe — fora da tela, marcha vira conta agregada (quantos chegam e quando), e unidade individual só existe perto; isso protege os 70–75 fps sem mudar o resultado da batalha. BuddyPoke: avatar longe sem animação completa nem física, minigame fora de foco pausado/reduzido, e no multiplayer o servidor só manda atualização detalhada de quem está perto/relevante (interest management é a bolha de simulação do lado da rede).

### Loading escondido — transição que trabalha (airlock)

Tela de loading é espera confessada; loading escondido é a mesma espera vestida de jogo (vídeo, 00:00–00:18 e 10:13–11:20). Trocar de personagem no GTA V (câmera sobe, atravessa o mapa, desce no outro) são ~5 segundos pro streaming trocar um pedaço de Los Santos por outro. Elevador do primeiro Mass Effect, metrô de viagem rápida do Homem-Aranha, porta pesada, corredor com curva, fresta que o personagem atravessa devagar: tudo é *airlock* — espaço compartilhado entre duas áreas onde a anterior descarrega e a próxima carrega, com o jogador ocupado olhando outra coisa. O extremo histórico: em Morrowind no Xbox original, loading muito longo às vezes era o console reiniciando inteiro atrás da imagem pra limpar a memória (truque ensinado pela própria Microsoft, contado por Todd Howard) — não é técnica pra copiar, é a prova de quanto vale esconder a espera.

Regras práticas:

- **Pré-carregar durante a animação**: transição de tela, contagem de largada, animação de vitória, abertura de porta e fade são tempo de CPU/rede disfarçado — baixe e monte a próxima cena ali, não depois do clique. Em web: `preload`/import dinâmico do próximo minigame enquanto o lobby ainda está na tela; atlas da próxima fase durante a tela de resultado.
- **Duração mínima honesta**: se carregar rápido, não segure o jogador numa animação longa só por costume (o elevador do Mass Effect virou reclamação, e no PS5 a cena do metrô quase precisou ser desacelerada de propósito). Transição termina quando o load termina, com um mínimo curto pra não piscar.
- **Não travar a thread principal**: loading escondido que congela a animação entrega o truque. Parse/montagem pesada em pedaços (yield entre chunks), worker quando der, e barra/animação rodando de verdade.
- **Design a serviço do streaming**: corredor, curva e porta não são só estética — limitam o que precisa estar pronto e quando. Mapa web com área nova atrás de portal/porta carrega melhor que mundo todo aberto de uma vez.

Nos projetos: BuddyPoke troca de minigame com animação curta enquanto baixa/monta a próxima arena (nunca tela branca esperando Supabase/asset); Reino Minado monta a próxima fase/Infinito durante a transição de vitória; Room/mini-me pré-carrega objeto da prateleira no hover/aproximação, antes do clique.

Aprofundamento (reel do canalspawayz, 31/12/2026): taxonomia completa dos truques, pré-carga por predição, assíncrono fatiado, shader sem engasgo, skeleton, ancestral Crash PS1 e aplicação também no Quartinho e no Instech em [`loading-escondido.md`](loading-escondido.md) — esta seção fica como resumo.

### Disco e rede: comprimir, empacotar, duplicar — medindo

Três movimentos opostos, todos legítimos, e o erro é aplicar sem medir (vídeo, 07:00–10:13):

- **Comprimir trocando espaço por CPU**: Resident Evil 2 saiu em 2 CDs (~1,2 GB) e coube num cartucho de 64 MB do Nintendo 64 (Angel Studios, depois Rockstar San Diego): codec de vídeo próprio, FMV a metade dos frames interpolado na reprodução, áudio/textura espremidos — o último 1 MB cortado foi o que deixou o vídeo visivelmente comprimido. Web: imagem/vídeo/áudio no formato e tamanho certos (WebP/AVIF, vídeo curto em vez de GIF, sprite enxuto) e compressão de transferência (gzip/brotli) valem mais que qualquer micro-otimização de código quando o gargalo é download. Custo: CPU de descompressão no aparelho fraco — meça no celular alvo.
- **Empacotar por uso, duplicando o compartilhado**: HD mecânico perde tempo pulando de lugar (seek); por isso o Homem-Aranha (PS4) juntava tudo que cada quarteirão usa num bloco só, e item comum (caixa de correio, banca) era gravado centenas de vezes no disco — leitura sequencial rápida em troca de espaço. Helldivers 2 no PC chegou a ~154 GB com essa duplicação pra quem tinha HD; ao medir de verdade, remover as cópias derrubou pra ~23 GB e o loading em HD piorou só alguns segundos no pior caso — a estimativa de "10× mais lento" era dado de outro jogo, dobrado por garantia. Lição dupla: empacotar por tela/fase (bundle por rota/minigame, atlas por fase) evita mil requisições pequenas, mas duplicar por medo, sem medir no hardware real, incha download e cache à toa. Em web, o "seek" é latência de rede: poucos arquivos certos por tela, cache HTTP bem feito, e nada de baixar o jogo inteiro no primeiro load.
- **Orçamento com margem**: vários casos do vídeo são orçamento estourando no fim (polígono, memória, megabyte). Defina teto por tela (download inicial, memória, draw calls, entidades simuladas) e deixe folga — cortar no fim sempre sai mais caro e feio que projetar dentro do teto.

### Quadrático escondido — o parse que come o boot (caso t0st)

Nem todo loading lento é asset: às vezes é algoritmo (vídeo, 14:49–16:00). Em 2021, o jogador t0st estranhou o GTA Online levar ~6 minutos pra abrir (história: ~1 minuto), viu disco e GPU parados e um núcleo de CPU no máximo por ~4 minutos, e desmontou o jogo até achar: um JSON de ~10 MB com ~63.000 itens do catálogo da loja, parseado a cada abertura com dois erros quadráticos — medir o tamanho do texto inteiro de novo a cada pedaço lido (`strlen` repetido via `sscanf`) e, pra cada item novo, comparar com todos os já guardados pra checar duplicata (~2 bilhões de comparações, numa lista que já vinha sem duplicata). Corrigidos os dois (cache do tamanho + hash set / pular a checagem), o loading dele caiu pra 1min50. A Rockstar confirmou, corrigiu no update de 16 de março de 2021 e pagou US$ 10.000 pelo programa de recompensas, que normalmente é pra falha de segurança.

Por que isso importa em jogo web pequeno: quadrático é invisível com dado pequeno e explode com dado real. Os equivalentes em JavaScript:

- `array.includes`/`indexOf`/`find` dentro de loop sobre a mesma lista (deduplicar, checar "já tenho esse item/roupa/carta") — troque por `Set`/`Map` indexado uma vez: busca O(1) em vez de varredura.
- Recalcular dentro do loop o que não muda: `JSON.stringify`, ordenar, filtrar a lista inteira, medir texto, montar chave — calcule uma vez fora e guarde (cache de catálogo parseado/indexado no boot, não a cada abertura de loja/inventário).
- Parse caro no caminho crítico: catálogo grande (loja do BuddyPoke, cartas, itens) entra já indexado do build/servidor, ou parseia uma vez e cacheia; tela de loja não reparseia o mundo a cada clique.
- Sintoma pra reconhecer: CPU no máximo, rede e GPU parados, e o tempo cresce com o quadrado do conteúdo (dobrou item, quadruplicou a espera). Profile de boot (Performance do DevTools) mostra a função quente; não chute.

E a regra geral que o caso ensina: "o jogo é sofisticado, por isso demora" não é explicação. Meça onde o tempo vai — inclusive no carregamento, não só no frame.

### Gambiarra de reuso e arte que esconde o limite

Última família do vídeo (11:20–14:17): quando não dá pra construir o sistema certo, reutiliza o que já funciona e desenha em volta do limite. O metrô de Fallout 3 (Broken Steel) não é veículo — a engine não tinha veículo: é uma peça de armadura de braço vestida no jogador, que é arrastado pelo túnel (o mito do "trem-chapéu" era quase isso). O visual do Mario (bigode, boné) economiza pixel: sem boca pra desenhar, sem cabelo pra animar, num sprite 16×16. A pupila do Crash virou dois polígonos porque detalhe pintado em textura sumia de longe no PS1, e polígono desenhava nem que fosse 1 pixel. A conta rápida de raiz quadrada inversa do Quake III (número mágico, comentário perplexo no código) é o ancestral famoso: aproximação boa o bastante, muito mais barata que a conta exata — hoje, em JavaScript, `Math.sqrt`/hardware resolve, e aproximação manual só entra com medição provando ganho.

Tradução prática: antes de escrever sistema novo (veículo, física, pathfinding completo), pergunte se um sistema existente veste a fantasia do que você precisa; e trate direção de arte como otimização — silhueta legível, detalhe onde o olho confere, fundo simples onde ninguém olha. PS1/low-poly/pixel art bem dirigido não é só estética do Ginzu: é orçamento de polígono e textura virando estilo. Armadilha: gambiarra sem comentário vira mistério pro próximo (o comentário do Quake III que o diga) — documente o porquê no código.

## Aplicação nos projetos do Ginzu

- **Reino Minado** (canvas 2D, celular, meta 70–75 fps): viewport culling no Infinito (só tile visível + margem pré-desenhada pro pan rápido), cache de terreno e de sprite, dirty region no HUD, selo e número proporcionais ao tile sem repaint por frame, teto de partículas, DPR limitado, lógica fixa com interpolação, contador de FPS nas opções pra medir no aparelho. Occlusion culling não se aplica (vista de cima); LOD vira detalhe de sprite conforme o zoom. Do vídeo: bolha de simulação (unidade fora da região ativa vira conta agregada, individual só perto, com carência pra não sumir na borda), próxima fase montada durante a transição, e nada de varredura quadrática em lista de unidade/tile por frame — grade já é o índice, use ela.
- **BuddyPoke** (3D web, avatar e minigame): frustum culling automático do Three.js, instancing pra cenário repetido, atlas/compressão de textura de roupa e acessório, LOD ou simplificação de avatar longe da câmera, teto de luz e sombra, DPR cap no celular. Do vídeo: loading escondido na troca de minigame (pré-carregar arena/asset durante lobby e animação, bundle por minigame em vez de baixar tudo no boot), catálogo da loja parseado e indexado uma vez com `Map`/`Set` (nunca `includes` em loop a cada abertura — é o erro do t0st em miniatura), avatar distante sem animação/física completa e atualização de rede só de quem está perto/relevante.
- **mini-me / Room** (Three.js, cena fechada): frustum culling, geometria estática mesclada por material, textura comprimida, e o quarto como candidato natural a occlusion manual por setor se a cena crescer; LOD simples nos objetos da prateleira vistos de longe. Do vídeo: fundo/fora da janela como proxy único com textura assada (HLOD de região), reflexo/sombra em resolução baixa, pré-carga do destino no hover/aproximação antes do clique, e arte low-poly/PS1 como orçamento — detalhe só onde o olho confere.

## Fontes

- Reel do @canalspawayz, "Otimizações dos Jogos Parte 1" (frustum culling, occlusion culling, LOD) — ponto de partida deste documento.
- PéVirado (@peviradojogos), "Otimização nos Games Parte 2" (object pooling de balas, instancing, iluminação assada), indicado pelo Ginzu em 2026-12-30; conteúdo conferido na publicação pública espelhada no Threads: https://www.threads.com/@peviradojogos/post/DhjBMWtEd7- — o aprofundamento de pooling (GC geracional, prewarm, reset, swap-remove, política de estouro) e de baked lighting é desenvolvimento nosso a partir dos três truques, não transcrição do vídeo.
- Object pooling em jogo JavaScript e custo de GC no frame: https://news.tapiwa.me/object-pooling-js-games/ e https://meandmygames.app/blog/object-pooling/ (pool do que nasce em rajada, swap-remove, os três bugs do primeiro pool).
- Artur Mendes (@4rturmendes), "A Arte de OTIMIZAR Jogos", 2026-12-19, 16min25s — https://www.youtube.com/watch?v=bcA__XXBs_I — indicado pelo Ginzu em 2026-12-29. Timestamps usados: troca de personagem como loading (00:00), LOD/Crash (00:18–00:59), frustum/Horizon/Barrett (01:07–02:19), despawn e física por distância no GTA (02:19–03:02), LOD de região, dither, farol e reflexo no GTA V (03:02–04:46), impostor do Fortnite e multidão do AC Unity (04:46–05:30), streaming e orçamento do Crash (05:30–07:00), compressão RE2 no N64 (07:00–08:13), streaming GTA e duplicação em disco Homem-Aranha/Helldivers 2 (08:13–10:13), loading escondido Mass Effect/Homem-Aranha/Morrowind (10:13–11:20), gambiarras Fallout/Mario/Crash/Quake III (11:20–14:17), caso t0st/GTA Online (14:49–16:00). Casos conferidos nas fontes abaixo; afirmações do vídeo sobre GTA VI não foram incorporadas por não terem confirmação independente localizada.
- Adrian Courrèges, GTA V Graphics Study (LOD de Vinewood Hills, troca de personagem, reflexo 240×120): https://www.adriancourreges.com/blog/2015/11/02/gta-v-graphics-study-part-2/
- Sean Barrett, por que frustum culling não é descarregar o mundo (Horizon Zero Dawn): https://gist.github.com/nothings/913056601b56e5719cc987684a16544e
- Obbe Vermeij sobre spawn/despawn e física por distância no GTA III/Vice City/San Andreas (resumo): https://80.lv/articles/former-gta-3-developer-created-deathmatch-mode-for-the-game
- Caso t0st: catálogo JSON de ~63.000 itens, dois quadráticos, correção e recompensa da Rockstar em março de 2021 (resumo técnico): https://justcompiled.dev/videos/gta-online-loading-bug/
- Helldivers 2: remoção da duplicação de assets, ~154 GB → ~23 GB no PC (resumo do tech blog da Arrowhead): https://u.gg/hd2/news/helldivers-2-installation-size-decrease
- Morrowind no Xbox: reboot escondido atrás do loading (Todd Howard): https://www.gamespot.com/articles/bethesdas-todd-howard-shares-wild-trick-that-let-morrowind-run-on-xbox/1100-6482559/
- Unity Manual — Occlusion Culling: https://docs.unity.cn/560/Documentation/Manual/OcclusionCulling.html
- Godot Docs — Occlusion culling: https://docs.godotengine.org/en/4.3/tutorials/3d/occlusion_culling.html
- Godot Docs — Visibility ranges (HLOD): https://docs.godotengine.org/en/4.0/tutorials/3d/visibility_ranges.html
- Godot Docs — Optimizing 3D performance: https://github.com/godotengine/godot-docs/blob/4.1/tutorials/performance/optimizing_3d_performance.rst
- Three.js — InstancedMesh: https://threejs.org/docs/#api/en/objects/InstancedMesh
