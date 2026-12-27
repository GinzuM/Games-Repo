# OSINT — inteligência de fonte aberta, do jeito defensivo

OSINT é juntar informação que **já é pública** — registro de domínio, certificado, banner de serviço exposto, reputação de IP, vazamento já divulgado — pra entender um alvo **que você tem direito de investigar**: sua rede, seu servidor, seu domínio, seu e-mail, ou um incidente no seu trabalho.

## Regras da casa

1. **Só fonte pública e sistema próprio/autorizado.** Nada de invadir, nada de coletar dado pessoal de terceiro, nada de doxxing. Se a pergunta é "onde essa pessoa mora", a resposta não está aqui.
2. **Ferramenta não prova sozinha.** Geolocalização de IP é aproximada, reputação é denúncia de terceiros, scan é foto de um momento. Cruze duas ou três fontes antes de concluir.
3. **Anote o que viu e quando.** OSINT envelhece: IP muda de dono, certificado renova, site sai do ar. Registre data, fonte e o que a fonte realmente disse.
4. **Cuidado com o que você envia.** Subir arquivo/URL no VirusTotal ou urlscan publica aquilo pra comunidade. Não suba documento interno, link com token ou dado de cliente.
5. **Chave de API é segredo.** Vai em variável de ambiente, nunca commitada — igual ao resto do repertório.

## Como a seção se organiza

- [`ip-e-rede.md`](ip-e-rede.md) — investigar um IP suspeito: IPinfo CLI, AbuseIPDB, Shodan, Censys, VirusTotal, urlscan.io, whois/RDAP. É o arquivo do dia a dia de quem cuida de rede/ISP e lê log.
- [`dominios-e-sites.md`](dominios-e-sites.md) — investigar um domínio/site: WHOIS/RDAP, DNS, crt.sh (certificados), DNSDumpster, Wayback Machine.
- [`usuarios-e-vazamentos.md`](usuarios-e-vazamentos.md) — checar **o seu** e-mail/senha e o domínio da sua empresa em vazamentos: Have I Been Pwned e afins, com os limites éticos bem marcados.
- [`sites-e-ferramentas-online.md`](sites-e-ferramentas-online.md) — catálogo amplo de sites **online e grátis** por pergunta de partida ("tenho um IP", "tenho um domínio", "tenho uma foto", "tenho um CNPJ"...), com limite do grátis, o que cada um não prova e marcação blue × red autorizado.

## Fluxo rápido: "esse IP no log é problema?"

1. `ipinfo <IP>` — de quem é, qual ASN/provedor, país, é hosting/VPN/residencial?
2. AbuseIPDB — alguém já denunciou abuso vindo dele? Qual a confiança e a data?
3. Shodan/Censys — o que ele expõe pra internet? (porta, serviço, certificado)
4. VirusTotal — já foi associado a malware/URL maliciosa?
5. Só então decide: ignorar, monitorar, bloquear no firewall, abrir chamado. Bloquear IP de provedor grande/CGNAT pode derrubar cliente inocente junto — veja o aviso em [`ip-e-rede.md`](ip-e-rede.md).
