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

## Design visual e estética: como as cartas e os inimigos são feitos

Slay the Spire é um jogo **pintado em 2D**: retrato de carta ilustrado, inimigo pintado à mão e animado como fantoche de peças, fundo pintado parado. Nada de pixel art, nada de 3D. A direção de arte é, antes de tudo, uma conta de produção: é o estilo em que um time minúsculo termina centenas de cartas, relíquias e encontros sem quebrar.

### Quem fez: dois artistas, sem bíblia de estilo

- **Anailis Dorta** ilustrou cartas e eventos; **Bruce Brenneise** pintou os fundos e a arte promocional; **Casey Yano** (dev) criou os conceitos e boa parte dos inimigos que definiram o tom. Anailis entrou por um post de freelance no Reddit pedindo artista pra criar o estilo das cartas, mandou arte de teste e o estilo fechou ali ([entrevista com os dois](https://www.moregamesplease.com/art-in-boardgames/2025/5/27/anailis-dorta-amp-bruce-brenneise-slay-the-spire-art-in-board-games-76)).
- Não havia **bíblia de estilo** no começo — operação de orçamento mínimo, gente que nunca tinha publicado jogo. A coesão veio de os três trabalharem em humores e formas parecidos e de irem se alinhando conforme o time de arte cresceu. Bruce conta que a única diretriz era não imitar visual de AAA. Funcionou, mas é o caminho arriscado: sem referência fixada, cada artista novo pode puxar o jogo pra um lado.
- Processo da Anailis por carta/evento: **2–3 esboços a partir do nome ou da descrição**, pesquisa rápida com tempo marcado se a ideia estiver fraca. Bruce: referência, miniaturas de composição (thumbnail), depois comprometer com uma direção. Ou seja, a carta nasce do nome — nome bom já é meio desenho.

### Tamanhos: retrato pequeno, moldura compartilhada

Os tamanhos são públicos porque o suporte a mod documenta o contrato de assets (resumo em [Game Design Lab](https://teemo.dev/game-design/slay-the-spire/systems/art-direction-and-visual-language/)):

- **Retrato da carta na mão: 250×190 px**; na inspeção, 500×380 (exatamente 2×). É um selo postal: a ilustração precisa funcionar nesse tamanho, não no tamanho em que foi pintada.
- **Moldura/fundo da carta: 512×512** por cor de personagem, compartilhada pelo conjunto inteiro. Carta nova não ganha moldura nova; ganha retrato novo dentro da moldura que já existe.
- **Relíquia: tela de 128×128 com o objeto confinado ao centro de ~48–64 px** — ou seja, 32–40 px de respiro obrigatório ao redor. Numa prateleira com vinte relíquias no topo da tela, é esse respiro que impede vinte silhuetas de virarem textura. Ícone pequeno precisa de margem desenhada, não só de desenho bom.
- O único asset em escala de tela é o retrato de seleção de personagem (1920×1200). Todo o resto nasce pequeno e é a interface que amplia.

### A gramática visual: forma diz o tipo, cor diz o dono

- **Tipo de carta é geometria da moldura, não cor**: Ataque tem borda retangular com base afunilada, Habilidade é retângulo simples, Poder é moldura **oval**. Dá pra ler o tipo numa mão em leque, de relance, sem ler texto — e quem não distingue cor não perde essa informação.
- **Cor diz de quem é a carta**: vermelho Ironclad, verde Silent, azul Defect, roxo Watcher. Raridade é faixa colorida (cinza comum, azul incomum, dourado raro) — decoração, não informação crítica. Custo é orbe no canto. Quatro canais independentes (forma, cor, custo, texto) degradando com graça: perder um não quebra a leitura.
- **Intenção do inimigo também é massa antes de número**: os ícones de ataque crescem em faixas de dano (a lâmina fica maior conforme o golpe), então o jogador lê a magnitude pelo tamanho do ícone e só depois confere o número exato pra fazer a conta de bloqueio.
- Personagem se lê pela silhueta e paleta-assinatura (armadura pesada vermelha, capuz verde esguio, robô azul, monge roxa) e cada ato troca a paleta do fundo — verde musgo, cidade quente, além azul-roxo — sinalizando que o pool de inimigos e o clima mudaram. Fundo pintado parado e escuro o bastante pra carta e inimigo saltarem; contorno escuro grosso em carta, ícone e botão separa objeto de fundo sem precisar de brilho.
- Fonte principal é a **Kreon** (serifa robusta, cara de livro de regras impresso), com redução automática quando o texto não cabe. Dourado é reservado pra palavra-chave e recompensa.

### Animação: fantoche de peças, efeito como dado

- Personagem e inimigo são **rigs esqueléticos no Spine** (peças pintadas ligadas por ossos), rodando a 30 fps segundo a documentação de modding. Inimigo novo é um rig + poucos clipes (idle respirando, ataque, dano, morte), não uma folha de sprites quadro a quadro — foi assim que o elenco cresceu durante o Early Access com um artista só. O custo é a licença paga da ferramenta e o visual "fantoche" que parte do público estranha.
- Efeito visual é **composto por dado, não desenhado por carta**: um construtor de VFX combina textura-base com operações (cor, escala, arco, gravidade, rotação, fade, blend aditivo) e cada carta monta o seu. Juice novo vira linha de configuração, igual à carta como dado.
- Reaproveitamento extremo: o jogo traz **dois conjuntos completos de retrato** pras cartas — a arte final e a "beta art" dos tempos de playtest, alternável carta a carta pelo jogador. Rascunho que já existia virou colecionável a custo zero.

### Regras práticas pra pegar (carta legível em leque)

1. **Forma antes de cor**: tipo de carta/item pela geometria da moldura (retângulo, oval, afunilado), dono/facção pela cor, raridade por faixa. No Halloween Brasileiro, isso separa ataque/defesa/ritual sem depender de texto nem de visão de cor.
2. **Retrato pequeno manda**: desenhe e teste a arte no tamanho da mão do jogador (celular), não ampliada no editor. Se não lê a 250 px de largura, simplifique a pose.
3. **Moldura compartilhada, retrato por carta**: um fundo por cor/facção reaproveitado por centenas de cartas; conteúdo novo custa um desenho, não um layout.
4. **Respiro obrigatório em ícone**: objeto no centro de metade da tela do ícone, margem em volta. Vale pra relíquia, tesouro do Reino Minado e item do BuddyPoke em grade.
5. **Perigo lê pela massa, confirma pelo número**: ícone de intenção maior = golpe maior, número exato do lado pra conta. É o primo direto do número colorido do Reino Minado.
6. **Animação de peças em vez de quadro a quadro**: camadas ligadas (cabeça, braço, arma) com balanço/respiração em CSS/canvas dão vida a inimigo e avatar web sem folha de sprites — o mesmo truque do Spine, sem a licença.
7. **Efeito como dado**: meia dúzia de texturas-base + parâmetros (cor, arco, escala, fade) montam o VFX de qualquer carta/tesouro novo.
8. **Rascunho vira conteúdo**: arte beta, versão antiga e esboço podem virar skin desbloqueável em vez de lixo de pasta.

### O que não copiar

- Começar sem nenhuma referência de estilo fixada: deu certo aqui porque os artistas se alinharam, mas num projeto com várias mãos (ou IA gerando sprite) a falta de bíblia vira cada carta de um jogo diferente. Fixe paleta, contorno e tamanho antes de produzir em volume.
- Texto de carta pequeno pensando em monitor: no celular, a mão em leque aperta tudo. A leitura por forma/cor precisa segurar sozinha.
- O visual pintado "simples" divide opinião e pode parecer pobre em screenshot; se a página do jogo precisa vender pelo visual, capriche no retrato de seleção/capa (o único asset grande) como eles fizeram.

## Narrativa, missões e mundo

Slay the Spire não conta história em voz alta: sem cutscene, sem árvore de diálogo, sem arco de protagonista dentro da run. A ficção existe pra **tornar a regra legível** — premissa de personagem em uma frase, flavor de item, evento de uma tela e dois monólogos da Neow emoldurando tudo ([análise narrativa](https://teemo.dev/game-design/slay-the-spire/systems/narrative-theme-and-worldbuilding/)).

### A história dentro do jogo

- **Premissa**: uma torre que fura o céu, a Espira, apodrece o mundo ao redor (a "Spireblight" citada em flavor de relíquia). Você é um dos párias que sobem a torre pra destruir o coração dela. Na base, **Neow** — criatura pálida parecida com baleia, de três olhos — abençoa quem entra e ressuscita quem morre, mandando de volta pra cima. É por isso que morrer e recomeçar é diegético: o loop roguelike é a maldição do lugar.
- **Personagens em uma frase cada**: Ironclad, último soldado da sua tribo, vendeu a alma por energia demoníaca (e a tribo morreu no processo); Silent, assassina enviada pela ordem dela depois de matar a criatura cujo crânio ela usa; Defect, autômato de combate antigo que ganhou consciência e foi virado contra a torre; Watcher, monge cega enviada pra observar e reportar. Cada frase já entrega a identidade mecânica: saúde como recurso, veneno e descarte, orbes elementais, posturas de calma e fúria.
- **Arco e final (spoiler)**: três atos de subida (Exordium, Cidade, Além) com chefe no topo de cada um. Com as três chaves coletadas em runs diferentes, abre o **Ato 4, "The Ending"**: Escudo e Lança da Espira e depois o **Corrupt Heart**. Vencer rende uma fala curta da Neow — a Espira dorme, e ela também — e os créditos. Revelações de fundo ficam atrás de progresso mecânico: o evento Cursed Tome conta que Neow é uma Anciã exilada na base da torre que usa os de fora pros próprios fins (a baleia boazinha vira manipuladora em retrospecto), e a Sensory Stone mostra a origem do Ironclad numa opção opcional de um nó opcional do Ato 3. Quem não chega lá, não fica sabendo — e o jogo funciona igual.

### Construção de narrativa: como é contada

- **Orçamento de palavras minúsculo e fixo**: premissa de personagem ≤ uma frase; flavor de carta/relíquia uma linha curta que nunca carrega regra; evento "?" com 80–120 palavras e 2–3 opções; monólogo da Neow poucas dezenas de palavras. Texto curto, estático e barato de traduzir — um dos motivos de o jogo sair em muitos idiomas com time núcleo de duas pessoas.
- **Nome como compressão de regra**: debuff chamado Vulnerable/Weak já diz a direção; postura chamada Wrath/Calm/Divinity vende a curva de risco antes do número; carta ruim que entra no deck se chama **Maldição**, então o jogador sente o custo sem precisar da conta de probabilidade. Orbe chamado Lightning/Frost/Dark/Plasma cria expectativa padrão com uma leitura.
- **Evento como única cena**: o nó "?" é onde o mundo aparece — uma tela de texto em segunda pessoa, tom seco e levemente ominoso, enquadrando uma aposta como escolha moral (pagar vida por relíquia, aceitar maldição por três relíquias, descansar ou melhorar). Comédia fica com gremlin, slime e lojista; o personagem do jogador nunca é a piada. Estrutura cíclica: a história não ramifica, ela **acumula** entre runs — chave, desbloqueio e fragmento de lore são o progresso narrativo.
- Quem narra: quase ninguém. Neow fala no começo e no fim; o resto é o jogador lendo a torre pela silhueta do inimigo e pelo preço das coisas. O tema que todos os fragmentos repetem é um só: **poder sempre cobra pagamento**.

### Construção de missões: objetivo sem quest log

- Não há missão dada por NPC; a "quest principal" é a subida: mapa de nós visível inteiro, chefe no topo do ato, e a escolha de rota como decisão (elite por relíquia, fogueira curar-ou-melhorar, loja remover carta, evento apostar). Objetivo se apresenta como **geografia com preço conhecido**, não como texto de tarefa.
- **Objetivos de longo prazo são as três chaves** (uma por tipo de desafio: elite flamejante, fogueira, baú) e a escada de Ascensões nomeadas. Rastreamento é visual: chave no topo da tela, andar atual no mapa, intenção do inimigo sobre a cabeça dele. Nenhum marcador de quest porque o mapa inteiro é o marcador.
- **Recompensa e falha**: recompensa de nó é carta, relíquia, ouro, cura ou remoção — sempre função ou alívio, nunca só lore. Falhar é morrer e ser ressuscitado pela Neow: perde a run, mantém desbloqueio e conhecimento. Evento pode punir ganância com maldição permanente na run, que é a consequência narrativa mais forte do jogo: a escolha errada vira carta que você carrega.
- Missão que muda o mundo, aqui, é a chave: coletar as três muda o fim da run seguinte, abrindo um ato que não existia. O mundo não muda por diálogo; muda por **coleção de prova de habilidade**.

### Construção de mundo

- **Geografia vertical**: a torre é o mundo inteiro, em três atos com paleta, pool de inimigo e pool de evento próprios — esgoto/verde musgo, cidade quente de ruas em ruína, além azul-roxo de arquitetura óssea derretendo. Subir é trocar de bioma e de regra ao mesmo tempo; fundo pintado parado conta onde você está sem uma linha de texto.
- **Facções implícitas**: Anciões exilados (Neow), tribos e ordens que mandam os personagens (Ironclads, ordem da Silent, monges da Watcher), máquinas da torre (Defect, autômatos de bronze) e a própria Espira como entidade. Ninguém explica a política; flavor de relíquia e evento deixam o jogador montar.
- **Segredo e exploração**: ato 4 escondido atrás de três chaves, eventos raros de lore profundo (um por ato), relíquia que vende de volta a informação de intenção. Explorar é escolher o nó "?" e a rota do elite em vez da rota segura — exploração como aposta, não como caminhada.

### O que pegar pros projetos do Ginzu (e o que não copiar)

- **Premissa de uma frase que já é a mecânica**: personagem/facção do Halloween Brasileiro e classe do Reino Minado descritos numa linha que pré-explica o recurso que eles gastam e ganham.
- **Nome de status/carta como tutorial**: chamar a carta ruim de Maldição e a postura de Fúria ensina sem tooltip; nome no registro certo vale mais que parágrafo.
- **Evento de uma tela como cena inteira**: 80–120 palavras, 2–3 opções, troca clara (vida por poder, maldição por prêmio) — é o nó de evento do Halloween Brasileiro e o tesouro arriscado do Reino Minado, sem cutscene.
- **Lore atrás de progresso, não de colecionável**: revelação sobre quem te manda subir aparece quando o jogador já sobrevive ao ato 1; história como recompensa de habilidade, opcional pra quem só quer jogar.
- **Morte diegética**: um motivo dentro do mundo pra run recomeçar (ressurreição, selo, retorno ao reino) transforma reset em ficção em vez de tela de game over.
- Não copiar: silêncio narrativo total só funciona porque a decisão de carta é o conteúdo; em jogo party/multiplayer como o BuddyPoke, objetivo e contexto precisam ser ditos em voz alta. E lore escondida demais vira wiki obrigatória pra quem se importa — fragmente, mas deixe o fio principal achável.

## Fontes

- Balanceamento por métricas, palestra do Anthony Giovannetti resumida: https://BriefRead.com/en-GB/summary/slay-the-spire-metrics-driven-design
- O que cada elite e chefe testa, e a origem da intenção (Game Design Lab): https://teemo.dev/game-design/slay-the-spire/systems/what-each-elite-and-boss-tests/
- Construção de deck: adicionar, remover, melhorar (Game Design Lab): https://teemo.dev/game-design/slay-the-spire/systems/deck-construction-add-remove/
- Modding, ModTheSpire e Downfall: https://slaythespire.app/slay-the-spire/mods/
- Regras de mod do Spire 2 e do Spire 1 (Mega Crit): https://megacrit.com/sts2-mod-rules/
- Spire 2: Godot, co-op e Early Access: https://worldgamecommunity.com/en/news/slay-the-spire-2-mega-crit-godot-early-access
- Entrevista com Anailis Dorta e Bruce Brenneise (More Games Please): https://www.moregamesplease.com/art-in-boardgames/2025/5/27/anailis-dorta-amp-bruce-brenneise-slay-the-spire-art-in-board-games-76
- Direção de arte, tamanhos de asset e Spine (Game Design Lab): https://teemo.dev/game-design/slay-the-spire/systems/art-direction-and-visual-language/
- Narrativa, tema e mundo (Game Design Lab): https://teemo.dev/game-design/slay-the-spire/systems/narrative-theme-and-worldbuilding/
