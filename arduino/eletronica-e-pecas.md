# Eletrônica e peças — o mínimo pra não queimar nada (e o resto pra construir)

Preços BR checados em **2026-12-29** onde há anúncio concreto; o resto é **estimativa de mercado** rotulada (peça genérica em Mercado Livre/loja de eletrônica, sem frete). Peça avulsa em loja física de eletrônica costuma custar 2–3× o marketplace; em kit sai mais barato por peça.

## Os 4 conceitos que resolvem 90%

1. **Tensão (V), corrente (A), resistência (Ω) — Lei de Ohm: V = R × I.** É só isso. LED vermelho cai ~2 V; alimentando em 5 V sobram 3 V pro resistor; querendo 15 mA: R = 3 / 0,015 = **200 Ω** → usa 220 Ω (valor comercial). Resistor de 220 Ω com LED em 5 V é o par que você vai usar pra sempre.
2. **GND é referência.** Todo sinal é "tensão em relação ao GND". Duas fontes sem GND comum = circuito maluco.
3. **Pino digital** lê/escreve 0 ou 5 V (3,3 V no ESP/Pico). **Pino analógico** lê tensão e converte em número (Uno: 0–1023 pra 0–5 V). **PWM** finge tensão média ligando/desligando rápido (`analogWrite`, 0–255) — controla brilho de LED e velocidade de motor.
4. **Corrente tem limite.** Pino entrega ~20 mA. LED ok; motor, relé, fita LED, buzzer grande: quem entrega corrente é transistor/MOSFET/driver/fonte, o pino só manda o sinal.

## Componentes básicos

| Peça | Pra quê | Dica prática | Preço BR |
|---|---|---|---|
| Resistor (220 Ω, 1 kΩ, 10 kΩ) | limitar corrente, pull-up/down, divisor | compre kit sortido, não avulso | kit 300–600 un. R$ 25–45 (estimativa) |
| LED 5 mm | saída visual, debug | perna longa = ânodo (+); sempre com resistor | kit 100 un. R$ 15–30 (estimativa) |
| LED RGB / endereçável WS2812B | cor, efeito, matriz | WS2812B: 60 mA/LED no branco máximo — fonte dimensionada | fita 1 m 60 LEDs R$ 40–80 (estimativa) |
| Botão (push-button) | entrada digital | use `INPUT_PULLUP` interno: botão entre pino e GND, sem resistor externo; trate bounce (debounce por software) | kit R$ 10–20 (estimativa) |
| Potenciômetro 10 kΩ | entrada analógica, ajuste | pontas em 5 V/GND, meio no analógico | R$ 3–8 un. (estimativa) |
| Buzzer ativo/passivo | som, alarme | ativo só liga/desliga; passivo faz nota com `tone()` | R$ 5–15 (estimativa) |
| Capacitor (100 nF, 100–1000 µF) | desacoplamento, estabilizar fonte de motor | 100 nF perto do CI; eletrolítico grande na entrada do motor/servo | kit R$ 20–40 (estimativa) |
| Diodo 1N4007 | proteção contra retorno de relé/motor (flyback) | em paralelo invertido com a bobina do relé/motor DC | kit R$ 10–20 (estimativa) |
| Transistor 2N2222/BC547, MOSFET IRLZ44N/IRF520 | chavear carga maior que o pino aguenta | MOSFET logic-level (IRLZ44N) pra PWM de motor/fita 12 V; IRF520 comum não abre direito em 3,3 V | R$ 3–12 un. (estimativa) |
| Protoboard 400/830 pontos | montar sem soldar | trilhos laterais = +/−; coluna de 5 furos é o mesmo nó | R$ 15–25 (anúncios/kit) |
| Jumpers M-M, M-F, F-F | ligar tudo | tenha os 3 tipos; jumper ruim = defeito fantasma | kit 40 un. R$ 15–20 (estimativa) |
| Fonte 5 V/2 A, 12 V/2 A | alimentar projeto fora do USB | confira polaridade antes de plugar | R$ 20–45 (estimativa) |
| Multímetro | medir tensão/continuidade/corrente | a ferramenta nº 1; sem ele você está adivinhando | R$ 35–90 (estimativa) |
| Ferro de solda 40–60 W + estanho | sair da protoboard pra placa definitiva | solda boa é brilhante e cônica; treine em sucata | R$ 45–120 (estimativa) |

**Pull-up/pull-down:** pino de entrada solto "flutua" e lê ruído. Pull-up mantém em 5 V até o botão ligar no GND (leitura invertida: apertado = LOW). O Arduino/ESP tem pull-up interno (`pinMode(pino, INPUT_PULLUP)`) — use sempre que der.

**Divisor resistivo:** pra ler tensão maior que a do pino ou sinal 5 V em placa 3,3 V: dois resistores em série, lê no meio. Ex.: 5 V → 1 kΩ → nó (3,3 V aprox. com 2 kΩ pro GND) → GND. É o adaptador pobre e funciona.

## Sensores (os que você vai usar de verdade)

| Sensor | Mede | Interface | Cuidados | Preço BR |
|---|---|---|---|---|
| DHT11 / DHT22 | temperatura + umidade | 1 fio digital (lib DHT) | DHT11 é impreciso (±2 °C); DHT22 (±0,5 °C) vale a diferença; leitura lenta (~2 s) | DHT22 R$ 13–22 (anúncios: R$ 22; faixa R$ 13–20) |
| DS18B20 | temperatura (à prova d'água existe) | OneWire | ótimo pra líquido/solo; resistor 4,7 kΩ de pull-up | R$ 15–25 (estimativa; versão sonda ~R$ 25) |
| HC-SR04 | distância ultrassom 2–400 cm | trigger/echo digital | echo é 5 V — em ESP32/Pico use divisor; não mede bem tecido/espuma | R$ 12,90 (anúncio) |
| PIR HC-SR501 | movimento (infravermelho) | digital | ajuste sensibilidade/tempo nos trimpots; espera ~1 min pra estabilizar | R$ 15–25 (estimativa) |
| LDR | luz | analógico (divisor com 10 kΩ) | leitura relativa, não é lux calibrado | R$ 5,90 (anúncio) |
| MPU6050 | acelerômetro + giroscópio 6 eixos | I2C | calibrar offset; pra ângulo estável use filtro complementar/Kalman ou BNO055 (mais caro, já funde) | R$ 25–45 (estimativa) |
| BMP280/BME280 | pressão (+ umidade no BME) | I2C/SPI | BME280 é o sensor de estação meteorológica; cuidado com clone que é só BMP | R$ 6–15 BMP280 (faixa anunciada); BME280 R$ 25–45 (estimativa) |
| Sensor de solo capacitivo | umidade da terra | analógico | capacitivo dura; o resistivo (garfo) corrói em semanas | R$ 27,99 (anúncio) |
| RC522 / PN532 | RFID/NFC 13,56 MHz | SPI / I2C | RC522 barato pra cartão/tag; PN532 lê celular/NFC de verdade | RC522 R$ 25–40 (estimativa) |
| Encoder rotativo KY-040 | giro + clique | digital (interrupção) | trate bounce; ótimo pra menu/volume | R$ 12–25 (estimativa) |
| Joystick analógico | 2 eixos + botão | 2× analógico | zona morta no centro é obrigatória | R$ 15–30 (estimativa) |
| INA219 / SCT-013 | corrente/energia | I2C / analógico | medir consumo da casa é projeto clássico (ver projetos) | R$ 30–70 (estimativa) |

## Atuadores: motor, servo, relé

| Peça | Pra quê | Driver/controle | Cuidados | Preço BR |
|---|---|---|---|---|
| Servo SG90 (9 g) | ângulo 0–180°, garra, pan/tilt | sinal PWM da lib Servo; alimentação 5 V separada se >2 servos | SG90 puxa ~500 mA travado; USB não aguenta vários | R$ 18–35 (estimativa) |
| Servo MG996R | torque maior | idem, fonte 5–6 V/2 A+ | clone varia muito de qualidade | R$ 45–80 (estimativa) |
| Motor DC + caixa de redução | robô, carrinho | ponte H L298N (barata, esquenta, perde ~2 V) ou TB6612FNG (melhor, MOSFET) | nunca direto no pino; capacitor no motor reduz ruído | kit 2 motores+rodas R$ 45–80; L298N R$ 25–40 (estimativas) |
| Motor de passo 28BYJ-48 | giro preciso barato | driver ULN2003 (vem junto) | fraco e lento, perfeito pra aprender | kit R$ 30–50 (estimativa) |
| Motor de passo NEMA 17 | CNC, impressora 3D | A4988 / DRV8825 / TMC2209 (silencioso) | ajustar corrente no trimpot do driver ou queima; fonte 12 V | motor R$ 70–130; driver R$ 15–45 (estimativas) |
| Módulo relé 1/2/4 canais | ligar carga AC/DC isolada | pino digital (muitos são active-LOW) | ver segurança abaixo; relé mecânico tem limite de ciclos, SSR pra chavear rápido | 1 canal R$ 13,49 (anúncio); 4 canais R$ 35–60 (estimativa) |
| Bomba/válvula solenoide 12 V | irrigação, água | MOSFET/relé + diodo flyback + fonte 12 V | válvula R$ 38,90 (anúncio); água longe da eletrônica | — |

## Displays

| Display | Interface | Uso | Preço BR |
|---|---|---|---|
| LCD 16×2 + módulo I2C | I2C (2 fios) | texto simples, menu | R$ 30–50 com módulo (estimativa) |
| OLED 0,96" SSD1306 128×64 | I2C/SPI | gráfico, ícone, o queridinho do ESP32 | R$ 25–45 (estimativa) |
| TFT colorido 1,8–3,5" (ILI9341/ST7789) | SPI | interface rica, jogo | R$ 60–150 (estimativa) |
| E-paper 2,9–7,5" | SPI | relógio/estação, consome ~zero parado | R$ 120–350 (estimativa) |
| Matriz LED 8×8 MAX7219 / HUB75 | SPI / paralelo | relógio, placar, arte | R$ 25–60 (8×8, estimativa) |
| Display 7 segmentos TM1637 | 2 fios | número grande e barato | R$ 15–30 (estimativa) |

Bibliotecas: LiquidCrystal_I2C, Adafruit SSD1306, U8g2 (monocromático em geral), TFT_eSPI, LVGL (interface de verdade), FastLED (LED endereçável).

## Comunicação

| Módulo | Pra quê | Nota | Preço BR |
|---|---|---|---|
| ESP32/ESP8266 (placa inteira) | Wi-Fi + BLE | hoje é mais barato e fácil que shield Wi-Fi pra Uno | ver [`placas.md`](placas.md) |
| HC-05/HC-06 | Bluetooth serial clássico | HC-05 é mestre/escravo; não fala com iPhone (BLE sim) | R$ 35–60 (estimativa) |
| nRF24L01+ | rádio 2,4 GHz ponto a ponto | barato, alcance curto; versão PA+LNA vai longe | R$ 15–35 (estimativa) |
| LoRa SX1276/SX1262 (Ra-02, Heltec, TTGO) | km de alcance, pouca banda | Meshtastic, sensor rural; respeite faixa/potência permitida no BR (915 MHz) | R$ 60–180 (estimativa) |
| Módulo Ethernet W5100/W5500 | rede cabeada no Uno/Mega | W5500 é melhor e mais barato hoje | R$ 45–80 (estimativa) |
| GPS NEO-6M/NEO-M8N | posição/hora | precisa céu aberto; primeira fix demora | R$ 45–90 (estimativa) |
| RTC DS3231 | relógio preciso com bateria | muito melhor que DS1307; I2C | R$ 20–35 (estimativa) |
| Cartão SD (módulo SPI) | log de dados | formatar FAT32; nível 3,3 V no cartão | R$ 15–30 (estimativa) |

Barramentos que você precisa reconhecer: **I2C** (SDA/SCL, vários dispositivos, endereço por chip — rode um scanner I2C quando não responder), **SPI** (MOSI/MISO/SCK/CS, rápido, um CS por dispositivo), **UART/Serial** (TX↔RX cruzado, baud igual), **OneWire** (DS18B20), **PWM** e **analógico** já vistos.

## Solda básica (sair da protoboard)

Ferro 40–60 W com ponta fina, estanho 0,5–0,8 mm com fluxo, suporte e esponja/palha de latão. Aqueça a junta (ilha + perna do componente) por 1–2 s, encoste o estanho na junta (não na ponta do ferro), retire o estanho, depois o ferro. Junta boa: brilhante, cônica, abraçando a perna. Junta fria (fosca, bolinha) = mau contato intermitente. Ventilação: fumaça de fluxo não é pra respirar de perto. Placa perfurada (perfboard) é o passo intermediário; PCB encomendada (JLCPCB/PCBWay ou nacional) é o passo final de projeto que deu certo.

## Segurança elétrica (ler antes de ligar qualquer coisa na tomada)

- **Curto-circuito:** 5 V encostando no GND esquenta fio, derrete protoboard e pode queimar a porta USB do PC. Confira ligação com tudo desligado; ligue, observe, desligue ao primeiro cheiro de queimado.
- **Polaridade:** LED, capacitor eletrolítico, módulo e bateria têm lado. Invertido: não funciona, esquenta ou estoura (capacitor eletrolítico estoura de verdade).
- **220/127 V (rede elétrica): NUNCA direto na placa, protoboard ou jumper.** Só através de módulo relé/SSR próprio pra isso, com isolamento, caixa fechada, fio dimensionado e fusível. Protoboard não é feita pra tensão de rede — nem "só pra testar rapidinho". Se não tem certeza absoluta do que está fazendo, use tomada inteligente pronta (Sonoff/Tuya com Tasmota/ESPHome) em vez de montar relé de rede na bancada.
- **Bateria LiPo:** não fure, não dobre, não carregue sem circuito de carga próprio (TP4056 pra 1S), não deixe carregando sozinha. LiPo inchada é lixo especial, não vai pro lixo comum.
- **Motor/fonte:** corrente de partida é várias vezes a nominal; fonte subdimensionada reseta a placa e você culpa o código.
- Trabalhe com uma mão só perto de circuito energizado de rede, sem anel/corrente, bancada seca. Projeto de automação que fica ligado 24 h em casa merece caixa, fusível e teste supervisionado antes de virar "instalação".

## Onde comprar peça no Brasil

Mercado Livre/Shopee (genérico barato), Curto Circuito, Baú da Eletrônica, FilipeFlop, Eletrogate, MakerHero, RoboCore, Mamute Eletrônica, Instituto Digital. Kit iniciante pronto: R$ 133–135 (Mercado Livre, Uno clone + sensores), R$ 309,90 (Instituto Digital), RoboCore Kit Iniciante V8 R$ 399 (KaBuM!, esgotado na checagem) a R$ 690,09 Pix (marketplace) — o kit caro paga manual/suporte e placa nacional, não peça.

## Fontes

Anúncios checados em 2026-12-29: HC-SR04 R$ 12,90 e LDR R$ 5,90 (Potência Elétrica), DHT22 R$ 22 (Maker House VR) e faixa R$ 13–20, BMP280 R$ 6–15, sensor de solo capacitivo R$ 27,99, relé 1 canal R$ 13,49, válvula solenoide 12 V R$ 38,90, kits iniciante R$ 133,22–135 / R$ 309,90 / R$ 399–690,09. Todo o resto é estimativa de mercado rotulada, sem verificação item a item nesta data.
