# Skyrim — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-27. Análise a partir de fontes públicas (entrevistas da Bethesda, UESP e análises de sistemas); nada aqui é cópia de arte, texto ou assets do jogo. É a referência-mãe da Pesquisa em constelação do Reino Minado — e, mais que isso, do mundo que reage ao jogador sem precisar de roteiro pra tudo.

## O jogo em uma frase

The Elder Scrolls V: Skyrim (Bethesda Game Studios, 11/11/2011) é o RPG de mundo aberto em que você é um prisioneiro sem nome que descobre ser Dragonborn numa província nórdica em guerra civil, com dragões voltando — e pode ignorar tudo isso por 200 horas pra virar ferreiro, ladrão ou colecionador de queijo. Vendeu mais de 60 milhões de cópias até junho de 2023, segundo Todd Howard, e continua vivo por relançamentos e, principalmente, mods.

## Pilar de design

- **"Você é quem você joga"**: sem classe na criação. Habilidade sobe usando, perk define build. O personagem é o histórico das suas ações, não uma ficha escolhida no menu.
- **O mundo aponta de volta**: o Radiant faz NPC, lugar e objeto reagirem ao que você fez (matou, roubou, entrou, pegou). A promessa não é "história infinita", é "o mundo notou".
- **Exploração é o conteúdo**: dungeon, ruína e cena ambiental contam mais que quest principal. A quest te manda pra um lugar; o caminho é o jogo.
- **Sistemas que se cruzam até quebrar**: alquimia, encantamento e ferraria se alimentam em loop. A Bethesda deixou o exploit famoso sem corrigir oficialmente — quebrar o jogo virou parte da identidade dele.
- **Liberdade com custo de coerência**: dá pra ser líder de todas as facções, casar, comprar casa e salvar o mundo no mesmo save. O jogo troca consequência dura por fantasia de poder total.

## Mundo aberto, exploração e Radiant

- **Mapa desenhado à mão, não procedural**: província única com 9 holds (capitais com jarl próprio), montanha central (Throat of the World) visível de longe como bússola natural, biomas por região — tundra de Whiterun, pântano de Morthal, neve do norte, outono dourado do Rift. Você navega por silhueta: se vê a montanha, sabe onde está.
- **Ímãs de exploração**: ruína no alto, torre quebrada, fumaça no horizonte, dragão circulando um pico. A bússola no topo da tela mostra pontos de interesse próximos ainda não descobertos (ícone vazado) — é um "tem algo ali" permanente sem revelar o quê.
- **Dungeon como unidade de conteúdo**: centenas de lugares, quase todos com loop próprio (entra, desce, chefe/baú, atalho de saída que volta perto da entrada). O atalho final é regra de ouro: nunca fazer o jogador refazer o caminho vazio.
- **Radiant AI / Radiant Story**: nasceu de um desenho de guardanapo do Todd Howard, segundo o designer-chefe Bruce Nesmith: em Morrowind o jogador interagia com o mundo e o mundo não respondia; em Oblivion as coisas interagiam entre si; em Skyrim o mundo também aponta pro jogador. Na prática, o editor liga ator ↔ lugar ↔ objeto, e um sistema de eventos observa ações (matar, roubar, pegar item, mudar de lugar — uma lista de umas 30 ações monitoráveis) e dispara quests cujas condições foram cumpridas. Exemplo clássico: você mata alguém, o jogo sabe quem são os parentes e pode gerar um parente vindo se vingar.
- **Radiant Quest**: molde de missão com vagas preenchidas pelo sistema — taverneiro oferece recompensa por líder bandido, o jogo escolhe bandido e dungeon que você ainda não visitou. Howard chamava de conteúdo "infinito": não é história nova, é desculpa nova pra ir a um lugar novo. A graça está no que você encontra no caminho, não na entrega.
- **Encontro aleatório na estrada**: caçador, mensageiro, assassino contratado, dragão atacando vila. Veio de um script "brute force" de 40–50 eventos no Fallout 3 que a Bethesda generalizou em sistema. Lição: evento pequeno e frequente vende mundo vivo mais barato que cutscene.

## Leveling por uso, perks e constelações

- **18 habilidades em 3 arquétipos** (Guerreiro, Mago, Ladrão — 6 cada), começando em geral no 15, com bônus por raça. Sobe usando: espada acerta, armadura apanha, discurso vende item caro, ferraria cria/melhorar item.
- Cada subida de habilidade enche a barra do nível do personagem; ao subir de nível você escolhe **+10 em Vida, Magicka ou Stamina** (stamina também dá +5 de carga) e ganha **1 ponto de perk**.
- **180 perks únicos, 251 contando todos os ranks**. Sem o sistema Legendary, o teto prático era nível 81 = 80 pontos: impossível pegar tudo, então build é escolha de verdade. Perk exige nível mínimo na habilidade **e** o perk anterior da constelação — é árvore com desenho de céu.
- **A tela de habilidades é o céu**: três nebulosas (Guerreiro/Mago/Ladrão), cada habilidade uma constelação, cada perk uma estrela que acende. É a referência direta da Pesquisa do Reino Minado: progressão desenhada como mapa, não como lista.
- **Pedras guardiãs** (Standing Stones) dão +20% de XP num arquétipo inteiro: buff de direção, não de número — você declara "agora vou ser mago" andando até uma pedra.
- **Treinador**: compra até 5 níveis de habilidade por nível de personagem, teto 90 — os últimos 10 pontos sempre vêm de uso, livro ou quest. Dinheiro acelera, não substitui.
- **Legendary (patch 1.9, 2013)**: habilidade no 100 reseta pra 15, devolve os perks e permite subir de nível pra sempre. Resolveu o teto sem inflar o conteúdo: o grind vira escolha do jogador.
- Respec quase não existe: só na DLC Dragonborn, gastando alma de dragão por árvore. Compromisso com saída cara — igual à profissão do Stardew.

## Crafting: ferraria, alquimia, encantamento e o loop

- **Um crafting por arquétipo**: Ferraria (Guerreiro), Encantamento (Mago), Alquimia (Ladrão). Cada um sobe fazendo, e os três se alimentam: poção de Fortify Enchanting melhora o encantamento de Fortify Alchemy, que melhora a poção, que melhora a melhoria de arma na ferraria.
- **Ferraria**: criar por tier de material (ferro → aço → élfico/anão → orc → ébano → daédrico/dragão) com perk destravando cada tier, e **melhorar** item existente na bancada (qualidade fina → lendária). O upgrade sentido na mão, igual à picareta do Stardew.
- **Alquimia**: ingrediente tem 4 efeitos escondidos; comer revela o primeiro, combinar dois com efeito comum cria poção/veneno e revela. Descoberta por experimento, sem receita obrigatória — a wiki vira o caderno do jogador.
- **Encantamento**: desencantar item pra aprender o efeito (destrói o item), aplicar com gema de alma (alma capturada de criatura). Aprender custa o item: conhecimento como recurso.
- **O loop honesto** (sem bug) já rende equipamento muito acima do loot encontrado — e é intencional: quem investe nos três craftings vira mais forte que quem só explora. O preço é nível de personagem subindo sem força de combate, e inimigo escala com seu nível.
- **O exploit famoso — Fortify Restoration loop**: poção de Fortify Restoration, por um erro de classificação, também fortalece encantamentos de habilidade vestidos (Fortify Alchemy etc.). Vestir gear de alquimia, fazer a poção, tirar o gear, beber, vestir de novo: o bônus cresce, a próxima poção sai mais forte, e em poucos ciclos o número explode pra centenas de milhares por cento — daí poção de encantamento/ferraria absurda e arma de milhões de dano. Nunca foi corrigido oficialmente (o Unofficial Patch da comunidade corrige). Lição dupla: (1) sistema que se multiplica sem teto sempre quebra; (2) deixar o jogador quebrar o próprio save single-player não matou o jogo — virou lenda e conteúdo.

## Facções

- **Guildas jogáveis com linha de quest própria**: Companions (guerreiros, lobisomem), College of Winterhold (magos), Thieves Guild (roubo, receptador, marcas de sombra nas portas), Dark Brotherhood (contratos de assassinato), Bard's College (curta), Blades.
- **Guerra civil**: Imperial Legion × Stormcloaks, escolha de lado com batalhas por holds e troca de jarls. É a facção que muda o mapa político — e mesmo assim o mundo continua jogável dos dois jeitos.
- **DLCs**: Dawnguard (caçadores de vampiro × vampiros, com árvores de perk próprias pras formas bestiais) e Dragonborn (Solstheim, Miraak).
- Estrutura comum: entrar fácil, subir por missões, virar líder no fim. Quase nenhuma facção te expulsa de outra — de novo, fantasia de poder acima de coerência. O custo aparece nas críticas: o mundo não acredita que você é tudo ao mesmo tempo.

## Dragões e shouts

- **Dragão como evento, não só chefe**: depois do primeiro, dragão aparece no mundo aberto, ataca vila, pousa, voa, foge ferido. Luta em fases (voo → pouso) que qualquer build resolve de um jeito.
- **Alma de dragão é moeda**: matar dragão absorve a alma, que destrava palavra de poder. Progressão amarrada ao tema: pra falar a língua dos dragões, você caça dragão.
- **Shout = 3 palavras**, cada uma numa Word Wall espalhada em ruína/pico (20 shouts no jogo base, 27 com DLCs). Aprender a palavra não basta: precisa gastar 1 alma pra destravar. Ordem livre — a parede te dá a próxima palavra que falta daquele shout.
- Cooldown compartilhado entre shouts: um botão de poder com tempo de recarga, escalando com o número de palavras (Fus empurra, Fus Ro Dah arremessa). É habilidade ativa sem barra de mana — funciona pra guerreiro e mago igual.
- **Carta de amigo / Greybeards apontando parede**: o jogo te entrega destino de exploração como recompensa por usar shout em público. Sistema que gera objetivo a partir da sua ação — Radiant de novo.

## Stealth

- **Olho no centro da tela**: fechado = invisível, abrindo = suspeito/procurando, aberto = detectado. Um único ícone contínuo comunica o estado inteiro do stealth, sem medidor numérico.
- Detecção mistura nível de Sneak, luz onde você está, linha de visão, distância, peso/tipo de armadura, barulho (muffle), velocidade e hostilidade do NPC. Sombra é recurso de verdade.
- **Ataque furtivo multiplica**: adaga com perk Assassin's Blade chega a 15×, arco com Deadly Aim 3×. Stealth archer virou meme porque o sistema recompensa demais: matar sem ser visto evita a luta inteira.
- Estados do inimigo legíveis: tranquilo → "huh?" investigando → alerta procurando → combate. Quebrar linha de visão e esperar esfria a busca — o jogador entende a regra sem tutorial.

## Economia

- **Ouro (septims)** compra casa, treinamento, gear, ingrediente e suborno. Lojista tem estoque, especialidade e **dinheiro limitado** que recarrega com o tempo — vender loot caro exige viajar ou investir no lojista (perk de Speech).
- **Speech sobe vendendo**: preço melhor com perk, persuasão/intimidação em diálogo com chance ligada à habilidade.
- **Peso é o freio**: carga inicial 300, item pesado vale decisão (levo a armadura de ébano ou o loot todo?). Montaria e seguidor viram mula. Sem peso, economia e exploração quebram.
- Item roubado só vende pra receptador (Thieves Guild) — crime tem canal próprio, não é só "preço menor".
- Economia quebra no fim como no Stardew: alquimia/encantamento gera item de valor absurdo e ouro perde sentido. Em single-player de fantasia de poder, a Bethesda aceitou; em jogo com ranking/multiplayer, isso mataria o sistema.

## Mods, Creation Kit e por que o modding sustenta o jogo

- **Creation Kit (2012)**: o próprio editor que a Bethesda usou, liberado de graça. Quem aprende a ferramenta faz quest, dungeon, NPC, item, casa e até terra nova com o mesmo pipeline do jogo base.
- Escala: mais de 70 mil mods no Nexus Mods e 28 mil no Steam Workshop (números citados na Wikipédia do modding de Skyrim); contando Special Edition, os downloads passam de bilhões. É um dos jogos mais modados da história.
- **Tipos de mod**: textura/modelo (visual), gameplay (perks, combate, sobrevivência), quest/terra nova (conteúdo do tamanho de DLC feito por fã), correção (Unofficial Patch virou quase obrigatório), e o famoso mod que só troca dragão por trem.
- **Load order e conflito** são o preço: mod é plugin (.esp/.esm) que sobrescreve registro; ordem errada quebra save. Ferramentas da comunidade (gerenciador, Collections do Nexus em 2021) existem pra domar isso.
- **Por que sustenta**: (1) ferramenta oficial igual à do estúdio; (2) mundo grande com espaço vazio pra preencher; (3) sistemas simples de estender (perk, item e quest são dado); (4) relançamento mantém base instalada. O jogo virou plataforma: a Bethesda vende o motor e o mundo, a comunidade produz o conteúdo infinito que o Radiant só fingia.
- Creation Club / Creations: tentativa de mod pago curado — lição de que cobrar por conteúdo de fã exige curadoria e divisão clara, senão a comunidade rejeita.

## Engine: Creation Engine

- Engine própria da Bethesda, evolução da Gamebryo dos jogos anteriores, com renderização, física (Havok), Radiant AI e o editor Creation Kit integrados. O orçamento exato e detalhes internos não são públicos — o que se sabe vem de entrevista e do que o Kit expõe.
- **Células (cells)**: mundo dividido em células externas e interiores separados por porta com loading. É por isso que casa e dungeon são outro espaço — e por que modder consegue adicionar interior sem tocar no mapa.
- **Registro como dado**: item, NPC, perk, quest e diálogo são registros num banco que o plugin sobrescreve. Essa arquitetura "tudo é dado editável" é a mãe do modding — e a mesma lição do content pack do Stardew e do datapack do Minecraft.
- Limites conhecidos: animação e combate corpo a corpo duros, física de objeto instável (o famoso balde na cabeça do lojista pra roubar), NPC com rotina simples. A engine prioriza mundo e sistema, não polimento de ação.

## Narrativa, missões e mundo

### A história dentro do jogo (com spoiler)

> **Aviso de spoiler**: premissa, arco e final da quest principal e da guerra civil abaixo.

- **Premissa**: em 4E 201, duzentos anos depois de Oblivion, o Alto Rei de Skyrim foi morto por Ulfric Stormcloak e a província está em guerra civil — Stormcloaks querendo independência, Legião Imperial querendo manter Skyrim no Império, com os Thalmor (elfos) lucrando com o enfraquecimento dos dois lados. Nesse cenário, dragões voltam depois de milênios.
- **Abertura**: você é prisioneiro a caminho da execução em Helgen, nem está na lista, e vai morrer mesmo assim — até Alduin, o Devorador de Mundos, atacar a cidade. Você escapa no caos escolhendo seguir um Stormcloak (Ralof) ou um Imperial (Hadvar): a primeira escolha do jogo já é de lado, sem tela de tutorial dizendo isso.
- **Arco**: avisar Whiterun → buscar a Dragonstone em Bleak Falls Barrow → matar o primeiro dragão e absorver a alma → descobrir que é Dragonborn → Greybeards ensinam o Thu'um em High Hrothgar → Blades (Delphine e Esbern) e o mural de Alduin → Paarthurnax, o dragão que traiu Alduin → ler um Elder Scroll pra aprender Dragonrend com os heróis antigos → armar uma armadilha pra capturar o dragão Odahviing em Dragonsreach (se a guerra civil estiver rolando, antes precisa negociar uma trégua no conselho de paz) → voar pra Skuldafn e atravessar o portal pra Sovngarde, o pós-vida nórdico.
- **Final**: em Sovngarde, junto dos três heróis antigos, você derrota Alduin. Não há tela de fim: você volta pro mundo, dragões continuam existindo, e o jogo segue. A alma de Alduin nem é absorvida — a profecia fica aberta de propósito.
- **Finais paralelos**: guerra civil termina com um lado tomando a capital do outro e trocando jarls; cada facção tem seu fechamento (virar líder); Paarthurnax pode ser poupado ou morto a pedido dos Blades, com consequências de relacionamento, não de final. Não existe "final bom/ruim" único — existem fechamentos de linhas que você escolheu seguir.

### Construção de narrativa: como é contada

- **Estrutura em teia, não em linha**: quest principal é uma espinha linear, mas o jogador pode largá-la em qualquer ponto e viver de facção, exploração e Radiant. A história espera; o mundo não.
- **Quem narra é o mundo**: diálogo de NPC, livro legível, cena ambiental e rumor de taverna. Não há narrador nem cutscene longa — a câmera quase nunca sai da sua mão. O protagonista é mudo e sem passado: a voz é sua.
- **Livro como lore profunda**: centenas de livros legíveis dentro do jogo (história, ficção, manual de habilidade, receita, diário de quem morreu na dungeon). Quem quer profundidade lê; quem não quer, joga. Livro de habilidade ainda sobe 1 ponto ao ler — lore com recompensa mecânica.
- **Narrativa ambiental**: esqueleto abraçado a um baú, acampamento abandonado com diário, dois corpos e uma poção entre eles. A Bethesda declarou que aprendeu no Fallout 3 que cena encontrada conta história melhor que explicação — e espalhou centenas dessas cenas.
- **Diálogo com função**: NPC tem rotina, opinião sobre a guerra e reação ao que você é (guarda comenta sua armadura, sua guilda, seu crime). Fala ambiente repetida vira meme, mas também é o mundo te reconhecendo.
- **Silêncio como tom**: neve, vento, música esparsa do Jeremy Soule e longos trechos sem ninguém falando. A solidão do norte é narrativa, não ausência dela.
- **Papel do jogador**: coautor com poder de veto. Você decide ordem, lado, moral e até se a história principal importa. O custo: personagem sem arco próprio — quem muda é o mundo ao redor, não o herói.

### Construção de missões

- **Tipos**: principal (roteirizada), facção (roteirizada em capítulos), daédrica (príncipe demônio, recompensa única, escolha moral torta), side quest de cidade, misc/objetivo solto, Radiant (molde infinito) e recompensa de taverna.
- **Apresentação**: quase tudo começa conversando, lendo um livro/carta ou entrando num lugar. Objetivo entra no diário com marcador no mapa e na bússola — o jogo sempre sabe te dizer onde ir, e é criticado por isso: marcador demais mata a leitura do mundo (comparar com Morrowind, que dava direção em texto).
- **Recompensa em camadas**: ouro e item são o básico; o que importa é acesso (casa, seguidor, receptador), poder (shout, perk de facção, forma bestial) e mudança de estado (jarl trocado, guilda reconstruída).
- **Falha quase não existe**: quest não falha por tempo, NPC essencial não morre, caminho alternativo costuma existir. Consequência é mais de relacionamento e reputação (recompensa por crime, guarda te prendendo) que de ramo de história fechado.
- **Missão que muda o mundo**: guerra civil troca governante de hold; Dark Brotherhood assassina o Imperador; Thieves Guild restaura influência e abre receptadores; Dawnguard decide o destino dos vampiros. Mudança visível, mas contida — o mapa continua jogável igual.
- **Radiant como enchimento honesto**: missão gerada se apresenta como trabalho pequeno (recompensa, entrega, limpeza de dungeon) e fica separada na interface como objetivo menor. O jogador sabe que é tarefa, não capítulo — e aceita porque a recompensa é explorar.

### Construção de mundo

- **Geografia com identidade por hold**: cada capital tem arquitetura, economia e problema próprios (Markarth é cidade dwemer vertical de pedra e prata; Riften é porto corrupto de madeira; Windhelm é fortaleza antiga de pedra). Dá pra reconhecer onde está sem abrir o mapa.
- **Facções como ecologia**: Império, Stormcloaks, Thalmor, guildas, cultos daédricos, vampiros, lobisomens, Forsworn. Todo grupo tem interesse e inimigo — o mundo parece político mesmo quando você não participa.
- **Lore profundo em camadas**: superfície jogável (dragão voltou), meio em diálogo (guerra e religião de Talos), fundo em livro (eras, deuses, guerras antigas). Cada camada é opcional e recompensa quem desce.
- **Reação ao jogador**: crime gera recompensa e perseguição, fama gera mensageiro e assassino contratado, shout em cidade gera carta de amigo, matar NPC pode gerar vingança de parente via Radiant. Reação pequena e frequente > reação grande e rara.
- **Segredo como moeda de exploração**: Word Wall no fundo da ruína, baú atrás de cachoeira, Blackreach (caverna gigante escondida sob o mapa), itens daédricos, easter egg. O jogo treina: desvio vale a pena.

## Design visual e estética: como os modelos são feitos

### Direção de arte: fantasia nórdica "realista épica"

- Direção de arte de Matt Carofano, com concept art de Adam Adamowicz e Ray Lederer — segundo o artbook da edição de colecionador, cerca de 90% do concept art do livro é dos dois. A primeira peça de arte do jogo, conta Todd Howard no artbook, foi uma parede de pedra envelhecida do Carofano: o tom nasceu de material gasto, não de herói brilhante.
- Referências declaradas por Carofano: os filmes Dragonslayer (1981) e Reign of Fire (2002), pelo realismo áspero dos dragões. Adamowicz desenhou uma suíte de dragões a partir de estudo de águia, morcego e réptil — dragão como animal, não como joia voadora.
- **Regra do mundo**: tudo parece construído por gente com madeira, pedra e ferro, num clima que castiga. Fantasia entra como exceção (ruína dwemer de bronze, estátua gigante), não como padrão.

### Paleta fria e silhueta

- **Paleta dessaturada e fria**: cinza-azulado de neve e pedra, verde escuro de pinheiro, marrom de madeira molhada; cor quente aparece como sinal de vida — fogo de lareira, janela acesa, outono dourado do Rift, aurora boreal. Saturação é recompensa visual, igual ao contorno do Stardew: o que importa, esquenta.
- **Silhueta manda na navegação**: Throat of the World no centro, ruína nórdica com arcos que lembram costela e vértebra de dragão (o artbook descreve as ruínas assim: pedra bruta, poste de madeira, forma de esqueleto), High Hrothgar desenhado como espinha de dragão barrando o caminho. Cidade se lê de longe pelo perfil: Whiterun na pedra no meio da tundra, Solitude no arco sobre o mar, Markarth escavada no penhasco.
- **Cada hold, um material**: madeira e palha no interior agrícola, pedra maciça em Windhelm, bronze dwemer em Markarth, telha e reboco imperial em Solitude. Material conta quem manda ali antes de qualquer diálogo.

### Modelos, texturas e iluminação

- Modelos low-poly pra época (2011, Xbox 360/PS3) com textura pintada carregando o detalhe: pedra com musgo, madeira com veio, couro gasto. Normal map e especular simples dão relevo sem geometria. É o primo 3D da regra do pixel art: forma simples + superfície bem pintada.
- **Kit de peças modulares**: parede, arco, escada, torre e telhado se combinam pra montar cidade e dungeon inteiras. Ruína nórdica, caverna, forte e casa compartilham peças com material trocado — o mesmo truque da tilesheet sazonal do Stardew, em 3D.
- **Iluminação**: sol baixo do norte, névoa de distância que apaga o horizonte em camadas (a famosa vista de montanha sobre montanha), interior escuro com luz pontual de tocha e lareira. Special Edition (2016) adicionou god rays volumétricos e água/neve melhores sem mudar a direção de arte.
- Clima como camada visual: nevasca que fecha a vista, chuva, aurora. Atmosfera por véu e partícula, não por modelo novo — de novo a lição do Stardew, em escala 3D.
- Animação é o ponto fraco assumido: andar e combate duros, rosto pouco expressivo. O orçamento visual foi pra mundo e material, não pra personagem — escolha que mod de animação e textura tenta corrigir até hoje.

### Interface minimalista

- **"E se a Apple fizesse um jogo de fantasia?"** — a pergunta que Todd Howard citou ao Game Informer, inspirado no iTunes: lista limpa à esquerda, item selecionado grande e girando em 3D no centro, quase nada de ornamento.
- HUD quase vazio: bússola fina no topo, barras que só aparecem quando mudam, olho de stealth no centro. Menu é bússola de 4 direções (inventário, magia, mapa, habilidades-céu).
- Tipografia fina em caixa alta, prata sobre preto, uma única nebulosa vermelho-ferrugem na tela de habilidades como nota quente. A UI combina com a paleta do mundo: fria, silenciosa, confiante.
- Preço da minimalismo: inventário em lista é lento com centenas de itens — mod de UI (SkyUI) virou padrão da comunidade. Minimalista bonito ≠ rápido de usar; os dois precisam ser desenhados.

### Regras práticas pra pegar (visual legível em 3D barato)

1. **Um marco central visível de longe** orienta melhor que minimapa: montanha, torre, árvore gigante.
2. **Paleta fria dessaturada + calor só onde há vida/objetivo**: o olho acha o importante sem marcador.
3. **Silhueta por região/material**: se a miniatura não diz onde você está, a região não tem identidade.
4. **Kit modular de peças com material trocável** monta mundo grande com pouco asset — vale pra Three.js low-poly do Ginzu.
5. **Textura pintada carrega o detalhe, geometria fica simples**: é o PS1–PS3 que o Ginzu curte, com direção de arte segurando.
6. **Névoa em camadas + luz pontual quente** vende escala e aconchego a custo quase zero.
7. **UI de um material e uma cor de destaque**, HUD que some quando não precisa — mas testar com inventário cheio, não vazio.

## O que pegar pros projetos do Ginzu

- **Constelação como tela de progressão** (já no Reino Minado): perk é estrela, ramo é desenho, ponto gasto acende. Skyrim prova que jogador lê árvore melhor como céu que como planilha — manter ramo com pré-requisito visível e custo claro.
- **Leveling por uso em miniatura**: no Reino Minado/BuddyPoke, habilidade que sobe fazendo (escavar sobe escavação, lutar sobe combate) dispensa tela de distribuição e conta a história da run. Combinar com teto e respec caro pra não virar farm infinito.
- **Radiant de bolso**: molde de missão com vaga preenchida pelo estado do jogo — "limpe o covil que você ainda não visitou", "entregue X pro NPC que você ajudou", "parente do inimigo morto volta". No Reino Minado, evento que reage à sua última ação vende mundo vivo sem roteiro novo.
- **Ímã de exploração + bússola de ponto não descoberto**: ícone vazado dizendo "tem algo ali" sem revelar o quê. Em mapa de grade, é névoa com promessa.
- **Dungeon com atalho de saída**: toda área fechada devolve o jogador perto da entrada. Regra barata, respeito enorme pelo tempo dele.
- **Um crafting por arquétipo se alimentando**: três sistemas que se melhoram criam build de artesão. Mas pôr teto multiplicativo e diminishing return — o loop do Skyrim é o aviso do que acontece sem freio (o Reino Minado já luta contra snowball; não importar o problema).
- **Olho de stealth / indicador único contínuo**: um ícone que abre comunica estado inteiro. Vale pra perigo, detecção, moral de tropa — qualquer sistema com gradiente.
- **Facção como identidade jogável**: grupo com sede, roupa, serviço exclusivo e linha curta de missões. No BuddyPoke, facção/clube com benefício social; no Reino Minado, ordem com perk próprio.
- **Livro/diário opcional com recompensa**: lore em item legível que também dá bônus pequeno. Profundidade pra quem quer, zero trava pra quem não quer.
- **Conteúdo como dado editável**: perk, item, missão e NPC em JSON/tabela, igual ao registro do Creation Kit e ao content pack do Stardew. É o caminho mais barato pra modding em jogo web — e pra você balancear sem recompilar.
- **Marco central + paleta fria com calor pontual** pra qualquer jogo 3D low-poly no navegador: navegação e foco sem HUD pesado.

## O que não copiar

- **Marcador pra tudo**: bússola que resolve a exploração transforma mundo em lista de tarefas. Dar direção e deixar o jogador ler o terreno pelo menos parte do tempo.
- **Ser líder de tudo sem consequência**: facção que não exclui nem reage quebra a crença no mundo. Escolha precisa fechar alguma porta, nem que seja pequena.
- **Loop multiplicativo sem teto**: alquimia×encantamento×ferraria sem freio aposenta loot, economia e dificuldade. Em jogo com ranking ou multiplayer, é morte do sistema.
- **Economia que morre no fim**: ouro infinito e lojista sem uso. Se dinheiro não compra decisão nova, ele vira número decorativo.
- **Combate duro e animação pobre** como "charme": em 2011 passava; hoje o jogador compara com action moderno. Escopo pequeno e golpe com peso > sistema enorme e mole.
- **Quest Radiant disfarçada de história**: molde repetido com nome trocado cansa rápido se prometer narrativa. Apresentar como trabalho pequeno, recompensar com exploração.
- **Mundo grande e vazio entre pontos**: distância sem evento é tempo morto. Densidade de decisão por minuto importa mais que km².
- **Save que quebra com mod/versão**: load order frágil é dívida técnica. Em jogo web, dado versionado e migração de save desde o dia um.

## Relação com as outras referências

- **Reino Minado**: a Pesquisa em constelação vem daqui; o freio anti-snowball é a correção do loop daqui.
- **Stardew Valley**: os dois vendem pertencimento a um lugar e progresso que aposenta trabalho manual — um quente e aconchegante, outro frio e solitário. Content pack de lá = plugin daqui: dado editável vira ecossistema.
- **Minecraft**: os dois viraram plataforma por modding; Skyrim com ferramenta oficial e mundo autoral, Minecraft com bloco e servidor. Ver `minecraft.md`.
- **Forager/Hydroneer**: automação e aposentar grind aparecem aqui como crafting que supera loot.

## Fontes

- Radiant AI, desenho de guardanapo e sistema de eventos: https://www.pcgamer.com/games/the-elder-scrolls/skyrims-version-of-radiant-ai-was-developed-from-a-drawing-todd-howard-made-on-a-napkin/
- Radiant Quest, storytelling ambiental e Creation Kit (entrevista Todd Howard): https://www.pcgamer.com/the-elder-scrolls-v-skyrim-todd-howard-interview/2/
- 18 habilidades, 180/251 perks, Legendary e treinadores: https://en.m.uesp.net/wiki/Skyrim:Perk
- Facções, olho de stealth e crafting por arquétipo: https://en.uesp.net/wiki/Skyrim:About
- Stealth: detecção, olho e estados do inimigo: https://sevenswords.uk/skyrim-stealth-mechanics-broken-down/
- Facções jogáveis e requisitos: https://skyrim.wiki.fextralife.com/Factions
- Shouts, Word Walls e almas de dragão: https://trakt.live/en/skyrim/lists/word-walls/
- Loop Fortify Restoration e condição do exploit: https://www.game-rack.com/en/articles/en-skyrim-alchemy-enchanting-loop-guide-919
- Modding: Creation Kit 2012, 70 mil mods no Nexus, Collections: https://en.wikipedia.org/wiki/Skyrim_modding
- Downloads de mods e escala do ecossistema: https://www.dualshockers.com/starfield-top-mod-charts-dominated-by-skyrim/
- Vendas acima de 60 milhões (2023): https://www.gamespot.com/articles/skyrim-is-now-within-the-top-10-best-selling-games-of-all-time/1100-6515101/
- História principal, de Helgen a Sovngarde: https://lorezilla.com/skyrim-main-quest-helgen-to-sovngarde
- Livros legíveis e lore dentro do jogo: https://screenrant.com/elder-scrolls-skyrim-books-skills-lore-history-fiction/
- Direção de arte, Adamowicz/Lederer e referências de dragão: https://nc.inverse.com/gaming/skyrim-art-interview-exclusive-nintendo-switch-2
- Concept art e processo da equipe de arte: https://bethesda.net/en-US/news/concept-to-character-creating-skyrims-artwork
- Artbook: ruínas como esqueleto, cidades e primeira parede de pedra: https://archive.org/stream/elder-scrolls-v-skyrim-collectors-edition-artbook/Elder%20Scrolls%20V%20Skyrim%20Collectors%20Edition%20Artbook_djvu.txt
- UI inspirada na Apple/iTunes e menu-bússola: https://gameinformer.com/games/the_elder-scrolls_v_skyrim/b/xbox360/archive/2011/01/28/skyrim-menu-system-overhaul
- Leitura da interface minimalista (prata sobre preto, bússola): https://designbycurio.com/learn/skyrim-bethesda-2011
