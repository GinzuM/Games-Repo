# Projetos — os 200 verificados no GitHub

Verificado em **2026-12-29** via conector GitHub (`search_repositories`, 53 buscas por categoria: `arduino robot`, `esp32 home automation`, `topic:arduino`, `topic:esp32`, `awesome arduino`, etc.). De 509 repositórios únicos retornados, entraram **200** após excluir irrelevantes (livro, engine de jogo de PC, jammer de RF — interferência é ilegal no Brasil e não vira recomendação aqui), arquivados e duplicados de categoria. Para cada um: existência, estrelas e data da última atualização vêm da busca; a **licença** foi checada abrindo o arquivo `LICENSE`/`LICENSE.md`/`COPYING` da raiz via `get_file_contents` — 171 têm arquivo de licença na raiz, 29 não têm (marcado "sem arquivo LICENSE na raiz": pode estar no README ou em subpasta, confira antes de reusar comercialmente). Estrela não é qualidade: é só o filtro de volume; leia o README e as issues antes de comprar peça.

> **Custo** = estimativa de mercado BR em 2026-12-29 (peças genéricas em Mercado Livre/lojas de eletrônica, sem frete, sem ferramenta). Não é preço verificado item a item — serve pra ordem de grandeza. **Descrição** é a do próprio repositório (em inglês, resumida), pra não inventar o que o projeto faz.

> **Segurança/lab:** projeto de Wi-Fi/BLE/RF só na **sua** rede e nos **seus** aparelhos, ou com autorização escrita — mesma regra de [`../seguranca/`](../seguranca/README.md). Deauth/jammer contra rede alheia é crime (Lei 12.737/2012) e derruba rede de vizinho/empresa.

## Destaques (comece por aqui)

- **[wled/WLED](https://github.com/wled/WLED)** (★19386, atualizado 2026-12-29, licença EUPL-1.2) — O projeto ESP32 mais útil pra casa: controla fita WS2812B/WS2811/SK6812 pelo Wi-Fi, com app, efeitos, integração Home Assistant e OTA. Peças: ESP32 (R$ 35–60) + fita LED + fonte 5V forte. Dificuldade baixa: grava pelo instalador web, configura no navegador. Licença EUPL-1.2.
- **[esphome/esphome](https://github.com/esphome/esphome)** (★12390, atualizado 2026-12-29, licença GPL-3.0) — Você descreve o dispositivo em YAML e ele gera o firmware pro ESP32/ESP8266 já integrado ao Home Assistant. É o caminho mais rápido pra sensor/relé caseiro sem escrever C++. Licença GPL-3.0 (núcleo).
- **[arendst/Tasmota](https://github.com/arendst/Tasmota)** (★25138, atualizado 2026-12-30, licença arquivo de licença presente (ver repo)) — Firmware alternativo pra Sonoff/Tuya e ESP genérico: webUI, MQTT, regras e OTA, tudo local. Ideal pra tomada/lâmpada inteligente sem nuvem chinesa. GPL-3.0.
- **[grbl/grbl](https://github.com/grbl/grbl)** (★6349, atualizado 2026-12-27, licença BSD) — Transforma um Uno em controladora CNC (G-code, 3 eixos). Base de metade das CNCs caseiras. GPL-3.0. O fork `gnea/grbl` é a continuação ativa; o original está parado mas continua referência.
- **[MarlinFirmware/Marlin](https://github.com/MarlinFirmware/Marlin)** (★17723, atualizado 2026-12-29, licença GPL-3.0) — Firmware de impressora 3D que roda de Mega 2560 a placa 32-bit. Se for montar/ressuscitar impressora, é aqui. GPL-3.0.
- **[PetoiCamp/OpenCat-Quadruped-Robot](https://github.com/PetoiCamp/OpenCat-Quadruped-Robot)** (★5694, atualizado 2026-12-30, licença MIT) — Robô quadrúpede open source estilo Boston Dynamics em miniatura (servo + placa Arduino/ESP32). Caro e trabalhoso, mas é o teto do hobby. GPL-3.0.
- **[dorianborian/sesame-robot](https://github.com/dorianborian/sesame-robot)** (★5437, atualizado 2026-12-30, licença Apache-2.0) — Quadrúpede mini com ESP32, bem mais barato e imprimível que o OpenCat. Bom primeiro robô que anda de verdade.
- **[makerspet/oomwoo](https://github.com/makerspet/oomwoo)** (★13515, atualizado 2026-12-29, licença Apache-2.0) — Aspirador robô open source com lidar/SLAM, ROS2 e ESP32. Projeto grande, pra quem quer robótica séria em casa.
- **[sqfmi/Watchy](https://github.com/sqfmi/Watchy)** (★2903, atualizado 2026-12-27, licença MIT) — Smartwatch e-ink open source com ESP32: hardware, caixa e firmware abertos, bateria dura dias. MIT.
- **[lmarzen/esp32-weather-epd](https://github.com/lmarzen/esp32-weather-epd)** (★6428, atualizado 2026-12-29, licença GPL-3.0) — Estação do tempo em e-paper com ESP32 e OpenWeatherMap, baixo consumo. Projeto perfeito de fim de semana.
- **[omriharel/deej](https://github.com/omriharel/deej)** (★5550, atualizado 2026-12-26, licença MIT) — Mixer físico de volume pro PC: Arduino + potenciômetros deslizantes controlando volume por app. Simples, útil todo dia. MIT.
- **[meshtastic/firmware](https://github.com/meshtastic/firmware)** (★8806, atualizado 2026-12-30, licença GPL-3.0) — Rede mesh LoRa off-grid (mensagem sem internet/celular) com ESP32/nRF52. Pra trilha, sítio, emergência. GPL-3.0.
- **[ExpressLRS/ExpressLRS](https://github.com/ExpressLRS/ExpressLRS)** (★5648, atualizado 2026-12-30, licença GPL-3.0) — Link de rádio RC open source de longo alcance/baixa latência pra drone/avião, ESP32/ESP8266 + LoRa. GPL-3.0.
- **[78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)** (★35375, atualizado 2026-12-30, licença MIT) — Assistente de voz com IA rodando em ESP32-S3 (wake word, LLM, MCP). O projeto ESP32 mais quente de 2026 em estrelas.
- **[SpacehuhnTech/esp8266_deauther](https://github.com/SpacehuhnTech/esp8266_deauther)** (★15205, atualizado 2026-12-29, licença MIT) — Clássico de lab: ESP8266 pra estudar Wi-Fi (scan, deauth, beacon) **só na sua rede**. MIT. Bom pra entender por que WPA3/PMF importa — defensivo.

## Os 200 por categoria

### Robótica (25)

Peças típicas da categoria: placa (Uno/ESP32) + motores/servos + driver + bateria + estrutura/chassi. Custo típico: R$ 200–1.500 (estimativa; quadrupede/lidar passa disso). Roteiro típico: Montar mecânica primeiro, testar motor/servo isolado, depois subir firmware e calibrar PID/ângulos.

| Projeto | ★ | Atualizado | Licença | O que faz (descrição do repo) | Dificuldade |
|---|---:|---|---|---|---|
| [makerspet/oomwoo](https://github.com/makerspet/oomwoo) | 13515 | 2026-12-29 | Apache-2.0 | Open-source vacuum robot cleaner | Alta |
| [ClemensElflein/OpenMower](https://github.com/ClemensElflein/OpenMower) | 6790 | 2026-12-29 | CC (ver repo) | Let's upgrade cheap off-the-shelf robotic mowers to modern, smart RTK GPS based lawn mowing robots! | Alta |
| [PetoiCamp/OpenCat-Quadruped-Robot](https://github.com/PetoiCamp/OpenCat-Quadruped-Robot) | 5694 | 2026-12-30 | MIT | An open source quadruped robot pet framework for developing Boston Dynamics-style four-legged robots that are perfect for STEM, coding & … | Alta |
| [dorianborian/sesame-robot](https://github.com/dorianborian/sesame-robot) | 5437 | 2026-12-30 | Apache-2.0 | An open and affordable mini quadruped robot based on ESP32. | Alta |
| [ob-f/OpenBot](https://github.com/ob-f/OpenBot) | 4009 | 2026-12-30 | MIT | OpenBot leverages smartphones as brains for low-cost robots. We have designed a small electric vehicle that costs about $50 and serves as… | Média–Alta |
| [LuwuDynamics/xgoduck_hardware](https://github.com/LuwuDynamics/xgoduck_hardware) | 2294 | 2026-12-30 | sem arquivo LICENSE na raiz (ver repo) | Build your own robot duck. XGO-Duck is a 3D-printable biped powered by Arduino UNO Q and 15 servos, adapted from Pollen Robotics' Microdu… | Média–Alta |
| [stack-chan/stack-chan](https://github.com/stack-chan/stack-chan) | 1986 | 2026-12-30 | Apache-2.0 | A JavaScript-driven M5Stack-embedded super-kawaii robot. | Média–Alta |
| [Skythinker616/foc-wheel-legged-robot](https://github.com/Skythinker616/foc-wheel-legged-robot) | 1915 | 2026-12-29 | GPL-3.0 | Open source materials for a novel structured legged robot, including mechanical design, electronic design, algorithm simulation, and soft… | Média–Alta |
| [PetoiCamp/OpenCat-Old](https://github.com/PetoiCamp/OpenCat-Old) | 1383 | 2026-12-15 | sem arquivo LICENSE na raiz (ver repo) | A programmable and highly maneuverable robotic cat for STEM education and AI-enhanced services. | Média–Alta |
| [jamro/tiny-engineer](https://github.com/jamro/tiny-engineer) | 1354 | 2026-12-30 | MIT | A small desktop robot that brings an AI coding assistant to life, physically acting out when it reads files, thinks, writes code, and fin… | Média–Alta |
| [ROBOTIS-GIT/open_manipulator](https://github.com/ROBOTIS-GIT/open_manipulator) | 682 | 2026-12-19 | Apache-2.0 | AI Manipulator and Open Manipulator | Média–Alta |
| [ROBOTIS-GIT/DynamixelSDK](https://github.com/ROBOTIS-GIT/DynamixelSDK) | 627 | 2026-12-24 | Apache-2.0 | ROBOTIS Dynamixel SDK (Protocol1.0/2.0) | Média–Alta |
| [PetoiCamp/OpenCatEsp32-Quadruped-Robot](https://github.com/PetoiCamp/OpenCatEsp32-Quadruped-Robot) | 613 | 2026-12-29 | MIT | An ESP32-based open source quadruped robot pet framework for developing Boston Dynamics-style four-legged robots that are perfect for STE… | Alta |
| [adamb314/ServoProject](https://github.com/adamb314/ServoProject) | 549 | 2026-12-14 | CC (ver repo) | Getting the most out of your hobby servo | Média–Alta |
| [StarmoonAI/Starmoon](https://github.com/StarmoonAI/Starmoon) | 546 | 2026-12-03 | GPL-3.0 | A conversational, AI device + software framework for companionship, entertainment, education, healthcare, IoT applications, and DIY robot… | Média–Alta |
| [makerforgetech/modular-biped](https://github.com/makerforgetech/modular-biped) | 496 | 2026-12-12 | GPL-3.0 | An open source framework for creating a bipedal modular companion robot. | Média–Alta |
| [OttoDIY/OttoNinja](https://github.com/OttoDIY/OttoNinja) | 407 | 2026-12-20 | MIT | Build your own robot like a Ninja 🐱‍👤  This is the first emotional modular EdTech robot that can walk and roll! | Média–Alta |
| [plenprojectcompany/PLEN2](https://github.com/plenprojectcompany/PLEN2) | 393 | 2026-12-27 | arquivo de licença presente (ver repo) | The world's first printable open-source humanoid, starter kit. | Alta |
| [TNY-Robotics/TNY-360](https://github.com/TNY-Robotics/TNY-360) | 389 | 2026-12-28 | CC (ver repo) | TNY - 360 Robot source code and 3d models | Média–Alta |
| [hbrobotics/ros_arduino_bridge](https://github.com/hbrobotics/ros_arduino_bridge) | 386 | 2026-12-12 | sem arquivo LICENSE na raiz (ver repo) | ROS + Arduino = Robot | Média–Alta |
| [shekit/peeqo-robot](https://github.com/shekit/peeqo-robot) | 365 | 2026-12-16 | GPL-3.0 | The world's first robot to interact through GIFs...'nuf said | Média–Alta |
| [nategri/nematoduino](https://github.com/nategri/nematoduino) | 342 | 2026-12-16 | GPL-2.0 | Arduino UNO-compatible robotic simulation of the C. elegans nematode | Média–Alta |
| [jesseweisberg/moveo_ros](https://github.com/jesseweisberg/moveo_ros) | 329 | 2026-12-03 | MIT | ROS packages and Arduino scripts that can be used to control the BCN3D Moveo robotic arm in simulation and real-life. | Média–Alta |
| [cgro00/desk-robot](https://github.com/cgro00/desk-robot) | 312 | 2026-12-30 | MIT | A small desk robot with a face, a voice, and a camera. ESP32 body, Python brain, Rocky from Project Hail Mary. | Média–Alta |
| [CX-ArtLab/BoopFace](https://github.com/CX-ArtLab/BoopFace) | 288 | 2026-12-29 | MIT | BoopFace (formerly Agent Robot Avatar): a lightweight, expressive robot avatar component for AI bots, agents and interactive apps. | Média–Alta |

### Automação residencial (22)

Peças típicas da categoria: ESP32/ESP8266 ou placa pronta (Sonoff/NSPanel) + relé/sensor + fonte 5V. Custo típico: R$ 60–400 (estimativa). Roteiro típico: Gravar firmware (USB/OTA), configurar Wi-Fi/MQTT/Home Assistant, testar sem carga antes de ligar na rede elétrica.

| Projeto | ★ | Atualizado | Licença | O que faz (descrição do repo) | Dificuldade |
|---|---:|---|---|---|---|
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 110824 | 2026-12-30 | MIT | π RuView turns commodity WiFi signals into real-time spatial intelligence, vital sign monitoring, and presence detection — all without a … | Baixa–Média |
| [arendst/Tasmota](https://github.com/arendst/Tasmota) | 25138 | 2026-12-30 | arquivo de licença presente (ver repo) | Alternative firmware for ESP8266 and ESP32 based devices with easy configuration using webUI, OTA updates, automation using timers or rul… | Baixa–Média |
| [esphome/esphome](https://github.com/esphome/esphome) | 12390 | 2026-12-29 | GPL-3.0 | ESPHome is a system to control your ESP32, ESP8266, BK72xx, RP2040 by simple yet powerful configuration files and control them remotely t… | Baixa–Média |
| [francescopace/espectre](https://github.com/francescopace/espectre) | 10104 | 2026-12-30 | GPL-3.0 | Wi-Fi motion sensing platform for ESP32. C++ SDK, ESPHome, Native, and Matter frontends, browser tools, and a CLI for the full device lif… | Baixa–Média |
| [1technophile/OpenMQTTGateway](https://github.com/1technophile/OpenMQTTGateway) | 4148 | 2026-12-29 | arquivo de licença presente (ver repo) | MQTT gateway for ESP8266 or ESP32 with bidirectional 433mhz/315mhz/868mhz, Infrared communications, BLE, Bluetooth, beacons detection, mi… | Baixa–Média |
| [RavenSystem/esp-homekit-devices](https://github.com/RavenSystem/esp-homekit-devices) | 3023 | 2026-12-29 | arquivo de licença presente (ver repo) | Advanced firmware to add native Apple HomeKit and custom configurations, compatible with any SoC based on ESP32, ESP32-S, ESP32-C and ESP… | Baixa–Média |
| [openshwprojects/OpenBK7231T_App](https://github.com/openshwprojects/OpenBK7231T_App) | 2408 | 2026-12-29 | arquivo de licença presente (ver repo) | Open source firmware (Tasmota/Esphome replacement) for BK7231T, BK7231N, BL2028N, T34, XR809, W800/W801, W600/W601, BL602, LN882H, Realte… | Baixa–Média |
| [MaxGramser/homeassistant_espscreen](https://github.com/MaxGramser/homeassistant_espscreen) | 2125 | 2026-12-30 | AGPL-3.0 | Tessera: beautiful, easy touch screens for Home Assistant on affordable ESP32 panels, 2.8 to 10.1 inch (CYD, Guition, Waveshare). Drag-an… | Baixa–Média |
| [Blackymas/NSPanel_HA_Blueprint](https://github.com/Blackymas/NSPanel_HA_Blueprint) | 1971 | 2026-12-29 | sem arquivo LICENSE na raiz (ver repo) | This allows you to configure your complete NSPanel via Blueprint with UI and without changing anything in the code | Baixa–Média |
| [adonno/tagreader](https://github.com/adonno/tagreader) | 1636 | 2026-12-29 | GPL-3.0 | Simple to build/use NFC tag reader, specially created for Home Assistant | Baixa–Média |
| [Madelena/esphome-weatherman-dashboard](https://github.com/Madelena/esphome-weatherman-dashboard) | 1288 | 2026-12-29 | sem arquivo LICENSE na raiz (ver repo) | A simple dashboard with weather and NYC subway information for ESPHome | Baixa–Média |
| [klaasnicolaas/home-assistant-glow](https://github.com/klaasnicolaas/home-assistant-glow) | 1287 | 2026-12-29 | MIT | ⚡ The power of energy measurements in your house | Baixa–Média |
| [jtenniswood/espcontrol](https://github.com/jtenniswood/espcontrol) | 1251 | 2026-12-29 | arquivo de licença presente (ver repo) | Esphome based smart home control panel | Baixa–Média |
| [koosoli/ESPHomeDesigner](https://github.com/koosoli/ESPHomeDesigner) | 1184 | 2026-12-27 | GPL-3.0 | A visual drag-and-drop editor for ESPHome displays (E-Ink, OLED, LCD, Touch), running as a Home Assistant integration or a standalone web… | Baixa–Média |
| [emsesp/EMS-ESP32](https://github.com/emsesp/EMS-ESP32) | 1109 | 2026-12-27 | GPL-3.0 | ESP32 firmware to read and control EMS and Heatronic compatible equipment such as boilers, thermostats, solar modules, and heat pumps | Baixa–Média |
| [iMicknl/LoctekMotion_IoT](https://github.com/iMicknl/LoctekMotion_IoT) | 1058 | 2026-12-24 | MIT | Learn how to connect your Flexispot (LoctekMotion) desk to the internet. This repository contains a collection of scripts to get your sta… | Baixa–Média |
| [TasmoAdmin/TasmoAdmin](https://github.com/TasmoAdmin/TasmoAdmin) | 986 | 2026-12-28 | GPL-3.0 | TasmoAdmin is an administrative platform for devices flashed with Tasmota | Baixa–Média |
| [SmallPond/X-Knob](https://github.com/SmallPond/X-Knob) | 899 | 2026-12-26 | MIT | X-Knob - A smart knob based on LVGL UI library, supports Smart Home(MQTT) and Surface Dial (BT) // LVGL UI 框架下的力反馈智能旋钮  (smartknob + X-TR… | Baixa–Média |
| [aderusha/HASwitchPlate](https://github.com/aderusha/HASwitchPlate) | 739 | 2026-12-13 | MIT | LCD touchscreen for Home Automation | Baixa–Média |
| [jziolkowski/tdm](https://github.com/jziolkowski/tdm) | 711 | 2026-12-28 | GPL-3.0 | GUI application to discover and monitor devices flashed with https://github.com/arendst/tasmota | Baixa–Média |
| [sieren/Homepoint](https://github.com/sieren/Homepoint) | 661 | 2026-12-06 | arquivo de licença presente (ver repo) | Espressif ESP32 Based Smarthome screen for MQTT | Baixa–Média |
| [benzino77/tasmocompiler](https://github.com/benzino77/tasmocompiler) | 631 | 2026-12-29 | MIT | Web GUI for custom Tasmota compilation | Baixa–Média |

### IoT, sensores e telemetria (18)

Peças típicas da categoria: ESP32/ESP8266 + sensor/módulo do projeto + fonte/bateria. Custo típico: R$ 60–350 (estimativa). Roteiro típico: Ligar sensor (I2C/SPI/UART), subir sketch, conferir no Serial Monitor e só depois publicar via MQTT/API.

| Projeto | ★ | Atualizado | Licença | O que faz (descrição do repo) | Dificuldade |
|---|---:|---|---|---|---|
| [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) | 35375 | 2026-12-30 | MIT | XiaoZhi AI · Real-time voice & multimodal AI interaction system for smart hardware — open-source ESP32 implementation & open protocols (c… | Baixa–Média |
| [meshtastic/firmware](https://github.com/meshtastic/firmware) | 8806 | 2026-12-30 | GPL-3.0 | The official firmware for Meshtastic, an open-source, off-grid mesh communication system. | Baixa–Média |
| [Serial-Studio/Serial-Studio](https://github.com/Serial-Studio/Serial-Studio) | 7395 | 2026-12-29 | arquivo de licença presente (ver repo) | Open-source telemetry dashboard. Supports UART, BLE, MQTT, Modbus, CAN Bus and more. | Baixa–Média |
| [M-Abozaid/esp32-c3-adblock](https://github.com/M-Abozaid/esp32-c3-adblock) | 4042 | 2026-12-30 | MIT | Pi-hole-class DNS ad-blocker on a $2 ESP32-C3 (no PSRAM): 537k domains as 40-bit FNV-1a hashes in flash, binary-searched. UDP DNS sinkhol… | Baixa–Média |
| [Blynk-Technologies/blynk-library](https://github.com/Blynk-Technologies/blynk-library) | 4008 | 2026-12-29 | MIT | Blynk library for IoT boards. Works with Arduino, ESP32, ESP8266, Raspberry Pi, Particle, etc. | Baixa–Média |
| [agucova/awesome-esp](https://github.com/agucova/awesome-esp) | 2896 | 2026-12-29 | arquivo de licença presente (ver repo) | 📶 A curated list of awesome ESP8266/32 projects and code | Baixa–Média |
| [cesanta/mongoose-os](https://github.com/cesanta/mongoose-os) | 2673 | 2026-12-29 | Apache-2.0 | Mongoose OS - an IoT Firmware Development Framework. Supported microcontrollers: ESP32, ESP8266, CC3220, CC3200, STM32F4, STM32L4, STM32F… | Baixa–Média |
| [cyberman54/ESP32-Paxcounter](https://github.com/cyberman54/ESP32-Paxcounter) | 2139 | 2026-12-29 | Apache-2.0 | Wifi & BLE driven passenger flow metering with cheap ESP32 boards | Baixa–Média |
| [homieiot/homie-esp8266](https://github.com/homieiot/homie-esp8266) | 1375 | 2026-12-17 | MIT | 💡 ESP8266 framework for Homie, a lightweight MQTT convention for the IoT | Baixa–Média |
| [whitecatboard/Lua-RTOS-ESP32](https://github.com/whitecatboard/Lua-RTOS-ESP32) | 1339 | 2026-12-28 | BSD | Lua RTOS for ESP32 | Baixa–Média |
| [256dpi/arduino-mqtt](https://github.com/256dpi/arduino-mqtt) | 1098 | 2026-12-25 | MIT | MQTT library for Arduino | Baixa–Média |
| [milesburton/Arduino-Temperature-Control-Library](https://github.com/milesburton/Arduino-Temperature-Control-Library) | 1044 | 2026-12-23 | MIT | Arduino library for interfacing with Maxim temperature sensors | Baixa–Média |
| [neu-rah/ArduinoMenu](https://github.com/neu-rah/ArduinoMenu) | 1023 | 2026-12-28 | LGPL-2.1 | Arduino generic menu/interactivity system | Baixa–Média |
| [s0lness/awesome-esp32](https://github.com/s0lness/awesome-esp32) | 824 | 2026-12-30 | CC (ver repo) | Hand-picked ESP32 projects worth building, copying, or watching run | Baixa–Média |
| [espressif/esp-mqtt](https://github.com/espressif/esp-mqtt) | 767 | 2026-12-27 | Apache-2.0 | ESP32 mqtt component | Baixa–Média |
| [CongducPham/LowCostLoRaGw](https://github.com/CongducPham/LowCostLoRaGw) | 750 | 2026-12-13 | arquivo de licença presente (ver repo) | Low-cost LoRa IoT & gateway with SX12XX (SX1261/62/68; SX1272/76/77/78/79; SX1280/81), RaspberryPI and Arduino boards | Baixa–Média |
| [MehaanM/Operation-Phantom32](https://github.com/MehaanM/Operation-Phantom32) | 674 | 2026-12-30 | MIT | All-in-one ESP32 wireless security firmware. WiFi deauth, BLE attacks, AirTag scanning, skimmer detection, and 1400+ more tools in one fl… | Baixa–Média |
| [timmbogner/Farm-Data-Relay-System](https://github.com/timmbogner/Farm-Data-Relay-System) | 639 | 2026-12-22 | MIT | A system that uses ESP-NOW, LoRa, and other protocols to transport sensor data in remote areas without relying on WiFi. | Baixa–Média |

### Arte interativa e LED (18)

Peças típicas da categoria: ESP32/Uno + fita/matriz LED endereçável + fonte 5V dimensionada. Custo típico: R$ 80–600 (estimativa, conforme nº de LEDs). Roteiro típico: Dimensionar fonte (60mA/LED no máximo), ligar dados com resistor 330Ω, subir firmware e configurar efeito.

| Projeto | ★ | Atualizado | Licença | O que faz (descrição do repo) | Dificuldade |
|---|---:|---|---|---|---|
| [wled/WLED](https://github.com/wled/WLED) | 19386 | 2026-12-29 | EUPL-1.2 | Control WS2812B and many more types of digital RGB LEDs with an ESP32 over WiFi! | Baixa–Média |
| [FastLED/FastLED](https://github.com/FastLED/FastLED) | 7559 | 2026-12-29 | MIT | The FastLED library for colored LED animation on Arduino.  Please direct questions/requests for help to the FastLED Reddit community: htt… | Baixa–Média |
| [awawa-dev/HyperHDR](https://github.com/awawa-dev/HyperHDR) | 2407 | 2026-12-29 | MIT | Next-gen open source ambient lighting system featuring a high-precision floating-point color pipeline breaking legacy RGB 24-bit limits. … | Baixa–Média |
| [mrcodetastic/ESP32-HUB75-MatrixPanel-DMA](https://github.com/mrcodetastic/ESP32-HUB75-MatrixPanel-DMA) | 1670 | 2026-12-28 | MIT | An Adafruit GFX Compatible Library for the ESP32/S2/S3/P4 to drive HUB75 LED matrix panels using DMA for high refresh rates. Supports pan… | Baixa–Média |
| [itsharryle/LED_CUBE](https://github.com/itsharryle/LED_CUBE) | 1172 | 2026-12-20 | MIT | 8x8x8 LED cube powered by an arduino | Baixa–Média |
| [srg74/WLED-wemos-shield](https://github.com/srg74/WLED-wemos-shield) | 569 | 2026-12-28 | MIT | Wemos D1 Mini (ESP8266) or Wemos ESP32 D1 Mini (ESP32) based universal shield for WLED firmware | Baixa–Média |
| [BlueAndi/Pixelix](https://github.com/BlueAndi/Pixelix) | 449 | 2026-12-19 | MIT | Full RGB LED matrix, based on an ESP32 and WS2812B LEDs or emulated LEDs on TFT. | Baixa–Média |
| [VIPnytt/Kortlinje](https://github.com/VIPnytt/Kortlinje) | 159 | 2026-12-29 | MIT | RP2350 mod for IKEA Kortlinje LED matrix alarm clock | Baixa–Média |
| [rorosaurus/esp32-hub75-driver](https://github.com/rorosaurus/esp32-hub75-driver) | 130 | 2026-11-24 | sem arquivo LICENSE na raiz (ver repo) | A small, simple, passive driver for HUB75 based LED panels | Baixa–Média |
| [Keralots/AnimatedPixelClock](https://github.com/Keralots/AnimatedPixelClock) | 108 | 2026-12-28 | MIT | Animated retro-arcade clock on a 128x64 HUB75 RGB LED matrix (ESP32-S3), with optional PC stats monitoring | Baixa–Média |
| [hallard/WeMos-Matrix-Shield-DMA](https://github.com/hallard/WeMos-Matrix-Shield-DMA) | 83 | 2026-12-03 | CC (ver repo) | ESP32 DMA RGB LED Matrix Shield | Baixa–Média |
| [Vateva/Esp32FluidSimulation8x8](https://github.com/Vateva/Esp32FluidSimulation8x8) | 63 | 2026-11-15 | MIT | Mini fluid simulation in 8x8 led matrix using an Esp32 | Baixa–Média |
| [literem/led-matrix](https://github.com/literem/led-matrix) | 55 | 2026-11-29 | sem arquivo LICENSE na raiz (ver repo) | 这是一个基于ESP32开发的可以用手机APP控制的多功能LED点阵屏幕，点阵行数为16行，列数支持级联，可根据需要焊接。通过安卓APP控制，支持滚动显示、静态显示、时钟显示、自定义显示和歌词显示。 | Baixa–Média |
| [marcmerlin/NeoMatrix-FastLED-Wifi](https://github.com/marcmerlin/NeoMatrix-FastLED-Wifi) | 52 | 2026-11-26 | Apache-2.0 | Collections of demos and animated gifs for various matrix outputs on top of Framebuffer::GFX with wifi interface | Baixa–Média |
| [AlexGyver/LEDcube](https://github.com/AlexGyver/LEDcube) | 51 | 2026-11-25 | MIT | 8x8x8 LED cube on Arduino | Baixa–Média |
| [anoopmm/8x8x8_RGB_LED_CUBE](https://github.com/anoopmm/8x8x8_RGB_LED_CUBE) | 49 | 2026-10-03 | sem arquivo LICENSE na raiz (ver repo) | 8x8x8 rgb led cube using arduino | Baixa–Média |
| [MajicDesigns/MD_Cubo](https://github.com/MajicDesigns/MD_Cubo) | 27 | 2026-12-25 | LGPL-2.1 | LED Cube Library (hardware independent) | Baixa–Média |
| [gzip/arduino-ledcube](https://github.com/gzip/arduino-ledcube) | 26 | 2025-05-01 | MIT | Arduino class and example sketch to control an LED cube | Baixa–Média |

### Segurança e lab autorizado (20)

Peças típicas da categoria: ESP32/ESP8266 (+ módulo RF/NFC/CYD conforme o repo). Custo típico: R$ 60–350 (estimativa). Roteiro típico: SÓ na sua rede/aparelhos ou com autorização escrita; gravar firmware, testar em lab isolado, documentar defesa.

| Projeto | ★ | Atualizado | Licença | O que faz (descrição do repo) | Dificuldade |
|---|---:|---|---|---|---|
| [SpacehuhnTech/esp8266_deauther](https://github.com/SpacehuhnTech/esp8266_deauther) | 15205 | 2026-12-29 | MIT | Affordable WiFi hacking platform for testing and learning | Média–Alta |
| [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder) | 13621 | 2026-12-30 | MIT | A suite of WiFi/Bluetooth offensive and defensive tools for the ESP32 | Média–Alta |
| [BruceDevices/firmware](https://github.com/BruceDevices/firmware) | 7866 | 2026-12-30 | AGPL-3.0 | Predatory ESP32 Firmware | Média–Alta |
| [geo-tp/ESP32-Bit-Pirate](https://github.com/geo-tp/ESP32-Bit-Pirate) | 6668 | 2026-12-30 | MIT | A Hardware Hacking Tool with Web-Based CLI That Speaks Every Protocol | Média–Alta |
| [cifertech/ESP32-DIV](https://github.com/cifertech/ESP32-DIV) | 4675 | 2026-12-29 | MIT | ESP32DIV is a multi-purpose wireless offensive and defensive toolkit powered by an ESP32 | Média–Alta |
| [7h30th3r0n3/Evil-M5Project](https://github.com/7h30th3r0n3/Evil-M5Project) | 3146 | 2026-12-29 | MIT | Open-source offensive and defensive security firmware for M5Stack and ESP32 boards (Cardputer, Core2/S3, Tab5, StickC, CYD, T-Deck and mo… | Média–Alta |
| [JesseCHale/HaleHound-CYD](https://github.com/JesseCHale/HaleHound-CYD) | 2033 | 2026-12-30 | arquivo de licença presente (ver repo) | ESP32-DIV HaleHound Edition for Cheap Yellow Display - Multi-protocol offensive security toolkit | Média–Alta |
| [MatthewKuKanich/CAN_Commander](https://github.com/MatthewKuKanich/CAN_Commander) | 1112 | 2026-12-29 | arquivo de licença presente (ver repo) | CAN Commander is a comprehensive tool designed for the reverse engineering of CAN (Controller Area Network) bus systems. This project aim… | Média–Alta |
| [PowerBroker2/ELMduino](https://github.com/PowerBroker2/ELMduino) | 962 | 2026-12-29 | MIT | Arduino OBD-II Bluetooth Scanner Interface Library for Car Hacking Projects | Média–Alta |
| [lukeswitz/AntiHunter](https://github.com/lukeswitz/AntiHunter) | 792 | 2026-12-30 | arquivo de licença presente (ver repo) | AntiHunter Perimeter Defense Systems | Média–Alta |
| [polhenarejos/pico-hsm](https://github.com/polhenarejos/pico-hsm) | 615 | 2026-12-29 | AGPL-3.0 | Hardware Security Module (HSM) for Raspberry Pico and ESP32 | Média–Alta |
| [adafruit/Adafruit-PN532](https://github.com/adafruit/Adafruit-PN532) | 493 | 2026-12-14 | sem arquivo LICENSE na raiz (ver repo) | Arduino library for SPI and I2C access to the PN532 RFID/Near Field Communication chip | Média–Alta |
| [Chrismettal/flipper-zero-backpacks](https://github.com/Chrismettal/flipper-zero-backpacks) | 466 | 2026-12-28 | CC (ver repo) | Backpack-style addon boards for the Flipper Zero! | Média–Alta |
| [MatthewKuKanich/ChimeraBLE](https://github.com/MatthewKuKanich/ChimeraBLE) | 299 | 2026-12-29 | GPL-3.0 | Advanced BLE security & reverse-engineering tool for ESP32: scan, GATT dump, HID decode, clone/emulate, foxhunt, and MITM - via serial CL… | Média–Alta |
| [7wp81x/NRSuite-Android](https://github.com/7wp81x/NRSuite-Android) | 281 | 2026-12-29 | GPL-3.0 | Turns an Android phone and supported ESP32 board into a portable, no-root wireless security research toolkit. | Média–Alta |
| [alanesq/CameraWifiMotion](https://github.com/alanesq/CameraWifiMotion) | 231 | 2026-12-21 | GPL-3.0 | Motion detecting security camera using a cheap ESP32-cam camera module | Média–Alta |
| [D3CRYPT-1/Infiltra-Firmware](https://github.com/D3CRYPT-1/Infiltra-Firmware) | 214 | 2026-12-23 | GPL-2.0 | Infiltra Firmware is an open-source firmware for wireless security testing, network analysis, and hardware hacking. FLASH IT BELOW USING … | Média–Alta |
| [omersiar/RFID522-Door-Unlock](https://github.com/omersiar/RFID522-Door-Unlock) | 209 | 2026-12-23 | GPL-2.0 | Arduino RC522 RFID Access Control | Média–Alta |
| [Em3ritus/simulacra](https://github.com/Em3ritus/simulacra) | 182 | 2026-12-28 | GPL-3.0 | A modular, multi-node ESP32 anti-tracking decoy swarm. summon the crowd, bury the signal. | Média–Alta |
| [0ldev/Politician](https://github.com/0ldev/Politician) | 140 | 2026-12-28 | MIT | A versatile WiFi auditing swiss-knife for ESP32. Provides a professional C++ API for network discovery, performance testing, and security… | Média–Alta |

### Jogos, controles e teclados (14)

Peças típicas da categoria: placa com USB nativo (Leonardo/Micro/ESP32-S3/Pico) ou ESP32 + display/botões. Custo típico: R$ 80–450 (estimativa). Roteiro típico: Montar botões/display, subir firmware, mapear teclas/joystick e testar no PC.

| Projeto | ★ | Atualizado | Licença | O que faz (descrição do repo) | Dificuldade |
|---|---:|---|---|---|---|
| [scottbez1/splitflap](https://github.com/scottbez1/splitflap) | 4285 | 2026-12-30 | arquivo de licença presente (ver repo) | DIY split-flap display | Média |
| [joe-scotto/scottokeebs](https://github.com/joe-scotto/scottokeebs) | 1675 | 2026-12-29 | arquivo de licença presente (ver repo) | A collection of free-to-build handwired keyboard and macropad projects. | Média |
| [rossumur/esp_8_bit](https://github.com/rossumur/esp_8_bit) | 1216 | 2026-12-27 | sem arquivo LICENSE na raiz (ver repo) | Atari 8 bit computers, NES and SMS game consoles on your TV with nothing more than a ESP32 and a sense of nostalgia | Média |
| [pebri86/esplay-retro-emulation](https://github.com/pebri86/esplay-retro-emulation) | 532 | 2026-12-24 | MIT | Retro Emulation Collection for ESPlay Hardware, an ESP32 based game console | Média |
| [AlanChatham/UnoJoy](https://github.com/AlanChatham/UnoJoy) | 527 | 2026-11-30 | arquivo de licença presente (ver repo) | UnoJoy! allows you to easily turn an Arduino Uno (or Mega or Leonardo) into a PS3-compatible USB game controller | Média |
| [daveruiz/doom-nano](https://github.com/daveruiz/doom-nano) | 451 | 2026-12-15 | sem arquivo LICENSE na raiz (ver repo) | A 3d raycast engine for Arduino | Média |
| [mofosyne/arduino-gameboy-printer-emulator](https://github.com/mofosyne/arduino-gameboy-printer-emulator) | 368 | 2026-12-21 | GPL-3.0 | Code to emulate a gameboy printer via the gameboy link cable | Média |
| [lualiliu/esp32-gameboy](https://github.com/lualiliu/esp32-gameboy) | 251 | 2026-12-23 | GPL-3.0 | ESP32 Gameboy emulation based on Arduino | Média |
| [corax89/esp8266_game_engine](https://github.com/corax89/esp8266_game_engine) | 219 | 2026-12-14 | GPL-3.0 | Used ili9341 or ST7735. Contains a virtual machine running games from RAM. | Média |
| [nathanRamaNoodles/Tinker-Controller](https://github.com/nathanRamaNoodles/Tinker-Controller) | 198 | 2026-12-26 | GPL-3.0 | An open-source Game Controller App that allows you to use an Xbox/Ps4/Joycon or any controller that works with your phone to effortlessly… | Média |
| [LuiCat/ArduinoTaikoController](https://github.com/LuiCat/ArduinoTaikoController) | 163 | 2026-12-28 | MIT | Sketch for Arduino based taiko game controller circuit for PC and Nintendo Switch | Média |
| [TheDIYGuy999/RC_Transmitter](https://github.com/TheDIYGuy999/RC_Transmitter) | 150 | 2026-11-22 | MIT | An Arduino 2.4GHz and IR remote controller with OLED display | Média |
| [brownan/Gamecube-N64-Controller](https://github.com/brownan/Gamecube-N64-Controller) | 134 | 2026-12-21 | sem arquivo LICENSE na raiz (ver repo) | Connect a Gamecube controller to a Nintendo 64 using an Arduino | Média |
| [dmadison/NintendoExtensionCtrl](https://github.com/dmadison/NintendoExtensionCtrl) | 125 | 2026-08-30 | LGPL-3.0 | Arduino library for communicating with Nintendo extension controllers | Média |

### Música e áudio (14)

Peças típicas da categoria: ESP32/Uno/Teensy + DAC/amplificador ou módulo MIDI + potenciômetros. Custo típico: R$ 100–600 (estimativa). Roteiro típico: Ligar áudio com GND comum, subir sketch, ajustar buffer/latência e saída de linha antes de amplificar.

| Projeto | ★ | Atualizado | Licença | O que faz (descrição do repo) | Dificuldade |
|---|---:|---|---|---|---|
| [ggerganov/ggwave](https://github.com/ggerganov/ggwave) | 7994 | 2026-12-30 | MIT | Tiny data-over-sound library | Média–Alta |
| [omriharel/deej](https://github.com/omriharel/deej) | 5550 | 2026-12-26 | MIT | Set app volumes with real sliders! deej is an Arduino & Go project to let you build your own hardware mixer for Windows and Linux | Média–Alta |
| [shorepine/tulipcc](https://github.com/shorepine/tulipcc) | 989 | 2026-12-24 | MIT | The Tulip Creative Computer and AMYboard - portable Python synthesizers | Média–Alta |
| [dzlonline/the_synth](https://github.com/dzlonline/the_synth) | 359 | 2026-09-30 | MIT | A simple to use 4 polyphonic wavetable synthesizer library for Arduino. | Média–Alta |
| [midilab/aciduino](https://github.com/midilab/aciduino) | 344 | 2026-12-19 | MIT | Affordable and DIY, Roland TB-303 and TR-808 step sequencer clone and midi controller. Packed with additional features, specifically desi… | Média–Alta |
| [shorepine/alles](https://github.com/shorepine/alles) | 325 | 2026-12-10 | MIT | A many speaker distributed music synthesizer using UDP multicast over WiFi | Média–Alta |
| [marcel-licence/esp32_basic_synth](https://github.com/marcel-licence/esp32_basic_synth) | 322 | 2026-12-18 | GPL-3.0 | ESP32 based simple synthesizer project | Média–Alta |
| [joeSeggiola/arduino-eurorack-projects](https://github.com/joeSeggiola/arduino-eurorack-projects) | 312 | 2026-12-13 | GPL-3.0 | Eurorack modular synthesizer DIY projects with Arduino and C++ libraries. | Alta |
| [midilab/uClock](https://github.com/midilab/uClock) | 269 | 2026-12-22 | MIT | A tight BPM clock generator for Arduino and PlatformIO using hardware timer interruption. AVR, Teensy, STM32xx, ESP32 and RP2040 support | Média–Alta |
| [marcel-licence/ML_SynthTools](https://github.com/marcel-licence/ML_SynthTools) | 254 | 2026-12-19 | GPL-3.0 | ML_SynthTools | Média–Alta |
| [CoretechR/Retro-Audio](https://github.com/CoretechR/Retro-Audio) | 240 | 2026-12-30 | GPL-3.0 | Portable MP3 Player for Music and Audiobooks | Média–Alta |
| [copych/AcidBox](https://github.com/copych/AcidBox) | 231 | 2026-12-25 | MIT | ESP32 synth: all-in-one acid combo of two TB303's, a drum machine with fx chain, cd-quality | Média–Alta |
| [zueblin/Polaron](https://github.com/zueblin/Polaron) | 227 | 2026-12-02 | sem arquivo LICENSE na raiz (ver repo) | A DIY drum machine for the teensy microcontroller (hardware / software) | Média–Alta |
| [DhrBaksteen/ArduinoOPL2](https://github.com/DhrBaksteen/ArduinoOPL2) | 221 | 2026-11-30 | sem arquivo LICENSE na raiz (ver repo) | Arduino library for use with the OPL2 board (YM3812) and OPL3Duo (YMF262) | Média–Alta |

### Drones e RC (12)

Peças típicas da categoria: controladora (ESP32/Teensy/Uno) + IMU + ESCs + motores brushless + frame + LiPo. Custo típico: R$ 600–2.500 (estimativa). Roteiro típico: Sem hélices na bancada: calibrar IMU/ESC, testar failsafe, só voar em área aberta e dentro das regras ANAC/DECEA.

| Projeto | ★ | Atualizado | Licença | O que faz (descrição do repo) | Dificuldade |
|---|---:|---|---|---|---|
| [ExpressLRS/ExpressLRS](https://github.com/ExpressLRS/ExpressLRS) | 5648 | 2026-12-30 | GPL-3.0 | High Performance Open Source Radio Control Link | Alta |
| [espressif/esp-drone](https://github.com/espressif/esp-drone) | 2745 | 2026-12-30 | GPL-3.0 | Mini Drone/Quadcopter Firmware for ESP32 and ESP32-S Series SoCs. | Alta |
| [okalachev/flix](https://github.com/okalachev/flix) | 2668 | 2026-12-29 | sem arquivo LICENSE na raiz (ver repo) | Making an ESP32-based quadcopter from scratch | Alta |
| [nickrehm/dRehmFlight](https://github.com/nickrehm/dRehmFlight) | 1490 | 2026-12-29 | GPL-3.0 | Teensy/Arduino flight controller and stabilization for small-scale VTOL vehicles | Alta |
| [DroneBridge/ESP32](https://github.com/DroneBridge/ESP32) | 1183 | 2026-12-29 | Apache-2.0 | DroneBridge for ESP32. A secure & transparent telemetry link with support for WiFi and ESP-NOW. Supporting MAVLink, MSP, LTM or any other… | Alta |
| [rtlopez/esp-fc](https://github.com/rtlopez/esp-fc) | 935 | 2026-12-29 | MIT | Flight controller software for hobbyist - build your own flight controller. | Alta |
| [qqqlab/madflight](https://github.com/qqqlab/madflight) | 535 | 2026-12-28 | MIT | Flight Controller for ESP32 / Raspberry Pico / STM32 | Alta |
| [agamrossen/VolAnti](https://github.com/agamrossen/VolAnti) | 509 | 2026-12-29 | arquivo de licença presente (ver repo) | Open-source acoustic drone detection. It hears the propellers, not the radio, so it works against fibre-optic FPV aircraft that emit no s… | Alta |
| [songge8/CF-Drone](https://github.com/songge8/CF-Drone) | 459 | 2026-12-29 | arquivo de licença presente (ver repo) | ESP32无人机飞控固件 | Alta |
| [batear-io/batear](https://github.com/batear-io/batear) | 452 | 2026-12-29 | MIT | ● batear — Ultra-low-cost, off-grid acoustic drone detector. Edge computing. Protect your airspace with a microphone. | Alta |
| [ExpressLRS/ExpressLRS-Hardware](https://github.com/ExpressLRS/ExpressLRS-Hardware) | 440 | 2026-12-25 | arquivo de licença presente (ver repo) | Open-source PCB designs, schematics, and 3D-printable cases for ExpressLRS TX modules and receivers | Alta |
| [lobodol/drone-flight-controller](https://github.com/lobodol/drone-flight-controller) | 419 | 2026-12-29 | MIT | A quadcopter flight controller based on Arduino Uno | Alta |

### CNC, impressora 3D e fabricação (10)

Peças típicas da categoria: placa controladora (Mega/Uno/ESP32) + drivers A4988/DRV8825/TMC + motores de passo + fonte. Custo típico: R$ 300–2.000 (estimativa; máquina completa passa disso). Roteiro típico: Configurar firmware (passos/mm, endstops), testar eixo por eixo sem carga, calibrar corrente dos drivers.

| Projeto | ★ | Atualizado | Licença | O que faz (descrição do repo) | Dificuldade |
|---|---:|---|---|---|---|
| [MarlinFirmware/Marlin](https://github.com/MarlinFirmware/Marlin) | 17723 | 2026-12-29 | GPL-3.0 | Marlin is a firmware for RepRap 3D printers optimized for both 8 and 32 bit microcontrollers.  Marlin supports all common platforms.   Ma… | Alta |
| [grbl/grbl](https://github.com/grbl/grbl) | 6349 | 2026-12-27 | BSD | An open source, embedded, high performance g-code-parser and CNC milling controller written in optimized C that will run on a straight Ar… | Alta |
| [gnea/grbl](https://github.com/gnea/grbl) | 4613 | 2026-12-29 | BSD | An open source, embedded, high performance g-code-parser and CNC milling controller written in optimized C that will run on a straight Ar… | Alta |
| [luc-github/ESP3D](https://github.com/luc-github/ESP3D) | 2025 | 2026-12-21 | GPL-3.0 | FW for ESP8266/ESP8285/ESP32 used with 3D printer | Alta |
| [davidramiro/Marlin-Ai3M](https://github.com/davidramiro/Marlin-Ai3M) | 524 | 2026-12-24 | GPL-3.0 | 🖨 Marlin firmware optimized for the Anycubic i3 Mega 3D printer | Alta |
| [Paciente8159/uCNC](https://github.com/Paciente8159/uCNC) | 473 | 2026-12-29 | GPL-3.0 | µCNC - Universal CNC firmware for microcontrollers | Alta |
| [MarginallyClever/Makelangelo-software](https://github.com/MarginallyClever/Makelangelo-software) | 436 | 2026-12-03 | GPL-2.0 | Software for plotters - especially the wall-hanging polargraph also called Makelangelo. | Alta |
| [probonopd/WirelessPrinting](https://github.com/probonopd/WirelessPrinting) | 388 | 2026-12-28 | sem arquivo LICENSE na raiz (ver repo) | Print wirelessly from Cura, PrusaSlicer or Slic3r to your 3D printer connected to an ESP8266 or ESP32 module | Alta |
| [HackMan3D/HackMan3D-Orbit-Controller](https://github.com/HackMan3D/HackMan3D-Orbit-Controller) | 243 | 2026-12-29 | AGPL-3.0 | Open-source, fully 3D-printable 6-DOF controller for CAD and slicer navigation, powered by an Arduino Pro Micro and Hall-effect joysticks. | Alta |
| [MKFirmware/MK4duo](https://github.com/MKFirmware/MK4duo) | 210 | 2026-06-25 | GPL-3.0 | MK4duo Firmware Printers 3D for Arduino and Arduino due | Alta |

### Estação meteorológica e ambiente (9)

Peças típicas da categoria: ESP32/ESP8266 + DHT/BME280 + display e-paper/OLED. Custo típico: R$ 90–350 (estimativa). Roteiro típico: Ligar sensor I2C, pegar chave da API de clima, subir sketch e ajustar deep sleep.

| Projeto | ★ | Atualizado | Licença | O que faz (descrição do repo) | Dificuldade |
|---|---:|---|---|---|---|
| [lmarzen/esp32-weather-epd](https://github.com/lmarzen/esp32-weather-epd) | 6428 | 2026-12-29 | GPL-3.0 | A low-power E-Paper weather display powered by an ESP32 microcontroller. Utilizes the OpenWeatherMap API. | Baixa–Média |
| [mfactory-osaka/ESPTimeCast](https://github.com/mfactory-osaka/ESPTimeCast) | 1590 | 2026-12-29 | arquivo de licença presente (ver repo) | ESPTimeCast™ is a sleek, WiFi-connected LED matrix clock and weather display built on ESP8266/ESP32 and MAX7219. It combines real-time NT… | Baixa–Média |
| [G6EJD/ESP32-e-Paper-Weather-Display](https://github.com/G6EJD/ESP32-e-Paper-Weather-Display) | 1204 | 2026-12-24 | sem arquivo LICENSE na raiz (ver repo) | An ESP32 and 2.9", 4.2" or 7.5" ePaper Display reads Weather Underground data via their API and then displays the weather | Baixa–Média |
| [ThingPulse/esp8266-weather-station](https://github.com/ThingPulse/esp8266-weather-station) | 1154 | 2026-12-22 | sem arquivo LICENSE na raiz (ver repo) | ESP8266 Weather Station library supporting OpenWeatherMap, Aeris and other sources | Baixa–Média |
| [Eddddddddy/E-ink-esp32-arduino-weather-time-note](https://github.com/Eddddddddy/E-ink-esp32-arduino-weather-time-note) | 206 | 2026-12-18 | arquivo de licença presente (ver repo) | You can get time\weather\temperature-inside\humility-inside\pressure-inside\IAQ-inside\QQ-note\computer-info on this device. | Baixa–Média |
| [boustrophedon/eink-esp-weather-display](https://github.com/boustrophedon/eink-esp-weather-display) | 154 | 2026-05-15 | sem arquivo LICENSE na raiz (ver repo) | code for weather display using waveshare esp32 and 7.5" epaper display | Baixa–Média |
| [Bastelschlumpf/M5PaperWeather](https://github.com/Bastelschlumpf/M5PaperWeather) | 153 | 2026-11-25 | sem arquivo LICENSE na raiz (ver repo) | M5Paper project with weather information from openweathermap | Baixa–Média |
| [chrisjtwomey/inkplate10-weather-cal](https://github.com/chrisjtwomey/inkplate10-weather-cal) | 129 | 2026-10-31 | MIT | Displays today's date, weather forecast and a stylised map of your city using Inkplate10 (ESP32) | Baixa–Média |
| [DawningW/EInkAssistant](https://github.com/DawningW/EInkAssistant) | 121 | 2026-12-25 | GPL-3.0 | 基于 ESP8266/ESP32 的墨水屏气象站, 支持深度休眠, OTA 升级, 高度可配置, 扩展性强, 内置b站粉丝数显示和一言等示例 | Baixa–Média |

### Wearables e relógios (8)

Peças típicas da categoria: ESP32 + display e-paper/AMOLED + bateria LiPo pequena + caixa impressa 3D. Custo típico: R$ 150–500 (estimativa). Roteiro típico: Gravar firmware, configurar Wi-Fi/hora, montar caixa e gerenciar consumo (deep sleep).

| Projeto | ★ | Atualizado | Licença | O que faz (descrição do repo) | Dificuldade |
|---|---:|---|---|---|---|
| [sqfmi/Watchy](https://github.com/sqfmi/Watchy) | 2903 | 2026-12-27 | MIT | Watchy - An Open Source E-Ink Smartwatch | Média–Alta |
| [jnthas/clockwise](https://github.com/jnthas/clockwise) | 718 | 2026-12-29 | MIT | do-it-yourself, full-featured and smart wall clock device | Média–Alta |
| [qewer33/qpaperOS](https://github.com/qewer33/qpaperOS) | 503 | 2026-12-22 | arquivo de licença presente (ver repo) | Smartwatch firmware for the LILYGO T-Wrist E-Paper ESP32 development board | Média–Alta |
| [PopaSpinka/PopkaStudio](https://github.com/PopaSpinka/PopkaStudio) | 437 | 2026-12-29 | MIT | Design watch screens for ESP32 boards in your browser — and see them on the real watch in one click. | Média–Alta |
| [infinition/waveshare-watch-rs](https://github.com/infinition/waveshare-watch-rs) | 409 | 2026-12-29 | sem arquivo LICENSE na raiz (ver repo) | 100% Rust `no_std` smartwatch firmware for the Waveshare ESP32-S3-Touch-AMOLED-2.06 | Média–Alta |
| [Bellafaire/ESP32-Smart-Watch](https://github.com/Bellafaire/ESP32-Smart-Watch) | 264 | 2026-12-28 | MIT | An open source smartwatch based on the ESP32 compatible with the Arduino IDE. | Média–Alta |
| [Szybet/InkWatchy](https://github.com/Szybet/InkWatchy) | 238 | 2026-12-29 | GPL-3.0 | A firmware for the open source Watchy/Yatchy - with some unique features | Média–Alta |
| [Szybet/Yatchy](https://github.com/Szybet/Yatchy) | 188 | 2026-12-22 | sem arquivo LICENSE na raiz (ver repo) | A modular, hackable, improved watchy like watch | Média–Alta |

### Bibliotecas, firmware-base e ferramentas (21)

Peças típicas da categoria: só a placa que você já tem (Uno/Nano/ESP32/Pico). Custo típico: R$ 0–80 (estimativa; é software). Roteiro típico: Instalar pelo Library Manager/PlatformIO, rodar o exemplo oficial, adaptar pinos.

| Projeto | ★ | Atualizado | Licença | O que faz (descrição do repo) | Dificuldade |
|---|---:|---|---|---|---|
| [lvgl/lvgl](https://github.com/lvgl/lvgl) | 25512 | 2026-12-30 | arquivo de licença presente (ver repo) | A free and full-featured embedded UI library for small MCUs and 3D-capable MPUs. Build UIs with LVML (LVGL XML) using the LVGL Pro Editor… | Baixa–Média |
| [tinygo-org/tinygo](https://github.com/tinygo-org/tinygo) | 18294 | 2026-12-30 | Apache-2.0 | Go compiler for small places. Microcontrollers, WebAssembly (WASM/WASI), and command-line tools. Based on LLVM. | Baixa–Média |
| [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32) | 18076 | 2026-12-30 | arquivo de licença presente (ver repo) | Arduino core for the ESP32 family of SoCs | Baixa–Média |
| [arduino/Arduino](https://github.com/arduino/Arduino) | 14734 | 2026-12-29 | sem arquivo LICENSE na raiz (ver repo) | Arduino IDE 1.x | Baixa–Média |
| [rwaldron/johnny-five](https://github.com/rwaldron/johnny-five) | 13409 | 2026-12-28 | sem arquivo LICENSE na raiz (ver repo) | JavaScript Robotics and IoT programming framework, developed at Bocoup. | Baixa–Média |
| [platformio/platformio-core](https://github.com/platformio/platformio-core) | 9749 | 2026-12-30 | Apache-2.0 | Your Gateway to Embedded Software Development Excellence :alien: | Baixa–Média |
| [hybridgroup/gobot](https://github.com/hybridgroup/gobot) | 9518 | 2026-12-28 | arquivo de licença presente (ver repo) | Golang framework for robotics, drones, and the Internet of Things (IoT) | Baixa–Média |
| [nodemcu/nodemcu-firmware](https://github.com/nodemcu/nodemcu-firmware) | 7966 | 2026-12-28 | MIT | Lua based interactive firmware for ESP8266, ESP8285 and ESP32 | Baixa–Média |
| [tzapu/WiFiManager](https://github.com/tzapu/WiFiManager) | 7336 | 2026-12-29 | MIT | ESP8266 WiFi Connection manager with web captive portal | Baixa–Média |
| [bblanchon/ArduinoJson](https://github.com/bblanchon/ArduinoJson) | 7266 | 2026-12-28 | MIT | 📟 JSON library for Arduino and embedded C++. Simple and efficient. | Baixa–Média |
| [olikraus/u8g2](https://github.com/olikraus/u8g2) | 6812 | 2026-12-29 | ISC | U8glib library for monochrome displays, version 2 | Baixa–Média |
| [arduino/arduino-cli](https://github.com/arduino/arduino-cli) | 5125 | 2026-12-29 | GPL-3.0 | Arduino command line tool | Baixa–Média |
| [Arduino-IRremote/Arduino-IRremote](https://github.com/Arduino-IRremote/Arduino-IRremote) | 5093 | 2026-12-28 | MIT | Infrared remote library for Arduino: send and receive infrared signals with multiple protocols | Baixa–Média |
| [Bodmer/TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) | 5026 | 2026-12-29 | sem arquivo LICENSE na raiz (ver repo) | Arduino and PlatformIO IDE compatible TFT library optimised for the Raspberry Pi Pico (RP2040), STM32, ESP8266 and ESP32 that supports di… | Baixa–Média |
| [hybridgroup/cylon](https://github.com/hybridgroup/cylon) | 4205 | 2026-12-28 | Apache-2.0 | JavaScript framework for robotics, drones, and the Internet of Things (IoT) | Baixa–Média |
| [Lembed/Awesome-arduino](https://github.com/Lembed/Awesome-arduino) | 739 | 2026-12-27 | sem arquivo LICENSE na raiz (ver repo) | A curated list of awesome Arduino hardwares, libraries and softwares with update script | Baixa–Média |
| [prampec/IotWebConf](https://github.com/prampec/IotWebConf) | 581 | 2026-12-27 | MIT | ESP8266/ESP32 non-blocking WiFi/AP web configuration Arduino library | Baixa–Média |
| [JChristensen/DS3232RTC](https://github.com/JChristensen/DS3232RTC) | 437 | 2026-12-26 | GPL-3.0 | Arduino Library for Maxim Integrated DS3232 and DS3231 Real-Time Clocks | Baixa–Média |
| [etherkit/Si5351Arduino](https://github.com/etherkit/Si5351Arduino) | 297 | 2026-11-08 | sem arquivo LICENSE na raiz (ver repo) | Library for the Si5351 clock generator IC in the Arduino environment | Baixa–Média |
| [bitbank2/FastEPD](https://github.com/bitbank2/FastEPD) | 232 | 2026-12-22 | Apache-2.0 | Optimized library for driving parallel eink displays with the ESP32 | Baixa–Média |
| [msparks/arduino-ds1302](https://github.com/msparks/arduino-ds1302) | 185 | 2026-11-22 | sem arquivo LICENSE na raiz (ver repo) | Arduino library for the DS1302 Real Time Clock chip | Baixa–Média |

### Outros projetos (9)

Peças típicas da categoria: placa do projeto + módulo principal (RTC/display/etc.). Custo típico: R$ 60–400 (estimativa). Roteiro típico: Seguir o README do repo: ligar módulo, subir sketch, ajustar pinos.

| Projeto | ★ | Atualizado | Licença | O que faz (descrição do repo) | Dificuldade |
|---|---:|---|---|---|---|
| [crosspoint-reader/crosspoint-reader](https://github.com/crosspoint-reader/crosspoint-reader) | 9468 | 2026-12-30 | MIT | Open-source e-reader firmware | Baixa–Média |
| [jim11662418/ESP8266_WiFi_Analog_Clock](https://github.com/jim11662418/ESP8266_WiFi_Analog_Clock) | 570 | 2026-12-22 | MIT | Uses an ESP8266 module and an Arduino sketch to display the local time on a inexpensive analog quartz clock. | Baixa–Média |
| [M5ez/M5ez](https://github.com/M5ez/M5ez) | 390 | 2026-11-24 | LGPL-3.0 | Complete interface builder for the M5Stack, an ESP32 based mini tinker-computer | Baixa–Média |
| [Keralots/SmallOLED-PCMonitor](https://github.com/Keralots/SmallOLED-PCMonitor) | 285 | 2026-12-29 | sem arquivo LICENSE na raiz (ver repo) | ESP32-C3 + OLED desk monitor: live CPU/GPU/RAM/disk stats from a Windows/Linux companion app, and 12 animated retro clock styles when the… | Baixa–Média |
| [Montecri/GNSSTimeServer](https://github.com/Montecri/GNSSTimeServer) | 247 | 2026-12-17 | MIT | Ethernet/WiFi-enabled GNSS (GPS, BeiDou, GLONASS, Galileo) fed NTP/RDATE/PTP server based on ESP8266/ESP32 and Arduino | Baixa–Média |
| [NorthernWidget/DS3231](https://github.com/NorthernWidget/DS3231) | 221 | 2026-10-29 | Unlicense | Communicates between Arduino-programmed AVR and Maxim DS3231 RTC: splice of Ayars' (http://hacks.ayars.org/2011/04/ds3231-real-time-clock… | Baixa–Média |
| [adamtait/carpe-diem-clock](https://github.com/adamtait/carpe-diem-clock) | 188 | 2026-10-28 | GPL-3.0 | Countdown the years/days/seconds remaining in your life. | Baixa–Média |
| [Vallasc/clockclock24-replica](https://github.com/Vallasc/clockclock24-replica) | 174 | 2026-12-27 | AGPL-3.0 | My personal implementation of the "ClockClock 24" by Humans Since 1982. | Baixa–Média |
| [jarzebski/Arduino-DS3231](https://github.com/jarzebski/Arduino-DS3231) | 167 | 2026-07-14 | MIT | DS3231 Real-Time-Clock | Baixa–Média |

**Total: 200 projetos.**

## Como escolher sem se arrepender

- **Atualizado há mais de 2 anos + muita issue aberta** = projeto abandonado; só entra se você topa manter o código.
- **Sem LICENSE na raiz** = por padrão, todos os direitos reservados. Estudar e usar em casa, ok; vender produto com o código, não sem falar com o autor.
- **Peça específica cara** (lidar, M5Stack, Teensy, display grande) é o que estoura orçamento no Brasil — confira disponibilidade em loja BR antes de se apaixonar pelo projeto.
- Comece pelo destaque da categoria, não pelo projeto mais exótico: WLED/ESPHome/Tasmota ensinam Wi-Fi+OTA+MQTT que serve pra todos os outros.

