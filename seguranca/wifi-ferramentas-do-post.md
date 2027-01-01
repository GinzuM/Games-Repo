# Cinco ferramentas de Wi-Fi — parecem hacker, são auditoria legal

Do carrossel do sidneyrodrigobr que o Ginzu mandou: Aircrack-ng, Wifite, Kismet, Wireshark e Fing, com roteador de teste isolado e checklist de defesa. Verificado nas fontes oficiais/GitHub público em **2027-01-01**.

Enquadramento da casa, red pra blue: pra cada ferramenta, **o que é, onde vaza/falha, a defesa que enxerga**.

> 🚨 **Crime é acessar Wi-Fi alheio.** Ter a ferramenta é legal; usar contra rede que não é sua, sem autorização escrita de quem pode autorizar, é invasão de dispositivo informático (art. 154-A do Código Penal, Lei 12.737/2012, pena endurecida pela Lei 14.155/2021) — mesmo "só pra ver se a senha é fraca", mesmo sem navegar. Deauth contra rede alheia ainda derruba o serviço dos outros. A regra de ouro do [`README.md`](README.md) desta seção vale inteira aqui: **só rede própria ou autorização escrita, com escopo**.

**Lab certo pra isso:** um roteador velho de teste, isolado da rede de casa/empresa (sem cabo pra LAN de produção, SSID próprio tipo `lab-ginzu`), um celular/notebook cliente seu conectado nele, e um adaptador Wi-Fi USB cujo chipset suporte **modo monitor e injeção** — sem isso, Aircrack-ng/Wifite/Kismet não enxergam o ar, e é o tropeço número um de quem começa. VM Kali com o adaptador USB passado pra dentro dela resolve sem mexer no sistema principal.

## 1. Aircrack-ng — a suíte clássica, peça por peça

**O que é.** [aircrack-ng/aircrack-ng](https://github.com/aircrack-ng/aircrack-ng) (GPL-2.0, ativo, ~8,1 mil estrelas em 2027-01-01): suíte de auditoria 802.11 — `airmon-ng` (modo monitor), `airodump-ng` (escuta e captura), `aireplay-ng` (injeção, incl. deauth), `aircrack-ng` (testa senha contra o handshake capturado com wordlist), `airdecap-ng` e cia. Já vem no Kali.

**Onde vaza/falha.** O ataque clássico é contra **WPA/WPA2-PSK com senha fraca**: captura o handshake de 4 vias e testa candidato offline — só acha se a senha estiver na lista. Senha longa e aleatória torna isso impraticável, e **WPA3 (SAE) não entrega handshake quebrável offline** do mesmo jeito. WEP, se ainda existir em algum canto, cai em minutos — é fóssil, não configuração. O erro de estudo é decorar a sequência de comandos sem entender o que cada frame faz; o erro de verdade é apontar pra rede do vizinho.

**A defesa que enxerga.** Deauth em rajada e cliente reconectando sem motivo aparecem no log do AP e em qualquer WIDS; handshake capturado não deixa rastro, mas a **senha longa + WPA3** mata a etapa seguinte. No seu roteador de teste, rode o ciclo completo: senha fraca de propósito → capture → quebre com lista pequena → troque pra frase-senha longa/WPA3 → tente de novo e veja falhar. Esse antes/depois é a aula.

## 2. Wifite — o automatizador (use depois de entender a mão)

**O que é.** [derv82/wifite2](https://github.com/derv82/wifite2) (GPL-2.0, ~8,4 mil estrelas; há forks ativos como o do kimocoder): script Python que orquestra Aircrack-ng, hashcat e cia. sozinho — WPS Pixie-Dust/PIN, handshake WPA, PMKID, e nos forks recentes até WPA3 SAE e downgrade de modo de transição. Menu, alvo, e ele tenta os métodos em sequência.

**Onde vaza/falha.** Automação sem entendimento: ele dispara deauth e tentativa em tudo que enxerga se você deixar, o que fora do lab isolado é barulho e crime. E o que ele "acha" continua limitado a senha fraca/WPS ligado — não é passe mágico contra rede bem configurada.

**A defesa que enxerga.** As mesmas assinaturas do Aircrack-ng, só que em volume e padrão de máquina: varredura de canal, deauth repetido, tentativa de WPS em sequência. Defesa: **WPS desligado** (PIN de 8 dígitos é o elo fraco clássico), WPA3, senha longa, e PMF (protected management frames) ligado quando o AP suporta — deauth forjado para de funcionar. Estude o Wifite **depois** do Aircrack-ng na mão, pra saber o que ele está fazendo por você.

## 3. Kismet — o olho passivo, WIDS de pobre

**O que é.** [kismetwireless/kismet](https://github.com/kismetwireless/kismet) (GPL-2.0, ativo, espelho do repo oficial): detector/sniffer sem fio passivo — descobre AP e cliente, registra quem aparece, canal, força de sinal, e serve de **sistema de detecção de intrusão sem fio (WIDS)** caseiro. Não quebra senha; observa.

**Onde vaza/falha.** Passivo não é invisível em tudo: ele não transmite, mas o que ele coleta (SSID, MAC, padrão de presença) é dado de rede alheia se você apontar pra fora do seu lab — coletar e guardar isso de vizinho/empresa sem autorização volta pra regra de ouro e pra LGPD. MAC aleatório de celular moderno também limita o rastreio de cliente, o que é bom saber dos dois lados.

**A defesa que enxerga.** É a defesa: Kismet rodando no seu lab/casa mostra AP novo com seu SSID (evil twin), AP desconhecido no canal, cliente estranho sondando. Pra quem trabalha com rede, é o conceito de monitoramento sem fio em miniatura — o mesmo raciocínio de sensor que empresa faz com WIDS comercial.

## 4. Wireshark — já está no repertório, aqui é o uso sem fio

**O que é.** Já documentado em [`pentest-ferramentas.md`](pentest-ferramentas.md) (Fase 1, GPL-2.0) — não duplicar. O acréscimo Wi-Fi: com adaptador em modo monitor, ele disseca frame 802.11 (beacon, probe, autenticação, deauth) e o handshake EAPOL, que é onde a teoria de redes vira pacote de verdade.

**Onde vaza/falha.** Captura em rede aberta ou com senha conhecida expõe o que vai sem TLS; em WPA2/WPA3, sem a senha você vê metadado (quem fala com quem, quando, quanto), não conteúdo. Capturar tráfego de terceiro pra ler conteúdo é interceptação — fora do lab, crime.

**A defesa que enxerga.** É a ferramenta blue de validar: o TLS está ativo mesmo? O cliente está vazando probe com SSID antigo? O deauth que derrubou todo mundo veio de onde? Quem sabe ler 802.11 no Wireshark diagnostica Wi-Fi de verdade, não no chute.

## 5. Fing — o inventário no bolso

**O que é.** App comercial (Fing Limited, grátis com premium) de descoberta de dispositivos na rede local: quem está conectado, fabricante, IP/MAC e portas abertas por aparelho. Já citado em [`verificar-proprio-android.md`](verificar-proprio-android.md) pra achar intruso e porta 5555/ADB — aqui ele fecha o kit como o passo zero, sem adaptador especial.

**Onde vaza/falha.** Ele só enxerga a rede onde o celular já está conectado — não quebra senha nem vê rede alheia por fora. O limite honesto: identificação de aparelho é heurística (MAC aleatório e aparelho genérico confundem), e a versão grátis empurra conta/premium; dado da sua rede vai pra nuvem deles se você deixar sincronizar, então revise o que compartilha.

**A defesa que enxerga.** É defesa pura: inventário rápido da própria rede. Aparelho que você não reconhece = senha vazada/fraca ou visita esquecida; cruze com o `nmap -sn` da rotina em [`nmap-referencia.md`](nmap-referencia.md).

## Checklist de defesa (o post acerta, aqui com o porquê)

- [ ] **Senha longa (frase-senha) e única** — é o que torna o handshake capturado inútil offline.
- [ ] **WPA3** quando roteador e clientes suportam; transição WPA2/WPA3 só enquanto houver aparelho velho, sabendo do downgrade.
- [ ] **WPS desligado** — PIN é o atalho que o Wifite adora.
- [ ] **Revisar dispositivos conectados** (Fing/painel do roteador) de tempos em tempos; desconhecido = trocar a senha.
- [ ] **Atualizar o firmware do roteador** e trocar a senha de admin padrão; admin só na LAN, nunca exposto pra internet.
- [ ] **Rede de convidado separada** pra visita e IoT, sem acesso à LAN principal — câmera/lâmpada comprometida não vira ponte pro seu PC.
- [ ] **PMF ligado** se o AP suportar; SSID escondido e filtro de MAC são teatro, não defesa — não conte com eles.

## Ordem de estudo sugerida

1. **Fing + painel do roteador** na sua rede: inventário e checklist acima aplicados de verdade.
2. **Kismet passivo** no lab: ver o ar, reconhecer seu AP e seus clientes.
3. **Aircrack-ng na mão** contra o roteador de teste isolado, ciclo senha fraca → quebra → WPA3/senha longa → falha.
4. **Wireshark** lendo a captura do passo 3, frame a frame.
5. **Wifite por último**, entendendo cada método que ele automatiza — e só no lab.

## Fontes

- Repos verificados no GitHub público em 2027-01-01: aircrack-ng/aircrack-ng, derv82/wifite2 (e fork kimocoder/wifite2), kismetwireless/kismet — dono, licença GPL-2.0 e atividade conferidos na data.
- Wireshark e Fing: já documentados neste repo (`pentest-ferramentas.md`, `verificar-proprio-android.md`); Fing conferido como app grátis com compras premium.
- Post de origem: carrossel do sidneyrodrigobr, 5 ferramentas de Wi-Fi legais com roteador de teste e checklist de defesa.
