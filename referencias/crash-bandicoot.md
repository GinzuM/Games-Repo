# Crash Bandicoot — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-29 ("TODOS OS JOGOS DO CRASH principalmente os antigos, mas até os de corrida quero que aprenda"). Análise a partir de fontes públicas (postmortem do Andy Gavin, entrevistas, wiki e análises de sistemas); nada aqui é cópia de arte, texto ou assets dos jogos. Onde um dado técnico não é público (frame data exato, orçamento interno de cada fase dos jogos pós-Naughty Dog, código-fonte), este arquivo diz isso em vez de inventar número.

## A série em uma frase

Crash Bandicoot (Naughty Dog, 1996) é o platformer 3D que resolveu o problema do PlayStation 1 não deixando o jogador olhar pra onde quer: fase linear em corredor, câmera em trilho atrás/lado/frente, caixa de madeira como linguagem inteira de mecânica, e um marsupial laranja de tênis que gira, pula e morre de jeitos engraçados — fórmula tão forte que sobreviveu a troca de estúdio, redesign, remake, kart, party game, mobile e até jogo de time online.

## Pilar de design

- **Corredor, não mundo aberto**: a fase é um caminho com largura, não uma praça. Você avança pra dentro da tela, pro lado ou fugindo pra câmera, e o design controla exatamente o que você vê, quando vê e em que ordem aprende. É limitação técnica virada identidade — e a razão de o jogo poder ser tão denso visualmente num PS1 (ver otimização abaixo).
- **Caixa é verbo**: quase tudo que importa na fase é uma caixa com desenho diferente — quebrar, quicar, explodir, salvar, proteger, virar plataforma. Um objeto só, barato de renderizar (cubo!), com uma dúzia de significados lidos pela cor e pelo símbolo. É a linguagem visual mais econômica da era 32-bit.
- **Recompensa em camadas no mesmo percurso**: terminar a fase é só a primeira camada. Por cima vêm cristal (obrigatório), gema clara (quebrar todas as caixas), gema colorida/rota secreta (exploração), relíquia (tempo). O mesmo corredor serve pro jogador casual e pro completionista sem precisar de fase nova.
- **Um toque mata, mas a máscara perdoa**: sem Aku Aku, qualquer encostada é morte. A proteção vem em camadas empilháveis (1 máscara = 1 hit, 2 = 2 hits, 3 = invencibilidade temporária), então a "vida" é um recurso que você coleta no caminho, não uma barra.
- **Slapstick como feedback**: squash and stretch, morte cômica diferente por perigo (esmagado, queimado, fatiado, virando anjo), som exagerado de caixa quebrando. Errar dói no progresso, mas faz rir — é o que segura a frustração de um jogo difícil.
- **Vilão que volta sempre**: Cortex, o cientista de cabeça enorme, e o experimento que escapou. História simples e funcional que justifica qualquer cenário (selva, gelo, esgoto, espaço, viagem no tempo) sem precisar explicar muito.

## Linha do tempo completa

| Ano | Jogo | Plataforma (lançamento) | Desenvolvedora | O que mudou |
|---|---|---|---|---|
| 1996 | Crash Bandicoot | PlayStation | Naughty Dog | Nasce o corredor 3D com câmera em trilho, caixas, wumpa, Aku Aku, gemas. Save só por bônus/gema — o mais duro da trilogia. |
| 1997 | Crash Bandicoot 2: Cortex Strikes Back | PlayStation | Naughty Dog | Warp Room (5 salas × 5 fases em qualquer ordem), slide, body slam, agachar/engatinhar, cristal como objetivo, save livre no hub, dificuldade dinâmica escondida, Polar de montaria. O mais equilibrado dos três. |
| 1998 | Crash Bandicoot: Warped (Crash 3) | PlayStation | Naughty Dog | Viagem no tempo, Coco jogável em fases próprias, veículos (jet ski, moto, avião, submersível), poderes por chefe (pulo duplo, tornado, bazuca, corrida), time trial com relíquias. |
| 1999 | Crash Team Racing (CTR) | PlayStation | Naughty Dog | Kart com power slide e boost em cadeia por timing, Adventure Mode com hub, armas "juiced" com 10 wumpas. Último Crash da Naughty Dog — e referência de kart até hoje. |
| 2000 | Crash Bash | PlayStation | Eurocom (+ Cerny Games) | Party game: 28 minigames em 7 categorias, até 4 jogadores com Multitap. Primeiro Crash sem a Naughty Dog; Adventure reaproveita troféu/gema/cristal/relíquia como camadas de desafio. |
| 2001 | Crash Bandicoot: The Wrath of Cortex | PS2 (depois Xbox/GameCube) | Traveller's Tales | Primeiro multiplataforma e primeiro fora da Sony. Copia a estrutura do Warped (25 fases, cristal/gema/relíquia), estreia Crunch e as máscaras Elementais, Atlasphere e mech. Fiel, mas criticado por loading e pouca novidade. |
| 2002 | Crash Bandicoot: The Huge Adventure (XS na Europa) | Game Boy Advance | Vicarious Visions | Primeiro portátil: traduz o corredor 3D pra platformer 2D lateral + trechos quasi-3D (jetpack, fuga). Warp por grupos de 5, poderes por chefe, gema por caixa. Muito bem avaliado pra época. |
| 2003 | Crash Bandicoot 2: N-Tranced | Game Boy Advance | Vicarious Visions | Continuação do GBA: mapa ramificado, fragmentos de gema colorida, Atlasphere isométrica estilo Marble Madness, multiplayer por cabo link. Sem Cortex — vilões são N. Tropy e N. Trance. |
| 2003 | Crash Nitro Kart | PS2/Xbox/GameCube/GBA/N-Gage | Vicarious Visions | Sucessor espiritual do CTR: mesmo drift-boost, trechos anti-gravidade na pista, torneio do Imperador Velo, times (Bandicoot × Cortex). |
| 2004 | Crash Bandicoot Purple: Ripto's Rampage / Crash Fusion | Game Boy Advance | Vicarious Visions | Crossover com Spyro (o par é Spyro Orange / Fusion): hub explorável, minigames e cartas colecionáveis no lugar de fase linear pura. |
| 2004 | Crash Twinsanity | PS2/Xbox | Traveller's Tales | A virada: fases mais livres e conectadas (quase action-adventure), Crash e Cortex forçados a cooperar (Cortex vira arma/prancha/martelo), Nina Cortex estreia, trilha a cappella do Spiralmouth. Cultuado pelo humor, criticado por corte de conteúdo e bugs. |
| 2005 | Crash Tag Team Racing | PS2/Xbox/GameCube/PSP | Radical Entertainment | Kart + plataforma a pé num parque (MotorWorld). Mecânica "clash": funde dois karts, um dirige e outro opera a torre de tiro; separar na reta final rouba a posição. |
| 2006 | Crash Boom Bang! | Nintendo DS | Dimps | Party game de tabuleiro no DS, uso da tela de toque. Recebido mal; é o ponto baixo da fase portátil. |
| 2007 | Crash of the Titans | PS2/Wii/Xbox 360/PSP/DS/GBA | Radical Entertainment | Redesign completo (visual e personagem): combate vira centro, Crash "jackeia" mutantes gigantes e pilota eles. Caixas e corredor perdem protagonismo. |
| 2008 | Crash: Mind over Mutant | PS2/Wii/Xbox 360/PSP/DS | Radical Entertainment | Titans guardáveis no bolso e trocáveis, mundo mais aberto e conectado com missões, co-op com Coco/máscara. Último jogo novo da série por quase uma década. |
| 2008–2010 | Crash Bandicoot Nitro Kart 3D / Nitro Kart 2 | Mobile (iOS e celulares da época) | Polarbit | Kart portátil enxuto; hoje fora das lojas. Registro histórico, pouca lição além de "adaptar drift pra tela pequena". |
| 2017 | Crash Bandicoot N. Sane Trilogy | PS4 (depois Xbox One/Switch/PC) | Vicarious Visions | Remake da trilogia PS1 refeito do zero (sem código-fonte original): visual novo, save moderno, Coco jogável nos três, time trial no 1 e no 2 — e hitbox/física diferentes que mudaram o pulo (ver armadilhas). |
| 2019 | Crash Team Racing Nitro-Fueled | PS4/Xbox One/Switch | Beenox | Remake do CTR + pistas/personagens do Nitro Kart e Tag Team, online, customização enorme, Grand Prix sazonais. Errou ao adicionar microtransação depois de prometer que não teria. |
| 2020 | Crash Bandicoot 4: It's About Time | PS4/Xbox One (depois Switch/PS5/Xbox Series/PC) | Toys for Bob | Sequência direta do Warped, ignorando os jogos do meio: máscaras quânticas (fase, gravidade, tempo, matéria escura), modo Modern × Retro, N. Verted (fase espelhada com filtro), 12 gemas por fase. O mais difícil da série moderna. |
| 2021 | Crash Bandicoot: On the Run! | iOS/Android | King | Endless runner mobile com chefes e construção de arma. Servidores desligados em 16/02/2023 — jogo morto, lição de live service. |
| 2023 | Crash Team Rumble | PS4/PS5/Xbox One/Xbox Series | Toys for Bob | Multiplayer online 4v4: coletar e depositar 2.000 wumpas antes do outro time, papéis (scorer/blocker/booster), gemas como multiplicador e relíquias como poder de mapa. Gameplay elogiado, conteúdo/live service criticados. |

Leitura rápida da história: **Naughty Dog inventa e refina (1996–1999) → estúdios terceiros copiam a fórmula (2001–2004) → Radical tenta reinventar com combate e redesign (2005–2008) → hiato → remake prova que a fórmula antiga ainda vende (2017–2019) → Toys for Bob faz sequência "de verdade" e experimento online (2020–2023)**. O padrão que se repete: quando o jogo respeita corredor + caixa + camada de recompensa, funciona; quando abandona isso sem substituir por algo igualmente legível, a série tropeça.

## Mecânicas a fundo: o corredor 3D

### Design de fase linear com profundidade

- A fase é um **corredor com largura jogável**: você se move em 3D de verdade (frente/trás e esquerda/direita), mas o caminho útil é uma faixa. A câmera anda num **trilho** (rail) — atrás do Crash nas fases de avanço, de lado nas fases laterais (2.5D), na frente nas fugas de pedra gigante/urso — sempre olhando pra ele e pro próximo perigo.
- Isso resolve três problemas de uma vez: (1) o jogador nunca se perde nem briga com a câmera, o maior defeito dos platformers 3D da época; (2) o designer sabe exatamente o que está na tela e monta o desafio como uma **sequência de frases** (pulo → inimigo → caixa TNT → plataforma que cai), igual a fase 2D; (3) o motor sabe o que vai ser visto e pode pré-calcular tudo (otimização abaixo).
- **Leitura de salto é o ponto fraco**: sem sombra projetada clara no começo e com câmera atrás, julgar profundidade (quão longe está a plataforma) é difícil — o erro clássico é pular "curto" ou "longo" achando que acertou. As sequências mitigam com sombra mais legível, plataformas maiores, câmera lateral nos trechos de precisão e, no Crash 4, um anel/sombra de aterrissagem bem mais explícito. Lição: em 3D, **mostrar onde o personagem vai pousar** vale mais que qualquer tutorial.
- Variações do corredor sem sair dele: fase lateral pura (bônus, templo), fuga em direção à câmera (pedra, urso, dinossauro — você não vê o caminho, vê o perseguidor, e o design coloca obstáculo simples e legível), escalada (grade, parede), fase de veículo (abaixo) e, no Twinsanity em diante, trechos mais abertos que sacrificam parte dessa leitura controlada.

### Caixa como linguagem de mecânica

A caixa nasceu tarde e por necessidade: no alpha do Crash 1 as fases estavam vazias porque inimigo custava polígono demais; num sábado, Gavin e Rubin criaram a paleta básica de caixas — cubo é a forma 3D mais barata que existe. Virou o sistema central. Cada tipo é lido por **cor + símbolo + material**, sem texto:

| Caixa | Visual | O que faz | Lição de design |
|---|---|---|---|
| Normal | Madeira simples | Quebra no giro/pulo, solta 1 wumpa | Recompensa padrão, o "blip" de satisfação básico |
| ? / Surpresa | Madeira com "?" | Wumpa (várias) ou vida extra | Incerteza barata: mesmo gesto, prêmio variável |
| Bounce (quique) | Madeira com faixas verticais | Pular em cima quica e solta wumpa por quique; quebra depois de alguns | Recompensa por insistência + plataforma temporária |
| Seta (Arrow) | Madeira com seta pra cima | Quique alto (segurar pulo = mais alto); quebra no giro | Trampolim legível: a seta diz a direção |
| Checkpoint | Madeira com "C" | Abre e vira ponto de respawn | Save dentro da fase, visível no mundo, sem menu |
| Aku Aku | Madeira com a máscara | Solta a máscara-escudo (camadas abaixo) | Proteção como item do caminho, não barra de vida |
| Vida (Crash) | Madeira com rosto do Crash | Vida extra | O prêmio raro tem a cara do protagonista |
| TNT | Vermelha, "TNT" | Girar nela = explode na hora e mata; pular em cima = contagem de 3 e explode (quebra caixas vizinhas) | Perigo com dois usos: armadilha e ferramenta (explodir caixa reforçada/inacessível) |
| Nitro | Verde, "Nitro" | Explode no toque, sem contagem. Só sai com o interruptor de Nitro no fim da fase | Perigo puro: ensina "não encosta" só pela cor; o interruptor resolve a contagem de caixas sem exigir suicídio |
| Ferro / Iron | Metal cinza | Indestrutível: plataforma, parede, peso | Material = regra: metal não quebra, madeira quebra |
| Seta de ferro | Metal com seta | Trampolim permanente | Combina duas regras já aprendidas (ferro + seta) sem ensinar nada novo |
| Reforçada | Madeira com cinta de metal | Só quebra com body slam (Crash 2+) | Trava de habilidade: exige o movimento novo |
| ! (interruptor) | Metal com "!" | Materializa caixas/plataformas em contorno (outline) pela fase | Estado do mundo muda por um gesto; o contorno mostra onde vai aparecer |
| Slot | Madeira que alterna símbolos rápido | Quebrar no símbolo certo dá o prêmio; demorar vira ferro e perde a gema da run | Timing + pressão: o prêmio some se você hesitar |
| Contorno (outline) | Só o desenho vazado | Não é sólida até apertar o "!" | Promessa visual: "aqui vai ter chão depois" |

Regras que fazem a linguagem funcionar:

- **Um gesto, vários resultados**: girar/pular quebra quase tudo; o que muda é a caixa. O jogador aprende um verbo e lê o objeto.
- **Cor é semântica fixa**: vermelho = explode com contagem, verde = explode no toque, metal = não quebra. Nunca muda entre jogos — quem jogou o 1 lê o 4 de graça.
- **Caixa conta**: quebrar **todas** as caixas da fase (incluindo bônus e, do Crash 2 em diante, as de Nitro via interruptor) dá a gema clara. Isso transforma decoração em checklist e faz o jogador olhar pra cada canto do corredor — inclusive pra trás, que é onde os designers escondem caixa.
- **Caixa é plataforma, escada e ponte**: empilhar caixa de ferro/seta cria caminho; caixa bounce sobre buraco é plataforma que some se você girar nela. O mesmo objeto é recompensa e geometria.

### Wumpa fruit, vida e Aku Aku

- **Wumpa**: fruta-colecionável espalhada em linhas e arcos que **desenham o caminho certo** (a linha de wumpa sobre o buraco mostra a trajetória do pulo). 100 wumpas = 1 vida extra. No CTR, 10 wumpas "turbinam" a arma; no Crash 4, porcentagem de wumpa vira gema; no Rumble, wumpa é o próprio placar. Um item, quatro funções ao longo da série.
- **Vida extra**: caixa com rosto, 100 wumpas, bônus. Nos jogos antigos vida é recurso de verdade (game over volta pro hub/mapa); no modo Modern do Crash 4 e nos remakes, vida virou opcional — checkpoint infinito com contador de mortes.
- **Aku Aku em camadas**: 1ª máscara flutua do lado e absorve 1 hit; 2ª muda a cor e absorve outro; 3ª = invencibilidade temporária com música própria, quebrando caixa e inimigo no contato. Não protege de buraco, esmagamento e outros perigos instantâneos. É um escudo **visível no personagem**, sem HUD: você sabe sua "vida" olhando pro Crash. O gêmeo mau Uka Uka faz o mesmo papel pros vilões (e no kart, pra quem joga de vilão).

### Movimentos e evolução entre jogos

| Movimento | Estreia | Pra que serve |
|---|---|---|
| Giro (spin) | Crash 1 | Ataque básico, quebra caixa, joga inimigo longe; no ar, segura um instante |
| Pulo (altura variável, segurar = mais alto) | Crash 1 | Base de tudo; quicar em inimigo/caixa bounce ganha altura |
| Slide / agachar / engatinhar | Crash 2 | Passa por baixo, ataca inimigo baixo, e **slide + pulo** vira o pulo longo/alto que domina o jogo |
| Body slam (belly flop) | Crash 2 | Quebra caixa reforçada, achata inimigo, impacto com área |
| Poderes de chefe: super body slam, pulo duplo, Death Tornado Spin (giro que plana), bazuca de wumpa, Crash Dash (corrida) | Warped | Progressão dentro do jogo: cada chefe deixa uma ferramenta que reabre fase antiga e acelera time trial |
| Wall run, grind em trilho, balançar em corda | Crash 4 (+ máscaras quânticas por trecho) | Mobilidade moderna sem abandonar o corredor |
| Combate com combo, bloquear, "jackear" mutante | Titans / Mind over Mutant | Troca plataforma por briga — a mudança que mais dividiu fã |
| Usar o Cortex como objeto (martelo, prancha, arremesso) | Twinsanity | Co-op assimétrico com o vilão: humor virando mecânica |

Detalhe importante: os movimentos **combinam** (slide → giro → pulo, pulo duplo + tornado) e é dessa combinação que sai a velocidade dos time trials. O jogo não ensina a combinação; ela emerge de sistemas simples que se encadeiam — igual ao drift-boost do CTR.

### Gemas, rotas secretas e relíquias

- **Cristal** (Crash 2 em diante): 1 por fase, no caminho principal. É o "terminar a fase" oficial — 25 cristais fecham o jogo.
- **Gema clara**: quebrar todas as caixas da fase (ou completar rota secreta). Exige olhar pra trás, entrar no bônus, usar TNT pra explodir o que a mão não alcança.
- **Gema colorida** (5–6 por jogo): escondida em trecho difícil ou condição especial (terminar sem morrer, não quebrar caixa nenhuma, entrada secreta). Cada uma abre **rota colorida** em outra fase — chave que é também troféu, e que obriga a revisitar fase antiga com olho novo.
- **Death Route / rota da caveira**: plataforma com caveira só aparece sólida se você chegar nela **sem morrer** desde o início da fase; leva a trecho brutal com gema no fim. Risco opcional, sinalizado no mundo.
- **Entrada secreta**: pular num lugar "errado" (atrás da cachoeira, bater numa placa, cair num buraco específico) leva a fase secreta ou atalho. Sem marcador: recompensa quem explora o corredor ao contrário.
- **Relíquia e time trial** (Warped em diante; N. Sane adicionou ao 1 e 2): depois de pegar o cristal, um cronômetro flutua no início da fase. Tocar nele começa a corrida: sem checkpoint, sem vida perdida, caixas viram relógio amarelo que **congela o tempo por 1–3 segundos** ao quebrar. Terminar abaixo do tempo dá relíquia de safira/ouro/platina. Cada 5 relíquias abrem fase secreta. É a terceira camada sobre o mesmo corredor: primeiro terminar, depois coletar tudo, depois fazer rápido — e a rota ótima de tempo é diferente da rota de caixa, então a fase rende três jogos.

### Dificuldade, checkpoint e a frustração do Crash 1

- **Crash 1 original é o caso de estudo do que não fazer**: salvar o progresso só ao completar bônus da Tawna (ou pegar gema/chave), gema só quebrando todas as caixas **sem morrer** (morrer depois do checkpoint resetava a contagem), checkpoint esparso, profundidade difícil de julgar, sem slide nem body slam. Dificuldade vinha tanto do sistema quanto do pulo.
- **Crash 2 corrigiu quase tudo**: save livre na Warp Room, checkpoint generoso, e **Dynamic Difficulty Adjustment** escondido — morrer várias vezes no mesmo trecho faz o jogo entregar máscara extra, trocar caixa por checkpoint e deixar a pedra da fuga mais lenta, sem avisar. É um dos marcos históricos de pesquisa com jogador (user research) na indústria.
- **Warped** manteve o ajuste e adicionou poderes que deixam o fim do jogo mais fácil que o começo pra quem volta — curva invertida a favor do completionista.
- **N. Sane Trilogy** modernizou save/checkpoint/dificuldade dinâmica pro Crash 1 (checkpoint lembra caixa quebrada, bônus pode repetir), mas refez física e hitbox: o pé do Crash deixou de ser "caixa" e passou a escorregar de borda, e a queda ao soltar o pulo ficou mais rápida que no original. Resultado: jogo mais justo no sistema, mais escorregadio no pulo — reclamação clássica de remake.
- **Crash 4** separou as duas coisas: modo **Modern** (checkpoint infinito, contador de mortes) × **Retro** (vidas, game over volta ao início da fase), mesma dificuldade de fase nos dois. E mesmo assim é considerado o mais difícil da série — porque a exigência foi pra precisão e pra gema de "morrer no máximo 3 vezes", não pra punição de sistema.

Regra que fica: **dificuldade boa é a do desafio; dificuldade ruim é a do sistema** (save, hitbox, leitura de profundidade, repetir trecho já dominado). Crash foi aprendendo isso jogo a jogo.

### Chefes como padrão rítmico

Chefe de Crash não é barra de vida pra esvaziar batendo: é **padrão pra decorar e janela pra punir**, geralmente 3 hits (um por fase do padrão, que acelera/muda a cada hit).

- Ripper Roo pula entre plataformas em ritmo e joga TNT/Nitro — você espera a explosão trabalhar por você.
- Tiny Tiger corre atrás de você em arena e fica preso com o tridente no chão — a janela é o erro dele.
- Dingodile com lança-chamas atrás de parede de gelo: ele mesmo abre o buraco na parede; você entra, gira, foge antes do tanque explodir.
- N. Tropy joga feixe em padrão de relógio; ficar na borda certa faz o feixe errar, e ele cansa.
- Cortex final (Warped): as duas máscaras brigam no meio e varrem a arena; quando ele joga mina, o escudo cai e você gira ele pro buraco. Três vezes.

Estrutura repetida: **observar → sobreviver ao padrão → janela curta → hit → padrão mais rápido**. Barato de produzir (arena pequena, poucos movimentos), legível, e cada chefe vira personagem porque o padrão é a personalidade dele. No Warped, chefe ainda paga **poder novo**, então a luta é também a árvore de habilidades.

### Veículos e fases especiais

- **Montaria**: porco (Crash 1), Polar o ursinho (Crash 2), Pura o tigrinho (Warped), dinossauro bebê — fase de corrida automática onde você só desvia/pula; velocidade constante, obstáculo legível, wumpa desenhando a linha segura.
- **Jet ski** (Coco, Warped): corrida sobre água com rampa, mina e caixa; cristal por vencer a corrida ou completar o percurso.
- **Moto** (Warped): corrida contra o relógio/adversários em estrada, com turbo no chão — é um mini-CTR dentro do platformer.
- **Avião biplano** (Warped): tiro em arena voadora, derrubar alvo; **submersível** nas fases debaixo d'água com torpedo.
- **Jetpack** (Crash 2) e trechos de voo no GBA: corredor vertical/horizontal com tiro.
- Função dessas fases: **variedade sem sistema novo permanente**. Cada veículo é um minijogo de 3 minutos que usa o mesmo vocabulário (caixa, wumpa, nitro, checkpoint) com controle trocado. O risco, visto no Wrath of Cortex e nos Titans, é veículo/combate virar o jogo inteiro e diluir o corredor.

## Corrida kart: CTR como referência

### Power slide, boost em cadeia e reservas

O coração do CTR (1999) — e o motivo de ele ser citado ao lado de Mario Kart — é que **drift aqui é habilidade com timing, não só curva**:

1. Pula com o botão de ombro virando pro lado e segura: entra o **power slide** (drift).
2. Durante o slide, um medidor enche, a fumaça do escapamento fica preta e a roda brilha. Apertar o **outro** botão de ombro no ponto certo dispara um **boost**. Esperar demais superaquece e perde o boost.
3. Dá pra disparar **até 3 boosts no mesmo slide**, e o quanto você espera até o limite define a força/duração de cada um.
4. **Reservas (reserves)**: boost empilha. Encadear boost atrás de boost acumula tempo de velocidade máxima em vez de desperdiçar — quem mantém a cadeia anda a pista inteira em velocidade de turbo, inclusive "carregando" o boost forte de um turbo pad verde pra depois dele.
5. Fontes extras de boost: turbo pad no chão, **hang time** (tempo no ar num salto vira boost ao pousar; pular no topo da rampa aumenta), largada com timing (acelerar no instante certo antes do verde).

Resultado: a diferença entre jogador comum e bom não é item, é **quantos segundos por volta você passa em boost**. É uma mecânica de execução contínua, aprendível, com feedback triplo (medidor, fumaça, roda brilhando, som do motor) — qualquer um dos sinais basta pra jogar bem.

### Armas, wumpa e versão "juiced"

- Caixa "?" na pista dá arma aleatória ponderada pela posição (quem está atrás recebe arma melhor — rubber banding por item, não por velocidade do CPU).
- Arsenal clássico: míssil teleguiado, bomba de boliche (reta, detona à distância), TNT pra largar atrás (gruda em quem encosta, sacode pulando pra soltar), béquer (poça que roda quem passa), máscara Aku/Uka (invencível + rápido + derruba no contato), turbo, relógio (para todo mundo), orbe que varre a pista.
- **10 wumpas coletadas = arma "juiced"**: versão turbinada de tudo (TNT vira Nitro que explode no contato, máscara dura mais, míssil mais rápido...). Coletar fruta na pista vira decisão: sair da linha ideal pra pegar wumpa e fortalecer a próxima arma. Cair da pista ou apanhar pode fazer perder wumpa — recurso com risco.
- **Atalhos e cortes**: quase toda pista tem corte que exige boost/rampa/pulo preciso (o famoso corte da Cortex Castle, da Polar Pass etc.). Atalho não é bug: é recompensa de execução, e alguns só abrem com reserva de boost guardada.

### Adventure Mode e estrutura

- CTR não é só menu de copa: tem **Adventure Mode** com hub dirigível, 4 mundos, troféu por pista, desafio CTR (coletar as letras C-T-R na pista e ainda vencer), corrida de relíquia (quebrar caixa de tempo pra congelar o relógio, igual ao time trial do Warped), chefe por mundo (Ripper Roo, Papu Papu, Komodo Joe, Pinstripe) e o vilão Nitros Oxide no fim.
- De novo as camadas: vencer → letras → tempo. A mesma pista rende três objetivos, e o hub dá sensação de lugar que menu de copa não dá.

### Nitro Kart, Tag Team e Nitro-Fueled: o que modernizou, onde errou

- **Nitro Kart (2003)**: manteve o drift-boost, adicionou anti-gravidade em trechos da pista e estrutura de times. Competente, sem o mesmo impacto — prova que a fórmula viaja bem, mas o carisma do original pesava.
- **Tag Team Racing (2005)**: trocou precisão por caos — clash funde karts e vira tiroteio; divertido como festa, fraco como corrida de habilidade. Lição: mecânica nova que **substitui** a habilidade central em vez de somar a ela cobra caro.
- **Nitro-Fueled (2019)** modernizou certo: online, customização de kart/personagem enorme, Adventure clássico ou moderno (trocar personagem/dificuldade), conteúdo do Nitro Kart e Tag Team somado, Grand Prix sazonais gratuitos com personagem novo. E errou feio numa coisa: **lançou sem microtransação, com promessa pública de que não teria, e um mês depois colocou venda de Wumpa Coins por dinheiro real** na loja Pit Stop — loja de rotação diária, preço alto em moeda, ganho lento offline e moeda que nem acumula sem internet. O jogo continuou ótimo; a confiança é que quebrou. É o exemplo pronto de monetização que pune quem acreditou.

## Design visual e estética: como os modelos são feitos

### Arte PS1 da Naughty Dog

- **Personagem low-poly com cor de vértice, quase sem textura**: o Crash do primeiro jogo tem **512 polígonos** (número do Jason Rubin no postmortem) e textura só nas manchas e no cadarço. O resto é polígono sombreado com **corner colors** (cor por canto do triângulo, interpolada) fingindo a "textura" — barriga clara, focinho, olho. Motivo: polígono de personagem na tela tem poucos pixels, então cor chapada lê melhor que textura borrada, evita o warping de textura do PS1 bem onde o olho está, e libera memória de textura pro cenário.
- **Animação por vértice, não por osso**: em vez de esqueleto com peso simples (duro, quebrava em modelo de menos de 1.000 polígonos), eles guardavam a posição de **cada vértice em cada frame a 30 fps**, animado no PowerAnimator com peso de 3–4 juntas, e comprimiam isso com compressores em assembly escritos à mão. Resultado: squash and stretch de desenho animado, rosto com expressão diferente a cada frame (sorriso cheio de dente virando boquinha de assobio colapsando vértice), corpo que achata, infla e dobra sem rasgar. É por isso que o Crash de 1996 tem mais "atuação" que muito personagem 3D da época.
- **Cenário texturado à mão, sem filtro**: textura pequena (a VRAM do PS1 é 1 MB no total, dividida entre tela e textura), pixel duro com nearest neighbor, paleta saturada de desenho (selva verde-azulada, templo dourado, laboratório roxo). Sem filtro bilinear, a textura "crocante" vira parte do charme — e é o visual que o mini-me PS1 do Ginzu já persegue.
- **Iluminação pré-calculada / cor de vértice**: nada de luz dinâmica cara. Sombra e luz são pintadas na cor do vértice e na textura durante a produção (bake), então em tempo de jogo o custo é zero e o visual é controlado como pintura. O cenário parece iluminado porque foi **desenhado** iluminado.
- **Os defeitos do PS1 que viraram estética**: o hardware não tinha ponto flutuante nem z-buffer e mapeava textura sem correção de perspectiva. Daí o **vertex snapping/jitter** (vértice arredonda pra pixel inteiro e treme), o **texture warping** (textura entorta na diagonal do triângulo) e erro de ordenação de polígono. A Naughty Dog contornou o pior disso com pré-cálculo (abaixo); hoje, shader PSX recria jitter e warping de propósito porque virou linguagem visual.

### A otimização: pré-cálculo de visibilidade (a parte que conecta com o estudo do Ginzu)

Esta é talvez a lição técnica mais valiosa da série inteira, e conversa direto com `tecnicas/otimizacao.md` do repertório (frustum/occlusion culling, cache, pré-renderização):

- **O problema**: PS1 sem z-buffer = ordenar polígono por profundidade na mão, todo frame, com CPU fraca. Jogo 3D comum da época desenhava pouco e ordenava mal.
- **A sacada**: como a câmera anda num trilho e o jogador só pode estar em poucos lugares, dá pra **pré-calcular, na estação de trabalho (SGI caríssima), exatamente quais polígonos são visíveis e em que ordem desenhar, pra cada posição possível da câmera**. Em tempo de jogo, o PS1 só lê a lista pronta: oclusão e ordenação perfeitas com **custo zero por frame**. Nas palavras do Gavin, é o PVS (potentially visible set) levado ao extremo — inclusive em nível de textura: polígono atrás da parte opaca de uma folha de samambaia some, o que aparece pelo buraco do alpha fica.
- **Orçamento de polígono por vista**: no máximo **800 polígonos visíveis** de qualquer ponto no Crash 1, **1.300** no 2 e no 3 (números públicos do postmortem). Passou do orçamento, o frame engasgava; então o level design virava contabilidade: folha e parede eram colocadas pra **esconder** distância (árvore, penhasco e curva do corredor são occlusion culling desenhado à mão), e se sobrava orçamento, tirava folha pra mostrar mais mundo. Cada caixa/inimigo a mais na frente exigia cenário a menos atrás.
- **Streaming por trechos**: fase de artista tinha 8–16 MB (comprimida de ~128 MB de fonte) pra caber em **2 MB de RAM** do PS1. A solução foi um sistema de memória virtual próprio que carregava a fase em pedaços do CD conforme o jogador avançava (e voltava) pelo corredor — o corredor linear é o que torna isso previsível: o jogo sabe o que vem depois. Loading escondido atrás de curva e porta.
- **Resolução incomum**: usaram o modo **512×240**, que quase ninguém usava porque comia memória de textura, porque triângulo sombreado sem textura renderizava tão rápido nele quanto em 320×240 e a imagem ficava mais nítida. Troca consciente: menos textura, mais resolução e mais polígono.
- **Pipeline caro pra baratear o runtime**: fases levavam horas processando numa fazenda de 5–8 máquinas SGI; mudar uma plataforma e ver o resultado podia levar 12 horas. Gastar computação **antes** (build) pra não gastar **durante** (frame) é exatamente a mesma ideia de cache de tile, pré-render de sprite empilhado e atlas: o princípio não envelheceu, só mudou de escala.

Tradução pra jogo web de hoje: **se a câmera é previsível, pré-calcule**. Fundo que não muda pode ser pré-renderizado uma vez e reusado; lista do que desenhar por posição/tela pode vir pronta; objeto fora da vista não entra no frame. Crash fez isso em 1996 porque era obrigado; no celular do Reino Minado, fazer por escolha é o que separa 30 de 70 fps.

### Evolução visual até N. Sane e Crash 4

- **PS2 (Wrath/Twinsanity)**: mais polígono e textura, mesmo desenho de personagem. Twinsanity já estica a expressão pro humor.
- **Radical (Titans/Mind over Mutant)**: redesign completo — Crash mais "tatuado"/punk, proporções mudadas, mundo mais genérico. A rejeição de parte dos fãs não foi ao gráfico, foi à **identidade**: trocar a silhueta do mascote cobra o reconhecimento acumulado.
- **N. Sane Trilogy (2017)**: remake fiel de layout com arte refeita em alta definição — pelo, luz dinâmica, cenário detalhado. Bonito e respeitoso, mas a fidelidade foi visual; física/hitbox mudaram e o pulo ficou diferente (acima).
- **Crash 4 (2020)**: releitura assumida — estilo mais cartoon moderno, contorno e cor de animação atual, personagem redesenhado com carinho (não cópia). Funcionou porque manteve silhueta, paleta e leitura de caixa, e mudou o resto com intenção declarada. Diferença entre remake fiel e releitura: o fiel promete "o mesmo jogo" e é cobrado em cada pixel de hitbox; a releitura promete "o mesmo espírito" e é cobrada em coerência.

## Narrativa, missões e mundo

Pedido permanente do Ginzu pra toda referência: história, construção de narrativa, de missões e de mundo. No Crash, tudo isso é deliberadamente simples — e é por isso que funciona.

### A história dentro do jogo (com spoiler leve)

- **Premissa**: o Dr. Neo Cortex, cientista maluco, usa o Evolvo-Ray e o Cortex Vortex pra transformar animais das ilhas Wumpa (arquipélago fictício perto da Austrália) em soldados mutantes. O experimento "Crash" (um bandicoot) escapa, e o jogo é ele atravessando as ilhas pra impedir o Cortex — no 1, também pra resgatar a Tawna.
- **Trilogia**: no 2, Cortex finge ter virado bonzinho e usa o Crash pra coletar cristais "pra salvar o mundo" (mentira: é pra alimentar a estação espacial dele; N. Brio tenta avisar). No Warped, a estação cai, liberta Uka Uka (máscara má, irmão do Aku Aku), e Cortex + N. Tropy usam máquina do tempo pra coletar cristais no passado. Crash e Coco correm atrás pelas eras.
- **Depois**: Crunch criado como arma e virando família (Wrath); Crash e Cortex aliados contra os Evil Twins (Twinsanity); mutantes como montaria e aparelho de controle mental (Titans/Mind over Mutant); máscaras quânticas e multiverso com Tawna de outra dimensão (Crash 4, sequência direta do Warped que finge que os jogos do meio não aconteceram — e o próprio jogo brinca com isso).
- **Tom**: desenho animado de sábado de manhã. Vilão que monologa, herói que não fala (só faz "whoa!"), humor físico. Ninguém pede profundidade — pede carisma e ritmo.

### Construção de narrativa: como a história é contada

- **Protagonista mudo e expressivo**: Crash não tem diálogo; tem rosto. A animação por vértice (acima) é o sistema de narrativa dele — medo, alegria, confusão e dor lidos em meio segundo, sem texto e sem tradução.
- **Cutscene curta e funcional**: abertura apresenta o plano do vilão, chefe apresenta a si mesmo em uma frase de efeito, final paga a piada. No Crash 2, holograma do Cortex/N. Brio na Warp Room entrega objetivo e piada ao mesmo tempo, sem tirar o jogador do hub.
- **História como desculpa de cenário**: cada jogo inventa um motivo pra variedade de fase (ilhas → estações do ano e laboratórios → viagem no tempo → multiverso). A narrativa serve ao level design, não o contrário — e assume isso sem vergonha.
- **Personagem por função e silhueta**: Cortex (cabeça enorme = cérebro/vilão), N. Gin (foguete na cabeça = tecnologia), Dingodile (híbrido com lança-chamas), Tiny (músculo), Coco (irmã hacker com laptop), Aku Aku × Uka Uka (máscara boa × má, mesma forma, cor e expressão opostas). Você entende quem é quem numa miniatura.

### Construção de missões

Missão em Crash = **fase com objetivo em camadas**, sempre na mesma ordem de exigência:

1. **Terminar / pegar o cristal** — o caminho principal, dificuldade calibrada pra todo mundo.
2. **Quebrar todas as caixas (gema clara)** — exploração e atenção, incluindo bônus e rota lateral.
3. **Rota secreta / gema colorida / Death Route** — conhecimento e execução sem morrer.
4. **Relíquia (tempo)** — velocidade e rota otimizada, com a fase já decorada.

- O hub organiza isso: **Warp Room** com 5 fases em qualquer ordem + chefe destravando a próxima sala. Jogador preso numa fase pode ir fazer outra — válvula de frustração embutida na estrutura, sem menu de dificuldade.
- **Bônus** dentro da fase: plataforma que leva a trecho lateral sem morte permanente (cair no bônus devolve pra fase, sem perder vida nos jogos a partir do 2) cheio de caixa e wumpa. É o respiro e a fonte de vida — e conta pras caixas da gema, então não é opcional pra completionista.
- Recompensa quase nunca é número solto: é **acesso** (sala nova, fase secreta, rota colorida), **poder** (chefe do Warped) ou **porcentagem** que destrava final verdadeiro. O 100%/105%/106% virou lenda própria da série.
- Falha: morrer volta ao checkpoint; game over volta ao hub. A punição foi encolhendo a cada jogo (ver dificuldade) até virar contador opcional no Crash 4.

### Construção de mundo

- **Arquipélago Wumpa**: ilha N. Sanity (selva, praia, aldeia), ilhas vizinhas com templo, gelo, esgoto, usina e o castelo/laboratório do Cortex. Cada ilha/sala é um bioma com paleta própria — o mapa do Crash 1 mostra o caminho subindo as ilhas até o castelo, progresso visível como geografia.
- **Warp Room como mundo-hub**: sala circular com portais; o centro muda conforme o vilão da vez (holograma, máquina do tempo). Hub pequeno, legível, sem viagem vazia.
- **Mundo que reage pouco, mas sinaliza muito**: cristal coletado acende no portal, gema aparece no inventário da sala, chefe derrotado abre o elevador. Estado do mundo = estado da coleção, mostrado no hub.
- **Segredo como geografia**: rota colorida, entrada escondida e fase secreta fazem o mundo parecer maior que o corredor — você sabe que existe coisa atrás da cachoeira porque um dia achou uma.

### Som e juice

- **Música**: Josh Mancell, da Mutato Muzika de Mark Mothersbaugh (Devo), compôs a trilha da era Naughty Dog — percussão tribal e marimba na selva virando eletrônico no laboratório, tema de personagem que volta remixado a cada jogo. Limitação virou estilo: pouca memória pra música = arranjo enxuto, loop curto e melodia grudenta, entregue em MIDI + amostras de um nota só pro PS1 montar.
- **Efeito sonoro como confirmação**: caixa quebrando (madeira estalando), wumpa coletada (blip que sobe de tom em sequência), checkpoint abrindo, TNT contando "3-2-1" com bip, Nitro com zumbido de perigo, máscara com tambor. Cada verbo tem som próprio — dá pra jogar de olho meio fechado e saber o que aconteceu.
- **Juice barato e constante**: caixa explode em pedaços, wumpa voa pro contador, Crash gira com rastro, morte tem animação própria por perigo (anjo subindo, achatado, queimado, fatiado em cubos), tela treme no body slam. Nada disso é sistema: é **feedback exagerado de gesto simples**, o mesmo princípio de partícula e frame de impacto do Stardew, em 3D.

## O que pegar pros jogos do Ginzu

- **Objeto interativo como linguagem visual consistente** (Reino Minado, BuddyPoke): um objeto-base com cor/símbolo/material fixos por função — no Reino Minado, veio de ouro, covil, tesouro e construção já podem seguir a regra "cor é semântica e nunca muda"; no BuddyPoke, item de minigame legível sem texto, igual caixa vermelha = perigo em qualquer jogo.
- **Recompensa em camadas no mesmo percurso** (Reino Minado): terminar o mapa / coletar tudo / fazer rápido ou sem perder peão são três jogos no mesmo tabuleiro, como cristal/gema/relíquia. Camada opcional não bloqueia quem só quer terminar.
- **Checkpoint e frustração justa** (todos): dificuldade no desafio, não no sistema. Save automático, respawn perto, dificuldade dinâmica escondida (morrer muito = ajuda discreta) e modo Modern × Retro como escolha do jogador, não imposição.
- **Juice barato** (todos): som próprio por verbo, partícula desenhada, animação de morte/erro engraçada, contador que recebe o item voando. Satisfação não precisa de sistema novo — precisa de feedback exagerado do gesto que já existe.
- **Pré-cálculo/cache como otimização** (Reino Minado no celular, mini-me PS1): câmera previsível = lista de desenho pronta, fundo pré-renderizado, só desenhar o visível, orçamento de objeto por tela com contabilidade igual à dos 800 polígonos. É o `tecnicas/otimizacao.md` com 30 anos de prova.
- **Drift-boost como mecânica de habilidade com timing** (BuddyPoke): minigame de corrida/ritmo onde apertar no ponto certo, até 3 vezes em cadeia, com reserva que empilha, separa jogador bom de comum sem item aleatório. Feedback triplo (medidor + cor + som) pra funcionar em tela pequena.
- **Arma/item "juiced" por coleta** (BuddyPoke): coletar 10 de algo fortalece o próximo item — decisão de rota dentro da partida, sem menu.
- **Chefe como padrão rítmico de 3 hits** (Reino Minado): covil/chefe que repete padrão legível, janela de punição e acelera a cada hit custa pouco e ensina leitura, em vez de barra de vida esponja.
- **Hub com escolha de ordem** (BuddyPoke, Reino Minado): 5 desafios em qualquer ordem + portão destrava o próximo bloco; quem travou num vai fazer outro. Válvula de frustração estrutural.
- **Visual PS1 com intenção** (mini-me): low-poly com cor de vértice e pouca textura lê melhor que textura borrada, animação exagerada vende personagem sem diálogo, jitter/warping em shader é tempero — dosar pra não virar sujeira ilegível.

## Armadilhas (o que as críticas apontam)

- **Profundidade ilegível**: câmera atrás + pulo de precisão sem sombra de pouso clara gera morte que o jogador sente como injusta. Se o jogador não sabe onde vai cair, o erro é do jogo.
- **Dificuldade por controle/sistema ruim**: save preso a bônus, gema que zera ao morrer, checkpoint longe — o Crash 1 original é o museu disso. Punir repetição do que já foi dominado não é desafio, é pedágio.
- **Remake que muda hitbox/física**: N. Sane é lindo e mais justo no sistema, mas o pé escorregadio e a queda diferente fizeram fase antiga parecer outra. Fidelidade visual sem fidelidade de sensação quebra a memória muscular de quem volta.
- **Redesign que troca a identidade**: Titans mudou silhueta, gênero e vocabulário ao mesmo tempo; quem amava corredor+caixa não reconheceu o jogo. Mudar uma coisa por vez, ou assumir jogo novo.
- **Mecânica nova que substitui a habilidade central**: clash do Tag Team e combate dos Titans ocuparam o lugar do drift/plataforma em vez de somar. Novidade boa amplia o verbo principal; novidade ruim aposenta ele.
- **Monetização que quebra confiança**: Nitro-Fueled prometeu sem microtransação e colocou venda de moeda um mês depois, com loja de rotação e ganho lento. O problema não foi cobrar — foi prometer o contrário e desenhar o grind pra empurrar a compra.
- **Live service sem conteúdo pra sustentar**: Rumble e On the Run tinham gameplay elogiado e morreram/encolheram por variedade, preço e dependência de servidor — jogo online precisa de plano de conteúdo e de saída (offline/bot) desde o dia um.
- **Colecionável que exige wiki**: entrada secreta sem nenhuma pista e gema de condição oculta ("não quebre caixa nenhuma") geram completionismo de guia, não de descoberta. Segredo bom tem pista no mundo (contorno, linha de wumpa, som).

## Relação com as outras referências

- **Stardew Valley**: o oposto complementar — lá, liberdade e rotina; aqui, corredor e execução. Os dois concordam em juice barato, cor como semântica e recompensa em camadas.
- **Forager**: coleta com blip de satisfação e progresso que aposenta trabalho manual; o wumpa em linha é o ancestral do "coletar desenhando o caminho".
- **Série Souls**: chefe como padrão rítmico com janela de punição é o mesmo DNA, em versão desenho animado e 3 hits.
- **Reino Minado**: grade legível e dedução protegida são o "corredor" dele; camadas cristal/gema/relíquia viram terminar/coletar/tempo sem quebrar a dedução.
- **BuddyPoke Party**: Crash Bash e CTR são o molde de party/kart com personagem; drift-boost e item juiced são mecânica pronta pra minigame.
- **Mini-me PS1**: low-poly, cor de vértice, jitter e animação exagerada vêm direto daqui — com o orçamento de polígono como disciplina, não limitação.

## Fontes

- Linha do tempo, estúdios e plataformas: https://en.wikipedia.org/wiki/Crash_Bandicoot e https://en.wikipedia.org/wiki/List_of_Crash_Bandicoot_video_games
- Lista de jogos em ordem com desenvolvedora/plataforma: https://dotesports.com/crash-bandicoot/news/all-crash-bandicoot-games-in-release-order
- Otimização PS1, PVS/pré-cálculo de visibilidade, orçamento de 800/1.300 polígonos, 512×240, animação por vértice, Crash de 512 polígonos e cor de canto (postmortem do Andy Gavin/Jason Rubin): https://all-things-andy-gavin.com/tag/hardware/
- Origem das caixas no alpha e limitação de inimigo por polígono: https://www.patreon.com/junorylee/posts/from-vault-how-163192510
- Hardware do PS1: vertex snapping, affine texture warping, sem z-buffer: https://albasel.netlify.app/guides/ps1-wobble e https://www.howtogeek.com/why-did-the-playstation-1-have-wobbly-graphics/?post=6305-4900-916b28921e3a
- Tipos de caixa e função de cada uma: https://crashbandicootwiki.com/wiki/Box e https://www.gameskinny.com/tips/how-to-break-metal-boxes-other-boxes-in-crash-bandicoot-n-sane-trilogy/
- Crash 2: Warp Room, slide/body slam, dificuldade dinâmica: https://retrocean.com/psx/crash-bandicoot-2-cortex-strikes-back/
- Warped: relíquias, time trial, gemas coloridas, poderes de chefe: https://crashbandicoot.fandom.com/wiki/Crash_Bandicoot:_Warped
- Crash Bash: 28 minigames, modos e camadas troféu/gema/cristal/relíquia: https://en.wikipedia.org/wiki/Crash_Bash e https://www.crashmania.net/en/games/crash-bash/overview/
- GBA: Huge Adventure e N-Tranced (estrutura, Atlasphere, fragmentos de gema): https://www.gamespot.com/reviews/crash-bandicoot-the-huge-adventure-review/1900-2856380/ e https://en.wikipedia.org/wiki/Crash_Bandicoot_2:_N-Tranced
- Wrath of Cortex/Twinsanity: Crunch, Elementais, cooperação com Cortex: https://crashbandicoot.fandom.com/wiki/Crunch_Bandicoot
- Titans/Mind over Mutant: jackear mutante, guardar no bolso, mundo aberto (entrevista com a Radical): https://www.crashmania.net/pt/backstage/interviews/radical-entertainment/
- CTR: power slide, 3 boosts, reservas, arma juiced com 10 wumpas: https://www.crashmania.net/en/games/crash-team-racing/overview/ e https://www.pushsquare.com/news/2019/07/guide_ctr_nitro-fueled_-_tips_and_tricks_for_beginners
- Nitro Kart anti-gravidade e Tag Team clash: https://crashbandicootwiki.com/wiki/Crash_series e https://www.gamespot.com/articles/crash-tag-team-racing-hands-on/1100-6133294/
- Nitro-Fueled: customização, Pit Stop, grind de Wumpa Coins: https://nintendowire.com/news/2019/06/27/review-crash-team-racing-nitro-fueled-for-switch/
- Nitro-Fueled: microtransação após promessa de não ter: https://techraptor.net/gaming/news/crash-team-racings-second-grand-prix-brings-microtransactions-despite-past-promises
- N. Sane Trilogy: mudanças de save/checkpoint/dificuldade dinâmica e diferença de hitbox/física: https://www.crashmania.net/fr/games/crash-bandicoot-n-sane-trilogy/changes/
- Crash 1 original: save por bônus, gema sem morrer, frustração: https://www.wornoutwill.com/2026/02/memory-vs-reality-crash-bandicoot.html
- Crash 4: máscaras quânticas, Modern × Retro, N. Verted: https://blog.playstation.com/2020/10/01/crash-bandicoot-4-its-about-time-spins-onto-ps4-october-2/ e https://explosionnetwork.com/crash-bandicoot-4-its-about-time-review/
- On the Run: lançamento e desligamento dos servidores: https://www.gamedeveloper.com/business/king-s-mobile-crash-bandicoot-game-shutting-down-in-february-2023
- Team Rumble: 4v4, 2.000 wumpas, papéis scorer/blocker/booster: https://en.wikipedia.org/wiki/Crash_Team_Rumble
- Música: Josh Mancell/Mark Mothersbaugh/Mutato Muzika e limitação de memória: https://old.crashmania.net/interview/josh-mancell/ e https://theboar.org/2021/06/music-box-the-crash-trilogy/
