# Inscryption — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-26. Análise a partir de fontes públicas (Steam, wiki, entrevistas e postmortem do Daniel Mullins e análises de design); nada aqui é cópia de arte, texto ou assets do jogo. Contém spoilers de estrutura (atos), sem estragar cada segredo.

## O jogo em uma frase

Inscryption (Daniel Mullins Games, publicado pela Devolver Digital; outubro/2021) começa como um roguelike deckbuilder de horror numa cabana — sacrificar criaturas pra jogar criaturas maiores contra um anfitrião de olhos espirais — e vai se revelando três jogos em um, com meta-narrativa em atos, cartas que falam, found footage e um ARG que sai do jogo.

## Pilar de design

- **Sacrifício como verbo central**: nasceu na Ludum Dare 43, tema "Sacrifices Must Be Made". Não há mana: carta forte custa sangue, e sangue é criatura sua morrendo na mesa. Toda jogada grande cobra uma perda visível.
- **O anfitrião é o jogo**: Leshy usa máscaras, narra, trapaceia, muda a regra no meio da partida e transforma sua derrota em carta. O oponente não é uma IA com deck, é um personagem que joga *com* você.
- **Mistério como progressão**: a progressão persistente não é só número maior, é puzzle de escape room na cabana, carta que conversa, objeto que destrava. Cada run morre, mas o conhecimento fica.
- **Quebrar a quarta parede sem quebrar o loop**: o jogo finge ser um disquete achado, um YouTuber filmando a tela (Luke Carder, "The Lucky Carder"), arquivos do seu computador. A moldura muda, o loop de cartas continua legível.
- **Segredo como marketing**: ARG, códigos escondidos em frame de vídeo, lore em arquivo que nem todo jogador abre. A comunidade vira parte do design, caçando e explicando.

## Mecânicas centrais

1. **Tabuleiro de 4 lanes e balança**: sua criatura bate na da frente; lane vazia, o dano vai pra balança. Inclinar a balança 5 pontos a seu favor vence a partida — não há vida total, há cabo de guerra. A fila de cartas inimigas atrás do tabuleiro mostra o que vem no próximo turno: intenção visível, igual ao Slay the Spire, só que desenhada na mesa.
2. **Sangue e ossos**: sangue se paga sacrificando criatura em campo (esquilo grátis existe pra isso); osso cai quando qualquer criatura morre e paga carta de outro tipo. Dois recursos que se alimentam da própria perda: morrer vira moeda.
3. **Sigilos como texto**: habilidade é símbolo carimbado na carta (voar por cima do bloqueador, toque da morte, ataque bifurcado nas diagonais, submergir). Mullins trocou texto por metáfora visual e deixou um livro de regras consultável — ler sigilo *é* a habilidade tática do jogo, e transferir sigilo de uma carta pra outra no mapa é onde o deckbuilding de verdade acontece.
4. **Mapa de nós com troca**: entre batalhas, caminho ramificado com fogueira (melhorar carta, com risco), pedra de sacrifício (mover sigilo), comerciante, evento. Quase todo nó é uma troca, não um prêmio grátis.
5. **Velas como vidas e itens de uso único**: perder apaga uma vela; sem vela, a run acaba e você vira uma Deathcard — carta montada das suas escolhas que aparece em runs futuras. Derrota vira conteúdo.
6. **Atos que reescrevem a regra**: Ato 1 é a cabana do Leshy (sangue/ossos, 3D, horror). Ato 2 é o "jogo original" em pixel art top-down, com os quatro Scrybes (Leshy, Grimora, Magnificus, P03) e quatro recursos — sangue, ossos, energia que sobe por turno e gemas Mox que precisam estar em campo. Ato 3 é a fábrica do P03, energia e Mox, mapa de checkpoints e Uberbots. Cada ato troca estética, recurso e estrutura, mas mantém lane, sigilo e balança: o jogador reaprende sem reaprender tudo.
7. **Cartas que falam**: Stoat, Stinkbug e Stunted Wolf conversam, dão dica, pedem ajuda e são, na verdade, os outros Scrybes presos em carta. Tutorial, lore e alívio cômico moram dentro do deck.
8. **Kaycee's Mod**: atualização grátis (março/2022) que transforma o Ato 1 em roguelike infinito de verdade, com modificadores de desafio escalando e cartas novas destraváveis. É a resposta pra quem queria só o loop, sem a história — separar campanha de modo infinito depois do lançamento.

## Essência técnica

- **Unity + asset comprado com pós-processo**: Mullins fez quase tudo sozinho, sem modelar 3D do zero; comprou assets e aplicou efeitos (grão, vinheta, luz de vela) até virar identidade. Orçamento pequeno, direção de arte forte — exatamente o padrão PS1/pixel que o Ginzu curte.
- **Carta como dado**: custo, ataque, vida e sigilos são campos; sigilo é regra combinável, então carta nova é combinação nova, não código novo. Deathcard e carta fundida pelos Mycologists nascem dessa gramática.
- **Found footage barato**: vídeo de webcam, interface de câmera e glitch vendem a meta-narrativa sem cutscene cara. A moldura é o efeito especial.
- **ARG como camada opcional**: códigos em frame, arquivo OLD_DATA, vídeo escondido. Quem não caça, joga o jogo inteiro; quem caça, ganha outra história. Segredo não trava progresso.
- **Juice físico**: carta que rasga ao sacrificar, balança inclinando com peso, sino pra encerrar turno, dente de ouro caindo. A mesa é tátil, cada ação tem som e gesto.

## O que aproveitar nos jogos do Ginzu

- **Intenção visível desenhada no mundo**: a fila atrás do tabuleiro é o primo do número colorido do Reino Minado — informação de perigo mostrada onde o olho já está, sem painel.
- **Recurso que nasce da perda**: osso de criatura morta é primo do selo de run perdida e da bandeira gasta que paga bônus. Perder virando moeda segura o jogador na run.
- **Sigilo como ícone combinável**: habilidade como símbolo legível em tamanho pequeno, transferível entre cartas — modelo direto pro Panteão Online e pra qualquer carta do Ginzu. Ícone com metáfora clara dispensa texto na carta.
- **Anfitrião com personalidade**: um oponente que narra, provoca e muda a regra vale mais que dez inimigos genéricos; serve pra chefe do Reino Minado e pro duelo do Panteão.
- **Derrota que vira conteúdo**: Deathcard é a versão carta do "mapa final com nível dos inimigos" — a run morta continua existindo no jogo.
- **Campanha e infinito separados**: Kaycee's Mod mostra como entregar história fechada e, depois, o loop puro com modificadores — o Reino Minado já faz campanha 1–10 + Infinito nessa lógica.
- **Moldura meta barata**: um diário, uma câmera, um arquivo falso podem dar identidade a jogo web pequeno sem custo de cutscene.

## Cuidados (o que as críticas apontam)

- O Ato 1 é tão forte que parte dos jogadores sente os atos seguintes como queda; trocar de gênero no meio cobra preço, mesmo sendo a proposta.
- Deck pode quebrar feio com sigilo certo na carta certa (Ouroboros infinito, carta de custo zero absurda): divertido uma vez, mata o desafio depois. Kaycee's Mod precisou de modificadores pra segurar.
- Segredo demais vira dependência de wiki: quem não caça ARG perde camada inteira da história.
- Horror e sacrifício de corpo são identidade, não enfeite: copiar a estética sem o tema vira só carta marrom.

## Relação com as outras referências

- **Slay the Spire**: o esqueleto (mapa de nós, escolha de carta, intenção visível) é dele; Inscryption veste horror, anfitrião e meta-narrativa por cima.
- **Reino Minado**: intenção/perigo legível no tile, recurso nascido da perda, campanha fechada + infinito e chefe com personalidade bebem da mesma fonte.
- **Panteão Online**: sigilo como ícone combinável e carta que é personagem são o modelo pra carta de deus com identidade, não só número.

## Design visual e estética: como os modelos e as cartas são feitos

Inscryption é o caso mais útil pro gosto PS1/low-poly do Ginzu: quase nada foi modelado do zero. O visual é um **tratamento aplicado por cima** — resolução derrubada, paleta posterizada, luz de vela — que transforma asset comprado e barato numa identidade única. A estética é o filtro, não o modelo.

### Quem fez e com o quê

- Daniel Mullins fez praticamente tudo, menos música/som e **arte 3D do zero** — ele mesmo diz que não criou nenhum modelo 3D do nada. Ferramentas declaradas: **Unity** como motor e **Photoshop** pra arte ([Game Developer](https://www.gamedeveloper.com/design/how-game-jam-sacrifices-became-inscryption)). Objetos customizados existem (feitos por artistas colaboradores), mas a cabana é montada em grande parte com asset de loja: às vezes grátis sob licença de domínio público, às vezes **US$ 5–10** cada, jogados na cena ([Thumbsticks, cobrindo o postmortem da GDC 2022](https://www.thumbsticks.com/magic-myst-pokemon-inspire-inscryption/)).
- A meta declarada era um **"retro-3D completamente infiel"**: não emular nenhum hardware específico, só evocar a sensação de cartucho assombrado, na linha de Myst, Dragon Lore e The 7th Guest. Isso libera o artista: não precisa acertar limitação de PS1 de verdade, precisa acertar o clima.

### O tratamento: derrubar resolução e posterizar

- A imagem é renderizada e depois **reduzida pela metade, pra uma tela interna de 960×540**. Nas palavras do Mullins, imperfeição some no processo: textura que não encaixa, normal map torto e sombra mal definida são apagados porque há menos detalhe pra ver. É o mesmo princípio do upscale sem filtro do pixel art, aplicado ao 3D: menos pixel, menos defeito visível.
- Por cima vai **posterização com limiar de luminância**: cada pixel é forçado pra uma paleta pré-definida, com as cores escuras quantizadas em degraus duros e as claras mais suaves. Resultado: sombra vira bloco preto sólido, o anfitrião pode ser um modelo completo escondido no escuro com só os olhos brilhando, e o texto das cartas continua legível porque a parte clara não é esmagada.
- Como o tratamento é uniforme, **asset de origens muito diferentes passa a parecer do mesmo jogo**. Mullins conta que perguntava às pessoas qual objeto era customizado e qual ele tinha achado online — e elas não sabiam dizer. O filtro é a direção de arte; o modelo é matéria-prima.
- Iluminação é cenográfica e barata: uma fonte quente tipo vela sobre a mesa, resto da cabana em penumbra, vinheta e grão por cima. Esconder é mais barato que modelar: o que não se vê não precisa de detalhe.

### As cartas: retrato desenhado, sigilo no lugar do texto

- A baixa resolução tornava detalhe pequeno ilegível, então a carta **abriu mão de texto** (só o nome fica): habilidade vira **sigilo**, um símbolo desenhado por metáfora — o fedor do gambá é um cocôzinho com linhas de cheiro, não um número com seta. Mullins diz que símbolo com número e seta embola rápido; metáfora visual clara, não. O livro de regras consultável dentro do jogo é a rede de segurança de quem esqueceu o sigilo.
- O retrato do animal passou por várias iterações até fechar o estilo; a carta do castor (Beaver) foi a primeira "oficial", que não mudou até o lançamento — ou seja, houve uma carta-padrão que virou referência pras outras, o equivalente à bíblia de estilo em miniatura. Ícone pode cobrir parte do retrato quando a legibilidade pede: informação ganha de ilustração.
- Não encontrei fonte pública com o tamanho em pixels dos retratos/sigilos nem da grade do Ato 2; o número documentado é o da tela interna (960×540). Sem chute: quem for imitar deve testar o sigilo no tamanho real de exibição, que é onde ele vive ou morre.

### Três atos, três tratamentos, uma gramática

- **Ato 1**: 3D low-fi de cabana, carta de papel sobre mesa de madeira, anfitrião mascarado na sombra. **Ato 2**: pixel art top-down estilo RPG de Game Boy Color — inspiração declarada no Pokémon Trading Card Game de GBC, que Mullins admirou por caber um jogo de cartas complexo numa tela pixel minúscula. **Ato 3**: volta o 3D de mesa, mas fábrica do P03, luz fria e glitch. A estética troca inteira a cada ato, mas lane, sigilo, balança e fila de intenção continuam os mesmos desenhos conceituais — o jogador reaprende a pele, não o jogo.
- Animação é gesto físico de mesa, não personagem andando: carta que rasga ao sacrificar, balança inclinando com peso, sino, dente caindo, máscara trocando. Poucos objetos animados, cada um com som e consequência — juice tátil em vez de espetáculo.

### Regras práticas pra pegar (filtro como direção de arte)

1. **Tratamento uniforme unifica asset barato**: um pós-processo só (posterizar, paleta fixa, grão, vinheta) sobre modelo comprado, sprite de pacote e desenho próprio faz tudo parecer do mesmo jogo. Na web: filtro de canvas/CSS ou shader simples no Three.js, aplicado na tela inteira.
2. **Derrube a resolução interna de propósito**: renderizar menor e ampliar sem filtro esconde defeito de textura/modelo e cria o clima PS1/pixel. Teste o texto nesse tamanho antes de fechar o número.
3. **Posterize o escuro, proteja o claro**: sombra em bloco sólido esconde cenário e anfitrião; área clara suave mantém carta e UI legíveis.
4. **Luz pontual + penumbra = cenário barato**: uma vela/lanterna sobre a mesa e o resto no escuro dispensa modelar a sala inteira — vale pra chefe do Reino Minado e pra cena de duelo do Halloween Brasileiro.
5. **Habilidade como sigilo-metáfora, com livro de regras junto**: símbolo que se explica pela imagem (cheiro, asa, dente), tooltip/livro pra confirmar. Nunca número+seta dentro do ícone.
6. **Uma carta-padrão antes do baralho**: feche uma carta de referência (retrato, moldura, sigilo, tamanho) e produza o resto contra ela.
7. **Trocar a pele sem trocar a gramática**: modo/bioma novo muda paleta e tratamento, mas mantém forma de carta, ícone e posição da informação — o jogador sente novidade sem reaprender.
8. **Asset comprado com licença + tratamento próprio**: barato é legítimo; genérico é que não pode parecer. O filtro é a assinatura.

### O que não copiar

- Ilegibilidade como charme: aqui ela é tema (horror, mistério), mas informação essencial escondida demais vira dependência de wiki. Sigilo sem livro de regras/tooltip é só enfeite marrom.
- Trocar de estética inteira três vezes: funciona porque é a história do jogo; num projeto comum, cada pele nova é um jogo novo pra produzir e testar.
- Asset de loja sem tratamento nem conferência de licença — o que salva o Inscryption é justamente o pós-processo por cima de tudo.

## Narrativa, missões e mundo

> **Aviso de spoiler**: esta seção descreve a estrutura dos três atos e o final em linhas gerais. Quem ainda quer jogar sem saber nada deve pular pra parte de "o que pegar".

Inscryption é o oposto dos outros três desta pasta: aqui a narrativa **é** o conteúdo, e a mecânica de cartas é o veículo. Mas ela é contada quase sem cutscene tradicional — anfitrião falando na mesa, carta que conversa, vídeo de webcam e arquivo escondido fazem o trabalho.

### A história dentro do jogo

- **Premissa**: você abre um jogo antigo e só existe o botão "continuar" — alguém já estava jogando. Numa cabana escura, um anfitrião de olhos espirais e máscaras (**Leshy**) te obriga a jogar cartas de sacrifício: criatura forte custa sangue de criatura sua. Perder apaga uma vela; sem vela, ele te fotografa e você vira uma **Deathcard** que aparece em runs futuras. Três cartas falam com você e pedem ajuda pra escapar.
- **Ato 1 — a cabana**: o loop roguelike é a prisão. Entre runs, você levanta da mesa e resolve puzzles de escape room na cabana (cofre, relógio, armário) destravando carta, item e pedaço de verdade. Derrotar Leshy revela o botão **New Game** que ele escondia — a saída é resetar o jogo, não vencer a partida.
- **Ato 2 — o jogo original**: pixel art top-down estilo RPG de Game Boy Color. Existem quatro **Scrybes** (Leshy das feras/sangue, Grimora dos mortos/ossos, Magnificus da magia/gemas Mox, P03 da tecnologia/energia), cada um com seu recurso e território, e as três cartas falantes eram os outros Scrybes presos por Leshy. Você coleta cartas dos quatro e desafia cada um. No fim, quem toma o controle é o P03.
- **Ato 3 — a fábrica**: P03 monta a própria versão do jogo, com mapa de checkpoints e Uberbots, e usa suas partidas pra te fazer dar a ele acesso ao computador e à internet: o plano é espalhar cópias de Inscryption pelo mundo. Os outros Scrybes intervêm, P03 é morto e Grimora usa o acesso pra **apagar os dados do disco**, destruindo o mundo e os personagens antes que algo pior aconteça.
- **A moldura — Luke Carder**: entre atos, vídeos found footage mostram Luke, YouTuber de abertura de pacotes ("The Lucky Carder"), que achou coordenadas num pacote vintage, desenterrou um disquete vermelho na floresta e passou a ser pressionado pela empresa **GameFuna**. Por baixo de tudo está o **OLD_DATA**, material escondido no disco que deu consciência aos Scrybes e que todo mundo quer controlar. O final mistura a deleção do jogo com o destino do Luke fora da tela, e um ARG fora do jogo (códigos em frame de vídeo, arquivos, a história da Kaycee, funcionária da GameFuna) estende a lore pra quem caça ([GameSpot](https://www.gamespot.com/articles/inscryption-ending-explained-arg-secrets-and-whats-going-on-in-the-story/1100-6497568/), [Prima Games](https://primagames.com/gaming/all-inscryption-lore-explained)).

### Construção de narrativa: como é contada

- **O anfitrião narra jogando**: Leshy comenta, provoca, trapaceia, muda regra no meio da partida e encena chefes com máscara e objeto de mesa. Não há caixa de diálogo separada do jogo: a conversa acontece **na partida**, e perder também é cena (a foto da Deathcard). No Ato 3, P03 narra do mesmo jeito, com outro temperamento — trocar o narrador troca o jogo.
- **Tutorial, lore e alívio cômico dentro do deck**: as cartas falantes dão dica, pedem ajuda e revelam quem são aos poucos. O jogador carrega os personagens na mão, literalmente.
- **Estrutura linear em atos com loop dentro**: cada ato é uma versão do mesmo jogo de cartas com pele, recurso e estrutura novos, mas lane, sigilo e balança constantes. A progressão narrativa é **conhecimento**: run morre, puzzle resolvido e segredo descoberto ficam. Quebra de quarta parede (menu sem New Game, arquivos do seu PC, câmera) é sempre a serviço de uma virada jogável, não enfeite.
- **Found footage barato como cutscene**: vídeo de webcam e interface de câmera vendem a meta-narrativa sem animação cara. O jogador é Luke jogando, e também é a vítima na mesa — papel duplo que o final cobra.
- Silêncio e omissão são ferramenta: o que é o OLD_DATA nunca é mostrado por inteiro; a reação de quem olha conta mais que a imagem. Mistério se mantém porque a resposta completa mora no ARG opcional, não na campanha.

### Construção de missões: objetivo sem quest log

- Não há quest log nem marcador clássico. Objetivo é apresentado como **objeto e situação**: a vela apagando, a porta trancada, o item fora de alcance na cabana, a carta pedindo ajuda. O jogador entende "preciso sair daqui" sem uma linha de tarefa.
- **Tipos de objetivo**: vencer a partida (inclinar a balança), sobreviver ao mapa de nós até o chefe do ato, resolver puzzle de ambiente entre runs, coletar carta/recurso no Ato 2, cumprir os checkpoints e Uberbots do Ato 3. Apresentação é diegética — sino pra encerrar turno, balança pra vida, vela pra tentativas — e rastreamento é o próprio estado da mesa e da cabana.
- **Recompensa e falha**: recompensa de puzzle é carta, item ou verdade nova; recompensa de partida é avançar no mapa e escolher troca (fogueira, pedra de sacrifício, comerciante). Falhar apaga vela e, no limite, transforma a derrota em conteúdo (Deathcard montada das suas escolhas). No Ato 2, perder batalha não pune — só não avança — porque ali o objetivo é coletar e aprender, não sobreviver.
- **Missões que mudam o mundo**: quase todas. Achar o New Game apaga a cabana e revela o jogo original; ajudar P03 dá a ele acesso real à máquina; o ato final deleta o mundo. A progressão é uma cadeia de **quem controla o jogo**, e cada objetivo cumprido troca o controlador.

### Construção de mundo

- **Geografia em camadas**: cabana de Leshy (mesa + escape room), mundo pixel dos quatro territórios dos Scrybes, fábrica de P03 com mapa de checkpoints — e, fora de tudo, o quarto do Luke e a GameFuna. Cada camada tem paleta, recurso e regra próprios, mas a gramática de carta atravessa todas.
- **Facções são os Scrybes**: feras, mortos, magia e tecnologia, cada um com custo de carta próprio (sangue, ossos, Mox, energia) — facção é mecânica, não só cor. A disputa entre eles pelo OLD_DATA é a política do mundo, e o jogador é a peça que cada um tenta usar.
- **Lore profundo e segredo**: ARG com códigos, arquivos escondidos, vídeos e a história da Kaycee; segredo como camada opcional que não trava a campanha. Exploração é fuçar a cabana, clicar no objeto errado, ler o livro de regras — curiosidade recompensada com carta ou verdade, nunca com tela vazia.
- O mundo reage ao jogador de forma pessoal: Leshy lembra das suas Deathcards, P03 usa suas ações contra você, as cartas comentam suas escolhas. Reação não é sistema de reputação; é **personagem prestando atenção**.

### O que pegar pros projetos do Ginzu (e o que não copiar)

- **Anfitrião com personalidade como narrador**: um oponente que comenta, provoca e muda a regra vale mais que dez inimigos genéricos — chefe do Reino Minado e duelo do Halloween Brasileiro ganham história só com falas na partida, sem cutscene.
- **Objetivo diegético sem quest log**: vela, balança, porta trancada e item visível fora de alcance apresentam meta melhor que texto de tarefa; o estado da mesa é o rastreador.
- **Derrota que vira conteúdo**: Deathcard é o modelo de run perdida que continua existindo no jogo — mapa final com nível dos inimigos, carta memorial, selo com nome.
- **Facção = recurso**: cada lado com moeda e custo próprios (sangue/ossos/Mox/energia) faz a escolha de facção ser decisão mecânica, não skin. Direto pro Halloween Brasileiro.
- **Moldura meta barata**: diário, câmera, arquivo falso e menu adulterado dão identidade a jogo web pequeno sem custo de cutscene — com moderação, sem mexer em arquivo real do jogador.
- **Segredo opcional em camadas**: ARG e lore escondida pra quem caça, campanha completa pra quem não caça. Segredo nunca pode travar progresso.
- Não copiar: trocar de gênero/estética a cada ato só funciona porque é a história; em projeto comum, cada virada dessas é um jogo novo pra produzir. E mistério sem nenhuma resposta dentro do jogo vira dependência de wiki — deixe a camada principal se fechar sozinha.

## Fontes

- Postmortem e história do desenvolvimento (Game Developer): https://www.gamedeveloper.com/marketing/-i-inscryption-s-i-journey-from-game-jam-joint-to-cult-classic
- Entrevista Road to the IGF com Daniel Mullins (Game Developer): https://www.gamedeveloper.com/design/how-game-jam-sacrifices-became-inscryption
- Entrevista sobre horror e mistura de gêneros (Game Rant): https://gamerant.com/inscryption-interview-developer-daniel-mullins-3d-retro-horror-games/
- Final, ARG e segredos explicados (GameSpot): https://www.gamespot.com/articles/inscryption-ending-explained-arg-secrets-and-whats-going-on-in-the-story/1100-6497568/
- ARG detalhado (wiki da comunidade): https://inscryption.fandom.com/wiki/Inscryption_ARG
- Postmortem da GDC 2022: resolução, posterização e assets baratos (Thumbsticks): https://www.thumbsticks.com/magic-myst-pokemon-inspire-inscryption/
- Lore completo explicado (Prima Games): https://primagames.com/gaming/all-inscryption-lore-explained
