# Como programar — IDE, upload, driver, bootloader e troubleshooting

## O modelo mental (30 segundos)

Você escreve um **sketch** (`.ino`, C++ simplificado com `setup()` que roda 1× e `loop()` que repete pra sempre). A IDE compila pra linguagem de máquina da placa e **sobe (upload)** pela USB usando um programinha já gravado na placa chamado **bootloader**. Depois do upload, a placa roda sozinha — pode tirar do PC e alimentar por fonte/bateria. Não tem sistema operacional, não tem "fechar o programa": ligou, rodou.

## Arduino IDE 2.x passo a passo

1. Baixe em arduino.cc (Windows/macOS/Linux, grátis). No Windows, instale também os drivers que o instalador oferece.
2. Plugue a placa. Abra **Tools/Ferramentas → Board/Placa** e escolha o modelo exato (ex.: "Arduino Uno", "Arduino Nano", "ESP32 Dev Module" — ESP32/Pico precisam instalar o core antes, ver abaixo).
3. **Tools → Port/Porta**: escolha a porta que apareceu quando plugou (COM3, COM5… no Windows; `/dev/ttyUSB0` ou `/dev/ttyACM0` no Linux; `/dev/cu.usbserial-…` no Mac). Se não sabe qual é, desplugue, veja qual some, replugue.
4. Abra **File → Examples → 01.Basics → Blink**, clique na seta **Upload** (→). LED da placa (pino 13) piscando = tudo funcionando.
5. Escreva seu código, **Verify** (✓ compila sem subir) pra caçar erro de sintaxe, **Upload** pra gravar.
6. **Tools → Serial Monitor** (ou Ctrl+Shift+M) pra ver `Serial.print()`. A velocidade (baud) do monitor tem que ser a mesma do `Serial.begin(115200)` no código, senão sai lixo.

### Instalar suporte a ESP32 / ESP8266 / Pico na IDE

- **ESP32:** File → Preferences → "Additional boards manager URLs" cole a URL do core arduino-esp32 (está no README de `espressif/arduino-esp32` no GitHub), depois Tools → Board → Boards Manager → procure "esp32" → Install. É download grande (~1–2 GB com toolchain), demora.
- **ESP8266:** mesmo caminho, core `esp8266/Arduino`.
- **Pico/RP2040/RP2350:** Boards Manager → "Raspberry Pi Pico/RP2040" (core do Earle Philhower) ou o oficial da Arduino (Nano RP2040 Connect).
- Placa nova da Arduino (Uno R4, Nano 33, MKR, Giga): Boards Manager → pacote da família (ex.: "Arduino UNO R4 Boards").

## PlatformIO (quando o projeto cresce)

Extensão do VS Code, grátis. Vale a pena quando: projeto com várias bibliotecas versionadas, mais de uma placa, Git de verdade, teste unitário, ou firmware grande (Marlin, WLED, ESPHome usam). Você declara placa e bibliotecas num `platformio.ini` e ele baixa tudo sozinho:

```ini
[env:uno]
platform = atmelavr
board = uno
framework = arduino
lib_deps = adafruit/Adafruit SSD1306 @ ^2.5.0
```

Comandos: `pio run` compila, `pio run -t upload` sobe, `pio device monitor` abre serial. Pra primeiro projeto, IDE 2.x é menos atrito; PlatformIO é o passo seguinte natural.

Alternativas: **Arduino CLI** (`arduino-cli compile/upload`, pra script/CI), **Wokwi** (simulador online de Uno/ESP32/Pico, ótimo pra testar sem hardware), **Tinkercad Circuits** (simulador pra iniciante absoluto).

## Bibliotecas

- **Library Manager** (ícone de livro na IDE 2.x, ou Sketch → Include Library → Manage Libraries): procure, instale, e use os exemplos que vêm junto (File → Examples → nome da lib). Exemplo da lib é a documentação que funciona.
- **.zip:** Sketch → Include Library → Add .ZIP Library. Só de fonte confiável (GitHub do autor).
- **Manual:** descompactar em `Documentos/Arduino/libraries/`.
- Conflito de versão é o erro clássico: duas libs com mesmo nome, ou lib antiga pra placa nova. Anote versão que funcionou (PlatformIO resolve isso com `lib_deps` versionado).
- Biblioteca boa pra conhecer: Servo, Wire (I2C), SPI, EEPROM (vem com a IDE); Adafruit SSD1306/GFX (OLED), LiquidCrystal_I2C (LCD), DHT sensor library, FastLED/NeoPixel (LED endereçável), ArduinoJson, PubSubClient (MQTT), WiFiManager (ESP), IRremote, AccelStepper, TFT_eSPI/LVGL (display colorido).

## Drivers USB-serial (placa não aparece na porta)

| Chip na placa | Onde aparece | Driver |
|---|---|---|
| ATmega16U2 | Uno/Mega original | vem com a IDE |
| CH340/CH341 | clone Uno/Nano, muito ESP8266 | driver WCH (site oficial wch.cn / fabricante); no Linux já vem no kernel (`ch341`), no Windows moderno às vezes instala sozinho |
| CP2102/CP2104 | ESP32 DevKit, NodeMCU | driver Silicon Labs (CP210x Universal) |
| FT232 (FTDI) | adaptador Pro Mini, placa antiga | driver FTDI oficial |
| USB nativo (Leonardo, Pico, ESP32-S3, Uno R4) | — | sem driver (CDC/HID padrão); no Windows antigo pode pedir o `.inf` da IDE |

Linux: se a porta aparece mas dá "permission denied", seu usuário precisa estar no grupo `dialout`: `sudo usermod -aG dialout $USER` e relogar. Cabo USB só de carga (sem dados) é causa real de "placa não aparece" — troque o cabo antes de culpar driver.

## Upload tintin por tintin (o que acontece)

1. IDE compila o sketch e gera um `.hex`/`.bin`.
2. IDE abre a porta serial e pulsa o reset da placa (via linha DTR).
3. Bootloader acorda e espera ~1 s por dados; a ferramenta de gravação (**avrdude** no AVR, **esptool** no ESP, arrastar-e-soltar UF2 no Pico) envia o programa.
4. Bootloader grava na flash, confere e pula pro seu código. LED TX/RX pisca durante.

Detalhes que importam: pino **0/1 (RX/TX)** ocupado por sensor/módulo pode travar upload no Uno/Nano — desplugue o que estiver no 0/1 pra gravar. No ESP32, alguns clones precisam segurar **BOOT** e apertar **EN/RESET** pra entrar em modo de gravação (a IDE avisa "Connecting…"). No Pico, segure **BOOTSEL** plugando o USB: ele vira pendrive, você arrasta o `.uf2`.

## Bootloader e gravação via ICSP / Arduino as ISP

Bootloader é só um programa gravado no começo da flash que permite upload por USB/serial. Sem ele (chip virgem, Pro Mini sem, bootloader corrompido), grava-se via **ICSP** (6 pinos: MOSI, MISO, SCK, RESET, VCC, GND):

1. Pegue um Uno/Nano funcionando, abra **File → Examples → ArduinoISP**, suba pra ele. Ele vira o gravador.
2. Ligue ICSP do gravador no ICSP da placa alvo (ou nos pinos equivalentes), com capacitor 10 µF entre RESET e GND do gravador (pra ele não resetar no meio) — nas placas novas o sketch já lida melhor, mas o capacitor continua sendo o truque clássico.
3. Na IDE: Tools → Board = placa **alvo**, Tools → Programmer = "Arduino as ISP".
4. **Tools → Burn Bootloader** grava o bootloader; ou **Sketch → Upload Using Programmer** grava seu sketch direto (apaga o bootloader — upload por USB para de funcionar até regravar bootloader, em troca ganha ~0,5–2 KB de flash).
5. Gravador dedicado (USBasp, ~R$ 30–60 estimativa BR) faz o mesmo sem ocupar um Uno.

Quando usar: ressuscitar placa que não aceita upload, chip ATmega328P solto em placa própria, Pro Mini teimoso, ou ganhar flash. Não é rotina — é resgate.

## Troubleshooting de upload (na ordem de probabilidade)

| Erro / sintoma | Causa provável | Correção |
|---|---|---|
| Porta não aparece | cabo só carga, driver CH340/CP210x faltando, porta USB ruim | trocar cabo, instalar driver, outra porta USB |
| `avrdude: stk500_recv(): programmer is not responding` | placa/porta errada selecionada, algo no pino 0/1, Nano clone com bootloader antigo | conferir Board+Port; no Nano clone, Tools → Processor → "ATmega328P (Old Bootloader)"; desplugar 0/1 |
| `avrdude: ser_open(): can't open device` | porta ocupada (Serial Monitor aberto, outro programa) ou permissão Linux | fechar monitor/outro app; grupo `dialout` |
| Compila mas não sobe no ESP32, fica em "Connecting…" | placa não entrou em modo download | segurar BOOT, apertar EN, soltar BOOT; baixar velocidade de upload pra 115200 |
| `Sketch too big` / RAM baixa | programa não cabe (Uno: 32 KB flash, 2 KB RAM!) | cortar String, usar `F()` em texto, `PROGMEM`, ou placa maior (Mega/ESP32) |
| Sobe mas não faz nada / reseta sozinho | alimentação fraca (motor/servo no 5 V da placa), curto, watchdog | fonte separada pro atuador com GND comum; conferir ligação |
| Serial Monitor com lixo | baud diferente do `Serial.begin()` | igualar os dois (use 115200) |
| Upload funcionava, parou depois de ligar circuito | curto ou 5 V onde não devia danificou placa/chip USB | testar placa sozinha, sem circuito; checar se esquenta |
| Leonardo/Micro "some" da porta ao subir | USB nativo reenumera; sketch travado pode esconder a porta | apertar reset 2× rápido (modo bootloader ~8 s) e subir Blink |

## Alimentação (onde mais se queima placa)

- **USB:** 5 V, até ~500 mA (porta USB 2.0) — ok pra placa + sensor + LED fraco. Servo/motor/fita LED: fonte separada.
- **VIN / jack (Uno/Nano/Mega):** 7–12 V recomendado (regulador linear esquenta; 12 V com carga vira forno). Uno R4/Giga aceitam 6–24 V. Abaixo de 7 V o regulador não segura 5 V e a placa fica instável.
- **Pino 5 V / 3,3 V da placa:** saída regulada pra alimentar sensor/módulo pequeno. Não alimente a placa **pelo** pino 5 V com USB plugado ao mesmo tempo sem saber o que está fazendo (backfeed).
- **Bateria:** LiPo 1S (3,7 V) não alimenta Uno direto (precisa boost pra 5 V ou placa 3,3 V); pack 2S/18650 em série via VIN funciona; ESP32/Pico com 3,3 V aceitam regulador LDO a partir de LiPo. Projeto dormindo na bateria: deep sleep + regulador de baixo consumo, senão dura horas.
- **GND comum:** fonte separada pro motor **sempre** com GND ligado no GND da placa, senão o sinal não tem referência e nada funciona (ou funciona maluco).
- Limite por pino e total: ver [`placas.md`](placas.md). Pino é sinal, não fonte.

## Serial Monitor e depuração sem debugger

- `Serial.begin(115200); Serial.println(valor);` é o `console.log` do Arduino. Use sem vergonha.
- Placa com debugger de verdade: Zero (EDBG), Portenta/Giga e Pico (SWD com probe), ESP32 (JTAG). Pro dia a dia, print + LED de status resolve 95%.
- Travou e não sabe onde: pisque LED em pontos do código (heartbeat), ou imprima marcos ("chegou aqui 1/2/3").
- `millis()` em vez de `delay()` longo: `delay(5000)` congela tudo (não lê botão, não responde serial). Aprender máquina de estados com `millis()` é O salto de iniciante pra intermediário.

## Fontes

Documentação oficial Arduino (IDE 2.x, upload, bootloader, ArduinoISP), README dos cores `espressif/arduino-esp32` e `esp8266/Arduino`, docs PlatformIO, datasheets das placas. Checado em 2026-12-29. Preço do USBasp é estimativa de mercado BR, não verificado em anúncio nesta data.
