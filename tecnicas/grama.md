# Grama em jogo — como um campo vivo cabe no orçamento

> Origem: Short enviado pelo Ginzu em 29/12/2026, **“This is how grass works in video games”**, marcado com o jogo *Monkey Royale VR*: <https://youtube.com/shorts/24rqMYD0HMA>. A página pública acessível expôs título/descrição e o jogo marcado, mas não uma transcrição completa dos frames. Por isso este arquivo **não finge reproduzir cada fala do vídeo**: registra a ideia que ele dispara e verifica a técnica em fontes técnicas independentes.

## A ideia em uma frase

Grama convincente quase nunca é “milhões de objetos simulados”. É uma ilusão em camadas: pouca geometria repetida muitas vezes, movimento calculado no shader, detalhe só perto da câmera e interação só onde o jogador realmente está.

O erro caro é tratar cada tufo como entidade completa do jogo — objeto, física, colisão, animação e draw call próprios. O caminho certo é separar **aparência**, **movimento** e **interação**, pagando cada um no nível mais barato que ainda lê bem na tela.

## As quatro camadas

### 1. Silhueta: card cruzado ou lâmina geométrica

Duas famílias dominam:

- **Alpha card / cruz de planos:** um ou dois planos cruzados com textura de várias lâminas e recorte por alpha. Um quad de 2 triângulos finge 10–20 lâminas. É barato em geometria e combina com PS1/low-poly, mas pode parecer papelão de cima, cintilar nas bordas e custar caro em overdraw quando muitos cards transparentes se sobrepõem.
- **Lâmina geométrica instanciada:** uma fita estreita e afunilada, frequentemente com poucos triângulos, repetida por instancing. Evita muito alpha/discard e lê melhor de vários ângulos, mas exige shader/instancing bem montados e orçamento de vértices.

Regra prática: perto da câmera e com câmera livre, lâmina geométrica tende a vencer. Longe, em câmera fixa ou em estilo retrô, card cruzado bem texturizado pode ser suficiente — e às vezes é exatamente a estética desejada.

### 2. Repetição: instancing, chunk e culling

A mesma geometria é desenhada milhares de vezes mudando só posição, rotação, escala, cor e uma semente por instância. Isso troca milhares de draw calls por uma ou poucas chamadas por chunk/material.

O campo deve ser dividido em **chunks** para:

- descartar o que está fora do frustum;
- trocar densidade por distância (LOD);
- não atualizar nem enviar o mapa inteiro quando só um pedaço muda;
- limitar o custo no celular sem apagar o campo inteiro.

Longe da câmera, a grama pode virar textura do chão, cor média, impostor ou simplesmente sumir dentro da névoa. O jogador percebe ausência de silhueta perto; longe, percebe principalmente cor e contraste.

### 3. Vento: matemática no vertex shader, não física

O balanço clássico é uma onda senoidal/noise viajando pelo mundo. Cada lâmina usa sua posição para pegar uma fase diferente, então vizinhas não balançam todas iguais e o vento parece atravessar o campo.

Detalhe que separa grama viva de espiga flutuante: o deslocamento cresce com a altura. Se `t` vai de 0 na raiz a 1 na ponta, usar algo como `t²` mantém a base presa ao chão, resiste no meio e deixa a ponta curvar. Deslocar todos os vértices igual faz a lâmina deslizar; deslocar linearmente faz ela tombar como palito rígido.

Também ajuda:

- escurecer a raiz e clarear a ponta;
- tingir a grama com a cor do solo local;
- variar cor/altura por tufo com hash determinístico;
- usar o mesmo campo de vento para grama, arbusto, árvore, partícula e som, para o mundo parecer obedecer a um clima só.

### 4. Interação: posição do jogador ou mapa de dobra

Para um personagem, o shader pode receber a posição dele e empurrar para longe só as lâminas dentro de um raio. É a versão barata e resolve a maioria dos casos.

Para vários personagens, veículos e explosões, usa-se um **interaction/bend map**: uma textura vista de cima ao redor da câmera onde cada agente pinta uma mancha suave com direção e força. A grama lê essa textura no vertex shader e dobra. Em vez de apagar o mapa a cada frame, ele pode desvanecer aos poucos; assim a trilha permanece por um instante e a grama “levanta” gradualmente.

Isso continua não sendo física por lâmina. É um campo de influência compartilhado — exatamente o tipo de mentira boa que otimização de jogo procura.

## Receita enxuta para web/celular

1. Comece com **um tufo** bem desenhado, não com um campo.
2. Repita com instancing ou, em 2D, desenhe a partir de atlas/cache.
3. Agrupe por chunk/tile e só desenhe o visível.
4. Vento no shader ou pré-calculado; nada de `requestAnimationFrame` atualizando objeto por tufo na CPU.
5. Interação só num raio pequeno ao redor de personagens relevantes.
6. Tenha três densidades: perto, médio e longe. Meça no aparelho alvo, na cena cheia.
7. Se o custo estourar, corte primeiro densidade distante, sombra e alpha sobreposto — não a silhueta perto do jogador.

## Aplicação nos projetos do Ginzu

### Reino Minado

Aqui a grama não precisa ser 3D nem simulada. O ganho está em **vida sem poluir a leitura da grade**:

- tufos pequenos e flores como decoração determinística por tile, desenhados do cache/atlas;
- balanço sutil só fora das casas jogáveis ou nas bordas do platô, para nunca esconder número, bandeira ou inimigo;
- unidades passando podem achatar/abrir tufos decorativos próximos, com retorno gradual, desde que isso não vire informação falsa de gameplay;
- densidade por zoom: perto aparece tufo; longe vira textura/variação de cor do tile.

A regra do Reino continua mandando: dedução legível primeiro. Grama que cobre número é enfeite caro demais, mesmo se custar zero FPS.

### Quartinho do Ginzu / Room / mini-me

Num quarto fechado, campo de grama não entra; a técnica entra na **plantinha, no vaso e numa eventual varanda/janela**:

- folhas como cards cruzados ou lâminas low-poly instanciadas;
- balanço mínimo por shader/tempo, sem física;
- interação só quando o boneco rega ou encosta;
- sombra falsa/gradiente na base em vez de sombra dinâmica cara.

Isso dá vida ao objeto sem transformar um enfeite em sistema.

### BuddyPoke e um futuro 3D web

Se houver arena/cenário externo, usar chunks instanciados com LOD por distância e vento compartilhado. Em multiplayer, a dobra da grama deve ser efeito local/visual; não sincronizar cada tufo pela rede. Sincroniza-se posição do personagem, e cada cliente calcula a própria dobra.

## Armadilhas

- **Alpha demais:** geometria barata pode sair cara em pixel/overdraw, principalmente em tela de celular com DPR alto.
- **Densidade uniforme:** campo inteiro com o mesmo detalhe desperdiça orçamento onde ninguém olha.
- **Vento sincronizado:** todas as lâminas na mesma fase viram coreografia, não natureza.
- **Raiz solta:** deslocar a base quebra a ilusão na hora.
- **Interação global:** simular o mapa inteiro para um personagem é pagar preço de mundo aberto numa cena pequena.
- **Beleza que esconde gameplay:** em jogo de grade/leitura, vegetação nunca pode competir com número, ícone ou ameaça.

## Fontes e verificação

- Short enviado: <https://youtube.com/shorts/24rqMYD0HMA> — descrição pública: “This is how grass works in video games”; jogo marcado: *Monkey Royale VR*.
- Explicação de interação/folhagem: <https://breakender.com/post/interactive-foliage-bending>
- Cards, instancing, vento e LOD: <https://tigerabrodi.blog/grass-in-ghost-of-tsushima>
- Estudo prático de técnicas de grama: <https://github.com/lynxnathan/grass-study/blob/HEAD/docs/STUDIES.md>
- Implementação web com cards, raiz escura e vento ponderado: <https://vault80.com/blog/fluffy-grass/>

Verificado em 29/12/2026. A limitação de acesso ao conteúdo frame a frame do Short está registrada acima; as técnicas documentadas foram conferidas nas fontes técnicas, não atribuídas ao vídeo sem prova.
