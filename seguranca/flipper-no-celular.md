# Flipper Zero no celular? Dolphy e FlipperDroid verificados

Do reel da hexsecteam que o Ginzu mandou (print dos comentários com os links): **Dolphy** ([unvoiddd/Dolphy-App](https://github.com/unvoiddd/Dolphy-App), release 2.7 citada) e **FlipperDroid** ([Jeremiznoo/FlipperDroid](https://github.com/Jeremiznoo/FlipperDroid)), dois apps Android que prometem NFC, Bluetooth/BLE, infravermelho e diagnóstico de rede estilo Flipper Zero. Um comentário do reel resume o limite: *"it's impossible because of chipset capability"* — está meio certo, e a metade certa é a que importa. Verificado no GitHub público em **2027-01-01** e, no mesmo dia, auditado em profundidade a pedido do Ginzu (*"nem que tenha que ler 100% do código"* + critério prático: *"se funcionar algumas delas, sem infectar meu cell com vírus"*): leitura estática do código-fonte disponível dos dois e dos forks/mirrors do Dolphy — manifest, rede, telemetria, ofuscação, nativo, execução de comandos, plugins, histórico e fonte × APK. Nada instalado, nenhum APK baixado ou executado. O resumo da auditoria está no fim; o veredito prático é: **nenhum dos dois no celular principal** — e as funções que funcionam de verdade têm alternativa segura em loja oficial (tabela no fim).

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

**O que faz de verdade × o que o README promete** (auditoria de código, HEAD `2d368a2`, 58 arquivos Kotlin, ~5,9 mil linhas). Funciona: dump Mifare Classic só de setores com chave padrão (e só se o controlador NFC suportar Mifare Classic), BLE spam de pop-up de pareamento, lista de redes Wi-Fi (o "deauther" não desautentica nada, é só scan), ping/DNS/port-scan TCP básicos. Não funciona: **IR nunca** — botões são `/* TODO */`, não há chamada de transmissão nem permissão `TRANSMIT_IR` no manifest, nem com blaster (correção à primeira verificação, que dizia que enviava); **BadUSB com conceito invertido** (procura teclado plugado *no celular*, não vira teclado pro PC); **EMV é código morto/teatro** (leitor inalcançável pela navegação, emulação HCE só responde `90 00` a um SELECT, nenhum terminal aceita); traceroute fingido (portas comuns chamadas de "hop"); gerador de senha com `kotlin.random.Random`, não `SecureRandom`. **RFID 125 kHz tem zero código**, além de impossível no hardware. O README vende "alternativa ao Flipper Zero"; o código entrega um esqueleto de estudo abandonado (14 commits, issues sem resposta do autor).

## Segurança de APK de terceiro (vale pros dois)

1. **Fonte:** só release do repositório oficial do autor. Repo sumiu ou link veio de comentário/site de APK = pare. Fork é outro autor, outra confiança — avalie do zero.
2. **Hash:** baixe, calcule o SHA-256 e confira com o publicado na release/canal oficial antes de instalar. Hash que só existe no mesmo site que hospeda o arquivo não prova nada.
3. **Assinatura:** APK fora da Play Store não tem revisão; confira permissões na instalação e desconfie de pedido fora do módulo (acessibilidade, administrador de dispositivo, SMS — nenhum dos dois precisa disso).
4. **Aparelho de teste:** celular velho sem banco/conta principal, ou perfil separado. Ferramenta de pesquisa wireless não mora junto do Pix.
5. **Rede:** primeira abertura com PCAPdroid/GlassWire olhando pra onde conecta. Servidor local/túnel que você não pediu = desinstala.

## Auditoria de código (2027-01-01) — o que a leitura provou

### Dolphy e forks: sem malware escondido no fonte atual, confiança insuficiente mesmo assim

Auditados a fundo [`cameleonnbss/dolphy-enhanced`](https://github.com/cameleonnbss/dolphy-enhanced) (fork real, v3.9, último commit 2026-12-17, 205 arquivos Kotlin/Java, ~72 mil linhas), um mirror da linha original (`XbibzOfficial777/Dolphy-App`, mesma raiz do original), a reescrita defensiva `MrSpy00/DolphyX` e a análise do 0xLoss; outros mirrors conferidos por API.

- **O túnel SSH não existe mais no código público:** zero ocorrências de pinggy/localhost.run/serveo/ngrok/`SshTunnel` em todos os forks/mirrors conferidos, sem dependência JSch nem ofuscador de strings nos builds atuais. No APK antigo decompilado pelo 0xLoss ele existia (7 provedores hardcoded, disparava ao subir o servidor QR, strings ofuscadas) — função plausível pro QR spoofer, mas **não documentada**, e o fonte público das tags conferidas nunca o mostrou: ou saiu antes, ou o APK da época não batia com o fonte. Não dá pra distinguir com o que restou.
- **Sem telemetria:** nada de analytics/Firebase/Crashlytics, nenhum segredo hardcoded, sem acessibilidade/device admin/SMS/overlay/boot receiver. `READ_CONTACTS` só pra gravar vCard escolhido em tag NFC; `RECORD_AUDIO` só no módulo de hijack de fone Bluetooth. O fork enhanced ainda removeu permissões que o original declarava e não usava, e o `SECURITY.md` dele bate com o código — quase tudo.
- **O que continua sendo problema, por design:** o modo HTML do servidor QR **captura o que o visitante digita em qualquer campo, inclusive senha**, e mostra no app — ferramenta de phishing pronta, documentada no módulo, e o maior motivo de antivírus classificarem como hacktool. Servidor local em `0.0.0.0:8080–8110` restrito a clientes da LAN, mas sem autenticação dentro dela. **Plugins Python/JS/DEX rodam no processo do app, sem sandbox e sem assinatura** (o próprio app admite). O app **pede Shizuku e roda `su -c id` sozinho ~2,5 s após abrir**. Dois receivers de widget exportados sem permissão deixam qualquer app instalado disparar/parar o BLE spam. Releases atuais do enhanced são **APK debug, assinado com chave debug** (buildado pelo CI da tag; debuggable expõe dados via adb) — proveniência razoável via GitHub Actions, mas é exatamente o sinal que antivírus usa.
- **DolphyX** é o menos pior da família: removeu spam/jammer/hijack/BadUSB/phishing/brute-force/plugins/root (confirmado por busca no código), servidor QR com token, manifest enxuto. Continua sideload de autor único sem CI.
- **Não verificado:** assinatura real dos APKs e correspondência binário × fonte (exigiria baixar/decompilar), comportamento dinâmico, e o que o autor distribui hoje por Telegram (2.8+) — fora do GitHub, não auditável aqui.

### FlipperDroid: código limpo, APK não-verificável, binário root opaco

- **No Kotlin, nada de malware:** única URL hardcoded é a do próprio repo (botão "View on GitHub"); sem cliente HTTP, WebSocket, servidor, Firebase, analytics ou túnel; sem acessibilidade/SMS/câmera/microfone/contatos; sem ofuscação, Base64, reflection ou carregamento de código externo; dependências só AndroidX/Compose/ZXing de repositórios oficiais. A permissão de internet é explicada pelo port-scan/Nmap.
- **O problema é o que não dá pra auditar:** a release única (V1.0, 2025-07-11) é um APK de 23 MB **sem CI, sem config de assinatura no projeto** e com issue aberta alegando builds debug — não dá pra confirmar que o APK veio desse fonte. E dentro do repo vão o **binário do Nmap + 8 bibliotecas `.so` sem fonte, hash ou proveniência** (o commit se chama literalmente *"Add nmap whithout good binary"*), que o app copia pra `/data/local/tmp/`, dá `chmod -R 755` no diretório inteiro e executa via `su` com o texto digitado interpolado na string do shell root. Binário opaco + root = nunca conceder `su` a isso num celular com banco/Pix. Higiene de iniciante completa o quadro: `build/` inteiro commitado (1.367 de 1.507 arquivos), `local.properties` do autor no repo.
- **Não verificado:** o APK da release e os binários do Nmap (não baixados), comportamento em aparelho real — a tabela de funções é leitura de código + issues, não teste.

## Alternativas seguras pras funções que funcionam no celular

Critério do Ginzu: algumas funções funcionando, sem infectar o celular. Isso se resolve com app de loja oficial e desenvolvedor conhecido, um por função — nenhum "Flipper completo" seguro existe porque metade das funções (spam, jammer, hijack, phishing, brute-force) é o problema em si, não a implementação.

| Função | Alternativa verificável | Por quê |
|---|---|---|
| NFC ler/gravar tag NDEF | **NFC Tools** (wakdev, Play Store, atualizado 2026-12-09, sem coleta de dados declarada) | o padrão da categoria; lê tipo/UID, grava link/texto/Wi-Fi/contato |
| MIFARE Classic (dump/análise) | **MIFARE Classic Tool** (GPL-3.0, Play Store e F-Droid, ativo, ~6,7 mil estrelas) | código aberto desde 2012, dicionário de chaves, export de dump de verdade; depende do controlador NFC suportar Classic |
| BLE scan/GATT/anúncio | **nRF Connect for Mobile** (Nordic Semiconductor, Play Store; código em `NordicSemiconductor/Android-nRF-Connect`) | ferramenta oficial de quem faz o chip BLE; scan, RSSI, serviços/características, advertising legítimo |
| IR (só com blaster) | **IR Blaster Remote** (GPL-3.0, F-Droid, importa arquivo `.ir` do Flipper) ou app do fabricante (ex.: Mi Remote em Xiaomi) | sem blaster não há app que resolva; com blaster, esses enviam de verdade |
| Rede local/dispositivos/portas | **NetLens** (AGPL-3.0, F-Droid, sem ads/tracking) ou **Fing** (Play Store, ver [`wifi-ferramentas-do-post.md`](wifi-ferramentas-do-post.md)) | descoberta LAN, port scan, Wi-Fi analyzer sem sideload |
| Senha/QR | gerador do **Bitwarden** | `SecureRandom` de verdade, não o gerador do FlipperDroid |
| Nmap | Termux com pacote oficial (scan básico sem root) na própria rede | binário de repositório conhecido, sem `su` pra app de terceiro |

## Veredito

- **No celular principal: nenhum dos dois.** Não por vírus escondido comprovado — a auditoria não achou malware oculto no fonte atual de nenhum dos dois — e sim porque "sem infectar" não dá pra garantir: Dolphy hoje é sideload de fork com APK debug, plugins com execução arbitrária, pedido automático de root, módulo de phishing e histórico de rede não documentada com conta suspensa; FlipperDroid é APK não-verificável com binário opaco executado como root, abandonado e com a maioria das funções quebradas ou fingidas.
- **Melhor e mais confiável dos dois, se for pra aparelho de teste:** o fork **dolphy-enhanced** é o mais completo e transparente (código legível, `SECURITY.md` honesto, CI, sem túnel/telemetria) — só em aparelho de teste ou perfil sem conta principal, conferindo o SHA-256 da release, negando root/Shizuku/contatos/microfone e **sem plugin de terceiro**. O **DolphyX** é o candidato menos pior se a ideia é só "algumas funções funcionando" sem as partes ofensivas. **FlipperDroid: pular** — nem em aparelho de teste ele entrega o que promete, e nunca conceder `su`.
- **Pro celular do dia a dia:** a tabela de alternativas acima cobre tudo que funciona de verdade (NFC, BLE, IR com blaster, rede local) com loja oficial e código aberto ou fabricante conhecido.
- **Quer Flipper de verdade?** É hardware: Flipper Zero ou placa de estudo (ESP32/CC1101/PN532) no lab — o celular entra como controle/inventário, não como rádio que ele não tem.

Cruza com [`mapa-61-ferramentas.md`](mapa-61-ferramentas.md) (categoria redes/descoberta e defesa/privacidade) e [`verificar-proprio-android.md`](verificar-proprio-android.md) (auditar o próprio aparelho) sem duplicar.
