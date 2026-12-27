# Forager — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-25: ele ama Forager (mecânicas, idle/mining, abrir terrenos, itens e estilo de arte) e quer o jogo como referência técnica no Games-Repo. Análise a partir de fontes públicas (entrevistas do criador, wiki, reviews); nada aqui é cópia de arte, texto ou assets do jogo.

## O jogo em uma frase

Forager (HopFrog, Mariano Cavallero, GameMaker Studio, 2019) é um idle que você não quer deixar idle: coletar, craftar, construir, comprar terra nova e repetir, com progressão constante e quase nenhum atrito. Inspirado em Stardew Valley, Zelda e Minecraft.

## Pilar de design (palavras do criador)

- "The idle game that you don't want to let sit idle": repetição monótona na medida certa, porque descobrir como automatizar o que era chato é recompensador; e bem quando o tédio chega, algo novo aparece (puzzle, NPC, upgrade).
- Progressão por itens, não por números: "+10% de mineração" é chato; uma picareta nova que faz pedra explodir é divertido. Upgrade bom muda o comportamento, não só a estatística.
- Múltiplas metas alcançáveis ao mesmo tempo + sistemas novos abrindo aos poucos = retenção.

## Mecânicas centrais

1. **Loop de conversão constante**: tudo que você faz (coletar, craftar, matar) dá XP e alimenta outro sistema. Recurso parado é progresso parado.
2. **Comprar terra = comprar conteúdo**: mundo em grade 7x7, 49 ilhas, 5 biomas (grama no centro, deserto, inverno, cemitério, fogo). Cada terra nova custa mais moedas e traz bioma, recurso, inimigo, puzzle, NPC ou segredo novos. Expandir motiva pela aventura, não só pelo poder.
3. **Biomas com identidade**: cada bioma tem recursos, inimigos e visual próprios; a posição dos biomas é fixa, a ordem das ilhas dentro deles é sorteada por partida (semi-procedural).
4. **Recursos renascem rápido**: árvore/pedra/planta voltam em segundos; o mapa fica cheio de coisas pra coletar, e a abundância cresce com o nível para o grind não travar.
5. **Árvore de habilidades em grade**: 4 caminhos (Indústria, Economia, Coleta, Magia), desbloqueio só pelo vizinho já comprado; cada nó abre receita, estrutura ou sistema novo, não só bônus.
6. **Crafting em cadeia**: fornalha → tijolo/lingote → forja → ferramenta/estrutura melhor → material novo. Ferramentas têm tiers com materiais de biomas diferentes.
7. **Automação como recompensa**: mining rods que mineram sozinhas, droids que coletam, itens craftados que se coletam, bancos que geram moeda (e se bufam adjacentes), mercado com estoque rotativo, farol/balista/usina com área de efeito. O objetivo vira montar uma rede de produção.
8. **Adjacência importa**: banco perto de banco rende mais; estruturas de área pedem espaço planejado. Posicionamento é decisão.
9. **Metas de coleção**: museu com 8 pacotes (coleta, mineração, construção, fazenda, culinária, alquimia, armadilhas, arqueologia), feats/conquistas, 49 baús grandes. Sempre há uma lista pra completar.
10. **Conteúdo escondido por terra**: puzzles (pilares, galáxias, relógio, lights out), NPCs com fetch quests engraçadas, obeliscos de bônus temporário, santuários, 4 dungeons com boss e item único, salas secretas.
11. **Energia/vida leves**: comer para manter energia; morrer devolve você ao lugar sem punição pesada. Fricção mínima, ameaça baixa.
12. **Sem tutorial**: a primeira instrução é abrir o menu e fazer uma fornalha; o resto se aprende pelas listas de receitas, árvore e terras. Interface familiar dispensa explicação.

## Essência técnica

- **Engine**: GameMaker Studio 2, escolhido pela velocidade de iteração; projeto majoritariamente solo, nascido em game jam, ~2,5 anos de desenvolvimento.
- **Arte**: pixel art simples, fofa e colorida, silhuetas legíveis, cada bioma com paleta e recursos próprios; charme vem de cor e movimento, não de detalhe.
- **Game feel/juice**: toda ação responde com partícula, som, número, shake e squash; coletar é satisfatório no ato (plin, item voando, contador subindo). Som de mineração pensado para não irritar após horas; variação e camadas.
- **Performance**: mundo denso de objetos renascendo exige pooling e atualização só do que importa; telas de menu/dungeon eram ponto fraco de loading nas versões de console.
- **Estrutura de dados**: grade de terras com conteúdo semi-procedural por bioma; sistemas orientados a listas (receitas, habilidades, pacotes do museu) fáceis de expandir.

## O que aproveitar nos jogos do Ginzu

- Upgrade que muda comportamento (picareta que explode) em vez de +10%.
- Expandir o mapa revelando conteúdo/segredo, não só espaço.
- Várias metas simultâneas visíveis (meta da árvore, coleção, conquista) para nunca faltar "só mais um".
- Automação como prêmio do grind: fila de escavação, droid/mining rod equivalentes, coleta automática.
- Adjacência como decisão de posicionamento (moinho/fazenda, ferraria/quartel, banco/banco).
- Recurso que renasce e abundância que acompanha o progresso.
- Juice em camadas com hierarquia e opção de reduzir.
- Pixel art legível em tamanho pequeno, paleta por bioma.

## Cuidados (o que as reviews criticam)

- Loop pode ficar repetitivo e poluído no fim (segurar botão e esperar timer).
- Combate e IA simples; dungeons rasas.
- Som repetitivo em massa pode irritar; variar pitch e limitar simultâneos.
- Loading/soft-lock em menus nas versões de console: testar telas pesadas no aparelho real.

## Design visual e estética: como os sprites são feitos

### Quem fez e com quê

- **Mariano Cavallero (HopFrog), praticamente solo**, aprendendo código e arte no caminho: ele conta que pegou o GameMaker e fez "muitos protótipos feios" todo dia, 12–14 horas por meses, antes do Forager nascer numa game jam. O jogo é GameMaker Studio 2 — ou seja, sprite 2D desenhado, importado e animado frame a frame dentro do fluxo clássico de sprite do GameMaker, sem esqueleto nem tween de osso.
- **Ferramenta de desenho e tamanho oficial de sprite não são públicos** nas fontes encontradas: não há entrevista dele dizendo "desenho em X, sprite de Y×Y". Então não chute número: o que dá pra afirmar é a leitura visual abaixo. Pra projeto do Ginzu, o tamanho quem define é o tile do Reino Minado, não um número copiado daqui.
- A referência visual declarada do jogo é Stardew Valley + Zelda + Minecraft, e isso aparece no desenho: vista de cima levemente inclinada (three-quarter top-down), ilha quadrada flutuando em água azul chapada, personagem bolinha minúsculo no meio de árvores e máquinas maiores que ele.

### A receita do sprite: HD pixel art limpa, não pixel art retrô

- Não é pixel art de console antigo (16×16 com paleta limitada). É o que catálogos de estilo chamam de **HD pixel art**: sprite desenhado em resolução maior, com **contorno fino e limpo escuro** em volta de personagem, árvore, pedra, máquina e item, **preenchimento chapado** (flat, quase sem sombreamento interno) e cor saturada e clara.
- **Silhueta redonda e fofa**: protagonista é uma bolinha branca de olhinhos, árvore é copa redonda em tronco curto, pedra é montinho cinza, fornalha é caixote com chaminé. Tudo lê pela forma externa antes da cor — de longe, no meio de 50 objetos renascendo, você sabe o que é o quê sem ler nome.
- **Pouca textura interna**: dentro do contorno vai 1 cor base + no máximo um brilho/sombra simples. O detalhe que existe é sinal, não decoração: pontinho brilhante no minério, fruta vermelha na árvore pronta, chama na fornalha ligada. É a mesma regra do Stardew (contorno só no interativo, chão sem contorno), só que aqui **quase tudo é interativo**, então quase tudo tem contorno — e o chão da ilha fica chapado e sem contorno pra não competir.
- **Chão é cor, não desenho**: cada ilha é um quadrado de cor sólida do bioma (verde, areia, neve, cinza escuro, vermelho) cercado de água azul sólida. Sem tile decorado, sem grama desenhada pixel a pixel. Isso é barato de fazer, lê instantaneamente e faz o objeto coletável "pular" da tela. O preço: de perto o chão é vazio — quem enche a tela é a quantidade de objetos, não o cenário.

### Paleta por bioma: a cor é o mapa

- São **5 biomas em posições fixas** na grade 7×7 (grama no centro, deserto a leste, inverno ao norte, cemitério a oeste, fogo ao sul), cada um identificado primeiro pela **cor do chão**: verde vivo, areia, branco neve, cinza escuro, vermelho. Você sabe onde está pela cor antes de ver qualquer recurso.
- Dentro do bioma, recurso e inimigo usam cor que contrasta com aquele chão (fruta e flor no verde, osso e abóbora no cinza, flor de fogo no vermelho). Dungeon de cada bioma puxa a paleta pro roxo escuro brilhante — "lugar perigoso/mágico" comunicado só com cor.
- **Iluminação é chapada e igual pra tudo** (sem sombra direcional de verdade), mas com **bloom/glow forte** por cima: item raro, gema, portal e pickup brilham. O brilho é o marcador de importância — o olho vai primeiro no que reluz. Cuidado: bloom em tudo vira sopa; aqui ele é reservado ao que vale pegar.
- Não há ciclo dia/noite mudando a paleta do mundo como no Stardew: a variação de cor vem de **trocar de bioma**, não de esperar o relógio. Pra jogo de grade do Ginzu isso é ótimo: região nova = paleta nova na mesma geometria de tile.

### Animação e juice: o sprite parado é metade do desenho

- O charme do Forager não está no sprite parado, está em **tudo se mexendo**: item no chão flutua pra cima e pra baixo (floating animation, que dá até pra desligar nas opções escondidas), estrutura balança, texto de ganho sobe, recurso treme ao apanhar e explode em partícula ao quebrar, item coletado voa pro personagem e o contador sobe.
- **Squash e escala como animação barata**: em vez de desenhar muitos frames, o jogo estica/achata o sprite inteiro por código (bater, coletar, nascer recurso). Um sprite só + escala animada = sensação de vida sem folha de animação grande. É a técnica mais copiável pra web/celular: `transform: scale` com curva elástica custa quase nada.
- **Screen shake e screen flash** em impacto importante, com opção de desligar (chegou depois de reclamação de enjoo — lição: juice forte pede botão de reduzir desde o começo, não em patch).
- **Número e ícone flutuante são parte da arte**: "+1 madeira" com ícone do item subindo é feedback, recompensa e tutorial ao mesmo tempo. A UI de coleta não mora num painel; mora no mundo, onde a ação aconteceu.
- O risco, apontado nas reviews: no fim de jogo, com automação total, vira **sobrecarga visual** — partícula, número e brilho em tudo ao mesmo tempo. Juice sem hierarquia cansa e esconde o que importa (inimigo, item raro).

### Interface

- UI no mesmo material fofo do mundo: painel arredondado, ícone grande e colorido do item, número grande, pouquíssimo texto. Receita e árvore de habilidade são grade de ícones — você navega por desenho, não por lista escrita, o que combina com "sem tutorial".
- Barra de energia/vida simples e sempre visível; o resto da informação (custo, receita, progresso de pacote) aparece sob demanda no painel da estrutura. HUD mínimo porque o mundo já grita feedback.
- Ponto fraco conhecido: em celular, parte da UI fica pequena pro toque. Ícone bonito não é alvo de toque — tamanho de botão se testa no aparelho, não no monitor.

### Regras práticas pra pegar (Reino Minado, BuddyPoke, web em geral)

1. **Contorno escuro fino em tudo que é coletável/clicável, chão chapado sem contorno.** No Reino Minado: veio, tesouro, covil e unidade com contorno; tile descoberto limpo por baixo.
2. **Silhueta redonda e exagerada antes de detalhe**: se não lê em preto sólido no tamanho do celular, redesenha a forma, não adiciona pixel.
3. **1 cor base + 1 sinal por objeto** (brilho no minério, fruta na árvore pronta). Detalhe interno é informação, não enfeite.
4. **Bioma/região = cor de chão + 2–3 cores de recurso que contrastam.** Trocar paleta é barato; redesenhar tile é caro.
5. **Animação por escala (squash) e flutuação por código** em vez de folha de frames: um sprite, vida infinita, custo zero de arte nova.
6. **Feedback onde a ação acontece**: ícone + número subindo do tile escavado/coletado, item voando pro contador. Nada de só mudar número no HUD.
7. **Glow/bloom só no raro e importante** (tesouro, gema, item lendário). Se tudo brilha, nada brilha.
8. **Juice com hierarquia e botão de reduzir** (shake, flash, partícula) desde a primeira versão — acessibilidade não é patch.
9. **UI de ícone grande e pouco texto**, mas alvo de toque testado no celular de verdade.
10. **Não copiar**: a saturação máxima em tudo (cansa e achata hierarquia), o chão vazio sem nenhuma variação (no Reino Minado a terra/cerca já resolve melhor) e a sobrecarga de fim de jogo. Forager pode porque o loop é coletar; jogo de dedução precisa de tela calma pra pensar.

## Narrativa, missões e mundo

### A história dentro do jogo (sem spoiler grande: quase não há)

- **Não há enredo principal nem final de história.** Reviews e guias são diretos: fora as questzinhas de NPC, "não existe trama de verdade" e não há um "ending" — o jogo acaba quando você decide que completou o suficiente (ilhas, museu, feats) ou cansa. A premissa é só a situação: um bolinha com picareta numa ilhazinha, e o mundo inteiro à venda em volta.
- O arco que existe é **econômico, não dramático**: começar pobre catando pedra na mão → comprar terra → montar indústria → automatizar tudo → virar o dono do arquipélago. Quem conta essa história é o tamanho da sua base e o número de ilhas suas, não um roteiro.
- O único "personagem" com meta-história é o próprio criador: há uma ilha do Mr. Hopfrog no bioma cemitério com um quiz de trivia impossível de vencer, e a tela inicial traz o retrato pixelado dele com "trabalhei muito nisso, espero que você ame". É assinatura de autor, não lore.

### Construção de narrativa: silêncio + piada curta

- **Sem cutscene, sem narrador, sem texto longo.** NPC fala em caixinha de diálogo curta, geralmente uma piada ou um pedido absurdo (o Fox Man pede 500 cocôs e devolve um tijolo; o velho pede um ovo dourado). A personalidade mora no pedido, não num passado explicado.
- **Estrutura emergente e cíclica**: nada é linear nem ramificado; a "história" de cada partida é a ordem em que você comprou ilhas e o que automatizou primeiro. Dois jogadores contam partidas diferentes sem o jogo ter escrito nenhuma das duas.
- **Narrativa ambiental leve**: dungeon temática por bioma, sala secreta atrás de parede rachada, puzzle de constelação com o desenho esculpido fora da torre. O mundo sugere mistério antigo, mas nunca explica — o segredo recompensa com baú, não com revelação.
- Papel do jogador: **dono, não herói**. Ninguém te escolheu, não há vilão pra derrotar; há terra pra comprar. Isso combina com idle: a fantasia é acumular e otimizar, não salvar o mundo.

### Construção de missões: três camadas, zero quest log

1. **Quest de NPC (fetch em etapas)**: cada NPC tem pedido em 2–3 entregas crescentes (ex.: Druida quer vaga-lumes engarrafados, depois mudas, depois um ovo de dinossauro do bioma fogo). Sem marcador no mapa: você lembra onde o NPC mora porque a ilha dele é o ponto de referência. Recompensa é item forte/único ou baú grande — nunca só moeda.
2. **Pacotes do Museu (coleção)**: 8 bundles (coleta, mineração, construção, fazenda, culinária, alquimia, armadilhas, arqueologia) pedindo quantidades grandes de itens de sistemas diferentes; cada pacote paga um baú, completar todos dá o selo do museu. É o bundle do Stardew em versão idle: meta de longo prazo que obriga a jogar tudo um pouco.
3. **Feats/conquistas e puzzles de ilha**: lista interna de feitos (falar com todo NPC, achar salas secretas, resolver constelação) + um puzzle ou segredo por ilha especial (pilares, sino, lights out, relógio). São missões sem NPC: o mundo apresenta o problema desenhado no chão e a recompensa é baú grande com buff permanente.
- **Sem falha, sem prazo, sem consequência**: quest não expira, NPC não fica bravo, entregar depois é igual a entregar agora. A única exceção conhecida é uma quest perdível do cristal gigante no inverno, que pode ser destruída por automação antes de você falar com o minerador — e os guias tratam isso como defeito, não como design. Lição: em jogo aconchegante, missão perdível por acidente só gera frustração.
- **Missão que muda o mundo**: comprar ilha é a grande mudança (terra nova, bioma novo); completar dungeon/puzzle muda pouco o mundo, muda você (buff permanente). O mundo não reage moralmente a nada.

### Construção de mundo

- **Geografia é uma grade legível**: 7×7 ilhas, biomas em cruz fixa (centro grama, leste deserto, norte inverno, oeste cemitério, sul fogo), ordem interna sorteada por partida. Você sempre sabe "pra que lado fica o perigo" e decide a rota pelo preço da ilha vizinha — exploração guiada por bolso, não por seta.
- **Sem facções nem lore profundo**: cada bioma tem tema, recurso, inimigo e dungeon próprios, mas não há povos, história antiga escrita ou conflito entre regiões. A profundidade é de sistema (receita, automação), não de mundo.
- **O mundo reage produzindo**: recurso renasce em segundos, inimigo nasce à noite, estrutura trabalha sozinha. A reação é econômica — quanto mais você constrói, mais o mundo vira fábrica sua. Segredo (sala escondida, baú, puzzle) é a camada de exploração por cima da grade previsível.

### O que pegar e o que não copiar (narrativa/missões/mundo)

- **Pegar**: NPC com pedido engraçado em etapas e recompensa única (perfeito pra BuddyPoke e pra NPC de ilha no Reino Minado); pacote de coleção como meta longa que mistura sistemas; puzzle desenhado no próprio mapa sem texto; geografia em grade com bioma por direção e cor; assinatura do autor escondida no mundo.
- **Pegar**: ausência de quest log quando o mundo é pequeno e legível — a ilha/NPC é o marcador. Em mapa maior, isso vira se perder: aí precisa de lista simples.
- **Não copiar**: zero história pode deixar jogo sem motivo pra voltar depois que a automação fecha; se o Ginzu quer retenção longa, um fio mínimo (quem é o bolinha, por que comprar terra) ajuda sem custar cutscene. E nada de quest perdível por acidente.

## Fontes

- Entrevista com o criador (Game Developer): https://www.gamedeveloper.com/design/when-grinding-is-fun-i-forager-i-s-compelling-approach-to-idle-game-design
- GameMaker Awards 2020: https://gamemaker.io/en/blog/forager-wins-best-game-award
- Visão geral: https://www.wikiwand.com/en/articles/Forager_(video_game)
- Design visual (HD pixel art, contorno fino, paleta saturada, bloom, vista de cima inclinada): https://www.styledex.games/game/forager
- Criador solo, GameMaker, protótipos e jornada até o lançamento: https://ca-ca-delivery-neat-pheasant.eu-central-1.ca-production.redbullaws.com/ca-en/forager-development-story-interview
- Biomas em grade 7×7, posições e cor de chão de cada um: https://gamerwalkthroughs.com/forager/lands/
- Juice/opções (flutuação, screen shake, flash) e sobrecarga visual no fim: https://toucharcade.com/2020/11/17/forager-mobile-review-ios-controller-support-cloud-saves-performance-iphone-11-ipad-pro/
- Sem trama principal/final, quests de NPC e museu: https://steamcommunity.com/app/751780/reviews/?browsefilter=toprated
- Quests de NPC em etapas, puzzles por ilha e quest perdível do cristal: https://www.trueachievements.com/game/Forager/walkthrough/6
- Pacotes do museu e recompensas: https://Www.Trueachievements.com/a303101/curator-achievement
