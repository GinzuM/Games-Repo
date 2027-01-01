# Mapa das 61 ferramentas — por categoria, sem colecionar ferramenta

Montado em 2027-01-01 a partir do carrossel do sidneyrodrigobr que o Ginzu mandou (61 ferramentas em 8 categorias). **Honestidade de origem:** os slides não deram a lista completa uma a uma, então este mapa não finge que deu. São **30 ferramentas citadas no post** (marcadas com ●) e **31 complementos da casa** (○), escolhidos porque já estavam no repertório ou porque fecham a categoria — total 61, nas 8 categorias do post. Quem quiser a lista exata dele, que peça no direct dele; aqui o valor é o mapa de estudo, não a cópia.

Regra de ouro, igual ao resto da seção: **só laboratório próprio ou alvo com autorização escrita.** Ferramenta ofensiva aqui entra pra entender o ataque e fechar a porta (red pra blue, ciclo em [`README.md`](README.md)). E a regra anti-coleção: **uma ferramenta por vez**, ligada ao passo da [trilha de cibersegurança](../estudos/trilha-ciberseguranca.md); só passa pra próxima quando explica sem abrir a página. Instalar 61 ferramentas não é estudar — é encher o Kali.

Coluna **Status**: `já tinha` = já documentada em alguma página do repertório (link na finalidade quando há página própria); `nova` = entra agora neste mapa, com finalidade e link, detalhe aprofundado quando ela virar a ferramenta da vez.

## 1. Redes e descoberta — enxergar a própria rede (trilha passo 1)

| Ferramenta | Finalidade | Grátis × pago | Status |
|---|---|---|---|
| ● [Nmap](https://nmap.org/) | Mapa de hosts, portas e serviços da própria rede; rotina de auditoria com diff | Grátis, open source | já tinha — [`nmap-referencia.md`](nmap-referencia.md) |
| ● [Wireshark](https://www.wireshark.org/) | Captura e leitura de pacote, protocolo a protocolo | Grátis, open source | já tinha — [`pentest-ferramentas.md`](pentest-ferramentas.md), [`wifi-ferramentas-do-post.md`](wifi-ferramentas-do-post.md) |
| ○ [tcpdump / tshark](https://www.tcpdump.org/) | Captura no terminal, sem interface gráfica; tshark é o Wireshark CLI | Grátis, open source | já tinha — [`comandos-essenciais-lab.md`](comandos-essenciais-lab.md) |
| ○ [Fing](https://www.fing.com/) | Inventário de dispositivos da rede de casa pelo celular | Grátis com plano pago | já tinha — [`wifi-ferramentas-do-post.md`](wifi-ferramentas-do-post.md) |
| ○ [Kismet](https://www.kismetwireless.net/) | Descoberta passiva de Wi-Fi, olho/WIDS caseiro | Grátis, open source | já tinha — [`wifi-ferramentas-do-post.md`](wifi-ferramentas-do-post.md) |
| ○ [Zeek](https://zeek.org/) | Gravador da rede: transforma tráfego em log analisável | Grátis, open source | já tinha — [`defesa-blue-team.md`](defesa-blue-team.md) |
| ● [Suricata](https://suricata.io/) | IDS/IPS de assinatura sobre o tráfego | Grátis, open source | já tinha — [`defesa-blue-team.md`](defesa-blue-team.md) |
| ● [Snort](https://www.snort.org/) | IDS/IPS clássico, regra própria disparando no lab | Grátis, open source | já tinha — trilha passo 5, [`defesa-blue-team.md`](defesa-blue-team.md) |

## 2. Web em alvo autorizado — como aplicação quebra e se defende (trilha passo 4)

| Ferramenta | Finalidade | Grátis × pago | Status |
|---|---|---|---|
| ● [Burp Suite Community](https://portswigger.net/burp/communitydownload) | Proxy de interceptação web, o padrão de mercado | Community grátis; Professional pago | já tinha — [`pentest-ferramentas.md`](pentest-ferramentas.md) |
| ● [OWASP ZAP](https://www.zaproxy.org/) | Proxy/scanner web aberto, roda headless e gera relatório | Grátis, open source | já tinha — [`pentest-ferramentas.md`](pentest-ferramentas.md) |
| ● [Nikto](https://github.com/sullo/nikto) | Scanner clássico de servidor web, achado rápido e barulhento | Grátis, open source | já tinha — [`pentest-ferramentas.md`](pentest-ferramentas.md) |
| ● [Nuclei](https://github.com/projectdiscovery/nuclei) | Scanner por template da comunidade, rápido e extensível | Grátis, open source | já tinha — [`pentest-ferramentas.md`](pentest-ferramentas.md) |
| ○ [ffuf](https://github.com/ffuf/ffuf) | Fuzzing web rápido: caminho, parâmetro, vhost | Grátis, open source | já tinha — [`pentest-ferramentas.md`](pentest-ferramentas.md) |
| ○ [Gobuster](https://github.com/OJ/gobuster) | Descoberta de caminho/subdomínio por wordlist | Grátis, open source | já tinha — [`pentest-ferramentas.md`](pentest-ferramentas.md) |
| ○ [sqlmap](https://sqlmap.org/) | Automação de SQL injection — só no app vulnerável do lab | Grátis, open source | já tinha — [`pentest-ferramentas.md`](pentest-ferramentas.md) |
| ○ [WhatWeb](https://github.com/urbanadventurer/WhatWeb) | Fingerprint de tecnologia do site (CMS, framework, servidor) | Grátis, open source | nova |

## 3. Superfície e OSINT defensiva — o que o mundo vê de você (trilha passos 1 e 4)

Só a própria exposição ou alvo autorizado; nada de dossiê de terceiro (LGPD, limite em [`osint-pessoas.md`](osint-pessoas.md) e [`../osint/`](../osint/README.md)).

| Ferramenta | Finalidade | Grátis × pago | Status |
|---|---|---|---|
| ● [Shodan](https://www.shodan.io/) | Buscador de dispositivo exposto na internet; auditar o próprio IP/faixa | Grátis limitado; plano pago | já tinha — [`../osint/ip-e-rede.md`](../osint/ip-e-rede.md) |
| ● [Subfinder](https://github.com/projectdiscovery/subfinder) | Subdomínio por fonte pública, sem tocar no alvo | Grátis, open source | já tinha — [`pentest-ferramentas.md`](pentest-ferramentas.md) |
| ○ [OWASP Amass](https://github.com/owasp-amass/amass) | Mapa de superfície de ataque: subdomínio, ASN, certificado | Grátis, open source | já tinha — [`pentest-ferramentas.md`](pentest-ferramentas.md) |
| ○ [Censys](https://censys.com/) | Inventário de host/certificado exposto, irmão do Shodan | Grátis limitado; plano pago | já tinha — [`../osint/ip-e-rede.md`](../osint/ip-e-rede.md) |
| ○ [crt.sh](https://crt.sh/) | Certificado TLS emitido pra um domínio (Certificate Transparency) | Grátis | já tinha — [`../osint/dominios-e-sites.md`](../osint/dominios-e-sites.md) |
| ○ [urlscan.io](https://urlscan.io/) | Foto e comportamento de uma URL sem abrir no seu navegador | Grátis limitado; plano pago | já tinha — [`../osint/sites-e-ferramentas-online.md`](../osint/sites-e-ferramentas-online.md) |
| ○ [Have I Been Pwned](https://haveibeenpwned.com/) | O próprio e-mail/senha já vazou? | Grátis (consulta) | já tinha — [`osint-pessoas.md`](osint-pessoas.md) |
| ○ [Sherlock / Maigret](https://github.com/sherlock-project/sherlock) | O próprio username existe onde? Auditoria da própria pegada | Grátis, open source | já tinha — [`osint-pessoas.md`](osint-pessoas.md) |

## 4. Vulnerabilidade e inteligência — o que corrigir primeiro (trilha passos 4 e 5)

| Ferramenta | Finalidade | Grátis × pago | Status |
|---|---|---|---|
| ● [Nessus](https://www.tenable.com/products/nessus) | Scanner de vulnerabilidade corporativo, o nome que o mercado pede | Pago; Essentials grátis limitado (uso doméstico, nº de IPs) | nova |
| ○ [Greenbone / OpenVAS](https://www.greenbone.net/) | Scanner de vulnerabilidade aberto, alternativa ao Nessus no lab | Community grátis; appliance pago | nova |
| ● [CVE + NVD](https://nvd.nist.gov/) | O dicionário oficial: cada falha tem número, descrição e CVSS | Grátis | nova (CVE citado solto; página de referência entra agora) |
| ○ [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | Catálogo de falha **já explorada de verdade** — prioridade de patch | Grátis | nova |
| ○ [EPSS](https://www.first.org/epss/) | Probabilidade de uma CVE ser explorada nos próximos 30 dias | Grátis | nova |
| ● [VirusTotal](https://www.virustotal.com/) | Reputação de arquivo/URL/domínio em dezenas de motores | Grátis limitado; plano pago | já tinha — [`../osint/ip-e-rede.md`](../osint/ip-e-rede.md) |
| ○ [AbuseIPDB](https://www.abuseipdb.com/) | Reputação de IP por relato de abuso | Grátis limitado; plano pago | já tinha — [`../osint/ip-e-rede.md`](../osint/ip-e-rede.md) |
| ● [MITRE ATT&CK](https://attack.mitre.org/) | Mapa de tática/técnica do atacante; vocabulário da defesa | Grátis | já tinha — [`defesa-blue-team.md`](defesa-blue-team.md) |

Leitura da categoria: CVSS diz gravidade teórica, KEV diz "já estão usando", EPSS diz probabilidade. Patch por KEV + EPSS primeiro, CVSS depois — é assim que se prioriza sem virar refém de scanner.

## 5. Linux e código — a base que sustenta o resto (trilha passos 2 e 3)

| Ferramenta | Finalidade | Grátis × pago | Status |
|---|---|---|---|
| ● [Kali Linux](https://www.kali.org/) | Caixa de ferramentas em VM, não sistema do dia a dia | Grátis, open source | já tinha — [`pentest-ferramentas.md`](pentest-ferramentas.md) |
| ● [Python](https://www.python.org/) | Automação, script de lab, leitura de log e API | Grátis, open source | já tinha — [`comandos-essenciais-lab.md`](comandos-essenciais-lab.md), trilha passo 3 |
| ● [Git](https://git-scm.com/) | Versionamento de tudo: script, nota, lab reconstruível | Grátis, open source | já tinha — trilha passo 3 |
| ● [Docker](https://www.docker.com/) | Lab descartável e repetível: alvo sobe e derruba em segundos | Grátis (uso pessoal) | já tinha — trilha passo 6, [`labs-e-treino.md`](labs-e-treino.md) |
| ● [CyberChef](https://gchq.github.io/CyberChef/) | Canivete de codificação/hash/parse no navegador, sem subir dado | Grátis, open source | já tinha (citado em OSINT) |
| ○ [Bash](https://www.gnu.org/software/bash/) | Shell como reflexo: pipe, loop, redirecionamento | Grátis, open source | já tinha — [`comandos-essenciais-lab.md`](comandos-essenciais-lab.md) |
| ○ [GitHub](https://github.com/) | Portfólio e leitura de código alheio; onde o estudo vira prova | Grátis com plano pago | já tinha — trilha passo 3 |

## 6. Código e configuração segura — achar a falha antes do deploy (trilha passos 3, 4 e 6)

Categoria que mais conversa com a stack dele (Vercel + Supabase, repo público): segredo commitado e dependência vulnerável são o incidente caseiro mais comum.

| Ferramenta | Finalidade | Grátis × pago | Status |
|---|---|---|---|
| ● [Semgrep](https://semgrep.dev/) | Análise estática (SAST) por regra legível, roda local e no CI | Grátis open source; plataforma paga | nova |
| ● [Trivy](https://trivy.dev/) | Vulnerabilidade em imagem Docker, dependência e IaC num comando | Grátis, open source | nova |
| ● [Snyk](https://snyk.io/) | Dependência e código vulnerável com correção sugerida | Grátis limitado; plano pago | nova |
| ○ [Gitleaks](https://github.com/gitleaks/gitleaks) | Segredo (chave, token) vazado no histórico do Git | Grátis, open source | nova |
| ○ [Dependabot](https://github.com/dependabot) | Alerta e PR automático de dependência vulnerável no GitHub | Grátis em repo público | nova |
| ○ [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) | Dependência conhecida vulnerável (CVE) no projeto | Grátis, open source | nova |
| ○ [Lynis](https://cisofy.com/lynis/) | Auditoria e hardening de Linux: o que endurecer, item a item | Grátis open source; Enterprise pago | nova |

Primeiro uso sugerido, barato e real: Gitleaks + Dependabot nos próprios repos, Trivy na imagem do lab. Semgrep quando houver código próprio pra analisar com calma.

## 7. Forense e Blue Team — ver, triar, responder (trilha passo 5)

| Ferramenta | Finalidade | Grátis × pago | Status |
|---|---|---|---|
| ● [Autopsy](https://www.autopsy.com/) | Forense de disco com interface: arquivo apagado, timeline, artefato | Grátis, open source | nova |
| ● [Volatility](https://volatilityfoundation.org/) | Forense de memória RAM: processo, conexão e injeção no dump | Grátis, open source | nova |
| ● [Wazuh](https://wazuh.com/) | SIEM/XDR aberto, centro do mini-SOC caseiro | Grátis, open source | já tinha — [`defesa-blue-team.md`](defesa-blue-team.md) |
| ● [Splunk](https://www.splunk.com/) | SIEM corporativo que o mercado pede; busca em log em escala | Pago; trial/licença limitada grátis | já tinha — trilha passo 5 |
| ○ [Sigma](https://sigmahq.io/) | Regra de detecção escrita uma vez, convertida pra vários SIEM | Grátis, open source | já tinha — [`defesa-blue-team.md`](defesa-blue-team.md) |
| ○ [YARA](https://virustotal.github.io/yara/) | Padrão em arquivo/memória pra caçar malware conhecido | Grátis, open source | já tinha — [`defesa-blue-team.md`](defesa-blue-team.md) |
| ○ [Velociraptor](https://docs.velociraptor.app/) | Forense e caça nos endpoints, coleta remota programável | Grátis, open source | já tinha — [`defesa-blue-team.md`](defesa-blue-team.md) |
| ○ [TheHive](https://strangebee.com/thehive/) | Gestão de caso de incidente e enriquecimento | Community com limites; pago | já tinha — [`defesa-blue-team.md`](defesa-blue-team.md) |

## 8. Defesa e privacidade — fechar a própria porta (trilha passos 1, 5 e 6)

| Ferramenta | Finalidade | Grátis × pago | Status |
|---|---|---|---|
| ● [pfSense](https://www.pfsense.org/) | Firewall/roteador aberto pra borda da rede de casa/lab | Community grátis; Plus pago/suporte | nova |
| ● [ClamAV](https://www.clamav.net/) | Antivírus aberto pra servidor Linux e varredura de arquivo | Grátis, open source | já tinha (citado) |
| ● [Bitwarden](https://bitwarden.com/) | Gerenciador de senha: senha única por conta, cofre sincronizado | Grátis generoso; Premium barato | nova |
| ● [OpenVPN](https://openvpn.net/) | VPN clássica, acesso remoto seguro ao lab/casa | Community grátis; Access Server pago | nova |
| ○ [WireGuard](https://www.wireguard.com/) | VPN moderna, enxuta e rápida; hoje a escolha padrão | Grátis, open source | nova |
| ○ [fail2ban](https://github.com/fail2ban/fail2ban) | Bane IP que erra login demais; defesa barata de SSH/web | Grátis, open source | já tinha — [`defesa-blue-team.md`](defesa-blue-team.md) |
| ○ [Pi-hole](https://pi-hole.net/) | DNS que bloqueia rastreador/anúncio pra rede inteira | Grátis, open source | nova |

## Ordem de estudo — uma por vez, colada na trilha

Não é fila de 61: é a próxima ferramenta de cada passo, quando o passo chegar. O resto espera sem culpa.

1. **Passo 1 (redes):** Nmap (rotina semanal) → Wireshark/tcpdump → Fing na rede de casa. Depois, Suricata ou Snort como olho — um só.
2. **Passo 2 (Linux):** Bash + 100 comandos → Kali em VM → Lynis na própria máquina → fail2ban no serviço exposto do lab.
3. **Passo 3 (código):** Python + Git/GitHub → Gitleaks e Dependabot nos próprios repos → CyberChef quando aparecer dado codificado.
4. **Passo 4 (web):** Burp Community ou ZAP (um primeiro, o outro depois) → Nikto/Nuclei/ffuf no alvo do lab → WhatWeb/Subfinder/Amass na própria superfície.
5. **Passo 5 (defesa):** Wazuh no mini-SOC → Sigma/YARA como regra → KEV/EPSS/NVD pra priorizar patch → Splunk só leitura de mercado, sem assinar. Autopsy/Volatility quando forense virar o tema, com imagem de treino.
6. **Passo 6 (cloud/container):** Docker → Trivy na imagem → Semgrep no código próprio → Snyk só se o grátis dos outros não bastar.
7. **Sempre, fora de passo:** Bitwarden com senha única e MFA nas contas que importam; WireGuard (ou OpenVPN) pra acessar o lab de fora; pfSense/Pi-hole quando a rede de casa virar projeto. Nessus/Greenbone: Greenbone no lab primeiro, Nessus Essentials só pra conhecer a cara da ferramenta corporativa.

Critério de avanço igual ao resto da casa: explica o que a ferramenta faz, que rastro deixa e que defesa responde — sem abrir esta página.
