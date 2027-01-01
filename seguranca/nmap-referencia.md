# Nmap — referência completa pra auditar a própria rede

Referência própria, inspirada no carrossel do sidneyrodrigobr sobre 208 comandos do Nmap (2026-12-31). Não é a lista do post: é a nossa, organizada pelo que o Nmap realmente faz — descobrir host, varrer porta, identificar serviço e SO, rodar script NSE, controlar tempo, reconhecer evasão pelo lado blue, gerar relatório comparável e fechar com uma rotina de auditoria da própria rede. O básico já estava em [`pentest-ferramentas.md`](pentest-ferramentas.md) (o Nmap como ferramenta de fase) e em [`comandos-essenciais-lab.md`](comandos-essenciais-lab.md) (`-sn` e `-sV` entre os 100); aqui é o aprofundamento, sem duplicar os dois.

> **Regra de ouro, sem exceção:** só rede própria ou alvo com autorização escrita. Nmap é a ferramenta que mais parece inofensiva e mais rápido vira problema: varrer a rede do provedor, da empresa, do vizinho ou "um IP qualquer pra testar" sem autorização é exatamente o que a regra proíbe (ver [`README.md`](README.md) desta seção, Lei 12.737/2012 e LGPD). Único alvo público que o próprio projeto autoriza pra scan leve: `scanme.nmap.org`. Todo exemplo abaixo usa faixa de laboratório (`192.168.56.0/24`, rede host-only de VM) ou a sua LAN — troque pela sua faixa, nunca pela dos outros.

## Como ler esta página

- **Contagem:** 97 comandos/grupos em 8 categorias (13 + 16 + 10 + 16 + 12 + 10 + 12 + 8). Grupo é linha que junta flags irmãs (ex.: `-sF`/`-sN`/`-sX`) porque decorar separado não ensina nada a mais.
- **Cada linha:** o que faz, exemplo seguro na própria rede/lab e o olhar blue — que rastro deixa no log/IDS e qual defesa enxerga ou reduz aquilo.
- **Privilégio:** scan SYN (`-sS`), UDP (`-sU`), SO (`-O`) e a maioria dos truques de pacote cru exigem root (`sudo`). Scan connect (`-sT`) e descoberta simples rodam como usuário comum. Se o resultado parecer estranho sem root, provavelmente o Nmap trocou o tipo de scan sozinho — ele avisa, leia o aviso.
- **Estados de porta, o vocabulário mínimo:** `open` (serviço aceitando conexão), `closed` (host respondeu, nada ouvindo — host vivo, porta livre), `filtered` (firewall engoliu o pacote, sem resposta ou ICMP proibido), `unfiltered` (chegou, mas não dá pra saber se aberta — típico do scan ACK), `open|filtered` (silêncio que pode ser os dois — típico de UDP e FIN) e `closed|filtered`. Quem lê `filtered` como "fechada e segura" não entendeu: filtrada é o firewall falando, fechada é o host falando.
- **Treino:** mesmo método de [`comandos-essenciais-lab.md`](comandos-essenciais-lab.md) — uma categoria por vez no lab, flashcard frente/verso no formato do Instech (complete o comando), ciclo red→blue olhando o log do alvo depois de cada varredura, e a **regra de avanço** de [`repos-de-estudo-do-post.md`](repos-de-estudo-do-post.md): só avança quando explica o comando sem abrir esta página. Nmap decorado sem lab some; Nmap rodado contra a própria rede toda semana vira inventário.

---

## 1. Descoberta de hosts — quem está vivo na sua rede (13)

Antes de porta, host. Descoberta errada contamina tudo depois: host que não responde ping pode estar vivo com firewall, e host "vivo" pode ser só o roteador respondendo por ele.

| Comando | O que faz | Exemplo seguro (sua rede/lab) | Olhar blue |
|---|---|---|---|
| `nmap -sn` | Descoberta sem varrer porta (o antigo `-sP`): ping + sondas, lista quem responde | `nmap -sn 192.168.56.0/24` | No roteador/IDS aparece como varredura de ICMP/ARP; na sua rede é inventário legítimo, vindo de fora é reconhecimento |
| `nmap -Pn` | Pula a descoberta e trata todo alvo como vivo | `nmap -Pn 192.168.56.10` | Necessário contra host que bloqueia ping; custo: varre IP morto e demora — e o log do alvo mostra scan sem ping antes, assinatura clássica |
| `nmap -PS` | Sonda TCP SYN em portas (padrão 80) pra descobrir host | `nmap -PS22,80,443 192.168.56.0/24` | SYN sem completar handshake em massa = padrão que Suricata/Zeek marcam fácil |
| `nmap -PA` | Sonda TCP ACK: host vivo responde RST mesmo com firewall stateful no meio | `nmap -PA80 192.168.56.0/24` | ACK fora de conexão é anômalo por natureza; IDS decente alerta |
| `nmap -PU` | Sonda UDP (padrão porta 40125): ICMP porta inalcançável = host vivo | `nmap -PU53,161 192.168.56.0/24` | Rajada UDP + ICMP de volta é rastro visível em qualquer captura |
| `nmap -PE` / `-PP` / `-PM` | ICMP echo / timestamp / netmask: os três "pings" clássicos | `sudo nmap -PE -PP -PM 192.168.56.0/24` | Echo em sequência pra faixa inteira é a varredura mais fácil de detectar que existe |
| `nmap -PR` | Descoberta por ARP, só na LAN local — a mais confiável em casa | `sudo nmap -PR -sn 192.168.56.0/24` | ARP não atravessa roteador: quem faz isso já está dentro da sua rede; se não foi você, é incidente |
| `nmap -n` | Nunca resolve DNS reverso: mais rápido e sem vazar consulta | `nmap -n -sn 192.168.56.0/24` | Sem `-n`, cada IP vira consulta DNS: seu resolvedor vê a lista de alvos antes do scan |
| `nmap -R` | Resolve DNS sempre, mesmo pra host que não respondeu | `nmap -R -sn 192.168.56.0/24` | Nome interno revelado no relatório é inventário; nome de terceiro consultado em massa é rastro no DNS dele |
| `--dns-servers` | Usa resolvedores específicos em vez do sistema | `nmap --dns-servers 192.168.56.1 -sn 192.168.56.0/24` | Apontar pra DNS que você controla mostra o que a varredura pergunta; DNS público vira testemunha |
| `nmap -sL` | Só lista alvos e nomes, sem mandar pacote nenhum | `nmap -sL 192.168.56.0/24` | Zero rastro na rede: confira o escopo aqui antes de qualquer scan de verdade |
| `--exclude` / `--excludefile` | Exclui IPs do escopo (impressora frágil, câmera, o que não pode cair) | `nmap -sn 192.168.56.0/24 --exclude 192.168.56.1` | Escopo com exclusão registrada é o que separa auditoria de acidente; em trabalho autorizado, vai no papel |
| `-iL` | Lê alvos de arquivo, um por linha | `nmap -sn -iL ~/lab/alvos.txt` | Arquivo de alvos revisado antes = menos chance de varrer a faixa errada por typo |

## 2. Varredura de portas — os tipos de scan e o que cada resposta significa (16)

O tipo de scan define o pacote, o privilégio e o rastro. SYN é o padrão com root porque é rápido e não completa conexão; connect é o padrão sem root e o mais barulhento no log da aplicação.

| Comando | O que faz | Exemplo seguro | Olhar blue |
|---|---|---|---|
| `nmap -sS` | SYN stealth: manda SYN, lê SYN/ACK (aberta) ou RST (fechada), nunca completa | `sudo nmap -sS 192.168.56.10` | "Stealth" é nome de marketing: meio-handshake em centenas de portas é assinatura de IDS desde os anos 90 |
| `nmap -sT` | Connect: handshake TCP completo via sistema operacional, sem root | `nmap -sT 192.168.56.10` | Conexão completa cai no log da aplicação (SSH, web, banco): o scan mais visível de todos |
| `nmap -sU` | UDP: sem resposta pode ser aberta ou filtrada; ICMP inalcançável é fechada | `sudo nmap -sU --top-ports 50 192.168.56.10` | Lento por natureza (rate limit de ICMP); DNS/SNMP/NTP abertos em UDP são achado clássico de auditoria |
| `nmap -sA` | ACK: mapeia regra de firewall (filtrada × não filtrada), não diz aberta/fechada | `sudo nmap -sA 192.168.56.10` | Serve pra auditar se o seu firewall filtra de verdade ou só finge; ACK solto em log é anomalia |
| `nmap -sF` / `-sN` / `-sX` | FIN / Null / Xmas: pacotes sem SYN; fechada responde RST, aberta silencia | `sudo nmap -sF 192.168.56.10` | Não funciona contra Windows (responde RST sempre); pacote com flags impossíveis é o que IDS adora flagrar — ver categoria 6 |
| `nmap -sW` | Window: igual ao ACK, mas lê o tamanho da janela pra inferir aberta | `sudo nmap -sW 192.168.56.10` | Nicho histórico; valor hoje é entender que detalhe de implementação vaza informação |
| `nmap -sM` | Maimon: FIN/ACK, alguns BSD respondem diferente em porta aberta | `sudo nmap -sM 192.168.56.10` | Outro fóssil útil: sistema que responde "errado" entrega a família do SO |
| `nmap -sI` | Idle/zombie: usa o IP ID de um terceiro ocioso pra inferir porta sem tocar o alvo | só conceito, no lab com zombie seu | O blue enxerga scan vindo do zombie, não do atacante; defesa é IP ID aleatório (padrão moderno) e não deixar host ocioso exposto |
| `--scanflags` | Monta flags TCP na mão (URG/ACK/PSH/RST/SYN/FIN) | `sudo nmap --scanflags SYNFIN 192.168.56.10` | Flag impossível em captura = ferramenta, não aplicação; regra de IDS pega no ato |
| `-p` | Portas específicas ou faixa | `nmap -p 22,80,443,8000-8100 192.168.56.10` | Escopo pequeno, rastro pequeno; auditoria boa começa sabendo quais portas importam |
| `-p-` | Todas as 65535 portas TCP | `sudo nmap -p- --min-rate 1000 192.168.56.10` | O scan que acha o serviço esquecido na porta alta; também o mais barulhento — em rede sua, agende; fora dela, nunca sem autorização |
| `-F` | Fast: só as 100 portas mais comuns | `nmap -F 192.168.56.10` | Triagem rápida; o que ele não vê (porta alta) é exatamente onde mora o serviço esquecido |
| `--top-ports` | As N portas mais comuns segundo a base do Nmap | `nmap --top-ports 1000 192.168.56.10` | O padrão sem `-p` já é top 1000: saber disso evita achar que "varri tudo" |
| `-r` | Portas em ordem sequencial (padrão é aleatória) | `nmap -r -p 1-1024 192.168.56.10` | Sequencial é ainda mais fácil de detectar; aleatório não esconde, só embaralha |
| `--port-ratio` | Portas com frequência acima de um limiar (0 a 1) | `nmap --port-ratio 0.1 192.168.56.10` | Jeito fino de equilibrar cobertura × tempo em auditoria repetida |
| `nmap -sO` | Protocolos IP (ICMP=1, TCP=6, UDP=17, GRE=47...), não portas | `sudo nmap -sO 192.168.56.10` | Protocolo exótico aberto (GRE, IPIP) em host comum merece pergunta; firewall deve dropar o que não usa |

## 3. Versão de serviço e sistema operacional — o banner conta a história (10)

Porta aberta diz "tem algo"; versão diz "é isso, nessa versão, com essas CVEs conhecidas". É aqui que auditoria vira gestão de vulnerabilidade — e onde o serviço velho esquecido aparece.

| Comando | O que faz | Exemplo seguro | Olhar blue |
|---|---|---|---|
| `nmap -sV` | Probe de serviço: conversa com a porta e identifica programa e versão | `nmap -sV 192.168.56.10` | Banner com versão exata entrega o caminho do exploit; serviço atualizado e banner enxuto reduzem o prêmio |
| `--version-intensity` | Agressividade das probes, 0 (só as prováveis) a 9 (todas) | `nmap -sV --version-intensity 5 192.168.56.10` | Intensidade alta manda probe estranha pra serviço frágil: em produção sua, suba devagar |
| `--version-light` / `--version-all` | Atalhos pra intensidade 2 e 9 | `nmap -sV --version-light 192.168.56.10` | Light pra rotina semanal; all só quando o serviço não se identifica e o alvo é seu |
| `nmap -O` | Fingerprint de SO pela pilha TCP/IP (precisa de porta aberta e fechada) | `sudo nmap -O 192.168.56.10` | SO velho identificado de fora é convite; não há como "esconder" a pilha, a defesa é patch e firewall |
| `--osscan-limit` | Só tenta SO em host com porta aberta+fechada (economiza tempo) | `sudo nmap -O --osscan-limit 192.168.56.0/24` | Em faixa grande, evita martelar host que não vai responder direito |
| `--osscan-guess` | Mostra palpite de SO mesmo com confiança baixa | `sudo nmap -O --osscan-guess 192.168.56.10` | Palpite não é fato: relatório honesto marca confiança, igual a qualquer ferramenta desta seção |
| `nmap -A` | Agressivo: `-O` + `-sV` + `-sC` + traceroute de uma vez | `sudo nmap -A 192.168.56.10` | O canivete do lab; barulhento demais pra rotina — saiba o que cada letra faz antes de usar a soma |
| `--traceroute` | Caminho até o alvo, salto a salto | `sudo nmap --traceroute 192.168.56.10` | Salto inesperado conta onde o tráfego passa; na sua rede, confirma se o roteamento é o que você desenhou |
| `--reason` | Por que o Nmap concluiu cada estado (SYN/ACK, RST, timeout...) | `nmap --reason 192.168.56.10` | A diferença entre "filtrada" e "filtrada porque ICMP proibido" muda a defesa; leia o motivo |
| `--open` | Mostra só portas abertas (e hosts com alguma) | `nmap --open -sV 192.168.56.0/24` | Relatório limpo pra comparar semana a semana; o resto continua no arquivo de saída completo |

## 4. Scripts NSE — enumeração com foco defensivo (16)

NSE é onde o Nmap vira plataforma: centenas de scripts Lua por categoria. As categorias importam mais que os scripts — `safe` e `discovery` são auditoria, `vuln` pode ser intrusivo, `brute`/`dos`/`exploit`/`intrusive` são só lab, nunca rede que importa sem autorização e janela combinadas.

| Comando | O que faz | Exemplo seguro | Olhar blue |
|---|---|---|---|
| `nmap -sC` | Scripts da categoria default: o conjunto "seguro e útil" do projeto | `nmap -sC -sV 192.168.56.10` | Default não é invisível: http-title, ssl-cert e cia. deixam rastro em log de aplicação |
| `--script safe` | Só scripts que não derrubam nem alteram o alvo | `nmap --script safe 192.168.56.10` | A categoria pra auditoria em rede sua em horário normal |
| `--script discovery` | Enumera serviço, usuário, compartilhamento, versão | `nmap --script discovery 192.168.56.10` | O que discovery acha de graça é o que o atacante acha de graça: feche ou autentique |
| `--script vuln` | Testa vulnerabilidade conhecida (pode ser intrusivo, leia antes) | `nmap --script vuln 192.168.56.10` | No lab, ótimo; em produção, script de vuln já derrubou serviço frágil — janela e backup primeiro |
| `--script auth` | Checa autenticação: conta padrão, acesso anônimo, bypass conhecido | `nmap --script auth 192.168.56.10` | FTP anônimo e SMB guest achados aqui são correção de cinco minutos que evita incidente |
| `--script brute` | Força bruta de credencial por protocolo — **só lab** | `nmap --script brute 192.168.56.10` | O rastro é enxurrada de login falho: é exatamente o que fail2ban e alerta de auth.log devem pegar (ver [`defesa-blue-team.md`](defesa-blue-team.md)) |
| `--script-help` | Documentação do script antes de rodar | `nmap --script-help ssl-cert` | Ler a ajuda antes é a defesa contra si mesmo: argumento, categoria e risco estão lá |
| `--script-args` | Passa argumento pro script (usuário, arquivo, limiar) | `nmap --script http-title --script-args http.useragent="lab" 192.168.56.10` | User-agent customizado no log web denuncia a ferramenta; no seu lab, vira assinatura pra treinar detecção |
| `--script-updatedb` | Reconstrói o índice de scripts após instalar um novo | `sudo nmap --script-updatedb` | Script de terceiro é código rodando com seu privilégio: origem conferida ou não instala |
| `--script banner` | Lê o banner cru do serviço | `nmap --script banner -p 22,21 192.168.56.10` | Banner verboso (versão, distro, hostname) é informação grátis; enxugue onde der |
| `--script http-title` | Título da página em cada porta web | `nmap --script http-title -p 80,443,8080 192.168.56.0/24` | Painel admin esquecido se anuncia pelo título; inventário web da própria rede começa aqui |
| `--script http-headers` | Cabeçalhos HTTP: servidor, tecnologia, header de segurança presente ou não | `nmap --script http-headers -p 80,443 192.168.56.10` | Falta de HSTS/X-Frame-Options achada aqui é o mesmo achado que scanner web cobraria |
| `--script ssl-cert` | Certificado TLS: validade, emissor, nomes, algoritmo | `nmap --script ssl-cert -p 443 192.168.56.10` | Certificado vencido ou autoassinado em serviço interno é achado real e comum; agenda de renovação resolve |
| `--script smb-os-discovery` / `smb-protocols` | SO e dialetos SMB do host Windows/Samba | `nmap --script smb-protocols -p 445 192.168.56.10` | SMBv1 ligado em 2026 é bandeira vermelha (foi o vetor do WannaCry); desliga e confirma com este script |
| `--script ssh-hostkey` | Chave pública do SSH e fingerprint | `nmap --script ssh-hostkey -p 22 192.168.56.10` | Fingerprint que muda sem você trocar a chave = host trocado ou interceptação; guarde o esperado |
| `--script ftp-anon` | Testa login anônimo em FTP | `nmap --script ftp-anon -p 21 192.168.56.10` | FTP anônimo com escrita é depósito de arquivo alheio; se não precisa, desliga o serviço inteiro |

## 5. Timing e desempenho — rápido sem mentir no resultado (12)

Varredura rápida demais perde porta e inventa "filtrada". Os templates `-T` são o atalho; as flags finas são o controle. Em auditoria da própria rede, o limite raramente é velocidade: é não derrubar o serviço frágil nem gerar ruído que esconde o sinal.

| Comando | O que faz | Exemplo seguro | Olhar blue |
|---|---|---|---|
| `-T0` a `-T5` | Templates: paranoid, sneaky, polite, normal (padrão), aggressive, insane | `nmap -T4 192.168.56.10` | T0/T1 existem pra fugir de IDS por lentidão — o blue que só alerta por volume não vê; detecção boa olha padrão, não só taxa |
| `--min-rate` | Mínimo de pacotes por segundo, custe o que custar | `sudo nmap -p- --min-rate 1000 192.168.56.10` | Rápido e ruidoso; taxa forçada em rede congestionada gera falso "filtrada" — confira achado estranho devagar |
| `--max-rate` | Teto de pacotes por segundo: educado com rede e serviço frágil | `nmap --max-rate 100 -sV 192.168.56.0/24` | O modo de auditar produção sua sem virar o incidente da semana |
| `--min-parallelism` / `--max-parallelism` | Sondas simultâneas mínimas/máximas | `nmap --max-parallelism 50 192.168.56.0/24` | Paralelismo alto satura tabela de conexão de roteador doméstico e derruba a casa inteira |
| `--host-timeout` | Desiste de host que passar do tempo dado | `nmap --host-timeout 5m 192.168.56.0/24` | Host que nunca termina a varredura costuma ser firewall dropando tudo — isso também é informação |
| `--scan-delay` | Espera entre sondas pro mesmo host | `nmap --scan-delay 1s 192.168.56.10` | Delay é a evasão mais velha; log com correlação longa enxerga mesmo assim |
| `--max-retries` | Quantas vezes repete sonda sem resposta | `nmap --max-retries 2 192.168.56.10` | Retry demais em porta filtrada é o que faz UDP demorar uma eternidade |
| `--min-rtt-timeout` / `--max-rtt-timeout` / `--initial-rtt-timeout` | Janela de espera por resposta, ajustada pela latência medida | `nmap --max-rtt-timeout 2s 192.168.56.10` | Timeout curto demais em rede lenta vira porta "filtrada" falsa; meça a latência antes de culpar o firewall |
| `-v` | Verboso: mostra progresso e achado conforme aparece | `nmap -v -sV 192.168.56.10` | Em varredura longa, ver o parcial evita matar o processo achando que travou |
| `-vv` / `--packet-trace` | Muito verboso / mostra cada pacote enviado e recebido | `nmap --packet-trace -p 22 192.168.56.10` | A aula de TCP/IP embutida: SYN, SYN/ACK, RST na tela, sem Wireshark |
| `--stats-every` | Imprime estatísticas periódicas (ETA, taxa) | `nmap --stats-every 30s -p- 192.168.56.10` | Saber o ETA muda a decisão de esperar × abortar; apertar qualquer tecla também mostra status |
| `--resume` | Retoma varredura interrompida a partir do arquivo de saída | `nmap --resume ~/lab/scan.nmap` | Auditoria grande interrompida não recomeça do zero — nem martela a rede de novo à toa |

## 6. Evasão — só como conceito defensivo: o que o blue enxerga (10)

Esta categoria não é receita pra usar contra ninguém: é o catálogo do que um atacante tentaria pra passar pelo seu firewall/IDS, pra você reconhecer na captura e fechar a porta certa. No lab seu, rode pra ver o rastro; fora dele, a regra de ouro vale igual.

| Técnica | O que tenta | Como aparece no seu lab | O que o blue faz |
|---|---|---|---|
| `-f` (fragmentação) | Quebrar o pacote em fragmentos pra IDS simples não remontar | `sudo nmap -f 192.168.56.10` | Firewall/IDS moderno remonta fragmento antes de inspecionar; fragmento minúsculo em captura já é suspeito por si |
| `--mtu` | Fragmento em tamanho customizado (múltiplo de 8) | `sudo nmap --mtu 24 192.168.56.10` | Mesmo remédio: normalização de tráfego na borda, drop de fragmento anômalo |
| `-D` (decoys) | Misturar IPs falsos com o real pra esconder a origem | `sudo nmap -D 192.168.56.50,ME 192.168.56.10` | Decoy não completa handshake nem recebe resposta útil: quem conversa de verdade com o serviço é o IP real |
| `-S` (spoof de origem) | Forjar IP de origem (só funciona de verdade com idle scan ou rede sem filtro de saída) | conceito; no lab, com rota de volta controlada | BCP38/egress filtering no provedor e na sua borda: pacote saindo com IP que não é seu é drop |
| `-g` / `--source-port` | Sair de porta "confiável" (53, 80) pra regra mal escrita deixar passar | `sudo nmap -g 53 192.168.56.10` | Firewall que confia em porta de origem está errado; regra é por destino/serviço e estado, não por origem simpática |
| `--data-length` | Encher o pacote com bytes aleatórios pra mudar a assinatura | `sudo nmap --data-length 200 192.168.56.10` | IDS por comportamento (taxa, padrão de flags) ignora o enchimento; assinatura só por tamanho é frágil |
| `--randomize-hosts` | Embaralhar a ordem dos alvos | `nmap --randomize-hosts -sn 192.168.56.0/24` | Ordem aleatória não apaga o padrão: correlação por janela longa junta os pontos |
| `--badsum` | Checksum errado: host descarta, alguns IDS/firewalls respondem mesmo assim | `sudo nmap --badsum 192.168.56.10` | Resposta a pacote com checksum inválido denuncia equipamento que não valida — achado de auditoria do próprio firewall |
| `--proxies` | Passar por proxy SOCKS4 (só scan connect) | `nmap -sT --proxies socks4://127.0.0.1:9050 192.168.56.10` | Proxy muda o IP visto, não o padrão; e scan via Tor é lento e incompleto — defesa é a mesma: serviço fechado não responde pra ninguém |
| `--ttl` | TTL customizado pra sondar onde o pacote morre / confundir fingerprint | `sudo nmap --ttl 64 192.168.56.10` | TTL inconsistente com a distância aparente é pista forense clássica em captura |

## 7. Saída e relatório — scan que não vira arquivo não vira auditoria (12)

Resultado na tela some; resultado em arquivo comparável vira histórico. O formato XML (`-oX`) é o que o `ndiff` e qualquer script seu consomem — guarde sempre ele, mesmo que leia o normal.

| Comando | O que faz | Exemplo seguro | Olhar blue |
|---|---|---|---|
| `-oN` | Saída normal em arquivo, igual à tela | `nmap -sV -oN ~/lab/scan.txt 192.168.56.10` | Relatório com IP, porta e versão da sua rede é documento sensível: guarde como inventário, não espalhe |
| `-oX` | XML estruturado, o formato de máquina | `nmap -sV -oX ~/lab/scan.xml 192.168.56.10` | É o que alimenta ndiff, planilha e alerta; sem ele, comparar semana a semana é olho humano |
| `-oG` | Grepable: uma linha por host, feita pra `grep`/`awk` | `nmap -oG ~/lab/scan.grep 192.168.56.0/24` | `grep "Ports:"` e o inventário vira lista em segundos — script de auditoria nasce aqui |
| `-oA` | Todos os formatos de uma vez (normal, XML, grepable) | `nmap -sV -oA ~/lab/scan-2026-12-31 192.168.56.0/24` | O padrão da rotina: um comando, três leituras, zero retrabalho |
| `ndiff` | Compara dois XML e mostra só o que mudou | `ndiff ~/lab/antes.xml ~/lab/depois.xml` | A ferramenta central da categoria 8: host novo, porta nova, versão trocada — o diff é o alerta |
| `--append-output` | Acrescenta ao arquivo em vez de sobrescrever | `nmap -oN ~/lab/historico.txt --append-output 192.168.56.10` | Histórico num arquivo só facilita, mas sem data no nome vira bagunça; prefira arquivo por data |
| `grep open` na saída | Filtra só linha de porta aberta do relatório | `grep -E "^[0-9]+/tcp +open" ~/lab/scan.txt` | A lista curta que você realmente lê; o arquivo completo fica pra quando precisar do detalhe |
| `-oX` + `xsltproc` | Transforma XML em HTML legível pra compartilhar | `xsltproc ~/lab/scan.xml -o ~/lab/scan.html` | HTML bonito de inventário interno continua sendo inventário interno: compartilhe com quem precisa, não em grupo aberto |
| `--stylesheet` | Folha XSL customizada embutida no XML | `nmap -oX ~/lab/scan.xml --stylesheet nmap.xsl 192.168.56.10` | Abrir XML no navegador e ler formatado ajuda quem recebe o relatório sem conhecer Nmap |
| `--iflist` | Lista interfaces e rotas que o Nmap enxerga | `nmap --iflist` | Antes de culpar o alvo, confira se você está saindo pela interface certa (VPN ligada muda tudo) |
| `-d` | Debug: o que o Nmap está decidindo por dentro | `nmap -d -p 22 192.168.56.10` | Resultado estranho se explica aqui: timing, retry, motivo de cada estado |
| `nmap --version` / `-h` | Versão instalada e ajuda resumida | `nmap --version` | Nmap velho tem probe velha e script velho; versão no relatório torna o resultado reproduzível |

## 8. Rotina de auditoria da própria rede — o que mudou desde a semana passada (8)

É aqui que a referência vira hábito. A pergunta que importa não é "quais portas estão abertas?" — é **"o que mudou?"**. Porta nova sem dono é o achado; o resto é inventário.

| Passo | O que faz | Exemplo seguro | Olhar blue |
|---|---|---|---|
| 1. Baseline de hosts | Fotografa quem existe na rede hoje | `nmap -sn -oA ~/lab/hosts-$(date +%F) 192.168.56.0/24` | Host que aparece depois e ninguém reconhece: câmera, IoT, vizinho no Wi-Fi ou pior |
| 2. Baseline de serviços | Fotografa porta + versão de cada host | `sudo nmap -sS -sV --top-ports 1000 -oA ~/lab/servicos-$(date +%F) 192.168.56.0/24` | A foto de referência; sem baseline, todo scan é o primeiro e nada é "novo" |
| 3. Agendar a repetição | Mesma varredura, mesmo escopo, toda semana (cron/systemd timer na sua máquina) | timer semanal rodando o passo 2 com `--max-rate` educado | Auditoria que depende de lembrar não acontece; agendada, vira série histórica |
| 4. Diff contra a semana anterior | Só o que mudou, em destaque | `ndiff ~/lab/servicos-2026-12-24.xml ~/lab/servicos-2026-12-31.xml` | Saída vazia = semana tranquila; qualquer linha = item pra explicar |
| 5. Explicar cada mudança | Porta nova tem dono? Versão trocou por update ou por troca de serviço? | cruzar com `ss -tulnp` no host e com o que você instalou | Mudança sem explicação é o incidente em estágio inicial; com explicação, é inventário atualizado |
| 6. Fechar o que não tem dono | Serviço sem dono desliga ou ganha firewall; depois re-varre pra confirmar | `sudo nmap -sV -p <porta> 192.168.56.10` após fechar | Fechar sem confirmar é esperança; o re-scan é a prova que entra no relatório |
| 7. Olhar de fora pra dentro | Da rede de convidado/VPN, o que da sua rede aparece? | `nmap -Pn --top-ports 100 192.168.56.10` a partir do segmento vizinho seu | Segmentação que não foi testada é desenho, não defesa; IoT não precisa enxergar seu PC |
| 8. Registrar e arquivar | Data, escopo, comando, diff e decisão numa nota curta | nota no formato ataque/rastro/defesa da seção | Em seis meses, esse arquivo responde "quando essa porta abriu?" — pergunta que sem registro ninguém responde |

---

## Fechando o ciclo

- **Com [`pentest-ferramentas.md`](pentest-ferramentas.md):** lá o Nmap é uma ferramenta entre muitas, na fase de scan; aqui ele é o assunto inteiro. Ordem natural: esta página pra dominar o mapa, a outra pra saber o que fazer com o que o mapa mostra.
- **Com [`comandos-essenciais-lab.md`](comandos-essenciais-lab.md):** os 100 comandos dão o reflexo de terminal (`ss`, `ip neigh`, `tcpdump`, log); o Nmap usa esse reflexo pra enxergar a rede inteira. `ss -tulnp` no host e `nmap -sV` de fora contam a mesma história de dois lados — quando divergem, tem firewall ou serviço escondido no meio.
- **Com [`defesa-blue-team.md`](defesa-blue-team.md):** cada categoria acima nomeia o rastro; lá estão as ferramentas que leem esse rastro em escala (Suricata, Zeek, Wazuh, Sigma). Treino completo: varre o lab, acha a própria varredura no IDS, escreve a regra que a detecta.
- **Com [`verificar-proprio-android.md`](verificar-proprio-android.md):** o `-sn` da categoria 1 e a busca por 5555/ADB de lá são a mesma rotina de inventário aplicada a um suspeito específico.
- **Com o Instech:** cada linha vira complete o comando ou flashcard — frente "quero só os hosts vivos da minha faixa, sem porta", verso `nmap -sn`. Uma categoria por vez, repetição espaçada no feed, prova de verdade no lab, e a regra de avanço: explica sem abrir a página, aí passa.

Fontes: documentação oficial do Nmap (nmap.org — man page, guia de referência e catálogo de scripts NSE), `nmap --script-help` local pra cada script citado e o carrossel do sidneyrodrigobr (2026-12-31) como inspiração de formato, sem copiar a lista dele. Flag e script mudam entre versões: confira no `--help` da sua instalação antes de usar em trabalho autorizado.
