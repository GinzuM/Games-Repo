# Reparos — desmontar e trocar peça por peça

> Base: guias iFixit/Valve consultados em **2026-12-29** (links em [`seguranca-e-fontes.md`](seguranca-e-fontes.md)). Tempo/dificuldade são os dos guias quando citados; preço BR em [`pecas-e-precos.md`](pecas-e-precos.md). Antes de qualquer reparo, diagnostique em [`diagnostico.md`](diagnostico.md) — trocar peça sem provar defeito é o jeito caro de consertar.

## Ferramentas

- Chave **Phillips #1 e #0** (LCD) / **Torx T6** (OLED). Kit de precisão magnético resolve; iFixit vende Steam Deck Toolkit US$ 19,99 na checagem.
- **Palhetas de abertura** (opening picks) plásticas, várias.
- **Spudger** (espátula plástica, ponta e lado chato).
- **Pinça** (cabo flat, fita, parafuso caído).
- **Ventosa** (tela).
- **iOpener / secador / estação de ar quente com controle** — calor pra adesivo de tela/bateria. Sem controle de temperatura, secador de longe e com paciência; calor demais derrete carcaça e cozinha bateria.
- **Álcool isopropílico** (pra soltar adesivo de bateria e limpar pasta térmica) + cotonete/pano sem fiapo.
- **Pasta térmica** nova se for tirar dissipador.
- **Adesivo novo** de tela/bateria (iFixit US$ 4,99 cada na checagem) — reutilizar adesivo velho = tela levantando depois.
- Tapete/manta, potinhos ou folha com desenho pra organizar parafuso por posição. **Parafuso volta no furo exato de onde saiu.**
- Pulseira/manta antiestática se tiver; no mínimo, descarrega estática tocando metal aterrado e não trabalha em carpete.

## Regras que valem pra todo reparo

1. **Bateria abaixo de 25%** antes de abrir (iFixit); pra trocar bateria, descarregar o máximo possível/abaixo de 5% segundo o guia de bateria LCD. Bateria carregada furada = risco real.
2. **Battery storage mode** na BIOS antes de abrir (Valve recomenda): `Vol+`+Power → Setup Utility → Power → Battery storage mode. Acorda plugando o carregador.
3. **Tira o microSD antes de abrir.** Com cartão dentro, a tampa traseira pode partir o cartão no meio. Clássico.
4. Desliga de vez, despluga tudo. Deck de bruços dentro da própria case protege analógicos e não balança.
5. **Desconecta a bateria primeiro** ao abrir (depois da blindagem, na ordem de cada modelo abaixo) e **reconecta por último**. Trabalhar na placa com bateria plugada é o erro que mata placa.
6. Cabo flat/ZIF: levanta a travinha com spudger/unha, puxa pela lingueta (pull tab), **nunca pelo cabo**. Na volta, encaixa reto até o fim e abaixa a travinha.
7. Parafuso em plástico é autorroscante: na volta, gira ao contrário até sentir o fio encaixar, depois aperta **só até encostar + um tiquinho**. Força espana o furo e a tampa nunca mais firma.
8. Abrir reduz proteção contra queda (aviso Valve). Tampa bem encaixada e todos os parafusos de volta minimizam, não eliminam.
9. Foto a cada etapa. Cabo que você não lembra onde ia é o reparo que não termina.
10. Testa antes de fechar de vez: liga com tampa só encaixada, confere a peça trocada, depois parafusa.

## Abrir a tampa traseira (base de quase tudo)

### LCD (Phillips)
1. 8 parafusos Phillips: **4 longos de rosca grossa 9,5mm + 4 curtos de rosca fina 5,8mm**. Anota qual vai onde — trocar longo por curto (e vice-versa) danifica.
2. Palheta na fresta entre tampa e carcaça frontal, pela borda de uma das empunhaduras; desliza e desencaixa as travas das bordas longas.
3. Puxa a tampa pra cima/fora. Sem alavanca de metal.
4. Blindagem da placa: original tem fita metálica escondendo 1 parafuso (tira com pinça); são **3 parafusos (1× 3,4mm + 2× 3,7mm)**. Refreshed (blindagem preta): só os **2× 3,7mm** da borda esquerda.
5. Tira a blindagem cuidando pro cabo da ventoinha não ficar pinçado embaixo na volta.
6. **Desconecta a bateria:** puxa o conector pela lingueta, direto pra fora da placa. Se travar, empurra com lado chato do spudger — não puxa pelos fios.

### OLED (Torx T6)
1. 8 parafusos **T6 de 5,8mm** (todos iguais).
2. Palheta em ângulo pra cima perto de um gatilho superior; se não entrar, tenta borda superior/inferior e desliza até a empunhadura. Desencaixa e puxa.
3. **Desconecta a bateria antes da blindagem:** lingueta à esquerda da bateria, puxa firme em direção à bateria (pra fora da blindagem). Se a lingueta rasgar, tira a blindagem e solta com spudger.
4. Cabo interconnect da placa de botão direita: levanta travinha ZIF, puxa pela lingueta (pode estar escrito C-R), descola o cabo da blindagem com palheta.
5. Blindagem: **2 parafusos T6 de 3,8mm** (cantos esquerdos). Cabo de alto-falante pode estar colado na borda — descola com calma.

Fechar é o inverso, com bateria reconectada por último e teste antes dos parafusos finais.

## SSD (o reparo mais fácil)

- **Tempo/dificuldade:** ~15–30 min, fácil. **Peça:** NVMe M.2 **2230** (preços BR em `pecas-e-precos.md`).
1. Abre, desconecta bateria.
2. 1 parafuso do SSD (LCD 3,4mm Phillips; OLED T6 — confira no guia do modelo). SSD levanta em ângulo.
3. Puxa reto pra fora do conector M.2. Novo entra em ângulo, abaixa, parafusa sem forçar.
4. Se tinha blindagem térmica/filme no SSD velho, transfere ou usa equivalente; não deixa SSD encostando onde não deve.
5. Fecha, liga com pendrive recovery e instala SteamOS (Repair/Re-image) ou clona antes num PC.
- Cuidados: 2242/2280 com adaptador pode bater na blindagem/ventoinha e esquentar — não é o formato certo. SSD de procedência duvidosa com firmware estranho gera boot intermitente.

## Analógicos (drift) — incluindo Hall effect GuliKit

- **Tempo/dificuldade:** LCD 20 min–1h, moderado (iFixit); OLED 30–45 min, moderado.
- **Peça:** módulo esquerdo/direito. LCD original: Tipo A (MEDA) ou B (MHDA) — confere no Controller ID. GuliKit SD02 Hall: chave A/B no módulo, sem solda pra funcionar; sensor de toque da capa só volta se soldar o fio conforme manual GuliKit (relato do anúncio/manual — confira na peça que comprar). OLED: módulo próprio (GuliKit tem versão OLED separada).
1. Abre, blindagem, bateria desconectada.
2. ZIF do analógico: levanta travinha, puxa cabo pela lingueta (OLED pode ter marca TS).
3. 3 parafusos do módulo (OLED T6 5,9mm). Levanta o módulo inteiro — nada soldado.
4. Novo no lugar, parafusos, cabo flat reto e travado.
5. Bateria, blindagem, tampa. **Calibra** na tela de calibração do SteamOS (e procedimento GuliKit se Hall).
- Cuidados: esquerdo/direito são peças diferentes; não troca os cabos. Capa do analógico e sensor de toque: transfere com calma se a peça nova vier sem.

## Ventoinha e pasta térmica (superaquecimento/barulho)

- **Tempo/dificuldade:** limpeza ~45 min; com pasta, ~1h–1h30, moderado.
- **Peça:** ventoinha do modelo/revisão certa (LCD original lados retos × refreshed lados curvos × OLED maior). Pasta térmica comum de CPU serve.
1. Abre, bateria desconectada, blindagem fora.
2. Ventoinha: 2 parafusos (LCD Phillips 3,7mm; OLED T6 3,8mm), desconecta cabo puxando pelo conector com pinça.
3. Limpa pás e aletas do dissipador com pincel macio/ar. Poeira compactada na saída é o defeito mais comum.
4. Pasta: tira o adesivo preto que liga dissipador e ventoinha (calor leve ajuda; se perder a cola, fita nas bordas na volta). Parafusos do dissipador: LCD original 2 (1 cativo 3,5mm + 1× 3,4mm; o terceiro era o escondido da blindagem); LCD refreshed 3 (2× 2,9mm + 1× 3,7mm); OLED 3× T6 3,3mm, remontar na ordem marcada 1-2-3.
5. Levanta dissipador com leve torção (pasta velha gruda). Limpa APU e dissipador com isopropílico até brilhar, pasta nova camada fina (grão de arroz/espalhar fino — excesso vaza e não ajuda).
6. **Tirou o dissipador, pasta é nova. Sempre.** Reaproveitar pasta velha = voltar ao superaquecimento.
7. Remonta, confere cabo da ventoinha fora da blindagem, testa temperatura no overlay.

## Bateria (o reparo chato e perigoso)

- **Tempo/dificuldade:** 1–2h+, difícil. Leia [`seguranca-e-fontes.md`](seguranca-e-fontes.md) antes.
- **Peça:** bateria LCD 40Wh **ou** OLED 50Wh — **não são intercambiáveis**. Adesivo novo.
1. Descarrega ao máximo (guia LCD: abaixo de 5%), battery storage mode, abre, desconecta bateria.
2. A bateria é em L, colada forte numa estrutura metálica, com placa/botões por cima em parte do caminho — siga o guia iFixit do seu modelo passo a passo (remover placas de botão/cabos que passam sobre ela). Não improvisa atalho por cima da bateria.
3. Soltar adesivo: ciclos de calor (iOpener) + palheta plástica larga, ou gotas de isopropílico nas bordas esperando agir. **Nunca ferramenta de metal, nunca alavancar dobrando a célula, nunca furar.** Logo abaixo está a tela: força aqui quebra tela ou fura bateria.
4. Bateria velha removida **não se reutiliza** (iFixit) e não vai pro lixo comum — descarte em ponto de coleta de bateria/eletrônico.
5. Limpa resíduo, adesivo novo, bateria nova assentada sem forçar, cabos de volta na ordem das fotos.
6. Primeiro carregamento vigiado, em superfície não inflamável. Calibra se porcentagem mentir (ver diagnóstico).
- **Inchada:** não carrega, não aperta pra "caber", não usa calor nela. Se estiver muito estufada/colada e você não tem experiência, esse é o reparo pra levar a técnico — risco não compensa economia.

## Tela LCD / OLED

- **Tempo/dificuldade:** LCD 2–3h moderado; OLED 1–2h moderado (iFixit). É o reparo com mais chance de quebrar outra coisa no caminho.
- **Peça:** conjunto vidro+digitizer+display do modelo exato. LCD 64/256 × 512 antirreflexo: flex casado. OLED 512 × 1TB antirreflexo: vidro diferente, peça separada. Adesivo de tela novo.
1. Bateria <25%, storage mode, abre por trás, bateria desconectada, e segue o guia do modelo removendo o que o guia manda (SSD, dissipador, cabos, placas) até desconectar o flat da tela. Não tenta tirar tela com tudo plugado.
2. Marca a palheta a **3mm da ponta**: entrar mais que isso danifica painel/sensor de luz/cabo.
3. Calor na borda (iOpener ~1 min por trecho), ventosa no canto superior, puxa firme e constante pra abrir fresta, palheta corta adesivo deslizando. Tela rachada: fita adesiva transparente por cima pra ventosa pegar e não espalhar vidro.
4. Levanta a tela como livro, apoia em caixa/livro ~2,5cm, sem tensionar o cabo. ZIF da tela: travinha pra cima, cabo pela lingueta.
5. Limpa todo adesivo velho da carcaça, adesivo novo, testa a tela nova **antes** de colar de vez se o guia permitir, assenta sem bolha/pressão no centro.
- Cuidados: calor demais danifica bateria/caracaça; palheta funda mata sensor; cabo tensionado arranca soquete da placa — aí o conserto vira placa.

## Botões, gatilhos, bumpers, D-pad, membranas

- **Tempo/dificuldade:** 30 min–1h, moderado (placa de botão 45 min–1h no iFixit).
1. Abre, bateria desconectada. Lado esquerdo/direito inverte de bruços — etiqueta.
2. Membrana ABXY/D-pad/Steam: troca direta depois de acessar; limpa contato com isopropílico.
3. Gatilho: conjunto sai com suporte (ex.: 3 parafusos 5,2mm no suporte do gatilho direito LCD); mola e eixo voltam na posição das fotos. **Calibrar gatilho depois.**
4. Bumper: conjunto com clique; confere se o problema era só a peça plástica quebrada.
5. Placa de botão esquerda/direita: desconecta ZIFs (analógico, trackpad, interconnect), parafusos, troca a placa inteira quando vários controles do lado morrem juntos.
- Peça barata no iFixit historicamente (membrana US$ 4,99, bumper US$ 6,99, gatilho US$ 7,99 no lançamento); preço atual **não verificado** peça a peça — confira.

## Trackpads

- **Tempo/dificuldade:** OLED 1–2h moderado (guia iFixit do trackpad esquerdo); LCD similar em complexidade.
1. Abre, bateria desconectada, segue guia do modelo/lado (trackpad fica sob outras peças; háptica e cabo flat próprios).
2. ZIF com travinha, parafusos do módulo, troca inteiro — não há reparo de superfície.
3. Testa clique, movimento e háptica antes de fechar.
- Esquerdo e direito são peças diferentes; LCD × OLED também.

## Alto-falantes e placa de áudio

- **Tempo/dificuldade:** ~45 min–1h, moderado.
1. Abre, bateria desconectada. Cabo de falante pode estar colado na blindagem (OLED) — descola antes de puxar.
2. Falante sai do alojamento com parafusos/encaixe conforme modelo; não puxa pelos fios finos.
3. Placa de áudio OLED é peça separada (US$ 19,99 iFixit na checagem); no LCD, áudio é mais integrado — defeito pode ser placa-mãe.
4. Testa estéreo L/R e P2 antes de fechar.

## WiFi (LCD) e antenas

- **Tempo/dificuldade:** ~30–45 min, fácil/moderado.
1. LCD: módulo WiFi fica ao lado do SSD (refreshed) — desconecta antenas com pinça pelo conector (reto pra cima), parafuso, módulo sai do slot.
2. Reseat costuma resolver "WiFi sumiu" pós-abertura. Antena pinçada sob blindagem/tampa mata sinal.
3. OLED WiFi 6E: arquitetura revisada; não assuma módulo igual nem peça do LCD. Sem guia/peça confirmada na checagem = **não verificado**, pesquise pelo modelo exato antes de abrir por isso.

## Carcaça (tampa traseira / frontal)

- Tampa traseira: peça separada (iFixit US$ 24,99 no lançamento; atual não verificado), troca é só abrir e fechar. Tampa de terceiros com recortes diferentes muda fluxo de ar e encaixe de gatilho — confira.
- Carcaça frontal: desmontagem quase total + tela colada. Só vale com tela já morta ou carcaça destruída; tempo de tela + tudo. Limited Edition: carcaça original é o valor do aparelho — não troca por genérica sem pensar.
- Parafuso espanado em plástico: furo maior não se resolve apertando mais. Reparo de rosca em plástico é gambiarra com risco; tampa nova resolve.

## Placa-mãe

- **Tempo/dificuldade:** 1–2h+, difícil; muitos ZIFs, dissipador, placas filhas.
1. Só troca depois de provar placa morta (diagnóstico nível 16) e conferir preço/estoque real — listagem histórica US$ 349,99 sem SSD (2022), atual **não verificado**.
2. Placa LCD não serve em OLED. Dentro do LCD, revisão original × refreshed muda blindagem/ventoinha/cabos — placa e peças ao redor precisam casar.
3. SSD, bateria, tela, analógicos etc. transferem; pasta térmica nova; calibrações depois.
4. Conta honesta: placa importada + frete/imposto costuma matar o conserto em LCD. Em OLED 1TB perfeito por fora, pode fechar.

## USB-C

Não há "trocar plaquinha USB-C": a porta é soldada na placa-mãe. Limpeza de fiapo e reseat de dock são o limite sem microsolda. Porta torta/queimada/folgada = técnico de microsolda com estação de ar quente e experiência em placa multilayer, ou placa nova. Não tente soldar com ferro comum: trilha e pad vão embora.

## Depois de qualquer reparo

1. Liga plugado, confere peça trocada no teste de entradas/overlay/áudio/WiFi conforme o caso.
2. Calibra analógico/gatilho se mexeu neles; bateria se porcentagem mentir.
3. Joga 15–30 min vigiando temperatura, barulho, cheiro, porcentagem.
4. Atualiza SteamOS plugado. Backup do que importa.
5. Anota o que foi trocado, de onde veio a peça e data — próximo diagnóstico agradece.
