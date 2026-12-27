# Cookie Clicker — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-26. Análise a partir de fontes públicas (site oficial, página da Steam e análises de sistemas); nada aqui é cópia de arte, texto ou assets do jogo.

## O jogo em uma frase

Cookie Clicker (Orteil/DashNet, 2013, navegador) é o pai do idle/incremental: clicar num cookie gigante, comprar quem clica por você e ver o número crescer até o absurdo cósmico — a piada virou gênero.

## Pilar de design

- **A sensação é crescimento exponencial**: o produto não é cookie, é ver a ordem de grandeza mudar. Sempre a ~30 segundos da próxima compra.
- **Automação é a recompensa**: cada prédio substitui seu clique; o jogo é assistir seu próprio trabalho virar máquina.
- **Humor que escala com o número**: vovós viram culto, o jogo escorrega pro horror cósmico conforme a produção explode. A ficção acompanha a matemática.
- **Sem fim, sem derrota**: não há tela de vitória, só a próxima casa decimal. Progresso nunca é tirado, só convertido (prestige).

## Mecânicas centrais

1. **Clique → prédio → upgrade**: 20 tiers de prédios (cursor, vovó, fazenda, mina, fábrica, banco, templo... até portal e máquina do tempo), cada um produzindo cookies por segundo (CpS).
2. **Preço sobe 15% por unidade do mesmo tipo**: a curva clássica do gênero — comprar 10 custa ~4x as 10 anteriores, e a renda precisa acompanhar via upgrades.
3. **Upgrades que dobram**: centenas de upgrades, muitos dobrando a produção de um prédio inteiro; multiplicadores empilham e é aí que o número dispara.
4. **Golden cookies**: bônus temporário que aparece em lugar aleatório e some em segundos; é o motivo pra manter a aba visível e o clique ativo valer a pena.
5. **Prestige/ascensão**: resetar a run converte cookies da vida toda em heavenly chips e níveis de prestige (+1% permanente por nível), gastos numa árvore de upgrades que sobrevivem a todo reset. Custo do próximo nível cresce ao cubo.
6. **Conquistas como conteúdo**: 500+ conquistas que também dão bônus (leite) — meta de coleção que alimenta a economia.
7. **Sugar lumps**: recurso que leva ~24h pra amadurecer, sobe nível de prédio e destrava minigames (jardim, bolsa, panteão, grimório). É o relógio que traz o jogador de volta amanhã.
8. **Grandmapocalypse**: virada de tema jogável — vovós viram ameaça, golden cookies viram wrath cookies (ajudam ou atrapalham), wrinklers comem produção e devolvem mais ao estourar.
9. **Números com nome**: mil, milhão, bilhão... até nomes inventados pra 10^300. A escala vira linguagem e piada.

## Essência técnica

- **Tecnologia**: JavaScript puro numa página só, sem conta e sem login; save no navegador com exportação por código. Versão Steam adiciona cloud, mods via Workshop e música do C418.
- **Loop**: tick fixo de 30 passos/segundo com catch-up limitado (aba em segundo plano não quebra a conta nem gera infinito); renda recalculada só quando algo muda, não a cada frame.
- **Save**: texto compacto serializado; autosave periódico. Simples, portável, à prova de servidor fora do ar.
- **UI**: três colunas (cookie, notícias/centro, loja), ícone pequeno pra tudo, tooltip com a conta feita (custo, produção, tempo pra se pagar). A interface É o jogo.
- **Conteúdo como dado**: prédios, upgrades e conquistas são listas enormes e baratas de expandir; o jogo é atualizado há mais de uma década assim.

## O que aproveitar nos jogos do Ginzu

- Curva de preço +15% por unidade e upgrade que dobra: a matemática base de qualquer idle/economia web.
- Prestige que converte progresso em bônus permanente: reset sem sensação de perda (o Reino Infinito já flerta com isso via selos).
- Golden cookie = evento raro clicável que recompensa estar olhando; serve em qualquer jogo idle/roguelite.
- Sempre a 30 segundos da próxima coisa: calibrar custo pra próxima recompensa estar sempre perto.
- Conquista que paga bônus de verdade, não só troféu.
- Recurso de relógio real (sugar lump) pra retorno diário — usar com moderação e sem punir quem falta.
- Save local compacto + exportação: fricção zero, sem conta, perfeito pra web.
- Tema que muda com a escala: o mundo reagindo ao tamanho do seu império.

## Cuidados (o que as críticas apontam)

- Sem objetivo final, o fim de jogo vira só esperar número; minigame e prestige seguram, mas a repetição aparece.
- Otimização vira planilha: quem calcula CpS por cookie gasto joga outro jogo que quem clica por diversão.
- Relógio de 24h pode virar obrigação diária se mal dosado.
- Números gigantes perdem significado rápido; nome e formatação precisam acompanhar.

## Design visual e estética: como os ícones são feitos

O Cookie Clicker não é pixel art de grade rígida, apesar da tag na Steam: é **clip-art pintado macio** — contorno grosso, sombreamento suave, luz quente vindo de cima, sem perspectiva compartilhada entre os ícones. A identidade vem da repetição disciplinada de um formato pequeno, não de um estilo de renderização sofisticado. É o modelo mais próximo de um jogo web do Ginzu: tudo é ícone, painel e número.

### Quem fez e qual é o pipeline

- O crédito do jogo é de **Orteil e Opti** (DashNet); a arte foi desenhada ao longo de mais de uma década de atualizações, no mesmo traço, o que explica a coesão apesar da quantidade absurda de conteúdo. Não encontrei fonte pública confiável sobre qual editor de imagem eles usam — o pipeline visível é o formato dos arquivos, não a ferramenta.
- **Conteúdo novo = uma célula nova no atlas.** Uma análise que mediu os arquivos da versão web ([Game Design Lab](https://teemo.dev/game-design/cookie-clicker/systems/art-direction-and-visual-language/)) encontrou uma única folha de ícones de 1728×1776 px com **1.332 células de 48×48** carregando upgrades, conquistas, símbolos de tooltip, sabores de leite e partículas — e só **73 arquivos de imagem** no jogo inteiro. Adicionar um upgrade é desenhar uma célula e registrar a coordenada dela no dado do item.
- A folha de prédios usa célula de **64×64** em 4 colunas: ícone pintado, **silhueta preta do mesmo desenho** (prédio ainda bloqueado), e o par da temporada de April Fools. Desbloquear é um fade da silhueta pra versão pintada. A vovó é o único prédio cujo ícone muda por regra: rostos alternativos conforme o Grandmapocalypse avança, incluindo uma versão "sobrancelha levantada" pra quem desliga o conteúdo assustador nas opções — acessibilidade resolvida com um desenho a mais, não com shader.

### A hierarquia de tamanho: um herói, resto pequeno

- O **cookie gigante é o único asset em 2×**: arquivo de 512×512 desenhado a 256 px, pra continuar nítido enquanto o clique o escala (squash). Todo o resto é desenhado no tamanho de exibição ou abaixo. O orçamento de arte é gasto num lugar só: o objeto que dá nome ao jogo.
- Ícone de upgrade/conquista é 48×48 dentro de uma moldura de 60×60 com três estados (bloqueado, comprável, destacado). Linha de loja é um tile rígido de 300×64 com textura repetida em variantes, opacidade menor quando não dá pra comprar, brilho no hover sem mudar o tamanho da linha. Nada na UI muda de footprint por estado — só cor e luz.
- Três colunas fixas (cookie, centro, loja) e nada animado invade a loja. O contador de cookies tem contorno preto e placa escura atrás porque fica sobre o cookie e os cursores girando: número importante ganha "armadura" visual.

### Paleta: marrom de padaria, duas cores de sinal

- A base é **marrom e dourado quentes** em tudo; sobram exatamente duas cores de sinal: **dourado = recompensa** (golden cookie, halo e vinheta dourados durante buff bom) e **vermelho = perigo** (wrath cookie é a mesma silhueta em vermelho com rosto, vinheta vermelha e pulso invertido durante buff ruim). Como o fundo nunca usa essas cores pra outra coisa, o estado do buff se lê pela visão periférica, sem ler texto — perfeito pra jogo que vive em aba de fundo.
- Estado é **desenhado, não filtrado**: prédio bloqueado é silhueta pintada ao lado do ícone, moldura de upgrade muda de célula, vovó troca de rosto. O jogo quase não usa filtro de cor em tempo real pra comunicar estado.

### Animação e VFX: orçamento em camadas

- Animação tem teto explícito por camada: o cenário dos prédios redesenha no máximo a cada terceiro frame (10 fps contra os 30 do cookie), e sem o "Fancy graphics" cai pra ~1 fps. Partículas são um **pool fixo de 64 sprites** reciclando a mais antiga. É economia de navegador levada a sério: o jogo precisa rodar leve numa aba esquecida aberta.
- A ideia visual mais barata do jogo: as **migalhas que caem são sorteadas dos ícones de cookie que o jogador já comprou**. A recompensa visual cresce com a coleção sem custo de arte novo — reaproveitamento de ícone como celebração.
- Tipografia: título em Merriweather com sombra suave, corpo em Tahoma, contador opcional em fonte monoespaçada pra dígito não pular de largura. Fonte de sistema no corpo é decisão de legibilidade e peso zero de download.

### Regras práticas pra pegar (ícone como conteúdo)

1. **Um atlas, uma célula-base**: defina 48×48 (ou o tamanho do seu ícone) e faça upgrade, conquista, item e partícula serem coordenadas numa folha só. Conteúdo novo vira desenho + linha de dado, igual ao Reino Minado com tesouro e construção.
2. **Gaste o orçamento num herói só**: o objeto central (cookie, reino, personagem do BuddyPoke) ganha o asset 2× e a animação caprichada; o resto nasce no tamanho final.
3. **Silhueta preta = bloqueado**: desenhe a versão silhueta ao lado do ícone na mesma folha. Serve pra construção trancada, carta não desbloqueada no Halloween Brasileiro e cosmético do BuddyPoke.
4. **Reserve duas cores de sinal e nunca as gaste em decoração**: uma pra recompensa, uma pra perigo. Todo o resto da paleta pode ser quente e bagunçado que o sinal continua legível de relance.
5. **Estado troca o desenho, não o filtro**: rosto da vovó, moldura da caixa, opacidade da linha. Filtro em tempo real é pra efeito, não pra informação.
6. **Reaproveite ícone como partícula/celebração**: migalha, confete e recompensa visual saem do atlas que já existe.
7. **Teto de animação por camada + opção de reduzir**: cenário lento, herói fluido, pool fixo de partículas e um toggle tipo "Fancy graphics" pra celular fraco.
8. **Número importante com contorno e placa atrás**, e fonte monoespaçada opcional onde o dígito muda toda hora.

### O que não copiar

- A falta de grade e perspectiva compartilhada funciona porque é tudo ícone solto em painel; num mapa como o do Reino Minado, misturar resolução e ângulo vira remendo (a lição do Stardew é o oposto).
- A densidade de texto e tooltip: quem não lê, não entende metade dos upgrades. Ícone sozinho não carrega regra complexa — no Halloween Brasileiro, carta precisa de forma e símbolo antes do texto.
- O visual "clip-art de navegador" sem direção forte envelhece como genérico; o que salva o Cookie Clicker é a paleta quente consistente e o humor, não o traço.

## Narrativa, missões e mundo

Cookie Clicker não tem cutscene, diálogo, texto de missão nem personagem nomeado que fale — e mesmo assim tem uma das ficções mais citadas dos indies. A história mora em três lugares: **nome das coisas, manchete de jornal e um único evento de enredo** que o jogador compra sem perceber ([análise narrativa](https://teemo.dev/game-design/cookie-clicker/systems/narrative-theme-and-worldbuilding/)).

### A história dentro do jogo

- **Premissa**: você faz cookies. Ninguém pede, ninguém explica por quê. A padaria cresce de cursor e vovó pra fazenda, mina, fábrica, banco, templo, torre de mago, nave, laboratório de alquimia, portal, máquina do tempo, condensador de antimatéria, prisma, motor fractal, console JavaScript, idleverse (farmar outros jogos idle), cortex baker e, por último, **"Você"** — o vigésimo e último prédio, uma silhueta escura de olhos acesos que clona o jogador. A escalada tem punchline: o fim da cadeia de produção é a pessoa segurando o mouse.
- **Arco**: comédia doméstica escorregando pra horror cósmico conforme o número explode. As manchetes vão de "seus cookies são falados a milhas" até deuses anciões acordando pra provar, cookies ganhando consciência e o universo virando massa. O arco é indexado por **um logaritmo**: quantos dígitos tem o total de cookies define em que degrau da história você está.
- **O evento de enredo — Grandmapocalypse**: ao comprar a cadeia de pesquisas do centro de bingo (a partir de 1 quatrilhão de cookies, cada pesquisa esperando 30 minutos reais pra aparecer), as vovós despertam em estágios (Awoken, Displeased, Angered): o rosto muda, golden cookie vira wrath cookie, wrinklers grudam no cookie gigante e drenam produção. É o único momento em que a ficção vira mecânica nova — e ele é **comprado, um upgrade inocente de cada vez**, com um único aviso de confirmação no caminho ("comprar isso terá resultados inesperados"). Dá pra apaziguar temporariamente (Elder Pledge, cada vez mais caro) ou encerrar de vez pagando 5% da produção pra sempre (Elder Covenant).
- **Final**: não há tela de vitória. Ascensão (prestige) reembala o reset como transcendência, com dragão Krumblor e registro celestial. O "final" narrativo é a piada do prédio "Você" e a manchete que sugere parar de jogar.

### Construção de narrativa: como é contada

- **Manchete (news ticker) como narrador**: uma linha a cada ~10 segundos, sorteada entre falas de vovó e manchetes que só falam de prédios que você possui — comprou a mina, começam as notícias da mina. O jornal local reporta o efeito da sua padaria na sociedade, em tom sério de paródia corporativa, e é esse tom morto que faz o horror pousar quando o registro muda.
- **Flavor text em tudo**: centenas de frases curtas, uma por upgrade e conquista, com trocadilho, referência e callback. Nenhuma carrega regra; todas carregam tom. É lore de item no formato mais barato possível: uma linha no tooltip que o jogador já ia ler pra ver o preço.
- **Nome como compressão**: a lista de prédios ordenada por preço é também ordenada por absurdo — mão, casa, terra, planeta, física, cosmologia, mente, você. Quem nunca leu um número sabe que mina produz mais que fazenda porque a ficção codifica o salto de escala. Trocar os nomes por "Produtor Tier 1–20" tornaria a mesma matemática opaca.
- **Estrutura cíclica e emergente**: não há ramificação; há escalada dentro da run e reset com memória entre runs (ascensão). O jogador não é herói nem vilão nomeado — é o dono da padaria e, no fim, o produto. A sátira a jogo repetitivo que o público lê no jogo foi, segundo o Orteil, acidental: nasceu como piada. O texto seco deixa espaço pro jogador projetar a interpretação.

### Construção de missões: objetivo sem quest log

- Não há missão dada por NPC; há **escada de objetivos autoimpostos**: próximo prédio, próximo upgrade que dobra, próxima conquista, próximo nível de prestige, sugar lump amadurecendo em ~24h. A apresentação é a própria loja: silhueta do prédio bloqueado mostra o futuro, preço mostra a distância.
- **Rastreamento é o número**: contador, CpS e tooltip com "tempo pra se pagar" dizem exatamente onde você está. Conquista funciona como quest retroativa — completa sem saber, recebe bônus de verdade (leite) e uma frase de flavor como recompensa narrativa.
- **Falha quase não existe**: wrath cookie pode dar efeito ruim temporário, wrinkler drena até ser estourado (e devolve com juros). O Grandmapocalypse é a única "consequência" de verdade, e mesmo ela é uma troca voluntária e reversível: produção visível agora contra pagamento maior depois e buffs mais selvagens. Missão que muda o mundo aqui é a cadeia de pesquisa: comprar muda fundo, rosto das vovós, manchetes e regras do golden cookie — o mundo reage porque você pagou pela reação.

### Construção de mundo

- **Geografia é a loja**: não há mapa; há camadas de realidade empilhadas por preço. O "mundo" é o que as manchetes reportam — cidade, planeta, cosmos, Cookieverse do outro lado do portal — sempre reagindo ao tamanho da sua produção. Facção, na prática, é uma só: as vovós e suas matriarcas anciãs, que começam como mão de obra e viram culto/ameaça.
- **Segredo e exploração** são de coleção e easter egg: conquistas sombra (injustas de propósito), temporadas do calendário real (Halloween, Natal, April Fools com ticker inteiro trocado), nomes de padaria que disparam efeito escondido. Explorar é fuçar a lista, não andar pelo mapa.
- O mundo reage ao jogador em tempo real via manchete e rosto da vovó: é feedback de estado disfarçado de jornalismo. Pouquíssimo texto, lido de relance, em aba de fundo.

### O que pegar pros projetos do Ginzu (e o que não copiar)

- **Nome de prédio/item como escada de escala e de história**: no Reino Minado, construção e tesouro ordenados por nome já contam a progressão antes do número; nome bom é tutorial disfarçado.
- **Ticker de manchetes reagindo ao estado**: uma linha rotativa no Reino Minado ("camponeses viram fumaça no covil ao norte") ou no BuddyPoke custa uma lista de frases com condição, e dá mundo sem cutscene. Manchete só do que o jogador já desbloqueou.
- **Um evento de enredo comprado por limiar econômico**, com aviso único e consequência mecânica reversível: a virada de tema (vovó → culto) é o modelo pra um bioma/chefe do Reino Minado mudar regra e visual ao mesmo tempo.
- **Flavor de uma linha em todo upgrade/conquista**: tom e humor pelo preço de uma string no dado que já existe.
- Não copiar: ausência total de objetivo declarado funciona porque o número é o objetivo; jogo com decisão (deckbuilder, party game) precisa de meta legível. E horror/comédia só por texto exige escrita afiada em volume — frase fraca repetida a cada 10 segundos cansa rápido; o pool precisa crescer com o progresso, como o deles.

## Fontes

- Jogo oficial no navegador: https://orteil.dashnet.org/cookieclicker/
- Portal oficial: https://cookieclicker.com/
- Página na Steam: https://store.steampowered.com/app/1454400/Cookie_Clicker/
- Visão geral: https://en.wikipedia.org/wiki/Cookie_Clicker
- Análise de sistemas: https://teemo.dev/game-design/cookie-clicker/systems/game-overview/
- Direção de arte e atlas de ícones (Game Design Lab): https://teemo.dev/game-design/cookie-clicker/systems/art-direction-and-visual-language/
- Narrativa, tema e mundo (Game Design Lab): https://teemo.dev/game-design/cookie-clicker/systems/narrative-theme-and-worldbuilding/
