# Vampire Survivors — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-26. Análise a partir de fontes públicas (Steam, wiki, entrevistas do Luca Galante/poncle e análises de design); nada aqui é cópia de arte, texto ou assets do jogo.

## O jogo em uma frase

Vampire Survivors (poncle, Luca Galante; itch.io grátis em março/2021, Steam em dezembro/2021, 1.0 em outubro/2022) inventou o gênero "bullet heaven": você só se move, as armas atacam sozinhas, a horda cresce por 30 minutos e a sua build vira uma máquina de limpar a tela — até a Morte vir encerrar a run.

## Pilar de design

- **Um verbo só**: mover. Sem mirar, sem atacar, sem botão de habilidade. Toda a decisão migra pra posicionamento (kiting, furar a horda pra pegar gema) e pra escolha de upgrade. Fricção zero, jogável com um dedo.
- **Fantasia de poder em escada**: você começa frágil, com um chicote, e termina apagando centenas de monstros por segundo. O poder não sobe em rampa, sobe em degraus — nível de arma, limiar de stat e, acima de tudo, evolução.
- **Relógio como chefe final**: a run tem 30 minutos e acaba porque a Morte aparece, não porque você "venceu o mapa". Sobreviver o tempo inteiro É a vitória; o relógio garante começo, meio e fim sem precisar de campanha.
- **Conhecimento como progressão**: saber qual passiva evolui qual arma é poder que fica no jogador entre runs. A tela de coleção ensina metade, a outra metade se descobre jogando.
- **Barato e honesto**: nasceu grátis no navegador, custou US$ 2,99 e hoje US$ 4,99, sem microtransação. O preço virou parte da identidade e da confiança.

## Mecânicas centrais

1. **Auto-ataque + movimento**: cada arma dispara sozinha no seu cooldown e padrão (chicote pra frente, machado em arco, Bíblia orbitando, alho como aura). Inimigo só anda na sua direção e encosta; não há padrão de ataque pra decorar, a pressão é quantidade.
2. **Gemas de XP e escolha de 3**: matar dropa gema, andar por cima coleta, encher a barra pausa o jogo e oferece 3 opções (4ª com sorte alta) sorteadas com peso de um pool: arma nova, nível de arma ou passiva. A pausa transforma cada nível numa decisão calma no meio do caos.
3. **Slots como compromisso**: 6 armas + 6 passivas, no máximo. Slot cheio fecha a porta pra item novo, então cada escolha depois da quinta é abrir mão de outra. A build nasce da escassez de espaço, não da abundância.
4. **Evolução arma + passiva**: arma no nível máximo (8) + passiva parceira no inventário + abrir baú de chefe = forma evoluída, muito mais forte (Chicote + Coração Oco vira Lágrima Sangrenta). É o maior salto de dano do jogo e o objetivo secreto de toda run.
5. **Sinergia de stats**: passivas multiplicam tudo (Tom Vazio corta cooldown, Espinafre sobe dano, Candelabro sobe área, Duplicador soma projétil). A mesma arma muda de cara conforme o ecossistema de passivas ao redor.
6. **Dificuldade pelo relógio**: spawn, vida e tipo de inimigo escalam por minuto, com eventos em minutos fixos (horda em anel, chefe com baú, onda densa). Aos 30:00 a Morte encerra. Modos Hyper (mais rápido), Hurry (relógio comprimido) e Endless (sem fim) reaproveitam a mesma tabela.
7. **Meta-progressão em camadas**: ouro da run compra Power-Ups permanentes (dano, ímã, sorte, reroll/skip/banish) com preço que sobe a cada compra da loja inteira; conquistas destravam personagens, armas, fases e arcanas; arcanas são um segundo modificador de build escolhido na run; ovos dourados são o ralo infinito de ouro pra quem já zerou tudo. Morrer no minuto 12 ainda deposita algo permanente.
8. **Personagem = arma inicial + passiva**: dezenas de personagens baratos de fazer, cada um muda o começo e o teto da build. Segredos e personagens escondidos viram caça ao tesouro da comunidade.

## Essência técnica

- **Origem web**: prototipado numa tarde, inspirado no auto-shooter mobile Magic Survival, feito em HTML5 com Phaser e sprite pack gótico comprado; lançado grátis no itch.io e divulgado no Discord do Phaser. Ficou em Phaser até a versão 1.5 e migrou pra Unity na 1.6 (2023), quando performance e console pediram.
- **Entidade barata**: inimigo é sprite simples andando em linha reta, teto de ~300 vivos, vida calculada na hora do spawn por fórmula (base × fase × minuto × maldição × nível). O orçamento vai pra quantidade e efeito, não pra IA.
- **Tudo é tabela**: arma, passiva, inimigo, fase e arcana são linhas de dados (dano, cooldown, área, peso no sorteio), não código sob medida. Balancear e adicionar conteúdo é editar número, e foi assim que um dev solo encheu o jogo.
- **Juice de cassino**: Galante programava caça-níquel; a abertura de baú copia o ritmo de antecipação e fanfarra da slot machine, sem dinheiro real. Número de dano, gema voando pro ímã e tela lotada fazem o resto.
- **Arte e UI simples**: pixel art crua, HUD mínimo (vida, XP, tempo, ouro), escolha de upgrade como cerimônia pausada. A tela bagunçada virou identidade, não defeito.

## O que aproveitar nos jogos do Ginzu

- Um verbo só + decisão na escolha: perfeito pra web/celular, fricção zero, igual ao que o Reino Minado faz com escavar e bandeirar.
- Escolha de 3 pausando o jogo: o tesouro do Reino Minado já usa isso; o peso do sorteio e a sinergia com o que você já tem são o refinamento a roubar.
- Evolução por par (arma + passiva): receita escondida que recompensa conhecimento entre runs; combina com a Pesquisa que desbloqueia tesouro novo.
- Slots escassos forçando compromisso: limite de bandeira e de construção fazem o mesmo papel.
- Dificuldade por relógio com evento em minuto fixo: chefe do Infinito em marco de tiles é primo disso.
- Meta em camadas (moeda permanente, conquista que destrava função, ralo infinito): selos e Pesquisa do Reino Minado seguem a mesma escada; ovo dourado é o modelo de "o que fazer depois de zerar a árvore".
- Tudo como tabela de dados: arma, inimigo e upgrade como linha editável acelera balancear sem reescrever lógica.
- Protótipo web grátis primeiro, engine maior depois se precisar: exatamente o caminho itch.io → Steam que ele fez.

## Cuidados (o que as críticas apontam)

- RNG pode negar a evolução e arruinar a run; reroll/banish existem pra mitigar, mas são desbloqueio tardio.
- Depois que a build fecha, os últimos minutos viram piloto automático: poder demais mata a tensão.
- Visual poluído cansa e esconde o personagem; legibilidade precisa de teto de efeito.
- O gênero saturou de clones: copiar a fórmula sem um tempero próprio (o 3D do Megabonk, por exemplo) some no meio da multidão.
- Meta longa demais vira grind: loja completa custa dezenas de milhões de ouro, e ovo infinito é piada interna, não objetivo pra todo mundo.

## Relação com as outras referências

- **Megabonk** é o filho em 3D: mesmo auto-ataque e escolha de upgrade, mas o movimento e o terreno viram a mecânica, e quests substituem parte da meta.
- **Reino Minado**: escolha pausada de tesouro, slots escassos, meta em selos e chefe por marco bebem da mesma fonte, com dedução de campo minado no lugar do kiting.

## Design visual e estética: como os sprites são feitos

O visual do Vampire Survivors nasceu de um pacote de sprites comprado, não de uma direção de arte planejada — e virou identidade justamente porque o jogo abraçou o pacote em vez de disfarçá-lo. É a referência mais honesta de "arte barata que funciona" pro Ginzu: silhueta forte, contorno grosso, chão apagado e efeito moderno por cima.

### Quem fez: pacote comprado, depois artistas no mesmo estilo

- Luca Galante prototipou com gráficos de exemplo e trocou pelos sprites de um **pacote de assets inspirado em Castlevania** que ele tinha comprado anos antes e reusava em protótipos; ao ver o resultado, se apaixonou pelo visual e o tema inteiro do jogo nasceu daí. Ele conta que gastou cerca de **£1.100 em assets no total, entre ilustrações e sons** ([PC Gamer](https://www.pcgamer.com/vampire-survivors-creator-didnt-have-a-vision-when-he-started-making-the-game-that-allowed-him-to-quit-his-job/), [NME](https://www.nme.com/features/vampire-survivors-creator-luca-galante-talks-quitting-his-job-to-fulfil-his-promise-3153107)).
- O método de conteúdo era visual primeiro: **pegar um sprite aleatório do pacote, dar um nome aleatório e inventar o que ele faz**. É por isso que o jogo é cheio de coisa que não faz sentido temático (alho, Bíblia, água benta como arma) — o sprite mandava, a mecânica obedecia.
- Quando parte do público achou alguns sprites perto demais de Castlevania, Galante contratou artistas pra **substituir os mais parecidos imitando o estilo do pacote** — que, nas palavras dele, difere de Castlevania por usar mais cores e um **contorno bem grosso** ([PC Gamer](https://www.pcgamer.com/vampire-survivors-didnt-rip-off-castlevania-sprites-after-all/)). Lição dupla: pacote comprado acelera, mas semelhança com obra famosa cobra retrabalho depois.

### Tamanhos: sprite pequeno no mundo, ícone grande na UI

- Não há uma grade única rígida documentada oficialmente; uma análise da biblioteca de assets ([Game Design Lab](https://teemo.dev/game-design/vampire-survivors/systems/visual-style-and-art-direction/)) mostra sprites de mundo variando de **16×16 até ~128 px** conforme o tamanho do bicho, enquanto ícones de UI são grandes (**176×176 ou 192×192**) e o retrato de seleção usa moldura fixa de 228×228. As quatro armas iniciais compartilham a mesma tela de 16×16: lidas como conjunto porque peso de linha e profundidade de paleta não variam entre elas.
- A coesão de um elenco que começou como pacote de terceiros vem de segurar duas constantes em tudo que entrou depois: **resolução na mesma faixa e perspectiva fixa** (vista de cima levemente inclinada). DLC novo pode ser mais detalhado, mas não muda a grade nem a regra de sombreamento chapado — por isso não parece estrangeiro ao lado do sprite de 2021.

### Paleta, contorno e silhueta sob multidão

- Cada fase tem um **tom dominante dessaturado** (floresta verde-terra, biblioteca quente de interior, planta industrial cinza) e o chão é textura repetitiva de baixo contraste de propósito: o orçamento de contraste vai todo pro primeiro plano.
- Por cima desse fundo apagado, poucas cores saturadas com **significado fixo**: gema azul/verde/vermelha escala de XP, amarelo é ouro, projétil inimigo é magenta ou laranja de fogo, frango assado cura pela silhueta (não precisa de cor). Número de dano é branco com contorno escuro; crítico vermelho, cura verde, XP amarelo — a cor se lê antes do dígito.
- Inimigo se diferencia por **silhueta e eixo corporal**: morcego é forma pequena batendo asa, esqueleto e zumbi são humanoides eretos, lobisomem é quadrúpede. Com dezenas na tela, triagem de ameaça é por contorno, não por detalhe. Variante mais forte é muitas vezes o **mesmo sprite recolorido** (morcego de olho vermelho) ou **reescalado** (versão gigante do mob comum é o sprite ampliado) — dificuldade nova sem arte nova.
- O personagem do jogador tem contorno próprio que a tela não desenha por cima, com opção de engrossar nas configurações; no co-op, **cada jogador tem cor de contorno própria**. É exatamente o problema do BuddyPoke Party com vários avatares na tela, resolvido com outline colorido em vez de seta ou nome gigante.

### Animação rasa, VFX moderno por cima

- Animação de sprite é deliberadamente rasa: inimigo flutua, desliza ou balança em vez de ciclo de andar completo; o chicote é **um frame que aparece e some** no cooldown, sem antecipação nem recuperação desenhadas. Com centenas de objetos, animação rica por instância viraria ruído — e custaria CPU que o jogo prefere gastar em quantidade.
- A camada que quebra o pixel chapado é o **efeito com blend aditivo**: faísca, explosão e raio somam luz e clareiam pro branco ao sobrepor, lendo como "luz" contra o elenco fosco. Área de efeito mantém fronteira legível: a Bíblia orbita como livros discretos girando, o alho é um círculo translúcido chapado — o raio de dano se vê, não se adivinha.
- HUD mínimo de cinco informações (tempo, ouro, nível/XP, vida, itens), com a **vida como barrinha embaixo do próprio sprite**, onde o olho já está, em vez de no canto. Toggles de acessibilidade visual são independentes: desligar flash, tremor de tela, sangue, números de dano, trocar fonte pixel por fonte legível.

### Regras práticas pra pegar (multidão legível)

1. **Pacote de asset é protótipo legítimo, com duas condições**: licença conferida e distância visual de obra famosa. Se o sprite lembra demais um jogo conhecido, troque antes de lançar, não depois da polêmica.
2. **Sprite manda, mecânica obedece (com moderação)**: olhar o que você já tem desenhado e inventar função pra ele enche conteúdo rápido — vale pra tesouro do Reino Minado e carta do Halloween Brasileiro.
3. **Chão apagado, primeiro plano saturado**: textura de fundo dessaturada e repetitiva; cor forte só no que interage, coleta ou machuca.
4. **Cor com significado fixo no jogo inteiro**: recompensa, perigo, cura e XP sempre nas mesmas cores, em todo bioma. Não gaste essas cores em decoração.
5. **Silhueta por comportamento**: forma do bicho entrega como ele se move e ameaça (voa, anda ereto, corre de quatro) antes de qualquer detalhe.
6. **Variante barata = recolorir ou reescalar**: nível de inimigo por cor (o Reino Minado já faz) e chefe como versão gigante do mob comum.
7. **Contorno colorido por jogador** no multiplayer (BuddyPoke), com opção de engrossar; vida embaixo do sprite, não no canto da tela.
8. **Animação rasa + VFX aditivo com teto**: 1–2 frames e balanço pra multidão, luz aditiva só no efeito, e toggle pra desligar flash/tremor/número.

### O que não copiar

- A poluição visual do fim de run: efeito demais esconde o personagem e cansa; legibilidade precisa de teto de efeito, não só de toggle.
- Depender só de cor pra hierarquia de gema/item, sem forma alternativa — quem não distingue as cores perde a informação. Forma + cor sempre que der.
- Tileset genérico de RPG Maker no fundo (o próprio Galante queria trocar o dele): chão sem identidade entrega o pacote comprado.

## Narrativa, missões e mundo

Vampire Survivors é descrito como jogo sem história, mas o certo é: história **inteiramente opcional, colecionável e ausente das primeiras horas**. Não há cutscene, árvore de diálogo nem códice no jogo base; o enredo é a última coisa que o jogo entrega, e chega como loot ([análise narrativa](https://teemo.dev/game-design/vampire-survivors/systems/narrative-theme-and-worldbuilding/)).

### A história dentro do jogo

- **Premissa (uma frase, na página da loja)**: Itália rural, 2021; o feiticeiro **Bisconte Draculó** trouxe fome e sofrimento, e você é da família **Belpaese**, enviada pra acabar com isso. É só isso de setup — o resto é nome de arma, nome de fase e relíquia.
- **Arco**: caçar o vampiro por floresta amaldiçoada, biblioteca assombrada, fábrica de laticínios abandonada, torre e capela de outro mundo. Em cada fase principal há um **caixão guardado** que todo mundo espera ser do vampiro — e dentro sempre tem um aliado jogável novo. A piada estrutural do jogo é que **não há vampiro nenhum na história base**: o título é meia-mentira assumida, e o próprio Galante brinca com isso.
- **Final (spoiler leve)**: coletando todas as relíquias das fases, abre a fase secreta Eudaimonia Machine e o encontro com **The Directer**, entidade de máscaras douradas e mãos flutuantes que pergunta, em essência, por que você continua lutando se não existe vampiro. Depois de visitas repetidas e duas relíquias específicas, ela vira o chefe final de verdade; vencer rola os créditos e destrava a arma Greatest Jubilee. O "final" é uma celebração do loop, não uma resolução de enredo.

### Construção de narrativa: como é contada

- **Quatro canais opt-in, nenhum interrompe**: legenda de uma frase por fase na tela de seleção; uma linha de flavor por relíquia ao pegar; nome de personagem/arma/item; e o encontro mudo com a Directer. Quem só quer jogar nunca lê nada; quem quer lore coleciona.
- **Nome como documentação**: arma se chama como relíquia gótica (chicote, machado, cruz, Bíblia, alho) e quem já viu Castlevania sabe o arco do machado e a órbita da Bíblia antes do tooltip. Passiva se chama como piada de despensa italiana (Espinafre, Pummarola, Candelabrador): no painel de level-up, o jogador separa "o que atira" de "o que multiplica" só pelo registro do nome. Ficção fazendo trabalho de interface.
- **Relíquia é lore + upgrade de UI no mesmo pickup**: Ars Gouda destrava o bestiário, Milky Way Map liga o mapa de pausa, Yellow Sign revela itens escondidos em todas as fases, Great Gospel destrava Limit Break. Worldbuilding nunca é imposto sobre o ritmo; é o recibo de uma melhoria de interface.
- **Estrutura**: cíclica (run de 30 minutos que sempre termina na Morte) com narrativa trancada atrás de exploração, não de tempo ou nível. Poder destrava por nível e ouro; história destrava por **onde você andou**. O modo história prometido no Early Access foi trocado por Endless, com a piada de que "narrativa ambiental e dicas sutis" eram o caminho; capítulos narrativos (Adventures) só chegaram quase dois anos depois, assumidamente como desculpa pra recomeçar depois de desbloquear tudo. História aqui é instrumento de retenção pós-conclusão, não gancho inicial.
- Quem narra: ninguém. O jogador é um membro descartável de um clã; personagem novo é stat + arma inicial, sem arco próprio. O silêncio sobre por que você ataca sozinho nunca é explicado — é a física do mundo, e a loja vende isso como "você é o bullet hell".

### Construção de missões: objetivo sem quest log

- Não há missão dada; há **lista de desbloqueio como quest log disfarçado**: sobreviva X minutos, chegue ao nível 20/40/60/80 pra abrir a próxima fase, mate milhares de um tipo de inimigo, evolua tal arma, abra o caixão guardado, ache a relíquia escondida na fase. A tela de Unlocks mostra a condição e o prêmio; completar deposita personagem, arma, fase ou regra nova.
- **Apresentação e rastreamento**: objetivo aparece como conquista/desbloqueio com condição escrita em uma linha; dentro da run, o relógio é o marcador (eventos em minutos fixos, chefe aos 25:00, Morte aos 30:00). Sem seta de quest: caixão e relíquia são marcados no mapa quando você tem o item que os revela — o marcador também é recompensa colecionável.
- **Recompensa e falha**: recompensa é sempre função nova (personagem, modo Hyper/Hurry/Inverse/Endless, sistema), não só número. Falhar a run não perde nada permanente: ouro e desbloqueio parcial ficam. A única "missão que muda o mundo" é a cadeia de relíquias: Yellow Sign faz itens escondidos aparecerem em todas as fases, e a Directer só vira lutável depois de três conversas — o mundo muda porque você colecionou as chaves certas, não porque um NPC mandou.

### Construção de mundo

- **Geografia em fragmentos**: não é um mapa contínuo, é uma cadeia de fases ligadas por condição de desbloqueio — floresta, biblioteca, fábrica, torre, capela — lendo como saída da natureza selvagem pra civilização e pro núcleo da fé, com a horda atrás em todo lugar. Cada fase é tabela de spawn + uma frase de legenda + uma relíquia escondida; o "bioma" é paleta, inimigo e item da fase.
- **Facções** são implícitas: família Belpaese e aliados de caixão de um lado, mortos-vivos e entidades cósmicas do outro, sem diplomacia nem reputação. Lore profundo mora em nome de arcana, descrição de item e código secreto digitado no menu (spells que destravam conteúdo) — segredo como camada opcional que a comunidade caça e documenta.
- O mundo reage pouco ao jogador dentro da run (a horda escala pelo relógio, não por escolha), mas reage entre runs: cada relíquia liga um sistema novo em todas as fases. Exploração é andar até a borda do mapa atrás de caixão, parede quebrável e pickup fixo, não conversar com o mundo.

### O que pegar pros projetos do Ginzu (e o que não copiar)

- **Premissa de uma frase + nome que ensina**: no Reino Minado e no Halloween Brasileiro, nome de tesouro/carta no registro certo (relíquia séria vs item piada) já separa função antes da descrição.
- **Desbloqueio como quest log**: lista de condições com prêmio-função (personagem, modo, sistema) em vez de missão com NPC — combina com selos/Pesquisa do Reino Minado e com cosmético do BuddyPoke.
- **Lore como recibo de upgrade de UI**: item que liga mapa, bestiário ou marcador de segredo carrega a frase de mundo junto; narrativa nunca cobra pedágio do ritmo.
- **História atrás de exploração, não de cutscene**: caixão guardado, relíquia escondida e chefe secreto pra quem fuçou o mapa — segredo opcional que não trava quem só quer jogar.
- **Piada estrutural assumida** (caçar o vampiro que não existe) só funciona se o loop segurar sozinho; não copiar o silêncio total em jogo que precisa ensinar regra complexa, nem esconder objetivo essencial atrás de código secreto que só wiki resolve.

## Fontes

- Entrevista e bastidores (Game Developer): https://www.gamedeveloper.com/design/vampire-survivors-development-sounds-like-an-open-source-fueled-fever-dream
- Origem e clones (GamesRadar/Edge): https://www.gamesradar.com/games/action/vampire-survivors-kicked-off-a-game-development-gold-rush-but-has-a-legitimately-new-genre-emerged-between-the-cash-ins/
- Phaser como engine original: https://phaser.io/news/2024/02/vampire-survivors-space-54
- Análise de sistemas e progressão: https://teemo.dev/game-design/vampire-survivors/systems/progression-systems/
- Análise de design do loop: https://datafield.dev/video-game-design/part-08/chapter-35/case-study-01.html
- Pacote de assets e custo (PC Gamer): https://www.pcgamer.com/vampire-survivors-creator-didnt-have-a-vision-when-he-started-making-the-game-that-allowed-him-to-quit-his-job/
- Sprites parecidos demais e contorno grosso (PC Gamer): https://www.pcgamer.com/vampire-survivors-didnt-rip-off-castlevania-sprites-after-all/
- Entrevista com Luca Galante (NME): https://www.nme.com/features/vampire-survivors-creator-luca-galante-talks-quitting-his-job-to-fulfil-his-promise-3153107
- Estilo visual e tamanhos de sprite (Game Design Lab): https://teemo.dev/game-design/vampire-survivors/systems/visual-style-and-art-direction/
- Narrativa, tema e mundo (Game Design Lab): https://teemo.dev/game-design/vampire-survivors/systems/narrative-theme-and-worldbuilding/
