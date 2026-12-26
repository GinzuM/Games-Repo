# Cookie Clicker — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-26. Análise a partir de fontes públicas (site oficial, página da Steam e análises de sistemas); nada aqui é cópia de arte, texto ou assets do jogo.

## O jogo em uma frase

Cookie Clicker (Orteil/DashNet, 2013, navegador) é o pai do idle/incremental: clicar num cookie gigante, comprar quem clica por você e ver o número crescer até o absurdo cósmico — a piada virou gênero.

## Pilar de design

- **A sensação é crescimento exponencial**: o produto não é cookie, é ver a ordem de grandeza mudar. Sempre a ~30 segundos da próxima compra.
- **Automação é a recompensa**: cada prédio substitui seu clique; o jogo é assistir seu próprio trabalho virar máquina.
- **Humor que escala com o número**: vovós viram culto, o jogo escorrega pro horror cósmico conforme a produção explode. A ficção acompanha a matemática.
- **Sem fim, sem derrota**: não há tela de vitória, só a próxima casa decimal. Progresso nunca é tirado, só convertido (prestige).

## Mecânicas centrais

1. **Clique → prédio → upgrade**: 20 tiers de prédios (cursor, vovó, fazenda, mina, fábrica, banco, templo... até portal e máquina do tempo), cada um produzindo cookies por segundo (CpS).
2. **Preço sobe 15% por unidade do mesmo tipo**: a curva clássica do gênero — comprar 10 custa ~4x as 10 anteriores, e a renda precisa acompanhar via upgrades.
3. **Upgrades que dobram**: centenas de upgrades, muitos dobrando a produção de um prédio inteiro; multiplicadores empilham e é aí que o número dispara.
4. **Golden cookies**: bônus temporário que aparece em lugar aleatório e some em segundos; é o motivo pra manter a aba visível e o clique ativo valer a pena.
5. **Prestige/ascensão**: resetar a run converte cookies da vida toda em heavenly chips e níveis de prestige (+1% permanente por nível), gastos numa árvore de upgrades que sobrevivem a todo reset. Custo do próximo nível cresce ao cubo.
6. **Conquistas como conteúdo**: 500+ conquistas que também dão bônus (leite) — meta de coleção que alimenta a economia.
7. **Sugar lumps**: recurso que leva ~24h pra amadurecer, sobe nível de prédio e destrava minigames (jardim, bolsa, panteão, grimório). É o relógio que traz o jogador de volta amanhã.
8. **Grandmapocalypse**: virada de tema jogável — vovós viram ameaça, golden cookies viram wrath cookies (ajudam ou atrapalham), wrinklers comem produção e devolvem mais ao estourar.
9. **Números com nome**: mil, milhão, bilhão... até nomes inventados pra 10^300. A escala vira linguagem e piada.

## Essência técnica

- **Tecnologia**: JavaScript puro numa página só, sem conta e sem login; save no navegador com exportação por código. Versão Steam adiciona cloud, mods via Workshop e música do C418.
- **Loop**: tick fixo de 30 passos/segundo com catch-up limitado (aba em segundo plano não quebra a conta nem gera infinito); renda recalculada só quando algo muda, não a cada frame.
- **Save**: texto compacto serializado; autosave periódico. Simples, portável, à prova de servidor fora do ar.
- **UI**: três colunas (cookie, notícias/centro, loja), ícone pequeno pra tudo, tooltip com a conta feita (custo, produção, tempo pra se pagar). A interface É o jogo.
- **Conteúdo como dado**: prédios, upgrades e conquistas são listas enormes e baratas de expandir; o jogo é atualizado há mais de uma década assim.

## O que aproveitar nos jogos do Ginzu

- Curva de preço +15% por unidade e upgrade que dobra: a matemática base de qualquer idle/economia web.
- Prestige que converte progresso em bônus permanente: reset sem sensação de perda (o Reino Infinito já flerta com isso via selos).
- Golden cookie = evento raro clicável que recompensa estar olhando; serve em qualquer jogo idle/roguelite.
- Sempre a 30 segundos da próxima coisa: calibrar custo pra próxima recompensa estar sempre perto.
- Conquista que paga bônus de verdade, não só troféu.
- Recurso de relógio real (sugar lump) pra retorno diário — usar com moderação e sem punir quem falta.
- Save local compacto + exportação: fricção zero, sem conta, perfeito pra web.
- Tema que muda com a escala: o mundo reagindo ao tamanho do seu império.

## Cuidados (o que as críticas apontam)

- Sem objetivo final, o fim de jogo vira só esperar número; minigame e prestige seguram, mas a repetição aparece.
- Otimização vira planilha: quem calcula CpS por cookie gasto joga outro jogo que quem clica por diversão.
- Relógio de 24h pode virar obrigação diária se mal dosado.
- Números gigantes perdem significado rápido; nome e formatação precisam acompanhar.

## Fontes

- Jogo oficial no navegador: https://orteil.dashnet.org/cookieclicker/
- Portal oficial: https://cookieclicker.com/
- Página na Steam: https://store.steampowered.com/app/1454400/Cookie_Clicker/
- Visão geral: https://en.wikipedia.org/wiki/Cookie_Clicker
- Análise de sistemas: https://teemo.dev/game-design/cookie-clicker/systems/game-overview/
