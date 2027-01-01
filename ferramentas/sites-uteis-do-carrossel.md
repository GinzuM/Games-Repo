# Sites úteis do carrossel — os 10 verificados

> Lista de um carrossel do @fatoscomclique ("ferramentas escondidas da internet antiga") que o Ginzu mandou em 2026-12-31. Cada site foi aberto e conferido na página oficial em 2026-12-31: **os 10 estão vivos**. Dois já estavam catalogados em [`../osint/sites-e-ferramentas-online.md`](../osint/sites-e-ferramentas-online.md) (TinEye e SunCalc) — aqui eles ganham o veredito de uso, sem duplicar o catálogo. Preço e limite mudam; reconferir antes de depender.

## Resumo rápido

| Site | O que faz | Grátis? | Veredito pro Ginzu |
|---|---|---|---|
| [File.Pizza](https://file.pizza) | Manda arquivo navegador→navegador (WebRTC), sem upload | Sim, sem conta | **Vale muito** — mandar build/zip grande pra alguém online |
| [GetHuman](https://gethuman.com) | Número de SAC, atalho de menu telefônico, IA que espera na linha | Sim, com anúncios | **Descartaria** — centrado nos EUA, pouco serve pra empresa brasileira |
| [JustDeleteMe](https://justdeleteme.xyz) | Link direto pra apagar conta em ~2.600 serviços, com dificuldade | Sim, open source (MIT) | **Vale muito** — faxina de conta velha, higiene de SI |
| [SunCalc](https://www.suncalc.org) | Posição do sol, sombra, nascer/pôr por lugar+data+hora | Sim, doação opcional | **Vale** — já catalogado em `osint/`; foto, sombra e luz de jogo |
| [Namechk](https://namechk.com) | Nome livre em 100+ plataformas e 36 domínios de uma vez | Sim, CAPTCHA por busca | **Vale pontual** — nome de jogo/projeto/marca própria |
| [MyFridgeFood](https://www.myfridgefood.com) | Marca o que tem na geladeira, recebe receita | Sim, sem conta pra buscar | **Só diversão** — inglês, ingrediente e medida dos EUA |
| [Cover Your Tracks](https://coveryourtracks.eff.org) | Teste da EFF: rastreador bloqueado? fingerprint único? | Sim, sem conta | **Vale muito** — auditar o próprio navegador, aula de privacidade |
| [TinEye](https://tineye.com) | Busca reversa: onde essa imagem já apareceu | Não comercial: 100/dia, 300/semana | **Vale** — já catalogado em `osint/`; origem de imagem/sprite |
| [PDF24 Tools](https://tools.pdf24.org) | Juntar/dividir/comprimir/converter PDF online | Sim, sem limite artificial, com anúncios | **Vale com ressalva** — arquivo sobe pro servidor deles |
| [IsThereAnyDeal](https://isthereanydeal.com) | Compara preço de jogo PC, histórico e alerta de promoção | Sim (afiliado nas lojas) | **Vale muito** — Steam/wishlist, preço em R$ e mínimo histórico |

## Um por um

### File.Pizza — arquivo sem servidor no meio

Você solta o arquivo, recebe um link (curto, longo e QR), a outra pessoa abre e os bytes vão direto do seu navegador pro dela via WebRTC (criptografia DTLS do próprio WebRTC), com senha opcional por envio. Nada é guardado em servidor — o servidor só apresenta os dois navegadores. Open source (BSD-3, `kern/filepizza`), instância hospedada grátis, sem conta e sem teto de tamanho publicado (o limite é o navegador e o seu upload).

- **O preço:** os dois online ao mesmo tempo. Fechou a aba, o link morre. Velocidade = seu upload. NAT restritivo, firewall corporativo e algumas VPNs podem impedir a conexão direta.
- **Privacidade/risco:** é o modelo certo pra arquivo sensível (não existe cópia em nuvem de terceiro), mas o link é o segredo — quem tem o link baixa, salvo com senha; a senha não tem rate limit por visitante, então use senha longa. Como é P2P, o outro lado enxerga seu IP, como em qualquer conexão direta.
- **Pro Ginzu:** mandar build do Reino/BuddyPoke, zip de projeto ou vídeo pro Matt sem subir pra Drive/WeTransfer. Pra envio assíncrono (pessoa offline), não serve.

### GetHuman — SAC sem menu telefônico (nos EUA)

Diretório de números de atendimento, atalhos de menu ("aperte 2, depois 1..."), tempo de espera relatado e, hoje, um "telefone web" gratuito com IA que navega o menu, espera na linha, avisa quando atendente responde ou até conversa por você e manda transcrição. Grátis sustentado por anúncios.

- **O problema pro Brasil:** o catálogo e as ligações são centrados em empresas e números dos Estados Unidos. Pra Vivo, banco, loja ou provedor daqui, o caminho continua sendo canal oficial brasileiro (app, site, ouvidoria, consumidor.gov.br, Anatel no caso de telecom).
- **Privacidade/risco:** deixar IA de terceiro falar com suporte em seu nome significa entregar contexto da conta a um intermediário; senha, código de verificação e dado bancário nunca entram nisso. Número achado em diretório também se confere no site/app oficial antes de ligar — golpe de falso suporte vive de número errado em buscador.
- **Veredito:** descartaria da caixa de ferramentas dele. Só faria sentido pra suporte de empresa americana sem canal escrito.

### JustDeleteMe — o botão de apagar que escondem de você

Diretório open source (MIT, mantido por voluntários no GitHub) com link direto pra página de exclusão de conta de cerca de 2.600 serviços, cada um classificado: fácil, médio, difícil, disponibilidade limitada ou impossível, com instrução curta. Tem extensão de navegador e o site irmão Just Get My Data, pra baixar seus dados antes de apagar.

- **Ele não apaga por você** e nunca pede sua senha: só te leva à página certa do serviço. Se algum site parecido pedir login, é golpe.
- **Ordem segura de faxina:** baixar os dados primeiro (Just Get My Data), revogar acesso de terceiros/SSO, cancelar assinatura, só então excluir — e anotar o prazo de carência, porque muita conta "apagada" só morre depois de 15–30 dias sem login. No Brasil, a LGPD dá direito de pedir eliminação de dado pessoal, com exceções legais (nota fiscal, obrigação regulatória), então "impossível" no diretório nem sempre é a última palavra: dá pra pedir ao encarregado/DPO da empresa.
- **Pro Ginzu:** higiene de SI de verdade — conta velha esquecida é superfície de ataque (senha vazada, e-mail de recuperação, SSO). Combina com [`../seguranca/osint-pessoas.md`](../seguranca/osint-pessoas.md): auditar a própria exposição e fechar o que não usa.

### SunCalc — onde o sol estava (e onde vai estar)

Mapa com trajetória do sol no dia e no ano, amanhecer/nascer/culminação/pôr/entardecer, duração do dia, altitude, azimute e comprimento de sombra pra altura que você digitar; tem até cálculo reverso (altitude+azimute+hora → candidatos de lugar/data) e dados de fotovoltaico. Grátis, sem conta, doação opcional via PayPal.

- **Limite:** horizonte plano assumido. Morro, prédio e árvore mudam a sombra real — em Ibiúna, relevo conta. É ferramenta de planejamento e hipótese, não de medição.
- **Privacidade:** não precisa dar a localização exata da sua casa; cidade/bairro basta pra quase tudo. Coordenada digitada e mapa carregado geram requisição como em qualquer site de mapa.
- **Pro Ginzu:** já está em [`../osint/sites-e-ferramentas-online.md`](../osint/sites-e-ferramentas-online.md) pra cronolocalização defensiva (a sombra da foto bate com a hora alegada?). Fora OSINT: planejar foto/vídeo, sombra no quintal e até luz/sombra coerente em cena de jogo.

### Namechk — esse nome está livre em todo lugar?

Digita um nome, resolve CAPTCHA e vê verde/apagado em 100+ plataformas e 36 extensões de domínio (a própria página já disse 90+ no título e 100+ no corpo — número de vitrine, tratar como "dezenas"). Grátis, sem conta nem cartão; ganha com afiliado de registro de domínio e guias.

- **Limite:** verde é indício, não garantia. Nome reservado, bloqueado por política, segurado após exclusão ou conta privada pode parecer livre e ser recusado no cadastro. Só o campo de cadastro da plataforma decide. Também não checa marca registrada nem `.com.br` com a mesma profundidade de um registrador brasileiro — domínio BR se confere no Registro.br.
- **Privacidade/uso defensivo:** serve pra garantir o **próprio** nome (jogo, projeto, marca, handle) antes de anunciar. Não é ferramenta de rastrear pessoa: nome ocupado não prova quem é o dono, e mesmo handle em dois sites pode ser gente diferente. Nome ainda secreto: pense antes de pesquisar em site de terceiro, busca pode ficar em cache/log.
- **Pro Ginzu:** quando um jogo sair do protótipo (Reino Minado, Instech virando produto), checar nome em Steam/itch/GitHub/YouTube/TikTok e domínio numa tacada, registrar o essencial no mesmo dia.

### MyFridgeFood — receita com o que sobrou na geladeira

Checklist de ingredientes (rápido ou lista completa), botão de buscar, receitas da comunidade ordenadas pelo quanto você já tem, com tempo e nutrição. Grátis, sem conta pra buscar; conta serve pra salvar/enviar receita. App móvel antigo, retirado de países não-anglófonos segundo a própria loja.

- **Limite pro Brasil:** tudo em inglês, ingrediente e medida dos EUA (cup, oz, produtos tipo Doritos/Oreos na lista rápida), receita de usuário sem revisão editorial — qualidade e nutrição variam, alergia/restrição não se confia a ele.
- **Veredito:** diversão ocasional pra destravar ideia de janta, não ferramenta. O conceito, porém, é um mini-app perfeito pro Instech um dia: filtro por ingrediente é lógica simples, sem IA.

### Cover Your Tracks (EFF) — o quanto seu navegador te entrega

Teste gratuito da Electronic Frontier Foundation (sucessor do Panopticlick, 2010): carrega rastreadores simulados pra ver se seu bloqueador barra anúncio rastreador e beacon invisível, e mede o fingerprint do navegador (user agent, tela, fontes, canvas/WebGL, fuso, idioma...) comparando com visitantes recentes — resultado em "único" ou "um em X", com a lista do que vazou.

- **Como ler:** fingerprint único = site consegue te reconhecer sem cookie, mesmo limpando tudo e em aba anônima. Resultado bom não prova invisibilidade; o teste só cobre as técnicas que a EFF implementou, e a amostra é de quem procura o teste (gente de privacidade/dev), não da internet inteira.
- **Privacidade do próprio teste:** a EFF diz registrar resultado de forma anônima pra calcular unicidade; há cookie de retorno (meses) e dataset de pesquisa retido. É o operador mais confiável dessa lista, mas "anônimo" é promessa deles, não arquitetura — coerente com a lição de [`sites-de-ferramentas-ilovepdf-convertio.md`](sites-de-ferramentas-ilovepdf-convertio.md).
- **Defesa que enxerga (red→blue):** bloqueador de rastreador (uBlock Origin/Privacy Badger) e navegador com proteção anti-fingerprint (Firefox/Brave) mudam o resultado; empilhar extensão exótica e ajuste raro piora — raridade é o que identifica. Testar cada navegador/aparelho separado.
- **Pro Ginzu:** aula prática de SI em 1 minuto e auditoria do próprio setup. Ótimo post/mini-app conceitual pro Instech: "seu navegador é um em quantos?"

### TinEye — onde essa imagem já apareceu

Busca reversa por cópia: fingerprint da imagem comparado a bilhões de imagens indexadas, acha cópia exata, recortada, redimensionada e editada, ordenável por aparição. Não reconhece rosto nem conteúdo — não acha outra foto da mesma pessoa/objeto, e quase não indexa rede social. Grátis pra uso não comercial (100 buscas/dia, 300/semana); API e monitoramento são pagos e caros (pacote a partir de US$ 200).

- **Privacidade:** a empresa diz não guardar nem indexar a imagem enviada, só gerar o fingerprint e apagar. Mesmo assim, imagem sensível/privada não se sobe em serviço de terceiro por promessa: prefira URL de imagem já pública e recorte o que não precisa ir.
- **Pro Ginzu:** já catalogado em [`../osint/sites-e-ferramentas-online.md`](../osint/sites-e-ferramentas-online.md) e citado em [`../seguranca/osint-pessoas.md`](../seguranca/osint-pessoas.md). Uso dele: conferir origem de sprite/arte achada na internet antes de usar em jogo, e checar se foto/arte dele foi copiada. Cruzar com Google Lens/Yandex, que indexam outro pedaço da web.

### PDF24 Tools — o iLovePDF sem teto (mas com upload)

Dezenas de ferramentas de PDF (juntar, dividir, comprimir, converter, OCR, editar, proteger) grátis, sem conta, sem limite artificial publicado e sem marca d'água, sustentado por anúncios — empresa alemã (Geek Software), servidores na UE. É o contraponto direto ao freemium do iLovePDF analisado em [`sites-de-ferramentas-ilovepdf-convertio.md`](sites-de-ferramentas-ilovepdf-convertio.md).

- **A ressalva é a de sempre:** a ferramenta online **sobe o arquivo** pro servidor deles; a promessa é transferência criptografada e remoção em até 1 hora após o último uso (dá pra apagar na mão antes). Promessa boa e operador identificado, mas continua sendo promessa, não arquitetura.
- **Regra prática:** boleto, contrato, documento com CPF, PDF do trabalho = não sobe. Pra esses, PDF24 Creator (app Windows gratuito, offline, arquivo não sai do PC) ou ferramenta local no navegador (pdf-lib e cia., ver o doc do iLovePDF). PDF público/rascunho/apostila: online sem culpa.
- **Pro Ginzu:** resolve o PDF ocasional sem bater no teto do iLovePDF; no celular é mão na roda, com a regra acima.

### IsThereAnyDeal — preço de jogo sem cair em promoção falsa

Comparador de preço de jogo de PC em lojas autorizadas (Steam, GOG, Epic, Humble, Fanatical, Green Man Gaming...), com histórico de preço, mínimo histórico, bundles, giveaways e Waitlist: você monta a lista (dá pra importar wishlist da Steam) e recebe alerta quando cai pro preço-alvo. Grátis, sustentado por comissão de afiliado nas lojas; preço em R$ e comparação por região existem (página do jogo mostra BR ao lado dos outros países).

- **Cuidados:** conferir DRM da chave (Steam × GOG × Epic), região de ativação e se o preço mostrado já inclui voucher da loja; mínimo histórico em dólar de outra região não é preço que você paga. Só loja autorizada entra — nada de mercado cinza de chave, que é onde mora chave revogada e golpe.
- **Privacidade:** usar sem conta já compara preço; conta/waitlist e sincronizar Steam expõem wishlist/biblioteca pública ao serviço. Nunca senha da Steam: sincronização legítima é via login oficial/API pública, e perfil privado limita o que importa.
- **Pro Ginzu:** o mais "ele" da lista depois do File.Pizza. Steam com 133 jogos, amigo secreto de Natal com teto de R$ 20 e Winter Sale: mínimo histórico diz se a promoção é de verdade, e alerta evita pagar preço cheio por jogo que cai toda sale.

## O que fica na caixa de ferramentas

1. **Uso real:** IsThereAnyDeal (promoção Steam), File.Pizza (mandar arquivo grande), JustDeleteMe (faxina de conta), Cover Your Tracks (auditar navegador), PDF24 (PDF sem teto, com a regra do arquivo sensível).
2. **Pontual:** Namechk (nome de projeto), TinEye e SunCalc (já em `osint/`, origem de imagem e sombra/hora).
3. **Descartaria:** GetHuman (EUA, não Brasil) e MyFridgeFood como ferramenta (inglês/EUA; fica a ideia de mini-app).

A lição que atravessa a lista: site antigo e simples, de uma tarefa só, continua resolvendo — e o modelo de privacidade se lê na arquitetura (File.Pizza não tem servidor pra vazar; PDF24 tem, e promete apagar; Cover Your Tracks mede exatamente o que o navegador entrega sem pedir).

## Fontes

- Páginas oficiais abertas em 2026-12-31: file.pizza, gethuman.com, justdeleteme.xyz, suncalc.org, namechk.com, myfridgefood.com, coveryourtracks.eff.org, tineye.com, tools.pdf24.org, isthereanydeal.com
- Cruzamento interno: [`../osint/sites-e-ferramentas-online.md`](../osint/sites-e-ferramentas-online.md) (TinEye, SunCalc), [`../seguranca/osint-pessoas.md`](../seguranca/osint-pessoas.md), [`sites-de-ferramentas-ilovepdf-convertio.md`](sites-de-ferramentas-ilovepdf-convertio.md) (PDF24 × iLovePDF)
