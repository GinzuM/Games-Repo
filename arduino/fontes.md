# Fontes e método

Checagem feita em **2026-12-29**. Preço de marketplace muda sem aviso; trate faixa como ordem de grandeza e confira o anúncio antes de comprar.

## Preços verificados em anúncio/loja BR (2026-12-29)

- **Uno R3 clone:** R$ 35 (Maker House VR), R$ 53,50 Uno SMD CH340 e R$ 65,61–72,90 Uno R3 + cabo (Curto Circuito), R$ 75,49 (Mercado Livre). Faixa de referência R$ 40–70 clone / >R$ 200 original (comparativo Tecnologia Moderna, set/2026).
- **Uno R4 Minima:** R$ 169,95 e R$ 251,47 (Buscapé/Magalu); lançamento oficial BR R$ 209 (Engenhariae/MakerHero). **Uno R4 WiFi:** R$ 190–258,90 (Magalu/Mercado Livre), R$ 242,16 KaBuM! (esgotado), oficial BR R$ 319.
- **Nano clone:** R$ 32,11 Pix (Baú da Eletrônica), R$ 38,25–47,43 (Magalu), R$ 42,80 (Curto Circuito). **Pro Mini:** R$ 28,40 (Curto Circuito), R$ 41,40 (Magalu). **Pro Micro:** R$ 63 Pix (Baú). **Leonardo:** R$ 73,22 Pix (Baú).
- **Mega 2560 clone:** R$ 130,11–199 (Magalu); Mega Pro Mini R$ 137,65 (MakerHero), R$ 149,90–180 (ML/Magalu), R$ 174,50 (Curto Circuito).
- **MKR WiFi 1010:** R$ 469,61 (Mercado Livre), R$ 529,41 (Magalu). **Nano 33 IoT:** R$ 375,45 Pix (Magalu). **Nano ESP32:** R$ 197,73–524,96 (Mercado Livre, importação).
- **ESP32 DevKit:** R$ 38,88 e R$ 45 (Mercado Livre via Nerd Caseiro, jul/2026), R$ 41,69 (anúncio dez/2026), faixa R$ 35–60. **ESP8266 NodeMCU:** R$ 35 (referência) a R$ 64,90 (Potência Elétrica); Wemos D1 Mini Pro R$ 51,90.
- **Pico 2:** R$ 59,75 Pix / R$ 62,90 (RoboCore), R$ 71,90 (Potência Elétrica). **Pico 2 W:** R$ 85,40 Pix / R$ 89,90 (RoboCore).
- **Peças:** HC-SR04 R$ 12,90, LDR R$ 5,90 (Potência Elétrica); DHT22 R$ 22 (Maker House VR), faixa R$ 13–20 e BMP280 R$ 6–15 (Tecnologia Moderna); sensor de solo capacitivo R$ 27,99, relé 1 canal R$ 13,49, válvula solenoide 12 V R$ 38,90 (Nerd Caseiro).
- **Kits:** Uno iniciante R$ 133,22–135 (Mercado Livre), Kit Uno 5 R$ 309,90 (Instituto Digital), RoboCore Kit Iniciante V8 R$ 399 KaBuM! (esgotado) / R$ 690,09 Pix (marketplace).

## Não verificado / estimativa

Nano Every, Due, Zero, Nano 33 BLE/Sense, MKR (exceto WiFi 1010), Portenta H7 e Giga R1 WiFi **não tiveram preço BR verificado em anúncio nesta checagem** — a faixa em [`placas.md`](placas.md) é estimativa a partir do preço lá fora (loja oficial Arduino: Giga R1 €77,90; referências ~US$ 20–27 Uno R4, ~US$ 25 Nano 33 IoT, ~US$ 40 MKR WiFi 1010, ~US$ 75 Giga, ~US$ 110 Portenta H7) com importação. Peça avulsa marcada "estimativa" em [`eletronica-e-pecas.md`](eletronica-e-pecas.md) idem: faixa típica de marketplace BR, sem anúncio individual conferido. Custo de projeto em [`projetos.md`](projetos.md) é estimativa por categoria, não orçamento item a item.

## Specs

Datasheets e loja oficial Arduino (Uno R4 Minima/WiFi: RA4M1 Cortex-M4 48 MHz, 256 KB flash, 32 KB SRAM, 8 KB EEPROM, 14 digitais/6 PWM/6 analógicas 14-bit, DAC no A0, matriz LED 12×8 e Qwiic na WiFi, 8 mA/pino; Nano Every: ATmega4809 20 MHz, 48 KB/6 KB, 14 digitais, 8 analógicas, 5 PWM; Giga R1: STM32H747 dual 480/240 MHz, 2 MB flash, 1 MB RAM, 76 GPIO), comparativos de placa (Cockpit Suite, Waveshare docs) e documentação oficial Arduino/PlatformIO/Espressif para IDE, driver, bootloader e upload.

## Projetos do GitHub — método

Via conector GitHub (`/opt/hatch/bin/github`, MCP oficial), em 2026-12-29:

1. **53 buscas** `search_repositories` por categoria (ex.: `arduino robot stars:>200`, `esp32 home automation`, `topic:arduino stars:>1000`, `topic:esp32 stars:>1000`, `awesome arduino`, `esp32 weather`, `arduino synthesizer`, `grbl cnc arduino`, `esp32 drone`, `arduino led cube`…), 30 resultados por busca.
2. **509 repositórios únicos** após deduplicar. Excluídos: irrelevantes pro tema (engine de jogo de PC, coleção de livros), arquivados, app companheiro sem firmware, e jammer de RF (interferência ilegal no Brasil — não entra como recomendação).
3. **200 selecionados** por categoria, ordenados por estrelas dentro da categoria, com teto por categoria pra não virar só automação/IoT.
4. **Licença:** `get_file_contents` no arquivo `LICENSE`/`LICENSE.md`/`LICENSE.txt`/`COPYING`/`LICENCE` da raiz de cada um dos 200 — 171 com arquivo (MIT 69, GPL-3.0 38, Apache-2.0 14, CC 6, AGPL-3.0 5, GPL-2.0 4, BSD 3, LGPL 4, ISC/EUPL/Unlicense 1 cada, 25 com arquivo não classificado automaticamente) e 29 sem arquivo na raiz (marcados na tabela; licença pode estar no README/subpasta).
5. Estrelas e data de atualização são as retornadas pela busca em 2026-12-29. Descrição é a do próprio repositório, resumida — não é avaliação independente de qualidade. Antes de montar: leia README, issues e confira se a peça principal existe em loja BR.
