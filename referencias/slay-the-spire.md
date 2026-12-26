# Slay the Spire — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-26. Análise a partir de fontes públicas (Steam, wiki, palestras e entrevistas da Mega Crit e análises de design); nada aqui é cópia de arte, texto ou assets do jogo.

## O jogo em uma frase

Slay the Spire (Mega Crit, Casey Yano e Anthony Giovannetti; Early Access em novembro/2017, 1.0 em janeiro/2019) inventou o roguelike deckbuilder moderno: subir uma torre por mapa de nós, montar o deck carta a carta durante a run, ler a intenção exata do inimigo e transformar sinergia em build — o molde que Inscryption, Monster Train e metade do gênero copiaram.

## Pilar de design

- **Informação perfeita, decisão difícil**: o inimigo mostra exatamente o que vai fazer, com número. Perder nunca é "não sabia", é "escolhi errado". A dificuldade mora na decisão, não na adivinhação.
- **O deck é o personagem**: não há nível nem atributo permanente subindo; a run inteira é editar um deck inicial de 10 cartas — adicionar, remover, melhorar. Quem você é no fim é o que você escolheu carregar.
- **Rota é decisão**: o mapa de nós é visível inteiro desde o começo do ato. Elite, loja, fogueira e evento são apostas com preço conhecido, e o caminho escolhido não volta.
- **Toda carta tem um lugar**: a meta de balanceamento da Mega Crit não é tudo igual de forte, é tudo viável em algum deck, sem carta que deforme o jogo inteiro. Combo absurdo pode existir se for raro e difícil de montar.
- **Meta que destrava opção, não poder**: entre runs você libera carta, relíquia, personagem e ascensão — variedade, não +10% eterno. Jogador novo e veterano jogam o mesmo jogo, o veterano só enxerga mais.

## Mecânicas centrais

1. **Combate por turno com energia**: 3 de energia, compra 5 cartas, joga o que der, descarta a mão inteira no fim do turno. Descartar tudo impede guardar a carta perfeita pra sempre e força o deck a funcionar em qualquer ordem.
2. **Intenção do inimigo (intent)**: ícone sobre cada inimigo mostra o próximo movimento com número exato (ataca 11, defende, buffa, debuffa). Nasceu porque perder run pra ataque invisível parecia injusto; com o número exato, bloquear 11 e gastar o resto atacando vira conta, não chute. A relíquia Runic Dome vende essa informação de volta por +1 de energia — o preço dela mede o valor da intenção.
3. **Mapa de nós e escolha de caminho**: combate normal (carta + ouro), elite (relíquia garantida, risco alto), fogueira (curar 30% OU melhorar uma carta), loja (comprar carta/relíquia/poção e remover carta), evento desconhecido, tesouro (relíquia grátis) e chefe no topo de cada ato. Três atos, chefe como auditoria do deck, ato 4 opcional contra o Heart com as três chaves.
4. **Recompensa de 1 em 3, podendo pular**: depois de cada luta, escolha 1 de 3 cartas ou nenhuma. Pular é jogada boa: carta medíocre dilui a compra das cartas que importam. A tentação de pegar tudo é o erro que o jogo ensina a evitar.
5. **Remover carta é a compra mais forte**: tirar Strike/Defend inicial na loja (75 de ouro, +25 a cada remoção) aumenta a chance de comprar a carta-chave em toda mão futura. Deck menor e consistente vence deck grande e cheio de carta boa — matemática de probabilidade virando estratégia.
6. **Relíquias como regra nova**: item passivo permanente da run que muda uma regra (energia extra com custo, cura ao descansar, carta que volta). Relíquia de chefe troca um poder grande por uma desvantagem grande. Sinergia relíquia + carta + poção é onde a build nasce.
7. **Personagem = deck inicial + relíquia inicial + pool próprio**: Ironclad (força e exaustão), Silent (veneno e descarte), Defect (orbes e canalização), Watcher (posturas). Quatro jogos dentro do mesmo sistema, baratos de fazer porque são dados e regras, não campanha nova.
8. **Elite e chefe como prova de hábito**: cada elite pune um vício (Gremlin Nob pune defender todo turno, Lagavulin pune demora, Sentries pune alvo único lento) e cada chefe tem fase calma de preparação e um turno de sobreviver. Nenhuma estratégia única passa em tudo.
9. **Ascensões 1–20**: escada de dificuldade em degraus nomeados (inimigo bate mais forte, tem mais vida, padrão melhor, dois chefes no fim). Dificuldade granular vira também ferramenta de balanceamento: dado separado por nível de jogador.
10. **Balanceamento por dados com interpretação**: servidor de métricas anônimo (morte, vitória, carta escolhida), Discord com bot de feedback, build semanal no Early Access, streamers como playtest. Mas métrica engana — carta parecia forte porque só era pega quando a run já estava ganha — então dado é evidência, não veredito.

## Essência técnica

- **Java + libGDX**: jogo leve, só mouse (toque vira controle quase grátis no celular), roda em qualquer PC e portou pra tudo. O Spire 2 trocou pra Godot depois da polêmica da taxa da Unity em 2023, refazendo o trabalho — lição de dependência de engine.
- **Conteúdo como dado**: carta, relíquia, inimigo e evento são definições com número e efeito; balancear é editar tabela e soltar build semanal. Foi assim que dois devs mantiveram o ritmo de update do Early Access.
- **Modding como motor de retenção**: ModTheSpire (loader) + BaseMod (API) + StSLib viraram a base da comunidade; Steam Workshop com milhares de mods de personagem, carta e relíquia. O mod Downfall virou expansão oficial do jogo de tabuleiro licenciado. Mod não é tolerado, é ativo do jogo.
- **Arte e UI a serviço da leitura**: sprite simples, fundo parado, hierarquia clara — vida e intenção do inimigo primeiro, sua vida/bloco/relíquias depois, mão e energia por último, detalhe em tooltip. Juice é número voando, tela tremendo no golpe grande e carta que desliza; nada cobre a informação.
- **Seed compartilhável e desafio diário**: run reproduzível vira conversa, corrida e vídeo. Custo quase zero, comunidade gigante.

## O que aproveitar nos jogos do Ginzu

- **Intenção visível com número exato**: o princípio por trás do número colorido e dos pontinhos do Reino Minado. Perigo legível transforma sorte em decisão; esconder informação pode até virar item/recompensa, como a Runic Dome.
- **Escolha de 1 em 3 podendo pular**: o tesouro do Reino Minado já usa; o refinamento é pular também ser bom e a oferta pesar o que o reino já tem (sinergia).
- **Mapa de nós como aposta**: elite = risco por relíquia é o primo do covil longe e forte do Reino Minado; fogueira curar-ou-melhorar é o modelo de nó com troca, nunca prêmio grátis.
- **Remover é melhorar**: deck fino ensina que tirar construção/carta fraca pode valer mais que adicionar — preço escalonado de construção e limite de bandeira fazem o mesmo papel de escassez.
- **Ascensão em degraus nomeados**: as 5 dificuldades do Reino Minado podem ganhar degraus finos nomeados, cada um mudando uma coisa só, e o dado de playtest separado por degrau.
- **Meta que destrava opção**: Pesquisa que libera tesouro novo segue a regra; evitar nó que é só +número eterno.
- **Balancear com dado interpretado**: simular 30 runs e olhar onde trava, como foi feito no Infinito, é o método Mega Crit em miniatura — métrica com contexto, não métrica sozinha.
- **Conteúdo como dado + modding**: carta do Panteão Online como arquivo editável (igual à lição MUGEN) deixa a comunidade criar deus novo sem tocar no código.

## O Spire 2 (o que muda)

Slay the Spire 2 entrou em Early Access na Steam em 5 de março de 2026, em Godot, com cinco personagens (Ironclad, Silent e Defect voltam, Necrobinder e Regent são novos) e a maior novidade: co-op online pra até 4 jogadores, com cartas de sinergia de time e turnos simultâneos, só entre amigos da Steam, sem matchmaking. Relíquia de chefe virou bênção dos Ancients, há linha do tempo com épocas destraváveis, Workshop próprio (mod do primeiro jogo não carrega, engine diferente) e promessa de zero microtransação. A lição: a sequência manteve o esqueleto e mudou o social — o mesmo deckbuilder, agora pra jogar junto, que é exatamente a direção do Panteão e do BuddyPoke.

## Cuidados (o que as críticas apontam)

- RNG ainda manda: carta-chave pode não aparecer e a run morre sem você ter errado; mitigar com escolha, loja e remoção é design, não sorte pura.
- Curva de aprendizado íngreme disfarçada de jogo simples: iniciante pega toda carta e morre sem entender por quê.
- Arte simples divide opinião; quem espera espetáculo visual acha pobre, mesmo sendo decisão de leitura e custo.
- Ascensão alta vira otimização estreita: no topo, poucas linhas de jogo sobrevivem e a variedade encolhe.

## Relação com as outras referências

- **Inscryption**: pegou o esqueleto (nós, escolha, intenção na fila) e vestiu horror, anfitrião e meta-narrativa.
- **Vampire Survivors**: escolha de 3 pausando o caos e meta em camadas são primos; lá a decisão é no upgrade, aqui é no deck inteiro.
- **Reino Minado**: intenção legível, escolha pausada, escassez forçando compromisso, dificuldade em degraus e balanceamento por simulação.
- **Panteão Online**: carta como dado editável, sinergia de build e, no Spire 2, co-op como futuro do deckbuilder.

## Fontes

- Balanceamento por métricas, palestra do Anthony Giovannetti resumida: https://BriefRead.com/en-GB/summary/slay-the-spire-metrics-driven-design
- O que cada elite e chefe testa, e a origem da intenção (Game Design Lab): https://teemo.dev/game-design/slay-the-spire/systems/what-each-elite-and-boss-tests/
- Construção de deck: adicionar, remover, melhorar (Game Design Lab): https://teemo.dev/game-design/slay-the-spire/systems/deck-construction-add-remove/
- Modding, ModTheSpire e Downfall: https://slaythespire.app/slay-the-spire/mods/
- Regras de mod do Spire 2 e do Spire 1 (Mega Crit): https://megacrit.com/sts2-mod-rules/
- Spire 2: Godot, co-op e Early Access: https://worldgamecommunity.com/en/news/slay-the-spire-2-mega-crit-godot-early-access
