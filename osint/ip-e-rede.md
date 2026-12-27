# OSINT de IP e rede — investigar um IP suspeito

Pra quem lê log (servidor, Zabbix, firewall, Mikrotik) e precisa responder: **de quem é esse IP, ele é conhecido por abuso, o que ele expõe — e vale bloquear?**

> ⚠️ **Geolocalização de IP não é endereço.** Ela estima onde fica o ponto de presença do provedor, não a casa da pessoa. Com provedor regional e **CGNAT** (muito cliente atrás de poucos IPs públicos), a coordenada pode cair em outra cidade e o mesmo IP representa centenas de pessoas. Nunca trate cidade/coordenada como prova de quem fez algo, e pense duas vezes antes de bloquear IP compartilhado: você pode bloquear cliente inocente junto.

## IPinfo CLI — quem é esse IP

CLI oficial do [IPinfo](https://ipinfo.io/), open source em [github.com/ipinfo/cli](https://github.com/ipinfo/cli). Devolve país, cidade aproximada, região, provedor/organização, ASN e coordenada estimada. Com token (grátis no cadastro) libera mais campos e consultas em lote; sem token funciona com saída limitada.

Instalação:

```bash
# Windows (Scoop)
scoop install ipinfo-cli

# macOS (Homebrew)
brew install ipinfo-cli

# Ubuntu (PPA oficial, atualiza junto com o sistema)
sudo add-apt-repository ppa:ipinfo/ppa
sudo apt update
sudo apt install ipinfo

# Debian/Ubuntu sem PPA (instalação única, não atualiza sozinha)
curl -Ls https://github.com/ipinfo/cli/releases/download/ipinfo-3.3.4/deb.sh | sh

# Docker, sem instalar nada
docker run --rm -it ipinfo/ipinfo:3.3.4
```

Uso:

```bash
ipinfo 1.1.1.1                 # consulta um IP
curl -4 https://api.ipify.org  # descobre seu próprio IP público
ipinfo login                   # guarda seu token (opcional)
```

**O que ela NÃO prova:** localização exata, identidade de quem usou o IP, nem que a atividade veio daquela cidade. VPN, proxy, CGNAT e IP dinâmico embaralham tudo isso. O valor real é **ASN + tipo de rede**: IP de hosting/VPN varrendo seu servidor é uma história; IP residencial de provedor local é outra.

## AbuseIPDB — esse IP já foi denunciado?

[abuseipdb.com](https://www.abuseipdb.com/) é um banco comunitário de denúncias de abuso por IP (brute force de SSH, spam, scan, malware), com **score de confiança** e histórico. Consulta pelo site ou API (chave grátis com limite diário).

- **Serve pra:** triagem rápida — score alto e denúncia recente = provável scanner/bot conhecido.
- **Não prova:** culpa. Denúncia é relato de terceiro, pode ser falsa, antiga ou de outro usuário do mesmo IP compartilhado. Olhe data, categoria e quantidade de denunciantes distintos.

## Shodan — o que esse host expõe pra internet

[shodan.io](https://www.shodan.io/) é um buscador de dispositivos e serviços expostos: ele varre a internet e indexa porta aberta, banner do serviço, certificado, produto e versão. Busca por IP, rede, organização, porta, certificado. Tem CLI e API (conta grátis limitada).

- **Serve pra:** ver sua própria superfície de ataque como o atacante vê — "meu IP público expõe o quê?" — e contextualizar um IP suspeito.
- **Não prova:** estado atual. É foto da última varredura deles, pode estar velha. E consultar não é invadir: usar o dado pra acessar serviço alheio sem autorização é outra história, fora daqui.

## Censys — inventário de hosts e certificados

[search.censys.io](https://search.censys.io/) faz varredura da internet parecida com o Shodan, com força em **certificados TLS** e em agrupar infraestrutura pelo certificado. Bom pra achar subdomínio esquecido e certificado vencido/errado do **seu** domínio.

- **Não prova:** idem Shodan — dado de varredura passada, e ausência no índice não significa ausência na internet.

## VirusTotal — reputação de IP, domínio, URL e arquivo

[virustotal.com](https://www.virustotal.com/) agrega dezenas de motores de antivírus e listas de reputação. Pra IP/domínio, mostra detecções, arquivos/URLs associados e histórico.

- **Serve pra:** confirmar se um IP/domínio já apareceu ligado a malware ou phishing.
- **Não prova:** 0 detecções não é atestado de limpeza (pode ser novo ou direcionado), e 1 detecção isolada pode ser falso positivo. Olhe o conjunto e a data.
- **Cuidado:** arquivo/URL que você **envia** vira público pra comunidade. Pra consultar, prefira buscar o hash/IP/domínio antes de subir qualquer coisa.

## urlscan.io — ver um site suspeito sem abrir ele

[urlscan.io](https://urlscan.io/) visita a URL num navegador isolado e guarda screenshot, redirecionamentos, requisições, domínios contatados e certificado.

- **Serve pra:** analisar link de phishing que chegou pra você ou pra um cliente, sem clicar nele na sua máquina.
- **Cuidado:** scan público fica visível pra todo mundo — não escaneie URL interna ou com token. Scan privado é recurso pago.

## whois / RDAP — de quem é o bloco de IP

Registro oficial de alocação: qual organização detém o bloco, faixa, contato de abuso. No Brasil, o registro.br mantém os dados; RDAP é o sucessor estruturado do whois.

```bash
whois 1.1.1.1
curl https://rdap.org/ip/1.1.1.1
```

- **Serve pra:** achar o responsável pelo bloco e o contato de abuso pra reportar incidente de verdade.
- **Não prova:** quem estava usando o IP naquele momento — cliente final atrás de CGNAT não aparece aqui.

## Juntando tudo no trabalho (rede/ISP)

Exemplo realista: alerta no Zabbix ou log cheio de tentativa de login vindo de um IP estranho.

1. `ipinfo <IP>` → ASN de hosting estrangeiro ou residencial local?
2. AbuseIPDB → score e denúncias recentes de brute force?
3. Shodan → é um servidor com serviço exposto ou um roteador doméstico comprometido?
4. VirusTotal → associação com malware?
5. Decisão proporcional: scanner conhecido de hosting → bloquear/rate-limit tranquilo. IP residencial/CGNAT → bloquear pode afetar cliente; prefira fail2ban/rate-limit, monitorar e, se for da sua rede, tratar como possível equipamento comprometido de cliente.

Fontes: [IPinfo CLI no GitHub](https://github.com/ipinfo/cli), [AbuseIPDB](https://www.abuseipdb.com/), [Shodan](https://www.shodan.io/), [Censys](https://search.censys.io/), [VirusTotal](https://www.virustotal.com/), [urlscan.io](https://urlscan.io/).
