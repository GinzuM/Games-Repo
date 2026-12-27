# Jogos de referência do Ginzu — como foram feitos

Links enviados pelo Ginzu em 20/12/2026 para aprender as mecânicas e técnicas. Análise feita a partir de fontes públicas (case studies, imprensa e repositórios citados); onde a arquitetura não foi divulgada, está marcado como inferência.

## 1. Project P.I.T.T. (Fr0ke/Froke)

- **O que é:** sandbox incremental em primeira pessoa. Você é um estagiário que fabrica patinhos de borracha e alimenta um buraco corporativo (a Maw), construindo máquinas de física cada vez mais absurdas: ventiladores, ímãs, painéis, molas, lançadores. Combo de entregas paga mais; o lucro compra ferramentas; a Maw cresce.
- **Engine:** Godot. Todo objeto é um RigidBody3D com massa e colisão de verdade — a graça é a física emergente, não animação roteirizada.
- **Visual:** low-poly estilo PSX, brutalismo de escritório, sátira corporativa. Gráfico simples com direção de arte forte.
- **Design visual e estética:**
  - **Paleta de repartição contra um objeto ridículo:** concreto cinza, luz industrial dura e espaço corporativo opressivo fazem o patinho amarelo saturado virar o ponto de cor que o olho acha sem marcador — mesma regra do Stardew (cor/contorno só no interativo), em 3D: cenário apagado, objeto de gameplay gritando.
  - **PSX como narrativa:** low-poly, textura lo-fi granulada/ditherizada e tremor de vértice (vertex wobble) deixam o escritório com cara de survival horror corporativo. Receita geral no Godot (o pipeline interno não é público): SubViewport em baixa resolução ampliado com nearest, snap de vértice no shader, textura sem filtro/mipmap, quantizar cor pra ~15 bits com dither Bayer no fim; affine warping com moderação e subdividindo plano grande.
- **Narrativa, missões e mundo:**
  - **História:** você é o estagiário novo; seu trabalho é fabricar patinhos de borracha e jogar num buraco corporativo sem fundo, a Maw, que paga por entrega e cresce a cada fase. Não há cutscene explicando a empresa: pôsteres de segurança vão ficando mais desesperados, texto na parede e salas escondidas contam quem você serve — e críticas apontam que as perguntas (quem é a empresa, o que é a Maw) ficam sem resposta fechada, com final normal e um final secreto. Spoiler leve: o arco é "de estagiário a especialista do buraco" em 6–10 horas.
  - **Missões/objetivos:** não existe quest log; a missão é uma meta física — anéis concêntricos ao redor do buraco enchem, a fase avança, a sala muda de verdade e um produto novo entra (patinho → caixa registradora → piñata → itens montados de peças). Recompensa é dinheiro no terminal que compra ferramenta, e combo (muita entrega ao mesmo tempo) multiplica o pagamento: o objetivo narrativo ("alimente mais") e o econômico são o mesmo número.
  - **Mundo:** uma instalação só, que reage ao jogador crescendo e mudando de layout por fase. Facção não há; o antagonista é o sistema — a empresa nunca aparece como pessoa, só como pôster, terminal e buraco.
  - **Lição pro Ginzu:** história ambiental barata (pôster que muda por fase) + meta visível no cenário (anel enchendo, buraco crescendo) dispensa diálogo e cutscene; serve pra Reino Minado (covil que cresce, placa da vila que muda) e pra qualquer incremental.
- **Lições reaproveitáveis:**
  - Física como mecânica central: ferramentas que aplicam força (vento, magnetismo, mola) geram gameplay emergente sem programar cada interação.
  - Loop incremental dentro de um mundo 3D explorável, em vez de menu de clicker.
  - Escopo pequeno (uma sala que evolui) com sistemas que se combinam.
- **No nosso repertório:** godotengine/godot, shaders PSX p/ Godot, jrouwe/JoltPhysics, menacingmecha/godot-psx-style-demo.

## 2. Messenger (Abeto) — messenger.abeto.co

- **O que é:** entregador de cartas num planetinha esférico no navegador, multiplayer leve (salas de até 10 jogadores, comunicação só por emoji 3D), ~15 minutos de jogo, funciona com um dedo no celular.
- **Stack confirmada (Awwwards):** Three.js + three-mesh-bvh, JavaScript vanilla e C++ (WebAssembly), modelos em Houdini e Blender, UI em Figma/Photoshop. Multiplayer via WebSocket em Node.js. Texturas KTX2 e shaders customizados.
- **Truques que fazem parecer mágica:**
  - Gravidade central: a física puxa para o núcleo do planeta; câmera dinâmica funciona em qualquer ângulo; árvores e textos se orientam pela curvatura.
  - Atlas de cor minúsculo: uma textura 16x16 com todas as cores do jogo.
  - Orçamento de performance: ~5,7 MB de carregamento inicial, ~17,5 MB total; LOD customizado e descarregamento de memória do que não está em uso.
  - Mundo pequeno de propósito: menos geometria, mais capricho por metro quadrado.
  - Áudio espacial em camadas: cada área tem seu som e o som guia o jogador.
- **Design visual e estética:**
  - **Ilustração 3D com contorno:** cel-shading com outline desenhado, imperfeito de propósito; a equipe fez sistema próprio pra controlar espessura, cor e transparência da linha "até o pixel". Contorno separa casa/árvore/personagem do fundo sem textura detalhada, igual à keyline do Stardew.
  - **Atlas de cor 16×16 como paleta-mestra:** todas as cores moram numa texturinha; mudar clima/luz do mundo é trocar o atlas — equivalente 3D da troca de paleta por estação. Mundo modelado como cubo desenrolado (unwrap) e depois esferificado, pra editar como mapa plano.
  - **Personagem = cor:** roupa e cabelo aleatórios pra cada jogador se reconhecer no multiplayer (lição direta pro BuddyPoke); vegetação troca placeholder por geometria otimizada com shader; roupa molha na água e seca aos poucos — estado no corpo, sem HUD.
- **Narrativa, missões e mundo:**
  - **História:** você acordou atrasado e restam cinco entregas num planetinha onde dá pra andar em qualquer direção e voltar ao mesmo ponto. Sem vilão, sem timer, sem combate: cada entrega é uma historinha fechada com piada ou virada (spoiler leve: a carta de reclamação que o chefe achou engraçada; o marido escondido na caverna cuja esposa manda roupa limpa fingindo que ele "ganhou"; a confusão de nomes que entrega dezenas de pacotes de miojo pro cientista errado; a oferenda da senhora que não sobe mais ao templo; a carta que o músico escreveu pra si mesmo jovem).
  - **Missões:** fetch quest assumida e invertida — pegar com um NPC, atravessar o planeta seguindo pista de diálogo e ponto de referência (templo, fábrica, praça), entregar e ver a resolução na conversa. Recompensa não é item nem moeda: é o desfecho da historinha e conhecer o mapa. Checklist simples (0/3 por linha) sem marcador flutuante gigante.
  - **Mundo:** ~7 lugares com silhueta, cor e som próprios (bairro, praça, cemitério, praia, templo da montanha, floresta, fábrica), inspirados em cidades asiáticas de porte médio. O mundo reage pouco ao jogador — quem reage são as pessoas; outros jogadores aparecem como entregadores e só falam por emoji 3D, o que mantém o tom calmo e evita chat tóxico por design.
  - **Lição pro Ginzu:** cinco missões curtas com começo-meio-fim e recompensa emocional valem mais que 50 fetch quests genéricas; mundo pequeno onde cada lugar tem nome, cor e som dispensa minimapa. Molde pronto pra missão de NPC no BuddyPoke ou num jogo web de 15 minutos.
- **No nosso repertório:** mrdoob/three.js, gkjohnson/three-mesh-bvh, KTX-Software/Basis Universal, Blender, socketio/socket.io ou websockets/ws, Howler/Tone p/ áudio espacial.

## 3. Hop.Earth (DVLPLONDON) — hop.earth

- **O que é:** dirigir em qualquer estrada real do planeta no navegador: você cai de paraquedas num lugar, chama um carro e dirige pelas ruas de verdade, com multiplayer e corridas.
- **Stack:** Three.js/WebGL no cliente; estradas geradas em tempo real a partir dos vetores do OpenStreetMap; relevo de dados de elevação por satélite (Copernicus DEM, IGN francês, CNIG espanhol); servidores de tiles próprios para estradas e elevação; servidor multiplayer Socket.IO e camada de autenticação separada.
- **Truques que fazem parecer mágica:**
  - Nada de mapa baixado: o mundo é gerado proceduralmente no aparelho do jogador, tile a tile, conforme ele se move — e descartado atrás dele.
  - Dado aberto como conteúdo: OSM fornece rua, tipo de via, mão única, túnel, ponte e cruzamento; o código transforma vetor + altura em malha 3D dirigível.
  - Arquitetura separada em serviços: auth/portal, servidor de jogo, serviço de tiles de estrada, serviço de elevação.
- **Design visual e estética:**
  - **Esqueleto real, carne simplificada:** estrada e relevo vêm de dado real; prédio, textura e decoração são procedural simplificado, não fotorealismo. Sem prédio de propósito: o orçamento vai pra geometria dirigível (estrada, cruzamento, túnel, ponte) — "não dá pra dirigir em cima de prédio".
  - **Noite como truque de orçamento:** atmosfera predominantemente noturna, farol e poste guiando, grama geométrica; escuridão e neblina escondem a ausência de cidade, herança direta do PS1. Paleta manda na legibilidade: asfalto escuro, faixa clara, guard-rail lendo em velocidade. Pipeline exato de textura/shader não é público nas fontes consultadas.
- **Narrativa, missões e mundo:**
  - **História:** não há enredo; a narrativa é o lugar real — cair de paraquedas na sua rua, na estrada da viagem, no outro lado do planeta. Quem conta história é a memória do jogador sobre o mapa de verdade.
  - **Missões/objetivos:** objetivo livre e social — explorar, chamar o carro, correr com outros jogadores em rota combinada. Recompensa é chegar e mostrar o lugar, não loot.
  - **Mundo:** o planeta inteiro como geografia, sem facção nem lore; o mundo "reage" gerando tile conforme você anda e descartando atrás. Limite honesto: onde o OSM é fraco, a estrada é fraca — qualidade do mundo = qualidade do dado aberto.
  - **Lição pro Ginzu:** dado aberto vira conteúdo infinito de graça, mas narrativa precisa vir de outro lugar (missão, corrida, colecionável por região); mapa real sozinho é brinquedo, não jogo.
- **Observação:** matérias citam um repositório público do projeto (DVLPLONDON/Hop) com uma fatia executável da stack; a busca no GitHub em 20/12/2026 não confirmou esse repositório (pode ter mudado de nome ou visibilidade), então tratar como não verificado.
- **No nosso repertório:** categoria Mapas e geolocalização inteira (Leaflet, MapLibre, Nominatim, OSRM, Valhalla, PMTiles, turf), Cesium, three-mesh-bvh, socketio/socket.io, procedural/terrain.

## Lição comum dos três

Nenhum dos três vence por gráfico pesado. Vencem por escopo pequeno e sistema forte: física emergente (P.I.T.T.), mundo minúsculo caprichado (Messenger) e dado aberto virando mundo (Hop.Earth). Direção de arte e orçamento de performance valem mais que contagem de polígonos.

## 4. Witch Hat Atelier em Rust (hiyokun-d) — referência do Ginzu

- **O que é:** simulação da magia de Witch Hat Atelier: você desenha o selo à mão e o app reconhece o desenho e dispara a magia. Rust com Bevy, workspace com app de canvas e núcleo de magia separado (crates/magic-core).
- **A ideia genial:** o sistema de magia do anime é programação disfarçada. Sigilo no meio = a linguagem (o que é a magia, ex.: fogo). Sinais ao redor = o código (como ela se comporta). Anel fechando tudo = o compilador (quando roda). Anel com abertura = magia preparada esperando; fechar o traço dispara. Cada parte ignora as outras, e o comportamento emerge da combinação.
- **Reconhecimento com confiança visível:** o app mostra quanto seu desenho convenceu o "compilador" (ex.: fire 75%), então você sabe se falhou por desenhar mal ou pela regra. Feedback de erro como mecânica.
- **Regras do mangá virando código:** tinta fora do anel não conta; selo dividido em dois objetos dispara ao encostar; círculos dentro de círculos e selos conectados compõem magias maiores.
- **Lições reaproveitáveis:** desenho livre como entrada de jogo (reconhecimento de gesto/traço), sistemas combináveis tipo "linguagem + modificadores + gatilho", mostrar a confiança do reconhecimento pro jogador aprender. Combina com $1 Recognizer e bibliotecas de gesture recognition do catálogo.
- **Design visual e estética:**
  - **Tinta sobre papel é a interface:** poder se lê por densidade e simetria do selo — geometria limpa e simétrica parece forte e estável sem brilho nem partícula. Traço do jogador não pode ser alisado até virar vetor perfeito (perde o "eu desenhei") nem ficar cru demais (reconhecimento parece injusto); tinta com espessura variável e feedback de confiança pintado no próprio selo é o meio-termo.
  - **Estado visual = regra visual:** anel aberto = magia preparada, fechar = dispara, tinta fora do anel não conta. Pipeline visual interno do app (shader, textura de papel, suavização) não é público nas fontes consultadas.
- **Narrativa, missões e mundo (a obra que inspira):**
  - **História:** Coco, filha de costureira que sonha ser bruxa num mundo onde "bruxa nasce, não se faz", espia o bruxo Qifrey desenhando magia e descobre o segredo: magia é desenho, qualquer um pode. Tentando sozinha com um livro misterioso, ela petrifica a própria mãe com magia proibida; Qifrey a toma como aprendiz pra desfazer o erro e achar quem deu o livro. Arco é aprendizado + culpa + conspiração: a sociedade das bruxas esconde o segredo (quem descobre tem a memória apagada), os Knights Moralis policiam e os Brimmed Caps querem libertar a magia a qualquer custo.
  - **Missões:** na obra, exame de aprendiz, resgate e tarefa de ateliê funcionam como quest que ensina uma técnica nova por vez; no app, a "missão" é desenhar o selo certo — objetivo, tentativa e feedback de confiança na mesma tela, recompensa é a magia acontecer.
  - **Mundo:** facções com regra clara (chapéu pontudo = lei, aba larga = fora da lei), geografia de ateliês e cidade mágica, e um segredo central que reorganiza tudo que o jogador achava que sabia. Lore é a própria mecânica: saber desenhar é saber a verdade do mundo.
  - **Lição pro Ginzu:** segredo de mundo que é também a mecânica (desenhar = programar) faz tutorial, lore e gameplay serem a mesma coisa; facção se lê pelo chapéu/silhueta antes de qualquer diálogo.

## 5. Clássicos MUGEN e jogos de luta personalizados

- **MUGEN (Elecbyte, 1999):** a engine clássica de jogo de luta 2D totalmente personalizável: personagens, cenários, screenpacks e sons são arquivos que qualquer um cria e mistura. É o motivo de existirem lutas impossíveis tipo Goku contra Ryu contra um boneco de palito. A engine original é fechada e antiga, mas o formato de personagem (.def/.cns/.sff/.air) virou padrão de fato da comunidade.
- **Ikemen GO (já no catálogo):** o sucessor aberto, em Go, compatível com recursos MUGEN, com online, rollback e recursos modernos. É o caminho atual pra montar um jogo de luta com qualquer personagem.
- **Família e ferramentas:** Ikemen Plus Ultra (ramo clássico S-SIZE), Castagne (engine de luta em Godot), Sakuga Engine (Godot 4 + C#, rollback), NightSkyEngine (framework de luta em Unreal), OpenBOR e Paintown (beat 'em up personalizável no mesmo espírito: personagem e fase como pacote de arquivos).
- **Lição reaproveitável:** conteúdo como dado, não como código. Personagem é uma pasta com sprites, animações e script de golpes; a engine só interpreta. É o mesmo princípio de modding que faz um jogo viver por décadas, e serve pra qualquer gênero: item, fase, inimigo e carta como arquivo editável pela comunidade.
- **Design visual e estética:**
  - **Sprite indexado de paleta compartilhada:** PNG de 256 cores com a mesma paleta em todos os sprites e cor de índice 0 = transparência. Trocar o arquivo de paleta (.act) recolore o personagem inteiro — variação de cor barata, igual à peça do BuddyPoke. No SFF v2 existe sprite truecolor, mas ele perde efeito que trabalha por índice de paleta.
  - **Eixo é o pé:** cada sprite tem grupo, número e eixo que alinha com a posição do lutador (entre os pés; no pulo, onde os pés estariam). Eixo torto = tremedeira entre frames. Escala é declarada no .def (`localcoord`, ex. 320×240) e retrato tem slot fixo (9000,0 / 9000,1): convenção visual como protocolo pra personagem de outro jogo entrar no roster.
  - **Cenário/screenpack em camadas trocáveis:** fundo com parallax, lifebar, seleção e fonte bitmap são arquivos; a cara do "jogo" é montada pela comunidade. Autoria clássica no Fighter Factory.
- **Narrativa, missões e mundo:**
  - **História:** a engine não tem enredo; cada personagem traz o seu (intro, win quote, rivalidade) e o modo arcade costuma ser uma escada de lutas até um chefão. A narrativa mora no pacote do personagem, não no jogo — por isso Goku vs Ryu "funciona": o jogador monta o crossover na cabeça.
  - **Missões/objetivos:** vencer a escada, desbloquear personagem/cenário; recompensa é conteúdo novo da comunidade, não item.
  - **Mundo:** nenhum mundo contínuo; o "mundo" é o roster + cenários que o dono da instalação escolheu. Reação ao jogador é nenhuma — e é exatamente essa neutralidade que fez o formato durar décadas.
  - **Lição pro Ginzu:** se um jogo aceitar conteúdo da comunidade, escreva as três convenções (tamanho de sprite, eixo/âncora, paleta/regra de cor) e deixe a história vir no pacote; engine neutra + formato claro = ecossistema.

## 6. Jogos de navegador de referência (Weboteca)

Fonte indicada pelo Ginzu em 20/12/2026: o perfil Weboteca Descobertas Digitais no TikTok (@weboteca) posta séries "Sites pra você se divertir" e "Sites que você precisa conhecer". Os jogos abaixo foram separados por ele nas imagens e ficam junto dos outros jogos de referência deste arquivo; vale minerar o perfil de tempos em tempos atrás de referências novas.

- **gulper.io** — serpente multiplayer estilo slither: arena compartilhada, crescer comendo e cercar os outros. Lição: jogo .io clássico, entrar e jogar em segundos, sem conta.
  - *Visual/narrativa/missões:* sem história; serpente saturada e segmentada sobre arena escura, identidade é skin e comprimento. Objetivo único e legível (crescer, cercar, não bater), recompensa é tamanho e posição no ranking — narrativa emergente é a rivalidade da partida.
- **gartic.io** — desenhar e adivinhar com amigos, salas e chat. Lição: desenho livre como entrada social, o mesmo princípio do Witch Hat, só que multiplayer e com votação.
  - *Visual/narrativa/missões:* a arte é o desenho do jogador; interface some (tela branca, paleta curta, pincel grosso). Missão de rodada é desenhar a palavra e adivinhar a dos outros; recompensa é ponto e risada. Ferramenta social boa limita cor/espessura pra ninguém travar escolhendo.
- **krunker.io** — FPS multiplayer no navegador, de Sidney de Vries (2018), comprado pela FRVR em 2022. Começou em Three.js/WebGL e migrou pra renderizador WebGL próprio quando precisou do último desempenho; visual bloco e cor chapada é decisão de performance pra rodar em PC fraco, e o editor de mapas da comunidade segurou o jogo por anos.
  - *Visual:* voxel/blocado com flat shading, quase sem iluminação; mapa cinza/bege industrial pra inimigo colorido saltar. Clareza vence qualidade: menos partícula = alvo legível, e opção gráfica (sombra, partícula, escala de render) faz parte do design.
  - *Narrativa/missões/mundo:* sem campanha; classe, mapa e modo são o conteúdo, e o editor da comunidade é o "mundo" que cresce. Objetivo é frag/objetivo do modo, recompensa é skin e ranking. História emergente = clutch que vira clipe.
- **colheitaretro.com.br** — jogo de fazenda brasileiro inspirado no Orkut (Colheita Feliz): plantar, cuidar, colher, níveis e moedas. Lição: nostalgia como mecânica, loop de fazenda com timers e economia simples.
  - *Visual:* fazenda cartoon isométrica de era Flash, verde saturado, canteiro em grade com planta grande, ícone de ferramenta enorme. Nostalgia é paleta e grade, não resolução.
  - *Narrativa/missões/mundo:* história é a sua fazenda crescendo e a vizinhança visitando (no original, até roubar colheita do amigo); missão é timer de plantio e nível, recompensa é moeda e canteiro desbloqueado. Mundo social pequeno: casa, casinha do cachorro, cercado de animais e canteiros bloqueados mostrando o futuro na tela.
- **geo-fs.com** — simulador de voo no navegador sobre o planeta inteiro, de Xavier Tassin. Usa CesiumJS com imagem de satélite global, mais de 500 milhões de prédios gerados do OpenStreetMap, cerca de 40 mil pistas, clima real e física de voo com sustentação, arrasto e estol. É o primo avião do Hop.Earth: dado aberto do planeta virando mundo jogável.
  - *Visual:* a arte é fotografia — satélite global (gratuito anunciado a 1 m/pixel com melhoria por IA; HD é assinatura) + prédio extrudado do OSM. O blog oficial admite: textura única pra prédio do mundo inteiro fica genérica, e altura/telhado/cor que faltam são estimados/sorteados.
  - *Narrativa/missões/mundo:* sem enredo; missão é plano de voo que o jogador inventa (decolar da cidade dele, pousar no aeroporto conhecido), recompensa é reconhecimento do lugar. Mundo reage com clima real e ciclo dia/noite, não com história.
- **eaglercraft.com** — Minecraft de verdade no navegador: o código Java é compilado pra JavaScript/WebAssembly com TeaVM, com camada própria de OpenGL pra WebGL e proxy que traduz WebSocket pra TCP dos servidores. Lição técnica enorme sobre portar jogo pesado pra web; atenção: é port não oficial, sem afiliação com Mojang/Microsoft.
  - *Visual:* bloco cúbico com textura pixel art 16×16 por face, sem filtro; resource pack troca o jogo inteiro (bloco, GUI, fonte) sem tocar no código. Um tamanho-base + atlas = comunidade redesenha tudo. Copiar o sistema de pack, nunca o asset.
  - *Narrativa/missões/mundo:* história emergente de sandbox — objetivo declarado é vago (sobreviver, minerar, ir ao fim), mas a narrativa real é a base que o jogador construiu e o servidor onde joga. Missão autoimposta com recompensa em material e construção; mundo procedural reage a tudo que é colocado/quebrado.
- **v2.fiveplay.lol** — promessa de GTA V no navegador ("local web port"). Tratar com desconfiança: não é produto oficial da Rockstar, e site assim pode ser streaming disfarçado, isca ou pirataria. Registrar como referência do desejo, não como técnica confiável.
  - *Visual/narrativa:* sem referência aproveitável; não usar screenshot/asset daí como direção de arte. O desejo ("cidade aberta no navegador") se resolve com low-poly próprio, missão curta e bairro legível, tipo Krunker/Hop.Earth/Messenger.

## 7. Ferramentas e sites úteis (Weboteca)

- **it-tools.tech** — caixa de ferramentas do desenvolvedor rodando no navegador: gerar token, hash, bcrypt, UUID, criptografar texto e dezenas de utilidades. É open source (CorentinTh/it-tools) e dá pra hospedar a própria cópia.
- **reactbits.dev** — mais de 210 componentes React animados prontos: fundos, efeitos de texto e animações de UI pra copiar e colar. Combina direto com a categoria Frontend/UX do repertório.
- **ilovepdf.com/pt** — ferramentas de PDF online: converter, editar, assinar, comprimir, proteger. Lição de produto: uma página, uma ferramenta, zero fricção; cuidado ao enviar documento sensível pra serviço de terceiros.
- **pt.ifixit.com** — manual de reparos gratuito, passo a passo pra consertar praticamente qualquer aparelho. Conteúdo de comunidade com estrutura de wiki bem feita.
- **ambient-mixer.com** — misturar sons ambientes (floresta, fogueira, chuva) pra ouvir trabalhando ou relaxando. Lição: áudio em camadas com volume por canal, o mesmo truque do Messenger.
- **famelack.com** — TV e rádio ao vivo do mundo inteiro num mapa. Agregador de streams públicos; a legalidade de cada canal varia, usar com bom senso.

### Lição comum
Quase tudo aqui vence por fricção zero: abrir o link e já estar jogando ou resolvendo. Sem instalar, sem conta, sem tutorial longo. É o padrão que os nossos jogos e sites devem mirar.

**Nota de design visual e narrativa das ferramentas:** ferramenta web boa tem cara de ferramenta — it-tools é grade densa sem enfeite, iLovePDF é uma página por tarefa com botão gigante, iFixit é foto grande por passo (a "missão" é consertar, a recompensa é o aparelho funcionando), Ambient Mixer é slider por canal, Famelack é o mapa como interface. React Bits é tempero de UI pronto pra copiar, perigoso como identidade. Em jogo, visual é mundo; em ferramenta, visual é velocidade de achar o botão.

## 8. Referências dedicadas (arquivo próprio)

Jogos que o Ginzu pediu como referência técnica e de design, cada um com análise completa no seu arquivo:

- **Forager** — [`forager.md`](forager.md): idle que não fica idle, comprar terra como conteúdo, automação como recompensa, juice em tudo. Jogo favorito do Ginzu.
- **Megabonk** — [`megabonk.md`](megabonk.md): Vampire Survivors em 3D, movimento como mecânica principal, upgrade aleatório com raridade, 240 quests como sistema de desbloqueio.
- **Cookie Clicker** — [`cookie-clicker.md`](cookie-clicker.md): o pai do idle/incremental, curva de preço +15%, prestige que converte progresso, golden cookies, números com nome.
- **Hydroneer** — [`hydroneer.md`](hydroneer.md): mineração física sem inventário, trabalho braçal que vira fábrica movida a água, pressão e qualidade como puzzle de infraestrutura.
- **Vampire Survivors** — [`vampire-survivors.md`](vampire-survivors.md): o pai do bullet heaven, um verbo só (mover), escolha de 3 pausando o jogo, evolução arma+passiva, relógio de 30 min e meta em camadas.
- **Slay the Spire** — [`slay-the-spire.md`](slay-the-spire.md): o pai do roguelike deckbuilder, intenção do inimigo visível com número exato, mapa de nós como aposta, relíquias, remover carta como compra mais forte, ascensões e balanceamento por dados.
- **Inscryption** — [`inscryption.md`](inscryption.md): deckbuilder de horror, sacrifício como custo, sigilos como ícone combinável, anfitrião com personalidade, três atos que reescrevem a regra, found footage e ARG.

## Fontes de design visual, narrativa, missões e mundo (adicionadas em 2026-12-27)

- Project P.I.T.T.: pôsteres que pioram, fases/anéis, produtos novos, finais — https://candeyplus.com/project-p-i-t-t-review/ e https://store.playstation.com/en-th/concept/10019470
- Receita PS1 no Godot 4 (snap, affine, baixa resolução, dither) — https://dev.to/tommy91dev/how-to-get-the-ps1-look-in-godot-4-vertex-snapping-affine-warping-dither-57mo
- Messenger: contorno, atlas 16×16, cubo desenrolado, sete lugares — https://www.awwwards.com/messenger.html ; as cinco entregas e suas historinhas — https://fortcade.com/game/messenger/ e https://www.polygon.com/messenger-abeto-free-browser-game/
- Hop.Earth: esqueleto real/carne simplificada, sem prédios, noite/farol — https://explainx.ai/blog/hop-earth-drive-anywhere-satellite-maps-game-august-2026 e https://byothe.fr/en/Hop-Earth-Test-free-driving-game-real-world-roads/
- Witch Hat Atelier: sigilo/sinais/anel e simetria como força — https://aniflixy.com/how-to-draw-spells-in-witch-hat-atelier-guide-to-magic-glyphs-and-symbols/ ; história da Coco, Qifrey e facções — https://www.animenewsnetwork.com/review/witch-hat-atelier/gn-1/.160787
- MUGEN/Ikemen: paleta indexada, cor 0, eixo, SFF — https://network.mugenguild.com/justnopoint/1.0docs/tutorial1.html e https://rugen.dev/docs/creating/sprites-sounds/
- Krunker: flat shading e clareza acima de qualidade — https://lemonarcade.com/games/krunker-io
- Colheita Feliz original: canteiros, casa, cercado, roubo entre amigos — https://pt.wikipedia.org/wiki/Colheita_Feliz
- GeoFS: satélite, prédios OSM, textura única genérica — https://www.geo-fs.com/ e https://blog.geo-fs.com/search?updated-max=2023-06-30T04:10:00-07:00&max-results=7
- Minecraft/Eaglercraft: textura 16×16 e resource pack — https://mineplay.io/mods/whimscape
