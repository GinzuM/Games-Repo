# Diagnóstico — árvore de testes por sintoma

> Preços checados em **2026-12-29**; detalhe e fontes em [`pecas-e-precos.md`](pecas-e-precos.md) e [`seguranca-e-fontes.md`](seguranca-e-fontes.md). **Não verificado** = não achei preço BR confiável nesta data; não invente.

## Como usar esta página

Ordem sagrada, pra qualquer sintoma:

1. **Observa sem ligar:** modelo (power laranja = OLED, etiqueta 1010/1030), tela rachada, carcaça estufada (bateria inchada!), parafuso faltando/marcado (já abriram), porta USB-C torta/suja, cheiro de queimado, líquido.
2. **Energia certa:** carregador USB-C PD 45W com perfil **15V/3A**, cabo USB-C bom, **direto na porta, sem dock/hub**. Carregador de celular 5V/9V ou dock com fonte fraca gera falso diagnóstico.
3. **LED ao lado do USB-C:** aceso = recebendo carga (LCD apaga/diminui em 3–5s, OLED em ~15s — normal). Piscando ao apertar Power = bateria vazia. Nada nunca = energia não chega ou placa morta.
4. **Forçar:** segurar Power 4s (LCD) / 7s (OLED) reinicia travado; 10s / 16s desliga de vez. Solta e aperta normal.
5. **BIOS:** `Vol+` + Power → Continue. BIOS aparecendo prova: energia, placa, APU, RAM e tela (pelo menos o básico) vivos.
6. **Software:** Previous B (`…` + Power) → Repair SteamOS (pendrive recovery) → Re-image.
7. **Só então abrir:** bateria desconectada primeiro, inspeção, reseat de cabos flat, troca de peça modular.
8. **Por último:** multímetro/microsolda/placa-mãe.

Anote cada teste e resultado. "Testei e não deu" sem anotar o quê = testar de novo depois.

## Testes sem abrir (caixa de ferramentas)

- **Outro carregador/cabo 45W PD 15V/3A:** elimina fonte/cabo. Cabo USB-C pra USB-A de celular não serve pra concluir.
- **Carregar ≥15 min** antes de ligar se LED piscou (bateria vazia profunda demora a acordar; às vezes 30–60 min no carregador bom).
- **Monitor externo** via dock/hub USB-C com HDMI/DP + fonte 45W: separa "tela morta" de "placa morta".
- **Tirar microSD** e qualquer USB: cartão corrompido/curto em acessório trava boot.
- **BIOS menu** `Vol+` + Power; **Boot Manager** dentro dele pra pendrive recovery; `Vol-` + Power como tentativa alternativa de boot menu.
- **Previous B** (`…` + Power): volta SteamOS anterior sem apagar jogos.
- **Recovery image** em pendrive ≥8GB: Repair SteamOS antes de Re-image.
- **Battery storage mode** (BIOS → Setup Utility → Power → Battery storage mode): desliga a bateria do circuito; também funciona como reset de hardware. LCD confirma piscando LED 3×; OLED pisca azul 2× depois de ~8s. Pra acordar: pluga carregador e liga normal. **Use antes de abrir** (recomendação Valve/iFixit) e como teste quando ele "carrega mas não liga".
- **Reset de EC/PD (relatos de comunidade, não é procedimento oficial Valve nas fontes consultadas):** desligar de vez, tirar tudo do USB-C, segurar Power 30–40s, esperar, plugar carregador 45W direto. Pode destravar negociação PD travada. Não apaga dados. Se só isso resolve repetidamente, há defeito intermitente de energia — anote.
- **Teste de controles no SteamOS:** Configurações → Controle → Testar entradas do controle / Calibração e configurações avançadas. Mostra drift, botão morto e gatilho sem abrir.
- **Saúde da bateria:** Desktop Mode → ícone de bateria / informações de energia mostra health %. Health despencando (ex.: 13%) com autonomia real boa = calibração/sensor; com autonomia ruim = bateria gasta.

## 1. Não liga (nada, sem LED, sem som, sem ventoinha)

Em ordem:

1. Carregador 45W 15V/3A direto, outra tomada, outro cabo. LED acende? → era fonte/cabo/tomada. Peça: carregador (ver preços). 
2. LED acende mas Power não faz nada: carrega 30–60 min, força 10s/16s, tenta de novo. → bateria vazia profunda ou travamento.
3. `Vol+` + Power → BIOS? Sim → Continue; se boot falha, vai pra sintoma 14/15 (software/SSD). Não → próximo.
4. Tira microSD/USB/dock, repete 2–3. → acessório em curto travando.
5. Reset EC/PD (acima). Ligou → monitora; repetiu → defeito de energia.
6. Inspeção USB-C com lanterna: pino torto, fiapo, oxidação verde. Limpa fiapo com palito de madeira/plástico, **nunca metal com bateria conectada**. Porta destruída = microsolda/placa (USB-C soldado na placa).
7. Cheiro de queimado / carcaça estufada / tela levantada: **para, não carrega mais.** Bateria inchada ou curto — vai pra segurança em [`seguranca-e-fontes.md`](seguranca-e-fontes.md).
8. Abrindo (só agora): desconecta bateria, inspeção visual (conector da bateria solto é clássico pós-troca de SSD), reseat do conector, tenta ligar **só no carregador com bateria desconectada** — ligou assim e não com bateria = bateria/conector. Não ligou nem assim = placa/circuito de carga.
9. Multímetro (se souber): continuidade/curto na entrada USB-C, tensão da bateria desconectada (ver seção multímetro). Curto franco na linha principal = placa, microsolda.
10. Conclusão provável: fonte/cabo (barato) → bateria/conector (médio) → circuito de carga/USB-C/placa (caro). Não peça placa antes dos passos 1–8.

## 2. Não carrega / LED estranho / "slow charger"

1. Confere perfil do carregador: precisa **15V/3A PD**. Fonte 45W sem 15V (só 5/9/20V) carrega lento ou nem mantém jogando. Dock no meio: testa direto.
2. Outro cabo USB-C (cabo fino de celular limita corrente).
3. LED aceso e apaga em segundos: normal (LCD 3–5s, OLED ~15s). LED piscando ao apertar Power: bateria vazia, carrega ≥15 min.
4. Carrega desligado mas descarrega jogando plugado: fonte/dock insuficiente pro consumo, ou bateria gasta. Testa fonte 45W direta jogando.
5. Porcentagem pula (40% → 15%), desliga com 20%, health muito baixo: calibração de bateria (sintoma 9) antes de trocar bateria.
6. Só carrega num ângulo do cabo: porta USB-C gasta/solda trincada. Não força — microsolda.
7. Abrindo: conector da bateria reseat; bateria inchada = troca, não "testa mais um pouco".
8. Peça provável: carregador/cabo → bateria → porta/circuito de carga.

## 3. Liga sem imagem (ventoinha/som/chime, tela preta)

1. Brilho no mínimo? `…` + analógico/brilho, ou espera: primeira ligação/recovery pode ficar tela preta por minutos.
2. Força desligar 10s/16s, liga de novo plugado.
3. `Vol+` + Power: BIOS aparece? Sim → tela viva, problema é SteamOS/SSD (sintomas 14/15). Não → próximo.
4. Monitor externo via dock: imagem fora e não dentro = tela/cabo flat da tela. Sem imagem em nenhum = placa/APU/RAM/energia.
5. Lanterna de perto na tela LCD em ângulo: imagem fantasma fraquinha = backlight/circuito da tela, não painel totalmente morto. (OLED não tem backlight; preto total é outro caminho.)
6. Abrindo: reseat do cabo flat da tela (ZIF — levanta a travinha, nunca puxa pelo cabo), confere cabo pinçado/rasgado. Tela LCD 512GB antirreflexo usa cabo flex casado — trocar tela entre 64/256 e 512 exige o flex correspondente (iFixit).
7. Peça provável: cabo flat (barato, iFixit US$ 14,99 LCD na checagem) → tela → placa.

## 4. Tela quebrada, listras, manchas, touch morto

1. Foto e teste: listra fixa sempre no mesmo lugar, mancha que cresce, touch morto numa faixa = painel/digitizer. Listra que muda com ângulo/pressão leve na borda = cabo flat/conector.
2. Monitor externo perfeito confirma placa boa.
3. Touch morto mas imagem boa: testa sem película, limpa tela, reinicia; persistiu = digitizer (vem junto com a tela na peça de reposição).
4. OLED com burn-in leve: não é defeito de conserto, é desgaste; troca só se incomodar — tela OLED é cara.
5. Reparo: troca de tela completa (vidro+digitizer+display colados). Tempo/dificuldade em [`reparos.md`](reparos.md). **Tela LCD não serve em OLED e vice-versa.** Dentro do LCD, 64/256 × 512 antirreflexo: flex casado.
6. Custo: tela iFixit OLED 512GB US$ 104,99 / 1TB US$ 129,99; LCD 512GB apareceu US$ 199,99 numa listagem e US$ 94,99 no lançamento (2022) — preço atual LCD **confuso/não verificado**, confira antes. Preço BR de tela: **não verificado** nesta checagem.

## 5. Drift de analógico

1. Teste de entradas no SteamOS: ponto andando sozinho sem tocar = drift confirmado; só em um jogo = configuração do jogo/deadzone.
2. Calibração/deadzone: Configurações → Controle → Calibração e configurações avançadas → Analógicos; aumenta deadzone até o ponto ficar dentro do anel. Resolve drift leve, mascara desgaste.
3. Limpeza externa: ar comprimido ao redor da base, girar o analógico em círculos. Não joga líquido dentro.
4. Persistiu: troca do módulo (3 parafusos + 1 cabo flat, sem solda). LCD: conferir Tipo A/B (MEDA/MHDA) se for peça original; GuliKit Hall SD02 tem chave A/B e elimina drift por desgaste (sensor magnético). OLED: módulo próprio, não serve o do LCD.
5. Depois de trocar: calibrar (`thumbstick_cal`/tela de calibração) — analógico novo sem calibrar pode parecer defeituoso.
6. Custo BR verificado: GuliKit LCD R$ 158,18–R$ 289,72 (Mercado Livre, anúncios variam); OLED R$ 286,74 (ML) a R$ 339,84 (Magazine Luiza). Original iFixit ~US$ 39,99/cada nas listagens consultadas.

## 6. Botão, gatilho ou bumper morto / preso

1. Teste de entradas: botão que não registra nunca × registra falhando × registra sozinho.
2. Sujeira: ar comprimido, clicar repetido. Botão preso fisicamente = membrana/mola/carcaça.
3. Um botão só (ABXY/D-pad): membrana de borracha (peça barata iFixit, US$ 4,99 no lançamento; atual não verificado) ou placa de botão daquele lado.
4. Gatilho L2/R2: é analógico — testa curso no teste de entradas; morto total pode ser conjunto do gatilho ou placa de botão; depois de trocar, **calibrar gatilho**.
5. Bumper L1/R1 quebrado (clique sumiu): conjunto do bumper, peça barata.
6. Lado inteiro morto (botões + gatilho + trackpad daquele lado): cabo interconnect/placa filha daquele lado, reseat primeiro.
7. Botões traseiros L4/L5/R4/R5: testa mapeamento no Steam Input antes de abrir — sem função mapeada parece morto.
8. Peças: membrana → conjunto botão/gatilho/bumper → placa de botão esquerda/direita (iFixit já listou daughter board US$ 29,99–34,99 em 2022; atual não verificado).

## 7. Superaquece, desliga jogando, FPS cai

1. Saídas de ar livres, não joga na cama/sofá tampando a entrada traseira. Tampa traseira trocada por modelo errado tampa fluxo.
2. Limite de TDP/FPS no menu `…` → Desempenho: se com TDP baixo para de desligar, é térmico/energia, não jogo.
3. Ventoinha gira? Barulho muda com carga? Sem giro + quente rápido = ventoinha/conector.
4. Temperatura no overlay de desempenho: subindo até desligar = dissipação. Desliga frio/aleatório = energia/bateria/placa, não térmico.
5. Abrindo: poeira na ventoinha/aletas (limpeza), pasta térmica seca (troca), dissipador mal assentado/parafuso frouxo, cabo da ventoinha pinçado sob a blindagem.
6. LCD original × refreshed têm ventoinhas diferentes (lados retos × curvos); OLED tem outra. Pedir a certa.
7. Custo: limpeza/pasta = barato; ventoinha iFixit OLED US$ 39,99, refreshed LCD US$ 29,99 (fora de estoque na listagem consultada). BR não verificado.

## 8. Ventoinha barulhenta ou morta

1. Barulho de "turbina" constante mesmo leve: poeira, pasta seca, ou curva de ventoinha — atualiza SteamOS, testa.
2. Ruído de raspagem/clique ritmado: pá encostando, rolamento gasto, objeto estranho. Não ignora: ventoinha travando = superaquecimento.
3. Morta total: conector reseat (abrindo), depois troca. Não joga pesado sem ventoinha "pra testar" por muito tempo.
4. Depois de abrir/fechar: cabo da ventoinha pinçado sob blindagem é causa clássica de barulho/morte pós-reparo.

## 9. Bateria não segura, health baixo, desliga ao tirar da tomada

1. Autonomia real × porcentagem: dura horas a 2% = calibração/sensor. Dura 20 min = bateria gasta.
2. **Calibração (procedimento relatado como orientação do Steam Support na comunidade):** usa até desligar sozinho; liga sem carregador até morrer de novo; pluga, entra na BIOS (`Vol+`+Power), despluga e deixa na tela da BIOS até apagar de vez (horas/overnight); aperta Power pra confirmar que não liga nem pisca; carrega desligado até 100% sem interromper; confere health no Desktop (esperado voltar a >90% se era calibração). Não faça disso rotina: descarga profunda estressa a célula.
3. Desliga no instante que despluga, health ok: conector da bateria solto (principalmente se já abriram pra SSD) — reseat.
4. Health baixo mesmo depois de calibrar + autonomia curta: bateria no fim. Troca (reparo chato, colada — ver `reparos.md`).
5. **Inchada/estufada:** para de usar/carregar, não aperta, não fura, troca com cuidado ou leva pra descarte. Sintoma físico manda mais que qualquer teste.
6. Custo: bateria iFixit LCD US$ 104,99 numa listagem (relatos de 2026 falam US$ 79,99–84,99 e alta pra US$ 129,99 — **preço instável, confira no dia**); OLED US$ 129,99–134,99. BR: relato de comunidade ~R$ 600; anúncio BR confiável **não verificado**.

## 10. WiFi / Bluetooth morto

1. Modo avião desligado, WiFi ligado, testa outra rede (roteador do celular). Bluetooth: testa outro dispositivo, esquece e pareia de novo.
2. Atualiza SteamOS; reinicia. Some depois de atualização = software/driver antes de hardware.
3. Windows instalado: driver errado LCD×OLED mata WiFi/BT sem defeito nenhum. Volta pro SteamOS pra diagnosticar.
4. WiFi fraco só longe: antena/cabo de antena solto ou pinçado (pós-abertura), carcaça metálica de terceiros.
5. LCD: módulo WiFi é peça separada ao lado do SSD — reseat/troca possível. OLED: WiFi 6E revisado/integrado, peça e procedimento diferentes; não assuma troca igual.
6. WiFi+BT mortos juntos e permanentes no SteamOS limpo: módulo/placa. Um só morto: configuração/driver primeiro.

## 11. SSD não reconhecido / não boota do SSD

1. BIOS → Boot Manager: SSD aparece na lista? Aparece mas não boota = SteamOS/boot corrompido (recovery). Não aparece = SSD/conector/placa.
2. Pendrive recovery boota? Sim → placa/tela/energia ok, foco no SSD. Repair SteamOS → Re-image (apaga).
3. Abrindo: reseat do SSD (1 parafuso, encaixe M.2 em ângulo), confere se é 2230 e se não está torto/adaptador gambiarra.
4. SSD em outro PC/case USB NVMe: reconhece? SMART ok? Morto fora também = SSD morto.
5. Troca: qualquer NVMe M.2 2230; depois recovery image pra instalar SteamOS. 64GB eMMC original também sai do mesmo slot.
6. Custo BR verificado (2026-12-29): 2230 é caro no BR — WD SN740 1TB R$ 789 (Magalu, fora de estoque) a R$ 1.515,45 (AliExpress, post 2026-12-28); Kingston NV3 1TB 2230 R$ 1.894,73–R$ 2.070,58 (Netshoes/Pichau); usado 512GB ~R$ 400 (OLX), 1TB usado ~R$ 700 (relato SP). Confira no dia: preço de memória em 2026 está volátil.

## 12. Som morto / chiado / só um lado

1. Volume, saída selecionada, Bluetooth conectado roubando o áudio, P2 com fone testado.
2. Alto-falantes × fone: fone ok e falante morto = falante/placa de áudio; tudo morto = software/driver/placa.
3. Um lado só: falante daquele lado ou cabo. Chiado que muda com volume: falante rasgado/sujeira.
4. Microfone: testa no SteamOS; no Windows OLED, BT mic não funciona por driver — não é defeito.
5. Peça: par de alto-falantes (iFixit US$ 24,99 no lançamento; atual não verificado), placa de áudio OLED US$ 19,99 na checagem.

## 13. USB-C / dock não funciona

1. Direto sem dock carrega? Dock é o suspeito nº 1: fonte do dock precisa entregar 45W PD; hub barato sem PD não carrega jogando.
2. Outro cabo, outro hub, monitor com outra entrada/cabo HDMI.
3. Carrega mas não dá vídeo: cabo/hub sem DisplayPort alt-mode, ou monitor/entrada errada. Vídeo mas não carrega: fonte do dock fraca.
4. Periférico USB morre: testa direto com adaptador, outro periférico; dock com fonte insuficiente derruba USB.
5. Porta física torta/folgada/queimada: microsolda/placa — USB-C é soldado na placa-mãe, não é plaquinha.
6. Reset EC/PD pode destravar negociação travada (ver caixa de ferramentas).

## 14. Loop de boot / trava no logo / SteamOS corrompido

1. Espera de verdade (atualização grande demora), plugado no 45W.
2. Força desligar, liga. Previous B (`…`+Power) — resolve atualização quebrada mantendo jogos.
3. Tira microSD: cartão corrompido trava boot e jogo.
4. Recovery pendrive: Repair SteamOS (tenta manter dados) → Re-image (apaga tudo).
5. Re-image falha no meio repetido: SSD morrendo (sintoma 11) ou energia instável — fonte 45W direta, sem dock.
6. Nem BIOS entra: não é SteamOS, volta pro sintoma 1/3.

## 15. BIOS / configurações

- Não entra na BIOS mas boota normal: timing do `Vol+` (segura antes, aperta Power, solta no chime), botão Vol+ defeituoso (testa volume no sistema).
- Battery storage mode ligado sem querer: LED pisca 3× (LCD) / azul 2× (OLED) e "morre" — acorda plugando carregador e ligando.
- Mexeu em TDP/undervolt/BIOS mod: volta padrão. BIOS modificada de terceiros é causa de "defeito" que só some reflasheando — fora do escopo seguro aqui, trate como software antes de hardware.
- Atualização de BIOS vem com SteamOS; não atualiza com bateria fraca/sem carregador.

## 16. Placa-mãe / curto (último nível)

Sinais: cheiro de queimado, componente visivelmente torrado/estufado, curto franco medido, morto total com energia provada, desliga instantâneo ao plugar, esquenta um ponto da placa parado.

1. Inspeção visual com lupa: líquido, corrosão verde/branca, conector derretido, parafuso solto passeando (curto clássico).
2. Desconecta tudo que é modular (bateria, SSD, WiFi LCD, placas de botão, tela) e testa o mínimo plugado: voltou = um dos módulos em curto, recoloca um a um.
3. Multímetro em continuidade/resistência na entrada (bateria desconectada!): curto franco = não pluga mais, microsolda.
4. Sem equipamento de microsolda, diagnóstico honesto para aqui: placa de reposição ou vender pra peças. Placa iFixit foi US$ 349,99 (2022, sem SSD); atual **não verificado**.

## Multímetro — o que medir (e o que não inventar)

Só com bateria desconectada pra continuidade/resistência. Tensão, só onde sabe o que está fazendo — ponta escorregando fecha curto.

- **Carregador:** USB-C PD negocia digitalmente; multímetro comum no cabo sem carga lê 5V e isso **não** prova defeito. O perfil certo é 15V/3A negociado com o Deck. Medidor USB-C inline (testador PD) é a ferramenta certa: esperado negociar ~15V e puxar até ~39–45W carregando/jogando (relatos de medição ~39W com fonte original).
- **Bateria desconectada:** tensão nominal 7,7V (LCD) / 7,74V (OLED). Cheia fica acima do nominal, vazia abaixo; valor exato de corte **não verificado** em fonte oficial — use como sanidade (0V = bateria/proteção morta; tensão plausível = célula viva), não como laudo.
- **Curto na entrada:** resistência quase zero entre VBUS e GND com tudo desconectado = curto. Sem valor oficial publicado — compare com Deck bom se tiver, senão trate curto franco como achado e pare.
- **Continuidade de cabo flat/fusível:** só com esquema ou comparação; sem esquema oficial público nas fontes consultadas, não invente ponto de teste.
- Nunca mede resistência em placa energizada. Nunca fura bateria pra medir.

## Calibrações (resumo)

- **Analógicos:** após troca e em drift leve — tela de calibração no SteamOS; módulo Hall GuliKit tem procedimento próprio de calibração no manual do fabricante.
- **Gatilhos:** após trocar conjunto/placa de botão — calibração exigida (iFixit).
- **Bateria:** procedimento do sintoma 9, só quando porcentagem/health mentem; não é manutenção de rotina.
- **Trackpad/háptica:** sem calibração de usuário documentada nas fontes consultadas; defeito persistente = reseat/troca do módulo.
