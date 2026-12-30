# neenerdev — "me dá sua ideia mais insana de inimigo que eu construo"

> Referência de **formato de conteúdo e de design de inimigo**, não de jogo lançado. Origem: reel da conta `neenerdev` mandado pelo Ginzu em 30/12/2026. Só entram aqui fatos da legenda/bio e técnica geral verificável em fonte pública — nada inventado sobre o vídeo.

## 1. O que é (só o verificável)

- Conta **`neenerdev`**, bio: *"game dev making stupid crud. tell me what to make next."* — desenvolvedor fazendo "porcaria besta" e pedindo pra audiência dizer o que fazer a seguir.
- Legenda do reel: **"tell me your most insane enemy idea and I'll build it"** — me conta sua ideia mais insana de inimigo que eu construo.
- Hashtags: gamedev, indiedev, **horrorgames**, **unrealengine** — inimigo de terror, prototipado na Unreal.
- Reel **viral: milhões de views e mais de mil comentários** — ou seja, a audiência respondeu em massa com ideias.

O que **não** dá pra afirmar daqui: qual ideia foi escolhida, se o inimigo foi construído, como ele ficou, se virou jogo, cadência da série, tamanho da equipe. Qualquer documento futuro tem que voltar à fonte em vez de completar essas lacunas com chute.

## 2. A lição de formato: a audiência como motor de conteúdo

O formato é a primeira referência aproveitável, antes de qualquer técnica:

- **A pergunta é o conteúdo.** "Sua ideia mais insana" é um convite de baixo atrito: qualquer pessoa consegue responder em uma frase, e responder é participar. Mil comentários não são efeito colateral — são o produto.
- **Absurdo como filtro de qualidade.** Pedir a ideia *mais insana* (não "uma ideia") empurra a audiência a competir em criatividade; o comentário vencedor já chega testado pelo engajamento dos outros.
- **Promessa de construção fecha o ciclo.** "I'll build it" transforma comentário em episódio futuro: quem sugeriu volta pra ver, quem leu volta pra conferir se ficou tão insano quanto imaginou. É o mesmo gancho de próximo episódio do devlog do Dead Hollow ([`dead-hollow.md`](dead-hollow.md)), só que a pauta vem da audiência.
- **"Stupid crud" como posicionamento.** A bio baixa a expectativa de propósito: protótipo besta e rápido, não obra-prima. Isso autoriza escopo minúsculo, feiura intencional e cadência alta — e protege o criador quando o resultado é tosco, porque tosco era a proposta.
- **Um inimigo por episódio.** Escopo de um protótipo: silhueta, um comportamento, um susto. Sustentável pra indie e fácil de comentar ("faz um que só se move quando você pisca").

Aplicação pro Ginzu: o mesmo formato cabe nos jogos dele sem jogo novo — "me dá um inimigo insano pro Reino Minado que eu coloco", "um item amaldiçoado pro Halloween Brasileiro", "um comportamento besta pro boneco do Quartinho". A audiência propõe, ele (com a Labubu) prototipa a ideia vencedora em escopo de um episódio e mostra antes/depois. Regra de ouro igual à do devlog: construir de verdade a ideia escolhida, não encenar.

## 3. A lição de design: inimigo de terror a partir de uma ideia absurda

Uma ideia insana de comentário ("um manequim que só anda quando a luz pisca") não é um inimigo — é um ponto de partida. O que transforma absurdo em medo jogável é um punhado de decisões:

### 3.1 Silhueta antes de detalhe

- **Teste da silhueta**: preencha o monstro de preto sólido; se pelo contorno dá pra dizer o que é e mais ou menos o que faz, o design funciona. Textura e material não salvam forma que falha nesse teste.
- Proporção errada de propósito (braço longo demais, cabeça no lugar errado, postura que humano não sustenta) lê como "errado" antes de ler como "monstro" — é o vale da estranheza trabalhando a favor.
- Em protótipo rápido, silhueta é o que sobrevive ao vídeo curto: o espectador decide em 2 segundos se aquilo assusta.

### 3.2 Uma regra clara, comportamento legível

- **Um inimigo, uma regra.** O medo jogável vem de regra simples que o jogador aprende e teme quebrar: ele ouve barulho, ele só se move sem ser visto, ele imita sua voz. Ideia insana com três regras vira ruído; com uma, vira tensão.
- **Tell antes do ataque**: pausa, som, preparação visível. O jogador precisa conseguir prever — prever e mesmo assim não conseguir evitar é o que gera pavor; morte sem aviso gera só frustração.
- **Papel no encontro**: cada inimigo pede algo diferente do jogador (segurar posição, quebrar linha de visão, ficar quieto, não olhar). Se dois inimigos pedem a mesma coisa, um deles é enfeite.

### 3.3 Medo pelo desconhecido

- **Monstro que se vê inteiro é monstro que se processa** — e o que se processa para de assustar. Amnesia pune olhar direto pro monstro (sanidade cai, tela borra) justamente pra preservar o mistério; o cérebro preenche o que falta com algo pior que o modelo 3D.
- Mostrar em vislumbre, sombra, som na parede, consequência (porta que abriu sozinha) rende mais que reveal completo em luz boa. Reveal é gasto único; sugestão é renda.
- **Animação errada de propósito**: movimento que não combina com o corpo (rápido demais pra massa, articulado no lugar errado, parado tempo demais e depois rápido demais) assusta mais que modelo detalhado andando normal. Em protótipo, retarget de animação humana num corpo desproporcional já entrega isso de graça.

### 3.4 Som como metade do monstro

- Som localiza ameaça fora da tela e constrói tensão **antes** da aparição — a antecipação costuma assustar mais que o monstro. Passo, respiração, clique mecânico, ruído molhado: cada um diz distância e intenção.
- Assinatura sonora própria por inimigo: o jogador aprende a temer o som antes de ver a criatura, e o som vira tell (§3.2) de graça.
- Silêncio cortado também é ferramenta: tirar o som ambiente logo antes do encontro sinaliza perigo sem mostrar nada.

## 4. Como prototipar rápido (Unreal e transferência)

Na Unreal, o caminho curto de um inimigo desses é: malha simples ou manequim com proporção distorcida, **Behavior Tree** ou máquina de estados com 3–4 estados (patrulha, percebeu, persegue, ataca), percepção por visão/audição (AI Perception), um som de assinatura e um tell. Ver a base de locomoção/animação em [`../tecnicas/unreal-gasp-ledge-ragdoll.md`](../tecnicas/unreal-gasp-ledge-ragdoll.md) — ragdoll e animação errada moram ali.

O que transfere pros jogos web do Ginzu, sem Unreal:

- **Reino Minado**: inimigo novo = silhueta legível em tile pequeno + uma regra (só avança quando você escava, imita o número do tile vizinho, acorda com barulho de picareta). Dragão e covis já funcionam por regra legível e timer; ideia insana da audiência entra como variante com regra própria, sem quebrar a dedução — número continua honesto.
- **Halloween Brasileiro**: inimigo/carta a partir de ideia absurda com intenção visível (o deckbuilder já mostra intenção; a regra do monstro vira a intenção dele). Folclore brasileiro é fonte natural de ideia insana com regra pronta (Saci, Curupira, Mula já estão lá).
- **Inimigo gerado por regra**: montar inimigo combinando peças — silhueta (forma/cor), regra (gatilho), tell (som/pose), papel (o que pede do jogador). É o formato do reel virado sistema: a audiência (ou o gerador) sorteia a combinação, o jogo monta. Vale pra variante procedural de covi/elite sem desenhar cada um à mão.
- **Som em web**: WebAudio com assinatura curta por inimigo (clique, respiração sintetizada, tom grave) custa pouco e entrega metade do medo (§3.4) mesmo em pixel art.

## 5. Armadilhas

- **Absurdo sem regra**: ideia engraçada que não vira comportamento legível assusta uma vez no vídeo e não joga.
- **Reveal completo cedo demais**: mostrar o monstro inteiro em luz boa gasta o desconhecido; depois disso é só um modelo andando.
- **Jump scare como muleta**: susto repetido dessensibiliza rápido; pavor duradouro vem de regra legível e antecipação.
- **Prometer construir e não construir**: o formato vive do ciclo comentário → episódio; quebrar a promessa mata a série.
- **Escopo de jogo inteiro por episódio**: um inimigo, uma regra, um vídeo. Quem tenta fazer o jogo todo a partir do comentário não posta o próximo.
- **Copiar a ideia vencedora de outro criador**: o formato é reaproveitável, o inimigo específico de outro devlog não — ideia da própria audiência ou própria.

## Fontes

- Reel e bio da conta `neenerdev` ("tell me your most insane enemy idea and I'll build it"), mandado pelo Ginzu em 30/12/2026: fatos do formato só da legenda/bio; viral com milhões de views e mais de mil comentários conforme relatado na entrega do reel.
- Deep Matrix, design de inimigo em horror (silhueta, comportamento, som, papel; teste da silhueta, tell, som fora de tela): <https://deep-matrix.com/blog/enemy-design-in-horror-games/>
- Polylusion, design dos monstros de Amnesia (olhar mata o monstro, punição por encarar, som na parede em The Bunker): <https://polylusion.com/blog/amnesia-monster-design-terrifies>
- Epic, documentação de Behavior Trees e AI Perception: <https://dev.epicgames.com/documentation/en-us/unreal-engine/behavior-trees-in-unreal-engine>
