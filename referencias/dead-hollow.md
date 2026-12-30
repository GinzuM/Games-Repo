# Dead Hollow — devlog do zero e o bug da freada ajoelhada

> Referência de **devlog e de bug de animação**, não de jogo lançado. Origem: reel da conta `projeto.deadhollow` mandado pelo Ginzu em 30/12/2026. Só entram aqui fatos da legenda/bio e técnica geral verificável em fonte pública — nada inventado sobre o projeto.

## 1. O que é o projeto (só o verificável)

- **Dead Hollow**: jogo brasileiro de **sobrevivência zumbi pra jogar com amigos**, feito em **Unreal Engine**, **em desenvolvimento**.
- A conta publica **devlogs do zero**: bastidor do desenvolvimento desde o começo, vídeo a vídeo.
- O reel em questão é o **Vídeo 3, a corrida**: o personagem corria e, **em uma de cada sete freadas, ajoelhava ao parar** — na piada da legenda, quase pedia alguém em casamento. Corrigido: agora **freia em pé**.
- O próximo vídeo promete **"o braço mais torto dos videogames"** — ou seja, outro bug de animação virando episódio.

O que **não** dá pra afirmar daqui: plataforma, data, escopo, tamanho da equipe, se usa GASP/template/animação própria, como o bug foi corrigido por dentro. Qualquer documento futuro sobre o Dead Hollow tem que voltar à fonte em vez de completar essas lacunas com chute.

## 2. A lição de comunidade: devlog do zero com bug e humor

O formato é a primeira referência aproveitável, antes de qualquer técnica:

- **Mostrar o bastidor desde o zero** cria narrativa de acompanhamento: quem chega no Vídeo 3 quer ver o 4 (o braço torto já foi prometido como gancho). Cada vídeo termina puxando o próximo.
- **Bug engraçado é conteúdo, não vergonha.** A freada ajoelhada é visual, entendível em 2 segundos sem saber programar, e tem piada pronta (pedido de casamento). Corrigir em público mostra progresso real melhor que trailer polido.
- **Um sistema por vídeo.** Vídeo 3 = corrida/freada. Escopo pequeno por episódio = cadência sustentável pra indie e fácil de comentar/compartilhar.
- **Humor como assinatura**: o tom (ajoelhar = casamento, braço mais torto dos videogames) diferencia de devlog genérico de "hoje implementei o sistema X".

Aplicação pro Ginzu: Reino Minado, Quartinho e BuddyPoke já têm esse material naturalmente (tile sobre o castelo, cabeça quadrada, skate sem roda). Um devlog curto por correção — antes bugado, depois corrigido, piada no meio — é o mesmo formato, sem precisar de jogo novo. Regra de ouro igual à daqui: mostrar o bug real, não encenar.

## 3. A lição técnica: por que a freada ajoelhava 1 vez em 7

Parar de correr parece trivial e é um dos pontos mais bugados de locomoção 3D. O personagem não tem "uma animação de parar": ele tem uma **máquina de estados de locomoção** decidindo a cada frame qual pose mostrar.

### 3.1 As peças

- **Estados e transições (Animation Blueprint)**: estados como idle, andar/correr (geralmente um **blend space** por velocidade/direção), start (arrancada) e **stop (freada)**. Cada transição tem uma **regra booleana** (ex.: velocidade abaixo de X e sem input) e um **tempo de blend** (crossfade entre poses). A ordem/prioridade das transições importa quando mais de uma regra é verdadeira no mesmo frame.
- **Blend space**: mistura clips por parâmetro contínuo (velocidade, direção). Na freada, o parâmetro está caindo rápido; se o blend space de stop recebe direção/velocidade já zeradas, ele pode amostrar o clip errado do mapa (ex.: stop pra trás, stop agachado) em vez do stop pra frente.
- **Stop animation**: clip curto, geralmente **não-loop**, que planta o pé, inclina o tronco e assenta no idle. Se o clip escolhido tem o joelho no chão (stop de corrida agachada, aterrissagem, pose de outro sistema), o personagem "ajoelha" — a pose está certa pro clip, errada pro contexto.
- **Root motion**: o deslocamento embutido na animação move a cápsula do personagem. Na freada, é o que faz parar **deslizando a distância certa** em vez de travar no lugar ou patinar. Se o root motion do stop não casa com a velocidade residual da cápsula, dá tranco, deslize ou pé patinando.
- **Montage e notify**: ações pontuais (ataque, reação, interagir) costumam ser **montages** tocadas por cima da locomoção, com **notifies** marcando frames de evento. Uma montage residual ou um notify que dispara uma ação (agachar, interagir) pode sequestrar a pose bem na freada.

### 3.2 Por que "1 em 7" é a pista mais importante

Bug determinístico acontece sempre; bug **intermitente** denuncia **condição de borda**. Hipóteses típicas pra uma freada errada só às vezes — são hipóteses gerais de locomoção, não diagnóstico do Dead Hollow:

1. **Fase do passo**: a transição pro stop depende de qual pé está no chão (sync/foot phase). Parando com o pé "errado" na frente, o sistema escolhe outro clip de stop — ou o mesmo clip espelhado com pose baixa.
2. **Velocidade residual no limiar**: a regra `velocidade < X` dispara com velocidades diferentes conforme o frame rate e a desaceleração; acima de certo valor entra um stop de corrida (mais baixo/agachado), abaixo entra o stop normal. Perto do limiar, o resultado varia.
3. **Direção amostrada tarde demais**: ao soltar o input, direção e velocidade zeram antes de o estado de stop ler os parâmetros; o blend space de stop recebe direção neutra/errada e amostra um clip vizinho (o ajoelhado pode ser o stop de outra direção).
4. **Prioridade de transição**: duas regras verdadeiras no mesmo frame (stop × agachar × aterrissar × interagir) e a errada ganha dependendo da ordem de avaliação.
5. **Montage/notify vazando**: uma ação anterior não terminou de sair do slot e o blend dela mistura com a freada, dobrando o joelho.
6. **Root motion × cápsula**: a cápsula já parou mas o clip ainda desloca (ou vice-versa), e o IK/planta do pé compensa dobrando a perna até o chão.

### 3.3 Como corrigir e testar (método geral)

- **Reproduzir com contagem**: frear 50 vezes variando velocidade, direção e pé de apoio; anotar quando ajoelha. Bug 1/7 sem reprodução vira chute.
- **Guardar os parâmetros na entrada do stop**: registrar velocidade/direção **no momento em que sai do estado de corrida** e alimentar o blend space de stop com esse retrato, não com o valor já zerado (é a correção clássica discutida pra start/stop na comunidade Unreal).
- **Histerese nos limiares**: entrar no stop abaixo de X, sair acima de Y > X, pra não oscilar entre estados perto do limiar.
- **Prioridade explícita de transição** e regra do stop exigindo contexto completo (sem input **e** no chão **e** não agachado **e** sem montage ativa).
- **Conferir o clip**: stop não-loop, pose final = idle, root motion casando com a distância de freada; blend curto o bastante pra não mostrar pose intermediária estranha, longo o bastante pra não dar tranco.
- **Testar a matriz**: parar correndo pra frente/diagonais, parar andando, parar virando, parar em rampa, parar logo após pular/atacar. O bug mora na combinação, não no caso feliz.

### 3.4 Relação com o GASP

Ver [`tecnicas/unreal-gasp-ledge-ragdoll.md`](../tecnicas/unreal-gasp-ledge-ragdoll.md): o GASP troca a máquina de estados desenhada à mão por **motion matching** (busca de pose por trajetória), o que muda a natureza desse bug — em vez de regra de transição errada, o erro vira **pose escolhida errada do banco** (trajetória prevista ruim, banco sem stop adequado pra aquela velocidade/direção). Não sabemos se o Dead Hollow usa GASP; a lição que fica é: **quem decide a pose na freada, e com quais parâmetros, é onde o bug mora** — seja grafo de estados, seja banco de poses.

## 4. Aplicação nos jogos do Ginzu

- **Quartinho do Ginzu / BuddyPoke**: o boneco autônomo para de andar o tempo todo (chegar na TV, no PC, na cama). Mesma disciplina em miniatura: estado explícito (andando → parando → parado), parâmetro de velocidade guardado na entrada da parada, pose de assentamento curta (inclinar, plantar o pé) em vez de travar seco, e teste repetindo a parada em várias direções. Pose errada intermitente = olhar condição de borda, não redesenhar o boneco.
- **Reino Minado**: unidades que marcham e param pra atacar — parada com pose legível ajuda a ler quem está lutando; transição errada ocasional segue a mesma lógica de limiar/fase.
- **Devlog**: formato do §2 aplicado aos três jogos, um bug engraçado por episódio, com antes/depois.

## 5. Armadilhas

- **Corrigir sem reproduzir**: trocar clip/blend no chute mascara o 1/7 e ele volta em outra combinação.
- **Limiar único sem histerese**: oscilação de estado perto da velocidade de corte.
- **Ler parâmetro depois de zerar**: blend space de stop alimentado com direção/velocidade já mortas.
- **Stop loopando ou pose final ≠ idle**: personagem assenta e depois "pula" pra pose de idle.
- **Root motion brigando com a cápsula**: tranco, patinação ou pé atravessando o chão.
- **Esconder o bug no devlog**: o formato funciona justamente mostrando; bug encenado ou escondido quebra a confiança da série.

## Fontes

- Reel e bio da conta `projeto.deadhollow` (Dead Hollow, Vídeo 3 — a corrida), mandado pelo Ginzu em 30/12/2026: fatos do projeto e do bug só da legenda/bio.
- Epic, documentação de Animation Blueprints, state machines, blend spaces, root motion, montages e notifies: <https://dev.epicgames.com/documentation/en-us/unreal-engine/animation-blueprints-in-unreal-engine>
- Comunidade Unreal, condições de transição start/stop em blend space (guardar direção na entrada do stop, root motion e pé patinando): <https://forums.unrealengine.com/t/conditions-for-locomotion-start-stop-blendspace-transitions/2596884>
- Documento irmão neste repo: [`tecnicas/unreal-gasp-ledge-ragdoll.md`](../tecnicas/unreal-gasp-ledge-ragdoll.md) (motion matching, traversal, ragdoll).
