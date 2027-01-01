# Labs e treino — praticar red + blue sem arrumar problema

Onde treinar ataque e defesa **legalmente**: app vulnerável de propósito na sua máquina, plataforma feita pra isso e VM de lab isolada. Pra quem é de TI/SI e quer os dois lados: atacar o próprio lab e, na mesma sessão, ver o log/alerta que aquilo gera (purple team).

> ⚠️ **Regra de ouro: só lab próprio ou autorização explícita, por escrito, do dono do sistema.** Técnica aprendida aqui em sistema de terceiro sem permissão é crime no Brasil (Lei 12.737/2012) e demissão em qualquer lugar. App vulnerável **nunca** vai pra internet nem pra rede da empresa/casa sem isolamento: prenda em `127.0.0.1`, use rede host-only/interna, desligue quando terminar. Se a porta aparece como `0.0.0.0` no `docker ps`, qualquer um na sua rede alcança o alvo — corrija antes de brincar.

Verificado em 2026-12-27 (Hacker101 e pwn.college conferidos em 2026-12-29; SadServers conferido na fonte oficial em 2027-01-01): repositórios oficiais no GitHub (existência, atividade, licença, instalação) e páginas das plataformas quanto ao que é grátis. Plano gratuito muda sem aviso; confira na plataforma antes de contar com um limite.

## Apps vulneráveis pra subir local (Docker)

### DVWA — o clássico, por nível de dificuldade

[github.com/digininja/DVWA](https://github.com/digininja/DVWA) — ativo, **GPL-3.0**. PHP + MariaDB, cada falha (SQLi, XSS, upload, command injection…) em nível *low/medium/high/impossible*: você explora no low e lê o código pra entender a defesa no impossible. É a melhor aula de “ataque × correção” lado a lado.

```bash
git clone https://github.com/digininja/DVWA.git
cd DVWA
docker compose up -d        # compose do projeto já prende em 127.0.0.1:4280
# http://127.0.0.1:4280  — login padrão admin / password; depois Setup → Create / Reset Database
docker compose down         # terminou? derruba
```

### OWASP Juice Shop — loja moderna, desafio com placar

[github.com/juice-shop/juice-shop](https://github.com/juice-shop/juice-shop) — ativo, **MIT**. Node/Angular, OWASP Top 10 e muito além, com *score board* escondido (achar ele já é o primeiro desafio) e dica progressiva.

```bash
docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop
# http://127.0.0.1:3000
```

### OWASP WebGoat — lição guiada, explica antes de pedir o ataque

[github.com/WebGoat/WebGoat](https://github.com/WebGoat/WebGoat) — ativo, **GPL-2.0-or-later**. Java, lições por categoria com explicação, exercício e o companheiro WebWolf (servidor do “atacante” pras lições que precisam). Sem login padrão: você registra seu usuário local.

```bash
docker run -it -p 127.0.0.1:8080:8080 -p 127.0.0.1:9090:9090 webgoat/webgoat
# http://127.0.0.1:8080/WebGoat   (WebWolf em http://127.0.0.1:9090/WebWolf)
```

**Qual primeiro?** WebGoat pra entender guiado → DVWA pra ver a mesma falha com/sem defesa → Juice Shop pra caçar sem roteiro. Os três são grátis e rodam local; o custo é só sua máquina.

## VMs vulneráveis — rede inteira pra atacar (isolada!)

### Metasploitable (Rapid7)

- **Metasploitable 2:** VM Linux pronta pra baixar (SourceForge oficial do projeto), login `msfadmin/msfadmin`, cheia de serviço velho e vulnerável. Velha de propósito: ótima pra primeiro scan/exploit com Metasploit, ruim como retrato de sistema moderno.
- **Metasploitable 3:** [github.com/rapid7/metasploitable3](https://github.com/rapid7/metasploitable3) — ativo, licença **BSD-style**; constrói com **Vagrant** (Ubuntu 14.04 e/ou Windows Server 2008 R2), login `vagrant/vagrant`.

```bash
mkdir metasploitable3-workspace && cd metasploitable3-workspace
curl -O https://raw.githubusercontent.com/rapid7/metasploitable3/master/Vagrantfile
vagrant up ub1404        # só a Linux; win2k8 pra Windows
```

Rede **host-only ou interna**, nunca bridged: máquina feita pra ser invadida, se enxerga sua rede, vira porta de entrada nela.

### VulnHub — catálogo de VM boot2root

[vulnhub.com](https://www.vulnhub.com/) — **tudo grátis pra baixar**: centenas de VMs (Kioptrix, Mr-Robot, DC…) pra importar no VirtualBox/VMware e pegar root/flag offline, no seu ritmo. Ressalva honesta: o catálogo praticamente não recebe máquina nova desde ~2022; vale como arquivo de treino, não como novidade. Baixe só do site oficial, confira o hash publicado e rode isolado igual ao Metasploitable.

## Plataformas online — o que é grátis em cada uma

| Plataforma | Grátis (verificação 2026-12-27) | Pago compra o quê | Melhor pra |
|---|---|---|---|
| **TryHackMe** [tryhackme.com](https://tryhackme.com/) | Centenas de salas grátis, trilhas iniciais (Pre Security etc.), AttackBox no navegador com limite diário (~1 h) | Salas/trilhas premium, AttackBox sem limite | Começo guiado, red e blue (tem trilha SOC/defesa) |
| **Hack The Box** [hackthebox.com](https://www.hackthebox.com/) | Tier grátis com máquinas ativas rotativas + desafios, Starting Point, Academy Tier 0 (módulos fundamentais) | Máquinas aposentadas/write-up, mais Academy, Pwnbox | Passo seguinte: máquina realista, menos mão dada |
| **PortSwigger Web Security Academy** [portswigger.net/web-security](https://portswigger.net/web-security) | **Tudo grátis**: teoria + laboratório por falha web (SQLi, XSS, SSRF, access control…) | Nada na Academy (Burp Pro é outro produto) | Web a fundo, do básico ao avançado — provavelmente o melhor curso grátis de web |
| **OverTheWire** [overthewire.org](https://overthewire.org/) | **Tudo grátis**: wargames por SSH, nível a nível | — | Linux/terminal: comece pelo **Bandit** |
| **SadServers** [sadservers.com](https://sadservers.com/) | Seleção de cenários grátis; alguns **sem cadastro** (ex.: “Saint John”, fácil, 10 min), outros grátis com conta (Hobbyist, limite diário) | Pro US$ 9/mês ou US$ 72/ano: catálogo completo (150+ cenários), prática ilimitada, tempo dobrado e internet na VM; Pro+ US$ 11/mês ou US$ 88/ano (ou US$ 249 vitalício): + SSH direto e CLI/TUI | **Diagnosticar e consertar servidor Linux quebrado** sob relógio — o treino de sysadmin/SRE/blue que falta entre decorar comando e atacar lab |
| **picoCTF / CyLab Security Academy** [picoctf.org](https://picoctf.org/) | **Tudo grátis**: picoGym (prática permanente) + competição anual; em 2026 a plataforma passou a CyLab Security Academy (Carnegie Mellon), progresso mantido | — | CTF pra iniciante: web, cripto, forense, reversa em desafio curto |
| **Hacker101** [hacker101.com](https://www.hacker101.com/) | **Tudo grátis**: videoaulas da HackerOne (playlists Newcomers e Burp Suite) + CTF com dezenas de níveis de falha web real (SQLi, XSS, autenticação…), dicas progressivas; precisa de conta HackerOne gratuita | — (26 pontos no CTF deixam elegível a convite pra programa privado de bug bounty) | Web no estilo bug bounty: achar, explorar e **reportar** bem |
| **pwn.college** [pwn.college](https://pwn.college/) | **Tudo grátis**: plataforma da Arizona State University, dojos com aula + desafio no terminal/VS Code do navegador, sem instalar nada; Getting Started (Linux Luminarium etc.) e Core Material com faixas (belts) até a azul | — | Baixo nível a fundo: Linux, assembly, reversa e exploração de binário; pede constância, é currículo universitário |
| **CyberDefenders** [cyberdefenders.org](https://cyberdefenders.org/) | Labs grátis de investigação (PCAP, memória, log, SIEM), com limite de máquina/trial | Pro: mais labs e trilhas | Blue team/DFIR com evidência de verdade |
| **Blue Team Labs Online (BTLO)** [blueteamlabs.online](https://blueteamlabs.online/) | Desafios grátis de investigação (phishing, log, forense, threat hunting) | PRO: catálogo maior | Blue team gamificado, iniciante→intermediário |


### SadServers — servidor quebrado pra consertar, com relógio e teste automático

[sadservers.com](https://sadservers.com/) — verificado na fonte oficial (site, [FAQ](https://sadservers.com/faq), [cenários](https://sadservers.com/scenarios) e [preços](https://sadservers.com/pricing)) em 2027-01-01, a partir de carrossel do sidneyrodrigobr. É laboratório autorizado por desenho: a VM é sua durante a sessão, então vale a mesma regra das outras plataformas — dentro do cenário pode, fora do escopo não.

**O que é.** Plataforma de troubleshooting Linux/DevOps/SRE: cada cenário sobe uma VM real na nuvem (AWS EC2, em geral Debian) já quebrada ou pra configurar, você entra pelo **terminal no navegador** (sem instalar nada; SSH direto e CLI/TUI só no Pro+/Business) e conserta. Tipos de cenário: **Fix** (diagnosticar e reparar o que quebrou), **Do** (instalar/configurar algo) e **Hack** (CTF/escalação de privilégio em ambiente controlado). Trilhas: Linux & Bash (comandos, systemd, rede/DNS, storage, SSH/firewall, cron), servidores web (Nginx, Apache, HAProxy, Caddy, TLS), bancos (PostgreSQL, MySQL, SQLite, Redis, MongoDB…), processamento de dados (CSV/JSON/SQL), Docker/Podman, Kubernetes/Helm, Hacking e linguagens (Python, Go, PHP, Java, Node, C). Dificuldade fácil/médio/difícil, com dicas progressivas que incluem uma solução possível — dica não bloqueia a resolução, mas aparece em painel de organização quando é avaliação de candidato.

**Grátis × pago, sem asterisco escondido.**

- **Sem cadastro existe mesmo:** cenários marcados “No Registration” rodam direto, sem conta. O primeiro da lista fácil é **“Saint John”: what is writing to this log file?** — fácil, tipo Fix, **10 minutos**: um programa de teste escreve sem parar em `/var/log/bad.log` enchendo o disco; ache e termine o processo, sem apagar o log. Também sem cadastro, por exemplo, “The Command Line Murders” (fácil, 20 min).
- **Grátis com cadastro (Hobbyist):** seleção de cenários com **limite diário**, painel de progresso (resolvidos, tempo, tentativas). Conta por e-mail/senha ou Google; sem conta, progresso não salva.
- **Pro (US$ 9/mês ou US$ 72/ano):** prática ilimitada em 150+ cenários (inclui os complexos/estilo entrevista, que a própria plataforma diz serem os melhores), **tempo dobrado** por cenário, internet liberada nas VMs.
- **Pro+ (US$ 11/mês, US$ 88/ano ou US$ 249 vitalício):** tudo do Pro + SSH direto da sua máquina, histórico de comandos, convites e CLI/TUI.
- VM de usuário grátis fica em sub-rede privada, sem tráfego de entrada/saída além do proxy do terminal web; VM paga tem IP público e saída pra internet. Quase todo cenário é efêmero (VM nova a cada tentativa, destruída no fim/timeout); poucos são “resumable” (pausa e continua, disco guardado por ~7 dias). Provisionar leva tipicamente ~10–50 segundos.

**Tempo e validação.** Cada cenário tem orçamento de tempo próprio (fáceis de 10–30 min; o relógio é parte do treino — incidente real e entrevista têm pressão — e também custo de VM). Acabou o tempo, a VM é recolhida e dá pra tentar de novo, respeitado o limite diário do grátis. O botão **“Check My Solution”** roda o script `~/agent/check.sh` dentro da VM, que devolve OK/NO; o script é visível e executável por você (dá pra ler exatamente o que o teste cobra — e alterá-lo reprova automaticamente). O teste confere o **estado final** (ex.: o tamanho do log parou de mudar; `curl` responde; hash do arquivo de solução bate), não o caminho: solução diferente da dica passa se o estado estiver certo, e a própria FAQ admite falso positivo/negativo do script. Dica/solução oficial resolve o problema isolado e nem sempre é a boa prática de produção (ex.: apagar log gigante em vez de mover/aumentar disco) — leia como “o que destrava”, não como procedimento.

**Idioma:** interface e cenários em **inglês** (não há versão em português na fonte oficial em 2027-01-01). Pra quem estuda inglês técnico, é bônus; o enunciado é curto e o vocabulário é o do trabalho (log, service, disk, permission).

**Veredito pro Ginzu (TI/SI, red + blue).** É a peça que faltava entre os [100 comandos](comandos-essenciais-lab.md) e o ataque: comando decorado vira reflexo quando tem servidor quebrado, relógio e teste cobrando — e consertar serviço, permissão, DNS, disco cheio e certificado vencido é trabalho blue/sysadmin de verdade, o que mais paga no dia a dia e o que entrevista de SOC/SRE cobra ao vivo. Não substitui PortSwigger/DVWA (web), HTB (máquina inteira) nem o lab próprio com Wazuh (ver o rastro); complementa todos. **Não pague agora:** o grátis sem cadastro + Hobbyist cobre o começo, e Pro só vale quando o limite diário/catálogo for o gargalo real — mesma regra do TryHackMe/HTB acima. Nenhuma conta foi criada pra esta verificação.

**Onde encaixa na ordem de estudo** (junto dos 100 comandos e do [Nmap](nmap-referencia.md)):

1. **Categoria dos 100 comandos → cenário fácil do mesmo tema.** Terminou “logs” e “arquivos e permissões”, rode o **“Saint John”** (primeiro cenário sugerido: sem cadastro, 10 min, usa `tail -f`, `ps`, `lsof`/`fuser` e matar processo — exatamente as categorias Linux base + logs). Regra de avanço igual à dos comandos: só passa quando explica o diagnóstico sem abrir a dica.
2. **“Saskatoon”: counting IPs** (fácil, 15 min, grátis com cadastro) depois da categoria de logs: contar IP em `access.log` é leitura de log blue disfarçada de exercício de `grep`/`awk`/`sort`.
3. **Rede/DNS e serviços** quando chegar no inventário da própria rede e no Nmap: cenário de porta ocupada, serviço que não sobe e certificado vencido (“Geneva”, fácil, 10 min) conversa direto com `ss -tulpn`, `systemctl` e `openssl s_client` dos 100 comandos.
4. **Hack só depois do Fix equivalente:** escalação de privilégio rende mais quando você já sabe como o serviço deveria estar configurado — é o ciclo red→blue desta seção aplicado à plataforma. Anote as 5 linhas de sempre: o que quebrou, como achou, como consertou, que log/rastro ficou, o que faria diferente em produção.

Leitura prática: **PortSwigger + OverTheWire + picoCTF + Hacker101 + pwn.college são grátis sem asterisco** e rendem meses. TryHackMe/HTB grátis rendem bem no começo; pague só quando o limite grátis for o seu gargalo real, não por ansiedade. CyberDefenders/BTLO são o contrapeso blue: é onde você treina investigar o que o red fez. Hacker101 é a ponte pra bug bounty de verdade (a conta e o relatório já são os da HackerOne); pwn.college é a faculdade grátis de baixo nível — não poste writeup dos desafios, é material de aula usado pra avaliar aluno.

> Plataforma é ambiente autorizado por desenho: atacar a máquina/sala que ela te deu é o combinado. Sair do escopo (infra da plataforma, outro usuário) não é.

## Ordem sugerida de estudo red + blue

Pensada pra quem já é de TI (rede/Linux não é zero) e quer os dois lados sem se perder:

1. **Base de terminal e rede (1–2 semanas, paralelo ao resto):** OverTheWire Bandit inteiro; TryHackMe Pre Security nas partes que faltarem. Sem terminal confortável, todo o resto trava.
2. **Web guiado:** PortSwigger Academy na ordem SQLi → XSS → access control → SSRF, fazendo o lab depois de ler. Em paralelo, WebGoat/DVWA local na mesma falha da semana. Quando quiser o clima de bug bounty, Hacker101: playlists Newcomers/Burp e os níveis fáceis do CTF.
3. **Primeiro lab próprio completo:** Juice Shop local + DVWA no *impossible* lendo a correção. Anote: falha, exploração, correção, log que gerou.
4. **Máquina inteira:** Metasploitable 2/3 ou VulnHub fácil na rede isolada: enumeração → acesso → escalação, escrevendo o passo a passo como se fosse relatório.
5. **Blue em cima do que você já atacou:** suba o mini-SOC de `defesa-blue-team.md` (Wazuh + agente na VM vítima, Suricata na rede de lab) e repita os ataques dos passos 3–4 olhando o alerta. CyberDefenders/BTLO grátis pra treinar investigação com evidência alheia.
6. **Sem roteiro:** Hack The Box (máquina fácil ativa) e picoCTF nos fins de semana; TryHackMe sala blue/SOC quando quiser o lado defensor guiado. Pra aprofundar baixo nível com currículo, pwn.college na ordem dos dojos (Linux Luminarium → Intro to Cybersecurity → faixas).
7. **Repetir o ciclo por técnica MITRE:** escolha uma técnica (ex.: T1110 Brute Force), ataque no lab, detecte, ajuste regra, pinte no Navigator só depois de testado.

Regra de ritmo: **terminou um lab, escreva 5 linhas** — o que era, como entrou, como corrige, que log/alerta gerou, o que faria diferente. Quem só coleta flag esquece; quem escreve, vira repertório (e portfólio).

## Purple team em casa — atacar o próprio lab e ver a defesa

O exercício que mais ensina por hora gasta, porque junta os dois lados na mesma sessão:

```text
[VM de estudo] --ataque--> [VM vítima c/ agente Wazuh + app vulnerável]
                                  |
[rede de lab isolada] -- Suricata/Zeek vendo o tráfego
                                  |
[host do SOC] Wazuh dashboard + eve.json + auth.log
```

Roteiro de uma sessão (exemplo brute force + web):

1. **Antes:** snapshot das VMs, relógio sincronizado, anote a hora de início. Dashboard do Wazuh aberto, `tail -f /var/log/auth.log` e `fast.log` do Suricata visíveis.
2. **Ataque controlado, só no lab:** algumas tentativas erradas de SSH na VM vítima; um scan de portas nela; uma requisição de SQLi no DVWA local. Um de cada vez, anotando a hora de cada um.
3. **Defesa:** o que alertou, em quanto tempo, com que detalhe? O que **não** alertou (scan silencioso? SQLi sem regra web?) — o buraco é a lição.
4. **Ajuste:** fail2ban ligado, regra do Wazuh/Suricata criada ou ajustada, coleta que faltava (log do Apache/DVWA pro agente). Repita o mesmo ataque: agora alerta/bloqueia?
5. **Registro:** linha do tempo ataque × detecção, técnica MITRE de cada passo, print do alerta. Isso é, em miniatura, o trabalho de SOC e de pentest ao mesmo tempo.

Variações quando isso ficar fácil: upload de arquivo no DVWA e FIM do Wazuh pegando; usuário novo criado na vítima e evento 4720/Sigma detectando; Velociraptor caçando o processo/hash que você plantou; YARA sua casando no arquivo do lab e não casando em arquivo limpo.

## Checklist de segurança do lab (cole na parede)

- [ ] Alvo vulnerável só em `127.0.0.1` ou rede host-only/interna — conferido no `docker ps`/`ss -tulpn`, não presumido
- [ ] Nada de lab em rede da empresa, Wi-Fi de visita ou IP público; sem port-forward no roteador
- [ ] Snapshot antes do experimento; derrubou o container/VM quando terminou
- [ ] Senha padrão só dentro do lab isolado; credencial de verdade nunca reutilizada em lab
- [ ] Download de VM/imagem só da fonte oficial, hash conferido quando publicado
- [ ] Escopo escrito pra qualquer teste fora do seu lab: dono, sistema, janela, o que pode e o que não pode

Fontes: [DVWA](https://github.com/digininja/DVWA), [Juice Shop](https://github.com/juice-shop/juice-shop), [WebGoat](https://github.com/WebGoat/WebGoat), [Metasploitable3](https://github.com/rapid7/metasploitable3), [VulnHub](https://www.vulnhub.com/), [TryHackMe](https://tryhackme.com/), [Hack The Box](https://www.hackthebox.com/), [PortSwigger Web Security Academy](https://portswigger.net/web-security), [OverTheWire](https://overthewire.org/), [picoCTF](https://picoctf.org/), [Hacker101](https://www.hacker101.com/), [pwn.college](https://pwn.college/dojos), [CyberDefenders](https://cyberdefenders.org/), [Blue Team Labs Online](https://blueteamlabs.online/), [SadServers](https://sadservers.com/) ([FAQ](https://sadservers.com/faq), [cenários](https://sadservers.com/scenarios), [preços](https://sadservers.com/pricing)). Verificação feita em 2026-12-27 (Hacker101 e pwn.college em 2026-12-29; SadServers em 2027-01-01); limites gratuitos e licenças conferem com as fontes oficiais nessas datas e podem mudar.
