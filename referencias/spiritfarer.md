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

## Design visual e estética: como a animação é feita

Pedido do Ginzu em 2026-12-27: "coloca sobre os designs tbm tipo estética como são feitos os sprites e modelos de tudo". Se o Stardew é a referência de pixel art legível, o Spiritfarer é a referência oposta e complementar: **desenho animado pintado à mão**, onde o visual carrega a emoção que o sistema não escreve.

### Direção de arte: Ghibli encontra animação ocidental clássica

- A Thunder Lotus nasceu de gente de animação 2D (Jotun e Sundered já eram desenhados à mão). A diretora de arte **Jo-Annie Gauthier** buscou um estilo simples mas não simplório, "suave pros olhos, com um toque de nostalgia melancólica": cruzamento de animação japonesa clássica (Studio Ghibli, principalmente A Viagem de Chihiro) com animação ocidental clássica, com um tempero próprio — caprichoso, clássico e mundano ao mesmo tempo.
- **Paleta quente contra tema frio**: jogo sobre morte pintado de âmbar, rosa de entardecer, azul brilhante e pastel. A cor faz o trabalho emocional antes de qualquer texto: é um jogo sobre morrer que parece pôr do sol. Contra o Sundered (escuro), o Spiritfarer clareou a paleta de propósito pra ficar aconchegante.
- **Cenário pintado, não tile**: fundo em camadas com textura de aquarela/pincelada visível sobre cor chapada, céu enorme, água refletindo, ilhas com identidade própria (vila de inspiração asiática, cidadezinha com ar parisiense, caverna de mineração escura). Nada de grade no cenário — a grade só existe onde o jogador constrói (o convés).

### Personagem: silhueta animal + flor + cor-assinatura

- Cada espírito tem **forma animal que entrega a personalidade** antes da primeira fala: Gwen a cerva elegante e quieta, Atul o sapo expansivo e alegre, Alice a ouriço meiga e reservada. Antes de entrar no barco eles são figuras retangulares sem rosto; ao serem acolhidos, ganham a forma animal — a transformação visual é o "agora você é alguém pra mim".
- Além do animal, cada espírito é associado a uma **flor**, no simbólico e no visual, e a uma **paleta própria** que colore roupa, casa e objetos dele. Dá pra reconhecer quem é quem de longe, no convés cheio, só por silhueta e cor — o mesmo princípio do morador do Stardew em 16×32, executado em desenho grande.
- **Stella** foi desenhada pra ser lida em movimento: chapéu grande em forma de estrela, cachecol que voa atrás em todo pulo (animação secundária constante), silhueta pequena e ágil contra espíritos grandes. **Daffodil**, o gato, é o alívio cômico animado: planar vira balão esvaziando com som de balão.
- O equilíbrio que a equipe persegue no design de personagem, nas palavras do diretor criativo: simplicidade, estilo, personalidade e impacto emocional ao mesmo tempo — sem um comer o outro.

### Animação: quadro a quadro + cut-out, no Toon Boom Harmony

- Pipeline: **Photoshop** pra arte e **Toon Boom Harmony** pra animação, misturando **frame a frame** (desenho novo a cada quadro, nos momentos expressivos) com **cut-out** (peças recortadas movidas por rig, no movimento repetitivo). É a mistura que permite abraço desenhado com carinho e andar econômico no mesmo jogo.
- **Stella tem ~100 animações**: umas 25 de plataforma (contando transições) e o resto é minigame, expressão de diálogo e animação sob medida pra momento específico. Cada espírito tem o conjunto básico (andar, interagir, comer, dormir, abraçar) **com movimento individualizado** — o mesmo verbo, executado com a personalidade de cada um. O abraço é o exemplo máximo: Atul aperta como urso, Stanley se joga, Alice se apoia.
- **Animação cancelável**: na maioria das ações, assim que a leitura foi comunicada, o jogador pode interromper e agir. Expressividade sem tirar o controle — beleza que não vira espera. Como sprite 2D não mistura proceduralmente igual a 3D, a equipe desenha **transições** só onde a troca de clipe ficaria feia e onde o clipe importa.
- **Animação secundária em tudo**: cabelo, roupa, cachecol e acessório continuam se movendo depois que o corpo para (follow-through), com antecipação antes do gesto grande. É o que faz o desenho parecer vivo em vez de boneco deslizando.
- Integração com a **Unity**: nos primeiros jogos da Thunder Lotus, plugin TK2D empacotava os frames em sprite sheets; no Spiritfarer o sistema é próprio, mas o princípio é o mesmo — exportar imagem do Harmony e empacotar em **folhas grandes de sprite**, exportando junto dados de **ordem de profundidade (z) das camadas** e **pontos de encaixe** (attach points) pra mão/objeto casarem. Foi o primeiro jogo do estúdio com **artista técnico dedicado** (David Bergamin), cuidando de iluminação e efeitos dinâmicos direto no motor.

### Luz, atmosfera e o barco-diorama

- **Iluminação é o sistema de clima emocional**: amanhecer, meio-dia dourado, entardecer âmbar/rosa, noite violeta, eclipse, tempestade. A equipe trata luz e equilíbrio de cor como o que faz o jogador querer ficar naquele lugar — e como relógio: é a luz que conta a passagem do tempo na vastidão do mar, onde não há referência de distância.
- **Natureza crível, resto fantástico**: água, névoa, chuva, vento, nascer e pôr do sol são desenhados pra parecer memória de lugar real; o sobrenatural fica no barco, nos espíritos e no Everdoor. Misturar mundano (regar, cozinhar, pescar) com fantasia ancora o sonho.
- **O barco é um diorama em corte**: cada prédio é uma casinha de boneca sem teto e sem a quarta parede, então a estação de produção se lê de relance — matéria-prima de um lado, máquina no meio, produto do outro. **A sala é o menu**: não abre tela de crafting, você entra no cômodo. Conforme o jogador empilha andares, a silhueta do barco cresce contra o céu e vira a tela de status do progresso.
- **Parallax suave** em céu, mar e ilhas distantes cria profundidade sem 3D; partículas (pétala, vaga-lume, cometa, água-viva) são o juice atmosférico, sempre a serviço do clima, nunca de número.

### Interface mínima: fita, bolha e mapa de papel

- HUD quase inexistente durante o jogo: o barco é a tela de status. O que aparece são **fitas** no canto — pedido novo em fita dourada/verde-azulada com medalhão de "!", coleta acumulando em fitas na borda esquerda (glims, item ×2) sem pausar nem cobrir o centro. Notificação que não rouba a cena.
- **Diálogo em bolha de papel creme**, uma linha por vez, com aba de avançar. No Everdoor, o mesmo componente ganha **dourado** nos detalhes — a cor do sagrado no jogo — e só essa troca de cor diz que a conversa é de outra natureza. Nenhuma tela especial de despedida: o ritual é o cenário, não a UI.
- **Mapa é carta náutica de pergaminho**: costa em linha pontilhada, região não navegada sob nuvem cinza de aquarela, destino brilhando como farol dourado, barco como bandeirinha. A informação é desenhada no papel em vez de listada em painel — subtração como design de interface.

### O que pegar sem tentar copiar o orçamento

O Spiritfarer custou uma equipe de animadores profissionais por anos; o Reino Minado e o BuddyPoke rodam no celular do Ginzu. O que transfere não é a quantidade de desenho, é o princípio:

1. **Silhueta + uma cor-assinatura + um símbolo por personagem** (animal, flor, chapéu): reconhecimento instantâneo em qualquer tamanho, inclusive pixel pequeno.
2. **Idle vivo barato**: respiração de 2 frames ou escala sutil (sobe-desce 1px), piscada ocasional, acessório com atraso (cachecol, pluma do elmo, chapéu). Personagem parado que respira parece vivo; parado duro parece ícone.
3. **Um gesto-assinatura animado com capricho** (abraço lá; comemorar, acenar, bater ferramenta aqui) vale mais que dez animações medianas. Invista frame onde o jogador sente, economize onde ele só passa.
4. **Animação cancelável e transição só onde importa**: nunca travar o jogador numa animação bonita; cortar seco no resto.
5. **Luz como camada de cor sobre tudo**: véu âmbar no entardecer, violeta à noite, brilho pontual em janela/lanterna — atmosfera de jogo pintado com um retângulo translúcido e gradiente, sem redesenhar sprite.
6. **Parallax de 2–3 camadas** (céu, longe, perto) em tela de menu, mapa ou fundo de fase: profundidade de diorama com custo quase zero.
7. **Sala é o menu**: mostrar a estação/prédio em corte com matéria-prima e produto visíveis dispensa painel — no Reino Minado, o bottom sheet com sprite grande já caminha pra isso.
8. **UI em fita que não pausa**: aviso no canto, coleta acumulando na borda, diálogo em bolha de papel. Número só aparece quando muda.
9. **Paleta quente pro tema pesado** (e vice-versa): contraste entre cor e assunto é o que faz o aconchego do Spiritfarer — e pode fazer o Reino Minado parecer fazenda mesmo com dragão.
10. **Juice suave, não explosivo**: partícula lenta (pétala, poeira dourada, brilho), squash leve, som macio. Nem todo jogo pede o "plin plin" do Forager; gesto de cuidado pede outro ritmo.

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

## Narrativa, missões e mundo

Pedido do Ginzu em 2026-12-27: "coloca detalhes sobre narrativa, construção de missões, construção de mundo, construção de narrativa, descrição da história dentro do jogo tbm (de todos)". Se o Stardew conta história pela rotina, o Spiritfarer conta pela despedida: cada missão é um capítulo da vida de alguém, e completar o capítulo significa perder a pessoa. **Aviso: esta seção tem spoiler do final, inclusive da Stella — ler depois de jogar, ou sabendo que vai estragar a surpresa.**

### A história dentro do jogo (spoiler)

- **Premissa**: Stella e o gato Daffodil encontram **Charon**, o barqueiro mitológico dos mortos, que está se aposentando. Ele entrega a ela a **Everlight** (ferramenta-luz que vira remo, martelo, luva de forno, tudo) e o cargo de Spiritfarer: navegar o mar entre a vida e a morte, encontrar espíritos que ainda não conseguem partir, cuidar deles no barco e, quando estiverem prontos, levá-los ao **Everdoor**, a porta por onde se atravessa de vez. O primeiro ato do jogo é Stella remando o próprio Charon até a porta — o tutorial já é uma despedida.
- **O arco de cada passageiro**: cada espírito entra no barco em forma animal (Gwen a cerva, Atul o sapo, Alice a ouriço, Summer a cobra...), entrega um Obol, ganha uma casa no convés e uma sequência de pedidos que revelam quem ele foi: revisitar a casa da infância, comer o prato de um amor perdido, terminar uma obra, encarar um medo. Quando o assunto pendente se resolve — ou quando a pessoa aceita que não se resolve —, ela pede pra ir ao Everdoor. Você rema com ela no barquinho, conversa uma última vez, abraça, e ela vira **constelação** no céu e deixa uma **flor de espírito** na casa vazia. Nem toda saída é cerimônia: há quem suma sem avisar (o Atul desaparece depois de um jantar, como sumiu em vida), quem vá com medo, quem vá aliviado. Variar o ritual é o que impede a despedida de virar rotina.
- **O arco da Stella (o spoiler grande)**: conforme os espíritos partem, Stella passa a encontrar **Hades** em forma de coruja gigante, que mostra fragmentos da vida dela e questiona se cuidar dos outros é generosidade ou fuga. A verdade que o jogo revela aos poucos: Stella foi **enfermeira de cuidados paliativos** — cuidou de pacientes terminais a vida inteira, e os passageiros do barco são pessoas que ela conheceu e acompanhou até a morte (parentes, amigos, pacientes). Agora ela mesma está terminal, inconsciente num leito de hospital, e o mar inteiro é a travessia dela: as borboletas que se juntam no barco formam a voz da irmã, **Lily**, falando com ela à beira da cama. Cada espírito que ela ajuda a partir é um assunto que ela precisava fechar pra conseguir partir também.
- **Final**: depois do último passageiro, Hades diz que chegou a hora dela. Stella navega até o Everdoor com o Daffodil, abraça o gato e atravessa — virando constelação como todos que ela levou. Não há chefe, escolha moral nem final alternativo: há um único final, e o jogador pode adiá-lo o quanto quiser simplesmente não navegando até lá (o jogo sabe disso e deixa os espíritos prontos esperando, repetindo o pedido — a recusa de despedir também é jogável). Edições e atualizações (Lily, Beverly, Jackie & Daria) adicionam passageiros ao mesmo arco, sem mudar o destino da Stella.

### Construção de narrativa: como a história é contada

- **Sem narrador, protagonista quase silenciosa**: Stella não tem dublagem e fala pouco — o jogador escolhe respostas curtas em alguns diálogos, mas quem conta são os passageiros. A posição dela é a do cuidador: presente, ouvindo, fazendo. Isso coloca o jogador no papel de quem acompanha, não de quem protagoniza — e é por isso o final funciona: a história era dela o tempo todo, contada pelos outros.
- **Diálogo em bolha de papel, uma linha por vez**: conversa é texto curto com animação e som de "voz" instrumental, sem árvore ramificada de verdade. A profundidade vem do acúmulo: falas de rotina (fome, humor, abraço) misturadas com as conversas de pedido, que vão soltando o passado em doses. Você conhece a pessoa convivendo, não num despejo de lore.
- **A missão é a cutscene**: em vez de separar "parte jogável" e "parte de história", o pedido do espírito obriga a ação que encena a memória — navegar até a mansão, cozinhar o prato, construir a casa, tocar música pra planta. A história avança porque você fez a coisa, com as mãos, no ritmo do barco.
- **Narrativa ambiental e simbólica**: cada ilha é um pedaço de memória (vila de inspiração europeia, cidade japonesa, distrito industrial, picos de névoa cinzenta), cada espírito tem animal + flor + cor que resumem quem ele é, a casa vazia continua no convés, a constelação fica no céu do mapa. O cenário guarda o que o texto não diz. Segundo o artbook oficial, citado em análises do final, "o mundo se molda pra cada pessoa que faz a travessia" — ou seja, a geografia é a biografia da Stella, não um lugar objetivo com lore fechada.
- **Silêncio e ritual como linguagem**: a remada final até o Everdoor é longa, sem HUD, com a conversa acontecendo aos poucos e o abraço no mesmo botão do abraço diário. O jogo treina um gesto por dezenas de horas pra ele carregar o clímax sem uma palavra a mais. Hades e Lily funcionam como moldura: um confronta, a outra consola — os dois lados do luto falando com a Stella entre um passageiro e outro.
- **Estrutura: episódica e semi-linear, com rotina cíclica por dentro**. Os arcos dos espíritos se sobrepõem (vários passageiros ao mesmo tempo, pedidos em paralelo), mas o acesso a regiões, habilidades e próximos espíritos é portado em ordem desenhada — é uma história com começo, meio e fim, disfarçada de gestão aberta. Por dentro, o ciclo dia/noite de cuidar (alimentar, abraçar, dormir) é a rotina que cria apego; a narrativa usa a repetição como cola emocional, o oposto de filler.

### Construção de missões

- **Pedido (request) de passageiro é a unidade de missão**: cada espírito tem uma cadeia própria de pedidos encadeados, apresentados por conversa e marcados por uma **fita com "!"** no canto da tela (sem pausar o jogo). A lista de objetivos fica no menu, e destino conhecido aparece marcado no mapa náutico. Não há seta na tela nem cronômetro: o rastreamento é discreto porque a pressa não combina com o tema.
- **Tipos de pedido, sempre com rosto**: construir e mobiliar a casa da pessoa; melhorar uma estação do barco (tear, cozinha, serraria) porque ela precisa; cozinhar um prato específico; navegar até um lugar da memória dela e conversar lá; buscar um objeto, uma receita, uma pessoa; participar de um evento de mar (água-viva, dragão, cometa) pra coletar o material. Na prática é fetch quest e crafting chain — mas cada etapa é justificada pela biografia de quem pediu, então o "pega 10 linho" vira "faz o lençol da casa da Alice".
- **Upgrade do barco como quest**: os pedidos puxam a progressão inteira. Espírito novo entrega **Obol**, gasto em santuário pra habilidade de movimento (pulo duplo, planar, tirolesa, impulso...); despedida deixa **flor de espírito**, ingrediente dos upgrades de casco no estaleiro do Albert (quebra-gelo, quebra-rocha, limpador de névoa) que abrem regiões novas; pedido de um espírito costuma exigir prédio ou melhoria que destrava o sistema que o próximo espírito vai usar. Progressão, tutorial e história são a mesma lista — não existe quest "de sistema" separada da quest "de pessoa".
- **Recompensa**: quase nunca é número. É habilidade nova, região nova, prédio novo, um pedaço da história da pessoa — e, no fim da cadeia, a despedida e a flor. Glims (dinheiro) vêm de vender excedente pro Francis e pagam upgrade; a economia serve às missões, não o contrário.
- **Falha e consequência**: não há como falhar um pedido — sem prazo, sem estado de derrota, sem escolha que trave o arco. A única "consequência" é emocional e de ritmo: adiar o Everdoor mantém a pessoa no barco, mas os pedidos dela acabam e ela só repete que quer ir; levar cedo demais não é possível, porque quem decide estar pronto é o espírito, não o jogador. O jogo tira a falha pra sobrar só a decisão de quando dizer adeus.
- **Missões que mudam o mundo**: cada despedida muda o céu (constelação nova), o convés (casa vazia que você pode manter, demolir ou reaproveitar) e o mapa (região nova pelo upgrade que a flor pagou). O barco do fim é um museu das pessoas que passaram — a base construída vira o registro da história, sem precisar de tela de "capítulos completados".

### Construção de mundo

- **Geografia de mar com regiões portadas**: o mapa é uma carta náutica de pergaminho com ilhas nomeadas e coordenadas. No centro, a região de **Hummingberg** (ilhas verdes de primavera, acessível desde o início; ao norte, a sub-região de inverno azul, atrás do quebra-gelo); a oeste, **Furogawa** (ilhas vermelhas de inspiração japonesa); a sudeste, o **Distrito Industrial** (amarelo apagado, fábricas e corporação); a leste, **Oxbury** (cidade grande, atrás do quebra-rocha); nas bordas, **Crow's End** (ilhas cinzentas sob névoa, atrás do limpador de névoa) — e o **Everdoor** no centro-sul do mapa, visível desde cedo, pra onde tudo converge. Cada região tem recurso, arquitetura, paleta e espírito próprios: o mapa abre em camadas como um metroidvania calmo, e a cor da região já conta o clima emocional dela.
- **Ilha como plataforma e como memória**: desembarcar é correr e pular numa faixa 2D lateral — coletar madeira/minério/fruta, falar com morador (espíritos sem rosto de manto, gente comum do além), abrir baú, achar santuário. Sem combate: o portão é alcance (habilidade de movimento) e casco do barco. Cidades têm loja da **Raccoon Inc.**, estaleiro do Albert (tubarão), museu da Susan, comerciante viajante Francis, tartarugas gigantes que servem de ilha. Não há facções em guerra nem reputação: os "grupos" são prestadores de serviço do além, cada um com uma função de sistema vestida de personagem.
- **Lore profundo deliberadamente ambíguo**: o jogo nunca explica o que é o Everdoor, pra onde os espíritos vão, quem manda em quê, nem se o mar é purgatório, sonho ou metáfora — e as análises do final tratam o mundo como construção da mente da Stella, moldado pelas memórias dela (lugares que ela viveu ou visitou, pessoas que ela cuidou). O lore que existe é biográfico: cada passageiro, ilha e flor aponta pra um pedaço da vida dela. Quem procura mitologia fechada não acha; quem procura sentido, acha em cada despedida. Detalhes como o Buck (espírito fictício, um basilisco de RPG, exceção entre os passageiros reais da vida dela) mostram o nível de costura entre mundo e biografia.
- **Como o mundo reage ao jogador**: o barco cresce e muda de silhueta, espíritos mudam de humor e passam a ajudar (ou implicar um com o outro), constelações aparecem, casas esvaziam, regiões abrem, a noite ganha navegação com upgrade, borboletas da Lily se acumulam conforme o fim se aproxima. É reação de estado e de presença, não de simulação: o mar não tem economia nem política, tem pessoas esperando.
- **Segredos e exploração**: santuários escondidos com habilidade, baús atrás de habilidade de movimento em ilha antiga (voltar com pulo novo e abrir o que ficou), espírito escondido numa semente pescada (Stanley), eventos de mar em pontos do mapa, ilhas fora da rota com recurso raro. Explorar paga em atalho, material e encontro — nunca em lore obrigatória. O mapa marca o que você já descobriu e esconde o resto sob nuvem de aquarela: curiosidade guiada, sem lista de colecionáveis gritando.

### O que pegar pros projetos do Ginzu (e o que não copiar)

- **Reino Minado**: pedido com rosto em vez de objetivo abstrato — a meta da run amarrada a uma pessoa (o ferreiro quer a forja, a camponesa quer a casa decorada) ensina sistema e cria apego ao mesmo tempo. Despedida com ritual e memorial serve pro fim de campanha/temporada e pra unidade veterana que se aposenta: cerimônia, escolha de hora e marca permanente no mapa (mural, constelação, casa que fica). Humor por influências legíveis (+ comeu bem, − está com medo) já é a moral das unidades em potencial.
- **BuddyPoke Party**: cuidado como verbo social — abraço com animação própria por personagem, comida favorita, casa/quarto decorado que muda o humor do avatar. Pedido em cadeia de NPC (ou de jogador pra jogador) como missão social sem combate, com fita de aviso que não pausa a festa. Base/espaço compartilhado que guarda memória do grupo (foto, troféu, quarto de quem saiu) é o barco-museu em versão multiplayer.
- **Halloween Brasileiro**: arco episódico por personagem dentro de estrutura maior — cada chefe/carta lendária com uma historinha em 3–4 encontros que revelam quem ele foi, em vez de só número de ataque. Final único e inevitável com ritual (a última partida como despedida) pode ser mais forte que final ramificado caro. Mundo como memória de alguém é uma moldura narrativa barata e poderosa pra deckbuilder: cada região é um pedaço da vida do protagonista, e a cor da região conta isso sem texto.
- **Não copiar**: fetch quest longa justificada só pela emoção — sem o orçamento de animação e escrita da Thunder Lotus, "pega 10 linho" continua sendo só "pega 10 linho"; repetição manual sem automação até o fim, que aqui é tema mas em jogo de otimização vira atrito; ritmo de vai-e-vem sem teleporte generoso; e ambiguidade total de lore quando o jogador precisa entender regra de mundo pra jogar — no Spiritfarer funciona porque nada mecânico depende da explicação.

## Fontes

- Design, abraço, Everdoor e Unity/Toon Boom (entrevista com Nicolas Guérin): https://www.gamedeveloper.com/design/inside-the-thoughtful-design-of-thunder-lotus-i-spiritfarer-i-
- Animação desenhada à mão e integração com Unity: https://www.toonboom.com/thunder-lotus-games-on-animating-the-afterlife-in-spiritfarer
- Cuidado como eixo e origem dos espíritos: https://www.gamesradar.com/spiritfarer-takes-you-on-a-deeply-moving-journey-that-reminds-you-those-who-leave-us-are-never-really-gone/
- Barco, grade de construção, Obols e habilidades: https://www.deadgoodreviews.com/walkthroughs/spiritfarer-farewell-edition/
- Humor, gostos e ajuda por espírito: https://www.thegamer.com/spiritfarer-spirit-location-perks-likes-dislikes/
- Minigames, automação via humor e demolir devolvendo tudo: https://www.switchbladegaming.com/cozy-games/spiritfarer-guide/
- Página oficial (Farewell Edition, co-op Daffodil, duração): https://thunderlotus.itch.io/spiritfarer
- Análise acadêmica do luto e do Everdoor: https://d-nb.info/133022342X/34
- Direção de arte, Ghibli + animação ocidental, paleta quente: https://www.cgameawards.ca/canadian-game-awards-spotlight-interview-with-spiritfarers-nicolas-guerin.html
- Design de personagem, equilíbrio simplicidade/estilo/personalidade/emoção: https://www.gamespew.com/2021/09/spiritfarer-interview/
- UI em fitas, sala-diorama como menu e mapa de pergaminho (estudo de telas): https://playcraft.space/gallery/spiritfarer-farewell-edition/loom-room-new-request/ e https://playcraft.space/gallery/spiritfarer-farewell-edition/world-chart-crosshair-reading/
- História, Charon, Hades, Lily e final da Stella (spoiler): https://spoiler-central.loganpendragonforge.com/games/spiritfarer/
- Passado da Stella como enfermeira paliativa e mundo como travessia dela: https://thenerdstash.com/spiritfarer-stellas-backstory-explained/
- Pedidos dos passageiros como arco e despedida adiada pelo jogador: https://www.aliceirvin.com/writing-samples/what-spiritfarer-says-to-us-about-grief
- Cadeias de pedidos e upgrades do barco como progressão: https://www.neoseeker.com/spiritfarer/faqs/3085140-walkthrough.html
- Regiões do mapa (Hummingberg, Furogawa, Oxbury, Crow's End) e portões de casco: https://spiritfarer.fandom.com/wiki/Islands
