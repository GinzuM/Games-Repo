# Série Souls (FromSoftware) — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-27, com expansão no mesmo dia ("coloca detalhes sobre narrativa, construção de missões, construção de mundo, construção de narrativa, descrição da história dentro do jogo tbm"). Análise a partir de fontes públicas (entrevistas, wikis e análises de sistemas); nada aqui é cópia de arte, texto ou assets dos jogos. Cobre Demon's Souls (2009), Dark Souls 1/2/3 (2011/2014/2016), Bloodborne (2015) e Sekiro: Shadows Die Twice (2019). O capítulo de mundo aberto dessa linhagem tem arquivo próprio: [Elden Ring](elden-ring.md).

## A série em uma frase

A série Souls é o action RPG que trocou o tutorial falado e o checkpoint generoso por um contrato simples e duro: **toda ação gasta stamina, toda morte joga sua moeda no chão, todo descanso revive o mundo** — e o jogador aprende lendo animação, geografia e descrição de item, não seguindo seta. A trilogia Dark Souls passou de 27 milhões de cópias em 2020 (Dark Souls III sozinho, 10 milhões), segundo a própria FromSoftware; o gênero "soulslike" inteiro nasceu daqui.

## Pilar de design

- **Dificuldade como respeito, não como crueldade**: inimigo telegrafa o golpe com wind-up legível, padrão fixo, hitbox consistente. Morrer ensina uma coisa específica ("rolei cedo", "gastei stamina atacando"). Quando o jogador não sabe por que morreu, o design falhou — e a série sabe disso, mesmo quando escorrega.
- **Um recurso só pra tudo**: almas são XP **e** dinheiro; stamina paga ataque, esquiva, bloqueio e corrida; fogueira cura **e** revive inimigo. Sistema único com usos concorrentes gera decisão em todo canto, sem precisar de dez moedas.
- **Progresso é conhecimento espacial**: não há mapa nem marcador na trilogia; progresso de verdade é o atalho aberto, a rota decorada, o chefe entendido. O personagem sobe de nível, mas quem fica forte é o jogador.
- **Solidão povoada**: o mundo é hostil e vazio de NPC, mas cheio de fantasma, mancha de sangue e mensagem de outros jogadores. Multiplayer assíncrono como presença, não como lobby.
- **História como arqueologia**: o enredo principal já aconteceu séculos atrás; o jogador escava o que restou (detalhe na seção de narrativa).

## O núcleo mecânico (o que todos compartilham)

### Stamina: a barra que manda no combate

- Atacar, rolar, bloquear, correr e usar item pesado drenam **a mesma barra verde**. Zerar a barra no meio do combo é a sentença clássica: sem stamina não há esquiva pro próximo golpe.
- Ataque é **compromisso**: animação longa, sem cancelamento. Arma pesada bate forte e te deixa aberto; arma leve recupera rápido e interrompe menos. O combate vira orçamento: "cabe dois golpes e um rolamento, ou três golpes e rezo?"
- Escudo não é parede grátis: bloquear drena stamina proporcional ao golpe; barra zerada bloqueando = guarda quebrada e riposte na cara. Manter escudo levantado também **freia a regeneração** de stamina — a série pune a tartaruga paciente.
- Regeneração é rápida fora de ação e lenta sob pressão, então **espaçamento** (sair, respirar, voltar) é a habilidade central, acima de reflexo.

### Morte, almas e a corrida de recuperação

- Matar rende **almas**, que pagam nível, item, upgrade e reparo. Não há XP separado: guardar alma é guardar progresso em forma líquida e roubável.
- Ao morrer, **todas as almas carregadas caem numa mancha de sangue** no local da morte. Voltar e tocar recupera tudo; morrer de novo no caminho apaga a pilha pra sempre.
- Isso cria três decisões permanentes: gastar agora ou acumular pro próximo nível; avançar fundo com bolso cheio ou voltar pra fogueira; e a **corrida de recuperação**, a volta mais tensa do jogo, em que o jogador refaz o caminho sem poder errar uma vez.
- Morte também muda o estado do personagem: forma humana/ember/hollowing (varia por jogo) liga e desliga o online. Morrer não é só perder moeda, é perder acesso a ajuda — e virar alvo menor de invasão, o que equilibra o castigo.

### Fogueiras (e equivalentes): checkpoint com custo

- Descansar cura tudo, recarrega o frasco de cura (Estus) e magias, mas **revive todos os inimigos comuns** da área. Segurança e progresso são a mesma alavanca puxada em direções opostas.
- O **Estus** é cura finita e recarregável: número de cargas é o orçamento de erro entre fogueiras. Em Dark Souls 1, avivar (kindle) uma fogueira com Humanidade sobe de 5 pra 10 cargas, e até 20 com o rito certo — a dificuldade vira dial que o jogador gira pagando recurso.
- Curar tem animação lenta e vulnerável: beber Estus na frente do chefe é uma aposta, não um botão de pânico. A janela de cura é parte do moveset do chefe.
- Fogueira também é menu de level-up, attunement de magia e (depois) viagem rápida. Tudo que importa acontece sentado, olhando o fogo — o hub emocional da série.

### Level design interconectado e atalhos

- Lordran (DS1) é **um mapa só, dobrado sobre si mesmo**: áreas empilhadas na vertical, elevador e escada ligando o fim de uma região ao começo de outra, porta que só abre pelo lado de dentro. O atalho é a recompensa mais prazerosa do gênero: alívio permanente comprado com exploração.
- Sem mapa e sem viagem rápida na primeira metade do DS1, o jogador **decora geografia como bairro**: marco visual, som de sino, vista de um telhado conhecido. Miyazaki desenha o mapa geral e as conexões antes do detalhe; arquitetura serve à rota.
- Vista é promessa: o castelo que você vê de longe é um lugar onde você vai pisar. Nada de cenário pintado inalcançável — ou quase nada, e quando é, a comunidade descobre e reclama.
- Atalho bom encurta o **caminho de volta ao chefe**, não pula o desafio: o loop morte → fogueira → atalho → chefe fica curto o bastante pra tentar de novo sem raiva do trajeto.

### Builds, atributos e scaling

- Classe inicial é só kit de partida; o personagem é o que os atributos dizem. Força, destreza, inteligência, fé, vitalidade, resistência (stamina/carga) etc. sobem um ponto por nível, com custo crescente em almas.
- Arma tem **scaling** (dano extra por atributo, nota de E a S) e requisito mínimo. Build é compromisso de longo prazo: ponto gasto em inteligência não volta fácil (respec só aparece de forma limitada a partir do DS2), então a segunda run com outra build é conteúdo novo de graça.
- **Peso de equipamento** decide o rolamento: leve rola rápido e longe, pesado rola como saco de batata (o famoso fat roll), mas aguenta porrada. Armadura é troca entre mobilidade e **poise**, não só defesa maior.
- Infusão/upgrade muda o scaling da arma (fogo, raio, mágico, qualidade): a mesma espada serve builds diferentes, e o ferreiro vira parte do planejamento.

### Poise, parry e backstab

- **Poise** é a resistência a ser interrompido: com poise alto (armadura pesada, hyper armor de arma grande durante o golpe), o personagem **troca golpe** sem cambalear. Sem poise, qualquer tapinha cancela seu ataque. É o sistema que separa "tanque que aguenta e bate" de "esgrimista que não pode ser tocado".
- **Parry** é timing puro: desviar o golpe inimigo na janela certa abre o **riposte**, crítico massivo. Risco alto (errar = comer o golpe inteiro), recompensa alta. Escudo pequeno e adaga têm janela maior; é especialização legível.
- **Backstab** pune posicionamento: chegar atrás do inimigo (ou circular durante o golpe dele) rende crítico com animação própria. Ensina que ângulo vale tanto quanto dano — e vira o terror do PvP, onde latência transforma backstab em teleporte.
- Inimigo também tem poise: quebrar a postura do grandalhão com golpes pesados abre crítico. A série inteira é, no fundo, sobre **quem interrompe quem**.

### Chefes como exame

- Chefe bom de Souls é **prova da matéria da área**: o cavaleiro testa parry e paciência, a besta testa rolamento por baixo, o mago testa fechar distância. Moveset fixo, telegraph claro, fase 2 que muda o ritmo sem trocar as regras.
- A arena faz parte da prova: pilar pra se esconder, ponte estreita, lava no chão. E a fogueira/atalho antes do chefe calibra o custo de cada tentativa.
- Vida do chefe é longa de propósito: não é esponja, é **tempo de prova**. Você precisa acertar a leitura dez vezes seguidas; ele precisa acertar duas.
- Chefe opcional e chefe secreto são onde a série esconde o conteúdo mais difícil e a lore mais funda — recompensa pra quem explora, sem travar quem só quer terminar.

### Online: invasão, co-op e mensagens

- **Mensagens no chão** escritas com vocabulário fechado (frases montadas de peças: "cuidado com emboscada", "parede ilusória adiante" — metade é mentira). Avaliar mensagem cura um pouco quem escreveu. Tutorial, piada e armadilha no mesmo sistema, sem chat de texto livre e sem toxicidade digitável.
- **Manchas de sangue** mostram os últimos segundos de outro jogador: aviso de armadilha mais honesto que qualquer placa. **Fantasmas** translúcidos cruzam seu mundo fazendo o que você está fazendo — presença sem interação.
- **Co-op por sinal**: deixar marca no chão pra ser invocado como fantasma aliado até o chefe da área cair. Ajuda tem custo: chefe ganha vida, e forma humana/ember abre a porta pra **invasão** — outro jogador entra no seu mundo pra te matar, com os inimigos do mapa do lado dele.
- **Covenants** (pactos) organizam o online em facções com regra própria: defender uma floresta, caçar invasores, invadir como espírito sombrio. É guild sem menu de guild — só item, juramento e recompensa.

## O que muda em cada jogo

### Demon's Souls (2009): o protótipo com hub

- Estrutura de **hub + fases**: o Nexus é o salão seguro, e cinco archstones levam a mundos separados (Boletaria, Latria etc.), cada um com atalhos internos. Sem mundo contínuo ainda — é o DS1 que dobra tudo num mapa só.
- **World Tendency**: cada mundo oscila entre branco e preto conforme suas ações (matar chefe clareia, morrer em forma humana escurece). Tendência preta = inimigo mais forte, mais alma, eventos e NPCs exclusivos; branca = o contrário. Sistema genial e opaco demais: a comunidade precisou decifrar em conjunto, e a série nunca mais repetiu igual.
- Cura é **grama consumível farmável** (sem Estus ainda), magia usa barra de MP com itens de recarga, e morrer em forma humana corta o HP máximo pela metade no modo alma. O castigo era mais bruto; os jogos seguintes amaciaram sem tirar o dente.
- Sem fogueira: checkpoint é a archstone depois de cada chefe, então o trecho entre chefes é uma fase inteira pra atravessar. Atalho aqui vale ouro.

### Dark Souls 1 (2011): o mapa dobrado

- O salto é o **mundo contínuo interconectado** descrito acima, com Firelink Shrine no centro e sem viagem rápida até metade do jogo. É o level design mais citado da série.
- Estus substitui a grama: cura finita que só recarrega na fogueira. Magia vira **usos por descanso** (sistema vanciano), sem barra de MP.
- **Humanidade** é o recurso multiuso: voltar a forma humana (online ligado), avivar fogueira, aumentar drop. Hollowing não corta HP aqui — o castigo de morrer é perder o online, não a vida.

### Dark Souls 2 (2014): o experimento divisivo

- Direção sem Miyazaki (ele virou presidente do estúdio), mundo mais linear em leque a partir do hub Majula, viagem rápida desde o começo. Ganhou qualidade de vida (respec com Soul Vessel, reparo automático na fogueira, Bonfire Ascetic pra reviver área/chefe em dificuldade maior) e perdeu a geografia dobrada — o elevador que sobe de um moinho pra um lago de lava virou meme de incoerência espacial.
- **Adaptabilidade (ADP)**: o atributo que controla os **i-frames do rolamento** e a velocidade de usar item. Com ADP baixo, o rolamento "vaza" golpe que visualmente não pegou. A lição negativa clássica: esconder sensação de controle atrás de stat que o jogo não explica gera frustração que parece bug.
- **Soul Memory**: matchmaking online pelo **total de almas já ganhas na vida**, não pelo nível. Quem farmou ou perdeu alma fica preso em faixa alta pra sempre, separando amigos e punindo jogar muito. A série abandonou e voltou a nível + upgrade de arma.
- **Power stance**: empunhar duas armas da mesma classe (com 1,5× do requisito) destrava moveset duplo próprio. É a melhor ideia do DS2 e a que mais faz falta nos outros.
- Morrer corta HP máximo aos poucos (hollowing progressivo), empurrando o jogador a gastar Human Effigy — castigo em espiral que os outros jogos evitaram.

### Bloodborne (2015): defesa vira ataque

- Sem escudo útil (o único é piada do próprio jogo): a defesa é **quickstep** curto e rápido e a arma de fogo na mão esquerda, que serve pra **parry à distância** no meio do golpe inimigo.
- **Rally**: ao tomar dano, parte da vida perdida fica "recuperável" por alguns segundos; bater de volta nesse janela devolve a vida. Apanhar vira convite pra agredir, não pra recuar e beber frasco. É a inversão mais elegante da série: o mesmo esqueleto Souls, identidade oposta.
- **Trick weapons**: cada arma tem duas formas transformáveis no meio do combo (serra que vira serrote longo, bengala que vira chicote). Poucas armas, cada uma com moveset duplo — profundidade por item, não por quantidade.
- Cura volta a ser consumível (Blood Vial, farmável/comprável), balas de mercúrio são munição finita que pode ser feita da própria vida. **Insight** é moeda de conhecimento: ver o horror aumenta o número, muda o que você enxerga no mundo e pode ser gasto em loja.
- **Chalice Dungeons**: masmorras procedurais opcionais em camadas, com chefes exclusivos. O experimento de conteúdo infinito da série — e o aviso de que procedural sem curadoria vira corredor repetido.

### Dark Souls 3 (2016): a síntese rápida

- Combate acelerado com DNA de Bloodborne (rolamento longo, ritmo agressivo) sobre a base DS1. Mundo mais linear, mas com atalhos internos excelentes por área.
- **Weapon Arts**: cada arma ganha habilidade especial (postura, golpe carregado, buff) que gasta **FP**, a barra azul nova que também paga magia — o MP voltou, dividindo orçamento com a arte da arma.
- **Estus dividido**: frascos de cura e frascos de FP (Ashen Estus) somam um total que o jogador reparte na fogueira. Build de mago troca cura por magia na mão, sem menu escondido.
- **Ember** substitui humanidade: +HP máximo e online ligado até morrer. Invasão favorece mundo com aliados invocados, tentando equilibrar o 3-contra-1.

### Sekiro: Shadows Die Twice (2019): sem build, só duelo

- A ruptura maior: **sem stamina, sem build de atributos, sem armas trocáveis, sem online**. Um protagonista fixo (Wolf), uma katana, e o sistema de **postura**: bloquear e deflectir enche a barra de postura do inimigo; postura quebrada = deathblow, não importa o HP restante. Defender bem é atacar.
- **Deflect** é o parry virado verbo principal: bloquear no instante do impacto não gasta postura sua e enche a do inimigo, com som de aço que vira metrônomo da luta. Chefe de Sekiro é duelo de ritmo, não prova de orçamento.
- **Ataques perilous** (kanji vermelho) exigem resposta específica: thrust pede Mikiri Counter, sweep pede pulo, grab pede esquiva. Leitura de símbolo + resposta certa, como jogo de ritmo.
- Progressão é **habilidade e ferramenta**, não número: árvore de skills, próteses de braço (shuriken, machado, guarda-chuva, chama) com munição própria, e aumento de HP/postura só matando chefes e mini-chefes (prayer beads). Não dá pra farmar nível e atropelar o chefe — ou você aprende o duelo, ou não passa.
- **Ressurreição**: morrer uma vez levanta no lugar (com custo e doença espalhando pelo mundo, Dragonrot). Stealth e gancho vertical entram como verbos de exploração que a série nunca teve.

## Narrativa, missões e mundo

> **Aviso de spoiler**: esta seção descreve premissa, arco e finais de todos os jogos. Quem pretende jogar sem saber nada deve pular pra seção visual.

### A história dentro do jogo, por jogo

- **Demon's Souls**: o reino de Boletaria, sob o rei Allant, abusou das artes da alma e acordou o **Old One**, entidade que cobre o mundo de névoa e demônios que roubam almas. Você é um aventureiro preso no Nexus, matando arquidemônios pra juntar poder e descer ao Old One. Finais: **adormecer o Old One** com a Maiden in Black (o mundo se salva, você vira lenda esquecida) ou **matar a Maiden e aceitar o poder** (você vira o novo demônio). Dois finais, uma escolha moral seca, sem cutscene longa.
- **Dark Souls 1**: a Primeira Chama criou disparidade (luz/trevas, vida/morte) e as Lord Souls de Gwyn, Nito, a Bruxa de Izalith e o Pigmeu Furtivo (a Dark Soul, herança humana). A chama está apagando, a maldição dos mortos-vivos (Darksign) se espalha, e Gwyn já se queimou uma vez pra prolongar a Era do Fogo. Você, o Chosen Undead, toca os dois sinos, pega o Lordvessel, coleta as Lord Souls e enfrenta o que restou de Gwyn no Kiln. Finais: **Link the Fire** (queimar-se e prolongar a era dos deuses) ou **Dark Lord** (ir embora e começar a Era das Trevas, era humana). As duas serpentes primordiais, Frampt e Kaathe, contam versões opostas da verdade — o jogo nunca diz quem mente.
- **Dark Souls 2**: séculos depois, em Drangleic, o ciclo se repetiu tantas vezes que ninguém lembra dos nomes. O rei Vendrick se escondeu da própria rainha Nashandra (fragmento de Manus, o pai do Abismo), e você busca uma cura pra maldição que nem sabe se existe. Finais: **sentar no Throne of Want** e virar o próximo combustível/monarca, ou (na edição Scholar) **ir embora com Aldia**, recusando o ciclo sem saber o que vem depois. O tema é o esquecimento: reinos sobem, chama apaga, todo mundo hollow.
- **Dark Souls 3**: a chama quase acabou de vez; os Lords of Cinder, que deviam se queimar de novo, abandonaram os tronos. Você é um Unkindled (cinza fraca demais pra virar chama) caçando os lordes pra arrastá-los de volta. Quatro finais: **linkar** de novo, **deixar apagar** com a Fire Keeper, **usurpar a chama** como Lord of Hollows (questline longa e escondida) e uma variação trágica de tentar roubar a chama na mão. A DLC Ringed City fecha a trilogia no fim do mundo, com Gael juntando a Dark Soul pra uma pintora criar um mundo novo — a série termina falando de fazer arte com o que restou.
- **Bloodborne**: Yharnam, cidade vitoriana governada pela Healing Church, que cura tudo com sangue antigo — e o sangue transforma gente em fera. Você é um caçador estrangeiro preso na noite da caçada, ligado ao Hunter's Dream de Gehrman. Por baixo do horror gótico há horror cósmico: os Great Ones, entidades além da compreensão, e a tentativa humana de ascender pelo sangue e pelo conhecimento (Insight). Três finais: **acordar** e esquecer (Gehrman te liberta), **substituir Gehrman** como prisioneiro do sonho, ou, consumindo três cordões umbilicais escondidos, **matar a Moon Presence e renascer como Great One bebê** (Childhood's Beginning). A história é sobre o preço de querer saber.
- **Sekiro**: o mais direto da série. Japão do período Sengoku, clã Ashina em queda; você é Wolf, shinobi de um braço só, jurado ao jovem senhor Kuro, herdeiro do sangue do Dragão que concede imortalidade. Genichiro quer a imortalidade pra salvar Ashina; Kuro quer cortá-la pra ninguém mais morrer por ela; Owl, seu pai adotivo, quer o poder pra si. Quatro finais conforme lealdade e itens: **Shura** (obedecer Owl, trair Kuro, virar demônio de matança), **Immortal Severance** (matar Kuro a pedido dele), **Purification** (Wolf se mata no lugar) e **Return** (devolver o sangue do Dragão à origem, no oeste). É a única história da série contada com cutscene e diálogo claros — e mesmo assim os finais bons exigem questline escondida.

### Construção de narrativa: como a história é contada

- **Item lore**: a maior parte da história mora em **descrição de item** — três, quatro linhas por espada, anel e alma de chefe. Miyazaki conta que lia fantasia em inglês sem vocabulário completo e preenchia os buracos com imaginação; o jogo reproduz isso de propósito: pista suficiente pra imaginar, nunca o texto completo.
- **Narrativa ambiental**: cadáver com item específico encostado na árvore certa, sala queimada, estátua sem cabeça, chefe guardando o túmulo da própria família. **Onde** o item está conta metade da história; a descrição conta a outra metade.
- **NPC críptico e econômico**: ninguém faz monólogo de exposição. NPC fala em frases curtas, ri de um jeito estranho, some, reaparece hollow. A informação vem enviesada por quem fala — serpente, deus e mendigo têm agenda.
- **Silêncio como ferramenta**: sem trilha na exploração (só vento, passo e sino distante), música reservada pra chefe e momento-chave. O vazio sonoro faz o jogador ouvir o mundo — e ouvir a emboscada.
- **Estrutura cíclica e fragmentada**: a história grande já acabou; o presente é ruína e repetição. NG+ não é só dificuldade maior, é o ciclo se repetindo na frente do jogador.
- **Jogador arqueólogo**: Miyazaki já disse que Dark Souls é "incompleto" e foi completado pelas descobertas dos jogadores. Wiki, vídeo de lore e discussão coletiva são parte do sistema narrativo — a comunidade é o códice que o jogo se recusa a imprimir.
- Sekiro é o contraponto: protagonista com nome e passado, cutscene, objetivo claro. Prova que a fragmentação dos outros é **escolha**, não limitação do estúdio.

### Construção de missões: questline sem marcador

- **Sem diário, sem marcador, sem "quest aceita"**: NPC pede algo em diálogo, muda de lugar conforme o mundo avança, e o jogador que não prestou atenção perde a linha inteira. A "missão" é uma cadeia de encontros em lugares específicos, em ordem, muitas vezes com item entregue no meio.
- **Falha por avançar o mundo**: matar o chefe errado, entrar na área seguinte ou descansar no lugar errado pode fechar questline pra sempre naquela run. Solaire, Siegmeyer, Anri, Eileen, o desfecho de quase todo NPC é trágico e evitável só com conhecimento prévio — ou wiki aberta.
- **Recompensa é identidade, não só loot**: questline boa entrega arma/anel único **e** um final de personagem (e, nas grandes, um final do jogo: Lord of Hollows no DS3, os finais de Sekiro). Ajudar NPC até o fim costuma significar assistir ele hollow, louco ou morto — a recompensa mecânica vem com o soco emocional junto.
- **Missão que muda o mundo**: covenants e questlines alteram quem invade, quem ajuda em chefe, que área abre e que final fica disponível. Não há "missão de coleta" com contador; há gente com plano próprio cruzando o seu caminho.
- O custo é conhecido: sem guia, a maioria dos jogadores perde a maior parte disso na primeira run. A série aceita a perda como preço da descoberta — e o NG+ vira a segunda chance desenhada.

### Construção de mundo: geografia, facções e segredo

- **Geografia com lógica interna**: esgoto embaixo da cidade, prisão dentro do castelo, lago de lava sob a montanha. Região tem função no reino que foi, e o jogador lê essa função andando. Quando quebra (DS2), o jogador sente na hora.
- **Facções/covenants como lore jogável**: cada pacto é uma filosofia (luz do sol, trevas, defesa da floresta, caça a invasores) com item, juramento, recompensa e inimigo natural. Entrar num covenant é escolher um lado da história, não só um bônus.
- **Reação do mundo ao jogador**: tendência muda inimigo e evento (Demon's), matar NPC fecha loja e quest, matar o chefe abre o céu ou apaga a luz da área (Anor Londo escurece se você ataca a ilusão), Dragonrot adoece NPC em Sekiro conforme você ressuscita. O mundo registra, mesmo sem cutscene avisando.
- **Segredo como conteúdo de primeira classe**: parede ilusória, área opcional inteira atrás de gesto ou queda, chefe que só existe pra quem volta depois. A proporção de conteúdo escondido é altíssima — e é o que sustenta comunidade, vídeo e segunda run por anos.
- **Lore profundo sem cânone fechado**: nomes, datas e parentescos se conectam entre jogos (e a comunidade debate cada um), mas a FromSoftware quase nunca confirma interpretação. Ambiguidade mantida é estratégia: teoria nova é conteúdo novo gerado pelo jogador.

### O que pegar e o que não copiar (narrativa/missões/mundo)

- **Pegar**: item com 3 linhas de história; recompensa colocada num lugar que conta o que aconteceu ali; NPC com agenda própria que anda pelo mapa; final alternativo destravado por questline, não por menu de escolha; silêncio e som ambiente como tensão barata.
- **Pegar com adaptação**: questline sem marcador funciona em jogo de exploração lenta; em jogo web de sessão curta (BuddyPoke, Reino Minado), o equivalente é **dica diegética** — NPC que menciona o lugar, desenho no mapa, rumor — sem seta, mas sem exigir wiki.
- **Não copiar**: perder conteúdo pra sempre sem nenhum sinal (em jogo web, jogador fecha a aba e não volta); lore tão fragmentada que a história principal some; NPC que só avança se você descansar num ponto específico sem dizer nada. Descoberta sim, adivinhação não.

## Design visual e estética

### Direção de arte: ruína legível

- O visual Souls é **arquitetura maior que o personagem**: porta de 6 metros, escadaria infinita, catedral que vira arena. Escala é a primeira informação: você é pequeno, o mundo foi grande, agora está caindo.
- Cada área tem **tema visual único e nomeável** (cidade dos deuses ao pôr do sol, pântano venenoso embaixo da favela vertical, prisão de pedra, lago de cinzas). Miyazaki passava "palavras-imagem" pros artistas e deixava cada um desenvolver no próprio estilo, unificando depois — o mundo parece feito por muitas mãos porque foi, e isso vira riqueza em vez de inconsistência.
- **Paleta dessaturada com um acento**: cinza, marrom e azul frio dominam; o acento é fogo de fogueira, ouro de Anor Londo, vermelho de sangue em Bloodborne, laranja de outono em Sekiro. Cor saturada = importância, igual à regra do Stardew, só que em tom de luto.
- Decadência é textura: pedra lascada, tecido rasgado, metal oxidado, corpo deformado. Nada é novo, nada é limpo — o desgaste conta a história antes de qualquer texto.

### Silhueta: chefe e armadura se leem de longe

- Chefe bom se reconhece **em sombra**: cavaleiro de espada enorme, dragão sem escamas, fera de braço gigante. Silhueta exagerada num ponto só (arma, chifre, véu) e resto contido — o jogador lê o perigo antes de ver o detalhe.
- Armadura do jogador segue a mesma regra: elmo, ombreira e capa criam perfil; fashion souls (montar conjunto bonito ignorando stat) virou cultura porque o jogo oferece variedade de silhueta de verdade.
- Inimigo comum também: hollow curvado, cavaleiro ereto, besta de quatro patas. Postura entrega comportamento — quem anda ereto parrya, quem rasteja morde tornozelo.

### Arquitetura e iluminação

- Referência histórica real com **torção**: gótico europeu em Lordran, vitoriano de Londres em Yharnam (arquitetura "real com uma torção", nas palavras do level designer), Japão Sengoku em Ashina. Base reconhecível + exagero vertical = lugar que parece memória e pesadelo ao mesmo tempo.
- **Luz é direção**: fogueira é o único ponto quente e seguro; janela, fenda e céu guiam o olho pro caminho; área escura pede tocha e cobra atenção. Em Bloodborne, a lua e as lanternas fazem o papel; a noite vai piorando conforme a história avança, e a paleta acompanha.
- Névoa e distância fazem o resto: marco longe borrado vira promessa, e o fog também esconde o limite técnico do hardware da época virando atmosfera.

### Modelos, animação e engine

- Modelo 3D tradicional com textura pintada à mão em boa parte (painterly), normal map e desgaste desenhado na textura, não simulado. O detalhe mora na **superfície e na silhueta**, não em contagem absurda de polígono — é por isso que o visual envelhece bem e conversa com a preferência PS1-PS3/low-poly do Ginzu: forma forte, textura expressiva, pouca geometria desperdiçada.
- **Animação é gameplay**: wind-up longo e legível, impacto com pausa de frames (hitstop), recuperação que pune. O peso do golpe vem de timing e som, não de física. Inimigo e jogador usam a mesma linguagem de animação comprometida — justiça visual.
- A FromSoftware usa **engine própria** (a comunidade chama de Dantelion; nome e detalhes internos não são públicos oficialmente). A mesma base evoluiu de Demon's Souls até Elden Ring, o que explica sensação de movimento, menu e netcode parecidos por 15 anos — e também os defeitos herdados (câmera em parede, performance irregular no lançamento).
- **UI mínima e diegética onde dá**: barras finas no canto, ícone de item pequeno, menu em grade escura com fonte serifada. Nada de minimapa, bússola ou marcador na trilogia — a tela limpa obriga olhar pro mundo. O "YOU DIED" em letras enormes é a única UI que grita, e virou ícone cultural.

### Regras práticas pra pegar (visual Souls em jogo web/low-poly)

1. **Um marco gigante por área**, visível de longe, que depois vira lugar jogável.
2. **Silhueta primeiro**: chefe/inimigo reconhecível em preto sólido a 32px ou em low-poly sem textura.
3. **Paleta apagada + um acento quente** reservado pra segurança, objetivo ou perigo.
4. **Desgaste desenhado na textura** (lasca, mancha, remendo) em vez de modelo detalhado: barato e conta história.
5. **Luz como seta**: ponto quente = caminho/refúgio; escuridão = risco. Sem marcador.
6. **Animação com wind-up legível e hitstop** mesmo em sprite/low-poly: timing vende peso.
7. **UI que some**: barra fina, sem minimapa; tela limpa força atenção no cenário.

## O que pegar pros projetos do Ginzu

- **Reino Minado**: morte que derruba recurso recuperável numa corrida de volta (tesouro/selo caído no covil) é tensão pronta pra roguelite; chefe de área como exame da mecânica da região; atalho que encurta o caminho ao covil depois de descoberto; dificuldade em camadas por escolha do jogador (kindle/ascetic) em vez de menu seco; Pesquisa como build com compromisso e respec caro.
- **BuddyPoke Party**: mensagem assíncrona com vocabulário fechado (frase montada de peças) é social sem moderação de texto livre — perfeito pra jogo web de amigo; fantasma/marca de outros jogadores no lobby; covenant como time/facção com regra e recompensa própria; invasão virada minigame opt-in.
- **Halloween Brasileiro (deckbuilder)**: chefe como exame do arquétipo do deck; carta/item com 3 linhas de lore que constrói o mundo sem cutscene; final alternativo por questline de NPC entre runs; rally como carta/mecânica de "apanhar e bater de volta pra recuperar".
- **Jogos web em geral**: um recurso só com usos concorrentes; checkpoint que revive o desafio; atalho como recompensa; silhueta e paleta com um acento; segredo opcional que sustenta comunidade.

## O que não copiar

- **Opacidade que exige wiki**: ADP escondido, tendência sem explicação, questline que falha em silêncio. Em navegador, fricção zero é a regra do Ginzu — mistério sim, manual externo obrigatório não.
- **Castigo em espiral**: HP máximo caindo a cada morte (DS2, Demon's) empurra quem já está perdendo pra perder mais. Dificuldade boa é parede, não areia movediça.
- **Soul Memory e matchmaking punitivo**: nunca separar amigo de amigo por métrica invisível — no BuddyPoke isso mataria o jogo.
- **Runback longo e vazio até o chefe**: a série mesma corrigiu isso com atalho e, depois, com Stake of Marika no [Elden Ring](elden-ring.md). Repetir caminho sem decisão é só tempo roubado.
- **Escala AAA**: mundo gigante, cem armas, cinquenta chefes. O que funciona é o loop pequeno e bem amarrado; um mapa curto com atalho bom carrega o sentimento inteiro.
- **Câmera e performance ruins como "charme"**: não é charme, é defeito que a direção de arte sobreviveu.

## Relação com as outras referências

- **[Elden Ring](elden-ring.md)**: o mesmo núcleo (stamina, morte e recuperação, checkpoint, build, invasão/mensagem) transplantado pra mundo aberto com Torrent, Sites of Grace e Ashes of War. Ler junto: lá está o que muda quando a parede vira campo aberto.
- **Stardew Valley**: o oposto complementar — sem game over, sem punição, aconchego. Os dois provam que loop bem amarrado importa mais que gênero; e os dois usam cor saturada = importância.
- **Slay the Spire / Inscryption**: chefe como exame e lore em fragmento de carta/item são primos diretos do design Souls em formato deckbuilder.

## Fontes

- Núcleo (stamina, fogueira, almas, atalho, chefe-exame): https://hayao.dev/docs/codex/anchor-dark-souls
- Mecânicas e mundo contínuo do DS1: https://www.edgepedia.org/dark-souls-video-game
- Kindle 5→10→20, humanidade, poise e mancha de sangue: https://dragoonapps.com/tool/game-wiki/dark-souls-remastered
- Vendas oficiais da série (27 milhões, DS3 10 milhões): https://www.fromsoftware.jp/ww/pressrelease/20200519_darksoulsseries_salesdata.html
- História da série, ADP, power stance, weapon arts/FP: https://gaming.news/codex/from-demons-souls-to-elden-ring-history-of-fromsoftwares-games/
- World Tendency, power stance e weapon arts como marcos: https://gamerant.com/best-feature-every-soulsborne-game
- ADP/i-frames, Soul Memory e power stance em detalhe: https://iqbguides.titanproject.app/games/dark-souls-2/guides/306
- Rally (Bloodborne) e postura/deflect (Sekiro): https://gamecritics.com/ali-arkani/shaking-up-souls-the-divergence-of-sekiro/
- Linhagem soulslike e as bifurcações Bloodborne/Sekiro: https://ntgame.com/en/specials/soulslineage/
- Online assíncrono: mensagens, manchas, fantasmas, sinais: http://darksouls.wikidot.com/online
- Multiplayer DS3, invasão e covenants: https://www.polygon.com/2016/4/20/11466700/dark-souls-3-how-to-play-online-multiplayer-summon-invaded
- Processo de arte, "palavras-imagem" e temas por área (Design Works): https://www.barnardtranslations.com/post/dark-souls-design-works
- Mapa primeiro, verticalidade e atalhos (entrevistas compiladas): https://medium.com/@Jamesroha/world-design-lessons-from-fromsoftware-78cadc8982df
- Arquitetura de Yharnam, gótico vitoriano e "torção": https://xprmts.com/blogs/journal/bloodborne-victorian-gothic-art
- Yharnam: verticalidade e gothic revival: https://en.wikipedia.org/wiki/Yharnam
- Direção de arte que envelhece bem (Bloodborne/Elden Ring): https://gamerant.com/fromsoftware-good-consistent-art-direction-elden-ring-bloodborne/
- Engine própria e nome não oficial Dantelion: https://courses.ideate.cmu.edu/15-104/f2022/2022/09/06/lo-dark-souls/
- Narrativa fragmentada, item lore e jogador arqueólogo: https://eludamos.org/index.php/eludamos/article/download/6618/7156/27901
- Miyazaki: história depois do layout, dica vaga, descrição de item: https://soulslore.wikidot.com/das1-game-no-shokutaku
- Infância lendo fantasia e preenchendo buracos: https://jmdesantis.com/2017/03/borne-from-the-soul-storytelling-in-dark-souls/
- Linha do tempo da lore DS1–DS3 e finais: https://narrativeatlas.studio/blog/dark_souls_1/complete-lore-timeline/
- Finais do DS3 explicados: https://collider.com/dark-souls-3-endings-explained/
- Finais de Sekiro explicados: https://collider.com/sekiro-every-ending-explained/
- Finais marcantes da série (Demon's, Bloodborne, Sekiro, DS): https://www.dualshockers.com/best-soulsborne-endings-ranked/
