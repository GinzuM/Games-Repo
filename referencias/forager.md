# Forager — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-25: ele ama Forager (mecânicas, idle/mining, abrir terrenos, itens e estilo de arte) e quer o jogo como referência técnica no Games-Repo. Análise a partir de fontes públicas (entrevistas do criador, wiki, reviews); nada aqui é cópia de arte, texto ou assets do jogo.

## O jogo em uma frase

Forager (HopFrog, Mariano Cavallero, GameMaker Studio, 2019) é um idle que você não quer deixar idle: coletar, craftar, construir, comprar terra nova e repetir, com progressão constante e quase nenhum atrito. Inspirado em Stardew Valley, Zelda e Minecraft.

## Pilar de design (palavras do criador)

- "The idle game that you don't want to let sit idle": repetição monótona na medida certa, porque descobrir como automatizar o que era chato é recompensador; e bem quando o tédio chega, algo novo aparece (puzzle, NPC, upgrade).
- Progressão por itens, não por números: "+10% de mineração" é chato; uma picareta nova que faz pedra explodir é divertido. Upgrade bom muda o comportamento, não só a estatística.
- Múltiplas metas alcançáveis ao mesmo tempo + sistemas novos abrindo aos poucos = retenção.

## Mecânicas centrais

1. **Loop de conversão constante**: tudo que você faz (coletar, craftar, matar) dá XP e alimenta outro sistema. Recurso parado é progresso parado.
2. **Comprar terra = comprar conteúdo**: mundo em grade 7x7, 49 ilhas, 5 biomas (grama no centro, deserto, inverno, cemitério, fogo). Cada terra nova custa mais moedas e traz bioma, recurso, inimigo, puzzle, NPC ou segredo novos. Expandir motiva pela aventura, não só pelo poder.
3. **Biomas com identidade**: cada bioma tem recursos, inimigos e visual próprios; a posição dos biomas é fixa, a ordem das ilhas dentro deles é sorteada por partida (semi-procedural).
4. **Recursos renascem rápido**: árvore/pedra/planta voltam em segundos; o mapa fica cheio de coisas pra coletar, e a abundância cresce com o nível para o grind não travar.
5. **Árvore de habilidades em grade**: 4 caminhos (Indústria, Economia, Coleta, Magia), desbloqueio só pelo vizinho já comprado; cada nó abre receita, estrutura ou sistema novo, não só bônus.
6. **Crafting em cadeia**: fornalha → tijolo/lingote → forja → ferramenta/estrutura melhor → material novo. Ferramentas têm tiers com materiais de biomas diferentes.
7. **Automação como recompensa**: mining rods que mineram sozinhas, droids que coletam, itens craftados que se coletam, bancos que geram moeda (e se bufam adjacentes), mercado com estoque rotativo, farol/balista/usina com área de efeito. O objetivo vira montar uma rede de produção.
8. **Adjacência importa**: banco perto de banco rende mais; estruturas de área pedem espaço planejado. Posicionamento é decisão.
9. **Metas de coleção**: museu com 8 pacotes (coleta, mineração, construção, fazenda, culinária, alquimia, armadilhas, arqueologia), feats/conquistas, 49 baús grandes. Sempre há uma lista pra completar.
10. **Conteúdo escondido por terra**: puzzles (pilares, galáxias, relógio, lights out), NPCs com fetch quests engraçadas, obeliscos de bônus temporário, santuários, 4 dungeons com boss e item único, salas secretas.
11. **Energia/vida leves**: comer para manter energia; morrer devolve você ao lugar sem punição pesada. Fricção mínima, ameaça baixa.
12. **Sem tutorial**: a primeira instrução é abrir o menu e fazer uma fornalha; o resto se aprende pelas listas de receitas, árvore e terras. Interface familiar dispensa explicação.

## Essência técnica

- **Engine**: GameMaker Studio 2, escolhido pela velocidade de iteração; projeto majoritariamente solo, nascido em game jam, ~2,5 anos de desenvolvimento.
- **Arte**: pixel art simples, fofa e colorida, silhuetas legíveis, cada bioma com paleta e recursos próprios; charme vem de cor e movimento, não de detalhe.
- **Game feel/juice**: toda ação responde com partícula, som, número, shake e squash; coletar é satisfatório no ato (plin, item voando, contador subindo). Som de mineração pensado para não irritar após horas; variação e camadas.
- **Performance**: mundo denso de objetos renascendo exige pooling e atualização só do que importa; telas de menu/dungeon eram ponto fraco de loading nas versões de console.
- **Estrutura de dados**: grade de terras com conteúdo semi-procedural por bioma; sistemas orientados a listas (receitas, habilidades, pacotes do museu) fáceis de expandir.

## O que aproveitar nos jogos do Ginzu

- Upgrade que muda comportamento (picareta que explode) em vez de +10%.
- Expandir o mapa revelando conteúdo/segredo, não só espaço.
- Várias metas simultâneas visíveis (meta da árvore, coleção, conquista) para nunca faltar "só mais um".
- Automação como prêmio do grind: fila de escavação, droid/mining rod equivalentes, coleta automática.
- Adjacência como decisão de posicionamento (moinho/fazenda, ferraria/quartel, banco/banco).
- Recurso que renasce e abundância que acompanha o progresso.
- Juice em camadas com hierarquia e opção de reduzir.
- Pixel art legível em tamanho pequeno, paleta por bioma.

## Cuidados (o que as reviews criticam)

- Loop pode ficar repetitivo e poluído no fim (segurar botão e esperar timer).
- Combate e IA simples; dungeons rasas.
- Som repetitivo em massa pode irritar; variar pitch e limitar simultâneos.
- Loading/soft-lock em menus nas versões de console: testar telas pesadas no aparelho real.

## Fontes

- Entrevista com o criador (Game Developer): https://www.gamedeveloper.com/design/when-grinding-is-fun-i-forager-i-s-compelling-approach-to-idle-game-design
- GameMaker Awards 2020: https://gamemaker.io/en/blog/forager-wins-best-game-award
- Visão geral: https://www.wikiwand.com/en/articles/Forager_(video_game)
