# Hydroneer — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-26. Análise a partir de fontes públicas (wiki da comunidade, guias e reviews); nada aqui é cópia de arte, texto ou assets do jogo.

## O jogo em uma frase

Hydroneer (Foulball Hangover, 2020, Unreal Engine 4) é mineração física em primeira pessoa: cavar terra na mão, lavar na água, vender o minério e reinvestir até a operação virar uma fábrica movida a água que você mesmo montou peça por peça.

## Pilar de design

- **Trabalho manual vira automação**: o começo é lento e braçal de propósito; cada máquina comprada aposenta uma tarefa que você odiava fazer. A recompensa é ver a linha rodar sozinha.
- **Tudo é objeto físico**: sem inventário — ferramenta, balde, minério e moeda existem no mundo, pegam-se com a mão e caem no chão. O recurso é coisa, não número.
- **Água é a energia**: cano, pressão e qualidade da água decidem se a linha funciona; infraestrutura é o puzzle.
- **Sandbox sem campanha**: progresso é a sua operação crescer; o objetivo é o que você inventar (expandir, otimizar, decorar).

## Mecânicas centrais

1. **Loop braçal inicial**: pá enche balde de terra, água lava, escova revela minério e gema, vende, repete. Lento o bastante pra você sonhar com a primeira máquina.
2. **Terreno voxel escavável**: cavar poço, túnel e trincheira de verdade; profundidade tem tiers — quanto mais fundo, minério melhor, e ferramenta/máquina de tier baixo não alcança.
3. **Linha de produção modular**: broca cava, colheitadeira processa a terra, esteira transporta, separador classifica, fundição vira barra, bigorna vira item valioso (arma, joia, peça de máquina). Cada etapa agrega valor ao mesmo material.
4. **Pressão e qualidade da água**: cano longo perde pressão (máquina lenta), água suja danifica máquina; filtro (5 hooks = 100% de qualidade) e tanque de pressão são decisões de layout, não só compra.
5. **Hooks como modificador**: peças acopláveis em cano e esteira (filtro, válvula, cortador de gema, contador lógico, atraso) — sistema combinável estilo "linguagem + modificadores".
6. **Economia de reinvestimento**: minério cru é o mais barato; fundir e forjar multiplica o valor. Lucro compra terra nova, máquina melhor e tier mais fundo.
7. **Crafting da própria máquina**: forjar peças e montar broca/colheitadeira em vez de comprar pronta — a fábrica constrói a fábrica.
8. **Sistemas laterais**: fazenda, pesca, culinária, veículo, NPCs e expansão vulcânica (Journey to Volcalidus) como conteúdo de sandbox longo.

## Essência técnica

- **Engine**: Unreal Engine 4, física como base — objeto com massa, colisão e empilhamento é o jogo, não enfeite.
- **Arte**: low-poly limpo e colorido, leitura fácil de peça e minério; charme vem do sistema funcionando, não do detalhe.
- **Performance**: muita entidade física é o gargalo clássico; item parado precisa dormir e linha grande pede otimização de simulação.
- **UI mínima**: quase nada de menu — interagir é apontar e pegar; loja é lugar físico no mundo.

## O que aproveitar nos jogos do Ginzu

- Começo braçal que a automação aposenta: escavar na mão → camponês → máquina. O jogador sente cada upgrade no corpo.
- Cadeia de valor: matéria crua → processada → item final, cada etapa com prédio próprio (veio → forja → equipamento).
- Infraestrutura como puzzle: pressão/qualidade viram, em 2D, alcance de água/energia, adjacência e caminho de esteira no mapa.
- Profundidade como tier: cavar mais fundo = recurso melhor e risco maior; combina com mapa que abre por camadas.
- Peça modificadora acoplável (hook) em prédio: upgrade que muda comportamento da linha, não só +10%.
- Recurso visível no mundo (item voando, pilha crescendo) em vez de só contador subindo.
- Loja como lugar/conteúdo do mapa, não só menu.

## Cuidados (o que as reviews criticam)

- Controles físicos desajeitados: pegar e soltar item erra o lugar e irrita; física sem precisão vira atrito.
- Começo lento demais pra alguns; curva de aprendizado íngreme e pouca documentação interna.
- Performance sofre com operação gigante e muito objeto físico solto.
- Sem objetivo claro, quem precisa de meta se perde no sandbox.

## Fontes

- Wiki da comunidade: https://hydroneer.wiki/en
- Guia de automação (TechRaptor): https://techraptor.net/gaming/guides/hydroneer-automation-guide
- Visão geral: https://en.wikipedia.org/wiki/Hydroneer
