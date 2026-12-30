# Steam Deck — diagnóstico, reparo e peças

> Checagem de preços e fontes: **2026-12-29**. Preço sem fonte verificável nesta data está marcado **não verificado** — não chute, confira no anúncio antes de comprar. iFixit/Valve vendem em US$ fora do Brasil; frete + imposto de importação **não** estão incluídos nesses valores.

Seção feita pra um caso concreto: Deck comprado com defeito, sabendo, mais barato, pra arrumar. A regra de uso é simples: **mostrou um Deck sem funcionar, testa-se do mais básico, menos intrusivo, mais comum e mais barato pro mais complexo** — nunca abrir antes de esgotar o que dá pra testar com ele fechado, e nunca trocar peça cara antes de provar que ela é a culpada.

## Mapa da seção

- [`diagnostico.md`](diagnostico.md) — árvore de testes por sintoma, em ordem. Comece aqui quando o Deck chegar.
- [`reparos.md`](reparos.md) — desmontar e trocar cada peça, tintin por tintin, com tempo/dificuldade/cuidados.
- [`pecas-e-precos.md`](pecas-e-precos.md) — tabela de peças, preço BR verificado/faixa, onde comprar, o que **não** serve entre LCD e OLED.
- [`seguranca-e-fontes.md`](seguranca-e-fontes.md) — bateria de lítio, ESD, garantia/RMA no Brasil, quando vender pra peças, fontes e vídeos garimpados.

## Modelos que existem

| Modelo | Armazenamento de fábrica | Tela | Situação |
|---|---|---|---|
| LCD 64GB | 64GB eMMC (PCIe 2.0 x1), slot M.2 2230 | 7" IPS 1280×800, 60Hz, 400 nits | Descontinuado (linha LCD encerrada em dez/2025, segundo a Wikipedia consultada) |
| LCD 256GB | 256GB NVMe M.2 2230 PCIe 3.0 x4 | idem | idem |
| LCD 512GB | 512GB NVMe + vidro antirreflexo (etched) | idem, com antirreflexo | idem |
| OLED 512GB | 512GB NVMe M.2 2230 | 7,4" OLED HDR 1280×800, 90Hz, até 1000 nits HDR / 600 SDR | Em linha |
| OLED 1TB | 1TB NVMe + vidro antirreflexo | idem, com antirreflexo | Em linha |
| OLED Limited Edition 1TB (2023) | 1TB, carcaça translúcida, detalhes laranja | idem 1TB | Edição limitada, mesmo hardware do 1TB |
| OLED Limited Edition White 1TB (2024) | 1TB, carcaça branca/cinza, botão power laranja | idem 1TB | Edição limitada, mesmo hardware do 1TB |

Atenção: armazenamento **não** identifica sozinho — 512GB existe nos dois, e dono anterior pode ter trocado o SSD (64GB virando 1TB é comum). Limited Edition é só carcaça/cor: por dentro é OLED 1TB.

## Como identificar o modelo (sem abrir, depois abrindo)

1. **Botão power:** laranja vivo = OLED. Preto/comum = LCD. É o teste mais rápido, funciona com a tela morta.
2. **Borda da tela:** OLED tem tela maior (7,4") no mesmo corpo, então a borda preta ao redor é mais fina. LCD tem borda larga.
3. **Etiqueta atrás:** modelo **1010 = LCD**, **1030 = OLED** (iFixit).
4. **Analógicos:** OLED tem capas totalmente pretas; LCD tem o anel/base em tom diferente (iFixit).
5. **Carregador:** OLED vem com cabo de 2,5m; LCD, 1,5m (fonte secundária — carregador troca de mão fácil, não confie só nisso).
6. **Se liga:** Steam → Configurações → Sistema → Modelo/Números de série (Hardware). Mostra modelo, série e peças.
7. **Se abrir (LCD):** há duas revisões internas. Original (2022): blindagem da placa metálica/prateada e ventoinha de lados retos/quadrados. Refreshed (início de 2023 em diante): blindagem preta e ventoinha de lados curvos. Isso muda parafuso escondido, ventoinha e alguns cabos — confira antes de pedir peça.
8. **Tipo do analógico (só LCD):** Configurações → Sistema → Controller ID. Começa com **MEDA = Tipo A**, **MHDA = Tipo B**. Peça original iFixit é separada por tipo; GuliKit SD02 tem chave A/B no módulo.

## Hardware completo

| Item | LCD (1010) | OLED (1030) |
|---|---|---|
| APU | AMD "Van Gogh" / "Aerith", 7nm | AMD "Sephiroth", 6nm (mesmo desempenho, mais eficiente) |
| CPU | Zen 2, 4 núcleos/8 threads, 2,4–3,5GHz | idem |
| GPU | RDNA 2, 8 CUs, até 1,6GHz (~1,6 TFLOPS) | idem |
| TDP da APU | ~4–15W | ~4–15W |
| RAM | 16GB LPDDR5-5500 (88 GB/s), soldada | 16GB LPDDR5-6400 (102,4 GB/s), soldada |
| SSD | M.2 **2230** NVMe (64GB é eMMC no mesmo slot) | M.2 **2230** NVMe |
| microSD | UHS-I, microSDXC/HC | idem |
| Bateria | 40Wh, ~5200–5313mAh, 7,7V, formato em L, colada | 50Wh, 6470mAh, 7,74V, colada |
| Tela | 7" IPS, 1280×800, 60Hz, 400 nits, touch | 7,4" OLED HDR, 1280×800, 90Hz, touch |
| WiFi | WiFi 5 (2,4/5GHz), módulo separado ao lado do SSD | WiFi 6E (2,4/5/6GHz), integrado/revisado |
| Bluetooth | 5.0 | 5.3 |
| Controles | 2 analógicos (com sensor de toque na capa), D-pad, ABXY, L1/R1, L2/R2 analógicos, 2 trackpads com háptica, giroscópio/acelerômetro 6 eixos, botões traseiros L4/L5/R4/R5, Steam, …, View, Menu | idem, trackpads com háptica HD redesenhada, analógicos revisados |
| Áudio | 2 alto-falantes estéreo frontais, microfones, P2 3,5mm | idem revisado, placa de áudio separada vendida pela iFixit |
| USB-C | 1 porta USB-C (carga PD 3.0 45W, USB 3, DisplayPort alt-mode), **soldada na placa-mãe** | idem |
| Carregador | 45W USB-C PD 3.0 (perfil que importa: **15V/3A**) | idem |
| Ventoinha | 1 ventoinha + dissipador com heatpipe sobre a APU | Ventoinha maior/revisada, resfriamento melhorado |
| Placa-mãe | APU+RAM soldadas, SSD removível, placas filhas esquerda/direita pros botões/gatilhos | Placa revisada, **não intercambiável** com LCD |
| Peso | ~669g | ~640g |
| Dimensões | 298 × 117 × 49mm | praticamente iguais |

Pontos que importam pra reparo:

- **RAM e APU são soldadas.** Defeito nelas = placa-mãe (ou microsolda de especialista). Não há "trocar a RAM".
- **USB-C é soldado na placa-mãe** (apontado desde o teardown da iFixit/GamingOnLinux). Porta quebrada não é plaquinha barata: é microsolda ou placa. Confira antes de prometer conserto barato.
- **SSD é a peça mais fácil** depois da tampa traseira: 1 parafuso. Mas SSD maior (2242/2280 com adaptador) pode interferir em blindagem/ventoinha e gerar calor — o formato certo é 2230.
- **Bateria e tela são as peças chatas:** coladas, bateria em L sobre estrutura metálica com a tela logo abaixo. Calor + palheta + paciência; força bruta fura bateria ou quebra tela.
- **Analógico, ventoinha, SSD, gatilhos, bumpers, alto-falantes, placas de botão:** modulares, sem solda, feitos pra trocar.

## SteamOS, BIOS e o que cada menu faz

- **SteamOS:** Linux da Valve (base Arch, sistema de arquivos raiz somente-leitura em uso normal, atualizações atômicas A/B — duas instalações, dá pra voltar pra anterior). Game Mode é a interface de console; Desktop Mode é KDE Plasma.
- **BIOS/Setup Utility:** `Vol+` + Power (segura Vol+, aperta Power, solta Vol+ no chime). Lá dentro: Continue (boot normal), Boot Manager (escolher USB/SSD), Setup Utility → Power → **Battery storage mode**, e ajustes. Pode demorar até ~2 min pra aparecer em Deck problemático — não desliga no meio achando que travou.
- **Boot menu rápido:** `Vol-` + Power também é citado como atalho de boot em guias; o caminho garantido/documentado pela Valve nas fontes consultadas é `Vol+` + Power → Boot Manager. Se um não abrir, tente o outro antes de concluir defeito.
- **Menu SteamOS (rollback):** desligado, segurar `…` + Power até aparecer menu "SteamOS". Segunda entrada (**Previous B**) volta pra versão anterior do sistema mantendo jogos/saves. Mesmo menu tem **ERASE USER DATA FROM DECK** (apaga dados locais).
- **Recovery image:** imagem oficial da Valve gravada num pendrive ≥8GB (Rufus no Windows, balenaEtcher no Mac/Linux). Boot pelo Boot Manager → EFI USB Device. Opções: **Repair SteamOS** (reinstala tentando manter jogos/dados — sem garantia), **Re-image / Wipe Device & Install SteamOS** (apaga tudo, sistema limpo), Recovery tools (linha de comando).
- **Factory Reset:** só se entra no Steam: Configurações → Sistema → Factory Reset. Apaga dados locais e reinstala.

Ordem de software, do menos destrutivo: reiniciar → forçar desligar (segurar Power: 4s LCD/7s OLED pra reiniciar travado; 10s LCD/16s OLED pra desligar de vez) → BIOS Continue → Previous B → Repair SteamOS → Factory Reset/Re-image. Detalhe em [`diagnostico.md`](diagnostico.md).

## Windows e dual boot (resumo honesto)

- A Valve **fornece drivers** (página Steam Hardware – Windows Resources), mas **não dá suporte** a Windows no Deck: recursos "as is".
- **Não há dual boot oficial** até a checagem: o instalador SteamOS com assistente dual-boot não saiu; o caminho documentado da Valve **apaga o Deck inteiro**. Dual boot que existe é gambiarra da comunidade (particionar SSD ou Windows no microSD) — funciona, mas atualização do SteamOS/Windows pode quebrar o boot, e aí o conserto é recovery.
- Drivers são **separados LCD × OLED, não misturar**: APU, WiFi, Bluetooth, leitor microSD e áudio. OLED exige BIOS vinda do SteamOS 3.6.9+ pro Bluetooth no Windows; áudio Bluetooth no OLED é só saída (sem microfone) nas fontes consultadas.
- Pra diagnóstico: Windows instalado não prova hardware bom nem ruim sozinho. Se o Deck veio com Windows e "não funciona", primeiro teste é recovery SteamOS — muita "placa morta" é só Windows/driver/boot quebrado.

## EmuDeck (só o que ajuda manutenção)

EmuDeck não é emulador: instala/configura emuladores e adiciona jogos ao Steam via Steam ROM Manager. Relevante pra conserto só nisto:

- Atualização de SteamOS/emulador pode quebrar configuração, atalho ou controle — sintoma parece defeito, mas é software. Correção típica: backup dos saves (`Emulation/saves`), abrir EmuDeck no Desktop, atualizar, Manage Emulators → Reset configuration do emulador quebrado; Flatpaks atualizam pela loja Discover.
- Canal Beta/Preview do SteamOS quebra mais que Stable. Deck de conserto: volta pra Stable antes de diagnosticar.
- Re-image apaga EmuDeck/ROMs/saves locais se estiverem no SSD. Antes de apagar qualquer coisa, copie `Emulation/` se der acesso.

## Garantia / RMA

Resumo: **não há venda oficial nem assistência oficial da Valve no Brasil** (verificado em várias fontes BR de 2026; detalhe e fontes em [`seguranca-e-fontes.md`](seguranca-e-fontes.md)). Quem responde é o vendedor/importador, pelo prazo que ele deu por escrito. RMA com a Valve exige conta/comprovante do país de venda e envio internacional — na prática, pra Deck comprado com defeito no Brasil, o caminho é conserto próprio/independente ou acordo com o vendedor. Abrir o Deck: a Valve/iFixit vendem peça e guia pra isso, mas dano causado na abertura não é coberto por garantia nenhuma, e abrir reduz a proteção contra queda (aviso da própria Valve desde o teardown).

## Quando não vale consertar

Conta simples, com preço BR real do conserto (peça + frete/imposto + seu tempo):

- **Placa-mãe morta/curto sem diagnóstico de microsolda** + tela quebrada + bateria inchada ao mesmo tempo: soma passa fácil do valor de um LCD usado funcionando no BR. Vende pra peças.
- **Só placa-mãe** (iFixit já listou US$ 349,99 no lançamento em 2022; preço/estoque atual **não verificado** nesta checagem) importada: geralmente não compensa em LCD; em OLED 1TB, só se o resto estiver perfeito.
- **Tela + bateria juntas** num LCD 64GB: compare com usado funcionando antes de pedir peça.
- **Bateria inchada + carcaça estufada/rachada + tela levantada:** conserto vira bateria + carcaça + talvez tela. Se a placa também não dá sinal, para.
- Vale quase sempre: SSD, analógico/drift, ventoinha, botão/gatilho/bumper, alto-falante, SteamOS corrompido, carregador/cabo, microSD, limpeza/pasta térmica. São baratos e modulares.
- Regra prática: se peça(s) + frete passarem de ~50–60% do preço de um Deck igual usado funcionando (pesquise no dia, preço BR muda rápido), só conserta se houver valor sentimental/estudo — e assumindo isso.

## Primeiros testes quando ele chegar (resumo)

1. Foto de tudo como chegou, etiqueta/modelo, estado da carcaça/tela/parafusos (já foi aberto?).
2. **Não liga no carregador de celular fraco pra concluir nada.** Carregador USB-C PD 45W com 15V/3A direto na porta, sem dock. LED acende?
3. LED piscando ao apertar Power = bateria vazia: carrega ≥15 min antes de tentar ligar.
4. Segurar Power 10s (LCD) / 16s (OLED), soltar, apertar normal.
5. `Vol+` + Power → BIOS aparece? Continue.
6. Imagem em monitor externo via dock/hub USB-C (se tiver) separa tela de placa.
7. Só depois: abrir, desconectar bateria primeiro, inspeção visual, etc.

Árvore completa em [`diagnostico.md`](diagnostico.md).
