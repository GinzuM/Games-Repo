# Flipper Zero no celular? Dolphy e FlipperDroid verificados

Do reel da hexsecteam que o Ginzu mandou (print dos comentários com os links): **Dolphy** ([unvoiddd/Dolphy-App](https://github.com/unvoiddd/Dolphy-App), release 2.7 citada) e **FlipperDroid** ([Jeremiznoo/FlipperDroid](https://github.com/Jeremiznoo/FlipperDroid)), dois apps Android que prometem NFC, Bluetooth/BLE, infravermelho e diagnóstico de rede estilo Flipper Zero. Um comentário do reel resume o limite: *"it's impossible because of chipset capability"* — está meio certo, e a metade certa é a que importa. Verificado no GitHub público em **2027-01-01**.

> 🚨 **Regra de ouro, versão bolso:** só nos **seus** aparelhos, tags, cartões e rede, ou com autorização escrita. Clonar crachá/cartão de acesso alheio, emular credencial de outra pessoa, disparar spam BLE/deauth/IR contra aparelho dos outros e plugar BadUSB em computador que não é seu é invasão/fraude — art. 154-A do Código Penal (Lei 12.737/2012) e, pra cartão de pagamento, coisa pior. Ter o app é legal; o alvo é que decide. Ver [`README.md`](README.md) da seção.

## O limite físico: o que o celular não tem (e app nenhum instala)

Flipper Zero é hardware dedicado: rádio **sub-GHz** (CC1101, 300–928 MHz: portão, alarme, sensor), **RFID 125 kHz** (crachá antigo tipo EM4100/HID Prox), **iButton** (chave Dallas 1-Wire), **GPIO** (pinos pra ligar em circuito), **infravermelho com receptor** (aprende o controle apontando pra ele) e NFC com emulação de UID. Celular comum não tem nada disso no chipset — é física, não permissão:

| Função do Flipper | No celular | Por quê |
|---|---|---|
| Sub-GHz (portão/alarme) | ❌ impossível | não há rádio nessa faixa; só com dongle USB tipo CC1101 OTG |
| RFID 125 kHz | ❌ impossível | NFC do celular é 13,56 MHz, outra frequência e outra antena |
| iButton | ❌ impossível | sem contato 1-Wire |
| GPIO | ❌ impossível | sem pinos expostos |
| Infravermelho | ⚠️ só enviar, e só se tiver blaster | muitos celulares nem têm emissor IR; receptor pra aprender quase nenhum tem — alternativa é adaptador IR USB |
| NFC 13,56 MHz | ⚠️ parcial | lê/grava tag NDEF e alguns tipos (NTAG, parte de MIFARE conforme o controlador); emulação via HCE é de **aplicação** (AID), não clona UID nem cartão de pagamento/acesso protegido |
| Bluetooth/BLE | ✅ de verdade | scan, anúncio BLE, GATT, HID — o rádio existe e a API expõe |
| Rede local | ✅ de verdade | descoberta LAN, diagnóstico, câmera/impressora na rede — com os limites de Wi-Fi do Android (sem modo monitor) |

Ou seja: app "Flipper no celular" honesto é **NFC limitado + BLE + IR se houver blaster + ferramentas de rede**. Quem promete RFID 125 kHz, sub-GHz ou clonar crachá/cartão só com o app está vendendo tela bonita.

## 1. Dolphy — o mais completo, e o que exige mais cuidado

**O que é.** Multi-ferramenta Android (Kotlin/Compose, GPL-3.0, Android 8+): IR com base Flipper-IRDB e envio por blaster ou adaptador USB, BLE (anúncio/spam de pareamento, scanner tipo nRF, chat BLE sem criptografia), teclado/mouse HID Bluetooth, NFC (ler/gravar NDEF, apagar tag gravável, emular tag Type 4 via HCE — o próprio README admite que **não clona UID nem credencial de pagamento**), QR/servidor local de áudio, descoberta LAN/câmeras/impressoras IPP, casting e sistema de plugins Python/DEX. Sem root pra maioria; root/Shizuku só em operações privilegiadas (USB gadget/HID com fio, parte das ferramentas de rede). Permissões pedidas por módulo: Bluetooth scan/advertise, localização pra scan, NFC, USB, câmera/microfone/armazenamento/notificação conforme a ferramenta.

**Estado em 2027-01-01 — atenção.** O repositório oficial `unvoiddd/Dolphy-App` **não existe mais no GitHub** (404; tinha ~1.149 estrelas e 7 releases, a 2.7 entre elas). Segundo o autor no Telegram, a conta foi suspensa em 2026-12-04 após denúncia de malware e ele recorreu; o desenvolvimento seguiu por Telegram (2.8) e surgiram forks (ex.: `cameleonnbss/dolphy-enhanced`, GPL-3.0). Isso muda a regra de instalação: **não há mais "release oficial" verificável no GitHub** — APK solto em site de download, comentário ou canal é exatamente onde mora o golpe.

**O episódio do túnel SSH (o porquê da denúncia).** Análise pública de terceiro ([0xLoss](https://github.com/0xLoss/Deobfuscated-and-analyzed-Dolphy-app-source-code), 2026-07) encontrou numa versão antiga um `SshTunnelManager` que expunha o servidor local do app pra internet via túneis reversos (pinggy/localhost.run/serveo) sem documentar — na prática, serviço do seu celular acessível de fora furando NAT. O autor respondeu que foi descuido/vulnerabilidade e que removeu a lógica nas versões seguintes; o analista aceitou e reduziu o repo à análise. Não dá pra auditar aqui qual APK faz o quê — e é esse o ponto: **histórico de comportamento de rede não documentado + distribuição fora de loja/repo oficial = não instalar no celular principal.** Se for estudar, é em aparelho de teste, sem conta pessoal, conferindo hash do APK contra o que o canal oficial publicar e observando o tráfego (PCAPdroid, ver [`verificar-proprio-android.md`](verificar-proprio-android.md)). Plugin de terceiro roda dentro do processo do app, sem sandbox — plugin é código, trate como tal.

**Onde vaza/falha (red pra blue).** BLE spam/pareamento e IR jammer são negação de serviço em miniatura: no seu lab mostram como aparelho mal feito trava com anúncio forjado; fora dele, é perturbar os outros. A defesa que enxerga: pareamento Bluetooth com confirmação, BLE com endereço aleatório, TV/AC que não aceita comando de qualquer IR (quase nenhum — IR não autentica, por isso controle universal funciona), e no seu celular, permissão de Bluetooth/localização só enquanto usa.

## 2. FlipperDroid — projeto de estudo parado, promessa maior que o código

**O que é.** [Jeremiznoo/FlipperDroid](https://github.com/Jeremiznoo/FlipperDroid) (MIT, Kotlin, ~635 estrelas, criado 2025-07-10, **último commit 2025-08-27** — parado há mais de um ano, 14 commits, 1 release). Android 10+, testado pelo autor em Pixel 7 com LineageOS **rootado**. Manifest pede NFC, Bluetooth (scan/connect/advertise), Wi-Fi, localização fina, internet, armazenamento e USB.

**O que faz de verdade × o que o README promete.** Tem tela de IR usando `ConsumerIrManager` (só envia, e só em celular com blaster), NFC com serviço de emulação EMV via HCE, scan Bluetooth, ferramentas de rede básicas (ping/traceroute) e tela BadUSB. Mas **RFID 125 kHz é impossível no hardware** (tabela acima), "emular cartão bancário" via HCE não clona cartão de pagamento — no máximo responde APDU de aplicação própria, banco nenhum aceita — e BadUSB de verdade exige USB gadget com kernel/root, não é plugar e digitar em qualquer aparelho. O README vende "alternativa ao Flipper Zero"; o código entrega um esqueleto de estudo. Como leitura de código Kotlin/NFC/BLE ele serve; como ferramenta, está abandonado e atrás do Dolphy em tudo.

## Segurança de APK de terceiro (vale pros dois)

1. **Fonte:** só release do repositório oficial do autor. Repo sumiu ou link veio de comentário/site de APK = pare. Fork é outro autor, outra confiança — avalie do zero.
2. **Hash:** baixe, calcule o SHA-256 e confira com o publicado na release/canal oficial antes de instalar. Hash que só existe no mesmo site que hospeda o arquivo não prova nada.
3. **Assinatura:** APK fora da Play Store não tem revisão; confira permissões na instalação e desconfie de pedido fora do módulo (acessibilidade, administrador de dispositivo, SMS — nenhum dos dois precisa disso).
4. **Aparelho de teste:** celular velho sem banco/conta principal, ou perfil separado. Ferramenta de pesquisa wireless não mora junto do Pix.
5. **Rede:** primeira abertura com PCAPdroid/GlassWire olhando pra onde conecta. Servidor local/túnel que você não pediu = desinstala.

## Veredito

- **Dolphy:** o único dos dois que é ferramenta de verdade dentro do limite físico (BLE, NFC NDEF/HCE, IR com blaster/adaptador, LAN) — mas hoje **sem distribuição oficial verificável e com histórico de túnel não documentado**: estudar o código/fork e, se instalar, só em aparelho de teste com hash conferido. Não é substituto de Flipper: sem sub-GHz, sem 125 kHz, sem iButton/GPIO, sem aprender IR.
- **FlipperDroid:** pular como ferramenta (parado, promessa > código, RFID impossível); vale só como leitura de projeto Kotlin pequeno.
- **Quer Flipper de verdade?** É hardware: Flipper Zero ou placa de estudo (ESP32/CC1101/PN532) no lab — o celular entra como controle/inventário (Fing, ver [`wifi-ferramentas-do-post.md`](wifi-ferramentas-do-post.md)), não como rádio que ele não tem.

Cruza com [`mapa-61-ferramentas.md`](mapa-61-ferramentas.md) (categoria redes/descoberta e defesa/privacidade) e [`verificar-proprio-android.md`](verificar-proprio-android.md) (auditar o próprio aparelho) sem duplicar.
