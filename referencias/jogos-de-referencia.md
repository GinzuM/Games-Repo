# Jogos de referência do Ginzu — como foram feitos

Links enviados pelo Ginzu em 20/12/2026 para aprender as mecânicas e técnicas. Análise feita a partir de fontes públicas (case studies, imprensa e repositórios citados); onde a arquitetura não foi divulgada, está marcado como inferência.

## 1. Project P.I.T.T. (Fr0ke/Froke)

- **O que é:** sandbox incremental em primeira pessoa. Você é um estagiário que fabrica patinhos de borracha e alimenta um buraco corporativo (a Maw), construindo máquinas de física cada vez mais absurdas: ventiladores, ímãs, painéis, molas, lançadores. Combo de entregas paga mais; o lucro compra ferramentas; a Maw cresce.
- **Engine:** Godot. Todo objeto é um RigidBody3D com massa e colisão de verdade — a graça é a física emergente, não animação roteirizada.
- **Visual:** low-poly estilo PSX, brutalismo de escritório, sátira corporativa. Gráfico simples com direção de arte forte.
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
- **No nosso repertório:** mrdoob/three.js, gkjohnson/three-mesh-bvh, KTX-Software/Basis Universal, Blender, socketio/socket.io ou websockets/ws, Howler/Tone p/ áudio espacial.

## 3. Hop.Earth (DVLPLONDON) — hop.earth

- **O que é:** dirigir em qualquer estrada real do planeta no navegador: você cai de paraquedas num lugar, chama um carro e dirige pelas ruas de verdade, com multiplayer e corridas.
- **Stack:** Three.js/WebGL no cliente; estradas geradas em tempo real a partir dos vetores do OpenStreetMap; relevo de dados de elevação por satélite (Copernicus DEM, IGN francês, CNIG espanhol); servidores de tiles próprios para estradas e elevação; servidor multiplayer Socket.IO e camada de autenticação separada.
- **Truques que fazem parecer mágica:**
  - Nada de mapa baixado: o mundo é gerado proceduralmente no aparelho do jogador, tile a tile, conforme ele se move — e descartado atrás dele.
  - Dado aberto como conteúdo: OSM fornece rua, tipo de via, mão única, túnel, ponte e cruzamento; o código transforma vetor + altura em malha 3D dirigível.
  - Arquitetura separada em serviços: auth/portal, servidor de jogo, serviço de tiles de estrada, serviço de elevação.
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

## 5. Clássicos MUGEN e jogos de luta personalizados

- **MUGEN (Elecbyte, 1999):** a engine clássica de jogo de luta 2D totalmente personalizável: personagens, cenários, screenpacks e sons são arquivos que qualquer um cria e mistura. É o motivo de existirem lutas impossíveis tipo Goku contra Ryu contra um boneco de palito. A engine original é fechada e antiga, mas o formato de personagem (.def/.cns/.sff/.air) virou padrão de fato da comunidade.
- **Ikemen GO (já no catálogo):** o sucessor aberto, em Go, compatível com recursos MUGEN, com online, rollback e recursos modernos. É o caminho atual pra montar um jogo de luta com qualquer personagem.
- **Família e ferramentas:** Ikemen Plus Ultra (ramo clássico S-SIZE), Castagne (engine de luta em Godot), Sakuga Engine (Godot 4 + C#, rollback), NightSkyEngine (framework de luta em Unreal), OpenBOR e Paintown (beat 'em up personalizável no mesmo espírito: personagem e fase como pacote de arquivos).
- **Lição reaproveitável:** conteúdo como dado, não como código. Personagem é uma pasta com sprites, animações e script de golpes; a engine só interpreta. É o mesmo princípio de modding que faz um jogo viver por décadas, e serve pra qualquer gênero: item, fase, inimigo e carta como arquivo editável pela comunidade.

## 6. Jogos de navegador de referência (Weboteca)

Fonte indicada pelo Ginzu em 20/12/2026: o perfil Weboteca Descobertas Digitais no TikTok (@weboteca) posta séries "Sites pra você se divertir" e "Sites que você precisa conhecer". Os jogos abaixo foram separados por ele nas imagens e ficam junto dos outros jogos de referência deste arquivo; vale minerar o perfil de tempos em tempos atrás de referências novas.

- **gulper.io** — serpente multiplayer estilo slither: arena compartilhada, crescer comendo e cercar os outros. Lição: jogo .io clássico, entrar e jogar em segundos, sem conta.
- **gartic.io** — desenhar e adivinhar com amigos, salas e chat. Lição: desenho livre como entrada social, o mesmo princípio do Witch Hat, só que multiplayer e com votação.
- **krunker.io** — FPS multiplayer no navegador, de Sidney de Vries (2018), comprado pela FRVR em 2022. Começou em Three.js/WebGL e migrou pra renderizador WebGL próprio quando precisou do último desempenho; visual bloco e cor chapada é decisão de performance pra rodar em PC fraco, e o editor de mapas da comunidade segurou o jogo por anos.
- **colheitaretro.com.br** — jogo de fazenda brasileiro inspirado no Orkut (Colheita Feliz): plantar, cuidar, colher, níveis e moedas. Lição: nostalgia como mecânica, loop de fazenda com timers e economia simples.
- **geo-fs.com** — simulador de voo no navegador sobre o planeta inteiro, de Xavier Tassin. Usa CesiumJS com imagem de satélite global, mais de 500 milhões de prédios gerados do OpenStreetMap, cerca de 40 mil pistas, clima real e física de voo com sustentação, arrasto e estol. É o primo avião do Hop.Earth: dado aberto do planeta virando mundo jogável.
- **eaglercraft.com** — Minecraft de verdade no navegador: o código Java é compilado pra JavaScript/WebAssembly com TeaVM, com camada própria de OpenGL pra WebGL e proxy que traduz WebSocket pra TCP dos servidores. Lição técnica enorme sobre portar jogo pesado pra web; atenção: é port não oficial, sem afiliação com Mojang/Microsoft.
- **v2.fiveplay.lol** — promessa de GTA V no navegador ("local web port"). Tratar com desconfiança: não é produto oficial da Rockstar, e site assim pode ser streaming disfarçado, isca ou pirataria. Registrar como referência do desejo, não como técnica confiável.

## 7. Ferramentas e sites úteis (Weboteca)

- **it-tools.tech** — caixa de ferramentas do desenvolvedor rodando no navegador: gerar token, hash, bcrypt, UUID, criptografar texto e dezenas de utilidades. É open source (CorentinTh/it-tools) e dá pra hospedar a própria cópia.
- **reactbits.dev** — mais de 210 componentes React animados prontos: fundos, efeitos de texto e animações de UI pra copiar e colar. Combina direto com a categoria Frontend/UX do repertório.
- **ilovepdf.com/pt** — ferramentas de PDF online: converter, editar, assinar, comprimir, proteger. Lição de produto: uma página, uma ferramenta, zero fricção; cuidado ao enviar documento sensível pra serviço de terceiros.
- **pt.ifixit.com** — manual de reparos gratuito, passo a passo pra consertar praticamente qualquer aparelho. Conteúdo de comunidade com estrutura de wiki bem feita.
- **ambient-mixer.com** — misturar sons ambientes (floresta, fogueira, chuva) pra ouvir trabalhando ou relaxando. Lição: áudio em camadas com volume por canal, o mesmo truque do Messenger.
- **famelack.com** — TV e rádio ao vivo do mundo inteiro num mapa. Agregador de streams públicos; a legalidade de cada canal varia, usar com bom senso.

### Lição comum
Quase tudo aqui vence por fricção zero: abrir o link e já estar jogando ou resolvendo. Sem instalar, sem conta, sem tutorial longo. É o padrão que os nossos jogos e sites devem mirar.

## 8. Referências dedicadas (arquivo próprio)

Jogos que o Ginzu pediu como referência técnica e de design, cada um com análise completa no seu arquivo:

- **Forager** — [`forager.md`](forager.md): idle que não fica idle, comprar terra como conteúdo, automação como recompensa, juice em tudo. Jogo favorito do Ginzu.
- **Megabonk** — [`megabonk.md`](megabonk.md): Vampire Survivors em 3D, movimento como mecânica principal, upgrade aleatório com raridade, 240 quests como sistema de desbloqueio.
- **Cookie Clicker** — [`cookie-clicker.md`](cookie-clicker.md): o pai do idle/incremental, curva de preço +15%, prestige que converte progresso, golden cookies, números com nome.
- **Hydroneer** — [`hydroneer.md`](hydroneer.md): mineração física sem inventário, trabalho braçal que vira fábrica movida a água, pressão e qualidade como puzzle de infraestrutura.
- **Vampire Survivors** — [`vampire-survivors.md`](vampire-survivors.md): o pai do bullet heaven, um verbo só (mover), escolha de 3 pausando o jogo, evolução arma+passiva, relógio de 30 min e meta em camadas.
- **Slay the Spire** — [`slay-the-spire.md`](slay-the-spire.md): o pai do roguelike deckbuilder, intenção do inimigo visível com número exato, mapa de nós como aposta, relíquias, remover carta como compra mais forte, ascensões e balanceamento por dados.
- **Inscryption** — [`inscryption.md`](inscryption.md): deckbuilder de horror, sacrifício como custo, sigilos como ícone combinável, anfitrião com personalidade, três atos que reescrevem a regra, found footage e ARG.
