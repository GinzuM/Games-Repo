# Stardew Valley — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-27 ("documentar bem com tudo que achar sobre mecânicas"). Análise a partir de fontes públicas (entrevistas do Eric Barone, wiki e análises de sistemas); nada aqui é cópia de arte, texto ou assets do jogo. É a referência-mãe do visual que o Reino Minado adotou em 27/12/2026: grade reta, verde quente, cerquinha de madeira, terra sob construção, camponês de chapéu de palha.

## O jogo em uma frase

Stardew Valley (ConcernedApe, Eric Barone solo, 2016) é o simulador de fazenda e vida no interior que pegou a fórmula de Harvest Moon e tirou o relógio da garganta: você herda uma fazenda, planta, cria animal, pesca, minera, faz amizade com a cidade e restaura o Centro Comunitário — sem prazo, sem game over, no seu ritmo, mas com um dia tão bem desenhado que "só mais um dia" vira madrugada.

## Pilar de design

- **Sem pressa, mas com relógio**: diferente dos Harvest Moon antigos, que podiam acabar depois de dois anos, Stardew é aberto — Barone quis que ninguém se sentisse apressado. A pressão não vem de um fim, vem do dia: energia e hora limitadas transformam cada dia numa decisão de alocação ("hoje eu planto, pesco ou desço a mina?").
- **Sistemas que se alimentam**: nenhum sistema sozinho é genial — agricultura é simples, combate é básico, pesca é um minigame. O gênio é a integração: pescar rende peixe pra cozinhar, cozinhar dá buff pra minerar, minerar dá minério pra melhorar ferramenta, ferramenta melhor expande a fazenda. Tudo que você faz destrava ou barateia outra coisa.
- **Progresso que aposenta trabalho manual**: regar na mão → sprinkler; andar a pé → cavalo, carrinho de mina, obelisco; colher um por um → Junimo Hut. A recompensa do grind é parar de fazer o grind — mesma lição do Hydroneer e do Forager.
- **Metas em camadas, sempre uma visível**: bundle do Centro, coração do vizinho, nível da habilidade, andar da mina, festival da estação. Nunca falta um "só mais um", e quase toda meta é escolhida pelo jogador, não imposta.
- **Aconchego como sistema**: cor quente, música calma, NPC com rotina e aniversário, chuva que rega a plantação. O jogo vende pertencimento a um lugar, não vitória.

## O relógio: dia, estação, ano

- **Dia de 20 horas**: acorda às 6h, desmaia às 2h. O relógio anda em passos de 10 minutos; 1 minuto de jogo ≈ 0,7 segundo real, então o dia cheio dura uns 14 minutos reais (18 na Skull Cavern, onde o tempo anda mais devagar). É a unidade perfeita de sessão: um dia cabe num intervalo, e dormir salva e processa o mundo.
- **Estação de 28 dias, ano de 112**: primavera, verão, outono e inverno mudam plantação, peixe, coleta, festival e visual. A estação é um prazo suave: semente de 12 dias plantada no dia 24 morre na virada. Planejar o calendário é metade do jogo.
- **Dormir é o motor**: venda da caixa de remessa, crescimento, produto de animal, carta no correio, nível de habilidade e recompensa de bundle só acontecem na transição da noite. Dormir cedo demais desperdiça dia; dormir depois da meia-noite corta a energia do dia seguinte (uns 75% acordando se dormir à 1h, 50% perto das 2h).
- **Clima e sorte diária**: chuva rega tudo e muda peixe; sorte do dia (TV) afeta drop, baú de pesca e escada na mina. Variável barata que muda o plano do dia sem punir.

## Energia: o segundo relógio

- Começa com **270 de energia**; ferramenta gasta por uso (base 2, menos 0,1 por nível da habilidade; arremesso de pesca custa 8). Comer restaura; cozinhar existe pra isso e pros buffs, não pra lucrar — Barone desenhou a culinária deliberadamente não-lucrativa, pagando em bônus de exploração.
- Zerar energia = exaustão (anda devagar, ferramenta lenta); insistir até -15 = desmaio e perda de dinheiro. **Stardrop** aumenta o teto permanentemente em +34 (são 7 no jogo): a única forma de a barra crescer, então cada um é um troféu.
- Lição: dois recursos de tempo (hora e energia) criam decisões diferentes — hora limita distância e loja aberta, energia limita trabalho. Comida vira ponte entre os dois.

## Grade de tiles e posicionamento

- Tudo mora numa grade reta horizontal/vertical, vista de cima com leve inclinação: tile arado, plantação, cerca, caminho, máquina, prédio com pegada fixa. É a grade que o Reino Minado copiou na direção A — legível, planejável, e bonita com terra marrom sob construção e cerca de madeira na fronteira.
- **Posicionamento é decisão**: sprinkler cobre geometria fixa (ver abaixo), espantalho protege raio, colmeia precisa de flor por perto, máquina perto da plantação economiza passo. Layout da fazenda é um quebra-cabeça que o jogador redesenha o jogo inteiro.
- **Tipos de fazenda** mudam a grade inicial (padrão, rio, floresta, colina, selva, praia, Meadowlands, Four Corners pra co-op): cada mapa favorece uma habilidade. Escolha inicial barata que muda a run inteira — igual a personagem de deckbuilder.

## Agricultura

- **Ciclo**: arar → plantar semente da estação → regar todo dia (chuva e sprinkler substituem) → colher depois de X noites; cultura que rebrota (morango, mirtilo, cranberry) paga várias colheitas por plantio. Morre na virada de estação se não for da nova.
- **Qualidade**: rolada na colheita, não no plantio. Normal/prata/ouro/irídio multiplicam o preço por 1× / 1,25× / 1,5× / 2×. A chance de ouro é `0,2 × (nível/10) + 0,2 × fertilizante × (nível+2)/12 + 0,01`, prata é o dobro disso (teto 75%), irídio só com fertilizante deluxe, que também garante prata como piso. Curva rasa de propósito: no nível 10 sem fertilizante o multiplicador médio é ~1,19×; com deluxe, ~1,67×.
- **Fertilizante** é escolha por tile: qualidade (prata/ouro), velocidade (Speed-Gro corta dias da fase) ou retenção de água. Um por tile, aplicado antes de brotar (qualidade) — decisão de planejamento, não de reflexo.
- **Sprinkler aposenta o regador**: básico (Agricultura 2) rega os 4 vizinhos ortogonais, qualidade (6) os 8 ao redor, irídio (9) o bloco 5×5 de 24 tiles. A progressão triplica a cobertura duas vezes e é o que decide o tamanho de fazenda que um jogador aguenta. Bico de pressão expande cada um em um anel.
- **Corvo e espantalho**: sem espantalho, corvos comem plantação (chance cresce com o tamanho do campo); espantalho cobre 249 tiles. Defesa passiva com geometria — primo do quartel protegendo a fazenda no Reino Minado.
- **Árvore frutífera**: 28 dias pra crescer, precisa dos 8 tiles ao redor livres, produz 1 fruta/dia na estação dela (estufa ignora estação). Investimento lento que pede planejamento de espaço desde cedo.

## Pecuária

- Galinheiro e celeiro em 3 tamanhos; animal comprado na Marnie, precisa de feno (capim cortado ou comprado) e carinho diário. Galinha 800g bota ovo diário; vaca 1.500g dá leite diário; cabra a cada 2 dias; ovelha lã a cada 3 (2 com amizade alta, diário com profissão Shepherd); porco 16.000g fuça trufa fora de casa (nunca no inverno); coelho dá lã e chance de pé de coelho.
- **Amizade (0–1000, 5 corações) e humor (0–255)** decidem produto: acariciar +15/dia, capim fresco zera o humor no máximo, humor baixo pode pular o produto da manhã. Amizade alta libera ovo/leite grande e qualidade ouro/irídio. Cuidar bem paga em número, não só em fofura.
- **Automação tardia**: alimentador automático no prédio deluxe, coletor automático (Auto-Grabber) recolhe produto sozinho. De novo: o prêmio é aposentar a rotina.
- Pet (gato/cachorro/tartaruga) é amizade pura: acariciar todo dia, sem produto — presença como recompensa.

## Pesca: o minigame que virou referência

- Arremessa, espera morder, e abre a barra vertical: segurar sobe a faixa verde, soltar desce, com inércia; peixe dentro da faixa enche o medidor, fora esvazia. Cada peixe tem dificuldade (5 a 110) e comportamento de movimento (suave, misto, afundador, flutuante, dardo).
- **A barra cresce com o nível**: canal de 568px, faixa de 96px no nível 0, +8px por nível, 176px no nível 10; isca, anzol de cortiça e comida empurram até metade do canal. Dificuldade que diminui porque você ficou melhor no sistema, não só na mão.
- **Perfect** (peixe nunca sai da faixa): XP ×2,4 e sobe prata→ouro, ouro→irídio. **Baú de tesouro** aparece em ~15% das pescarias: manter a faixa sobre ele coleta, mas perder o peixe perde o baú — risco opcional dentro do minigame.
- Distância da margem melhora qualidade; estação, clima, hora e local mudam o cardápio de peixes; lendários são chefes de pesca com nível mínimo. Armadilha de caranguejo (crab pot) é a versão passiva: isca hoje, coleta amanhã.

## Mineração e combate

- **Minas de 120 andares** em estratos (terra, gelo, lava), elevador a cada 5 andares como checkpoint, escada escondida quebrando pedra. Andar 100 dá Stardrop, 120 dá a Skull Key. Depois: Skull Cavern sem fundo (poço que cai vários andares, irídio, perigo real) e Volcano Dungeon na Ilha Gengibre.
- **Picareta por tier** decide quantas pancadas cada pedra aguenta: cobre, aço, ouro, irídio — o upgrade de ferramenta é sentido na mão, não só no número.
- **Combate simples e legível**: espada/clava/adaga com ataque especial, anel, bota, comida de buff. Monstro dropa essência, item de bundle e loot raro. Não é o coração do jogo; é o tempero que faz a mina ser aventura e não planilha.
- Desmaiar na mina custa itens e dinheiro; voltar é sempre possível. Punição presente, nunca destruidora.

## Coleta e forrageamento

- Item de chão por estação (raiz-forte, uva, amora, azevinho...), cogumelo, concha na praia, fruta de arbusto em semana certa. Coleta sobe de nível cortando árvore também; profissão Botanist faz tudo sair irídio, Gatherer dobra a chance.
- **Árvore e madeira**: machado por tier, toco de madeira dura (hardwood) como gargalo clássico, torneira (tapper) em árvore produz xarope/resina/alcatrão com timer — renda passiva de posicionamento.
- Coleta é a renda do dia 1 e o enchimento de bundle: o sistema que ensina o mapa andando.

## Amizade, presentes e eventos

- **Coração = 250 pontos**, escala de 10 (14 pro cônjuge). Conversar +20/dia, até 2 presentes por semana, gosto em 5 faixas (ama/gosta/neutro/não gosta/odeia: +80/+45/+20/−20/−40), **aniversário multiplica presente por 8**. Decai 2 pontos/dia sem conversar (até o teto do coração atual).
- **Evento de coração**: cena roteirizada em limiares (2, 4, 6, 8, 10 corações), com escolha de diálogo que soma ou tira ponto. Amizade paga em receita, presente no correio, ajuda na fazenda e história — não só em número.
- **Rotina de NPC**: cada morador tem horário, lugar por dia da semana, estação e clima. A cidade parece viva porque é uma tabela de horários bem escrita. Festival no calendário (12 por ano) quebra a rotina com minigame e loja especial.
- Casamento e filho são opcionais e quase sem mecânica pesada: presença e ajuda ocasional. O jogo não pune quem ignora a cidade inteira.

## Centro Comunitário vs Joja: a meta-mestra

- **Bundles**: 30 pacotes em 6 salas (coleta, despensa, aquário, caldeira, quadro de avisos, cofre), cada um pedindo um conjunto de itens de sistemas diferentes. Completar sala restaura infraestrutura da cidade: ponte da pedreira, estufa, carrinhos de mina, ônibus pro deserto. É uma lista de compras que obriga a jogar todos os sistemas um pouco — o tutorial disfarçado de objetivo.
- **Joja**: pagar dinheiro em vez de coletar. Mesmas recompensas, sem bundle, ao custo de virar o vilão corporativo da história. A escolha é moral e de estilo de jogo: coletar com calma ou farmar dinheiro e comprar o atalho.
- Depois do Centro vem o **Missing Bundle** e a Ilha Gengibre (1.5), e a avaliação do avô no ano 3 como "nota" opcional. Sempre há uma próxima camada, nenhuma obrigatória.

## Habilidades e profissões

- **5 habilidades** (Agricultura, Mineração, Coleta, Pesca, Combate), nível 0–10, mesma curva de XP pra todas: 100, 380, 770, 1.300, 2.150, 3.300, 4.800, 6.900, 10.000, 15.000. Nível sobe na hora, mas receita e profissão só destravam ao dormir — a noite é a tela de level-up.
- **Profissão no 5 e no 10**: escolha binária que ramifica (Tiller → Artisan +40% em produto artesanal, ou Agriculturist +10% velocidade de crescimento; Fisher → Angler; Miner → Prospector...). 30 profissões, 10 ativas por save. Dá pra trocar pagando 10.000g na Estátua da Incerteza: compromisso com saída cara, não prisão.
- Cada nível também barateia a ferramenta da habilidade (−0,1 de energia por nível) e destrava receita no ritmo certo: espantalho no 1, sprinkler no 2, jarra de conserva no 4, sprinkler de qualidade no 6, barril no 8, sprinkler de irídio no 9. A árvore de desbloqueio é a curva de automação.
- **Mastery (1.6)**: depois das 5 no 10, uma barra única de XP enche e destrava um poder grande por habilidade (foice de irídio, slot de trinket...). Meta de fim de jogo sem inflar número.

## Crafting, cozinha e máquinas

- Receita destrava por nível, amizade, TV (Queen of Sauce) e loja. Crafting é instantâneo e em qualquer lugar: fricção zero pra cerca, caminho, baú, máquina.
- **Máquina reprecifica o insumo**: barril transforma fruta em vinho a 3× o preço base (vegetal vira suco a 2,25×), jarra de conserva paga 2× + 50g (melhor que barril pra insumo barato, pior pra caro), prensa de queijo, maionese, tear, fornalha, cristalizador que copia gema. A qualidade do insumo some na máquina — regra silenciosa que decide o que vender cru e o que processar.
- Máquina roda em relógio próprio (minutos de máquina por hora), então vinho leva ~6,25 dias e envelhecer no porão (cask) multiplica de novo com tempo. Tempo vira ingrediente.
- **Cozinha**: receita com buff temporário (velocidade, sorte, pesca, mineração). Comer é preparação pra expedição, não fonte de renda.

## Economia e preços

- Preço base por item, qualidade e profissão multiplicam por cima; venda na caixa à noite ou direto na loja. Semente é o investimento, estação é o prazo, máquina é a alavanca.
- **Gargalos desenhados**: madeira dura, bateria, pé de coelho, irídio no começo. Cada gargalo aponta pra um sistema que o jogador ainda não explorou.
- Loja com horário e dia fechado, carrinho viajante sexta/domingo com item raro e preço abusivo, Joja mais cara que Pierre. Economia com fricção social, não só tabela.
- Dinheiro compra prédio, upgrade de casa/ferramenta, animal e atalho Joja — mas não compra coração, bundle (fora o cofre) nem nível. As moedas do jogo não se convertem todas entre si, e é isso que mantém todos os sistemas vivos.

## Multiplayer e co-op

- Co-op online e tela dividida local: até 8 jogadores no PC desde a 1.6 (4 nos consoles, exceto Switch 2). Cada um tem cabana, inventário, energia e amizade próprios; fazenda, dinheiro e Centro são compartilhados.
- Profissão de um vale pra venda de todos (o jogo usa o melhor bônus entre os online), então especializar papéis funciona: um planta com Artisan, outro minera, outro pesca.
- O dia só vira quando todos dormem; festival e evento sincronizam. Co-op é o mesmo jogo com mais mãos — a energia por jogador vira o recurso que escala.

## Mods: SMAPI e content packs

- Sem suporte oficial a mod no jogo base, a comunidade criou o **SMAPI** (Stardew Modding API, do Pathoschild): loader que injeta mods C# com API, reescreve mod pra compatibilidade entre plataformas, captura erro sem derrubar o jogo, avisa update e desativa mod incompatível antes de dar problema.
- **Content pack** é o outro formato: JSON + imagem carregado por um framework (o principal é o Content Patcher), sem código. Dá pra trocar sprite, mapa, diálogo, item, NPC e até vila inteira (Stardew Valley Expanded, Ridgeside Village) só com dado. É a lição MUGEN de novo: conteúdo como dado editável vira ecossistema.
- Mod é só no PC (Windows, macOS, Linux, Steam Deck); console e mobile ficam de fora. Em multiplayer, mod que muda o mundo compartilhado precisa estar em todos; mod só de tela é individual.

## Como foi feito

- **Eric Barone sozinho por ~5 anos**: código, pixel art (Paint.NET), música e som (Reason), diálogo e design. Começou pra melhorar como programador depois de não conseguir emprego na indústria; inspirou-se em Harvest Moon corrigindo o que frustrava nele.
- **C# com XNA, depois MonoGame** (migração em 2021 pra longevidade). Engine leve, grade de tiles, dados em tabela: cultura, item, preço, loja e clima são arquivos de dados — a 1.6 moveu o resto do comportamento hardcoded pra dado, que é o que permite mod e balanceamento fino.
- Atualizações gratuitas por anos (1.1 a 1.6) adicionando ilha, multiplayer, mapas, eventos e sistemas, sem DLC paga. O jogo virou plataforma porque o autor tratou update como conteúdo, não como produto.
- Pixel art legível em tamanho pequeno, paleta quente por estação, silhueta clara de personagem e construção. O charme é cor e consistência, não detalhe — exatamente o alvo do Reino Minado.

## Design visual e estética: como os sprites são feitos

Pedido do Ginzu em 2026-12-27: "coloca sobre os designs tbm tipo estética como são feitos os sprites e modelos de tudo". Esta seção é o manual visual do Stardew — o porquê de ele ser legível num tile minúsculo e continuar bonito em tela grande.

### Uma pessoa, uma ferramenta simples, muitas revisões

- **Eric Barone desenhou tudo sozinho**, aprendendo pixel art durante os ~4,5 anos de desenvolvimento. Ele conta que refez quase toda a arte várias vezes conforme melhorava — os retratos dos NPCs passaram por 6 ou 7 iterações antes da versão final, incluindo uma fase desenhada à mão e escaneada que foi descartada inteira. A lição não é talento nato: é **redesenhar o mesmo sprite até ele ficar legível**.
- **Ferramenta: Paint.NET**, um editor gratuito que nem é feito pra pixel art. Nas palavras dele, é o programa com que ele faz toda a arte dos jogos dele e não pretende trocar. Ou seja: o visual não vem do software, vem da disciplina de tamanho, paleta e contorno abaixo. Aseprite/Pyxel Edit ajudam (onion skin, tilemap), mas não são o segredo.
- **Inspiração declarada**: Harvest Moon (principalmente Back to Nature) e o interior do Pacífico Noroeste onde ele cresceu — tons de terra, verde quente, madeira. O jogo parece "natural" porque a paleta foi tirada de um lugar real, não de uma tabela de cores genérica.

### A unidade de tudo: tile 16×16, zoom 4×

- O mundo inteiro deriva de **um tile de 16×16 pixels de origem**, desenhado na tela a 64px: upscale fixo de **4× sem filtro** (nearest neighbor). Um pixel de origem vira sempre um bloco duro de 4×4 na tela — nada de borrão, nada de meio-pixel.
- Tamanhos que derivam do tile:
  - **Personagem no mapa: 16×32** (um tile de largura, dois de altura). Cabeça grande, corpo curto: só carrega cor de cabelo, cor de roupa e postura. Quem conta a emoção é o retrato.
  - **Retrato de diálogo: 64×64 por expressão**, folha de 2 colunas; as 6 primeiras expressões são fixas (neutro, feliz, triste, especial, envergonhado, bravo) e o resto é livre. É 16× o orçamento de pixels do rostinho no mapa — por isso a conversa tem rosto e o mapa tem silhueta.
  - **Item/ícone: 16×16** numa folha compartilhada (springobjects), indexado por número. **Plantação: 16×32** em tiras horizontais de estágios de crescimento. **Máquina/artesanato: 16×32** (Craftables). **Animal pequeno: 16×16**, vaca/cavalo 32×32. **Chapéu: 20×20** por direção (um pouco maior que a cabeça pra sobrepor).
  - **Prédio é múltiplo do tile**: galinheiro 6×3 tiles, celeiro 7×4. Nada tem tamanho "quebrado" — tudo encaixa na grade que o jogador planeja.
- **Folha de NPC**: 4 frames por linha, primeiras 16 posições = movimento genérico (4 direções × 4 frames: baixo, direita, cima, esquerda), depois vêm frames especiais do personagem. Roupa de inverno/praia é outra folha inteira trocada por condição — desde a 1.6 isso é dado (lista de aparências com condição), não código.
- Regra prática que sai daqui: **defina um tamanho-base e derive tudo dele**. Misturar resolução (personagem 16px com UI desenhada em alta) é o erro clássico que faz jogo pixel art parecer remendo.

### Paleta, contorno e hierarquia visual

- **Contorno escuro só no que é interativo**: personagem, monstro, animal, máquina e objeto coletável têm keyline escura (marrom/azul bem escuro, não preto puro). Chão, grama decorativa e entulho **não têm contorno** e usam cor de baixo contraste. Resultado: o olho separa "coisa que eu posso usar" de "cenário" sem nenhum marcador, seta ou brilho de hover. É a regra visual mais importante do jogo.
- **Cor saturada = importância**: máquina e baú têm cor de destaque contra chão apagado; minério é pontinho brilhante em caverna cinza; monstro é a coisa mais saturada da tela. Plantação pronta muda **forma e cor** no último estágio (trigo fica dourado, abóbora fica laranja) pra continuar legível no escurecer e com zoom afastado.
- **Personagem se lê pela paleta**: cada morador tem cor que entrega a personalidade antes do diálogo (moletom azul caído, rosa e loiro brilhante, preto com franja no olho). Em 16×32 não cabe detalhe: cabe **uma silhueta + duas cores-assinatura**.
- **Monstro abaixo do limiar do medo**: slime é oval colorido com dois olhinhos, junimo é frutinha com perna. O visual assustador de verdade (povo das sombras, múmia) só aparece fundo na mina, onde o jogador escolheu estar. O mesmo estilo carrega casamento e andar 100 da Skull Cavern.
- **Sombreamento simples e consistente**: poucos tons por objeto (base, sombra, luz), sombra sempre do mesmo lado, sem gradiente. Em tamanho pequeno, gradiente vira sujeira; bloco de cor vira forma.

### Estação é troca de paleta, não geometria nova

- Mapa externo referencia **tilesheet por estação** (spring_, summer_, fall_, winter_): na virada, o motor troca a folha e os índices dos tiles ficam no lugar. Cerca, caminho, penhasco e prédio são os mesmos tiles nas mesmas posições — muda a "chapa de cor" que eles amostram. O vale parece outro quatro vezes por ano a custo de conteúdo quase zero.
- As quatro paletas se distinguem numa miniatura: primavera verde pastel e rosa, verão verde e azul saturados, outono laranja e marrom, inverno azul e branco dessaturados. Inverno também apaga coleta e capim do mapa: mudança visual e mecânica caem no mesmo dia.
- **Hora do dia é uma segunda camada de cor**: um véu de cor ambiente sobre o mundo (depois dos sprites, antes do HUD) que vai de neutro de manhã pra laranja no entardecer e azul profundo à noite, com **luzes pontuais furando o véu** (lanterna, janela acesa, tocha do jogador). Escurecer também é sazonal (20h primavera/verão, 19h outono, 18h inverno).
- Camadas de desenho do mapa: Back (chão/água), Buildings, Paths, sprites ordenados pelo Y (é assim que você passa atrás da copa da árvore sem depth buffer), Front e AlwaysFront (folhagem por cima). Iluminação compõe depois, HUD por último.

### Animação: poucos frames, timing caprichado

- Animação curta e desenhada à mão, quase tudo em **4 frames**: andar 4 por direção, golpe de ferramenta 4 por direção, galinha bicando em idle de 2 frames, árvore tremendo em loop de 3 no impacto. Nada é interpolado nem tweenado — em upscale 4×, movimento de meio-pixel tremeria.
- O truque é **timing, não quantidade**: o frame de impacto fica um tick a mais que os vizinhos, e é isso que faz a picaretada "pousar". Água, fumaça de chaminé, grama balançando e brilho de item coletável são loops curtos do mesmo tipo.
- **Partícula é racionada e desenhada**: gotinha azul do regador, estrelinha branca no golpe, nuvenzinha de poeira no tile arado, brilho no item de coleta. Cada uma é um spritezinho em arco fixo com fade, nunca um sistema simulado. Estado importante vira efeito visual: minhoca se mexendo marca tile cavável, poça e splash de chuva dizem "hoje não precisa regar" sem o HUD escrever nada.

### Interface: moldura de madeira e fonte sprite

- Todo painel usa a mesma **moldura nine-slice de madeira com miolo de pergaminho** (a direção A do Reino Minado bebeu daqui): loja, baú, menu e conversa têm a mesma cara, canto chanfrado em degrau, sem canto arredondado nem gradiente. Slot de inventário é grade quadrada estrita.
- **Fonte é sprite font própria** (bitmap guardada nos arquivos do jogo, sem fonte comercial por trás; o logo também é pixel art desenhada, não uma fonte). Texto em marrom-ameixa escuro sobre pergaminho, com sombra dura. UI escala separada do mundo (UI Scale ≠ Zoom Level), então afastar a câmera não encolhe o relógio.
- HUD mínimo e nos cantos: cartão de estação/clima/dia/relógio/ouro no topo direito, hotbar de 12 slots embaixo, barra de energia que fica vermelha e treme abaixo de ~20% — cor e movimento comunicando sem número nem aviso. O jogo esconde número de propósito (sorte do dia vira frase da TV).

### Mod de textura: Content Patcher

- Como quase tudo é folha indexada, trocar o visual é trocar imagem: **Content Patcher** (sobre o SMAPI) carrega um content pack com `manifest.json` + `content.json` + pasta `assets`, sem código. Ações principais: **Load** (substitui o asset inteiro), **EditImage** (cola sua imagem sobre toda ou parte de uma folha — retrato, sprite, móvel, plantação, tilesheet — com FromArea/ToArea), **EditData** e **EditMap**, tudo com condição e token (retrato diferente por estação, por exemplo).
- O fluxo do modder de sprite: exportar a folha original no tamanho exato, redesenhar no mesmo tamanho (16×32, 64×64, 16×16), entregar PNG com transparência apontando pro mesmo nome de asset (`Characters/Abigail`, `Portraits/Abigail`). Nada do arquivo do jogo é sobrescrito: tirou a pasta do pack, o visual volta.
- Lição de arquitetura: **arte como folha indexada + dado** é o que permite a comunidade redesenhar o jogo inteiro (retrato anime, fazenda gótica, estação refeita) sem tocar no código. É o mesmo princípio do content pack citado na seção de mods, aplicado à estética.

### Regras práticas pra pegar (sprite legível em tile pequeno)

1. **Um tamanho-base manda em tudo**: tile 16 (ou o tile do seu jogo), personagem 1×2 tiles, ícone 1 tile, retrato 4× o ícone. Upscale inteiro sem filtro.
2. **Silhueta primeiro, detalhe depois**: se não lê em preto sólido no tamanho real, não lê com cor. Teste o sprite no tamanho que ele aparece no celular, não ampliado no editor.
3. **2–3 cores por objeto** (base, sombra, destaque) + contorno escuro só no interativo. Chão e decoração sem contorno e dessaturados.
4. **Uma cor-assinatura por personagem/tipo**: camponês palha, soldado elmo, inimigo por cor de nível — o Reino Minado já faz isso; Stardew prova que funciona com 34 moradores.
5. **Estado muda forma + cor** (pronto pra colher, covil prestes a atacar, veio recarregado): legível no escuro, longe e de relance.
6. **Bioma/estação = troca de paleta na mesma geometria**: redesenhar a folha de cor é barato; redesenhar o mapa não é.
7. **Véu de cor por hora/clima + luz pontual** por cima dos sprites e embaixo do HUD: atmosfera sem redesenhar nada.
8. **Animação de 2–4 frames com frame de impacto segurado** e partícula desenhada em arco fixo: juice barato que não pesa no celular.
9. **UI de um material só** (madeira/pergaminho, pedra/ouro) em nine-slice, fonte pixel em tamanho inteiro, HUD que comunica por cor e movimento antes de número.
10. **Redesenhar é o processo**: a primeira versão do sprite é rascunho. O Stardew que o mundo conhece é a terceira ou quarta versão da mesma arte.

## O que o Reino Minado já pegou (27/12/2026)

- Grade reta horizontal/vertical sem diagonal, verde quente de fazenda.
- Cerquinha de madeira na fronteira do território descoberto.
- Terra marrom sob construção, prédio com pegada legível no tile.
- Camponês de chapéu de palha, soldado de elmo com pluma, sprites redesenhados em pixel art simples.
- Interface de pedra, madeira e ouro (direção A) no mesmo espírito: material quente, botão levantado, custo em pílula.

## O que mais dá pra pegar pros jogos do Ginzu

- **Dia como unidade de sessão**: no Reino Minado, a run já é a sessão; em jogo futuro (BuddyPoke, fazendinha), dia de ~14 min com dormir processando o mundo é o molde pronto.
- **Energia + hora como dois relógios**: limita trabalho e distância separadamente; comida/buff faz a ponte. Serve pra qualquer jogo de rotina.
- **Bundle como meta que obriga variedade**: pacote pedindo item de sistemas diferentes é o melhor tutorial disfarçado que existe. No Reino Minado, conquista/pacote pedindo tesouro + construção + covil faria o mesmo.
- **Qualidade com multiplicador simples** (1 / 1,25 / 1,5 / 2) e rolagem na colheita: emoção barata em qualquer coleta, sem inventar sistema novo.
- **Automação com geometria** (sprinkler 4/8/24): cobertura fixa legível no tile transforma upgrade em decisão de layout. Vale pra torre, fazenda, moinho e área de efeito do Reino Minado.
- **Máquina que reprecifica** (vinho 3×, conserva 2×+50): fórmula fixa por máquina cria conta de cabeça interessante sem mercado dinâmico.
- **Amizade com gosto, aniversário ×8 e evento em limiar**: molde completo pra NPC do BuddyPoke ou de qualquer jogo social — presente certo vale mais que presente caro.
- **Profissão binária no 5 e no 10, com respec caro**: especialização legível, compromisso sem prisão. É a Pesquisa do Reino Minado em miniatura.
- **Content pack como dado**: item, NPC e mapa em JSON editável é o caminho de modding mais barato pra jogo web — comunidade cria sem tocar no código.
- **Sem game over, com avaliação opcional**: nota do avô em vez de derrota. Pra jogo aconchegante, medir sem punir retém mais.

## Cuidados (o que as críticas apontam)

- **Começo lento e repetitivo**: regar na mão todo dia cansa antes do primeiro sprinkler; quem não conhece o jogo pode largar na primeira estação.
- **Wiki-dependência**: gosto de presente, bundle de estação e peixe lendário são quase impossíveis sem consultar fora; o jogo esconde informação que ele mesmo exige.
- **Economia quebra no fim**: vinho de fruta antiga e porco de trufa geram dinheiro infinito e esvaziam os outros sistemas — o snowball que o Reino Minado está tentando evitar com teto e saturação.
- **Combate raso** pra quem vem de action RPG; a mina é tempero, não prato.
- **Multiplayer com fricção**: todos precisam dormir juntos, e mod de mundo exige instalação igual em todo mundo.

## Relação com as outras referências

- **Forager**: nasceu inspirado em Stardew (e Zelda e Minecraft); pegou comprar terra e automação e tirou o relógio.
- **Spiritfarer**: a Thunder Lotus cita Stardew entre as inspirações de gestão aconchegante; trocou fazenda por barco e colheita por despedida.
- **Hydroneer**: a mesma escada de aposentar trabalho manual, em primeira pessoa e com física.
- **Reino Minado**: grade, cerca, terra sob construção e paleta vieram daqui; a economia apertada é a correção do fim de jogo quebrado daqui.

## Narrativa, missões e mundo

Pedido do Ginzu em 2026-12-27: "coloca detalhes sobre narrativa, construção de missões, construção de mundo, construção de narrativa, descrição da história dentro do jogo tbm (de todos)". O Stardew é o caso clássico de história que quase não é contada em cutscene: ela mora na rotina, no calendário e no que muda na cidade porque você fez uma lista de compras até o fim.

### A história dentro do jogo (com spoiler leve)

- **Premissa**: você é um funcionário esgotado da Joja Corporation, preso num cubículo cinza. Ao abrir a carta que o avô deixou pra ser lida "quando a vida esmagar", descobre que herdou a fazenda dele em Pelican Town, no vale Stardew. Você larga o emprego, pega o ônibus e chega numa fazenda tomada pelo mato, com uma casinha, ferramentas básicas e um prefeito (Lewis) te recebendo. Não há vilão te perseguindo nem profecia: o conflito é reconstruir uma vida e um lugar.
- **O arco central**: o Centro Comunitário, antigo coração da cidade, está abandonado e prestes a ser vendido pra Joja virar depósito. Dentro dele moram os Junimos, espíritos da floresta que pedem itens em pacotes (bundles). Restaurar o Centro sala por sala devolve infraestrutura à cidade (ponte, estufa, carrinhos de mina, ônibus) e culmina numa cerimônia de reabertura em que a JojaMart local fecha. O caminho alternativo é assinar o formulário da Joja e **comprar** as mesmas melhorias com dinheiro: o Centro vira um armazém da Joja, a cidade ganha as obras, mas perde o símbolo. É a única grande bifurcação moral do jogo — coletar com calma em comunidade ou farmar dinheiro e pagar o atalho corporativo.
- **Arcos pessoais**: cada morador tem uma historinha própria revelada por eventos de coração (o alcoolismo do Shane, a mãe doente da Penny, o Kent voltando da guerra no ano 2, o luto do George e da Evelyn). Casamento, filhos e até um colega de quarto (Krobus) são opcionais. Nenhum arco pessoal bloqueia o principal; eles são o recheio emocional de quem você escolhe conhecer.
- **"Final"**: não existe tela de fim. Há três marcos que funcionam como finais em camadas: (1) a **avaliação do avô** na primavera do ano 3, em que o espírito dele pontua sua fazenda (ganhos, habilidades, Centro, amizades, chaves) e acende até 4 velas no santuário — dá pra refazer depois colocando um diamante lá; (2) a **Ilha Gengibre** e o Sr. Qi como pós-jogo, com a Sala das Nozes e o rastreador de **Perfeição**, uma porcentagem ponderada de tudo que existe pra completar (coleções, receitas, amizades, monstros, Stardrops etc.); (3) aos 100% de Perfeição, uma cena no topo da montanha (Summit) com os personagens reunidos — é o "final verdadeiro" de quem completou tudo, mas o jogo continua depois dela. A mensagem estrutural: a vida no vale não termina, ela se completa.
- O tom é deliberadamente agridoce: por trás do aconchego há guerra no exterior, alcoolismo, pobreza, luto e corporação predatória. O jogo não resolve esses temas; ele deixa você morar do lado deles.

### Construção de narrativa: como a história é contada

- **Protagonista silencioso e sem narrador**: seu personagem não fala (só escolhe respostas curtas em diálogo) e ninguém narra. Quem conta é o mundo: carta no correio, conversa, TV, placa, livro perdido. O jogador projeta a própria história ("meu ano 1 foi só pesca") sobre uma moldura fixa.
- **Cutscene/evento roteirizado com gatilho de lugar + hora + condição**: entrar num mapa num horário certo com X corações dispara uma cena com os NPCs encenando (andando, gesticulando, retrato com expressão). A escolha de diálogo dentro da cena soma ou tira pontos de amizade, mas raramente muda o destino — muda o tom e a relação. É teatro de bonecos em tile: barato de produzir, fácil de escrever em dado (script de evento), e é onde mora quase todo o peso narrativo.
- **Diálogo de rotina**: cada morador tem falas por estação, clima, dia da semana, coração e progresso (antes/depois do Centro, antes/depois de casar). Não é árvore de conversa: é uma tabela de falas contextuais que faz a pessoa parecer viva sem ramificação cara.
- **Texto assíncrono**: cartas no correio entregam quest, receita, convite de festival e lore; a TV tem canais diegéticos (clima, sorte, culinária da Queen of Sauce, dicas do Livin' Off The Land). Informação de sistema vestida de objeto do mundo.
- **Narrativa ambiental**: o Centro abandonado com teia, a JojaMart brilhante do outro lado da cidade, o cemitério, a casa da Pam (trailer) contra a mansão do prefeito, os trilhos, a mina abandonada. Você entende a cidade andando por ela antes de qualquer diálogo explicar.
- **Estrutura: cíclica/sazonal + emergente, com um fio linear fino**. O ano gira (estações, festivais, aniversários) e a história "de verdade" é a que emerge da sua rotina e das suas escolhas de alocação de dia. O fio roteirizado (Centro/Joja → Ilha → Perfeição) é uma espinha opcional que você puxa quando quer. Quase nada tem prazo: a narrativa espera o jogador, o contrário de jogo de história linear.
- **Papel do jogador**: não é herói escolhido, é vizinho novo. O poder dele é econômico e social: o que ele planta, compra, presenteia e restaura muda a cidade. A fantasia vendida é pertencimento e autonomia, não vitória sobre um mal.

### Construção de missões

O Stardew tem cinco camadas de missão, cada uma com cadência e função diferentes. Nenhuma tem marcador de seta na tela: o rastreamento é o **diário de missões** (tecla F / ícone de exclamação junto ao relógio), com título, texto e contador ao vivo; falhar quase nunca pune além de perder a recompensa.

1. **Bundles do Centro Comunitário (a missão-mestra)**: 30 pacotes em 6 salas, cada um uma lista de itens de sistemas diferentes (coleta, plantação, pesca, mina, animal, dinheiro no Cofre). Apresentação: pergaminho dourado na sala, você deposita o item no lugar. Recompensa em duas escalas — item útil por pacote e **obra que muda o mundo por sala** (ponte da pedreira, estufa, carrinhos de mina, ônibus do deserto, amizade geral, e a sala do Cofre libera o ônibus). Depois do Centro, o **Missing Bundle** no JojaMart abandonado destrava o cinema. Não expira, não falha: é um checklist de um ano disfarçado de história. A rota Joja troca coleta por pagamento (mesmas obras, um projeto por dia).
2. **Quests de história (story quests)**: chegam por carta ou gatilho (conhecer a cidade, explorar a mina, conhecer o Mago, o desafio do Sr. Qi na Skull Cavern, a esposa do pirata na Ilha). Sem prazo de validade. Função real: **tutorial disfarçado** — cada uma aponta pra um sistema que você ainda não tocou e paga em ouro, item ou acesso a área nova. São errands de um passo só, encadeados, não uma árvore.
3. **Quadro Help Wanted (pedidos diários)**: um pedido gerado por dia no quadro do Pierre, prazo de 2 dias, tipos fixos — entregar item, coletar depois de aceitar (minério/madeira/pedra), pescar X peixes da estação, matar X monstros, cumprimentar a cidade. Paga ouro (entrega paga bem acima do preço de venda) e pontos de amizade com quem pediu. Aceitar e não fazer: **sem penalidade**. É o tempero que redireciona um dia sem obrigar nada.
4. **Special Orders (pedidos especiais semanais)**: quadro ao lado da casa do prefeito (destrava numa cutscene no outono do ano 1), pedidos novos toda segunda, vários ao mesmo tempo, janela de dias que conta **desde que o pedido foi postado, não desde que você aceitou** — aceitar tarde encurta o prazo. São trabalhos grandes (entregar dezenas de itens, pescar lendários, descer a mina com condição) e pagam o que dinheiro não compra: receita exclusiva (triturador de geodo, máquina de costura, mini-geladeira), item raro, amizade em massa. Concluem sozinhos ao bater a meta, sem voltar pra entregar. O Sr. Qi tem o quadro dele na Ilha, com desafios de fim de jogo pagos em Qi Gems.
5. **Metas de coleção e Perfeição**: museu (artefatos e minerais), coleções (itens enviados, peixes, receitas), metas de extermínio da Guilda dos Aventureiros (matar X de cada monstro por recompensa única) e o rastreador de Perfeição do Sr. Qi, que média categorias ponderadas numa porcentagem única. É a missão de quem já zerou tudo: transformar o jogo inteiro numa barra de progresso.

- **Recompensa quase nunca é só ouro**: é acesso (área, atalho, receita), relação (coração) ou mundo mudado (obra). Ouro é a recompensa das missões descartáveis; as importantes pagam em possibilidade nova.
- **Falha/consequência**: praticamente inexistente por desenho. Pedido expira e volta outro dia; bundle espera a próxima estação; avaliação do avô pode ser refeita. A única decisão irreversível de peso é Centro vs Joja — e mesmo ela entrega as mesmas obras. Coerente com a promessa "sem pressa": missão aqui é convite, não cobrança.
- **Missões que mudam o mundo**: as salas do Centro (ponte, estufa, carrinhos, ônibus), o cinema, a casa nova da Pam (missão da Robin paga por você), o barco do Willy pra Ilha, o resort da Ilha. O mapa que você anda no ano 3 é fisicamente diferente do ano 1 por causa de missões cumpridas.

### Construção de mundo

- **Geografia em anéis de acesso**: no centro, a fazenda e Pelican Town (loja do Pierre, saloon, clínica, museu, JojaMart, Centro); ao redor, Floresta Cindersap (Marnie, Leah, torre do Mago), Montanha (Robin, Linus, mina, pedreira, ferrovia), Praia (Willy, Elliott). Depois vêm os anéis pagos por progresso: **Deserto Calico** (ônibus; Oasis da Sandy, cassino do Sr. Qi, Skull Cavern) e **Ilha Gengibre** (barco; segunda fazenda sem estação, Vulcão, nozes douradas escondidas pelo mapa). O mapa inteiro aparece no menu desde o dia 1 — você vê onde não pode ir ainda, e isso vira desejo.
- **Facções e grupos**: a Joja Corporation contra o comércio local (Pierre) é o conflito econômico; a Guilda dos Aventureiros (Marlon e Gil) organiza o combate; o Mago e a Bruxa representam a magia antiga e brigada; Junimos são os espíritos da floresta ligados à restauração. Não há reputação de facção em número: o alinhamento se expressa na escolha Centro/Joja e em quem você presenteia.
- **Lore profundo espalhado, nunca entregue**: o vale fica na costa sul da **República Ferngill**, em guerra com o **Império Gotoro** do outro lado do Mar de Gemas — é de lá que o Kent volta como sobrevivente de campo de prisioneiros, e é de lá que o carrinho viajante contrabandeia mercadoria. Anões (que se chamam Smoluanu, "povo do céu", tecnologia antiga avançada, teoria de origem alienígena num livro perdido) e o Povo das Sombras travaram as **Guerras Elementais** no subsolo; hoje restam um anão na mina e o Krobus escondido nos esgotos, e uma cena secreta faz os dois brigarem até o Mago selar a paz. Religião de Yoba, sereias, elfos, goblins, o Sr. Qi onipresente e inexplicado. Tudo isso mora em **livro perdido do museu, descrição de item, diálogo solto e nota secreta** — quem quer, cava; quem não quer, planta abóbora em paz. O próprio wiki oficial resume: não há enredo nem lore fechados, só fragmentos.
- **Como o mundo reage ao jogador**: obras permanentes (acima), NPC que muda de lugar (Kent volta no ano 2, Leo pode se mudar pra cidade, Birdie sai da Ilha), loja que fecha (JojaMart ou Pierre, conforme a rota e um evento), falas que mudam com estação/coração/progresso, festival no calendário que ocupa a praça. Reação é de estado e de texto, não de simulação: a cidade não tem economia viva nem NPC que adoece sozinho — ela tem uma tabela de horários e marcos muito bem escrita.
- **Segredos e exploração**: Bosque Secreto, esgotos com o Krobus, pântano da Bruxa, caverna da caveira, notas secretas que apontam pra lugares e itens escondidos, nozes douradas como caça ao tesouro da Ilha, easter eggs de horário exato (o Junimo de pelúcia no arbusto do parquinho). Segredo aqui é recompensa de atenção, quase sempre sem marcador — o que também gera a wiki-dependência citada nos cuidados.

### O que pegar pros projetos do Ginzu (e o que não copiar)

- **Reino Minado**: bundle como missão-mestra já é a lição nº 1 — pacote pedindo tesouro + construção + covil derrotado obriga a jogar todos os sistemas e paga em obra que muda o mapa (ponte, atalho, prédio novo), não em número. Avaliação do avô vira tela de fim de run que pontua sem punir ("nota da campanha" com velas/estrelas e refazer depois). Lore em fragmento (pedra rúnica, item de tesouro com descrição, livro no baú) custa texto curto e dá profundidade sem cutscene. Help Wanted diário vira "pedido da vila" por run: um objetivo opcional de 2 dias que redireciona a sessão sem penalidade.
- **BuddyPoke Party**: evento de coração como molde de NPC social — limiar de amizade destrava ceninha curta com escolha que muda a relação; carta/quadro de pedidos como missão social entre jogadores (entregar item, cumprimentar todo mundo); festival de calendário como evento de servidor que quebra a rotina. Mundo que reage em estado simples (loja que abre, praça decorada) já vende vida sem simulação pesada.
- **Halloween Brasileiro**: a escolha Centro vs Joja é o modelo de bifurcação barata e legível — duas rotas pro mesmo desbloqueio, uma coletando e outra pagando, com custo moral/estético visível no mapa. Perfeição como porcentagem ponderada de coleção (cartas, finais, chefes) é meta de pós-jogo pronta pra deckbuilder. Nota secreta/livro perdido vira carta de lore desbloqueável entre runs.
- **Não copiar**: esconder informação que o próprio jogo exige (gosto de presente, peixe de estação) a ponto de exigir wiki; missão de entrega que é só andar até o NPC sem decisão no caminho; lore tão fragmentado que vira ruído pra quem não cava; e a ausência total de consequência quando o jogo pede tensão — no Reino Minado, por exemplo, falha precisa custar alguma coisa, senão a dedução perde o peso.

## Fontes

- Desenvolvimento solo, MonoGame e filosofia sem pressa: https://www.syfy.com/syfy-wire/stardew-valley-anniversary-creator-playtime-mod-updates
- Relógio, estações, bundles e festivais em números: https://teemo.dev/game-design/stardew-valley/systems/calendar-festivals-bundles-and-quests-reference/
- Agricultura, qualidade, fertilizante, sprinkler e máquinas: https://teemo.dev/game-design/stardew-valley/systems/farming-system/
- Regras de crescimento e rolagem de qualidade: https://teemo.dev/game-design/stardew-valley/systems/crop-growth-and-harvest-rules/
- Habilidades, profissões e mastery: https://teemo.dev/game-design/stardew-valley/systems/skills-professions-and-mastery/
- Progressão, XP e portões estruturais: https://teemo.dev/game-design/stardew-valley/systems/progression-systems/
- Pesca: barra, perfect e baú: https://playerecho.com/stardew-valley/fishing-guide
- Pecuária, amizade e humor animal: https://gamegeeks.net/games/stardew-valley/wiki/animals/
- Amizade, presente e coração: https://stardewtool.com/guides/stardew-valley-beginners-guide
- SMAPI e content packs: https://modreview.net/stardew-valley-mods/
- Design visual, tamanhos, paleta sazonal, contorno, animação e camadas: https://teemo.dev/game-design/stardew-valley/systems/visual-style-and-art-direction/
- Interface, moldura nine-slice, fonte sprite e HUD: https://teemo.dev/game-design/stardew-valley/systems/ui-ux-design/
- Tamanhos de folha (16×32, 64×64, 16×16) e fluxo de sprite customizado: https://stardewvalleysprinkler.com/post/how-to-create-custom-sprites-for-stardew-valley-a-comprehensive-guide
- Paint.NET como ferramenta de toda a arte (palavra do Barone): https://www.polygon.com/24099974/concernedape-stardew-valley-eric-barone-sherpa-trucker-jacket-buckwheat-pillow/
- Arte refeita várias vezes, retratos em 6–7 iterações: https://www.pcgamer.com/see-what-stardew-valley-looked-like-four-years-before-it-was-finished/
- Content Patcher: Load/EditImage/EditData/EditMap e estrutura do pack: https://contentpatcher.com/guide/
- Mapas, camadas e tilesheet na wiki de modding: https://wiki.stardewvalley.net/mediawiki/index.php?title=Modding:Maps&oldid=174017
- Narrativa, bundles como mudança de mundo, Help Wanted, Special Orders e Perfeição: https://teemo.dev/game-design/stardew-valley/systems/retention-and-engagement-systems/
- Avaliação do avô, rota Joja e portões de progressão: https://teemo.dev/game-design/stardew-valley/systems/progression-systems/
- Tipos de quest, diário, prazos e recompensas: https://gamegeeks.net/games/stardew-valley/wiki/quests/ e https://teemo.dev/game-design/stardew-valley/systems/quests-and-special-events/
- Lore fragmentado, Ferngill/Gotoro, anões, Povo das Sombras e Junimos: https://wiki.stardewvalley.net/mediawiki/index.php?title=Setting&oldid=102106
- Regiões do mapa, Deserto Calico e Ilha Gengibre: https://www.exitlag.com/blog/stardew-valley-map/
