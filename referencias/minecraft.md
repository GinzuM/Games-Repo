# Minecraft — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-27. Análise a partir de fontes públicas (Minecraft Wiki, Mojang/Microsoft e análises de sistemas); nada aqui é cópia de arte, texto ou assets do jogo. É a referência-mãe de bloco como unidade de tudo: mundo, item, mob e até computador saem da mesma grade.

## O jogo em uma frase

Minecraft (Mojang, Markus "Notch" Persson; público em 2009, 1.0 em 18/11/2011) é o sandbox de blocos em que você acorda sem nada num mundo procedural infinito, soca uma árvore, e a partir daí o objetivo é o que você inventar — sobreviver, construir, automatizar, matar o Ender Dragon ou fazer um computador funcional com pó vermelho. Passou de 300 milhões de cópias em outubro de 2023, o jogo mais vendido da história.

## Pilar de design

- **Um bloco, todas as funções**: chão, parede, ferramenta, comida, mob e circuito são a mesma unidade cúbica. Quem aprende a grade aprende o jogo inteiro — e consegue construir qualquer coisa que imaginar nela.
- **Objetivo emergente**: o jogo entrega sistemas (fome, noite, minério, dimensão) e o jogador monta a própria meta. A "história" oficial cabe num poema no fim.
- **Progresso é capacidade, não número**: picareta melhor não dá +10 de dano abstrato — ela quebra bloco que antes era impossível. Cada tier abre um pedaço novo do mundo.
- **Automação aposenta trabalho manual**: farm, funil e redstone transformam coleta repetida em máquina. Mesmo arco do Stardew, do Forager e do Hydroneer, aqui levado ao extremo de computação.
- **O mundo é seu e persiste**: base, túnel e placa continuam lá anos depois. O save vira lugar, e lugar vira apego — é por isso que servidor de amigos dura uma década.

## Blocos, voxel e chunk

- Mundo feito de **blocos de 1 m³** numa grade 3D inteira. Quebrar e colocar é o verbo central; quase tudo que existe pode ser coletado, carregado e reposicionado.
- **Chunk**: coluna de 16×16 blocos, do fundo ao teto do mundo (Overworld com 384 blocos de altura desde a 1.18, de Y=-64 a 319; 98.304 blocos por chunk). O jogo só gera, carrega e simula chunk perto do jogador — é assim que um mundo de dezenas de milhões de blocos em cada direção cabe num celular.
- Renderização e simulação têm distâncias separadas: você vê longe, mas mob, plantação e redstone só funcionam perto. Farm e máquina séria se planeja pensando em chunk, não em bloco.
- **Tick**: o jogo roda a 20 ticks por segundo; redstone trabalha em ciclos de 2 ticks. Todo sistema (crescimento, fogo, fluido, mob) é relógio discreto disfarçado de mundo contínuo.
- Fluido, areia com gravidade, fogo que espalha e TNT que destrói são regras locais simples aplicadas bloco a bloco — complexidade nasce da interação, não de simulação cara.

## Sobrevivência: o primeiro dia ensina tudo

- Spawn sem item, sem tutorial formal: socar árvore → tábua → bancada (crafting table) → picareta de madeira → pedra → fornalha → ferro. A cadeia de crafting **é** o tutorial.
- **Dia de ~10 minutos de luz** antes da noite trazer mob hostil. O relógio natural cria a primeira meta sozinho: abrigo e luz antes de escurecer. Cama pula a noite e fixa spawn — dormir como ferramenta, igual ao Stardew.
- **Vida e fome**: comer restaura fome, fome cheia regenera vida, fome vazia drena. Correr e lutar gastam fome — comida é combustível de exploração.
- **Morte custa o inventário** (dropa onde morreu, com tempo pra recuperar). Punição presente e recuperável: o medo é perder a viagem, não o save.
- Modos: Sobrevivência (o jogo), Criativo (bloco infinito, voo — o editor), Hardcore (uma vida), Aventura (mapa de outros sem quebrar bloco). O mesmo mundo serve pra jogar, construir e publicar mapa.

## Crafting e tiers de ferramenta

- **Grade 2×2 no inventário, 3×3 na bancada**: receita é desenho — picareta tem forma de picareta. Receita espacial se memoriza pelo formato, não por lista.
- Cadeia de material: madeira → pedra → ferro → diamante → netherita. Cada tier minera mais rápido, dura mais e **destrava bloco novo** (ferro libera diamante, diamante libera obsidiana, obsidiana libera portal). Portão de progressão disfarçado de ferramenta.
- **Fornalha** funde minério e cozinha comida com combustível; **bigorna** repara e combina encantamento; **mesa de encantamento, suporte de poção, tear, cortador de pedra** — cada estação é um subsistema com sua interface. Estação posicionada na base vira layout, igual à máquina do Stardew.
- Receita descoberta aparece no livro de receitas ao pegar o ingrediente: o jogo ensina no momento em que a informação vira útil.
- Durabilidade faz ferramenta ser consumível de luxo: encantamento de reparo (Mending) aposenta esse custo no fim de jogo — de novo, o prêmio é parar de se preocupar.

## Redstone: computação com pó

- **Redstone é fio + lógica**: pó carrega sinal por até 15 blocos (enfraquecendo), tocha inverte (NOT), repetidor atrasa e renova, comparador compara/subtrai sinal e lê conteúdo de baú, pistão/observador/funil transformam sinal em movimento e transporte de item.
- Com porta lógica (NOT, OR, AND, XOR) e memória (latch), redstone é **Turing-completa**: dá pra computar qualquer coisa computável, dado bloco e tempo suficientes. O limite é velocidade — relógio de redstone anda a ~10 atualizações por segundo, computador grande roda a 1 Hz ou menos.
- Exemplos reais da comunidade: calculadora científica, CPU de 8 bits (CHUNGUS 2, do sammyuri, com 256 bytes de RAM rodando Tetris, Snake e Connect Four numa tela 32×32). Ninguém precisou de mod: é o jogo vanilla.
- Uso normal é automação doméstica: porta automática, farm de mob/item, separador de itens, elevador, fornalha industrial, metrô de trilho. A escada vai de "botão abre porta" a "fábrica inteira" sem trocar de sistema.
- Lição de design: **peça simples + regra clara + combinação livre = profundidade infinita**. O designer não fez o computador; fez a tocha que inverte.

## Encantamento, poção e XP

- **XP** vem de minerar, matar, fundir e criar; nível é moeda de encantamento, não de poder direto.
- **Mesa de encantamento** cercada por até 15 estantes libera encantamento de nível 30; a oferta é semi-aleatória com prévia parcial — você aposta XP e lápis-lazúli numa rolagem. Livro encantado e bigorna dão controle fino depois.
- Encantamento muda comportamento, não só número: Fortune multiplica drop de minério, Silk Touch coleta o bloco intacto, Mending repara com XP, Elytra + foguete vira voo. Os melhores encantamentos aposentam um incômodo.
- **Poção**: suporte de poção + ingrediente do Nether (fungo do Nether, blaze) = buff temporário, poção arremessável e flecha com efeito. Alquimia aqui é preparação pra expedição, igual à cozinha do Stardew.
- **Beacon** (pirâmide de bloco mineral + estrela do Wither) dá buff de área permanente: automação de buff como troféu de fim de jogo.

## Dimensões: Overworld, Nether e End

- **Overworld**: superfície, bioma, vila, caverna e minério. É a casa.
- **Nether**: portal de obsidiana (moldura 4×5, 10 blocos bastam) leva a dimensão infernal onde 1 bloco andado vale 8 no Overworld — viagem rápida como sistema. É fonte exclusiva de blaze (poção, olho do End), quartzo, netherita e fungo. Perigo alto, recompensa estrutural: sem Nether não há fim de jogo.
- **End**: portal em fortaleza subterrânea, aberto com 12 Olhos de Ender (que vêm de Enderman + blaze — ou seja, exige Nether). Ilha no vazio, Ender Dragon como chefe final, e depois cidades do End com Elytra (asa) e shulker (mochila). Matar o dragão "zera" o jogo e libera o pós-jogo de verdade.
- Estrutura de progressão em camadas geográficas: cada dimensão é um bioma-regra novo com recurso que só existe lá. Portão por lugar, não por nível.

## Biomas e geração procedural com seed

- **Seed**: um número de 64 bits alimenta o gerador pseudo-aleatório; mesma seed + mesma versão = mesmo mundo, bloco a bloco. Seed vira conteúdo compartilhável ("joga nessa seed, tem vila do lado do spawn").
- **Ruído (noise), não sorteio puro**: função de ruído gradiente tipo Perlin gera valor suave no espaço; empilhar oitavas (camada grande pra continente, média pra colina, pequena pra detalhe) dá terreno natural. Ruído 3D escava caverna, ravina e saliência.
- **Bioma por parâmetro climático**: desde a 1.18, cada ponto tem temperatura, umidade, continentalidade, erosão, estranheza (weirdness) e profundidade; a combinação escolhe entre 60+ biomas. Quente+seco = deserto, quente+úmido = selva, frio = neve — transição suave porque o ruído é suave.
- **Estrutura por grade espaçada**: vila, templo, fortaleza e mansão nascem em regiões com espaçamento mínimo e sorteio dentro da célula — garante raridade e distribuição sem aglomerar.
- Geração em etapas por chunk (bioma → terreno → superfície → caverna → minério → decoração → estrutura), só perto do jogador. O mundo não existe até você andar até ele — e mesmo assim é determinístico.
- Atualização muda a geração: seed antiga em versão nova gera mundo diferente. Mundo procedural é contrato com a versão, não eternidade.

## Multiplayer e servidores

- **Servidor é o jogo social**: mundo compartilhado persistente, cada jogador com base, loja e reputação. SMP (survival multiplayer) de amigos é o formato que segura o jogo por anos.
- **Plugin de servidor** (Bukkit/Spigot/Paper) adiciona economia, proteção de terreno, rank e minigame sem o jogador instalar nada — roda só no servidor. É assim que nascem servidores gigantes de minigame (Hypixel é o exemplo clássico, na Java Edition).
- **Realms**: servidor oficial simplificado pra grupo pequeno, pago por assinatura. Fricção zero pra jogar com amigo, controle limitado.
- LAN e tela dividida (Bedrock/console) cobrem o sofá. Cross-play de verdade só dentro da Bedrock.
- Problema clássico: griefing (destruir construção alheia), lag de farm/redstone e mod incompatível. Solução social e técnica: proteção de área, regra de servidor e whitelist.

## Mods, datapacks e resource packs

- **Resource pack**: troca textura, modelo, som e idioma. Só visual, instala no cliente, sem código. É o content pack visual.
- **Datapack** (Java, desde 1.13): JSON + função (.mcfunction) dentro da pasta do mundo muda receita, loot, avanço, geração de mundo e comportamento usando bloco vanilla. Jogador não instala nada; funciona em servidor vanilla e Realms. Não cria bloco/mob genuinamente novo.
- **Plugin**: código no servidor (Paper etc.), jogador vanilla entra. Economia, claim e comando moram aqui.
- **Mod** (Forge/NeoForge/Fabric/Quilt): código Java dentro do jogo, cria bloco, mob, dimensão e máquina nova — mas todo jogador precisa dos mesmos mods na mesma versão. Fabric é leve e rápido em versão nova (casa do Sodium/Iris); NeoForge/Forge carregam os modpacks grandes de conteúdo.
- **Modpack**: coleção curada de centenas de mods com progressão própria (All the Mods, RLCraft). Vira jogo novo sobre o motor.
- **Bedrock**: add-on (behavior + resource pack) e Marketplace oficial com conteúdo pago de criador. Mais fechado, mais seguro, menos profundo que mod Java.
- Escada de abertura perfeita pra copiar: visual (resource) → dado (datapack) → servidor (plugin) → código (mod). Cada degrau pede mais confiança e entrega mais poder.

## Java × Bedrock

| | Java Edition | Bedrock Edition |
|---|---|---|
| Plataforma | Windows, macOS, Linux | Windows, Xbox, PlayStation, Switch, celular |
| Linguagem | Java | C++ |
| Mod | Forge/Fabric, profundo | Add-on limitado + Marketplace |
| Cross-play | Só Java | Todas as Bedrock juntas |
| Redstone | Quasi-connectivity, determinística, é o padrão dos tutoriais | Comportamento próprio, algumas máquinas quebram |
| Performance | Pesada, melhora com Sodium | Leve, roda em aparelho fraco |
| Versão antiga | Launcher instala qualquer versão histórica | Só atual (e beta) |

- No PC, as duas vêm juntas num pacote só desde 2022 — mas continuam sendo dois jogos por baixo, e mundo/seed de uma não é igual na outra.
- Lição: manter duas implementações custa caro e divide a comunidade; em troca, alcança celular e console. Pra jogo web do Ginzu, uma base só que roda no navegador de todo mundo é a versão barata dessa lição.

## Economia de itens

- **Sem moeda oficial no survival**: valor é escassez + utilidade. Diamante, netherita, Elytra e cabeça de mob viram moeda de troca entre jogadores porque são raros e desejados.
- **Villager trading**: aldeão com profissão troca item por esmeralda e vice-versa, sobe de nível e melhora a oferta; curar aldeão zumbi dá desconto grande. É economia com NPC que o jogador pode industrializar (sala de troca) até quebrar o preço — e a Mojang vem rebalanceando isso.
- **Farm quebra escassez**: ferro, ouro, XP e comida viram infinitos com farm bem feita. A economia do servidor maduro é de tempo e conhecimento, não de recurso.
- **Marketplace (Bedrock)** é a economia real: skin, mundo e add-on pagos com Minecoins, criador recebendo parte. Java fica no gratuito da comunidade. Dois modelos de monetização no mesmo jogo.
- Item com nome, encantamento perfeito e história ("a picareta da primeira base") vale mais que o material: valor sentimental é sistema emergente.

## Narrativa, missões e mundo

### A história dentro do jogo (com spoiler)

> **Aviso de spoiler**: o "final" do Minecraft e o poema dele abaixo. Não há enredo pra estragar além disso — e esse é o ponto.

- **Premissa**: não há. Você acorda num mundo de blocos sem nome, sem passado e sem ordem. Nenhum NPC te passa missão, nenhuma cutscene explica o mundo. Steve/Alex são boneco, não personagem.
- **Arco implícito**: a progressão de sistemas desenha uma história que o jogador vive sem ler: primeira noite → ferro → diamante → Nether → fortaleza → End → Ender Dragon. É arco de capacidade, não de roteiro.
- **Final**: matar o Ender Dragon e entrar no portal de saída mostra os créditos e o **End Poem**, texto de Julian Gough encomendado por Notch em 2011: diálogo de duas vozes sem nome falando do jogador pelo nome de usuário, sobre sonho, criação e vida fora da tela, terminando em "You are the player. Wake up." É o único texto narrativo do jogo — cerca de 1.500 palavras rolando por uns nove minutos — e ele fala de você, não do Steve.
- Depois dos créditos, você volta pro mesmo mundo, com ovo de dragão como troféu e o End aberto pra explorar. O jogo não acaba; ele te devolve.
- **Lore por ruína**: fortaleza, templo, cidade antiga, navio naufragado e portal quebrado sugerem civilização anterior que ninguém explica. A comunidade monta teoria há 15 anos com base em bloco e estrutura — lore como arqueologia, não como texto.

### Construção de narrativa: como é contada

- **Estrutura emergente total**: a história é o que aconteceu no seu mundo — a casa que o creeper explodiu, a ponte que você fez, o cachorro que morreu na lava. Nenhum autor escreveu isso; o sistema gerou e você lembra.
- **Silêncio como narrador**: sem diálogo, sem voz, música ambiente esparsa (C418 e sucessores) que entra e sai. O som de bloco, mob e clima conta onde você está.
- **Narrativa ambiental por estrutura**: cada estrutura procedural é uma cena sem legenda. Quem construiu a cidade antiga e por que ela está vazia? O jogo não responde — e a pergunta segura a exploração.
- **Texto só na borda**: nome de avanço com trocadilho, splash amarelo no menu, placa que o jogador escreve, livro que o jogador assina. A escrita dentro do mundo é dos jogadores.
- **Papel do jogador**: autor, personagem e público ao mesmo tempo. Em servidor, a narrativa vira social: guerra entre bases, loja famosa, lenda de jogador antigo.

### Construção de missões

- **Não há quest formal**: ninguém pede nada, não há diário de missão nem marcador. Objetivo nasce de necessidade (fome, noite), desejo (diamante, Elytra) ou combinado entre jogadores.
- **Advancements são o mapa de objetivos**: na Java, 127 avanços em 5 abas (Minecraft/história, Nether, End, Aventura, Pecuária). A aba "Minecraft" é a espinha da progressão — bancada, pedra, ferro, diamante, encantamento, Nether, fortaleza, End. Linha entre nó não é trava: dá pra fazer fora de ordem; a árvore só sugere caminho. Aba nova só aparece quando você entra nela — objetivo revelado por descoberta.
- **Apresentação por toast**: completar avanço mostra notificação no canto e anuncia no chat do servidor. Reconhecimento público sem interromper o jogo.
- **Recompensa**: avanço difícil (challenge) paga XP; o resto paga em capacidade e status. A recompensa real da "missão" é o item/lugar que ela destrava.
- **Falha e consequência**: morrer dropa inventário; falhar no dragão custa equipamento e viagem. Nada fecha ramo de história porque não há ramo — consequência é material, não narrativa.
- **Missão que muda o mundo**: nenhuma roteirizada. Quem muda o mundo é o jogador: drenar oceano, fazer estrada no Nether, matar o dragão e abrir o End externo. Mudança permanente e autoral.
- Bedrock troca avanço por conquista (achievement) de plataforma — mesma ideia, menos árvore e mais lista.

### Construção de mundo

- **Geografia procedural com identidade local**: bioma muda cor de grama/água, mob, estrutura e recurso. Deserto tem templo e aldeia de arenito; selva tem templo e ocelot; neve tem iglu. Lugar se reconhece pela paleta e pelo que nasce nele.
- **Facções sem política**: aldeões (comércio), illagers (invasão de vila — raid), piglins (escambo com ouro, hostil sem peça dourada), Endermen, wardens na cidade antiga. Grupo com regra própria e reação ao jogador, sem diálogo.
- **Reação do mundo**: luz impede mob hostil, vila invadida gera raid, matar capitão illager te marca com mau presságio, aldeão sobe preço se você bate nele e baixa se você o cura/defende (herói da vila). Sistema pequeno e legível reagindo sempre.
- **Segredo e exploração**: estrutura rara (mansão, cidade antiga, bastião), bioma raro (cogumelo), fóssil, disco de música, cabeça de mob. Raridade procedural cria história de "achei" que o jogador conta pros outros.
- **Mundo que guarda sua história**: construção não some, túnel continua, placa continua. O mapa vira diário físico da campanha — construção de mundo feita pelo jogador, literalmente.

## Design visual e estética: como as texturas são feitas

### A unidade de tudo: textura 16×16

- Cada face de bloco e cada item é desenhado em **16×16 pixels**, ampliado sem filtro (nearest neighbor) — o mesmo princípio do tile do Stardew. Um texel é a menor unidade; misturar tamanho de pixel (mixel) quebra o estilo na hora.
- Item enche a tela do slot: ferramenta vai de canto a canto na diagonal (cabo embaixo à esquerda, ponta em cima à direita), objeto redondo ocupa 11–13 pixels. Silhueta primeiro: tem que ler no inventário em tamanho real antes de ter sombra.
- **Paleta pequena por material**: item usa umas 8–12 cores no total, 4–7 por material; face de bloco, 4–9. Começar com tom médio + sombra + luz, e só adicionar tom se faltar leitura.
- **Contorno é a cor mais escura do próprio material**, não preto: maçã tem contorno vermelho escuro, diamante verde-azulado escuro, graveto marrom escuro. Preto puro em tudo é o erro que entrega textura amadora.
- **Luz vem do canto superior esquerdo** do sprite; sombra embaixo e à direita. Sombrear a forma (cilindro, esfera, lâmina chanfrada), não o contorno chapado. Rampa de cor muda de matiz, não só de brilho: material quente escurece pro marrom/vermelho e clareia pro amarelo/rosa.
- História do estilo: as texturas originais eram "programmer art" do Notch; a partir de 2017–2019 o artista Jappa redesenhou o conjunto inteiro (lançado na 1.14) mantendo 16×16, com paleta mais consistente e menos ruído. O jogo trocou a pele sem trocar o tamanho — prova de que o estilo é a grade, não o desenho específico.

### Modelo cúbico e paleta do mundo

- **Tudo é caixa**: mob, item na mão, planta em cruz de dois planos, nuvem retangular. A limitação vira linguagem — o jogador lê qualquer coisa nova porque ela fala cubo.
- Personagem é caixa com textura: cabeça 8×8×8, tronco e membros retangulares. Skin é folha de textura editável por qualquer um — identidade do jogador como arquivo de imagem.
- **Paleta por bioma**: grama e folha mudam de cor por bioma com a mesma textura em cinza tingida por mapa de cor. Um desenho, dezenas de climas — o truque da tilesheet sazonal do Stardew aplicado a bloco.
- Cor saturada marca importância: minério é pontinho colorido em pedra cinza, lava e redstone brilham no escuro, Enderman é preto com olho roxo. No escuro da caverna, o que importa acende.
- Animação é troca de textura (água, lava, fogo) ou movimento de caixa (perna, braço, cabeça). Poucos frames, leitura clara — e mob se reconhece pela silhueta e pelo som antes do detalhe.

### Iluminação por bloco, sombra e shader

- **Luz é número por bloco, de 0 a 15**: céu (sky light) e bloco emissivo (block light — tocha 14, lava/glowstone 15) se espalham bloco a bloco perdendo 1 por passo. Não há sombra projetada no vanilla: há gradiente de luz na grade, barato e legível. Mob hostil nasce onde a luz é baixa — iluminação é mecânica, não só visual.
- **Ambient occlusion suave** escurece canto entre blocos e dá volume sem custo de sombra real. Face de bloco tem brilho fixo por direção (topo mais claro, lado mais escuro) — o cubo se lê mesmo com textura chapada.
- **Shader da comunidade** (via Iris/OptiFine na Java) troca tudo: sombra dinâmica do sol, água com reflexo, luz colorida de tocha, nuvem volumétrica, folha balançando. O mesmo mundo vira outro jogo visualmente — e pesa: shader bonito é o mod que mais derruba FPS.
- Bedrock tem caminho oficial de gráfico avançado (ray tracing em hardware compatível, Vibrant Visuals). Java deixa pra comunidade. Dois jeitos de evoluir visual sem quebrar a base 16×16.

### Interface

- **Hotbar de 9 slots** sempre visível, coração e fome em ícone (não número), barra de XP fina. HUD conta estado por desenho, igual à energia que treme no Stardew.
- Inventário é grade estrita de slots com item 16×16 ampliado; baú, fornalha e bancada reusam a mesma grade. Aprendeu uma tela, aprendeu todas.
- Fonte pixel própria, texto branco com sombra dura. Tela de avanço é árvore sobre fundo de textura repetida — progressão desenhada como mapa, primo pobre da constelação do Skyrim.
- Menu principal com panorama do mundo girando e splash amarelo aleatório: identidade com humor, custo zero.

### Regras práticas pra pegar (pixel legível em grade)

1. **Um tamanho-base manda em tudo**: 16×16 pro bloco/item, personagem em múltiplo disso, upscale inteiro sem filtro. Vale direto pro Reino Minado.
2. **Silhueta enche o slot** e lê em tamanho real; detalhe que não cabe em 16×16 se simplifica, não se aperta.
3. **Contorno na cor escura do material**, nunca preto puro em tudo.
4. **8–12 cores por item, luz do canto superior esquerdo**, rampa mudando de matiz.
5. **Mesma textura tingida por bioma/estação** multiplica mundo sem redesenhar.
6. **Luz como número na grade** (0–15) é iluminação barata que ainda vira mecânica de spawn/segurança.
7. **Estado importante acende ou muda de cor** no escuro e de longe: minério, lava, olho de mob.

## O que pegar pros projetos do Ginzu

- **Grade única pra tudo**: no Reino Minado a grade já manda; Minecraft prova que grade consistente deixa o jogador construir sistema que o designer não previu. Dar peça combinável (parede, porta, armadilha, fio) em vez de só prédio pronto.
- **Seed compartilhável**: mundo/run gerado por número que o jogador copia e manda pro amigo. No Reino Minado, seed de campanha/infinito vira desafio entre amigos sem servidor.
- **Ruído em camadas pra mapa**: continente/colina/detalhe e parâmetro climático (temperatura/umidade) geram bioma com transição suave. Serve pra mapa de campanha, ilha ou dungeon procedural em qualquer jogo web.
- **Avanço como mapa de objetivo sem trava**: árvore que sugere caminho, aba que aparece por descoberta, toast que reconhece sem interromper. É o tutorial silencioso perfeito pro Reino Minado e pro BuddyPoke.
- **Progresso como capacidade**: upgrade que destrava ação nova (quebrar, atravessar, voar) em vez de só +número. Picareta que abre bloco > espada +10.
- **Peça simples que combina até virar computador**: redstone ensina a desenhar sistema, não conteúdo. No Reino Minado, armadilha/porta/sensor combinável; no BuddyPoke, minigame com regra simples e combinação livre.
- **Automação que aposenta grind**: farm e funil são o sprinkler do Stardew em escala industrial. Recompensa tardia = parar de fazer a tarefa.
- **Escada de modding**: resource pack (visual) → datapack (dado JSON) → plugin (servidor) → mod (código). Pra jogo web: skin/tema editável, depois item/mapa em JSON, por último script. Começar pelo degrau barato.
- **Chunk como orçamento**: simular só perto do jogador, renderizar longe. Em jogo web, é a diferença entre rodar no celular do Ginzu e travar — mapa grande com simulação local.
- **Dimensão como portão**: área nova com regra e recurso exclusivos, acessada por ritual (portal). No Reino Minado, camada profunda/mina com regra própria; no BuddyPoke, sala secreta com minigame exclusivo.
- **Mundo persistente que guarda história**: base que fica, placa que fica. Em jogo social, lugar compartilhado que acumula memória segura jogador por anos.

## O que não copiar

- **Começo sem ensino nenhum**: Minecraft sobreviveu porque virou fenômeno e todo mundo aprende por vídeo/amigo. Jogo novo sem tutorial perde o jogador nos primeiros 5 minutos — avanço e receita descoberta são o mínimo.
- **Grind de farm como fim de jogo**: farm infinita aposenta economia, exploração e desafio. Se tudo vira infinito, nada vale — teto, custo de manutenção ou diminishing return.
- **Duas implementações do mesmo jogo** (Java × Bedrock): divide comunidade, tutorial e mod. Uma base web que roda em tudo é a vantagem do Ginzu; não jogar fora.
- **Redstone ilegível pra iniciante**: sistema profundo sem rampa vira clube fechado. Peça simples precisa de primeiro uso óbvio (botão → porta) antes da porta lógica.
- **Inventário como trabalho**: gerenciar baú por horas é fricção que o jogo nunca resolveu direito. Busca, empilhar e organizar são feature, não luxo.
- **Morte que apaga horas** em jogo casual: dropar tudo funciona no Minecraft pelo apego ao mundo; em jogo de sessão curta, punição assim só faz fechar a aba.
- **Atualização que quebra mundo/mod antigo** sem migração: seed e modpack presos à versão são dívida. Versionar dado e migrar save desde cedo.

## Relação com as outras referências

- **Skyrim**: os dois viraram plataforma por modding e mundo que reage; Skyrim autoral e narrativo, Minecraft procedural e silencioso. Ver `skyrim.md`.
- **Stardew Valley**: grade 16×16, dia como relógio, automação que aposenta tarefa e content pack como dado — Minecraft é o primo 3D e infinito.
- **Forager**: nasceu inspirado em Minecraft (e Stardew/Zelda); pegou coletar/construir e tirou a grade 3D.
- **Reino Minado**: grade, seed, avanço como objetivo e luz como segurança são as lições diretas; o freio anti-farm infinita é a correção.

## Fontes

- Vendas acima de 300 milhões em outubro de 2023 e trajetória: https://www.ozonenetwork.news/video-games/minecraft
- Java × Bedrock: plataforma, mod, cross-play e pacote único no PC: https://tech-insider.org/minecraft-java-vs-bedrock-2026/
- Geração de mundo: seed, ruído Perlin, oitavas e 6 parâmetros de bioma: https://minecraft.wiki/w/World_generation#Terrain
- Seed de 64 bits e camadas de geração: https://mcseedview.com/blog/how-minecraft-seeds-work
- Chunk 16×16, altura 384 e 98.304 blocos: https://minecraft.wiki/w/Chunk
- Sobrevivência, primeiro dia, crafting e tiers: https://mmokb.com/minecraft-beginner-guide-2026/
- Progressão completa: encantamento nível 30, Nether e End: https://www.gamerguidebook.com/game/minecraft/guide/walkthrough
- Redstone Turing-completa, limites e CHUNGUS 2: https://minebuildr.com/blog/how-far-can-minecraft-redstone-go-insane-machines
- Portas lógicas e computador em redstone vanilla: https://housingbasics.com/gaming/game-development/how-to-build-a-computer-on-minecraft
- Avanços: 127 em 5 abas, árvore sem trava e toast: https://minecraft.wiki/w/Advancements
- End Poem de Julian Gough, único texto narrativo: https://en.wikipedia.org/wiki/End_Poem
- Datapack × plugin × mod e escada de abertura: https://mc-node.net/blog/en/datapacks-vs-mods-vs-plugins/
- Textura 16×16: silhueta, paleta, contorno e luz do canto superior esquerdo: https://funnelslayer.com/skills/s/smile-minecraft/mc-asset/minecraft-pixel-art
- Shader da comunidade via Iris/OptiFine e iluminação dinâmica: https://modrinth.com/project/F03D4KFh
