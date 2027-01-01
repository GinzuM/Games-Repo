# Trilha de cibersegurança do Ginzu — 7 passos, sem recomeçar do zero

Trilha montada em 2027-01-01 a pedido dele, a partir do carrossel da semicolon.security ("Cybersecurity Engineer 2027" em 7 passos), adaptada à realidade: **ele já trabalha com TI, focado em SI, quer red e blue team** — então não é trilha de iniciante absoluto, é ordem de aprofundamento. Sem promessa de vaga, sem "90 dias e você vira hacker": ritmo de quem trabalha, um passo por vez, e só avança quando explica sem abrir a página (regra da casa, de [`../seguranca/repos-de-estudo-do-post.md`](../seguranca/repos-de-estudo-do-post.md)).

Onde ele já está: redes e TI no dia a dia, Games-Repo com [100 comandos](../seguranca/comandos-essenciais-lab.md) e [referência de Nmap](../seguranca/nmap-referencia.md) documentados, [sites de estudo](sites-de-estudo.md) mapeados com finalidade de cada um. Os passos 1–3 são consolidação com prática, não aula do zero.

Vídeos dos criadores citados no post (Paolo Reyes, NetworkChuck, Programming with Mosh, John Hammond, The Cyber Mentors, Tech With Lucy, freeCodeCamp, With Sandra, Joshua Clarke) estão no fim de cada passo, título e canal conferidos em 2027-01-01; onde o vídeo exato do post não foi identificável, o equivalente está marcado.

Regra de ouro em todos os passos: **só rede, máquina e conta próprias ou laboratório autorizado**. Ferramenta ofensiva aqui é pra entender o ataque e fechar a porta — o olhar é red pra blue.

## Passo 1 — Redes ([Wireshark](https://www.wireshark.org/), [Nmap](https://nmap.org/), Cisco)

- **Objetivo:** enxergar a própria rede como ela é: quem fala com quem, em que porta, com que protocolo — e reconhecer o que não devia estar ali.
- **Estudar:** TCP/IP e modelo OSI na prática, DNS, DHCP, HTTP/HTTPS, subnetting sem sofrimento, captura e filtro no Wireshark.
- **Recurso grátis:** [Cisco Introdução à Cibersegurança](https://www.netacad.com/courses/introduction-to-cybersecurity) (6h, badge Credly, vitória rápida — detalhe em [`cursos-gratuitos-do-post.md`](cursos-gratuitos-do-post.md)) e NetAcad redes (detalhe em [`redes-e-ti.md`](redes-e-ti.md)).
- **Laboratório:** [referência de Nmap](../seguranca/nmap-referencia.md) — rotina de auditoria da própria rede com `ndiff` pra ver o que mudou; captura do próprio tráfego no Wireshark.
- **Projeto de portfólio:** mapa documentado da rede de casa (hosts, serviços, o que foi fechado e por quê), sem expor dado sensível no repo público.
- **Avança quando:** explica um handshake TCP e um `nmap -sV` lendo a saída sem consultar, e sabe dizer que log a varredura deixa do outro lado.
- **Vídeo:** [give me 22 minutes, you'll never struggle with networking again — Paolo Reyes (~22 min)](https://www.youtube.com/watch?v=ejzVUectnc4) e [Nmap Tutorial to find Network Vulnerabilities — NetworkChuck (~14 min)](https://www.youtube.com/watch?v=4t4kBkMsDbQ).

## Passo 2 — Linux ([Kali](https://www.kali.org/), Bash)

- **Objetivo:** terminal como reflexo: navegar, permissão, processo, log e serviço sem copiar do Google.
- **Estudar:** [100 comandos essenciais](../seguranca/comandos-essenciais-lab.md), uma categoria por vez; Bash básico (variável, loop, pipe, redirecionamento).
- **Recurso grátis:** [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) (wargame por SSH, tudo grátis) e LFS101 da Linux Foundation (detalhe em [`sites-de-estudo.md`](sites-de-estudo.md)).
- **Laboratório:** [SadServers](https://sadservers.com/) — servidor quebrado pra diagnosticar com relógio e teste automático; primeiro "Saint John", 10 min, sem cadastro (detalhe em [`../seguranca/labs-e-treino.md`](../seguranca/labs-e-treino.md)). Kali entra como caixa de ferramentas em VM, não como sistema do dia a dia.
- **Projeto de portfólio:** script Bash de backup/log da própria máquina, versionado no [GitHub](https://github.com/).
- **Avança quando:** resolve um SadServer fácil sem abrir a referência e explica permissão `chmod 600` e SUID sem gaguejar.
- **Vídeo:** [Linux for Ethical Hackers (2022 - Full Kali Linux Course) — The Cyber Mentors (~2h)](https://www.youtube.com/watch?v=U1w4T03B30I).

## Passo 3 — Código (Python, Git, GitHub)

- **Objetivo:** automatizar o repetitivo e ler código alheio sem medo; Git como hábito, não como evento.
- **Estudar:** Python do zero até função, arquivo e requisição HTTP; Git (commit, branch, merge) e GitHub (repo, README, issue).
- **Recurso grátis:** [Python EV.G/ENAP](https://www.escolavirtual.gov.br/) 20h com certificado — só inscrever quando for fazer, prazo curto após inscrição (detalhe em [`cursos-gratuitos-do-post.md`](cursos-gratuitos-do-post.md)).
- **Laboratório:** [Exercism](https://exercism.org/)/[Codewars](https://www.codewars.com/) em dose diária curta; reescrever um comando do passo 2 em Python.
- **Projeto de portfólio:** port scanner simples em Python contra a própria rede (o projeto do passo 7 começa aqui), com README explicando o olhar blue: que rastro ele deixa.
- **Avança quando:** escreve script que lê arquivo, chama API e trata erro sem copiar tutorial inteiro.
- **Vídeo:** [Python Full Course for Beginners — Programming with Mosh (~6h, em pedaços)](https://www.youtube.com/watch?v=_uQrJ0TkZlc).

## Passo 4 — Segurança web (Burp, OWASP, ZAP)

- **Objetivo:** entender as falhas que mais aparecem no mundo real e a correção de cada uma, não só o payload.
- **Estudar:** [OWASP Top 10](https://owasp.org/Top10/) como mapa, [Cheat Sheet Series](https://cheatsheetseries.owasp.org/) como defesa enquanto programa, [WSTG](https://owasp.org/www-project-web-security-testing-guide/) como método de teste (detalhe em [`../seguranca/repos-de-estudo-do-post.md`](../seguranca/repos-de-estudo-do-post.md)); [Burp Suite Community](https://portswigger.net/burp/communitydownload) e [OWASP ZAP](https://www.zaproxy.org/) como proxy.
- **Recurso grátis verificado:** [PortSwigger Web Security Academy](https://portswigger.net/web-security), teoria + lab por falha, tudo grátis. [Cisco Ethical Hacker](https://www.netacad.com/courses/ethical-hacker) (70h, 34 labs, grátis no Skills for All, badge Credly com 70% no exame; o certificado Cisco em Ethical Hacking é outro produto, com CTF pago no Cisco U — não confundir badge com certificação). Pré-requisito real: base de analista júnior + programação básica, ou seja, depois dos passos 1–3.
- **Laboratório:** [Juice Shop](https://owasp.org/www-project-juice-shop/)/[DVWA](https://github.com/digininja/DVWA)/[WebGoat](https://owasp.org/www-project-webgoat/) local em `127.0.0.1`, uma classe de falha por vez com a Cheat Sheet do lado.
- **Projeto de portfólio:** site pequeno e seguro (o "site seguro" do passo 7): autenticação, sessão, cabeçalho de segurança, e um relatório curto do que foi testado no próprio site.
- **Avança quando:** explica SQLi e XSS com a defesa correspondente sem abrir o [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings).
- **Vídeo (equivalente):** [Finding Web App Vulnerabilities with AI — John Hammond](https://www.youtube.com/watch?v=v-McepNOrTQ) — é Burp AI no Professional pago; pra Community grátis, a espinha continua sendo a PortSwigger Academy.

## Passo 5 — Defesa ([Splunk](https://www.splunk.com/), [Wazuh](https://wazuh.com/), [Snort](https://www.snort.org/))

- **Objetivo:** o outro lado do balcão: log, alerta, triagem e resposta — onde a experiência de TI dele vira vantagem.
- **Estudar:** leitura de log (auth, web, DNS), SIEM e regra de detecção, IDS (Snort/[Suricata](https://suricata.io/)), [MITRE ATT&CK](https://attack.mitre.org/) como vocabulário.
- **Recurso grátis verificado:** [LetsDefend](https://letsdefend.io/), SOC simulado com triagem de alerta — plano Basic grátis com cursos selecionados, 15 alertas de SOC/mês e 1h de lab/mês; VIP US$ 24,99/mês. Atenção: a Hack The Box comprou a LetsDefend em 2025 e o conteúdo está migrando pra HTB (conteúdo novo só lá desde out/2026) — usar o grátis, não assinar plano longo sem conferir a migração. [CyberDefenders](https://cyberdefenders.org/)/[BTLO](https://blueteamlabs.online/) como alternativa blue (detalhe em [`sites-de-estudo.md`](sites-de-estudo.md)).
- **Laboratório:** Wazuh em VM própria coletando log da rede de casa; Snort/Suricata com regra própria disparando no port scanner do passo 3 — fechar o ciclo red → blue.
- **Projeto de portfólio:** sistema de alerta caseiro (o do passo 7): detecção simples + notificação, documentado com falso positivo e ajuste.
- **Avança quando:** tria um alerta do começo ao fim e escreve o relatório sem pular a evidência.
- **Vídeo:** [Setup Your Own FREE SIEM at Home! - Wazuh — Joshua Clarke (~19 min)](https://www.youtube.com/watch?v=bltbJ2TUQWU).

## Passo 6 — Cloud ([AWS](https://aws.amazon.com/), [Azure](https://azure.microsoft.com/), [Docker](https://www.docker.com/))

- **Objetivo:** não ficar cego onde o mundo roda: identidade, rede e container na nuvem, com a mesma cabeça dos passos 1 e 5.
- **Estudar:** Docker primeiro (imagem, container, volume, rede) porque é local e grátis; depois AWS ou Azure — uma só, fundamentos de IAM, VPC/rede virtual, log e custo.
- **Recurso grátis:** tier gratuito das nuvens com alerta de cobrança ligado no dia um (cloud grátis sem alerta vira boleto); [IBM SkillsBuild](https://skillsbuild.org/) Cybersecurity Fundamentals (7,5h, grátis, badge Credly com 80% na avaliação, tem português brasileiro) como papel rápido de fundamento — detalhe do padrão badge × certificado em [`cursos-gratuitos-do-post.md`](cursos-gratuitos-do-post.md).
- **Laboratório:** subir o Juice Shop e o Wazuh em Docker; SadServers trilhas Docker/Kubernetes quando o básico estiver firme.
- **Projeto de portfólio:** home lab documentado (o do passo 7): diagrama, o que roda onde, backup e o que foi endurecido.
- **Avança quando:** sobe, derruba e reconstrói o lab do zero seguindo o próprio README.
- **Vídeo:** [How to ACTUALLY Learn Cloud Security (Complete Beginners Guide) — Tech With Lucy](https://www.youtube.com/watch?v=gblkOr7phK8) e [Learn Docker – Full DevOps Course — freeCodeCamp.org (~7h30, em pedaços)](https://www.youtube.com/watch?v=rjjES5IsPdg); deploy nas três nuvens: [Deploy 12 apps to AWS, Azure, & Google Cloud — freeCodeCamp.org (~2h)](https://www.youtube.com/watch?v=-ANCcFQBk6I).

## Passo 7 — Projetos reais (port scanner, home lab, sistema de alerta, site seguro)

Não é um passo depois dos outros: é o fio que costura a trilha. Cada projeto nasce no seu passo e amadurece aqui:

| Projeto | Nasce no passo | Prova o quê |
|---|---|---|
| Port scanner em Python | 3 | Código + rede + rastro no log |
| Site seguro | 4 | Falha web entendida e corrigida |
| Sistema de alerta | 5 | Detecção, triagem e relatório |
| Home lab | 6 | Infraestrutura documentada e reconstruível |

Portfólio é isso no GitHub com README honesto: o que faz, como rodar no próprio lab, o que aprendeu e o que ainda não sabe.
- **Vídeo:** [Best Beginner Cybersecurity Projects to Add to Your Resume — With Sandra](https://www.youtube.com/watch?v=zc7LTa9q2nI). [Harvard CS50 Introduction to Cybersecurity](https://cs50.harvard.edu/cybersecurity) entra como leitura de fundo em qualquer passo: 5 semanas, grátis, certificado CS50 grátis com 70% em cada problema e no projeto final (o verificado do edX é pago e opcional) — bom nome, conteúdo introdutório pra quem já é de TI, vale pelo projeto final e pelo papel, não como espinha da trilha.

## Ritmo realista

- **Semana típica de quem trabalha:** 3 sessões de 45–60 min + 1 laboratório no fim de semana. Dose diária curta de flashcard/comando no Instech conta como manutenção, não como avanço.
- **Ordem de papel grátis, sem empilhar:** Cisco Intro (6h) → IBM Fundamentals (7,5h) → Python EV.G (20h) → CS50 Cybersecurity quando sobrar fôlego → Cisco Ethical Hacker (70h) só depois dos passos 1–3. Badge não é certificação, e nenhum deles substitui laboratório.
- **Um passo por vez.** Se um passo travar por semanas, o problema é o tamanho do pedaço, não ele: quebrar em categoria, lab ou projeto menor e seguir.
