# Defesa / blue team — ver, detectar e responder

Pra quem trabalha em TI/SI e quer montar defesa de verdade em lab próprio (e depois levar a ideia pro trabalho, com autorização): **coletar log, detectar o que importa, investigar sem apagar evidência e responder sem piorar o estrago.**

> ⚠️ **Regra de ouro:** só sistema seu ou com autorização explícita. Sensor de rede, scan, coleta forense e bloqueio em rede de terceiro sem permissão não é estudo — é problema. Em lab, isole a rede (host-only / rede interna do Docker), prenda porta em `127.0.0.1` quando der e nunca exponha ferramenta de defesa com senha padrão pra internet: SOC mal configurado vira alvo.

Verificado em 2026-12-27 nos repositórios oficiais (GitHub) e na documentação de cada projeto: existência, atividade recente, licença e forma real de instalação. Estrela/versão mudam; confira na fonte antes de instalar.

## Mapa rápido — cada peça responde uma pergunta

| Pergunta | Peça |
|---|---|
| O que aconteceu nos meus hosts? Alguém mexeu em arquivo, falhou login, tem vuln conhecida? | **Wazuh** (SIEM/XDR) |
| O que passou na rede, em detalhe estruturado? | **Zeek** (log de conexão/protocolo) |
| Esse tráfego bate com assinatura conhecida de ataque? | **Suricata** (IDS/IPS) |
| Preciso interrogar/coletar de vários endpoints agora (forense)? | **Velociraptor** |
| Como escrevo detecção portável pra log? | **Sigma** |
| Esse arquivo/memória bate com padrão de malware? | **YARA** |
| Como organizo o caso e enriqueço indicador? | **TheHive / Cortex** (atenção à licença, abaixo) |
| Como guardo/compartilho inteligência (IOC) com estrutura? | **MISP** |
| Em que etapa/técnica do ataque isso se encaixa? O que não cubro? | **MITRE ATT&CK + Navigator** |

Não instale tudo de uma vez. Mini-SOC bom em casa é: **Wazuh + 1–2 agentes + Suricata ou Zeek num sensor + log bem lido**. O resto entra quando a pergunta aparecer.

## Wazuh — SIEM/XDR open source (o centro do mini-SOC)

[github.com/wazuh/wazuh](https://github.com/wazuh/wazuh) — ativo (atualizado em 2026-12-27 na verificação), licença **GPLv2** (indexer/dashboard têm componentes Apache 2.0). Agente leve em Linux/Windows/macOS manda log, integridade de arquivo (FIM), inventário e vuln pro manager; manager aplica regra e gera alerta; indexer guarda e dashboard mostra.

- **Serve pra:** centralizar `auth.log`/Event Log, alerta de brute force, arquivo alterado, software vulnerável, configuração fora do padrão (CIS), resposta ativa (ex.: bloquear IP) — com cuidado pra não se trancar fora.
- **Não prova:** alerta ≠ invasão confirmada. Regra genérica gera ruído; sem tuning, você aprende a ignorar o dashboard, que é o pior resultado.
- **Custo real:** é pesado. Single-node oficial pede **≥4 cores, 8 GB RAM, 50 GB disco**. Em notebook fraco, rode em VM/servidor de lab separado, não junto com tudo.

Instalação real (Docker, single-node oficial em [github.com/wazuh/wazuh-docker](https://github.com/wazuh/wazuh-docker)):

```bash
sudo sysctl -w vm.max_map_count=262144   # indexer (OpenSearch) exige; torne permanente em /etc/sysctl.d/
git clone https://github.com/wazuh/wazuh-docker.git -b <tag-estável-atual>   # pegue a tag na doc oficial, não use a branch solta
cd wazuh-docker/single-node
docker compose -f generate-indexer-certs.yml run --rm generator
docker compose up -d
# dashboard em https://localhost (443) — TROQUE as senhas padrão do compose antes de qualquer exposição
```

Depois, no dashboard: Agents → Deploy new agent, copie o comando de instalação do agente na VM/host de lab e confirme que ele aparece como *active*. Primeiro teste honesto: erre a senha do SSH algumas vezes no host monitorado e veja o alerta chegar. Se não chega, o problema é coleta/regra — não adianta dashboard bonito.

## Zeek — o gravador da rede

[github.com/zeek/zeek](https://github.com/zeek/zeek) — ativo, licença **BSD (3-clause)**. Não é IDS de assinatura: ele **transforma tráfego em log estruturado** (`conn.log`, `dns.log`, `http.log`, `ssl.log`, `files.log`…) e tem linguagem própria pra política/detecção.

- **Serve pra:** responder depois do fato — “esse host falou com quem, quando, quanto dado saiu, qual domínio resolveu antes?”. Ouro pra investigação e pra alimentar SIEM.
- **Não prova:** conteúdo cifrado ele não lê; sem espelhamento de porta (SPAN/TAP) ou sensor no caminho, ele só vê o tráfego da própria máquina. Em casa/lab, comece vendo a própria VM.

Instalação (Ubuntu/Debian, repositório oficial OBS — pacote da distro costuma estar velho; confira a doc em [docs.zeek.org](https://docs.zeek.org/)):

```bash
# caminho curto pra estudar: rodar sobre pcap, sem sensor permanente
zeek -r captura.pcap
ls *.log          # conn.log, dns.log...
zeek-cut id.orig_h id.resp_h id.resp_p service < conn.log | head
```

Pra sensor contínuo, a doc usa `zeekctl` (`node.cfg` com a interface → `zeekctl deploy`). Não rode como root sem necessidade; dê só as capabilities de captura.

## Suricata — IDS/IPS de assinatura

[github.com/OISF/suricata](https://github.com/OISF/suricata) — ativo, **GPLv2**, mantido pela OISF. Casa tráfego com regra (ET Open, gratuita) e cospe `eve.json` (alerta + http/dns/tls/flow) que Wazuh/Elastic leem bem. Em modo IPS ele bloqueia inline — em lab, comece em IDS (só alerta) pra não derrubar a própria rede aprendendo.

```bash
sudo apt update && sudo apt install suricata jq
sudo suricata-update                 # baixa/atualiza regras ET Open
sudo suricata -T -c /etc/suricata/suricata.yaml -v   # valida config antes de subir
# ajuste HOME_NET e a interface (af-packet) em /etc/suricata/suricata.yaml
sudo systemctl enable --now suricata
sudo tail -f /var/log/suricata/fast.log
jq 'select(.event_type=="alert")' /var/log/suricata/eve.json | head
```

Teste controlado no lab: gere tráfego que uma regra de teste reconheça (ex.: a regra de teste do próprio `suricata-update`/documentação, ou um scan **no seu host de lab**) e confirme alerta no `fast.log`/`eve.json`. Alerta sem contexto (quem é `HOME_NET`, é esperado?) é só barulho — anote o que é normal na sua rede.

**Zeek × Suricata:** Suricata responde “isso parece ataque conhecido?”; Zeek responde “o que exatamente aconteceu?”. Juntos são fortes; sozinho, pra começar, Suricata alerta mais rápido e Zeek ensina mais investigação.

## Velociraptor — forense e caça nos endpoints

[github.com/Velocidex/velociraptor](https://github.com/Velocidex/velociraptor) — ativo, **AGPL-3.0**. Um binário só (servidor e cliente), linguagem de consulta **VQL**: você pergunta pra vários hosts de uma vez — processo, persistência, arquivo, hash, YARA em disco/memória — e coleta artefato com trilha.

- **Serve pra:** “tem esse hash/processo em alguma máquina?”, triagem de incidente, inventário forense rápido.
- **Não é:** antivírus/EDR de bloqueio em tempo real, nem substituto de SIEM. Poderoso = perigoso: quem controla o servidor Velociraptor controla os endpoints. GUI só em `127.0.0.1`/VPN, `server.config.yaml` é segredo (tem chave privada da CA).

Instalação real (binário da release oficial):

```bash
# baixe o binário linux-amd64 da release atual em github.com/Velocidex/velociraptor/releases
chmod +x velociraptor-*-linux-amd64 && mv velociraptor-*-linux-amd64 velociraptor
./velociraptor config generate -i     # assistente: frontend 8000 (clientes), GUI 8889, cria server.config.yaml
./velociraptor --config server.config.yaml config client > client.config.yaml
./velociraptor --config server.config.yaml frontend -v
# cliente no host de lab:
./velociraptor --config client.config.yaml client -v
```

Primeira caça segura no lab: listar processos e conexões do próprio host pela GUI (artefatos prontos) antes de inventar VQL.

## Sigma — detecção de log escrita uma vez, convertida pra vários SIEM

[github.com/SigmaHQ/sigma](https://github.com/SigmaHQ/sigma) — ativo; **especificação em domínio público, regras sob Detection Rule License (DRL) 1.1** (leia antes de embutir em produto vendido). Regra é YAML legível: fonte de log + seleção + condição, com tag MITRE ATT&CK. “Sigma é pra log o que Snort é pra rede e YARA é pra arquivo.”

```bash
pip install sigma-cli
sigma list backends
# converta uma regra do repo pro seu backend (ex.: lucene/elasticsearch, splunk, kusto)
sigma convert -t lucene -p ecs_windows rules/windows/process_creation/proc_creation_win_whoami.yml
```

- **Serve pra:** estudar detecção de verdade (ler regra boa ensina o que logar), portar ideia entre Wazuh/Elastic/Splunk/Sentinel sem reescrever do zero.
- **Não prova:** regra convertida sem o campo certo no seu log não detecta nada. Antes da regra, garanta a coleta (Sysmon no Windows, auditd/journal no Linux) e teste gerando o evento no lab.

## YARA — padrão em arquivo e memória

[github.com/VirusTotal/yara](https://github.com/VirusTotal/yara) — ativo, **BSD 3-Clause**. Regra = strings/bytes + condição. **Atenção:** o YARA clássico (C) está em modo de manutenção; o sucessor ativo do mesmo time é o **YARA-X** (Rust, compatível com as regras). Pra aprender, a sintaxe que importa é a mesma.

```bash
sudo apt install yara
yara minha-regra.yar /caminho/do/arquivo-ou-pasta
yara -r regra.yar /pasta/do/lab     # recursivo; só em arquivo seu/de lab
```

Exemplo mínimo de regra (didático, não é detecção de malware real):

```yara
rule Exemplo_Lab {
    strings:
        $a = "texto-suspeito-do-lab" ascii wide
    condition:
        $a
}
```

- **Serve pra:** caçar família/variante conhecida, triagem, Velociraptor/Wazuh rodando YARA nos endpoints.
- **Não prova:** não casar ≠ limpo (ofuscação, arquivo novo); casar string genérica ≠ malware. Regra boa tem contexto (tamanho, cabeçalho, combinação) e teste em arquivo limpo pra medir falso positivo.

## TheHive / Cortex — caso e enriquecimento (leia a licença antes)

- **TheHive** ([github.com/TheHive-Project/TheHive](https://github.com/TheHive-Project/TheHive)): o repositório open source está **arquivado**; TheHive 3/4 não são mantidos nem distribuídos desde 2023. Hoje é produto **comercial da StrangeBee**, com tier **Community gratuito limitado** (na verificação: 2 usuários, 1 organização, 1 servidor Cortex, 1 servidor MISP, on-prem, licença pedida no portal). Não instale TheHive 4 velho achando que é o caminho open source — é software sem patch.
- **Cortex** ([github.com/TheHive-Project/Cortex](https://github.com/TheHive-Project/Cortex)): continua **open source AGPL-3.0**, ativo. É o motor de *analyzers* (enriquecer IP/hash/domínio consultando VirusTotal, AbuseIPDB etc.) e *responders* (ação, ex.: bloquear). Chave de API de analyzer é credencial: guarde como segredo, com escopo e rotação.

- **Serve pra:** quando alerta vira caso: tarefa, observável, evidência, quem fez o quê e quando — o que planilha/caixa de e-mail perde.
- **Pra lab de uma pessoa:** provavelmente exagero no começo. Wazuh + uma pasta de caso bem feita (ver fluxo abaixo) ensina o mesmo conceito sem Cassandra/Elasticsearch a mais. Volte aqui quando tiver volume ou time.

## MISP — inteligência de ameaça estruturada

[github.com/MISP/MISP](https://github.com/MISP/MISP) — ativo, **AGPL-3.0-or-later**. Plataforma pra guardar e compartilhar evento/indicador (IP, domínio, hash) com taxonomia, galáxia (ator, técnica ATT&CK), nível de distribuição e sincronização entre instâncias. Exporta STIX, alimenta firewall/SIEM via API/feed.

- **Serve pra:** parar de guardar IOC em bloco de notas: “esse IP apareceu em qual caso, com que confiança, posso compartilhar com quem?”.
- **Não prova:** IOC sem contexto/expiração vira bloqueio errado (IP compartilhado/CGNAT, domínio reaproveitado). Indicador tem validade e fonte — anote as duas.
- **Instalação:** é stack PHP + banco (MariaDB/PostgreSQL) + Redis; use o instalador/Docker oficial do projeto ([misp-project.org](https://www.misp-project.org/)) numa VM de lab dedicada, não “na mão” no host principal. Pra estudar conceito, primeiro consuma feed público e modele 2–3 eventos dos seus próprios labs.

## MITRE ATT&CK — o mapa, não a ferramenta

[attack.mitre.org](https://attack.mitre.org/) é a base de conhecimento de tática (o *porquê*: Acesso Inicial, Persistência, Exfiltração…) e técnica (o *como*: T1110 Brute Force, T1059 Command and Scripting Interpreter…). O **Navigator** ([github.com/mitre-attack/attack-navigator](https://github.com/mitre-attack/attack-navigator), ativo, **Apache-2.0**) pinta a matriz: o que você detecta, o que é buraco, o que um ator usa.

```bash
# uso rápido: instância hospedada oficial (mitre-attack.github.io/attack-navigator)
# local/Docker a partir do repo:
git clone https://github.com/mitre-attack/attack-navigator.git
cd attack-navigator && docker build -t attack-navigator . && docker run -p 127.0.0.1:8080:80 attack-navigator
```

- **Serve pra:** dar nome comum ao que você viu no log, priorizar detecção (“cubro brute force e persistência, não cubro exfiltração”) e estudar por técnica em vez de por ferramenta.
- **Não prova:** pintar célula verde não é cobertura. Cobertura é: gera o evento no lab → log coleta → regra alerta → você investiga. Sem esse teste, é só desenho. E camada do Navigator com seus buracos é documento sensível: guarde local, não suba em instância pública com dado real de empresa.

## Hardening prático — o básico que evita a maioria dos problemas

Faça nesta ordem, um item por vez, testando acesso depois de cada mudança (e com console/sessão reserva aberta pra não se trancar fora):

1. **Atualização:** sistema e serviço exposto em dia; automática pra patch de segurança onde fizer sentido.
   ```bash
   sudo apt update && sudo apt upgrade
   sudo apt install unattended-upgrades && sudo dpkg-reconfigure unattended-upgrades
   ```
2. **SSH só com chave, sem root, sem senha:**
   ```bash
   ssh-keygen -t ed25519
   ssh-copy-id usuario@servidor-de-lab
   # /etc/ssh/sshd_config (ou drop-in em sshd_config.d/):
   #   PermitRootLogin no
   #   PasswordAuthentication no
   #   PubkeyAuthentication yes
   sudo sshd -t && sudo systemctl reload ssh   # valida antes de recarregar; teste em OUTRA sessão
   ```
   Trocar a porta do SSH reduz ruído de log, não é segurança de verdade. Segurança é chave + firewall + fail2ban + patch.
3. **Firewall deny-by-default** (libere só o que usa; cuidado: Docker pode furar UFW publicando porta — confira com `docker ps` e `ss -tulpn`):
   ```bash
   sudo ufw default deny incoming
   sudo ufw default allow outgoing
   sudo ufw allow ssh          # ou a porta que você configurou, idealmente só da sua rede/VPN
   sudo ufw enable && sudo ufw status verbose
   ```
4. **fail2ban** pra frear brute force (ban temporário por IP após N falhas):
   ```bash
   sudo apt install fail2ban
   # /etc/fail2ban/jail.local
   #   [sshd]
   #   enabled = true
   #   maxretry = 5
   #   bantime = 1h
   sudo systemctl enable --now fail2ban
   sudo fail2ban-client status sshd
   ```
   Em IP compartilhado/CGNAT, ban longo pode punir inocente — bantime moderado e whitelist da sua rede de gerência.
5. **Conta e serviço:** usuário sem privilégio pra serviço, sudo só pra quem precisa, senha única + MFA onde der, serviço que não usa = desliga (`systemctl disable`), porta que não conhece = investiga (`ss -tulpn`).
6. **Backup testado:** backup que nunca restaurou é esperança. Snapshot de VM antes de experimento no lab; fora do lab, cópia fora da máquina e teste de restore.

## Leitura de log — onde a verdade aparece

### Linux

```bash
sudo tail -f /var/log/auth.log                 # Debian/Ubuntu: login, sudo, SSH
sudo grep -E "Failed password|Accepted" /var/log/auth.log | tail -50
journalctl -u ssh --since "1 hour ago"          # systemd: por serviço e tempo
journalctl -p err -b                           # erros do boot atual
last -a; lastb | head                           # quem entrou / tentativas falhas
sudo ausearch -m USER_LOGIN -ts today           # se auditd estiver instalado
```

Perguntas que o log responde: quem, de onde (IP), quando, deu certo ou falhou, quantas vezes, o que fez depois (`sudo`, comando, arquivo). Falha repetida de IP externo = varredura comum; **sucesso depois de muitas falhas, login fora de horário, usuário novo, `sudo` estranho** = investigar agora. Horário certo (NTP) e fuso consistente valem ouro na correlação — log com relógio errado mente sem querer.

### Windows Event Log

Visualizador de Eventos ou PowerShell (`Get-WinEvent`). IDs que mais importam no começo:

| ID | Significado |
|---|---|
| 4624 / 4625 | Logon com sucesso / falha |
| 4672 | Logon com privilégio especial (admin) |
| 4688 | Processo criado (ligue auditoria; com linha de comando, melhor ainda) |
| 4720 / 4732 | Usuário criado / adicionado a grupo |
| 7045 | Serviço instalado |
| 1102 | Log de auditoria apagado — por si só, sinal de alerta |

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 20 |
  Select-Object TimeCreated, Id, Message
```

Pra detecção séria em Windows, **Sysmon** (Microsoft Sysinternals, gratuito) enriquece processo/rede/arquivo muito além do Event Log padrão — é a fonte que a maioria das regras Sigma de Windows espera.

## Fluxo de resposta a incidente (simples, pra lab e pra vida real)

1. **Preparar (antes):** log centralizado, relógio certo, backup, lista do que é normal, contato de quem decide. Sem isso, o resto é improviso.
2. **Detectar e triar:** alerta é hipótese. Confirme: é esperado (manutenção, seu próprio teste)? Qual host/usuário/IP, desde quando, ainda acontecendo?
3. **Conter sem destruir evidência:** isolar host da rede (não desligar de cara se precisar de memória/processo), bloquear IP/sessão, trocar credencial comprometida. Anote horário e o que fez — sua ação também vira log.
4. **Investigar/erradicar:** causa raiz (como entrou?), escopo (quem mais?), persistência (tarefa, serviço, usuário novo, chave SSH nova). Remova a causa, não só o sintoma.
5. **Recuperar:** volte de estado limpo/conhecido, patch, hardening, monitore de perto por um período.
6. **Aprender:** escreva o caso (linha do tempo, evidência, decisão), crie/ajuste a detecção (Sigma/Wazuh/Suricata) e teste no lab se ela pega a repetição. Incidente sem lição se repete igual.

Pasta de caso mínima: `caso-AAAA-MM-DD-nome/` com `linha-do-tempo.md`, logs exportados (cópia, não o original editado), hash dos arquivos coletados (`sha256sum`), prints e decisão tomada. Evidência se copia e se hasheia; original não se edita.

## Mini-SOC em casa/lab com Docker — montagem sugerida

Rede de lab isolada (VMs em host-only ou rede interna; nada disso exposto pra internet):

```text
[VM atacante/estudo] ----\
                          [rede de lab isolada]
[VM vítima Linux/Win] ---/        |
   agente Wazuh + Sysmon          |
                          [host/VM do SOC]
                            Wazuh (manager+indexer+dashboard, Docker)
                            Suricata ou Zeek (sensor, vendo a rede de lab)
                            Velociraptor (sob demanda, GUI só local)
```

Ordem de montagem (um degrau por vez, testando cada um):

1. Wazuh single-node no Docker (comando acima), senha trocada, dashboard só local/VPN.
2. Agente na VM vítima; gere falha de login e alteração de arquivo vigiado (FIM) e veja o alerta.
3. Suricata na rede de lab com ET Open; gere um scan **na sua VM** e veja `eve.json`; depois mande o `eve.json` pro Wazuh (coleta de arquivo pelo agente/manager) pra alerta de rede e de host morarem juntos.
4. Uma regra sua: Sigma lida → adaptada → testada gerando o evento. Anote falso positivo.
5. Velociraptor só quando quiser caçar nos endpoints; Navigator pra pintar o que esse lab já detecta de verdade (testado) e escolher o próximo buraco.

Se a máquina não aguenta Wazuh (8 GB só pra ele), comece menor: Suricata + leitura de log + fail2ban no host de lab já ensina o ciclo detectar→investigar→ajustar. Ferramenta pesada sem log bom não salva; log bom com ferramenta simples, sim.

Fontes: [Wazuh](https://github.com/wazuh/wazuh) e [wazuh-docker](https://github.com/wazuh/wazuh-docker), [Zeek](https://github.com/zeek/zeek), [Suricata](https://github.com/OISF/suricata), [Velociraptor](https://github.com/Velocidex/velociraptor), [Sigma](https://github.com/SigmaHQ/sigma), [YARA](https://github.com/VirusTotal/yara), [TheHive](https://github.com/TheHive-Project/TheHive) (arquivado/comercial) e [Cortex](https://github.com/TheHive-Project/Cortex), [MISP](https://github.com/MISP/MISP), [MITRE ATT&CK](https://attack.mitre.org/) e [Navigator](https://github.com/mitre-attack/attack-navigator). Verificação feita em 2026-12-27; licença, atividade e instalação conferem com os repositórios/documentação oficiais nessa data.
