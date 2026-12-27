# Spiritfarer — referência técnica e de design

> Referência pedida pelo Ginzu em 2026-12-27 ("O spirifarer tbm"). Análise a partir de fontes públicas (entrevistas da Thunder Lotus, guias e análises de design); nada aqui é cópia de arte, texto ou assets do jogo.

## O jogo em uma frase

Spiritfarer (Thunder Lotus, 2020) é um jogo de gestão aconchegante sobre morrer: você é Stella, a nova barqueira dos mortos, que constrói um barco-cidade, navega entre ilhas, acolhe espíritos-passageiros, cozinha pra eles, abraça, resolve o que ficou pendente na vida deles — e quando estão prontos, leva cada um até o Everdoor e se despede para sempre.

## Pilar de design

- **Cuidado é o eixo de toda mecânica**: nas palavras do diretor criativo Nicolas Guérin, cuidar dos outros e cuidar de uma plantação são a mesma coisa. Não há combate, não há falha, não há relógio punitivo: o verbo central é cuidar, e todos os sistemas (cozinhar, construir casa, abraçar, navegar) são formas dele.
- **Morte tratada com carinho, não com medo**: o conceito nasceu da vontade de falar de morte e luto de um jeito aconchegante e honesto. Espírito é pessoa de verdade — vários inspirados em familiares da equipe — com forma animal e uma flor associada, no simbólico e no visual.
- **A despedida é o objetivo, não o castigo**: em quase todo jogo, perder personagem é punição. Aqui, completar o arco de alguém significa perdê-lo, e o jogo inteiro prepara emocionalmente pra isso ser bonito em vez de frustrante.
- **Gestão sem planilha**: recurso, construção e produção existem, mas sempre a serviço de uma pessoa: você planta linho pra fazer tecido, pra mobiliar a casa da Gwen, pra ela ficar bem. A cadeia de produção termina num rosto.
- **Ritmo de barco**: navegar leva tempo real, e esse tempo é preenchido cuidando do convés. A viagem não é tela de loading; é a parte do jogo onde a vida acontece.

## O loop central

1. **Encontrar** um espírito numa ilha e convidar pro barco (ele entrega um **Obol**, a moeda grega da travessia, que vira habilidade).
2. **Acolher**: construir a casa dele no convés, descobrir o que ele gosta de comer, conversar, abraçar.
3. **Cuidar**: cumprir os pedidos dele — que são a história dele disfarçada de quest (revisitar um lugar, comer um prato, terminar uma obra, rever alguém).
4. **Produzir** o que os pedidos pedem: plantar, pescar, minerar, tecer, fundir, cozinhar, navegar até a ilha certa.
5. **Despedir**: quando o arco fecha, ele pede pra ir ao Everdoor. Você navega até lá, rema com ele no barquinho, abraça pela última vez e ele vira constelação. A casa dele fica vazia no convés — e continua lá, como memória e como espaço.
6. **Repetir** com o próximo, com barco maior, habilidades novas e mar mais aberto, até a própria Stella estar pronta.

O truque estrutural: a quest de cada espírito é ao mesmo tempo tutorial de um sistema novo, portão de progressão (destrava ilha, prédio, habilidade) e capítulo de história. Nada é conteúdo solto.

## O barco: base que cresce em grade

- O barco começa como uma balsa de lixo e vira uma cidadezinha flutuante empilhada: casas dos espíritos, cozinha, campo, pomar, serraria, tear, fundição, triturador, galinheiro, curral, lounge e mais, posicionados numa **grade de construção** no convés, empilhando andares com escada.
- **Layout é gameplay**: você anda pelo barco pra usar cada estação, então cozinha perto do campo e da despensa economiza passo de verdade. Prédio alto vira plataforma pra coletar evento (água-viva, semente de fogo) deslizando no telhado.
- **Demolir devolve tudo**: rearranjar o barco não custa recurso. Experimentar layout é grátis — fricção zero pra reorganizar, igual ao crafting instantâneo do Stardew.
- **Upgrade de casco** no estaleiro do Albert (pago em Glims + material) aumenta espaço de construção e destrava mar novo: gelo, rocha, névoa. O tamanho da base e o tamanho do mundo crescem juntos.
- **Melhoria de prédio** (improvement) muda função e humor: fogão melhor cozinha mais rápido, casa decorada deixa o dono mais feliz. Upgrade visível no cenário, não só no número.
- A casa de quem partiu pode ficar, ser demolida ou virar outra coisa — decisão do jogador, com peso emocional embutido num botão de gestão.

## Navegação, mapa e ilhas

- Mapa do mar com ilhas nomeadas, cidades, estaleiro, santuário, comerciante viajante (Francis) e eventos. Você traça a rota na sala de mapa e o barco navega em tempo real; dá pra pescar da popa, cuidar do convés e conversar enquanto viaja.
- **Ilha é plataforma 2D lateral**: correr, pular, escalar, coletar madeira/minério/fruta, falar com morador, abrir baú. Sem combate: o desafio é alcance, não inimigo.
- **Portão por habilidade e por casco**: área alta pede pulo duplo, travessia pede glide, cabo pede tirolesa, mar de gelo pede quebra-gelo. O mapa abre em camadas, como metroidvania calmo.
- **Evento de mar** quebra a rotina de navegação: tempestade de água-viva (coleta pulando), tempestade com raio engarrafável, dragão de pedra pra minerar nas costas, cometa. Coleta como festa, não como grind — primo do evento do Forager.
- Noite existe: espírito dorme, loja fecha, e no começo o barco para; upgrade tardio permite navegar à noite. Ritmo dia/noite suave, sem punição.

## Minigames de coleta e produção

Cada estação tem um gesto próprio, curto e tátil — o trabalho manual é o jogo, não o pedágio:

- **Pesca**: da popa ou em ponto da ilha; fisgar e puxar no ritmo, peixe varia por região. Rende ingrediente, item de quest e até espírito escondido (Stanley nasce de uma semente pescada).
- **Jardinagem/campo**: plantar semente, regar, esperar crescer ouvindo a música da planta (tocar pra planta acelera — carinho como mecânica literal). Pomar dá fruta em árvore.
- **Serraria**: posicionar a tora e serrar no ponto certo pra render tábua sem desperdício; sobra vira serragem, que vira outro item. Nada se perde.
- **Tear**: passar o fio no ritmo, fibra vira fio, fio vira tecido. Cadeia longa: linho plantado → fibra → fio → tecido → roupa de cama da casa de alguém.
- **Fundição**: controlar a temperatura do forno no ponto certo pra virar lingote; passar do ponto queima. Minério da ilha vira metal de construção.
- **Triturador/prensa**: esmagar semente vira óleo, item vira pó. Cozinha e construção puxam daqui.
- **Corte/mineração na ilha**: machado em árvore, picareta em pedra, com ferramenta que melhora. Coleta simples, som gostoso, número subindo.
- **Cozinha**: ingrediente no fogão, timer, prato pronto; esquecer queima. Receita se descobre experimentando combinação e ouvindo dica de espírito.

A lição: minigame bom é gesto de 5–15 segundos com ponto certo, erro sem punição pesada e resultado que alimenta uma pessoa. Repetição vira ritual, não tarefa.

## Culinária e preferências

- Cada espírito tem **prato favorito, gostos e desgostos por categoria** (sobremesa, sopa, café da manhã, comida simples, estimulante...). Comer o favorito dá o maior bônus de humor; comer o que odeia derruba.
- Fome é necessidade recorrente: espírito faminto fica mal-humorado e pede comida. Cozinhar é manutenção de relacionamento, não só produção.
- Descobrir gosto é investigação social: conversa, dica e tentativa. Igual ao presente do Stardew, mas com fome fazendo o relógio andar.
- Receita descoberta entra no livro; completar o livro é meta de coleção. Prato também é item de quest e de memória (o prato que a mãe fazia, o doce da infância).

## Humor e necessidades dos passageiros

- **Humor em faixas** (infeliz → contente → feliz → extasiado) soma influências visíveis: comeu favorito (+), foi abraçado (+), casa completa e decorada (+), está faminto (−), brigou com outro espírito (−), ouviu música triste (−), precisa de um tempo sozinho (−).
- **Humor paga em ajuda**: espírito contente trabalha — Alice cozinha e tira prato queimado do forno, Atul faz tábua na serraria e colhe madeira, Astrid funde e pesca, Summer rega a plantação. Extasiado, toca música que melhora o humor dos outros. Automação via felicidade: cuidar bem é a forma de automatizar, o oposto do sprinkler comprado.
- **Espírito afeta espírito**: um implica com o outro, um toca flauta e acalma, outro bate martelo e irrita. O convés é um ecossistema social pequeno, com atrito e carinho emergindo da tabela de influências.
- Necessidade não é só fome: casa própria, decoração, conversa, abraço, um pedido pendente. O jogo ensina a ler a pessoa pelo ícone de humor e pela fala, não por barra.

## O abraço como mecânica

- Abraçar é botão, animação única por personagem e bônus de humor — e foi desenhado como centro do jogo desde cedo. A equipe iterou muito pra cada abraço mostrar a personalidade dos dois: quem aperta forte, quem reluta, quem derrete.
- Mecanicamente é simples (interagir perto, uma vez por dia por espírito rende o bônus), mas é o gesto que o jogador lembra. Prova de que mecânica memorável não precisa de sistema complexo: precisa de animação, som e contexto.
- O último abraço no Everdoor usa o mesmo botão do abraço diário. O jogo treina o gesto por dezenas de horas pra ele significar tudo na despedida.

## A despedida no Everdoor e o design emocional

- O Everdoor é uma ponte semicircular refletida na água, lugar de respiro e grandeza, nem assustador nem bobo — conceito do diretor de arte Jo Gauthier, inspirado em pontes históricas consideradas místicas.
- **Por que funciona mecanicamente**: (1) você escolhe a hora — o espírito pede, mas quem navega é você, então dá pra adiar e conviver mais; (2) a viagem até lá é longa de propósito, tempo de processar; (3) o barquinho final é a dois, sem o resto do convés; (4) a conversa final revisita o arco inteiro; (5) ele vira constelação no céu, presente pra sempre no mapa; (6) a casa vazia fica no barco. Perda com ritual, escolha e memorial.
- Nem toda despedida é igual: tem quem vá em paz, quem vá com medo, quem suma sem cerimônia. Variar o ritual impede ele de virar rotina — e a ausência de ritual, quando acontece, dói mais justamente pelo contraste.
- O fim do jogo espelha o loop: Stella também precisa ir, e o jogador faz por ela o que fez por todos. Estrutura que se fecha sozinha, sem chefe final.

## Progressão: habilidades, Obols e Glims

- **Obol**: cada espírito entrega um ao entrar; gasta em santuário pra aprender habilidade da Everlight — pulo duplo, glide (planar), tirolesa, impulso, quebra de obstáculo, ferramenta melhor. Progressão de movimento amarrada a pessoa: pra alcançar lugar novo, você precisou acolher alguém.
- **Glims** é a moeda do mundo: vende excedente pro Francis, compra semente, material e upgrade de casco. Economia simples, sem mercado dinâmico; dinheiro é meio, não placar.
- **Pedido como portão**: completar arco destrava ilha, prédio e o próximo espírito. A árvore de progressão é a lista de pessoas, não uma tela de talentos.
- Farewell Edition junta o jogo base e três atualizações gratuitas (Lily, Beverly, Jackie & Daria), com espíritos e ilhas novos no mesmo loop. Duração de referência da própria Thunder Lotus: umas 30 horas pra terminar, 50+ pra ver tudo.

## Arte, animação e tecnologia

- **Unity**, com arte em Photoshop e animação desenhada à mão no **Toon Boom Harmony**, integrada como sprite. Stella tem cerca de 100 animações (umas 25 de plataforma, resto minigame, expressão e cena); cada espírito tem o conjunto básico (andar, comer, dormir, abraçar) com movimento próprio pra ter individualidade.
- Animação cancelável: na maioria das ações o jogador pode interromper e agir, pra expressividade não virar espera. Beleza sem tirar o controle.
- Paleta quente, céu enorme, água refletindo, luz suave. O visual vende o tema antes de qualquer texto: é um jogo sobre morte que parece pôr do sol.
- Música como sistema emocional: tema por espírito, instrumento na conversa, silêncio e arranjo na despedida. Indicado a Excelência em Áudio no IGF junto do Grande Prêmio Seumas McNally.
- **Co-op local**: segundo jogador é Daffodil, o gato, na mesma tela (Remote Play Together no Steam). Companhia sem complexidade de rede — o gato ajuda nas tarefas e pode ser abraçado também.

## O que aproveitar nos jogos do Ginzu

- **Cuidado como verbo central**: em jogo aconchegante ou social (BuddyPoke), abraço, comida favorita e casa decorada valem mais que +10% de qualquer coisa. Gesto simples com animação boa vira a marca do jogo.
- **Automação via felicidade**: NPC contente que ajuda na produção é automação com rosto. No Reino Minado, camponês bem cuidado rendendo mais (ou guerreiro moral alta lutando melhor) seria a versão disso — sem quebrar a dedução.
- **Base que cresce em grade e demolir grátis**: rearranjar sem custo incentiva experimentar layout. Vale pro Reino Minado (mover construção?) e pra qualquer base futura.
- **Quest que é tutorial + portão + história ao mesmo tempo**: pedido de personagem ensinando sistema novo é o bundle do Stardew com rosto.
- **Minigame de gesto curto com ponto certo**: serrar, fundir, tecer — 5 a 15 segundos, erro leve, resultado útil. Modelo pra coleta manual gostosa em jogo web, com som e partícula no acerto.
- **Viagem como tempo de cuidar**: deslocamento que não é loading, é onde a rotina acontece. Em jogo de mapa, trajeto com tarefa leve vence teleporte seco.
- **Despedida com ritual e memorial**: encerrar arco de personagem/unidade com cerimônia, escolha de hora e marca permanente (constelação, casa vazia, mural) transforma perda em conquista. Serve pra fim de run, aposentadoria de herói, temporada que fecha.
- **Humor por influências legíveis**: lista de +/− visível (comeu bem, foi abraçado, está faminto) ensina o sistema sem tutorial. Ícone e fala em vez de barra.
- **Progressão amarrada a pessoa**: habilidade nova vindo de quem você acolheu, não de tela de talento. No Reino Minado, a Pesquisa já faz parecido com selo; amarrar nó a feito concreto (matou dragão, salvou casa) aproxima mais.
- **Animação cancelável e expressiva**: personagem fofo que não trava o jogador. Em pixel art, 2–3 frames de squash e um som bom fazem o papel.

## Cuidados (o que as críticas apontam)

- **Repetição manual até o fim**: plantar, regar, tecer e fundir continuam manuais por dezenas de horas; automação via espírito ajuda, mas quem quer otimizar sente o atrito — o oposto do Stardew, que aposenta a rotina.
- **Ritmo lento e vai-e-vem**: navegar entre ilha distante por um item só, sem teleporte generoso, testa a paciência de quem joga por objetivo.
- **Gestão rasa pra quem vem de simulação**: sem falha, sem economia profunda, sem otimização de verdade — é de propósito, mas não é jogo pra quem quer planilha.
- **Plataforma simples**: pulo e glide dividem botão e às vezes caem curtos; o movimento é charme, não precisão.
- **Peso emocional real**: luto, doença e despedida pegam de verdade; o jogo avisa, e nem todo dia é dia de jogar ele.

## Relação com as outras referências

- **Stardew Valley**: inspiração declarada de gestão aconchegante; Spiritfarer trocou fazenda por barco, estação por viagem e casamento por despedida.
- **Forager**: coleta fofa e produção em cadeia, mas Forager acelera e Spiritfarer desacelera — mesmo gesto, intenções opostas.
- **Hydroneer**: aposentar trabalho manual é o prêmio lá; aqui o trabalho manual é o carinho, e aposentar ele tiraria o sentido.
- **Reino Minado**: base em grade, produção em cadeia e unidade com moral são os pontos de contato; a dedução e a guerra são o que Spiritfarer deliberadamente não tem.

## Fontes

- Design, abraço, Everdoor e Unity/Toon Boom (entrevista com Nicolas Guérin): https://www.gamedeveloper.com/design/inside-the-thoughtful-design-of-thunder-lotus-i-spiritfarer-i-
- Animação desenhada à mão e integração com Unity: https://www.toonboom.com/thunder-lotus-games-on-animating-the-afterlife-in-spiritfarer
- Cuidado como eixo e origem dos espíritos: https://www.gamesradar.com/spiritfarer-takes-you-on-a-deeply-moving-journey-that-reminds-you-those-who-leave-us-are-never-really-gone/
- Barco, grade de construção, Obols e habilidades: https://www.deadgoodreviews.com/walkthroughs/spiritfarer-farewell-edition/
- Humor, gostos e ajuda por espírito: https://www.thegamer.com/spiritfarer-spirit-location-perks-likes-dislikes/
- Minigames, automação via humor e demolir devolvendo tudo: https://www.switchbladegaming.com/cozy-games/spiritfarer-guide/
- Página oficial (Farewell Edition, co-op Daffodil, duração): https://thunderlotus.itch.io/spiritfarer
- Análise acadêmica do luto e do Everdoor: https://d-nb.info/133022342X/34
