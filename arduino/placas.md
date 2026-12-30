# Placas — todos os modelos que importam

Preços checados em **2026-12-29** em lojas/marketplaces BR (Mercado Livre, Curto Circuito, Baú da Eletrônica, RoboCore, MakerHero, KaBuM!, Magazine Luiza). Onde há preço concreto de anúncio, ele aparece; o resto é **faixa de estimativa de mercado** rotulada. Placa original Arduino no Brasil é importada e cara (2–5× o clone); clone/compatível é o padrão do hobby aqui e funciona igual na IDE — o que muda é o chip USB-serial (ver [`como-programar.md`](como-programar.md)).

## Tabela geral

| Placa | MCU | Clock | Flash / RAM | Digitais | Analógicas | PWM | Lógica | USB | Conectividade | Preço BR (2026-12-29) |
|---|---|---:|---|---|---:|---:|---|---|---|---|
| Uno R3 (clone CH340) | ATmega328P | 16 MHz | 32 KB / 2 KB | 14 | 6 | 6 | 5 V | USB-B (CH340) | — | R$ 35–75 (anúncios: R$ 35, R$ 53,50, R$ 65,61–72,90, R$ 75,49) |
| Uno R3 original | ATmega328P | 16 MHz | 32 KB / 2 KB | 14 | 6 | 6 | 5 V | USB-B (ATmega16U2) | — | > R$ 200 (estimativa; importada) |
| Uno R4 Minima | Renesas RA4M1 (Cortex-M4) | 48 MHz | 256 KB / 32 KB | 14 | 6 (14-bit, DAC no A0) | 6 | 5 V | USB-C nativo | CAN (precisa transceiver) | R$ 170–251 (anúncios: R$ 169,95; R$ 251,47; lançamento BR R$ 209) |
| Uno R4 WiFi | RA4M1 + ESP32-S3 | 48 MHz (+240) | 256 KB / 32 KB | 14 | 6 (14-bit, DAC) | 6 | 5 V | USB-C | Wi-Fi 2,4 GHz + BLE 5, matriz LED 12×8, Qwiic | R$ 190–319 (anúncios: R$ 190–258,90; oficial BR R$ 319) |
| Nano (clone) | ATmega328P | 16 MHz | 32 KB / 2 KB | 14 | 8 (A6/A7 só entrada) | 6 | 5 V | Mini-USB/micro (CH340) | — | R$ 32–48 (anúncios: R$ 32,11–47,43) |
| Nano Every | ATmega4809 | 20 MHz | 48 KB / 6 KB | 14 | 8 | 5 | 5 V | Micro-USB (ponte SAMD11) | — | não verificado em loja BR nesta checagem; estimativa R$ 120–220 (importada) |
| Mega 2560 R3 (clone) | ATmega2560 | 16 MHz | 256 KB / 8 KB | 54 | 16 | 15 | 5 V | USB-B (CH340 ou 16U2) | 4× UART | R$ 130–199 (anúncios: R$ 130,11–199; Mega Pro Mini R$ 137,65–180) |
| Leonardo | ATmega32U4 | 16 MHz | 32 KB / 2,5 KB | 20 | 12 | 7 | 5 V | Micro-USB **nativo (HID)** | — | R$ 73–163 (anúncios: R$ 73,22 Pix; kit R$ 163,31) |
| Micro / Pro Micro | ATmega32U4 | 16 MHz | 32 KB / 2,5 KB | 20 | 12 | 7 | 5 V (há 3,3 V/8 MHz) | Micro-USB nativo (HID) | — | Pro Micro R$ 63–70 (anúncio Baú da Eletrônica) |
| Pro Mini | ATmega328P | 16 MHz (5 V) / 8 MHz (3,3 V) | 32 KB / 2 KB | 14 | 6–8 | 6 | 5 V ou 3,3 V | **sem USB** (precisa FTDI/CH340 externo) | — | R$ 28–41 (anúncios: R$ 28,40; R$ 41,40) |
| Due | SAM3X8E (Cortex-M3) | 84 MHz | 512 KB / 96 KB | 54 | 12 (+2 DAC) | 12 | **3,3 V** | 2× USB nativo | — | estimativa R$ 250–400 (pouca oferta BR; não verificado) |
| Zero | SAMD21 (Cortex-M0+) | 48 MHz | 256 KB / 32 KB | 14 | 6 (+1 DAC) | ~12 | 3,3 V | Micro-USB nativo + debugger EDBG | — | não verificado BR; estimativa R$ 250–400 |
| MKR WiFi 1010 | SAMD21 + u-blox NINA-W102 | 48 MHz | 256 KB / 32 KB | 8 (+ analógicos) | 7 (1 DAC) | ~12 | 3,3 V | Micro-USB nativo | Wi-Fi + BLE, chip cripto ECC508, LiPo | R$ 470–529 (anúncios ML/Magalu) |
| MKR (outras) | SAMD21 | 48 MHz | 256 KB / 32 KB | 8 | 7 | ~12 | 3,3 V | Micro-USB | GSM/NB-IoT/LoRaWAN/Sigfox conforme modelo (1010 WiFi, 1400 GSM, 1300/1310 LoRa, 1500 NB, Zero sem rádio) | não verificado BR; estimativa R$ 400–700 |
| Nano 33 IoT | SAMD21 + NINA-W102 | 48 MHz | 256 KB / 32 KB | 14 | 8 | ~11 | 3,3 V | Micro-USB nativo | Wi-Fi + BLE, IMU, cripto | R$ 375,45 (anúncio Magalu, Pix) |
| Nano 33 BLE / BLE Sense | nRF52840 (Cortex-M4) | 64 MHz | 1 MB / 256 KB | 14 | 8 | 10+ | 3,3 V | Micro-USB nativo | BLE 5 (Sense: IMU, microfone, temp/umidade, gestos/cor) | não verificado BR nesta checagem; estimativa R$ 300–500 |
| Nano ESP32 | ESP32-S3 | 240 MHz | 16 MB / 512 KB | 14 | 8 | vários | 3,3 V | USB-C nativo | Wi-Fi + BLE 5 | R$ 198–525 (anúncios ML, importação) — caro perto de ESP32 genérico |
| Portenta H7 | STM32H747 dual (M7+M4) | 480/240 MHz | 2 MB + 16 MB QSPI / 1 MB + 8 MB SDRAM | via conector alta densidade | vários | vários | 3,3 V | USB-C (vídeo/OTG) | Wi-Fi + BLE, Ethernet via carrier | não verificado BR; lá fora ~US$ 110 → estimativa R$ 900–1.400 importada |
| Giga R1 WiFi | STM32H747 dual | 480/240 MHz | 2 MB + 16 MB / 1 MB + 8 MB | 76 | 12 | vários | 3,3 V | USB-C | Wi-Fi + BLE, display/câmera, CAN | não verificado BR; loja oficial €77,90 → estimativa R$ 700–1.100 importada |
| ESP32 DevKit V1 (primo) | ESP32 dual Xtensa | 240 MHz | 4 MB / 520 KB | ~25 utilizáveis | 15 (ADC2 conflita c/ Wi-Fi) | 16 canais | **3,3 V** | Micro-USB (CP210x/CH340) | Wi-Fi + Bluetooth/BLE | R$ 35–60 (anúncios: R$ 38,88; R$ 41,69; R$ 45) |
| ESP8266 NodeMCU (primo) | ESP8266 | 80/160 MHz | 4 MB / 80 KB | ~9 utilizáveis | 1 | vários | 3,3 V | Micro-USB (CH340/CP210x) | Wi-Fi | R$ 35–65 (anúncios: R$ 35; R$ 64,90) |
| Raspberry Pi Pico (comparação) | RP2040 dual Cortex-M0+ | 133 MHz | 2 MB / 264 KB | 26 | 3 | 16 canais | 3,3 V | Micro-USB nativo | — (Pico W: Wi-Fi/BLE) | estimativa R$ 40–70 |
| Raspberry Pi Pico 2 / 2 W | RP2350 dual M33/RISC-V | 150 MHz | 4 MB / 520 KB | 26 | 3 | 24 canais | 3,3 V | Micro-USB nativo | 2 W: Wi-Fi + BLE | Pico 2 R$ 59,75–71,90; Pico 2 W R$ 85,40–89,90 (RoboCore) |

## Qual comprar (opinião direta)

- **Primeira placa pra aprender eletrônica:** Uno R3 clone CH340 (R$ 40–70). Todo tutorial, shield e biblioteca assume Uno; 5 V perdoa erro de iniciante. Original só se fizer questão da marca — eletricamente é a mesma coisa.
- **Projeto que vai ficar montado/pequeno:** Nano clone (mesmo cérebro do Uno, cabe em protoboard) ou Pro Mini (mais barato, mas precisa adaptador USB-serial pra gravar).
- **Qualquer coisa com Wi-Fi/Bluetooth:** ESP32 DevKit. Custa metade de um Uno original, tem 100× a RAM e programa na mesma IDE. O preço: lógica 3,3 V (sensor 5 V precisa divisor/conversor) e pino com pegadinha (strapping pins, ADC2 com Wi-Fi).
- **Teclado/mouse/joystick USB customizado:** Leonardo, Micro/Pro Micro ou ESP32-S3/Pico — precisa USB nativo (HID). Uno/Nano comum **não** faz HID sem gambiarra.
- **Muito pino / impressora 3D / CNC antiga:** Mega 2560. Pra projeto novo grande, Giga/Portenta só se o orçamento aguentar importação — no Brasil quase nunca compensa frente a ESP32-S3 + expansor I2C.
- **Uno R4:** ótima placa (5 V, USB-C, DAC, CAN, matriz LED na WiFi), mas no Brasil custa 4–6× um ESP32. Compre se quer shield Uno + Wi-Fi sem sair do ecossistema, ou pra aula.
- **Nano 33/MKR/Portenta/Giga:** ecossistema Arduino IoT Cloud e sensores onboard são legais, mas o preço BR mata. Só com projeto que exija exatamente aquilo (BLE de baixo consumo, cripto, dual-core).
- **Pico/Pico 2:** melhor custo-benefício pra aprender MicroPython e pra projeto que precisa de PIO (sinal customizado), USB HID e muita RAM barata. Não é Arduino, mas a IDE/PlatformIO trata igual.

## Clones e o chip USB-serial (o que realmente muda)

Clone não é pirataria de placa: o hardware Arduino é open source; o que não pode é usar a marca/logo como se fosse original. Na prática:

- **ATmega16U2** (original e clone bom): USB nativo de verdade, driver vem com a IDE, dá até pra reprogramar como HID com firmware alternativo.
- **CH340/CH341** (clone barato, o mais comum no BR): precisa driver próprio no Windows (ver [`como-programar.md`](como-programar.md)), sem HID. Funciona perfeitamente pra programar.
- **CP2102/CP2104** (muito ESP32/NodeMCU): driver da Silicon Labs, estável.
- **FTDI FT232** (Pro Mini adaptador, placa antiga): driver oficial; cuidado com FTDI falsificado antigo que bricava com driver novo — hoje é raro.

Regra: antes de comprar, olhe a foto e ache o chip perto do conector USB. Se o anúncio não diz, assuma CH340.

## Tensão lógica: o erro que queima placa

- **5 V** (Uno, Nano, Mega, Leonardo, Pro Mini 5 V, Uno R4): pino aguenta sinal 5 V, sensor/módulo 5 V liga direto.
- **3,3 V** (ESP32, ESP8266, Pico, Due, Zero, MKR, Nano 33, Giga, Portenta): **5 V no pino pode queimar**. Sensor alimentado em 5 V com saída digital (HC-SR04 echo, módulo relé, etc.) precisa divisor resistivo ou conversor de nível. Alimentar o módulo em 3,3 V quando ele aceita resolve metade dos casos.
- Corrente por pino: Uno/Nano ~20 mA recomendado (40 mA absoluto), Uno R4 8 mA, ESP32 ~12–20 mA. Pino não alimenta motor, relé nem fita LED — pino manda sinal, quem alimenta é fonte/driver/transistor (ver [`eletronica-e-pecas.md`](eletronica-e-pecas.md)).

## Onde comprar no Brasil

Mercado Livre e Shopee (clone barato, confira reputação e chip USB), Curto Circuito, Baú da Eletrônica, MakerHero (revendedora oficial Arduino no BR), RoboCore (BlackBoard Uno nacional + Pico), FilipeFlop, Eletrogate, KaBuM! (kit), Magazine Luiza (marketplace, preço varia muito). AliExpress sai mais barato em volume, mas some imposto de importação e prazo — pra 1 placa, loja BR costuma empatar.

## Fontes

Preços e specs checados em 2026-12-29: anúncios Mercado Livre/Magazine Luiza/KaBuM! (Uno R3, Uno R4 Minima/WiFi, Nano, Mega, Leonardo, MKR WiFi 1010, Nano 33 IoT, Nano ESP32), Curto Circuito (Uno R3 R$ 65,61–72,90, Uno SMD CH340 R$ 53,50, Nano R$ 42,80, Pro Mini R$ 28,40, Mega Pro Mini R$ 174,50), Baú da Eletrônica (Leonardo R$ 73,22 Pix, Nano R$ 32,11 Pix, Pro Micro R$ 63 Pix), RoboCore (Pico 2 R$ 59,75 Pix, Pico 2 W R$ 85,40 Pix), MakerHero (Mega Pro Mini R$ 137,65), loja oficial Arduino (Giga R1 €77,90, Nano Every specs), datasheets Uno R4 (RA4M1 48 MHz, 256 KB/32 KB, matriz 12×8, Qwiic), Engenhariae (Uno R4 WiFi oficial BR R$ 319, Minima R$ 209). Faixa marcada "estimativa" não foi verificada em anúncio nesta data.
