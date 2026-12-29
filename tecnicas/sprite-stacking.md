# Sprite stacking: o falso 3D feito de fatias 2D

Origem: o Ginzu lembrou da técnica em 2026-12-29, nas palavras dele: "tem uma técnica que eles pegam um desenho 2D em pixel e transforma em 3D em pixel mas tipo n é 3D de vdd". É isso mesmo: **sprite stacking** (empilhamento de sprites), falso 3D ou 2.5D. Não há malha, câmera 3D nem WebGL: só imagens 2D planas empilhadas que o olho lê como volume. É a técnica do aspecto "3D meio de diagonal" que o Reino Minado quer nos prédios, no castelo e nas árvores sobre a grade reta.

## O que é

Pense numa impressora 3D: ela não faz o objeto de uma vez, constrói camada por camada, do chão ao topo. Sprite stacking faz o mesmo com imagem:

1. **Fatie o objeto na horizontal.** Cada fatia é o que se veria olhando de cima, direto pra baixo, naquela altura: primeiro a base (rodas e chassi, fundação do prédio, tronco), depois o corpo, depois o telhado/copa. Todas as fatias ficam lado a lado numa imagem só, do chão pro topo — a *slice sheet* (folha de fatias) ou *slice strip*.
2. **Empilhe desenhando de baixo pra cima**, cada fatia **1 pixel mais alta** que a anterior (em pixel de arte, antes da escala). A borda de cada fatia vira a "parede" do objeto; o topo da última fatia vira o teto. O olho monta o volume sozinho.
3. **Gire sem redesenhar.** Pra virar o objeto, gire todas as fatias pelo mesmo ângulo em torno do mesmo pivô e empilhe de novo. Uma folha pequena dá os 360° em pixel crocante — é assim que carro de pixel art derrapa girando sem ninguém desenhar 36 ângulos.

Dois números definem a câmera:

- **Spacing (espaçamento entre fatias)**: quantos pixels cada fatia sobe. É o ângulo de visão disfarçado: spacing maior = objeto mais alto, câmera mais baixa, perto do horizonte; spacing menor = câmera mais de cima. 1px por fatia é o ponto de partida clássico.
- **Squash (achatamento vertical)**: cada fatia é desenhada achatada na vertical, tipicamente **0,62–0,75** da altura original (0,68 é um padrão comum), pra simular o pitch 3/4 — a câmera inclinada tipo Stardew, que vê o topo e a frente ao mesmo tempo. Sem squash, a pilha parece vista de cima demais; squash demais, o objeto "deita".

Formalmente, se a elevação da câmera é um ângulo, o squash é o seno dele e o spacing o cosseno — mas na prática ajusta-se no olho: squash ~0,68 e spacing 1px, e mexe até a altura ler certa no tamanho real do tile.

**Sombreamento por altura**: fatia mais baixa um pouco mais escura, fatia mais alta um pouco mais clara (ou luz cel em faixas). É o que separa a "parede" do "teto" e dá o volume; sem isso a pilha vira borrão de uma cor só. Dá pra assar o sombreamento nas fatias ao gerar a folha, ou aplicar no desenho com um filtro de brilho por fatia — assado é mais barato.

**Sombra no chão**: uma elipse escura e translúcida desenhada antes da pilha, na base. Sem ela o objeto flutua; com ela, ele "pousa" no tile. Em jogo de grade, a sombra também marca em qual tile o objeto está de verdade, mesmo com o desenho vazando pra cima.

**Nearest-neighbor sempre**: `imageSmoothingEnabled = false` e escala inteira (2x, 3x, 4x) no blit final. Pixel art empilhada com suavização vira mingau; a graça da técnica é pixel crocante em qualquer ângulo.

## De onde vêm as fatias

- **MagicaVoxel (`.vox`)**: editor de voxels grátis — monta o objeto cubinho por cubinho, igual Minecraft. Cada andar de cubos visto de cima **é** uma fatia; o modelo voxel já nasce sprite stack, só precisa exportar as fatias (no MagicaVoxel, o export de slice pelo console, `o slice`, salva os andares num PNG). Goxel é a alternativa open source.
- **Aseprite em camadas**: desenha cada fatia como uma camada do arquivo `.aseprite`, de baixo pra cima, e exporta as camadas como strip. Bom pra quem já desenha pixel art e quer controle total de cada andar.
- **Esculpir de 4 vistas ortográficas (visual hull)**: desenha o objeto em 4 vistas — topo, lado, frente e costas, mesma escala — e um algoritmo cruza as silhuetas pra esculpir o volume e fatiar. É o caminho da skill do ply2d (abaixo): o agente desenha as 4 vistas, esculpe, fatia e renderiza o turntable pra conferir.
- **Slice sheet pronta**: PNG strip com as fatias lado a lado, chão à esquerda, teto à direita. É o formato que o jogo consome no fim, venha de onde vier.
- **Modelo 3D fatiado (`.glb`/`.obj`)**: importa a malha, voxeliza/amostra em fatias e gera a strip. Útil pra reaproveitar modelo low-poly existente virando pixel art.

## O loop de desenho em canvas

O renderizador inteiro cabe em poucas linhas. Slice sheet com fatias de `w × h`, chão à esquerda:

```js
function drawStack(ctx, sheet, slices, w, h, x, y, angle, opts = {}) {
  const spacing = opts.spacing ?? 1;    // px de arte que cada fatia sobe
  const squash  = opts.squash  ?? 0.68; // achatamento vertical (pitch 3/4)

  // sombra no chão primeiro: elipse na base, antes da pilha
  ctx.save();
  ctx.fillStyle = 'rgba(0,0,0,0.25)';
  ctx.beginPath();
  ctx.ellipse(x, y, w * 0.42, h * squash * 0.22, 0, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();

  for (let i = 0; i < slices; i++) {           // de baixo pra cima
    ctx.save();
    ctx.translate(x, y - i * spacing);         // cada fatia um pouco mais alta
    ctx.scale(1, squash);                      // achata pro pitch 3/4
    ctx.rotate(angle);                         // todas as fatias, mesmo ângulo
    ctx.drawImage(sheet, i * w, 0, w, h, -w / 2, -h / 2, w, h);
    ctx.restore();
  }
}
```

Detalhes que importam:

- **Ordem de desenho entre objetos é Y-sort**: quem está mais atrás (menor Y da base) desenha primeiro; quem está na frente cobre a base de quem está atrás. Dentro da pilha, sempre de baixo pra cima. Terreno primeiro, depois objetos ordenados pela base — tile ou decoração nunca desenhado por cima de prédio.
- **Desenhe em pixel de arte e amplie no fim**: monte a pilha num canvas pequeno (1x) e copie pra tela em escala inteira com `imageSmoothingEnabled = false`. Rotação em 1x mantém o pixel crocante; girar já ampliado borra.
- **Câmera fixa = pré-renderiza em cache.** Se o objeto não gira nem muda de ângulo (prédio, castelo e árvore de um jogo de grade com câmera fixa), empilhe **uma vez** num canvas fora da tela e depois desenhe esse canvas pronto a cada frame — um `drawImage` só, igual a um sprite comum. É o cache de tile/camada de [`otimizacao.md`](otimizacao.md) aplicado aqui, e é o que protege o FPS: o custo da pilha vira custo de build, não de frame. Só re-empilha quando algo muda (prédio sobe de nível, árvore balança, dano pisca).
- **Rotação de verdade só quando o objeto gira** (carro, barco, herói virando). Aí o custo é por fatia, por frame — ver limites abaixo.

## Onde brilha e onde quebra

**Brilha:**

- Objeto volumoso em jogo 2D visto de cima/3/4: carro, barco, casa, castelo, árvore, pedra, prop. Volume de verdade com desenho 2D.
- Rotação 360° sem redesenhar ângulo nenhum e sem engine 3D: uma folha pequena, qualquer direção.
- Pixel art crocante em movimento, sem o borrão de girar sprite comum e sem o custo de WebGL.
- Câmera fixa com cache: volume "de graça" depois do pré-render.

**Quebra / cobra preço:**

- **Custo por fatia**: objeto de 30 fatias são 30 `drawImage` por frame se girar. Cem objetos girando = 3.000 desenhos. Sem cache ou sem limite de fatias, o FPS cai — é overdraw puro, o mesmo inimigo de [`otimizacao.md`](otimizacao.md).
- **Objeto fino sofre**: antena, poste, espada, cerca fina — fatia horizontal quase não tem o que mostrar, e a pilha vira linha tremida. Objeto fino pede sprite 3/4 desenhado à mão, não stacking.
- **Ângulo rasante abre a pilha**: câmera perto do horizonte (spacing grande) separa as fatias como persiana, com vão entre elas. A técnica mora no pitch 3/4; não é câmera livre.
- **Sem inclinar pra frente/trás**: toda fatia é imagem horizontal; o objeto gira no eixo vertical, mas não tomba, não rola, não faz pitch próprio. Carro em rampa ou personagem caindo não sai da pilha.
- **Detalhe de parede é limitado**: janela, porta e placa na parede frontal aparecem só como borda de fatia — lê bem em escala pequena, mas fachada detalhada continua sendo desenho 3/4 à mão ou fatia pintada com muito cuidado.
- **Animação é outra história**: andar, balançar e atacar pedem pilha por frame de animação ou sub-pilhas móveis (torre que gira sobre a base). Dá, mas o custo de arte multiplica.

## Projetos e leitura verificados (2026-12-29)

- **[danielwh2/ply2d](https://github.com/danielwh2/ply2d)** — engine 2.5D de sprite stacking em TypeScript, **MIT**, **zero WebGL** e zero dependência de runtime: renderiza pilha sombreada e com contorno em canvas 2D comum. Importa `.vox` (MagicaVoxel), `.aseprite` em camadas, `.glb`, `.obj` e PNG slice strip; CLI converte qualquer um deles pra strip + manifesto; adaptadores pra React, Godot 4, Phaser 3 e Unity. Traz junto a **skill de agente `sprite-stacking`** (`skills/sprite-stacking/` no repo, instalável via `npx skills add danielwh2/ply2d`): transforma 4 vistas ortográficas (topo, lado, frente, costas) em volume esculpido e strip fatiada, com render de conferência. É a referência pronta pra gerar fatia sem desenhar andar por andar.
- **[Sprite stacking explicado — rpgstudio.ai](https://rpgstudio.ai/pt/tutorials/sprite-stacking-explained/)** — explicação em português, passo a passo: o problema de um desenho por ângulo, o truque da impressora 3D, fatia/empilha/gira, spacing como "o número da câmera", loop de desenho em canvas e voxels como origem das fatias (MagicaVoxel/Goxel). Leitura rápida pra entender a técnica antes de aplicar.

## Aplicação no Reino Minado

O Reino Minado é o caso perfeito do cache: câmera fixa, grade reta e legível, e o que falta é volume 3/4 — castelo, prédios e árvores com aspecto "3D meio de diagonal" sem entortar a grade.

- **Castelo e prédios como pilha pré-renderizada**: fatias da fundação ao telhado (parede de pedra, janela, telhado vermelho, torre), squash ~0,68, sombreamento por altura assado, sombra elíptica na base. Empilha uma vez em canvas fora da tela, desenha pronto a cada frame — volume sem custo de frame, protegendo a meta de 70–75 fps.
- **Árvores e props idem**: tronco nas fatias de baixo, copa em camadas por cima; variação de altura/escala entre árvores quebra o padrão repetido sem redesenhar.
- **Y-sort pela base** entre castelo, prédios, árvores e personagens: quem está na frente cobre a base de quem está atrás, e nenhum tile/decoracão desenha por cima de prédio.
- **O que não empilhar**: personagem pequeno e objeto fino (cerca, bandeira, picareta) continuam sprite 3/4 desenhado à mão; número e badge continuam por cima de tudo, legíveis.
- **Gerando as fatias**: desenhar as 4 vistas e esculpir com a skill do ply2d, ou modelar no MagicaVoxel e exportar slice — conferir a folha grande e no tamanho real do tile antes de aplicar, e renderizar lado a lado com o mockup aprovado.
- **Custo**: com cache, o frame paga um `drawImage` por objeto, igual hoje. Sem cache, cada prédio de 24–40 fatias multiplicaria o desenho — exatamente o que [`otimizacao.md`](otimizacao.md) manda medir antes de otimizar.

Regra de bolso: **gira ou é cenário?** Se gira, pilha ao vivo com fatia contada. Se é cenário de câmera fixa, pilha pré-renderizada em cache. Se é fino ou tem fachada detalhada, sprite 3/4 à mão.
