# Unreal Engine 5 — GASP, ledge system e ragdoll

> Origem: reel enviado pelo Ginzu em 30/12/2026, da conta locodev.dev, mostrando um sistema de pendurar/subir em bordas (ledge) sobre a base de animação da Epic, com ragdoll. Este arquivo não reproduz o reel: explica a técnica por trás, verificada em fontes públicas, e separa o que é específico da Unreal do que dá pra reaproveitar nos jogos web do Ginzu.

## A ideia em uma frase

Personagem que se move bem em 3D não é uma animação só: são três sistemas conversando — **locomoção** (andar, correr, virar, parar sem deslizar), **traversal** (detectar a borda, pendurar, deslocar de lado, subir) e **física do corpo** (cair, bater, virar ragdoll e levantar). O reel junta os três: a base de locomoção é o GASP da Epic, o ledge é um sistema de traversal por cima dela, e o ragdoll é o corpo físico assumindo quando a animação solta.

## 1. GASP — Game Animation Sample Project

O GASP é um projeto de exemplo gratuito da Epic, lançado junto da Unreal Engine 5.4 e atualizado para a 5.8. Ele não é um jogo: é uma caixa de ferramentas de animação pronta pra estudar e usar de base, com mais de 500 animações de captura de movimento de qualidade AAA, um personagem funcional e o Blueprint de animação montado.

O coração dele é o **Motion Matching**: em vez de uma máquina de estados com transições desenhadas à mão (idle → andar → correr, cada uma com blend), o sistema guarda um banco enorme de poses e, a cada instante, procura o quadro de animação que melhor combina com a pose atual do personagem e com a trajetória que ele vai fazer (para onde o jogador está mandando ir, em que velocidade, virando pra onde). É busca contínua no banco de poses (Pose Search Database), não grafo de estados. O resultado é locomoção que parece "pensada": o personagem antecipa a curva, planta o pé certo, para sem patinar.

Peças que o GASP usa junto:

- **Choosers e Proxy Tables** — tabelas de decisão que escolhem qual banco de poses consultar conforme o contexto (no chão, no ar, agachado, com arma). Na 5.8 o pawn Mover ganhou um Chooser com uma coluna de Pose Match melhorada: qualquer animação válida entra na busca e sai a melhor.
- **Pose Warping** — algoritmos que deformam a pose escolhida pra preencher buracos de cobertura do banco (ajustar direção, distância e orientação do corpo sem precisar de animação nova pra cada ângulo).
- **Traversal** — o mesmo motion matching serve pra pular, cair e escalar: com previsão de trajetória 3D, a transição pro salto e pra aterrissagem sai contínua. É aqui que o ledge se encaixa.
- **Mover** — o componente de movimento novo da Epic (sucessor experimental do Character Movement Component), com modos de movimento próprios; o GASP traz pawn em Mover e em CMC clássico.
- **Rewind Debugger** — ferramenta pra gravar, inspecionar e depurar o que o motion matching escolheu e por quê. Sem isso, ajustar banco de poses é chute.

Novidades da versão 5.8 que importam aqui:

- **Physics Control Component + Physics Control Asset** — controla o physics asset do personagem com motores lineares e angulares nas juntas e perfis salvos de comportamento. É o que transforma ragdoll mole em ragdoll "com vida" (seção 3).
- **Ragdoll Pawn** (`SandboxCharacter_Mover_Ragdoll`) — personagem de exemplo que entra em ragdoll motorizado, com estados de proteção na queda, machucado, se debatendo e rolando, e depois levanta com animação de get-up escolhida por motion matching a partir da pose em que caiu.
- **Motion matching multi-personagem** — busca de poses em vários esqueletos ao mesmo tempo, com Pose Search Interaction Assets: empurrões, tackles e takedowns sincronizados entre dois personagens, cobrindo todos os ângulos de aproximação.
- **Look-At aditivo em Control Rig** — solver experimental que faz partes do corpo olharem pra um ponto de interesse por cima da animação existente, sem sobrescrevê-la.
- **Smart Objects** — interações com objetos do mundo (sentar num banco) dirigidas por motion matching e State Tree.

Resumo honesto: o GASP resolve a parte mais chata e cara de um jogo 3D em terceira pessoa — locomoção convincente — e entrega o código aberto pra aprender. O que ele não entrega pronto é o jogo: traversal fino (ledge, escalada), combate, IA e level design continuam sendo trabalho de quem usa. É exatamente esse buraco que templates de terceiros ocupam (seção 4).

## 2. Ledge system — pendurar e subir em bordas

Sistema de ledge é o conjunto que deixa o personagem agarrar a borda de uma parede/plataforma, ficar pendurado, andar de lado pendurado (shimmy), soltar, pular pra outra borda e subir (mantle/climb-up). Não existe um "ledge system" oficial único na Unreal: cada jogo/template monta o seu com as mesmas peças. As camadas são sempre estas:

### 2.1 Detecção: trace encontra a borda

Nada de marcador manual em cada parede (isso não escala). O padrão é **trace** — raio ou forma varrida contra a colisão do cenário:

1. **Trace pra frente** a partir do peito/cabeça: achou parede? Qual a distância e a normal (pra onde a parede "olha")?
2. **Trace pra baixo** a partir de um ponto acima e à frente da parede: acha o topo — a borda em si, com altura e profundidade. Sphere/capsule trace em vez de linha fina, pra não perder borda estreita nem depender de pixel perfeito.
3. **Validação**: altura da borda dentro da faixa alcançável (nem baixa demais — aí é vault/mantle — nem alta demais), espaço livre acima do topo pra subir, parede não muito inclinada, canal de colisão/tag marcando o que é escalável.

Com a altura medida, o sistema decide a ação: obstáculo baixo vira vault (pular por cima apoiando a mão), médio vira mantle (subir direto), alto vira ledge grab (pendurar). Os limiares são números ajustáveis por jogo (ordem de grandeza comum: vault abaixo da cintura, mantle até o peito, ledge acima da cabeça).

Sistemas mais dinâmicos fazem **dois traces** (um pra cada mão) e expõem pontos de mão esquerda/direita/meio sobre a borda detectada, funcionando em qualquer malha em tempo de execução, sem spline nem marcador — a borda é lida da colisão no momento da tentativa. Outros marcam pontos com atributos (borda, parede, saliência, canto, topo) e escolhem a animação pelo atributo do ponto. As duas escolas convivem: detecção dinâmica pra geometria qualquer, pontos marcados pra trechos desenhados à mão.

### 2.2 Estado: pendurado é um modo de movimento

Ao agarrar, o personagem sai da locomoção normal e entra num **estado próprio** (custom movement mode / flying sem gravidade): a cápsula de colisão para de cair, o corpo é posicionado em relação à borda (mãos na borda, corpo afastado da parede pela distância certa) e o input muda de significado — esquerda/direita vira shimmy ao longo da borda, pra cima vira subir, pra baixo vira soltar/descer, pulo vira saltar pra outra borda ou pra trás.

A máquina de estados típica: `Livre → Agarrando (transição) → Pendurado → Shimmy / Subindo / Soltando / Pulando → Livre`. Cada transição tem animação própria (montage) e regra de cancelamento. Corner: ao chegar no canto da borda, o sistema detecta a virada (trace lateral) e gira o personagem pra parede vizinha — é onde a maioria dos sistemas caseiros quebra.

### 2.3 Alinhamento: Motion Warping cola a animação na borda

Animação de subir foi gravada pra uma borda ideal, numa altura ideal. A borda real está 12 cm mais alta e 20 cm mais longe. Quem resolve é o **Motion Warping**: a montage declara uma janela de warp (Anim Notify State) com um alvo nomeado; o código passa o alvo real (posição da borda detectada) e a engine deforma a trajetória da raiz da animação pra mão pousar exatamente ali. Sem motion warping, ou o personagem teleporta no fim da animação, ou a mão flutua/atravessa a parede.

### 2.4 Mãos e pés: IK planta os membros

Mesmo com a raiz alinhada, mão e pé precisam tocar a geometria real: **IK** (cinemática inversa) de dois ossos ou corpo inteiro, via Control Rig ou nós no Animation Blueprint. Trace de cada mão/pé até a superfície, alvo de IK no ponto de contato, blend do IK conforme o membro está apoiado ou se movendo. Detalhe que separa sistema bom de ruim: mão que não alcança a borda **solta e segue a animação**, em vez de ser arrastada esticada pela parede. Pé apoiado na parede (braced) × pendurado livre (free hang) muda a pose inteira e também se decide por trace — tem superfície pra apoiar o pé ou não?

### 2.5 Onde o motion matching entra

Num sistema sobre GASP, as transições de traversal podem sair do banco de poses: aproximar da parede correndo, saltar, agarrar e subir viram poses buscadas por trajetória, com pose warping ajustando o pouso. Na prática, muita implementação mistura: locomoção e aterrissagem por motion matching, ações de borda (shimmy, climb-up) em montages com motion warping + IK, porque pendurado é um estado discreto e controlado, não locomoção contínua.

## 3. Ragdoll — o corpo físico assume

Ragdoll é trocar a animação por simulação física do esqueleto: cada osso importante vira um corpo rígido (cápsula/caixa) ligado por juntas com limites de rotação, e a gravidade/impacto decidem a pose. Na Unreal, isso mora no **Physics Asset** do Skeletal Mesh: corpos nos ossos (pelve, coluna, cabeça, braços, pernas), massa, amortecimento, limites de junta e quais corpos colidem entre si.

### 3.1 Entrar: blend animação → física

O jeito clássico: ligar a simulação dos corpos abaixo de um osso (`SetAllBodiesBelowSimulatePhysics`) e subir o **physics blend weight** de 0 (100% animação) a 1 (100% física), desligando a cápsula de movimento do personagem pra ela não brigar com o corpo. Blend parcial é o truque versátil: só o braço atingido simula, ou o tronco inteiro amolece no impacto e volta — reação a hit sem cair.

O problema do ragdoll clássico é ele ser **passivo**: corpo mole de boneco de pano, engraçado por 2 segundos e morto depois. A evolução é o ragdoll **motorizado** (powered/active ragdoll): motores nas juntas puxam os corpos físicos em direção a uma pose alvo (a animação), com força ajustável. Corpo que tropeça mas tenta se proteger, se debate caindo, rola e se ajeita — é o que o Physics Control Component do GASP 5.8 faz, com perfis (Physics Control Asset) pra cada estado: proteção na queda, machucado, rolando. Antes dele, o Physical Animation Component fazia papel parecido com motores PD (proporcional-derivativo) em direção à pose animada.

### 3.2 Sair: get-up é a parte difícil

Levantar sem parecer teleporte exige três coisas:

1. **Esperar o corpo acalmar** — velocidade da pelve abaixo de um limiar por um tempo, ou tempo máximo de ragdoll.
2. **Realinhar a cápsula** — a cápsula de gameplay precisa ir parar onde o corpo caiu, na orientação certa (de barriga pra cima × pra baixo decide a animação de levantar).
3. **Blend de volta** — tocar a animação de get-up a partir da pose física: ou snapshot da pose final misturando pra animação, ou, no GASP 5.8, get-up escolhido por **motion matching** a partir da pose real do ragdoll, que é o jeito mais limpo de não dar tranco.

Armadilhas clássicas: corpos grandes demais colidem entre si e com o chão cedo demais (membro flutuando), massa total fora da faixa humana muda toda a reação, auto-colisão desligada faz braço atravessar o tronco, e cápsula esquecida ligada empurra o próprio corpo.

## 4. Templates prontos (o modelo locodev.dev)

A bio do reel resume o mercado: "templates de Unreal Engine 5 pra dropar no seu jogo". É a economia de asset da Unreal (Fab/marketplace): em vez de cada dev reinventar ledge, parkour, combate ou inventário, compra-se um **sistema empacotado** — geralmente um Actor Component ou Blueprint que se anexa ao personagem, com animações, montages, IK e parâmetros expostos.

Como esse modelo se encaixa no que foi descrito:

- **A base é o GASP** (grátis, da Epic): locomoção motion matching, traversal básico, ragdoll motorizado na 5.8. Template nenhum precisa reinventar andar/correr.
- **O template vende o buraco**: ledge completo (detecção por trace, estados, shimmy, canto, climb-up, IK de mão), parkour, escalada livre — a parte que o GASP não entrega pronta e que leva semanas pra ficar boa.
- **O trabalho de integração é o custo escondido**: retarget das animações pro esqueleto do seu personagem, IK rig, ossos auxiliares que o GASP espera, bancos de pose reapontados, physics asset ajustado à sua malha. Template bom minimiza isso; template ruim vira semanas de cola.
- **Licença e versão mandam**: conferir se pode usar comercialmente, se é Blueprint ou C++ (C++ exige compilar e prende mais à versão da engine), e se acompanha a versão atual (template de 5.3 pode quebrar na 5.8, principalmente com Mover e motion matching mudando).

Pra quem faz jogo web como o Ginzu, o valor não é comprar o template: é saber que **sistema de traversal é produto separado da locomoção**, e que a arquitetura (detecção → estado → alinhamento → IK) é a mesma em qualquer engine.

## 5. O que reaproveita nos jogos web do Ginzu

Unreal não é a stack dele (navegador primeiro, Three.js/Babylon, PS1/low-poly). O que transfere é o desenho dos sistemas, em escala web:

- **State machine de traversal** — vale pra qualquer personagem 3D web (Quartinho, mini-me, Room, um futuro platformer): estados discretos com entrada/saída claras (livre, pendurado, subindo, caindo, ragdoll, levantando), input reinterpretado por estado, cancelamento definido. É a mesma disciplina dos timers do Reino Minado: estado explícito evita bug esquisito.
- **Trace de borda** — em Three.js é raycast: um raio pra frente acha a parede, um pra baixo acha o topo, altura decide vault/mantle/ledge. Dá pra fazer ledge grab convincente num platformer low-poly com meia dúzia de raycasts por tentativa, sem física pesada.
- **Motion warping caseiro** — interpolar a raiz do personagem até o ponto de agarre durante a animação de subir (lerp com curva), em vez de teleportar no fim. Mesmo princípio, 20 linhas.
- **IK simples de mão/pé** — two-bone IK é matemática fechada e roda em qualquer engine; plantar mão na borda e pé no chão vende mais "peso" que polígono extra. Combina com o visual PS1: animação simples + contato certo.
- **Ragdoll web** — física de corpos rígidos no navegador existe (Jolt-WASM, Rapier — ver `ferramentas/repos-3d-do-reel.md`), mas ragdoll de esqueleto inteiro é caro e instável em celular. Versão enxuta que transfere: blend de pose (animação → pose caída) com física só na raiz (o corpo inteiro vira um corpo rígido tombando) e get-up por blend de volta. 90% do efeito cômico/dramático, 10% do custo.
- **Motion matching em miniatura** — banco de poses de verdade é AAA; mas a ideia "escolher animação pela trajetória desejada, não por grafo de estados" transfere como: selecionar clip por velocidade/direção alvo com blend curto, e deixar pose procedural (inclinar na curva, abaixar ao parar) preencher o resto.

O que **não** transfere: GASP em si (projeto Unreal, animações e bancos de pose presos à engine e à licença da Epic), Physics Control/Mover/Chooser (sistemas internos da UE5), templates de marketplace (Blueprint/C++ de Unreal) e o orçamento de captura de movimento por trás de tudo. Se um dia o Ginzu for pra Unreal de verdade, o caminho é: GASP como base gratuita, ledge próprio ou template avaliado pela integração, ragdoll do próprio GASP 5.8 antes de comprar qualquer coisa.

## 6. Armadilhas e limites

- **Ledge sem validação de espaço** — sobe pra dentro da parede/teto. Sempre trace de espaço livre no destino.
- **Mão flutuando** — sem motion warping + IK, o agarre nunca pousa na borda; é o defeito mais visível em vídeo.
- **Canto esquecido** — shimmy funciona na parede reta e quebra na quina; testar canto interno e externo cedo.
- **Ragdoll passivo demais ou rígido demais** — motor fraco vira pano, motor forte vira robô; perfil por estado (caindo, machucado, rolando) em vez de um número só.
- **Get-up com tranco** — cápsula desalinhada da pose final; realinhar antes do blend, escolher animação pela orientação do corpo.
- **Template que prende** — C++ sem fonte, versão atrasada, licença restrita e integração que arrasta o projeto inteiro de exemplo junto. Avaliar pelo custo de integrar, não pelo vídeo bonito.
- **Escopo** — ledge + parkour + escalada livre + combate é um jogo AAA de traversal. Pra jogo web pequeno: um verbo bem feito (agarrar e subir) vale mais que cinco pela metade.

## Fontes

- Epic, anúncio do GASP atualizado pra UE 5.8 (Physics Control, ragdoll pawn, motion matching multi-personagem, Chooser): <https://www.unrealengine.com/tech-blog/download-the-latest-game-animation-sample-project-now-updated-for-ue-5-8>
- Epic, lançamento original do GASP (500+ animações, motion matching, Choosers, Pose Warping, Rewind Debugger): <https://www.unrealengine.com/blog/game-animation-sample>
- Como sistemas de escalada em UE5 são montados (traces, atributos de ponto, motion warping, IK): <https://3dxdev.com/ue5-climbing-system-lifelike-climbing-animations/>
- Exemplo de sistema de ledge dinâmico por capsule trace, sem marcadores: <https://forums.unrealengine.com/t/levanlavri704-dynamic-climbing-system/2742157>
- Parkour em UE5: vault × mantle × ledge por altura, traces, motion warping, IK: <https://yelzkizi.org/unreal-engine-5-parkour-system-10-powerful-tips/>
- Ragdoll na prática: physics asset, blend, get-up face up/face down, armadilhas de massa e auto-colisão: <https://goatragdollplugin.com/docs/characters.html>

Verificado em 30/12/2026. O reel em si não foi transcrito; a técnica foi conferida nas fontes acima.
