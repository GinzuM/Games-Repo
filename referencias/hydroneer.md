# Hydroneer — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-26. Análise a partir de fontes públicas (wiki da comunidade, guias e reviews); nada aqui é cópia de arte, texto ou assets do jogo.

## O jogo em uma frase

Hydroneer (Foulball Hangover, 2020, Unreal Engine 4) é mineração física em primeira pessoa: cavar terra na mão, lavar na água, vender o minério e reinvestir até a operação virar uma fábrica movida a água que você mesmo montou peça por peça.

## Pilar de design

- **Trabalho manual vira automação**: o começo é lento e braçal de propósito; cada máquina comprada aposenta uma tarefa que você odiava fazer. A recompensa é ver a linha rodar sozinha.
- **Tudo é objeto físico**: sem inventário — ferramenta, balde, minério e moeda existem no mundo, pegam-se com a mão e caem no chão. O recurso é coisa, não número.
- **Água é a energia**: cano, pressão e qualidade da água decidem se a linha funciona; infraestrutura é o puzzle.
- **Sandbox sem campanha**: progresso é a sua operação crescer; o objetivo é o que você inventar (expandir, otimizar, decorar).

## Mecânicas centrais

1. **Loop braçal inicial**: pá enche balde de terra, água lava, escova revela minério e gema, vende, repete. Lento o bastante pra você sonhar com a primeira máquina.
2. **Terreno voxel escavável**: cavar poço, túnel e trincheira de verdade; profundidade tem tiers — quanto mais fundo, minério melhor, e ferramenta/máquina de tier baixo não alcança.
3. **Linha de produção modular**: broca cava, colheitadeira processa a terra, esteira transporta, separador classifica, fundição vira barra, bigorna vira item valioso (arma, joia, peça de máquina). Cada etapa agrega valor ao mesmo material.
4. **Pressão e qualidade da água**: cano longo perde pressão (máquina lenta), água suja danifica máquina; filtro (5 hooks = 100% de qualidade) e tanque de pressão são decisões de layout, não só compra.
5. **Hooks como modificador**: peças acopláveis em cano e esteira (filtro, válvula, cortador de gema, contador lógico, atraso) — sistema combinável estilo "linguagem + modificadores".
6. **Economia de reinvestimento**: minério cru é o mais barato; fundir e forjar multiplica o valor. Lucro compra terra nova, máquina melhor e tier mais fundo.
7. **Crafting da própria máquina**: forjar peças e montar broca/colheitadeira em vez de comprar pronta — a fábrica constrói a fábrica.
8. **Sistemas laterais**: fazenda, pesca, culinária, veículo, NPCs e expansão vulcânica (Journey to Volcalidus) como conteúdo de sandbox longo.

## Essência técnica

- **Engine**: Unreal Engine 4, física como base — objeto com massa, colisão e empilhamento é o jogo, não enfeite.
- **Arte**: low-poly limpo e colorido, leitura fácil de peça e minério; charme vem do sistema funcionando, não do detalhe.
- **Performance**: muita entidade física é o gargalo clássico; item parado precisa dormir e linha grande pede otimização de simulação.
- **UI mínima**: quase nada de menu — interagir é apontar e pegar; loja é lugar físico no mundo.

## O que aproveitar nos jogos do Ginzu

- Começo braçal que a automação aposenta: escavar na mão → camponês → máquina. O jogador sente cada upgrade no corpo.
- Cadeia de valor: matéria crua → processada → item final, cada etapa com prédio próprio (veio → forja → equipamento).
- Infraestrutura como puzzle: pressão/qualidade viram, em 2D, alcance de água/energia, adjacência e caminho de esteira no mapa.
- Profundidade como tier: cavar mais fundo = recurso melhor e risco maior; combina com mapa que abre por camadas.
- Peça modificadora acoplável (hook) em prédio: upgrade que muda comportamento da linha, não só +10%.
- Recurso visível no mundo (item voando, pilha crescendo) em vez de só contador subindo.
- Loja como lugar/conteúdo do mapa, não só menu.

## Cuidados (o que as reviews criticam)

- Controles físicos desajeitados: pegar e soltar item erra o lugar e irrita; física sem precisão vira atrito.
- Começo lento demais pra alguns; curva de aprendizado íngreme e pouca documentação interna.
- Performance sofre com operação gigante e muito objeto físico solto.
- Sem objetivo claro, quem precisa de meta se perde no sandbox.

## Design visual e estética: como os modelos são feitos

### Quem fez e com quê

- **Max Hayon, solo no começo** (Foulball Hangover), primeiro jogo depois de sair da universidade no Reino Unido, feito em **Unreal Engine 4**. Ele mesmo diz que começou "sem saber vender jogo, sem habilidade de arte, sem audiência e sem dinheiro" — e o visual é a prova de como um dev sem arte resolve: modelo simples, cor limpa e sistema aparecendo, em vez de tentar realismo.
- **Ferramenta de modelagem, contagem de polígonos e pipeline de textura não são públicos** nas fontes encontradas. Não invente "feito no Blender com X triângulos": o verificável é Unreal + física + leitura visual abaixo. Pra web do Ginzu, o equivalente não é Unreal — é Three.js/Babylon com o mesmo princípio de forma simples e cor forte.
- A escolha de escopo foi visual também: ele procurou um jogo "de escopo alcançável pra uma pessoa" que capturasse a sensação de achar diamante no Minecraft. Terra que vira recurso valioso na sua frente é o espetáculo; o modelo só precisa não atrapalhar.

### Modelo: low-poly limpo de peça reconhecível

- Tudo é **forma geométrica simples com cor chapada e textura leve**: pá, balde, cano, esteira, broca, fornalha, barra de ouro. Reviews chamam de visual simples, limpo e colorido, em que terreno, ferramenta, máquina, veículo e recurso são **facilmente reconhecíveis** — e destacam que, com dezenas de esteiras e brocas rodando, um estilo realista viraria bagunça ilegível, enquanto o low-poly mantém cada peça compreensível.
- **A peça é o ícone**: cano é cilindro azul que conecta, esteira é faixa que anda, separador é caixa com saída, tanque é reservatório. Como a máquina é montada pelo jogador peça por peça (sistema modular), cada modelo precisa ler **sozinho e encaixado** — igual bloco de montar. Direção de entrada/saída tem que estar na forma, não num manual.
- **Recurso é coisa física colorida**: pepita de ouro amarela, minério, gema colorida, barra brilhante — tudo objeto 3D que cai, empilha e pode ser pego. O valor se lê pela cor e pelo brilho do material antes de qualquer número: pilha de ouro no chão é a tela de recompensa, sem precisar de painel.
- **Terreno voxel é a outra metade do visual**: terra escavável que vira poço, túnel e montanha de lama de verdade. A "arte" do buraco é o buraco que você cavou — o cenário é registro do seu trabalho. Camada de profundidade muda o que aparece (minério melhor mais fundo), então descer é também mudança visual.

### Paleta, luz e hierarquia

- Mundo claro e ensolarado, grama verde, água azul, terra marrom, máquina em cor industrial contrastante. Luz do Unreal faz o trabalho de volume que o modelo simples não faz: sombra e brilho de material dão peso ao objeto sem precisar de detalhe modelado. É o truque clássico low-poly + engine moderna: **geometria barata, iluminação boa**.
- Hierarquia prática: **o que vale dinheiro brilha e tem cor quente** (ouro, gema, barra), **infraestrutura tem cor fria/funcional** (cano, esteira, estrutura), **terra e grama ficam no fundo**. Você varre a operação e sabe onde está o lucro e onde está o encanamento.
- Sem outline desenhado: a separação vem de cor, luz e sombra. Em primeira pessoa, contorno cartoon brigaria com a física; aqui quem separa é contraste de material. (Pro Reino Minado 2D, o contorno continua melhor; pro BuddyPoke 3D cel-shaded, outline é escolha de estilo, não necessidade.)
- Ponto fraco visual conhecido: operação gigante vira **emaranhado de cano** difícil de ler e de depurar, e muito objeto físico solto derruba performance. Legibilidade de sistema grande pede agrupamento visual (cor por linha, altura, espaçamento) que o jogo deixa por conta do jogador.

### Animação e juice: o movimento é o sistema

- Não há animação de personagem pra admirar (primeira pessoa, sem corpo): a animação é **máquina trabalhando** — esteira andando, broca girando, água correndo no cano, item caindo e quicando com física, fornalha processando. O juice é ver a linha que você montou rodar sozinha.
- **Física como feedback**: item tem massa, cai, empilha, rola; pegar e soltar é com a mão no mundo, sem inventário. Isso é lindo quando funciona e irritante quando o item cai no lugar errado — reviews apontam o controle físico desajeitado como atrito principal. Lição: física total é identidade e custo ao mesmo tempo.
- Som completa o visual: máquina batendo, água, esteira e recurso caindo fazem a operação parecer viva. Em jogo de automação, **áudio de linha funcionando é feedback de estado** (se parou de fazer barulho, algo entupiu).

### Interface: quase nada, de propósito

- **Sem inventário, sem quest log, sem HUD pesado**: interagir é apontar e pegar; loja é lugar físico com prateleira e preço; pedido de NPC é nota física. O próprio criador vende isso como conceito: "todo item existe permanentemente no mundo, sem UI desajeitada; toda ferramenta precisa ser cuidada".
- O preço dessa pureza: curva de aprendizado íngreme e pouca documentação interna — quem não entende pressão/qualidade da água fica travado sem o jogo explicar. UI mínima funciona quando o mundo ensina; quando o sistema é invisível (pressão no cano), precisa de algum medidor visual.

### Regras práticas pra pegar (Reino Minado, BuddyPoke, web 3D em geral)

1. **Peça modular legível sozinha e encaixada**: prédio/máquina do Reino Minado precisa mostrar entrada, saída e função pela forma, sem abrir painel.
2. **Recurso visível no mundo** (pilha crescendo, item voando, barra brilhando) em vez de só contador: valor que se vê é recompensa que se sente.
3. **Cor quente/brilho = dinheiro e perigo; cor fria = infraestrutura; fundo apagado.** Hierarquia que funciona em 2D e 3D.
4. **Geometria simples + luz boa** (no web: luz direcional + sombra suave + material chapado) vence modelo detalhado mal iluminado — e roda no celular.
5. **Terreno que registra o trabalho do jogador** (buraco cavado, terra sob construção, cerca na fronteira): o mapa vira troféu da run.
6. **Animação de sistema, não de enfeite**: esteira andando, moinho girando, forja soltando fumaça só quando produz. Movimento = estado.
7. **Som de funcionamento como HUD**: linha rodando faz barulho; parou, o jogador percebe sem olhar.
8. **Medidor visual pro invisível**: pressão, qualidade, alcance e área de efeito precisam de cor/anel/fluxo visível, senão o sistema parece bug.
9. **Não copiar**: física total sem precisão (item caindo no lugar errado irrita mais que encanta em web/celular), UI zero quando o sistema é complexo, e operação gigante sem ferramenta visual de organização. No navegador, simule a física com animação controlada — o jogador quer a sensação, não o empilhamento real.

## Narrativa, missões e mundo

### A história dentro do jogo (premissa mínima, arco do jogador)

- **Não há enredo principal nem final de história no jogo base.** A premissa é só a situação: você é um minerador com pá e balde num terreno seu, num mundo onde água move máquina e terra vira ouro. Ninguém te dá missão de salvar nada; o objetivo é o que você inventar (expandir, otimizar, decorar).
- O arco é **de escala**: cavar na mão e lavar terra no rio → primeira broca → linha automatizada → operação industrial com veículo. A "história" de cada save é a foto da sua fábrica no começo e no fim.
- A DLC **Journey to Volcalidus** (2024) é o mais perto de campanha: você viaja de navio pra uma ilha nova sem poder levar item nem veículo, e ajuda a reconstruir a cidade de New Glade construindo as lojas que faltam, com máquina movida a lava e terreno congelado. Ainda não é trama com vilão — é **reconstrução como objetivo**.

### Construção de narrativa: mundo que sugere, texto que pede

- **Sem cutscene nem narrador**: a narrativa mora em NPC aldeão com sotaque forte pedindo sopa, nota de pedido, rei criança de Bastion Keep pedindo ajuda com educação, relíquia e fóssil enterrados que você entrega no museu. É lore em migalha, não exposição.
- **Narrativa ambiental pela profundidade**: quanto mais fundo, melhor o minério e aparecem relíquias do passado — o subsolo sugere que alguém minerou ali antes, sem nunca explicar quem. O segredo recompensa com item/moeda de guilda, não com revelação.
- **Estrutura emergente/sandbox**: nada é linear nem ramificado; a ordem de comprar terreno, montar linha e atender pedido é do jogador. Em Volcalidus há uma espinha mais guiada (chegar pobre, reconstruir New Glade loja a loja), mas ainda sem escolha moral ou final alternativo.
- Papel do jogador: **operador e construtor**, não herói. A fantasia é competência: "eu montei isso e funciona".

### Construção de missões: pedido físico, sem quest log

- **Não existe diário de missões.** Pedido chega como nota física, conversa com NPC ou caixa de construção, e você encaixa na sua economia do jeito que quiser. Tipos principais:
  1. **Pedido de sopa** (fazenda): aldeão pede sopa de vegetais com peso mínimo; paga em **Farming Guild Tokens**, moeda especial pra comprar equipamento de fazenda avançado.
  2. **Pedido de entrega** (mineração/forja): NPC pede barra, gema, joia ou arma; paga em token da guilda correspondente (Prospect Guild destrava cano e ferramenta tier 3, por exemplo). Token de guilda é a sacada: recompensa que só compra progresso daquele sistema, não dinheiro genérico.
  3. **Caixa de loja** (Volcalidus): comprar a caixa do mercador viajante, colocar no lote vazio de New Glade e encher com os materiais escritos nela — a loja nasce e o mundo muda de verdade: estoque novo passa a existir porque você construiu.
  4. **Coleção** (museu/fóssil/relíquia): entregar fóssil e relíquia de cada local de escavação por token e ferramenta especial — meta de exploração escondida no mapa.
- **Apresentação e rastreamento**: o NPC fica parado esperando depois que você aceita, pra você não ter que caçá-lo com o item na mão; fora isso, sem marcador nem seta — você lembra onde fica a vila porque o mundo é seu quintal. Pedido aceita item acima do peso mínimo, então entregar "a mais" não falha a missão.
- **Sem falha nem prazo**: pedido não expira, aldeão não fica bravo, entregar semana que vem é igual. A consequência de ignorar é só não ter o token/loja ainda.
- **Missão que muda o mundo**: construir loja em New Glade e consertar mineradores abandonados gigantes (que passam a produzir recurso sozinhos) são os exemplos fortes — a recompensa é infraestrutura nova no mapa, não só item no bolso.

### Construção de mundo

- **Geografia de terrenos compráveis**: parcelas de terra com vantagens diferentes (poço mais fundo, vista melhor, loja mais perto), vilas com loja especializada e mercado que paga melhor por tipo de produto (ouro num lugar, ferro/gema/joia em outro, arma em outro). O mapa ensina rota comercial: onde cavar, onde vender, onde comprar.
- **Sem facções em conflito**: guildas (fazenda, prospecção, batedores em Volcalidus) são balcões de recompensa temática, não povos com agenda. Aldeão existe pra pedir sopa e dar vida à vila.
- **O mundo reage ao seu trabalho**: buraco que você cavou fica, máquina que você montou roda, loja que você construiu abre, minerador consertado produz. É a reação mais satisfatória que existe pra sandbox: permanência visível.
- **Segredo e exploração**: relíquia em cada local, fóssil escondido em dezenas de pontos possíveis, forja escondida em Icehelm na DLC, ilha com pista de corrida e veículo. Explorar paga em ferramenta e atalho, não em capítulo de história.

### O que pegar e o que não copiar (narrativa/missões/mundo)

- **Pegar**: pedido como objeto/lugar no mundo (nota, caixa, NPC esperando) em vez de lista abstrata — no Reino Minado, pacote entregue no prédio certo; no BuddyPoke, pedido pendurado na praça. Token de guilda como moeda que só compra progresso do próprio sistema. Missão cuja recompensa é construir a loja/prédio que faltava. Mercado que paga diferente por região, criando rota.
- **Pegar**: relíquia/fóssil enterrado como lore sem texto — escavar e achar passado é perfeito pra minesweeper roguelite.
- **Não copiar**: zero orientação pode deixar jogador perdido num sistema complexo (pressão/qualidade sem medidor nem explicação); sandbox sem meta afasta quem precisa de objetivo. Um fio mínimo de pedidos guiados no começo resolve sem virar campanha.

## Fontes

- Wiki da comunidade: https://hydroneer.wiki/en
- Guia de automação (TechRaptor): https://techraptor.net/gaming/guides/hydroneer-automation-guide
- Visão geral: https://en.wikipedia.org/wiki/Hydroneer
- Criador solo, "sem habilidade de arte", escopo alcançável e item sem UI: https://www.gamedeveloper.com/game-platforms/this-game-sold-500k-copies-why-didn-t-you-know-about-it-
- Trajetória do Max Hayon e começo sem arte/audiência/dinheiro: https://www.bournemouth.ac.uk/news/2022-11-14/how-develop-your-own-video-game-bu-graduate-explains
- Low-poly legível, máquina reconhecível e leitura da operação: https://virus.hr/en/reviews/hydroneer
- Terreno voxel, sistema modular, parcelas de terra e relíquias: https://www.hydroneer.com/
- Quests sem quest log: sopa, entrega, caixa de loja e Volcalidus: https://hydroneer.wiki/en/guide/hydroneer-quest-guide
- Guild tokens, rei criança, New Glade e DLC: https://tvtropes.org/pmwiki/pmwiki.php/VideoGame/Hydroneer
- Volcalidus: cidades, mercados por produto, fósseis/relíquias e lojas construíveis: https://gameplay.tips/guides/hydroneer-volcalidus-dlc-guide.html
