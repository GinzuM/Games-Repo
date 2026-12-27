# OSINT de domínios e sites

Pra investigar um domínio que é seu, da sua empresa, ou que apareceu num phishing/log — sempre a partir de registro público.

## WHOIS / RDAP — quem registrou, quando vence

```bash
whois exemplo.com.br
curl https://rdap.org/domain/exemplo.com
```

Mostra registrador, datas de criação/expiração, servidores DNS e, quando não está protegido por privacidade, contato do titular. Domínio criado ontem imitando banco = bandeira vermelha clássica de phishing. **Não prova** identidade real: dado de cadastro pode ser falso ou estar mascarado por privacidade, o que é legítimo.

## DNS — o mapa público do domínio

```bash
dig exemplo.com A
dig exemplo.com MX
dig exemplo.com TXT
dig exemplo.com NS
```

- **A/AAAA** — pra onde o site aponta (cruze com [`ip-e-rede.md`](ip-e-rede.md)).
- **MX** — quem recebe o e-mail; **SPF/DKIM/DMARC** nos TXT dizem quem pode enviar em nome do domínio. Domínio seu sem DMARC = fácil de falsificar, corrija.
- **Não prova:** subdomínio que não aparece aqui pode existir mesmo assim (DNS não lista tudo).

## crt.sh — certificados emitidos e subdomínios esquecidos

[crt.sh](https://crt.sh/) busca nos logs públicos de Certificate Transparency: todo certificado TLS emitido aparece lá, com os nomes (SANs) dele. Buscar `%.seudominio.com` revela subdomínio que você esqueceu que existia — e que pode estar exposto ou abandonado.

- **Serve pra:** inventário da sua superfície e pra vigiar certificado emitido pra domínio parecido com o seu (phishing se preparando).
- **Não prova:** que o subdomínio está no ar hoje, nem que certificado = site legítimo. Phishing também tem certificado válido.

## DNSDumpster — foto rápida da infraestrutura

[dnsdumpster.com](https://dnsdumpster.com/) junta registros DNS, hosts e um mapa da infraestrutura do domínio numa página só. Bom pra primeira olhada; pra trabalho sério, confirme com `dig` e crt.sh, porque a base dele é foto de varredura.

## Wayback Machine — como o site era antes

[web.archive.org](https://web.archive.org/) guarda cópias históricas de páginas. Serve pra ver o que um site mostrava numa data, recuperar página sua que saiu do ar e documentar golpe que já sumiu.

- **Não prova:** tudo que existiu — só o que o robô deles capturou, e página dinâmica/login fica de fora.

## Fluxo rápido: "esse link é golpe?"

1. Não clique: jogue a URL no [urlscan.io](https://urlscan.io/) (scan público expõe a URL, mas link de golpe não é segredo seu).
2. `whois` no domínio → criado quando? Registrador conhecido?
3. crt.sh → certificado recente? Outros nomes parecidos?
4. VirusTotal no domínio/URL → detecção de phishing?
5. Confirmado golpe: avise quem recebeu, bloqueie no DNS/firewall se for sua rede e reporte ao registrador/hospedagem pelo contato de abuso do whois.
