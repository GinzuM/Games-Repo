# Arduino — do zero ao projeto que fica ligado em casa

Seção pra virar especialista consultável: placa, programação, eletrônica, peça com preço no Brasil e 200 projetos reais do GitHub verificados. Português direto, sem enrolação. Preços checados em **2026-12-29**; onde não deu pra verificar anúncio concreto, está escrito "estimativa" ou "não verificado" — confira antes de comprar, preço de marketplace muda toda semana.

## Mapa da seção

- [`placas.md`](placas.md) — todos os modelos (Uno R3/R4, Nano, Nano Every, Mega, Leonardo, Micro, Pro Mini, Due, Zero, MKR, Nano 33, Portenta, Giga, clones CH340, ESP32/ESP8266 como primos, Pico/Pico 2): MCU, clock, memória, pinos, tensão, USB, pra que serve e preço BR. Com opinião de qual comprar.
- [`como-programar.md`](como-programar.md) — Arduino IDE 2.x passo a passo, PlatformIO, bibliotecas, drivers USB-serial (CH340/CP210x/FTDI), bootloader, ICSP/Arduino as ISP, upload destrinchado, troubleshooting de erro de gravação, alimentação e Serial Monitor.
- [`eletronica-e-pecas.md`](eletronica-e-pecas.md) — Lei de Ohm sem sofrimento, LED/botão/potenciômetro, sensores (DHT, HC-SR04, PIR, LDR, MPU6050…), relé, transistor/MOSFET, motor/servo/passo e drivers (L298N, ULN2003, A4988), displays, Wi-Fi/Bluetooth/LoRa, protoboard, solda básica e segurança elétrica (220 V só com isolamento, nunca direto).
- [`projetos.md`](projetos.md) — **200 projetos do GitHub verificados** (existência, estrelas, atualização e licença checados em 2026-12-29), por categoria: robótica, automação residencial, IoT, LED/arte, segurança em lab autorizado, jogos/controles, música, drones, CNC/impressora 3D, estação meteorológica, wearables, bibliotecas e outros. Com peças típicas, custo estimado BR e dificuldade.
- [`fontes.md`](fontes.md) — de onde saiu cada preço/spec e o método de verificação dos projetos.

## Como usar (por objetivo)

- **"Nunca mexi, quero começar"** → kit inicial abaixo + trilha Fase 0–1. Não compre placa cara.
- **"Quero automatizar casa"** → ESP32 + [`projetos.md`](projetos.md) (WLED, ESPHome, Tasmota) + relé com segurança em [`eletronica-e-pecas.md`](eletronica-e-pecas.md).
- **"Quero robô"** → Uno/Nano + motor DC + L298N/TB6612 primeiro; quadrúpede (OpenCat/Sesame) é projeto de meses, não de fim de semana.
- **"Quero teclado/controle customizado"** → placa com USB nativo (Pro Micro, Leonardo, Pico, ESP32-S3) em [`placas.md`](placas.md).
- **"Deu erro no upload"** → tabela de troubleshooting em [`como-programar.md`](como-programar.md), na ordem.
- **"Isso é pra segurança/lab"** → categoria própria em [`projetos.md`](projetos.md), só na sua rede/aparelhos ou com autorização escrita — mesma regra de [`../seguranca/`](../seguranca/README.md).

## Kit inicial recomendado (custo total)

Montado avulso em marketplace/loja BR, preços de 2026-12-29 (anúncio ou estimativa rotulada):

| Item | Preço |
|---|---:|
| Uno R3 clone CH340 + cabo USB | R$ 40–70 |
| ESP32 DevKit V1 (segunda placa, pra Wi-Fi) | R$ 35–60 |
| Protoboard 830 pontos | R$ 15–25 |
| Jumpers M-M + M-F (40 de cada) | R$ 30–40 (estimativa) |
| LEDs + resistores sortidos + botões + potenciômetro + buzzer | R$ 40–70 (estimativa, kit) |
| DHT22 + HC-SR04 + LDR + PIR | R$ 55–85 |
| Servo SG90 + motor DC com roda + L298N | R$ 70–110 (estimativa) |
| OLED 0,96" I2C + LCD 16×2 I2C | R$ 55–95 (estimativa) |
| Fonte 5 V/2 A + fonte 12 V/2 A | R$ 40–80 (estimativa) |
| Multímetro básico | R$ 35–90 (estimativa) |
| **Total** | **≈ R$ 415–725** |

Versão enxuta (só Uno + protoboard + jumpers + LED/resistor/botão): **R$ 100–160** e já dá pra fazer a Fase 0–1 inteira. Kit pronto equivalente: R$ 133–135 no Mercado Livre (Uno clone + sensores), R$ 309,90 (Instituto Digital), RoboCore V8 R$ 399–690 (paga manual e placa nacional). Ferro de solda entra depois, quando o primeiro projeto merecer sair da protoboard (R$ 45–120 estimativa).

## Trilha de aprendizado (zero → avançado)

- **Fase 0 — Primeiro piscar (1 dia).** IDE instalada, Blink subindo, LED externo com resistor, botão com `INPUT_PULLUP`, potenciômetro lendo no Serial Monitor. Conceitos: `setup/loop`, digital/analógico/PWM, Lei de Ohm.
- **Fase 1 — Sensor e atuador (1–2 semanas).** DHT22 no LCD/OLED, HC-SR04 medindo distância, servo seguindo potenciômetro, buzzer com `tone()`. Trocar `delay()` por `millis()`. Biblioteca pelo Library Manager e exemplo oficial antes de inventar código.
- **Fase 2 — Projeto que faz algo (2–4 semanas).** Carrinho com L298N e Bluetooth, estação meteorológica com ESP32 publicando via MQTT, fita LED com WLED. Conceitos: I2C/SPI/UART, fonte separada pra motor, GND comum, Wi-Fi + OTA.
- **Fase 3 — Casa e rede (1–3 meses).** ESPHome/Tasmota + Home Assistant, sensor de energia/presença, relé com segurança elétrica de verdade, deep sleep em bateria, PlatformIO com biblioteca versionada e Git.
- **Fase 4 — Especialização (contínuo).** Escolha um trilho: robótica (PID, IMU, ROS), fabricação (GRBL/Marlin, passo a passo calibrado), áudio/MIDI, wearable de baixo consumo, ou hardware hacking em lab autorizado (ver [`../seguranca/`](../seguranca/README.md)). PCB própria e solda SMD moram aqui.
- **Sempre:** um projeto por vez, terminado e documentado (foto, ligação, código no Git). Gaveta de placa sem projeto não é repertório.

## Regras que não se quebram

1. Pino é sinal, não fonte: motor/relé/fita LED têm driver e fonte próprios.
2. 3,3 V não aceita 5 V no pino (ESP32/Pico/Due/MKR/Nano 33) — divisor ou conversor de nível.
3. Rede elétrica (127/220 V) nunca direto em placa/protoboard: só relé/SSR isolado, em caixa, com fusível — ou tomada inteligente pronta.
4. GND comum entre fontes, sempre.
5. Projeto de Wi-Fi/BLE/RF só na sua rede e nos seus aparelhos, ou com autorização escrita.

## Fontes

Resumo em [`fontes.md`](fontes.md); detalhe no fim de cada arquivo.
