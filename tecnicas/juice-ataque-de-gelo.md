# Juice em ataque de gelo — game feel em camadas sem esconder o jogo

> Origem: reel enviado pelo Ginzu em 30/12/2026, da conta **vasilev.yegor** (Egor), com a legenda **“8 steps to a juicy ice attack”**. Este arquivo **não inventa nem reproduz os 8 passos do vídeo**, porque só a legenda foi confirmada. Ele registra o tema que o reel dispara — ataque elemental com *juice* — e documenta a técnica geral em fontes públicas, marcando o que é aprofundamento nosso.

## A ideia em uma frase

Ataque suculento não é “mais partícula”. É uma frase curta com começo, meio e fim: **prepara, viaja, bate, congela, quebra e derrete** — cada fase com imagem, som e tempo próprios, e todas apontando para a mesma informação de gameplay.

*Juice* é feedback redundante e desproporcional ao evento: o dano pode ser só `10`, mas o jogador sente peso porque flash, partícula, som, pausa curta, tremida e resíduo contam a mesma história ao mesmo tempo. A demonstração clássica é a palestra de Jan Willem Nijman (Vlambeer), “The Art of Screenshake”, em que o mesmo shooter ganha vida empilhando microfeedbacks; a conversa irmã é “Juice it or lose it”, de Martin Jonasson e Petri Purho, e o livro *Game Feel*, de Steve Swink. Nenhuma camada sozinha faz milagre: o efeito vem da pilha — e some quando a pilha vira ruído.

Gelo tem uma vantagem sobre fogo e raio: ele tem **estado**. Fogo explode e acaba; gelo **fica** — congela, segura, racha e derrete. É esse resíduo legível que transforma VFX em mecânica que o jogador entende sem tutorial.

## As camadas de um ataque de gelo

Pense em oito tempos — não são os passos do reel, é a anatomia geral que qualquer ataque elemental usa, com o tempero do gelo em cada um.

### 1. Antecipação (wind-up / charge)

Antes de sair, o ataque avisa. Partículas de geada **convergem** para a mão, cajado ou torre (movimento para dentro lê como “carregando”); um anel ou runa fecha; o som sobe de altura; o personagem recua ou abaixa (squash). Duração típica: 150–500 ms, proporcional ao poder.

Função dupla: dá prazer de “juntar energia” e, quando o ataque é do inimigo, é o *tell* que permite reagir. Antecipação sem leitura é só atraso; se o jogador não consegue dizer “vem gelo aí”, a camada falhou.

### 2. Disparo e projétil com rastro

O projétil de gelo lê melhor como **cristal/lança** do que como bolinha azul: silhueta pontuda na direção do voo, núcleo branco-quase, borda ciano, e um rastro (*trail*) de névoa fria e faíscas que **fica para trás e dissipa**. Rastro bom é curto, afina e some em 200–400 ms; rastro longo e opaco vira fumaça que esconde o próximo projétil.

Truques baratos: esticar o sprite na direção do movimento (*stretch* por velocidade), girar devagar o cristal, e emitir 2–4 partículas de geada por frame em vez de uma nuvem contínua.

### 3. Impacto

O frame do acerto concentra o orçamento: flash branco-ciano de 1–3 frames no alvo, anel de geada expandindo no chão, estilhaços voando **para fora e para baixo** (gravidade vende material quebradiço), e o som de quebra. É aqui que entram, em dose pequena, **hitstop** (congelar o tempo 30–80 ms num acerto normal, mais num crítico) e **screen shake** curto e direcional.

Hitstop é o tempero mais forte e o mais fácil de errar: curto, lê como peso; longo, lê como travamento. Shake segue a mesma regra — amplitude proporcional à importância, decaimento rápido, e opção de reduzir/desligar nas configurações, porque tremida enjoa e pode dar enjoo de verdade.

### 4. Cristalização / congelamento no alvo

A assinatura do gelo: o alvo **muda de estado na tela**. Em ordem crescente de custo:

- **Tint + overlay:** o sprite ganha tom azulado e uma textura de geada por cima (alpha subindo em 100–200 ms). Barato, funciona em qualquer sprite.
- **Cristais crescendo:** 3–8 espinhos de gelo brotam da base/pés para cima com easing rápido (cresce em ~120 ms, assenta com leve overshoot). Lê “preso” sem precisar de texto.
- **Casca completa:** o alvo vira estátua dentro de um bloco translúcido, animação desacelerando até parar. É o congelamento total — reserve para quando a mecânica é mesmo parar o alvo.

O crescimento importa: gelo que **cresce** lê como processo; gelo que aparece pronto lê como troca de sprite. Crescer de baixo para cima e de fora para dentro vende “tomando conta”.

### 5. Som em camadas

Som é metade do juice e a camada mais barata. Um ataque de gelo convincente empilha:

- **charge:** sopro/vento subindo, cristais tilintando agudo;
- **voo:** assobio fino ou silêncio com vento — projétil rápido pode ser quase mudo;
- **impacto:** quebra de vidro/gelo (transiente agudo) + baque grave curto por baixo (peso);
- **congelado:** estalos e rangidos espaçados enquanto dura;
- **quebra/derrete:** estilhaço maior ou gotejo, conforme o fim.

Randomizar o pitch em ±5–15% a cada disparo evita o efeito metralhadora do mesmo sample. E volume por importância: o ataque do jogador pode ser alto; o de dez torres ao mesmo tempo, não — limite vozes simultâneas do mesmo som.

### 6. Luz e flash

Um clarão ciano curto no impacto (sprite aditivo que expande e some em ~100 ms) vende energia sem precisar de luz dinâmica de verdade. Em WebGL, um *point light* temporário ou um glow aditivo resolve; em canvas 2D, `globalCompositeOperation = 'lighter'` com gradiente radial pré-renderizado. Flash de tela inteira só para ultimate — e mesmo assim, curto e com teto de opacidade, por leitura e por fotossensibilidade.

### 7. Resíduo que derrete (permanência)

Depois do impacto, algo fica: poça de geada no chão, cristais que encolhem, névoa fria rasteira, alvo azulado enquanto o slow dura. Resíduo é informação: mostra **onde** o gelo está ativo e **por quanto tempo**. O derretimento deve ser gradual e previsível — encolher, pingar, perder o brilho — para o jogador ler o fim do efeito antes de ele acabar. Sumir de repente quebra a confiança no estado do jogo.

### 8. Quebra (shatter), quando houver

Se o alvo congelado pode quebrar, a quebra é o pagamento: casca rachando (linhas brancas se espalhando), pausa de um frame, e estilhaços com gravidade e rotação caindo e quicando uma vez. Dano extra ao quebrar alvo congelado é mecânica clássica justamente porque o VFX já ensinou a regra: congelou → está frágil → bate que quebra.

## Timing e easing

Juice é coreografia de tempos curtos. Referências práticas, para ajustar no olho:

| Momento | Duração típica | Easing |
|---|---|---|
| Antecipação | 150–500 ms | acelera para dentro (ease-in) |
| Voo do projétil | conforme distância | rápido, leve stretch |
| Flash de impacto | 30–90 ms (1–3 frames a 60 fps) | some rápido (ease-out) |
| Hitstop | 30–80 ms normal; 100–150 ms pesado | congela e solta |
| Crescimento dos cristais | 100–200 ms | ease-out com overshoot leve |
| Rastro e névoa | 200–500 ms | dissipa, não corta |
| Resíduo/derrete | duração do efeito (1–4 s) | linear e legível |

Regra geral: **entra rápido, sai devagar**. O que aparece com easing suave demais parece mole; o que some de repente parece bug. E tudo que se move deve ter easing — movimento linear constante é a assinatura visual de protótipo.

## Leitura visual sem poluir

O teste de ouro: com o som desligado e a tela congelada em qualquer frame, dá para dizer **quem atacou, quem apanhou, qual elemento e quanto falta para acabar**? Se não dá, o juice está escondendo o jogo.

- **Cor com dono:** gelo é branco/ciano/azul-claro. Se fogo, gelo e veneno usam o mesmo brilho, o elemento vira enfeite. Paleta limitada por elemento, e diferente da cor do HUD e dos números de dano.
- **Hierarquia por importância:** ataque comum, pouco juice; habilidade e ultimate, muito. Se tudo treme, nada treme — o cérebro normaliza e sobra só o enjoo.
- **Não cobrir informação:** partícula e névoa não podem tapar número, barra de vida, tile de ameaça ou o próximo inimigo. No Reino Minado, número é a mecânica central: gelo bonito que esconde número é defeito, não estilo.
- **Silhueta primeiro:** cristal pontudo e espinho para cima leem em tamanho pequeno; névoa difusa, não. Em tela de celular, detalhe fino some — forma grande e contraste ficam.

## Custo e pooling (a parte que o FPS sente)

Partícula é overdraw: pixel transparente desenhado sobre pixel, e no celular isso cobra caro (ver [`otimizacao.md`](otimizacao.md), seção de partículas). Um ataque de gelo típico quer dezenas de partículas por disparo; dez torres atirando viram centenas — sem teto, o juice derruba o FPS que ele devia enfeitar.

Receita, na linha do pooling de projéteis já documentado:

- **Pool por tipo:** estilhaço, faísca de geada, névoa e cristal são pools separados, pré-alocados pelo pico simultâneo esperado, com reset completo ao reutilizar. Nada de criar objeto no frame do impacto — é exatamente aí que o GC engasga.
- **Teto com reciclagem:** estourou o pool de partícula decorativa, recicla a mais velha. Partícula nunca pode derrubar frame; ela é a primeira a ser sacrificada.
- **Vida curta e tamanho contido:** névoa grande e transparente é o overdraw mais caro. Prefira sprite pequeno, vida de 200–500 ms e alpha baixo a nuvem gigante.
- **Um draw só:** partículas do mesmo atlas/material em batch ou instancing; em canvas, sprite pré-renderizado (gradiente, cristal, faísca) desenhado com `drawImage`, sem criar gradiente nem `shadowBlur` por frame — `shadowBlur` em canvas é armadilha clássica de performance.
- **Qualidade escalável:** teto de partículas e shake reduzíveis nas opções e por aparelho. Juice desligável não é derrota; é respeito por quem joga em celular fraco ou enjoa com tremida.

## Como fazer nos jogos do Ginzu

### Reino Minado (torre/magia de gelo, canvas)

- Projétil: cristal desenhado como polígono pontudo ou sprite do atlas, com rastro de 6–10 faíscas do pool, esticado na direção do voo.
- Impacto no tile/inimigo: flash ciano de 2 frames, anel de geada no chão do tile, 8–14 estilhaços com gravidade. Sem hitstop global — num jogo de leitura e grade, congelar o mundo inteiro atrapalha; no máximo, pausa só do inimigo atingido.
- Slow/congelamento: tint azulado + cristais pequenos nos pés do inimigo enquanto dura, encolhendo no fim para avisar que vai soltar. O número do tile continua visível por cima de tudo.
- Shake: zero ou quase zero. A grade é a informação; tremer a grade é tremer a leitura. Se houver, só num evento raro (dragão congelado quebrando) e com amplitude de 1–2 px.

### Halloween Brasileiro (carta de gelo, deckbuilder)

- Carta jogada: antecipação curta (carta levanta, geada converge), projétil ou onda até o alvo, cristalização no inimigo com espinhos crescendo, ícone de status combinando com o resíduo visual.
- Hitstop curto (40–60 ms) no impacto cabe aqui, porque o ritmo é por turno e o peso vende a carta forte. Shake leve e direcional, idem.
- Quebra: se a regra for “congelado recebe dano dobrado/quebra”, a rachadura na casca antes do golpe ensina a combo sem texto.

### BuddyPoke e Quartinho

Juice de gelo só se entrar minigame ou item temático; a lição que transfere é a anatomia (antecipar → agir → impactar → resíduo), que vale para qualquer ação: pular, pegar item, comprar na TV. Ação sem antecipação e sem resíduo parece teleporte.

## Armadilhas

- **Juice demais esconde informação:** névoa, flash e partícula por cima de número, vida e ameaça. O jogador perde sem entender por quê — e culpa o jogo, com razão.
- **Shake enjoativo:** tremida longa, frequente ou igual para tudo. Amplitude por importância, decaimento rápido, opção de reduzir. Quem enjoa não volta.
- **Hitstop que parece lag:** acima de ~150 ms num acerto comum, o cérebro lê travamento, não peso. Congele só os envolvidos quando o mundo é de leitura.
- **Flash que cega:** tela branca/ciano repetida cansa a vista e é risco para fotossensibilidade. Flash é local, curto e com teto.
- **Som metralhadora:** mesmo sample, mesmo pitch, dez vezes por segundo. Randomize pitch, limite vozes, abaixe o que é dos outros.
- **Resíduo mentiroso:** geada no chão depois que o efeito acabou, ou alvo azul sem slow. Resíduo é promessa de estado; se mentir uma vez, o jogador para de confiar em todos.
- **Congelar sem regra:** casca completa em alvo que continua andando, ou slow sem leitura de duração. O visual tem que dizer a mecânica exata: parado, lento ou só dano.
- **Pool sem reset:** partícula reutilizada com alpha, escala ou velocidade da vida anterior — o estado fantasma do pooling, já documentado em [`otimizacao.md`](otimizacao.md). Reset completo num lugar só.

## Checklist rápido de um ataque

1. Dá para ver que vai sair gelo antes de sair? (antecipação/tell)
2. O projétil lê como gelo em movimento, com rastro que não esconde o resto?
3. O impacto tem flash, estilhaço e som de quebra no mesmo frame?
4. O alvo mostra o estado (lento/congelado) e o tempo restante sem precisar de texto?
5. O resíduo derrete de forma legível e some junto com o efeito?
6. Com dez ataques simultâneos, o FPS aguenta e a tela continua legível?
7. Shake, flash e partícula têm teto e opção de reduzir?

## Fontes

- Reel de origem (só legenda confirmada): vasilev.yegor, “8 steps to a juicy ice attack”, enviado pelo Ginzu em 30/12/2026. Os passos do vídeo não são reproduzidos aqui.
- Jan Willem Nijman (Vlambeer), “The Art of Screenshake”, INDIGO Classes 2013 — pilha de microfeedbacks, shake, hitstop (“sleep”), partícula, permanência. Resumo público dos princípios: <https://github.com/ivala2081/vibe-game/blob/HEAD/taste/vlambeer-juice.md>
- Martin Jonasson e Petri Purho, “Juice it or lose it” (2012) — o mesmo Breakout com e sem camadas de feedback; e Steve Swink, *Game Feel* (2008) — a base teórica. Síntese pública: <https://github.com/jasonkneen/openbyteship/blob/HEAD/.grok/skills/building-games/references/game-feel-juice.md>
- Shake por “trauma” com decaimento e quadrado da intensidade: Squirrel Eiserloh, “Juicing Your Cameras With Math” (GDC 2016), citado na síntese acima.
- Anatomia de efeito de gelo em camadas (névoa fria, cristal que forma, flash de congelamento, estilhaço com gravidade, poeira de diamante): exemplos públicos de VFX de gelo em <https://particlefx.studio/effects/absolute-zero> e <https://particlefx.studio/effects/pixel-art-ice-hit> — usados como referência de camadas, não como asset.
- Custo de partícula, pooling e overdraw: [`otimizacao.md`](otimizacao.md) neste repertório.
