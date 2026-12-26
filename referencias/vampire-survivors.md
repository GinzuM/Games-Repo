# Vampire Survivors — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-26. Análise a partir de fontes públicas (Steam, wiki, entrevistas do Luca Galante/poncle e análises de design); nada aqui é cópia de arte, texto ou assets do jogo.

## O jogo em uma frase

Vampire Survivors (poncle, Luca Galante; itch.io grátis em março/2021, Steam em dezembro/2021, 1.0 em outubro/2022) inventou o gênero "bullet heaven": você só se move, as armas atacam sozinhas, a horda cresce por 30 minutos e a sua build vira uma máquina de limpar a tela — até a Morte vir encerrar a run.

## Pilar de design

- **Um verbo só**: mover. Sem mirar, sem atacar, sem botão de habilidade. Toda a decisão migra pra posicionamento (kiting, furar a horda pra pegar gema) e pra escolha de upgrade. Fricção zero, jogável com um dedo.
- **Fantasia de poder em escada**: você começa frágil, com um chicote, e termina apagando centenas de monstros por segundo. O poder não sobe em rampa, sobe em degraus — nível de arma, limiar de stat e, acima de tudo, evolução.
- **Relógio como chefe final**: a run tem 30 minutos e acaba porque a Morte aparece, não porque você "venceu o mapa". Sobreviver o tempo inteiro É a vitória; o relógio garante começo, meio e fim sem precisar de campanha.
- **Conhecimento como progressão**: saber qual passiva evolui qual arma é poder que fica no jogador entre runs. A tela de coleção ensina metade, a outra metade se descobre jogando.
- **Barato e honesto**: nasceu grátis no navegador, custou US$ 2,99 e hoje US$ 4,99, sem microtransação. O preço virou parte da identidade e da confiança.

## Mecânicas centrais

1. **Auto-ataque + movimento**: cada arma dispara sozinha no seu cooldown e padrão (chicote pra frente, machado em arco, Bíblia orbitando, alho como aura). Inimigo só anda na sua direção e encosta; não há padrão de ataque pra decorar, a pressão é quantidade.
2. **Gemas de XP e escolha de 3**: matar dropa gema, andar por cima coleta, encher a barra pausa o jogo e oferece 3 opções (4ª com sorte alta) sorteadas com peso de um pool: arma nova, nível de arma ou passiva. A pausa transforma cada nível numa decisão calma no meio do caos.
3. **Slots como compromisso**: 6 armas + 6 passivas, no máximo. Slot cheio fecha a porta pra item novo, então cada escolha depois da quinta é abrir mão de outra. A build nasce da escassez de espaço, não da abundância.
4. **Evolução arma + passiva**: arma no nível máximo (8) + passiva parceira no inventário + abrir baú de chefe = forma evoluída, muito mais forte (Chicote + Coração Oco vira Lágrima Sangrenta). É o maior salto de dano do jogo e o objetivo secreto de toda run.
5. **Sinergia de stats**: passivas multiplicam tudo (Tom Vazio corta cooldown, Espinafre sobe dano, Candelabro sobe área, Duplicador soma projétil). A mesma arma muda de cara conforme o ecossistema de passivas ao redor.
6. **Dificuldade pelo relógio**: spawn, vida e tipo de inimigo escalam por minuto, com eventos em minutos fixos (horda em anel, chefe com baú, onda densa). Aos 30:00 a Morte encerra. Modos Hyper (mais rápido), Hurry (relógio comprimido) e Endless (sem fim) reaproveitam a mesma tabela.
7. **Meta-progressão em camadas**: ouro da run compra Power-Ups permanentes (dano, ímã, sorte, reroll/skip/banish) com preço que sobe a cada compra da loja inteira; conquistas destravam personagens, armas, fases e arcanas; arcanas são um segundo modificador de build escolhido na run; ovos dourados são o ralo infinito de ouro pra quem já zerou tudo. Morrer no minuto 12 ainda deposita algo permanente.
8. **Personagem = arma inicial + passiva**: dezenas de personagens baratos de fazer, cada um muda o começo e o teto da build. Segredos e personagens escondidos viram caça ao tesouro da comunidade.

## Essência técnica

- **Origem web**: prototipado numa tarde, inspirado no auto-shooter mobile Magic Survival, feito em HTML5 com Phaser e sprite pack gótico comprado; lançado grátis no itch.io e divulgado no Discord do Phaser. Ficou em Phaser até a versão 1.5 e migrou pra Unity na 1.6 (2023), quando performance e console pediram.
- **Entidade barata**: inimigo é sprite simples andando em linha reta, teto de ~300 vivos, vida calculada na hora do spawn por fórmula (base × fase × minuto × maldição × nível). O orçamento vai pra quantidade e efeito, não pra IA.
- **Tudo é tabela**: arma, passiva, inimigo, fase e arcana são linhas de dados (dano, cooldown, área, peso no sorteio), não código sob medida. Balancear e adicionar conteúdo é editar número, e foi assim que um dev solo encheu o jogo.
- **Juice de cassino**: Galante programava caça-níquel; a abertura de baú copia o ritmo de antecipação e fanfarra da slot machine, sem dinheiro real. Número de dano, gema voando pro ímã e tela lotada fazem o resto.
- **Arte e UI simples**: pixel art crua, HUD mínimo (vida, XP, tempo, ouro), escolha de upgrade como cerimônia pausada. A tela bagunçada virou identidade, não defeito.

## O que aproveitar nos jogos do Ginzu

- Um verbo só + decisão na escolha: perfeito pra web/celular, fricção zero, igual ao que o Reino Minado faz com escavar e bandeirar.
- Escolha de 3 pausando o jogo: o tesouro do Reino Minado já usa isso; o peso do sorteio e a sinergia com o que você já tem são o refinamento a roubar.
- Evolução por par (arma + passiva): receita escondida que recompensa conhecimento entre runs; combina com a Pesquisa que desbloqueia tesouro novo.
- Slots escassos forçando compromisso: limite de bandeira e de construção fazem o mesmo papel.
- Dificuldade por relógio com evento em minuto fixo: chefe do Infinito em marco de tiles é primo disso.
- Meta em camadas (moeda permanente, conquista que destrava função, ralo infinito): selos e Pesquisa do Reino Minado seguem a mesma escada; ovo dourado é o modelo de "o que fazer depois de zerar a árvore".
- Tudo como tabela de dados: arma, inimigo e upgrade como linha editável acelera balancear sem reescrever lógica.
- Protótipo web grátis primeiro, engine maior depois se precisar: exatamente o caminho itch.io → Steam que ele fez.

## Cuidados (o que as críticas apontam)

- RNG pode negar a evolução e arruinar a run; reroll/banish existem pra mitigar, mas são desbloqueio tardio.
- Depois que a build fecha, os últimos minutos viram piloto automático: poder demais mata a tensão.
- Visual poluído cansa e esconde o personagem; legibilidade precisa de teto de efeito.
- O gênero saturou de clones: copiar a fórmula sem um tempero próprio (o 3D do Megabonk, por exemplo) some no meio da multidão.
- Meta longa demais vira grind: loja completa custa dezenas de milhões de ouro, e ovo infinito é piada interna, não objetivo pra todo mundo.

## Relação com as outras referências

- **Megabonk** é o filho em 3D: mesmo auto-ataque e escolha de upgrade, mas o movimento e o terreno viram a mecânica, e quests substituem parte da meta.
- **Reino Minado**: escolha pausada de tesouro, slots escassos, meta em selos e chefe por marco bebem da mesma fonte, com dedução de campo minado no lugar do kiting.

## Fontes

- Entrevista e bastidores (Game Developer): https://www.gamedeveloper.com/design/vampire-survivors-development-sounds-like-an-open-source-fueled-fever-dream
- Origem e clones (GamesRadar/Edge): https://www.gamesradar.com/games/action/vampire-survivors-kicked-off-a-game-development-gold-rush-but-has-a-legitimately-new-genre-emerged-between-the-cash-ins/
- Phaser como engine original: https://phaser.io/news/2024/02/vampire-survivors-space-54
- Análise de sistemas e progressão: https://teemo.dev/game-design/vampire-survivors/systems/progression-systems/
- Análise de design do loop: https://datafield.dev/video-game-design/part-08/chapter-35/case-study-01.html
