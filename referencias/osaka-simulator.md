# Osaka Simulator — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-29, a partir do vídeo que ele achou legal e da página https://osakasimulator.pages.dev/. Análise de fontes públicas; nada aqui é cópia de arte, texto ou assets. **É referência de mecânica, não de personagem**: Osaka e Azumanga Daioh têm dono — nos projetos do Ginzu, o personagem tem que ser próprio (o mini-me dele, um mascote original, um NPC do BuddyPoke), nunca a Osaka.

## O jogo em uma frase

*Ayumu Kasuga's Mail Order Life* (春日歩の通販生活, *Kasuga Ayumu no Tsūhan Seikatsu*, apelidado de *Tsu-han*, *Virtual Osaka* e, no Ocidente, *Osaka Simulator*) é um fan game doujin da hirahira.net pra Windows, com versões de abr/2003 e dez/2003 e versão final datada de 28/01/2004 nas bases de jogos: um **virtual pet / mascote de desktop em 3D** em que a Osaka, de *Azumanga Daioh*, mora num quartinho, vive a vida dela sozinha, sai de vez em quando e volta com dinheiro, e o único trabalho do jogador é clicar nos anúncios da TV pra comprar itens que aparecem no quarto — e depois assistir ela interagir com eles do jeito dela.

## Pilar de design

- **Observar em vez de controlar**: você não anda com ela, não escolhe a tarefa, não força interação nenhuma. A diversão é ver o que ela resolve fazer. O "input" do jogador é curadoria (o que entra no quarto), não comando.
- **Personagem autônoma com repertório**: ela dorme, balança na cadeira (e cai), toca bateria, usa o computador, sonambula, dorme embaixo do kotatsu. Cada item comprado entra no repertório de comportamentos possíveis — comprar conteúdo é comprar cena futura.
- **Loja diegética**: não existe tela de loja. A loja é o programa de vendas da TV do quarto, apresentado pelo Chiyo-chichi, e a oferta some se você não clicar a tempo. O menu de compra faz parte do cenário.
- **Progresso visível no ambiente**: não há nível, barra ou inventário como troféu principal — o quarto enchendo de tralha **é** a tela de progresso. Dá pra ler quanto você jogou só olhando a foto do quarto.
- **Humor por observação**: a piada não é um diálogo escrito, é ela usando o objeto errado, na hora errada, com a cara mais calma do mundo. O jogo gera GIF sozinho — e foi assim que ele sobreviveu 20 anos.

## Origem e contexto: por que a Osaka sustenta isso

- **Doujin de verdade**: feito por fã (hirahira.net), vendido/distribuído no circuito doujin japonês — existe até CD da versão final circulando em loja de usados no Japão, descrito como "real-time 3D desktop entertainment" pra Windows 98SE/ME/2000/XP. Não é produto oficial de *Azumanga Daioh*.
- **Quem é a Osaka**: Ayumu Kasuga, aluna transferida da cidade de Osaka. As colegas esperavam a estereotipada osakense barulhenta e piadista; ganharam o oposto — lenta, sonhadora, distraída, dorme na aula, péssima em esporte, e com uma lógica própria que produz non-sequiturs (frases que chegam de outro planeta) e, de vez em quando, acerta um enigma que ninguém mais acerta. O apelido "Osaka" pegou justamente pelo contraste.
- **Por que ela é perfeita pra virtual pet**: o humor dela já é, na obra original, "assistir uma mente funcionando em outra frequência" — pausa longa, olhar vazio, ideia absurda levada a sério. Um jogo em que você só observa uma personagem fazendo coisas estranhas com objetos é basicamente um episódio de *Azumanga* sem roteiro. Personagem genérica não sustentaria: sem a personalidade, sobra uma boneca andando num quarto.
- A própria intro traduzida na página pages.dev resume a premissa: ela ama TV shopping, perde a noção do tempo vendo anúncio, esquece a lição de casa, **nunca lê o manual** do produto que chega e por isso usa tudo errado — "por favor, cuide dela". O uso errado é o sistema de humor declarado.

## Como circula hoje: preservação e reimplementação

- **Página explicativa em inglês** (osakasimulator.pages.dev): resume o jogo e traz a intro/overview traduzidos. Nas fontes abertas nesta pesquisa **não apareceu tradução oficial do jogo nem patch de tradução verificado** — o que circula em inglês é a explicação, não necessariamente o executável traduzido.
- **Internet Archive**: guarda duas versões (standalone e instalador). O instalador pede locale japonês temporário e permite rodar como **screensaver**; o original roda melhor em PC de meados dos anos 2000 com Windows XP, tem problema de velocidade em PC moderno (fullscreen rápido demais; modo janela via `tsu_han.cfg` ajuda), glitch gráfico que às vezes resolve com compatibilidade XP SP2, e não roda em Windows 98 ou inferior segundo a página do arquivo (o anúncio do CD lista 98SE — versões/instaladores diferentes, trate com desconfiança).
- **GIF e vídeo como distribuição**: boa parte da fama atual vem de clipes curtos — ela balançando um sabre de luz, andando com faca de cozinha (referência a uma cena do anime), dormindo no kotatsu, caindo da cadeira. O jogo é naturalmente "clipável": cena curta, legível sem contexto, engraçada muda.
- **Reimplementações recentes (2026)**: projetos de fãs reescrevem o motor pra rodar em máquina moderna — o OpenOsaka (Rust + wgpu, Linux/Windows, janela ou papel de parede animado) e recompilações em C++ aparecem nas buscas. O padrão saudável deles: **código aberto, zero arquivo original** — você importa a sua cópia do jogo. É o modelo certo de preservação pra fan game com personagem alheio: o motor é seu, o conteúdo não.

## O loop idle / virtual pet

1. **Ela vive**: rotina e eventos sorteados no quarto — dormir, sentar, balançar, mexer nos objetos que já tem. Você assiste; no máximo move a câmera.
2. **Ela sai**: de vez em quando ela sai do quarto (as fontes especulam "talvez um bico/trabalho de meio período" — o jogo não confirma) e volta com dinheiro. A renda é automática e fora de tela: o mundo lá fora é uma caixa-preta que paga.
3. **A TV anuncia**: o programa de vendas mostra um item com o Chiyo-chichi; se clicar na caixa de compra antes da oferta acabar, ela compra; se ignorar, a oferta some. Sem dinheiro, a compra é recusada.
4. **O item aparece no quarto** e, com o tempo, ela passa a interagir com ele — no ritmo e do jeito dela, sem você poder mandar.
5. Volta pro passo 1, com um quarto um pouco mais cheio e um repertório de cenas um pouco maior.

Segundo a documentação do OpenOsaka (que reproduz o comportamento original no preset `original`), ela começa com **¥50.000**, o progresso salva automaticamente e até o **final é uma oferta da loja da TV** — ou seja, o catálogo é finito e "zerar" é comprar o item certo, não vencer um chefe.

### Por que quase zero input funciona

- **Expectativa baixa, surpresa alta**: como você não manda, qualquer coisa que ela faz é "ela quis fazer isso" — a autonomia cria a ilusão de vida. Se você pudesse clicar "use o sabre de luz", a mesma animação viraria só um botão.
- **Antecipação em vez de ação**: o prazer é esperar a próxima cena e a próxima oferta. É o mesmo motor de idle game, mas a moeda é cena engraçada, não número subindo.
- **Companhia, não tarefa**: screensaver, janela no canto, papel de parede — o jogo foi feito pra ficar aberto enquanto você faz outra coisa e ser olhado de relance. Ele compete com "deixar uma aba aberta", não com um jogo de ação.
- **Sessão sem compromisso**: abrir, ver o que mudou, talvez comprar um item, fechar. Sem punição por ausência, sem energia, sem streak. Voltar é sempre ganho líquido.

## Economia de encomenda (a loja é a TV)

- **Renda passiva narrativa**: o dinheiro não vem de clique nem de farm — vem dela sair e voltar. Isso amarra a economia à personagem: você não enriquece, *ela* trabalha (ou seja lá o que ela faz lá fora).
- **Oferta temporária cria decisão**: o anúncio aparece e some. Comprar agora ou esperar juntar pra algo melhor? Como você não controla quando ela ganha mais, cada oferta é uma microdecisão de oportunidade — FOMO leve, sem punição dura, porque outra oferta vem depois.
- **Catálogo como conteúdo**: item, roupa, acessório e móvel. Alguns são referência direta ao anime (a faca de cozinha), outros são aleatórios (sabre de luz). Cada compra é permanente e visível — nada de consumível que some.
- **Preço é portão de ritmo**: com saldo inicial alto (¥50.000) e renda pingando, o jogo controla a velocidade em que o quarto enche. Encher rápido demais acabaria com a graça em uma tarde; o desenho certo é "um item novo de vez em quando" por muito tempo.
- **Sem otimização**: não há build, combo de preço nem investimento. A economia existe só pra espaçar as novidades — é um relógio disfarçado de carteira.

## Interação emergente com objetos

- **Item novo = comportamento novo**: o valor do item não é estatística, é a animação/cena que ele destrava. Comprar é desbloquear comportamento, igual ao upgrade do Forager que muda o que a picareta faz em vez de dar +10%.
- **Uso errado como piada**: a premissa declarada é que ela não lê manual. O objeto de cozinha vira brinquedo, o item sério vira cena absurda. Pra projeto próprio: desenhe a interação "errada" de propósito, ela é mais engraçada e mais memorável que o uso certo.
- **Combinação é leitura, não sistema confirmado**: nas fontes não há um sistema de crafting/combo entre itens documentado. O que existe é acúmulo — quarto cheio gera cena mais rica porque há mais objetos sorteáveis e mais contraste visual. Se for copiar, combinação de verdade (item A + item B = cena C) é uma evolução sua, não algo que o original prove.
- **O quarto como registro**: cada objeto conta "eu estava aqui quando isso chegou". É save file visual — e também o motivo de screenshot do quarto funcionar como troféu compartilhável.

## Arte e apresentação: é 3D de desktop, não sprite 2D

Correção importante pra quem só viu GIF: **não é quarto 2D com sprite**. É um quartinho **3D em tempo real** (modelo 3D simples, câmera que orbita e dá zoom — arrastar gira, rodinha aproxima), pensado como mascote de desktop dos anos 2000:

- **Janela como parte do charme**: o painel original (documentado pela reimplementação) oferece resoluções 640×480 / 800×600 / 1280×1024, janela recortada em formato de balão de fala, janela normal ou fullscreen sem borda, "sempre no topo" e câmera automática ou manual. Ou seja: ele foi desenhado pra morar num canto da tela, por cima do seu trabalho, igual a um bichinho de estimação digital da época.
- **Modelo simples, animação legível**: personagem chibi de modelo low-poly com animação corporal exagerada o bastante pra ler em janela pequena — balançar, cair, dormir, empunhar objeto. Em tamanho pequeno, silhueta e movimento contam mais que textura. (A física de cabelo/vestido que o OpenOsaka anuncia é acréscimo moderno da reimplementação, não do original.)
- **Menu escondido**: clique direito abre o painel (saldo, progresso, resolução, som liga/desliga, sair). HUD quase zero durante a observação — a tela é o quarto, não a interface.
- **Som**: há opção de som no painel original e arquivos de som no pacote do jogo, segundo as reimplementações. **Voz dublada não foi verificada** nas fontes abertas — não assuma falas gravadas; trate como efeito sonoro até prova em contrário.
- **Velocidade atrelada ao frame**: o original roda um update por frame apresentado, por isso em PC moderno ele acelera demais. Lição técnica clássica: idle que vai viver anos precisa de relógio próprio, independente de FPS.

## Narrativa, missões e mundo

- **História**: quase nenhuma — e é de propósito. A intro é um conto de fadas de meia página ("era uma vez uma jovem chamada Ayumu Kasuga... ela ama TV shopping... por favor, cuide dela"). Não há arco, vilão ou objetivo declarado além de encher o quarto e, no fim, comprar a oferta final da TV.
- **Missões**: não há quest log. A "missão" é a próxima oferta: um objetivo temporário, opcional e sem punição por ignorar. É o Help Wanted do Stardew reduzido ao osso — um pedido por vez, direto no cenário.
- **Mundo**: um quarto. O fora (escola, trabalho, rua) existe só como ela saindo pela porta e voltando com dinheiro. Mundo mínimo viável: um cômodo bem povoado de objetos interativos vale mais que um mapa grande vazio, porque cada metro quadrado pode gerar cena.
- **Narrativa emergente**: a história que o jogador conta depois ("ontem ela dormiu no kotatsu, hoje caiu da cadeira com o sabre") é gerada pelo sorteio de comportamentos + o estado do quarto. Roteiro zero, anedota infinita — desde que o repertório de cenas seja grande e variado.

## O que pegar pros projetos do Ginzu

- **Ginzu's Room (quarto-CV 3D)**: é o parente mais próximo. Hoje os objetos são clicáveis e abrem projeto; a lição do Osaka é o **mini-me morando no quarto** — andando, sentando na cadeira (a animação CADEIRA já existe!), mexendo nos objetos dos projetos quando ninguém clica. Visitante que só observa já recebe cena; quem clica, navega. Quarto que se mexe sozinho prende o olho muito mais que vitrine estática.
- **Mini-me (personagem PS1)**: ele já é um personagem próprio com identidade visual forte — é o candidato natural a "mascote autônomo". Repertório de idle bobo (tropeçar, cochilar, mexer num objeto do cenário, olhar pra câmera) transforma modelo 3D em companhia. E sendo personagem dele, não há problema de direito autoral.
- **Reino Minado (idle/roguelite)**: três lições diretas — (1) **loja diegética**: em vez de painel genérico, a oferta pode vir de um mercador que aparece no mapa, com tempo pra decidir; (2) **progresso visível no ambiente**: construção comprada tem que mudar a cara do reino e gerar comportamento (camponês usando o moinho novo), não só número; (3) **item que vira cena**: recompensa que destrava comportamento dos peões vale mais que +X% silencioso.
- **BuddyPoke Party**: NPC/mascote autônomo na tela inicial ou na loja — personagem que vive no espaço, reage a item comprado na loja (veste, usa, tropeça) e gera cena compartilhável. A loja dele já vende roupa/acessório: faltar só o personagem **usando** a compra sozinho, sem o jogador mandar, pra compra virar anedota.
- **Regras práticas que saem daqui**:
  1. Autonomia primeiro: tabela de comportamentos sorteados com peso e cooldown, personagem nunca parado olhando pro nada por muito tempo.
  2. Toda compra muda o cenário **e** adiciona comportamento — se só muda número, é loja comum.
  3. Oferta temporária no mundo (TV, mercador, sino da vila) em vez de menu: decisão com relógio leve, sem punição.
  4. Uso errado engraçado desenhado de propósito pra pelo menos parte dos itens.
  5. Sessão de relance: abrir e em 5 segundos já ter algo acontecendo; fechar sem culpa; voltar e ver o que mudou.
  6. Janela/canto de tela como formato: companhia digital mora ao lado do que a pessoa já está fazendo.

## Cuidados (armadilhas)

- **Idle sem novidade vira tela morta**: o repertório de cenas é finito. Quando o jogador já viu todas as interações e comprou todos os itens, sobra um quarto bonito e parado. Quem copiar precisa planejar o fim (oferta final, como o original) ou uma fonte contínua de novidade (item sazonal, comportamento raro, mod de conteúdo como dado).
- **Dependência de personagem alheio**: o jogo só funciona porque a Osaka já vem com personalidade pronta na cabeça do fã. Copiar a mecânica com personagem sem graça expõe o vazio; copiar a personagem é problema de direito autoral. O caminho é personagem próprio com personalidade desenhada (o mini-me já tem caminho andado).
- **Conteúdo finito de itens**: catálogo fechado = data de validade. Preço e renda só espaçam o fim, não eliminam. Se a ideia é companhia de longo prazo, o catálogo precisa crescer ou o comportamento precisa combinar itens de jeitos novos.
- **Autonomia demais frustra quem quer jogar**: quem abre esperando controle acha o jogo "quebrado". A página e a intro deixam claro ("por favor, cuide dela", "mais virtual pet que jogo") — expectativa alinhada é parte do design. Quem copiar tem que vender observação, não gameplay.
- **Técnica que envelhece mal**: velocidade atrelada a frame, instalador dependente de locale, fullscreen que quebra em hardware novo. Companhia digital que não abre no PC atual deixa de ser companhia. Relógio fixo, janela redimensionável e save simples são o que mantém o bichinho vivo por décadas.

## Lacunas honestas desta pesquisa

- O vídeo indicado pelo Ginzu (https://www.youtube.com/watch?v=jJEs5Q0mI-c) só rendeu título e descrição na leitura de página — **sem transcrição**, então nada aqui foi afirmado a partir do conteúdo falado dele.
- Não foi encontrada lista completa e verificada de itens/preços do catálogo; os exemplos citados (sabre de luz, kotatsu, faca de cozinha, bateria, roupas/acessórios/móveis) são os que as fontes nomeiam.
- Não foi verificado se há voz gravada da personagem; só a existência de som (opção no painel e arquivos de som citados pelas reimplementações).
- A data de 28/01/2004 e o saldo inicial de ¥50.000 vêm de base de jogos e da documentação da reimplementação, não de fonte primária da hirahira.net, cujo site original não foi acessado nesta pesquisa.

## Fontes

- Página do jogo (resumo: doujin hirahira.net 2004, Windows, loop da TV e dos itens, "mais virtual pet que jogo"): https://osakasimulator.pages.dev/
- Intro/overview traduzidos (premissa, não lê manual, comprar antes do Chiyo-chichi sair): https://osakasimulator.pages.dev:443/intro
- Vídeo indicado pelo Ginzu (só título/descrição acessíveis, sem transcrição): https://www.youtube.com/watch?v=jJEs5Q0mI-c
- Preservação, versões standalone/instalador, screensaver, problemas em PC moderno: https://archive.org/details/osakasimulator
- Título original, apelidos, atividades, itens/roupas/móveis, cenas famosas em GIF: https://azumanga-daioh-fanon.fandom.com/wiki/Ayumu_Kasuga%27s_Mail_Order_Life
- Versões abr/2003, dez/2003 e final, plataforma Windows: https://gamesdb.launchbox-app.com/games/details/395139-ayumu-kasugas-mail-order-life-final
- Data de lançamento 28/01/2004: https://novogamer.com/games/ayumu-kasugas-mail-order-life
- CD doujin da versão final, "real-time 3D desktop entertainment", Windows 98SE/ME/2000/XP: https://www.suruga-ya.com/en/product/186006194
- Quem é a Osaka (transferida, contraste com o estereótipo, distraída, non-sequiturs): https://en.wikipedia.org/wiki/List_of_Azumanga_Daioh_characters
- Reimplementação OpenOsaka (motor aberto, importar a própria cópia, preset original com ¥50.000): https://github.com/ptkmtavares/openosaka
- Como joga segundo a reimplementação (não controla ela, câmera, oferta da TV, final como oferta, painel original, resoluções, som): https://ptkmtavares.github.io/openosaka/play/Playing.html
