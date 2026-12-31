# Comandos essenciais de terminal — 100 pra virar reflexo no laboratório

Referência própria, inspirada no post do sidneyrodrigobr sobre 100 comandos do Kali pra decorar (2026-12-31). Não é a lista do carrossel: é a nossa, montada pras categorias que importam aqui — Linux, arquivos e permissões, inventário da própria rede, leitura do próprio tráfego, logs, pacotes e Python no terminal. A ideia do post que vale ouro: **treinar uma categoria por vez no laboratório, até virar reflexo**, com flashcard e repetição espaçada em vez de decorar lendo.

> **Regra de ouro, sem exceção:** só máquina própria ou alvo com autorização escrita. Comando de rede aqui é pra inventariar **a sua** rede e ler **o seu** tráfego. Apontar scan, captura ou enumeração pra rede de terceiro sem autorização é o que separa estudo de crime (ver [`README.md`](README.md) desta seção, Lei 12.737/2012 e LGPD).

## Como treinar (o método importa mais que a lista)

1. **Uma categoria por vez.** Semana da categoria: todo dia, no lab, rode cada comando dela na mão, sem copiar e colar. Só passa pra próxima quando sai sem pensar.
2. **Flashcard frente/verso:** frente = "quero ver quem está ouvindo em TCP com o processo"; verso = o comando. Errou, volta pra pilha do dia. É exatamente o formato de **complete o comando** e **flashcard** do Instech — o feed vira a repetição espaçada, e o terminal do lab vira a prova.
3. **Ciclo red→blue em cada comando de rede:** rode, depois abra o log do outro lado e ache o rastro que você mesmo deixou. Quem sabe o rastro sabe defender.
4. **Regra de avanço** (a mesma de [`repos-de-estudo-do-post.md`](repos-de-estudo-do-post.md)): só avança quando explica o comando sem abrir esta página.
5. Deu erro no caminho? Consulte [`../erros/terminal-linux.md`](../erros/terminal-linux.md) antes de chutar — permission denied, command not found, PATH e exit code já estão destrinchados lá.

Contagem: 100 comandos em 7 categorias (18 + 18 + 16 + 12 + 14 + 10 + 12). Cada linha traz o que faz, um exemplo seguro na própria máquina/lab e o olhar blue: que rastro deixa ou como defender.

---

## 1. Linux base — se localizar na máquina (18)

| Comando | O que faz | Exemplo seguro (sua máquina) | Olhar blue |
|---|---|---|---|
| `pwd` | Mostra em que diretório você está | `pwd` | Sem rastro; o básico que evita apagar arquivo no lugar errado |
| `whoami` | Mostra o usuário atual | `whoami` | Confirma se você está como root sem perceber — root o tempo todo é risco |
| `id` | Usuário, grupos e IDs | `id` | Grupo errado (ex.: `docker`, `sudo`) é privilégio disfarçado |
| `hostname` | Nome da máquina | `hostname` | Inventário: saber qual host gerou qual log |
| `uname -a` | Kernel e arquitetura | `uname -a` | Kernel velho = CVE conhecida; patch começa sabendo a versão |
| `cat /etc/os-release` | Qual distro e versão | `cat /etc/os-release` | Fim de suporte da distro é dívida de segurança |
| `uptime` | Tempo ligado e carga média | `uptime` | Reboot fora de janela pode ser sinal de incidente ou manutenção esquecida |
| `date` | Data/hora do sistema | `date` | Relógio errado quebra correlação de log e certificado |
| `history` | Comandos já digitados na sessão | `history` | O rastro mais honesto da máquina; atacante tenta apagar, por isso log vai pra fora |
| `man` | Manual do comando | `man ss` | Ler a man page antes de rodar flag desconhecida é defesa contra si mesmo |
| `which` | Onde o binário mora | `which python3` | Binário fora do caminho esperado pode ser implante no PATH |
| `echo $PATH` | Pastas onde o shell procura comando | `echo $PATH` | Pasta gravável no PATH de root é escalação clássica |
| `env` | Variáveis de ambiente | `env` | Segredo em variável aparece em processo e log; não guarde chave aqui |
| `alias` | Atalhos do shell | `alias` | Alias estranho pode esconder comando trocado |
| `clear` | Limpa a tela | `clear` | Limpa a tela, não o histórico — não confunda os dois |
| `exit` | Sai da sessão | `exit` | Fechar sessão root esquecida aberta é higiene básica |
| `sudo -l` | O que seu usuário pode rodar como root | `sudo -l` | Permissão sudo larga demais é o primeiro lugar que o blue audita |
| `last` | Últimos logins | `last -n 10` | Login em horário estranho é pista; compare com o que você fez |

## 2. Arquivos e permissões — onde mora metade dos incidentes (18)

| Comando | O que faz | Exemplo seguro | Olhar blue |
|---|---|---|---|
| `ls -la` | Lista tudo, com permissão e dono | `ls -la ~/lab` | Arquivo oculto novo em pasta conhecida merece pergunta |
| `cd` | Troca de diretório | `cd ~/lab` | — |
| `mkdir -p` | Cria pasta (e as do caminho) | `mkdir -p ~/lab/notas` | Estrutura de lab separada do resto evita acidente |
| `cp` | Copia arquivo | `cp nota.txt nota.bak` | Cópia antes de editar config é o rollback mais barato |
| `mv` | Move/renomeia | `mv velho.txt novo.txt` | Renomear log pra esconder é rastro em si |
| `rm -i` | Apaga pedindo confirmação | `rm -i lixo.txt` | `-i` é o freio contra o `rm` no lugar errado; nunca `rm -rf /` de brincadeira |
| `touch` | Cria arquivo vazio / atualiza data | `touch teste.txt` | Data de modificação mexida pode indicar adulteração |
| `cat` | Mostra o arquivo inteiro | `cat nota.txt` | Não dê `cat` em binário nem em arquivo com segredo em tela compartilhada |
| `less` | Lê paginado, sem despejar tudo | `less /var/log/syslog` | Leitura de log sem alterar o arquivo |
| `head` / `tail` | Começo / fim do arquivo | `tail -n 50 app.log` | `tail -f` ao vivo é o monitor mais simples que existe |
| `grep -r` | Busca texto recursivo | `grep -rn "Failed" /var/log/auth.log` | A ferramenta de caça em log; padrão certo acha o ataque |
| `find` | Acha arquivo por nome/data/permissão | `find ~/lab -name "*.log" -mtime -1` | `find / -perm -4000` lista SUID: inventário de escalação |
| `chmod` | Muda permissão | `chmod 600 chave.pem` | 777 em arquivo sensível é convite; chave privada é 600 |
| `chown` | Muda dono | `sudo chown ginzu:ginzu nota.txt` | Dono trocado em arquivo de sistema é sinal de mexida |
| `stat` | Metadados completos do arquivo | `stat nota.txt` | Criação/modificação/acesso contam a história do arquivo |
| `file` | Diz o tipo real do arquivo | `file suspeito.bin` | Extensão mente, `file` lê o conteúdo: .jpg que é executável aparece aqui |
| `sha256sum` | Hash do arquivo | `sha256sum instalador.iso` | Conferir hash da fonte oficial antes de instalar é defesa pura |
| `tar -czf` / `-xzf` | Compacta / descompacta | `tar -czf lab.tgz ~/lab` | Backup do lab antes de experimento destrutivo; tar de origem duvidosa pode trazer caminho absoluto |

## 3. Inventário da própria rede — conhecer o que é seu (16)

Só na sua rede, no seu lab. Inventário é defesa: você não protege o que não sabe que existe.

| Comando | O que faz | Exemplo seguro (sua rede) | Olhar blue |
|---|---|---|---|
| `ip a` | Interfaces e IPs da máquina | `ip a` | Interface a mais (VPN, bridge esquecida) é superfície nova |
| `ip r` | Tabela de rotas e gateway | `ip r` | Rota estranha pode desviar tráfego; gateway é o primeiro suspeito |
| `ip neigh` | Vizinhos ARP/NDP conhecidos | `ip neigh` | MAC novo na rede de casa merece identificação |
| `ping -c 4` | Testa alcance e latência | `ping -c 4 192.168.1.1` | Ping varrendo faixa é o rastro clássico de reconhecimento no log |
| `ss -tulnp` | Portas ouvindo e processo dono | `ss -tulnp` | Porta aberta que você não reconhece é o achado número um do inventário |
| `ss -tnp` | Conexões TCP ativas | `ss -tnp` | Conexão pra IP desconhecido com processo estranho = investigar |
| `dig` | Consulta DNS completa | `dig exemplo.com` | DNS é onde malware conversa; saber ler a resposta é blue básico |
| `host` | DNS resumido | `host exemplo.com` | — |
| `nslookup` | DNS interativo (legado, ainda aparece) | `nslookup exemplo.com` | Mesmo cuidado: consulta DNS fica registrada no resolvedor |
| `cat /etc/resolv.conf` | Qual DNS a máquina usa | `cat /etc/resolv.conf` | DNS trocado sem você saber é sequestro de resolução |
| `cat /etc/hosts` | Nomes fixos locais | `cat /etc/hosts` | Entrada plantada aqui desvia site sem tocar no DNS |
| `arp -a` / `ip neigh` | Mapa IP↔MAC local | `arp -a` | Dois MACs pro mesmo IP pode ser spoofing na LAN |
| `nmap -sn` | Descobre quem está vivo na sua faixa | `nmap -sn 192.168.1.0/24` | No log do roteador aparece como varredura; na sua rede, é inventário legítimo |
| `nmap -sV` | Versão dos serviços (só no seu lab) | `nmap -sV 192.168.1.10` | Serviço velho com versão exposta é convite; atualize e feche o que não usa |
| `curl -I` | Só os cabeçalhos HTTP | `curl -I http://localhost:3000` | Header revela servidor/versão; em produção, esconda o que não precisa |
| `traceroute` | Caminho até o destino | `traceroute 192.168.1.1` | Salto inesperado no caminho conta onde o tráfego passa |

## 4. Leitura do próprio tráfego — ver com os próprios olhos (12)

Capturar tráfego só da sua máquina/sua rede. Em rede de trabalho, só com autorização escrita — captura pega dado de terceiro junto.

| Comando | O que faz | Exemplo seguro | Olhar blue |
|---|---|---|---|
| `tcpdump -i any` | Captura pacotes na interface | `sudo tcpdump -i any -c 20` | A ferramenta que prova o que realmente passa, sem achismo |
| `tcpdump host` | Filtra por host | `sudo tcpdump host 192.168.1.10` | Filtro certo = menos dado de terceiro capturado sem querer |
| `tcpdump port` | Filtra por porta | `sudo tcpdump port 53` | Porta 53 fora do DNS esperado é túnel disfarçado |
| `tcpdump -w` | Salva captura em arquivo | `sudo tcpdump -i any -w lab.pcap -c 100` | Arquivo .pcap pode conter segredo; trate como dado sensível |
| `tcpdump -r` | Lê captura salva | `tcpdump -r lab.pcap` | Revisar depois, com calma, é onde o padrão aparece |
| `tshark` | Wireshark no terminal | `tshark -i any -c 20` | Filtro de exibição do Wireshark sem interface gráfica |
| `iftop` | Quem está consumindo banda, ao vivo | `sudo iftop` | Upload estranho contínuo pode ser exfiltração |
| `nethogs` | Banda por processo | `sudo nethogs` | Processo desconhecido falando pra fora aparece aqui |
| `mtr` | Ping + traceroute contínuo | `mtr 192.168.1.1` | Perda num salto específico localiza o problema de rede |
| `iperf3` | Mede vazão entre duas máquinas suas | `iperf3 -c 192.168.1.10` | Baseline de banda: sem número normal, anomalia não se prova |
| `openssl s_client` | Inspeciona TLS de um serviço seu | `openssl s_client -connect localhost:443` | Certificado vencido/autoassinado aparece antes do usuário reclamar |
| `ss -s` | Resumo de sockets | `ss -s` | Explosão de conexões pode ser scan ou vazamento de socket |

## 5. Logs — a história que a máquina conta (14)

| Comando | O que faz | Exemplo seguro | Olhar blue |
|---|---|---|---|
| `journalctl -f` | Log do systemd ao vivo | `journalctl -f` | O monitor em tempo real mais subestimado do Linux |
| `journalctl -u` | Log de um serviço | `journalctl -u ssh --since today` | Serviço específico sem o ruído do resto |
| `journalctl -p err` | Só erros pra cima | `journalctl -p err -b` | Comece a investigação pelo que quebrou |
| `tail -f /var/log/auth.log` | Login e sudo ao vivo | `sudo tail -f /var/log/auth.log` | Tentativa de login repetida é força bruta acontecendo |
| `grep "Failed password"` | Falhas de login SSH | `grep "Failed password" /var/log/auth.log` | Volume e origem dizem se é robô ou humano |
| `lastb` | Logins que falharam | `sudo lastb -n 20` | O complemento do `last`: quem tentou e não entrou |
| `dmesg` | Mensagens do kernel | `dmesg \| tail -n 50` | Hardware, USB novo, erro de disco: o kernel viu primeiro |
| `systemctl status` | Estado de um serviço | `systemctl status ssh` | Serviço caído ou reiniciando em loop é sintoma |
| `systemctl list-units --failed` | Serviços quebrados | `systemctl list-units --failed` | Falha silenciosa vira buraco de monitoramento |
| `ps aux` | Todos os processos | `ps aux \| grep -v grep` | Processo com nome quase igual ao legítimo é truque velho |
| `top` / `htop` | CPU/memória ao vivo | `htop` | Processo comendo CPU do nada pode ser minerador |
| `df -h` | Espaço em disco | `df -h` | Disco cheio derruba log, e sem log não há investigação |
| `du -sh` | Tamanho de uma pasta | `du -sh ~/lab` | Pasta crescendo sozinha pode ser log descontrolado ou despejo |
| `free -h` | Memória livre/usada | `free -h` | Pressão de memória explica lentidão sem mistério |

## 6. Pacotes — instalar sem se infectar (10)

| Comando | O que faz | Exemplo seguro | Olhar blue |
|---|---|---|---|
| `apt update` | Atualiza a lista de pacotes | `sudo apt update` | Lista velha instala versão velha com CVE conhecida |
| `apt upgrade` | Atualiza o que está instalado | `sudo apt upgrade` | Patch é a defesa com melhor custo-benefício que existe |
| `apt search` | Procura pacote | `apt search tcpdump` | Confira nome exato: pacote com nome parecido é golpe conhecido |
| `apt show` | Detalhes antes de instalar | `apt show tcpdump` | Mantenedor e origem importam antes do sim |
| `apt install` | Instala | `sudo apt install tcpdump` | Instale do repositório oficial; script `curl \| bash` de estranho, nunca |
| `apt remove` | Remove pacote | `sudo apt remove tcpdump` | Ferramenta de ataque esquecida instalada é presente pra invasor |
| `dpkg -l` | Tudo que está instalado | `dpkg -l \| grep -i ssh` | Inventário de software é base de gestão de vulnerabilidade |
| `which` + `apt-file` | De que pacote veio um binário | `apt-file search /usr/bin/ss` | Binário sem pacote dono merece desconfiança |
| `pip list` | Pacotes Python instalados | `pip list` | Dependência esquecida e velha é superfície de ataque |
| `pip install --user` | Instala Python sem root | `pip install --user requests` | Sem root, o estrago de um pacote ruim fica menor; prefira venv |

## 7. Python no terminal — a cola do laboratório (12)

Python aqui é ferramenta de lab: automatizar leitura de log, servir arquivo pro próprio teste, parsear saída. Nada de script contra terceiro.

| Comando | O que faz | Exemplo seguro | Olhar blue |
|---|---|---|---|
| `python3` | Interpretador interativo | `python3` | REPL é rascunho; o que roda em produção vai pra arquivo revisado |
| `python3 -m http.server` | Servidor HTTP rápido na pasta | `python3 -m http.server 8000 --bind 127.0.0.1` | Sem `--bind 127.0.0.1` você publica a pasta na rede inteira |
| `python3 -c` | Uma linha de código | `python3 -c "print(2+2)"` | One-liner em log de outro é sinal de execução improvisada |
| `python3 -m venv` | Ambiente isolado | `python3 -m venv ~/lab/venv` | Isola dependência: um projeto ruim não contamina o sistema |
| `source venv/bin/activate` | Entra no venv | `source ~/lab/venv/bin/activate` | Saiba em qual ambiente você está antes de instalar algo |
| `pip freeze` | Versões exatas instaladas | `pip freeze > requirements.txt` | Reprodutibilidade e auditoria: o que exatamente rodou |
| `python3 -m json.tool` | Formata/valida JSON | `cat dados.json \| python3 -m json.tool` | JSON de log legível acelera investigação |
| `python3 -m py_compile` | Confere sintaxe sem rodar | `python3 -m py_compile script.py` | Checar antes de executar é o `man` do script alheio |
| `help()` no REPL | Ajuda embutida | `help(str)` | Documentação offline, sem sair do terminal |
| `import socket` (script próprio) | Socket na sua máquina | conectar em `127.0.0.1` no seu lab | Entender socket é entender o que o firewall filtra |
| `import hashlib` (script próprio) | Hash em código | `hashlib.sha256(dados).hexdigest()` | Integridade de arquivo verificada por script, igual ao `sha256sum` |
| `import re` (script próprio) | Expressão regular | extrair IPs do seu `auth.log` | Regex em log é a caça blue em escala; teste o padrão antes |

---

## Fechando o ciclo

- **Com [`repos-de-estudo-do-post.md`](repos-de-estudo-do-post.md):** lá estão as bibliotecas (OWASP, SecLists, PayloadsAllTheThings, HackTricks, awesome-osint); aqui está o terminal que usa todas elas. Ordem natural: esta página primeiro (reflexo), os repos depois (consulta), um por vez.
- **Com o Instech:** cada linha desta tabela vira um post de complete o comando ou flashcard. Frente pergunta, verso responde, repetição espaçada faz o resto — e o lab confirma na mão, porque reflexo de verdade só nasce digitando.
- **Com [`../erros/terminal-linux.md`](../erros/terminal-linux.md):** travou num comando daqui, o erro provavelmente já está catalogado lá, com causa e tratativa.
- **Com [`pentest-ferramentas.md`](pentest-ferramentas.md) e [`defesa-blue-team.md`](defesa-blue-team.md):** quando estes 100 estiverem automáticos, as ferramentas de fase e a leitura de log em escala deixam de ser magia e viram vocabulário.

Fontes: man pages locais (`man ss`, `man tcpdump`, `man journalctl` — a fonte que nunca sai do ar), documentação do Kali Linux (kali.org/docs) pra contexto de laboratório e o post do sidneyrodrigobr (2026-12-31) como inspiração de formato, sem copiar a lista dele.
