# Segurança — red team e blue team juntos

Seção pra estudar ethical hacking do jeito que funciona de verdade: **atacar o seu próprio lab pra aprender a defender, e defender pensando como quem ataca.** Red sem blue vira só ferramenta decorada; blue sem red vira regra que ninguém testou. Aqui os dois andam em ciclo.

## A regra de ouro (antes de qualquer ferramenta)

> **Só lab próprio ou alvo com autorização escrita.** Sem exceção, sem "foi só um scanzinho", sem "o site é público então pode".

- **Lab próprio:** máquina virtual sua, container seu, rede isolada sua, aplicação vulnerável feita pra treino rodando na sua máquina. Aqui pode tudo — é pra isso que lab existe.
- **Alvo autorizado:** pentest contratado, programa de bug bounty dentro do escopo publicado, ou sistema do seu trabalho com autorização **por escrito** de quem pode autorizar (escopo, janela de horário e o que é proibido, tudo registrado). Autorização verbal de colega não é autorização.
- **Fora disso:** não testa, não escaneia, não tenta login, não "só confere se tá vulnerável". Curiosidade não é escopo.

### A lei brasileira, em linguagem simples

- **Lei 12.737/2012** (a "Lei Carolina Dieckmann") criou o crime de **invasão de dispositivo informático** no art. 154-A do Código Penal: invadir aparelho/sistema alheio pra obter, alterar ou destruir dados **sem autorização** do dono, ou instalar vulnerabilidade pra vantagem ilícita. A **Lei 14.155/2021** endureceu a pena: hoje é **reclusão de 1 a 4 anos e multa**; se da invasão sair comunicação privada, segredo comercial ou controle remoto do aparelho, sobe pra **2 a 5 anos**. Ou seja: a diferença entre "pentester" e "réu" é um papel assinado chamado autorização.
- **LGPD (Lei 13.709/2018):** dado pessoal de terceiro não é brinquedo. Mesmo dado que está público na internet continua tendo dono: a LGPD (art. 7º, §§ 3º e 4º) diz que tratar dado de acesso público exige considerar a finalidade e a boa-fé de quem publicou — público ≠ liberado pra qualquer uso. Coletar, cruzar e divulgar dado pessoal de alguém sem base legal pode gerar sanção da ANPD, processo civil e, dependendo do caso, crime. Na prática desta seção: **nada de doxxing, nada de endereço/telefone/documento de ninguém, nada de montar dossiê de terceiro.**
- Isto é resumo pra estudo, não parecer jurídico. Na dúvida real, advogado.

## Como estudar red + blue juntos (o ciclo)

Pra cada técnica, rode o ciclo inteiro — é ele que transforma ferramenta em entendimento:

1. **Ataque no lab (red):** execute a técnica contra o seu alvo de treino. Anote o comando, o que ele faz na rede/sistema e o que você obteve.
2. **Veja o rastro (blue):** abra o log do alvo (auth.log, log do servidor web, Zabbix, Wireshark/tcpdump). Que linha o ataque gerou? Que porta, que user-agent, que padrão?
3. **Defenda (blue):** aplique a mitigação — fechar porta, regra de firewall, fail2ban, patch, MFA, header de segurança, regra de detecção.
4. **Ataque de novo (red):** a defesa segurou? Dá pra contornar? Se contornou, volte ao passo 2. Se segurou, você aprendeu os dois lados da mesma moeda.
5. **Registre:** uma nota curta por técnica (ataque / rastro / defesa / resultado). É esse caderno que vira repertório de verdade — e portfólio.

Regra prática de tempo: pra cada hora rodando ferramenta de ataque, uma hora lendo log e configurando defesa. Quem só ataca vira script kiddie com diploma; quem fecha o ciclo vira o cara que a empresa quer contratar.

## Mapa da seção

- [`pentest-ferramentas.md`](pentest-ferramentas.md) — o arsenal red: reconhecimento, scan, enumeração e exploração **só em lab/autorizado**, com o que cada ferramenta faz e o rastro que deixa.
- [`defesa-blue-team.md`](defesa-blue-team.md) — o lado blue: logs, detecção, hardening, firewall, monitoramento (incluindo o Zabbix do dia a dia) e resposta a incidente.
- [`osint-pessoas.md`](osint-pessoas.md) — OSINT de pessoas **só defensivo**: auditar a própria exposição (Sherlock/Maigret no seu username, Have I Been Pwned, EXIF, busca reversa de imagem) e reduzir a pegada digital. Limite ético/legal explícito.
- [`labs-e-treino.md`](labs-e-treino.md) — onde treinar sem risco: VMs e aplicações vulneráveis locais, plataformas de CTF/lab, como montar o ambiente isolado e o SadServers (servidor Linux quebrado pra diagnosticar/consertar no navegador, teste automático, cenário fácil sem cadastro verificado em 2027-01-01).
- [`repos-de-estudo-do-post.md`](repos-de-estudo-do-post.md) — os cinco do post do sidneyrodrigobr verificados em 2026-12-30: OWASP (fundação, não repo: Top 10, Cheat Sheets, WSTG, ASVS), SecLists, PayloadsAllTheThings, HackTricks e awesome-osint (limite defensivo), um por vez no lab, com ordem de estudo e a defesa que enxerga cada um.
- [`comandos-essenciais-lab.md`](comandos-essenciais-lab.md) — 100 comandos de terminal pra virar reflexo, referência própria inspirada no post do sidneyrodrigobr (2026-12-31), sem copiar a lista dele: Linux base, arquivos e permissões, inventário da própria rede, leitura do próprio tráfego, logs, pacotes e Python no terminal, cada um com exemplo seguro e olhar blue; treino uma categoria por vez com flashcard/repetição espaçada (formato do Instech).
- [`nmap-referencia.md`](nmap-referencia.md) — referência completa de Nmap, própria, inspirada no carrossel do sidneyrodrigobr (2026-12-31) sem copiar a lista: 97 comandos/grupos em 8 categorias (descoberta de hosts, tipos de varredura, versão/SO, scripts NSE defensivos, timing, evasão só como conceito blue, saída/relatório com ndiff e rotina semanal de auditoria da própria rede), cada um com exemplo seguro, rastro no log e defesa; aprofunda o básico de `pentest-ferramentas.md` e `comandos-essenciais-lab.md` sem duplicar.
- [`wifi-ferramentas-do-post.md`](wifi-ferramentas-do-post.md) — as 5 ferramentas de Wi-Fi do carrossel do sidneyrodrigobr verificadas em 2027-01-01 (Aircrack-ng, Wifite, Kismet, Wireshark, Fing): red pra blue, roteador de teste isolado, checklist de defesa (senha longa, WPA3, WPS desligado, revisar dispositivos, firmware, rede de convidado) e o crime explícito de acessar Wi-Fi alheio — só rede própria/autorização escrita.
- [`mapa-61-ferramentas.md`](mapa-61-ferramentas.md) — mapa das 61 ferramentas do carrossel do sidneyrodrigobr (2027-01-01) nas 8 categorias dele (redes/descoberta, web autorizado, superfície/OSINT defensiva, vulnerabilidade/inteligência, Linux/código, código/configuração segura, forense/Blue Team, defesa/privacidade), sem inventar a lista dos slides: 30 citadas no post + 31 complementos da casa, 41 já documentadas aqui e 20 novas com finalidade, link fácil e grátis × pago; ordem de estudo uma por vez colada na trilha de cibersegurança — instalar 61 não é estudar.
- [`flipper-no-celular.md`](flipper-no-celular.md) — Dolphy e FlipperDroid verificados em 2027-01-01: o limite físico do celular (sem sub-GHz, sem RFID 125 kHz, sem iButton/GPIO, IR só com blaster, NFC/HCE não clona UID nem cartão), auditoria de código dos dois e dos forks do Dolphy: sem malware escondido no fonte atual e túnel SSH fora do código público, mas nenhum dos dois no celular principal (Dolphy = sideload debug com plugins/root automático/phishing; FlipperDroid = APK não-verificável com binário Nmap opaco via root, IR/BadUSB/EMV não funcionam); alternativas seguras por função em loja oficial (NFC Tools, MIFARE Classic Tool, nRF Connect, IR Blaster F-Droid, NetLens/Fing) — só nos próprios aparelhos/tags.
- [`verificar-proprio-android.md`](verificar-proprio-android.md) — tem alguém conectado no meu celular? Checagem manual (depuração sem fio/pareamentos, acessibilidade, administrador, VPN, apps recentes), nmap/Fing na própria rede procurando 5555/ADB, PCAPdroid/GlassWire pra ver pra onde os apps conectam, Play Protect/Malwarebytes/Hypatia, MVT da Amnesty pra suspeita séria e o procedimento pra celular usado/infectado — com o limite honesto de que nada prova 100% limpo.

E a seção irmã, que já existia: [`../osint/`](../osint/README.md) — OSINT defensivo de infraestrutura ([`ip-e-rede.md`](../osint/ip-e-rede.md), [`dominios-e-sites.md`](../osint/dominios-e-sites.md), [`usuarios-e-vazamentos.md`](../osint/usuarios-e-vazamentos.md), [`sites-e-ferramentas-online.md`](../osint/sites-e-ferramentas-online.md)). Investigar IP/domínio/vazamento é lá; aqui é técnica de ataque/defesa e exposição pessoal. Sem duplicar: um linka o outro.

## Trilha sugerida, em fases

Sem pressa e sem pular fase — cada uma usa a anterior. Ritmo realista pra quem trabalha: uma fase por vez, fechando o ciclo red→blue em cada técnica.

- **Fase 0 — Base de rede e Linux.** TCP/IP, DNS, HTTP, portas e serviços; terminal Linux sem medo (permissão, processo, log, `ss`, `tcpdump`). Sem isso, ferramenta vira magia negra. O trabalho com rede/ISP já conta muito aqui.
- **Fase 1 — Lab e reconhecimento.** Montar o lab isolado ([`labs-e-treino.md`](labs-e-treino.md)), subir um alvo vulnerável local e aprender recon/scan contra ele ([`pentest-ferramentas.md`](pentest-ferramentas.md)), sempre olhando o log do outro lado. Junto: auditar a própria exposição ([`osint-pessoas.md`](osint-pessoas.md)) — é rápido, defensivo e já rende correção real nas suas contas.
- **Fase 2 — Web.** Como aplicação web quebra (injeção, XSS, autenticação fraca, controle de acesso) e como se defende (validação, RLS/permissão, header, rate limit) — conversa direto com a stack Vercel + Supabase que você já usa. Lab local tipo DVWA/Juice Shop.
- **Fase 3 — Defesa de verdade.** Logs e detecção ([`defesa-blue-team.md`](defesa-blue-team.md)): ler log como quem lê história, regra de alerta que não vira ruído, hardening de servidor Linux, backup testado. É a fase que mais paga no trabalho atual.
- **Fase 4 — Aprofundar um lado.** Aí sim escolher ênfase (red: exploração e pós-exploração em lab; blue: SOC, forense, resposta a incidente) e mirar certificação/lab avançado — com o outro lado sempre no ciclo, nunca abandonado.
- **Sempre:** anotar cada técnica no formato ataque/rastro/defesa. Em seis meses esse caderno vale mais que qualquer curso avulso.

## Onde o Artex entra

O **Artex** ([BaaRai/ARTEX](https://github.com/BaaRai/ARTEX), verificado no GitHub em 2026-12-27: sistema self-hosted de pentest autônomo com IA, AGPL-3.0) é o lab da segunda-feira: instalar via Docker, painel local, e o primeiro teste **contra um alvo local de treino** (DVWA/Juice Shop na sua rede isolada), com escopo e orçamento de tokens definidos antes de rodar.

Como ele se encaixa na trilha: é ferramenta de **Fase 1–2 com supervisão**, não atalho pra pular fase. O valor dele pro estudo é o relatório com evidências — você lê cada achado, reproduz na mão no lab (red), confere o rastro no log e aplica a defesa (blue). Se ele achar algo que você não sabe reproduzir nem explicar, aquilo ainda não é conhecimento seu: é o próximo item da trilha.

Cuidados que valem pra ele e pra qualquer ferramenta do tipo:

- **Só o repositório oficial** — circulam versões alternativas com malware; clone de fonte duvidosa em máquina de trabalho é incidente esperando acontecer.
- **Escopo fechado e local:** alvo é o seu lab; nunca apontar agente autônomo pra rede de terceiro, nem "só pra ver o que ele faz". Autonomia sem escopo é a regra de ouro quebrada em velocidade de máquina.
- **Segredo fora do repo:** chaves geradas ficam no `.env` local, nunca commitadas — igual ao resto do repertório.
