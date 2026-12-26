# Megabonk — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-26. Análise a partir de fontes públicas (página da Steam, reviews e guias da comunidade); nada aqui é cópia de arte, texto ou assets do jogo.

## O jogo em uma frase

Megabonk (vedinad, 2025, Unity) é o Vampire Survivors em 3D: armas atacam sozinhas, você só se move, desvia da horda, coleta XP e escolhe upgrades aleatórios em mapa procedural com verticalidade — e a graça é que o movimento vira a mecânica principal.

## Pilar de design

- **Mover é jogar**: sem botão de ataque, toda a habilidade está em posicionamento, slide, pulo e uso do terreno (rampas, quedas, gargalos). O 3D se justifica porque o mapa é brinquedo, não cenário.
- **Exploração recompensada**: baús, santuários que dão buff por ficar parado um tempo, vendedores, segredos e o portão do boss escondido no mapa — você tem ~10 minutos pra achar o portão antes da onda final. Não é só sobreviver no lugar, é caçar o objetivo.
- **Absurdo como identidade**: low-poly PS1, humor meme, personagem esqueleto skatista jogando osso. Direção de arte barata e memorável vence gráfico caro.
- **Build caótica**: upgrades aleatórios com raridade (comum a lendário), sorte influencia a raridade; a run pode virar monstro ou desastre, e isso é parte da diversão.

## Mecânicas centrais

1. **Auto-ataque + horda**: armas disparam sozinhas em padrões próprios (espada limpa multidão, osso quica, aura é zona, cajado mira); inimigos nascem de todos os lados em escala crescente.
2. **XP e escolha de 3**: gemas de XP sobem o nível; cada nível oferece upgrades aleatórios de raridade variável — arma nova, tomo (stat: crítico, velocidade de ataque, sorte) ou item.
3. **Slots limitados**: 4 armas, 4 tomos e itens sem limite; slots extras são desbloqueio de meta-progressão, não de run.
4. **Personagens como builds iniciais**: 20 personagens desbloqueáveis, cada um com passiva e arma inicial que muda o estilo (velocidade que cresce e cai ao tomar dano, refletir dano, escudo orbital).
5. **Quests como bússola**: 240 quests internas dão objetivo pra cada run e destravam funções da loja (reroll, skip, banish, slots) e prata, a moeda de meta-progressão.
6. **Prata (meta-moeda)**: ganha em quests, potes prateados no mapa e tomo específico; compra personagens, itens e funções permanentes. Personagem exige cumprir a condição E pagar.
7. **Boss com relógio**: achar o portão, invocar o boss e matar antes da pressão final; mapas (Floresta, Deserto) com versões de tier maior após vencer.
8. **Segredos e interações bobas**: micro-ondas que clona item, tumbas profanáveis, boombox escondido em 3 lugares. Conteúdo de descoberta barata que vira história pra contar.

## Essência técnica

- **Engine**: Unity, dev solo (vedinad), desenvolvimento desde agosto de 2024, lançado em setembro de 2025.
- **Arte**: low-poly lo-fi estilo PS1 — permite centenas de inimigos na tela sem quebrar performance nem leitura.
- **Performance**: inimigos simples, poucos materiais, mapa procedural montado de peças; o orçamento vai pra quantidade de entidade e juice, não pra detalhe.
- **UI**: HUD mínimo (vida, XP, tempo), escolha de upgrade pausa e vira cerimônia; raridade por cor ensina sem texto.

## O que aproveitar nos jogos do Ginzu

- Auto-ataque com movimento como habilidade: perfeito pra web/celular, um dedo só, fricção zero.
- Objetivo escondido no mapa com relógio (portão do boss) em vez de só sobreviver: dá direção à run.
- Upgrade aleatório com raridade e sorte como stat: build diferente a cada run sem conteúdo novo.
- Quest interna como sistema de desbloqueio: função da loja (reroll/banish/slot) como recompensa de meta, não só número maior.
- Personagem = passiva + arma inicial: variedade barata de rejogabilidade.
- Low-poly/pixel com silhueta forte pra encher a tela de entidade sem lagar.
- Segredo bobo e barato (item clonável, túmulo profanável) que vira meme e marketing grátis.

## Cuidados (o que as reviews criticam)

- RNG pode arruinar a build; raridade sem pity frustra.
- Poucos mapas (2, com recolors de tier) — variedade de cenário é o ponto fraco.
- 3D complica a acessibilidade que fez o gênero: câmera e terreno precisam ser muito bem resolvidos.
- Humor meme envelhece rápido e não traduz pra todo público.

## Fontes

- Página oficial na Steam: https://store.steampowered.com/app/3405340/Megabonk?l=english
- Review PC Gamer: https://www.pcgamer.com/games/roguelike/megabonk-review/
- Review Lords of Gaming: https://lordsofgaming.net/2025/10/megabonk-review-a-bonk-tastic-3d-bullet-heaven/
- Visão geral: https://en.wikipedia.org/wiki/Megabonk
