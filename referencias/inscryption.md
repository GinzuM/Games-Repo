# Inscryption — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-26. Análise a partir de fontes públicas (Steam, wiki, entrevistas e postmortem do Daniel Mullins e análises de design); nada aqui é cópia de arte, texto ou assets do jogo. Contém spoilers de estrutura (atos), sem estragar cada segredo.

## O jogo em uma frase

Inscryption (Daniel Mullins Games, publicado pela Devolver Digital; outubro/2021) começa como um roguelike deckbuilder de horror numa cabana — sacrificar criaturas pra jogar criaturas maiores contra um anfitrião de olhos espirais — e vai se revelando três jogos em um, com meta-narrativa em atos, cartas que falam, found footage e um ARG que sai do jogo.

## Pilar de design

- **Sacrifício como verbo central**: nasceu na Ludum Dare 43, tema "Sacrifices Must Be Made". Não há mana: carta forte custa sangue, e sangue é criatura sua morrendo na mesa. Toda jogada grande cobra uma perda visível.
- **O anfitrião é o jogo**: Leshy usa máscaras, narra, trapaceia, muda a regra no meio da partida e transforma sua derrota em carta. O oponente não é uma IA com deck, é um personagem que joga *com* você.
- **Mistério como progressão**: a progressão persistente não é só número maior, é puzzle de escape room na cabana, carta que conversa, objeto que destrava. Cada run morre, mas o conhecimento fica.
- **Quebrar a quarta parede sem quebrar o loop**: o jogo finge ser um disquete achado, um YouTuber filmando a tela (Luke Carder, "The Lucky Carder"), arquivos do seu computador. A moldura muda, o loop de cartas continua legível.
- **Segredo como marketing**: ARG, códigos escondidos em frame de vídeo, lore em arquivo que nem todo jogador abre. A comunidade vira parte do design, caçando e explicando.

## Mecânicas centrais

1. **Tabuleiro de 4 lanes e balança**: sua criatura bate na da frente; lane vazia, o dano vai pra balança. Inclinar a balança 5 pontos a seu favor vence a partida — não há vida total, há cabo de guerra. A fila de cartas inimigas atrás do tabuleiro mostra o que vem no próximo turno: intenção visível, igual ao Slay the Spire, só que desenhada na mesa.
2. **Sangue e ossos**: sangue se paga sacrificando criatura em campo (esquilo grátis existe pra isso); osso cai quando qualquer criatura morre e paga carta de outro tipo. Dois recursos que se alimentam da própria perda: morrer vira moeda.
3. **Sigilos como texto**: habilidade é símbolo carimbado na carta (voar por cima do bloqueador, toque da morte, ataque bifurcado nas diagonais, submergir). Mullins trocou texto por metáfora visual e deixou um livro de regras consultável — ler sigilo *é* a habilidade tática do jogo, e transferir sigilo de uma carta pra outra no mapa é onde o deckbuilding de verdade acontece.
4. **Mapa de nós com troca**: entre batalhas, caminho ramificado com fogueira (melhorar carta, com risco), pedra de sacrifício (mover sigilo), comerciante, evento. Quase todo nó é uma troca, não um prêmio grátis.
5. **Velas como vidas e itens de uso único**: perder apaga uma vela; sem vela, a run acaba e você vira uma Deathcard — carta montada das suas escolhas que aparece em runs futuras. Derrota vira conteúdo.
6. **Atos que reescrevem a regra**: Ato 1 é a cabana do Leshy (sangue/ossos, 3D, horror). Ato 2 é o "jogo original" em pixel art top-down, com os quatro Scrybes (Leshy, Grimora, Magnificus, P03) e quatro recursos — sangue, ossos, energia que sobe por turno e gemas Mox que precisam estar em campo. Ato 3 é a fábrica do P03, energia e Mox, mapa de checkpoints e Uberbots. Cada ato troca estética, recurso e estrutura, mas mantém lane, sigilo e balança: o jogador reaprende sem reaprender tudo.
7. **Cartas que falam**: Stoat, Stinkbug e Stunted Wolf conversam, dão dica, pedem ajuda e são, na verdade, os outros Scrybes presos em carta. Tutorial, lore e alívio cômico moram dentro do deck.
8. **Kaycee's Mod**: atualização grátis (março/2022) que transforma o Ato 1 em roguelike infinito de verdade, com modificadores de desafio escalando e cartas novas destraváveis. É a resposta pra quem queria só o loop, sem a história — separar campanha de modo infinito depois do lançamento.

## Essência técnica

- **Unity + asset comprado com pós-processo**: Mullins fez quase tudo sozinho, sem modelar 3D do zero; comprou assets e aplicou efeitos (grão, vinheta, luz de vela) até virar identidade. Orçamento pequeno, direção de arte forte — exatamente o padrão PS1/pixel que o Ginzu curte.
- **Carta como dado**: custo, ataque, vida e sigilos são campos; sigilo é regra combinável, então carta nova é combinação nova, não código novo. Deathcard e carta fundida pelos Mycologists nascem dessa gramática.
- **Found footage barato**: vídeo de webcam, interface de câmera e glitch vendem a meta-narrativa sem cutscene cara. A moldura é o efeito especial.
- **ARG como camada opcional**: códigos em frame, arquivo OLD_DATA, vídeo escondido. Quem não caça, joga o jogo inteiro; quem caça, ganha outra história. Segredo não trava progresso.
- **Juice físico**: carta que rasga ao sacrificar, balança inclinando com peso, sino pra encerrar turno, dente de ouro caindo. A mesa é tátil, cada ação tem som e gesto.

## O que aproveitar nos jogos do Ginzu

- **Intenção visível desenhada no mundo**: a fila atrás do tabuleiro é o primo do número colorido do Reino Minado — informação de perigo mostrada onde o olho já está, sem painel.
- **Recurso que nasce da perda**: osso de criatura morta é primo do selo de run perdida e da bandeira gasta que paga bônus. Perder virando moeda segura o jogador na run.
- **Sigilo como ícone combinável**: habilidade como símbolo legível em tamanho pequeno, transferível entre cartas — modelo direto pro Panteão Online e pra qualquer carta do Ginzu. Ícone com metáfora clara dispensa texto na carta.
- **Anfitrião com personalidade**: um oponente que narra, provoca e muda a regra vale mais que dez inimigos genéricos; serve pra chefe do Reino Minado e pro duelo do Panteão.
- **Derrota que vira conteúdo**: Deathcard é a versão carta do "mapa final com nível dos inimigos" — a run morta continua existindo no jogo.
- **Campanha e infinito separados**: Kaycee's Mod mostra como entregar história fechada e, depois, o loop puro com modificadores — o Reino Minado já faz campanha 1–10 + Infinito nessa lógica.
- **Moldura meta barata**: um diário, uma câmera, um arquivo falso podem dar identidade a jogo web pequeno sem custo de cutscene.

## Cuidados (o que as críticas apontam)

- O Ato 1 é tão forte que parte dos jogadores sente os atos seguintes como queda; trocar de gênero no meio cobra preço, mesmo sendo a proposta.
- Deck pode quebrar feio com sigilo certo na carta certa (Ouroboros infinito, carta de custo zero absurda): divertido uma vez, mata o desafio depois. Kaycee's Mod precisou de modificadores pra segurar.
- Segredo demais vira dependência de wiki: quem não caça ARG perde camada inteira da história.
- Horror e sacrifício de corpo são identidade, não enfeite: copiar a estética sem o tema vira só carta marrom.

## Relação com as outras referências

- **Slay the Spire**: o esqueleto (mapa de nós, escolha de carta, intenção visível) é dele; Inscryption veste horror, anfitrião e meta-narrativa por cima.
- **Reino Minado**: intenção/perigo legível no tile, recurso nascido da perda, campanha fechada + infinito e chefe com personalidade bebem da mesma fonte.
- **Panteão Online**: sigilo como ícone combinável e carta que é personagem são o modelo pra carta de deus com identidade, não só número.

## Fontes

- Postmortem e história do desenvolvimento (Game Developer): https://www.gamedeveloper.com/marketing/-i-inscryption-s-i-journey-from-game-jam-joint-to-cult-classic
- Entrevista Road to the IGF com Daniel Mullins (Game Developer): https://www.gamedeveloper.com/design/how-game-jam-sacrifices-became-inscryption
- Entrevista sobre horror e mistura de gêneros (Game Rant): https://gamerant.com/inscryption-interview-developer-daniel-mullins-3d-retro-horror-games/
- Final, ARG e segredos explicados (GameSpot): https://www.gamespot.com/articles/inscryption-ending-explained-arg-secrets-and-whats-going-on-in-the-story/1100-6497568/
- ARG detalhado (wiki da comunidade): https://inscryption.fandom.com/wiki/Inscryption_ARG
