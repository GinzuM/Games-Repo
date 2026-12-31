# Loading escondido — a espera vestida de jogo

> Origem: reel enviado pelo Ginzu em 31/12/2026, da conta **canalspawayz** (voidnatta, game dev), com a legenda **“Os jogos escondem telas de loading de você...”**. Este arquivo **não inventa o conteúdo do vídeo**, porque só a legenda foi confirmada. Ele aprofunda o tema que o reel dispara e que [`otimizacao.md`](otimizacao.md) já resume na seção “Loading escondido — transição que trabalha (airlock)”: aqui fica a taxonomia completa dos truques, o custo de cada um e a receita pra web. Sem duplicar: o resumo e os casos do vídeo do Artur Mendes (GTA V, Mass Effect, Homem-Aranha, Morrowind) continuam lá.

## A ideia em uma frase

Loading não some — ele **muda de lugar**. Ou o trabalho acontece antes (pré-carga), ou durante algo que o jogador já estaria fazendo (airlock, cutscene, animação), ou em pedaços tão pequenos que nenhum frame percebe (assíncrono fatiado). Tela de loading é só a confissão de que nenhuma das três deu conta.

Toda espera tem três custos separados, e cada truque ataca um: **tempo real** (baixar, parsear, compilar, montar), **tempo percebido** (o jogador olhando pra nada) e **engasgo** (o trabalho caindo dentro de um frame jogável). Pré-carregar ataca o tempo real no momento do uso; airlock e skeleton atacam o percebido; fatiar e compilar em segundo plano atacam o engasgo. Confundir os três é como nasce o elevador de 40 segundos: resolveu o percebido uma vez, virou piada pra sempre.

## Família 1 — Airlock: espaço que compra tempo

O clássico: um trecho compartilhado entre duas áreas onde a anterior descarrega e a próxima carrega, com o jogador ocupado. Corredor com curva (não dá pra ver a próxima sala, então ela não precisa existir ainda), porta pesada que abre devagar, elevador, metrô, fresta que o personagem atravessa de lado, escada longa, ponte. O design limita três coisas ao mesmo tempo: **o que** precisa estar pronto, **quando**, e **pra onde** o jogador pode ir enquanto espera — é por isso que airlock bom é arquitetura, não tela.

- **Duração é do load, não da animação.** A transição termina quando o carregamento termina, com um mínimo curto (200–400 ms) só pra não piscar. Animação fixa longa em hardware rápido vira o elevador do Mass Effect: todo mundo percebeu, virou reclamação, e no PS5 a viagem de metrô do Homem-Aranha quase precisou ser desacelerada de propósito pra continuar fazendo sentido.
- **O jogador continua no controle** (ou acha que continua): andar pelo corredor, olhar em volta, conversar no elevador. Airlock que tira o controle sem dar nada em troca é cutscene disfarçada — e o jogador nota.
- **Saída sempre pronta.** Se o load atrasar além do airlock, o truque precisa de plano B honesto: porta que demora mais um pouco, NPC que continua falando, ou a tela de loading assumida. Pior que loading é personagem preso andando contra uma parede invisível.
- **Não reusar o mesmo airlock até enjoar.** Elevador igual em toda troca de área ensina o jogador a reconhecer o truque; variar o disfarce (porta, corredor, veículo, conversa) mantém a ilusão.

## Família 2 — Cutscene e animação que mascara streaming

Enquanto a câmera está fora do controle do jogador, o jogo pode trocar o mundo em volta: cutscene em tempo real com a próxima área carregando atrás da câmera, animação de abrir baú/porta, contagem de largada, tela de resultado, animação de vitória, o personagem caindo/voando entre áreas. A troca de personagem do GTA V (câmera sobe, atravessa o mapa, desce no outro) é isso em escala grande: segundos de voo que são streaming trocando um pedaço da cidade por outro.

Regras: cutscene pulável precisa do load já feito ou de um fallback (pular e cair em tela de loading é o truque confessando); animação curta demais não compra tempo nenhum — some com o fade; e animação que o jogador vê 200 vezes (abrir porta) tem que ser rápida quando o load já acabou, senão vira imposto.

## Família 3 — Pré-carga por proximidade e predição

Em vez de esconder a espera, eliminar a espera: carregar **antes** de precisar, apostando no que o jogador vai fazer.

- **Por proximidade**: chunk/área vizinha carrega quando o jogador entra num raio, não quando cruza a fronteira. A conta é uma só: distância de pré-carga ≥ velocidade do jogador × tempo de carga. Se o jogador atravessa mais rápido do que o disco/rede entrega, ou limita a velocidade, ou pré-carrega mais longe, ou aceita pop-in (ver chunk/streaming em [`otimizacao.md`](otimizacao.md)).
- **Por direção**: quem anda pra norte provavelmente continua pra norte — pré-carrega mais fundo na direção do movimento e da câmera, menos atrás. É o princípio do corredor do Crash levado a mundo aberto: predição boa é o que permite streaming sem airlock.
- **Por intenção**: hover num botão, abrir o menu de fases, entrar no lobby, mirar numa porta — tudo é sinal de “vou precisar disso”. Em web: `prefetch` do próximo minigame no lobby, import dinâmico no hover/aproximação, atlas da próxima fase durante a tela de resultado.
- **Por probabilidade com orçamento**: pré-carregar tudo é só loading adiantado e memória estourada. Ordene candidatos por chance de uso, baixe em prioridade baixa (`prefetch`, `requestIdleCallback`), cancele o que ficou improvável e nunca deixe pré-carga competir com o que a tela atual precisa. `preload` é “preciso agora”, `prefetch` é “provavelmente logo” — trocar os dois faz o especulativo roubar banda do essencial.

## Família 4 — Assíncrono fatiado: nunca travar o frame

Loading escondido que congela a animação entrega o truque na hora. O trabalho pesado tem que caber nos frames sem estourar o orçamento (16,7 ms a 60 fps):

- **Fatiar com yield**: parse, geração procedural e montagem de cena em pedaços, cedendo a thread entre eles (`await` num `requestAnimationFrame`/`scheduler.yield` quando houver, ou orçamento de ~4–8 ms por frame de trabalho de fundo). Barra e animação rodando de verdade, não decorativas.
- **Worker pra conta pura**: geração de mapa, pathfinding de fundo, descompressão e parse grande fora da thread principal; resultado volta pronto pra montar. Custo: serializar dado entre threads também custa — worker pra trabalho grande, não pra miudeza.
- **Decodificar em paralelo**: imagem com `decode()`, áudio e fonte fora do caminho crítico, `Promise.all` no que o primeiro frame precisa e o resto depois. Baixar rápido e decodificar travando é o mesmo engasgo com outro nome.
- **Compilação de shader sem travar**: o engasgo clássico de PC moderno — o primeiro uso de um material/efeito compila o pipeline na hora e o frame congela por dezenas a centenas de ms. As saídas são pré-compilar no loading (tela de “compilando shaders” assumida é melhor que engasgo em combate), compilar em segundo plano com um shader genérico segurando o lugar (ubershader da Godot 4.4+), ou aquecer desenhando cada material uma vez fora de vista durante a transição. Em WebGL vale a versão enxuta: primeiro desenho de cada material/efeito novo acontece na transição/lobby, nunca no meio da luta.

## Família 5 — Loading diegético e placeholder honesto

Quando a espera não dá pra esconder, dá pra **vestir**:

- **Diegético**: a espera faz parte do mundo — metrô que o personagem pega, elevador com conversa, mapa que abre como objeto, terminal que “conecta”. Funciona porque o jogador lê como ficção, não como sistema.
- **Skeleton/placeholder**: mostrar a forma do conteúdo que vem (grade de cards, silhueta do post, mapa borrado que aguça). A evidência sobre tempo percebido é dividida — um estudo controlado da Viget (136 pessoas) achou skeleton **pior** que spinner e tela em branco em espera percebida, enquanto outros acham o contrário; o ganho confiável do skeleton é outro: **reservar o layout** pra nada pular quando o conteúdo chega. Skeleton que não bate com a geometria final, ou que pisca por 100 ms, atrapalha mais que spinner honesto. Regra prática: espera curta (<300 ms) não mostra nada; média mostra forma reservada; longa mostra progresso de verdade.
- **Progresso que não mente**: barra que anda em solavancos falsos e trava em 99% ensina o jogador a desconfiar de todas. Se não dá pra medir, mostre etapas nomeadas (“gerando mapa”, “baixando sons”) ou animação indeterminada honesta.

## O ancestral: corredor do Crash no PS1

O truque nasce de limite físico. O PS1 tinha 2 MB de RAM e uma fase de Crash tinha de 8–16 MB já comprimida (ver [`../referencias/crash-bandicoot.md`](../referencias/crash-bandicoot.md)): a Naughty Dog escreveu um sistema de memória virtual próprio que paginava a fase do CD em pedaços conforme o jogador avançava pelo corredor, descartando o que ficou pra trás. O corredor linear com câmera em trilho é o que torna a predição quase perfeita — o jogo sabe exatamente o que vem depois, então o streaming nunca atrasa e não existe tela de loading dentro da fase. Curva, penhasco e árvore escondendo a distância são occlusion culling desenhado à mão e, ao mesmo tempo, a cortina atrás da qual o próximo pedaço entra.

A lição que fica não é “faça corredor”: é que **geometria é orçamento de loading**. Quem desenha o mapa decide o que precisa estar pronto quando — porta, curva, portal e hub são ferramentas de streaming tanto quanto de level design. Jogo web pequeno tem o mesmo problema em outra escala: rede no lugar do CD, aba do celular no lugar dos 2 MB.

## Custos e armadilhas

- **Jogador percebe o elevador.** Airlock repetido, longo ou sem nada pra fazer vira piada e depois reclamação. Se o disfarce chama mais atenção que a espera chamaria, assuma a tela de loading curta.
- **Pré-carregar demais estoura memória** (e dado móvel): cada aposta errada é download e RAM gastos à toa; em celular, memória parada é aba descartada. Orçamento de pré-carga com teto e descarte do improvável.
- **Pop-in é loading escondido falhando em público**: objeto/textura surgindo na cara do jogador entrega que o streaming atrasou. Mitiga com LOD/placeholder que aguça, névoa/curva escondendo a fronteira e distância de pré-carga honesta pra velocidade real do jogador.
- **Trabalho de fundo roubando o frame**: pré-carga e compilação competindo com o gameplay trocam espera por engasgo, que é pior — espera o jogador entende, engasgo ele sente como jogo quebrado.
- **Esconder o que devia ser rápido**: se carrega em 200 ms, fade de 2 segundos é só atraso com maquiagem. Meça o load real no aparelho alvo antes de desenhar o disfarce.
- **Estado no meio do caminho**: salvar/fechar durante transição, jogador voltando pelo airlock, pular cutscene com load pela metade — transição é estado do jogo e precisa de regra pra cada saída.

## Aplicação nos projetos do Ginzu

- **Reino Minado** (gerar mapa): geração procedural é o loading dele — fatiar a geração em pedaços com a tela de fundação/transição de vitória trabalhando (nome da fase, selos, dica de verdade), nunca congelar o toque. Próxima fase pré-gerada durante a partida atual quando o destino já é conhecido (campanha linear = predição perfeita, igual corredor do Crash). Infinito: margem de tiles pré-desenhados além da viewport pro pan rápido, sem gerar o mundo inteiro.
- **BuddyPoke** (entrar na sala/minigame): lobby é o airlock natural — contagem e animação de entrada enquanto baixa e monta a arena, bundle por minigame com `prefetch` dos prováveis, avatar placeholder com a forma certa até o modelo chegar (skeleton que reserva layout, não enfeite). Nunca tela branca esperando Supabase/asset; se a rede atrasar, a sala continua viva com o que já tem.
- **Quartinho do Ginzu**: quarto único não precisa de airlock — o risco é o boot. Modelo e textura do boneco pré-carregados atrás da primeira tela simples, itens comprados na TV baixando/montando durante o anúncio (a compra é a predição perfeita: ele clicou, vai usar), e nada de travar a rotina do boneco pra montar móvel novo.
- **Instech** (feed): skeleton de post com a geometria exata do card enquanto notícia chega, próxima página de posts com `prefetch` quando faltam poucos cards, imagem decodificada fora do caminho da rolagem e stories pré-carregados no idle — feed que engasga na rolagem quebra a ilusão de Instagram mais que qualquer espera inicial.

## Checklist rápido

1. O que exatamente demora — rede, parse, compilação, geração ou montagem? Mediu no aparelho alvo?
2. Dá pra carregar antes (proximidade, direção, intenção) em vez de esconder depois?
3. Se precisa esperar, o jogador está fazendo algo que faria de qualquer jeito?
4. A transição termina quando o load termina — nem antes (pop-in), nem depois (elevador)?
5. O trabalho de fundo cabe no frame sem engasgar o que está na tela?
6. E se atrasar, pular ou voltar — qual é a saída honesta?

## Fontes

- Reel do @canalspawayz (voidnatta), “Os jogos escondem telas de loading de você...”, enviado pelo Ginzu em 31/12/2026 — só a legenda foi confirmada; o aprofundamento é nosso, sem reproduzir o vídeo.
- Resumo e casos base (GTA V, Mass Effect, Homem-Aranha, Morrowind, airlock) em [`otimizacao.md`](otimizacao.md), do vídeo “A Arte de OTIMIZAR Jogos” (Artur Mendes) — não duplicados aqui.
- Crash no PS1, streaming por corredor e orçamento de 2 MB: [`../referencias/crash-bandicoot.md`](../referencias/crash-bandicoot.md); panorama do motor de streaming: https://theend.wiki/blog/crash-bandicoot-ps1-streaming-engine
- Compilação de pipeline/shader sem engasgo (ubershader, pré-compilação, aquecer material no loading): Godot Docs, “Reducing stutter from shader (pipeline) compilations”: https://docs.godotengine.org/ru/4.x/_sources/tutorials/performance/pipeline_compilations.rst.txt
- Skeleton screen, evidência dividida e layout reservado: Viget, “A Bone to Pick with Skeleton Screens” (estudo com 136 participantes): https://www.viget.com/articles/a-bone-to-pick-with-skeleton-screens
- Pré-carga em jogo web (code splitting, import dinâmico, `requestIdleCallback`, decodificar em paralelo, preload × prefetch): https://www.hkqsgames.com/articles/instant-play-sub-3-second-loads.html e https://www.code-splitting.com/route-based-code-splitting-dynamic-import-strategies/prefetch-and-preload-strategies-for-critical-routes/
