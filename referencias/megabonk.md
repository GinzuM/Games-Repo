# Megabonk — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-26. Análise a partir de fontes públicas (página da Steam, reviews e guias da comunidade); nada aqui é cópia de arte, texto ou assets do jogo.

## O jogo em uma frase

Megabonk (vedinad, 2025, Unity) é o Vampire Survivors em 3D: armas atacam sozinhas, você só se move, desvia da horda, coleta XP e escolhe upgrades aleatórios em mapa procedural com verticalidade — e a graça é que o movimento vira a mecânica principal.

## Pilar de design

- **Mover é jogar**: sem botão de ataque, toda a habilidade está em posicionamento, slide, pulo e uso do terreno (rampas, quedas, gargalos). O 3D se justifica porque o mapa é brinquedo, não cenário.
- **Exploração recompensada**: baús, santuários que dão buff por ficar parado um tempo, vendedores, segredos e o portão do boss escondido no mapa — você tem ~10 minutos pra achar o portão antes da onda final. Não é só sobreviver no lugar, é caçar o objetivo.
- **Absurdo como identidade**: low-poly PS1, humor meme, personagem esqueleto skatista jogando osso. Direção de arte barata e memorável vence gráfico caro.
- **Build caótica**: upgrades aleatórios com raridade (comum a lendário), sorte influencia a raridade; a run pode virar monstro ou desastre, e isso é parte da diversão.

## Mecânicas centrais

1. **Auto-ataque + horda**: armas disparam sozinhas em padrões próprios (espada limpa multidão, osso quica, aura é zona, cajado mira); inimigos nascem de todos os lados em escala crescente.
2. **XP e escolha de 3**: gemas de XP sobem o nível; cada nível oferece upgrades aleatórios de raridade variável — arma nova, tomo (stat: crítico, velocidade de ataque, sorte) ou item.
3. **Slots limitados**: 4 armas, 4 tomos e itens sem limite; slots extras são desbloqueio de meta-progressão, não de run.
4. **Personagens como builds iniciais**: 20 personagens desbloqueáveis, cada um com passiva e arma inicial que muda o estilo (velocidade que cresce e cai ao tomar dano, refletir dano, escudo orbital).
5. **Quests como bússola**: 240 quests internas dão objetivo pra cada run e destravam funções da loja (reroll, skip, banish, slots) e prata, a moeda de meta-progressão.
6. **Prata (meta-moeda)**: ganha em quests, potes prateados no mapa e tomo específico; compra personagens, itens e funções permanentes. Personagem exige cumprir a condição E pagar.
7. **Boss com relógio**: achar o portão, invocar o boss e matar antes da pressão final; mapas (Floresta, Deserto) com versões de tier maior após vencer.
8. **Segredos e interações bobas**: micro-ondas que clona item, tumbas profanáveis, boombox escondido em 3 lugares. Conteúdo de descoberta barata que vira história pra contar.

## Essência técnica

- **Engine**: Unity, dev solo (vedinad), desenvolvimento desde agosto de 2024, lançado em setembro de 2025.
- **Arte**: low-poly lo-fi estilo PS1 — permite centenas de inimigos na tela sem quebrar performance nem leitura.
- **Performance**: inimigos simples, poucos materiais, mapa procedural montado de peças; o orçamento vai pra quantidade de entidade e juice, não pra detalhe.
- **UI**: HUD mínimo (vida, XP, tempo), escolha de upgrade pausa e vira cerimônia; raridade por cor ensina sem texto.

## O que aproveitar nos jogos do Ginzu

- Auto-ataque com movimento como habilidade: perfeito pra web/celular, um dedo só, fricção zero.
- Objetivo escondido no mapa com relógio (portão do boss) em vez de só sobreviver: dá direção à run.
- Upgrade aleatório com raridade e sorte como stat: build diferente a cada run sem conteúdo novo.
- Quest interna como sistema de desbloqueio: função da loja (reroll/banish/slot) como recompensa de meta, não só número maior.
- Personagem = passiva + arma inicial: variedade barata de rejogabilidade.
- Low-poly/pixel com silhueta forte pra encher a tela de entidade sem lagar.
- Segredo bobo e barato (item clonável, túmulo profanável) que vira meme e marketing grátis.

## Cuidados (o que as reviews criticam)

- RNG pode arruinar a build; raridade sem pity frustra.
- Poucos mapas (2, com recolors de tier) — variedade de cenário é o ponto fraco.
- 3D complica a acessibilidade que fez o gênero: câmera e terreno precisam ser muito bem resolvidos.
- Humor meme envelhece rápido e não traduz pra todo público.

## Design visual e estética: como os modelos são feitos

### Quem fez e com quê

- **Dev solo sob o pseudônimo vedinad, em Unity**, desenvolvimento desde agosto de 2024 e lançamento em setembro de 2025. Em dezembro de 2026 ele revelou ser o Dani (DaniDev, de Muck e Crab Game) — "vedinad" é "Danidev" ao contrário — e que fez o jogo em segredo pra provar que acertava sem a audiência. Isso importa pro visual: é a mesma receita dos jogos anteriores dele, low-poly cômico feito rápido por uma pessoa, agora com preço.
- **Ferramenta de modelagem, contagem de triângulos e tamanho de textura não são públicos** nas fontes encontradas. Não chute "modelo de X triângulos": o que é público e verificável é a técnica de animação/shader abaixo e a leitura visual. Pra projeto web do Ginzu, o orçamento quem manda é o celular/navegador, não um número do Megabonk.

### O truque central: animação baked em mesh + frame duplicado

- O visual mais característico não é o modelo, é o **movimento travado de stop-motion**: personagem e inimigo se mexem em ciclo de poucos frames por segundo, enquanto câmera e mundo rodam suaves. Segundo a cobertura do lançamento, vedinad conseguiu isso de três jeitos combinados:
  1. **Duplicar frames de animação** — segurar cada pose por vários frames do jogo, criando o ciclo low-fps de propósito.
  2. **Animação "baked" em mesh**: cada frame da animação é uma malha (modelo) separada, e o jogo alterna entre elas — como sprite 2D, só que cada "sprite" é um modelo 3D inteiro. Sem esqueleto, sem skinning, sem interpolação entre poses.
  3. **Vertex shader** simplificando a aparência do modelo — uma camada gráfica que achata/quantiza o visual e reforça o ar PS1/PS2.
- Por que isso é genial pra solo e pra web: animar vira **posar o modelo em poucas poses-chave** (andar, bater, cair) e trocar de mesh, igual folha de sprite. Não precisa rig, peso de osso nem animador. E performance: trocar mesh pronta é baratíssimo comparado a deformar esqueleto de centenas de inimigos — é parte de como a horda enche a tela sem derrubar o FPS.
- O contraste é a identidade: **mundo suave + boneco travado** lê como engraçado e intencional. Se tudo fosse travado, pareceria lag; se tudo fosse suave, pareceria genérico. Reviews descrevem exatamente isso: herói com animação low-framerate de stop-motion contra o mundo mais fluido em volta.

### Modelo: silhueta absurda, cor chapada, zero detalhe fino

- Modelo low-poly de aresta dura (flat shading), textura simples ou cor chapada, proporção caricatural: esqueleto skatista, cavaleiro cabeçudo, cabeça careca com linguão (inimigo sugerido por seguidor), porco voador, blob dançando disco. **Cada personagem/inimigo é uma piada legível em silhueta** — de longe, no meio da horda, você sabe o que vem vindo pela forma e pela cor.
- **Cenário é palco, não quadro**: floresta com névoa, deserto com tempestade de areia, geometria simples de rampa/plataforma/gargalo. O terreno precisa ler como brinquedo de movimento (onde dá pra deslizar, pular, cair), então ele é **menos saturado e menos detalhado que personagem, XP e projétil**.
- **Hierarquia por brilho e cor**: orbe de XP, explosão, projétil e item são o que mais brilha/contrasta; inimigo vem em cor forte e forma estranha; chão fica apagado. Reviews destacam que, mesmo com centenas de objetos, a tela continua legível — até o fim de run, quando build absurda vira "sopa de neon" e a precisão se perde. Esse é o limite do método: efeito sem teto apaga a leitura.
- Iluminação simples e direta, sem realismo: o jogo não tenta sombra bonita nem material físico; tenta **contraste**. É direção de arte de orçamento: cada real de GPU vai pra quantidade de entidade e efeito, não pra detalhe de superfície.

### UI e feedback visual

- HUD mínimo (vida, XP, tempo, minimapa) e **tela de level-up como cerimônia**: o jogo pausa, escurece e apresenta 3 cartas; raridade é comunicada por cor (comum → lendário) antes de você ler o texto. Cor de raridade é linguagem universal de loot — ensina sem tutorial.
- Dano, coleta e level-up têm feedback exagerado (número, flash, partícula, som) porque o jogador não aperta botão de ataque: **o feedback visual é a sensação de poder**. Sem isso, auto-ataque pareceria jogo se jogando sozinho.
- Existe até controle de **opacidade de partículas/efeitos** nas opções visuais, ligado a performance: transparência de projétil em massa custa renderização, e o dev expôs o botão em vez de esconder. Lição prática pra web: efeito transparente em massa é o primeiro gargalo; dê o slider.

### Regras práticas pra pegar (BuddyPoke, Reino Minado, web 3D em geral)

1. **Animação em poses-chave trocando mesh/sprite** (baked) em vez de esqueleto: no BuddyPoke, avatar cel-shaded com poses travadas de propósito pode virar estilo e ainda aliviar o celular. Teste: mundo/UI suaves, boneco em low-fps.
2. **Silhueta-piadas**: personagem e inimigo legíveis pela forma externa + 1 cor-assinatura. Se precisa de textura pra reconhecer, o modelo está fraco.
3. **Cenário apagado, gameplay brilhante**: chão e parede dessaturados; XP, item, projétil e perigo com o contraste máximo. Vale igual no tile do Reino Minado.
4. **Flat shading e cor chapada** em vez de textura detalhada: barato, rápido de produzir solo e combina com PS1–PS3 que o Ginzu curte.
5. **Vertex shader como tempero, não como prato**: quantizar/achatar vértice vende o retrô; mas sem silhueta boa, shader não salva.
6. **Teto de efeito**: limite de partícula/transparência por tela e slider de opacidade nas opções. Sopa de neon é engraçada em vídeo e ruim de jogar.
7. **Raridade por cor em toda escolha** (carta, item, baú): o jogador decide em 1 segundo pela cor e lê depois se quiser.
8. **Feedback exagerado onde o jogador não tem botão**: se a ação é automática, o juice é o controle que ele sente.
9. **Não copiar**: o humor meme em tudo (envelhece rápido e não traduz), mapa reaproveitado com troca de cor vendido como variedade, e a bagunça visual de fim de run sem opção de limpar. Absurdo funciona como identidade quando a leitura continua limpa.

## Narrativa, missões e mundo

### A história dentro do jogo (não há enredo — e é de propósito)

- **Não existe história contada**: sem cutscene, sem diálogo, sem vilão com plano, sem final narrativo. Você escolhe um boneco absurdo, cai num mapa, a horda vem, você acha o portão, mata o boss da fase e sobe de tier. "Vencer" é completar tiers e desbloquear coisa, não resolver trama.
- A premissa é só o tom: esqueleto de skate, cavaleiro, macaco preso em jaula, arbusto suspeito que ataca. O mundo é uma piada contínua, não um lugar com passado. Quem procura lore não acha — e o jogo não finge que tem.
- O arco de cada run é **de poder, não de história**: começar fraco fugindo → build encaixar → virar máquina de matar que a tela mal comporta → boss ou morte. É a mesma curva do Vampire Survivors, contada em número de dano e quantidade de projétil.

### Construção de narrativa: a história emerge do loop e das quests

- **Narrativa emergente e cíclica**: cada run de ~10–20 minutos é um episódio fechado (sobrevivi, achei o portão, quase morri pro boss com 10% de vida) que o jogador conta depois. O jogo fornece o palco e os brinquedos; a história é o que aconteceu com a sua build.
- **Texto é piada, não exposição**: descrição de item é gag ("apertar as bochechas do inimigo com tanta força que cai um raio"), tela de morte zoa você, quest pede envenenar 50.000 inimigos com queijo mofado. A voz do jogo é o humor do dev, e ela aparece em microtexto, nunca em cena.
- **Personagem é conceito, não pessoa**: cada um dos 20+ desbloqueáveis é uma ideia jogável (passiva + arma inicial + visual absurdo), sem passado nem arco. Desbloquear é colecionar brinquedo novo, não conhecer alguém.
- Papel do jogador: **sobrevivente e colecionador**. A motivação de longo prazo não é "o que acontece depois?", é "o que falta desbloquear?".

### Construção de missões: quest como sistema de desbloqueio

- O coração são as **240 quests internas** (número da página da loja; guias da comunidade listam um pouco menos conforme a versão, porque update adiciona quest). Elas não são dadas por NPC: são uma **lista de feitos** dividida em categorias — personagem, arma, tomo, item, geral, desafio, skin.
- **Tipos de objetivo**: matar X inimigos (ou X com arma específica), subir tomo até nível Y, completar fase/tier, derrotar boss/miniboss com condição (em menos de X segundos, sem item, com menos de 10% de vida), achar e libertar/derrotar personagem escondido no mapa (Monke na jaula com chave dourada, Bush no arbusto, Bandit no deserto), completar N quests no total.
- **Recompensa em duas camadas**: quest paga **prata** (moeda de meta-progressão, em faixas) e destrava o direito de comprar o personagem/arma/tomo na loja — cumprir a condição não basta, ainda paga. E o total de quests completas destrava função da loja e slot: reroll, skip, banish, slot extra de arma/tomo. Ou seja, quest é a **árvore de progressão inteira** disfarçada de lista de tarefas.
- **Apresentação e rastreamento**: tudo mora em menu/lista fora da run; dentro da run não há marcador de quest (há minimapa e objetivo de achar o portão). Você escolhe 1–2 quests como intenção da run e o resto acontece por tabela — matar esqueleto pra desbloquear o Calcium enquanto tenta vencer a fase.
- **Sem falha permanente**: run perdida ainda avança contador de mortes/quest parcial. Nada expira, nada pune; a única "falha" é não ter prata pra comprar o que destravou, o que empurra pra próxima run.
- **Cadeia de dependência como "história"**: completar Floresta T1 destrava CL4NK → usar CL4NK pra chegar na fase 2 da Floresta T2 destrava o mapa Deserto → etc. A progressão tem ordem e sensação de capítulo, mesmo sem uma linha de enredo.

### Construção de mundo

- **Poucos mapas, tiers com troca de cor**: Floresta, Deserto (e Cemitério em update), cada um em tiers mais difíceis, gerados proceduralmente com verticalidade, rampa, penhasco e gargalo. O mundo é arena de movimento, não lugar pra explorar com calma — segredo (micro-ondas que clona item, túmulo profanável, boombox escondido, santuário, vendedor) é ponto de interesse dentro da arena.
- **Sem facções, sem lore, sem reação moral**: inimigo nasce em escala, boss espera no portão, o mapa não lembra de você entre runs. A única memória do mundo é a sua coleção de desbloqueios.
- **Exploração com relógio**: achar portão, baú e santuário antes da pressão final transforma o mapa em caça ao objetivo, não só sobrevivência no lugar. É o que separa o Megabonk de "ficar parado girando".

### O que pegar e o que não copiar (narrativa/missões/mundo)

- **Pegar**: quest-lista como progressão inteira (condição → destrava → compra com moeda de meta); função de qualidade de vida (reroll/banish/slot) como recompensa de meta, não só número maior; personagem escondido no mundo pra libertar/derrotar em vez de só comprar em menu; microtexto engraçado em item/morte como voz do jogo; run como episódio que o jogador conta.
- **Pegar pro Reino Minado/BuddyPoke**: conquista que destrava ferramenta de conveniência (fila maior, reroll de tesouro, slot de unidade) vale mais que +5% de dano; e condição engraçada específica ("vença sem perder unidade", "escave X covis numa run") cria história sem escrever roteiro.
- **Não copiar**: zero mundo/história só funciona porque o loop de 15 minutos é o produto; em jogo de sessão longa ou social (BuddyPoke), falta de lugar/personagem cobra preço. E quest de grind puro (matar 15.000) sem variação vira obrigação — misture com condição criativa.

## Fontes

- Página oficial na Steam: https://store.steampowered.com/app/3405340/Megabonk?l=english
- Review PC Gamer: https://www.pcgamer.com/games/roguelike/megabonk-review/
- Review Lords of Gaming: https://lordsofgaming.net/2025/10/megabonk-review-a-bonk-tastic-3d-bullet-heaven/
- Visão geral: https://en.wikipedia.org/wiki/Megabonk
- Animação baked em mesh, frame duplicado e vertex shader (stop-motion): https://www.eneba.com/hub/news/megabonk-gives-players-what-they-want/
- Low-poly legível no meio da horda, silhueta absurda e sopa de neon no fim: https://www.ngohq.com/2025/10/08/megabonk-review/
- Stop-motion do herói contra mundo suave, mapas/tiers e raridade: https://lordsofgaming.net/2025/10/megabonk-review-a-bonk-tastic-3d-bullet-heaven/
- Identidade do dev (Dani/vedinad) revelada em 2026: https://www.dexerto.com/gaming/youtuber-dani-returns-after-four-years-to-reveal-he-made-megabonk-and-encourages-fans-to-pirate-it-3438194/
- Quests, categorias, prata e desbloqueio de função da loja: https://ntgame.com/en/megabonk/quests-guide/
- Lista de quests e condições de desbloqueio: https://www.destructoid.com/every-quest-in-megabonk-and-what-it-unlocks/
- Opacidade de partículas/efeitos como opção visual e de performance: https://www.gamebrief.net/blog/megabonk-steam-deck-settings
