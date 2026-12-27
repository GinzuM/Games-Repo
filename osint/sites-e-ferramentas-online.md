# OSINT online e grátis — repertório por pergunta

Catálogo de sites que funcionam **no navegador, sem instalar e sem pagar** (plano grátis com limite entra, com o limite dito). Verificado em 27/12/2026; limite muda, confira na página antes de depender.

**Legenda:** **[Blue]** defesa, investigação, monitoramento. **[Red autorizado]** reconhecimento só em lab próprio ou escopo/empresa com autorização expressa — sem autorização escrita, não é red team, é invasão. "Limpo/sem resultado" nunca prova segurança: pode ser novo, direcionado, cloaked ou ainda não indexado. Antes de enviar arquivo, busque pelo **hash**; nunca suba documento interno, credencial ou dado de cliente em serviço público. Antes de colar URL, tire token e parâmetro pessoal.

## Não sei por onde começar

| Site | Pra que serve | Limite do grátis | Não prova |
|---|---|---|---|
| [OSINT Framework](https://osintframework.com) [Blue] [Red autorizado] | Árvore de links por dado inicial: username, e-mail, domínio, IP, transporte, arquivos. Marcadores `(T)` instala, `(D)` dork, `(R)` cadastro | Diretório grátis; ferramenta ligada pode cobrar ou estar fora | Listado ≠ seguro ou confiável |
| [Bellingcat Toolkit](https://bellingcat.gitbook.io/toolkit) [Blue] [Red autorizado] | Diretório curado com custo e limitação: mapa/satélite, imagem, rede social, transporte, empresa | Grátis, sem conta; é documentação | Inclusão não é endosso |
| [IntelTechniques Tools](https://inteltechniques.com/tools/) [Blue] [Red autorizado] | Formulários que montam busca pública por e-mail, username, domínio, IP, documento | Grátis; botão quebra quando plataforma muda | Não valida se resultado é da pessoa/empresa certa |

## Tenho um IP

| Site | Pra que serve | Limite | Não prova |
|---|---|---|---|
| [HE BGP Toolkit](https://bgp.he.net/) [Blue] [Red autorizado] | IP → prefixo, ASN de origem, peers, IXP, whois/IRR, looking glass | Sem conta | Quem usa atrás de NAT/CGNAT |
| [RIPEstat](https://stat.ripe.net) [Blue] [Red autorizado] | Titular, contato de abuse, whois de todos os RIRs (incl. LACNIC), histórico BGP, RPKI, blocklist | Sem conta; API pública não comercial | Propriedade atual do host |
| [bgp.tools](https://bgp.tools/) [Blue] [Red autorizado] | Origem, upstream, RPKI e tag de tipo de rede (hosting × ISP residencial) | Consulta web sem conta; monitoramento é pago | Tag é inferência, não veredito |
| [Team Cymru IP-to-ASN](https://www.team-cymru.com/ip-asn-mapping) [Blue] | IP → ASN/prefixo via whois ou DNS TXT, inclusive em lote pra enriquecer log | Público; lote tem modo bulk próprio | País é do registro, não do uso |
| [GreyNoise Visualizer](https://viz.greynoise.io) [Blue] | O IP está escaneando a internet? Malicioso/suspeito/benigno conhecido | Conta grátis: 50 buscas/semana, histórico 2–10 dias | Fora da base ≠ limpo |
| [Talos Reputation](https://talosintelligence.com/reputation_center/lookup) [Blue] | Reputação web/e-mail de IP, domínio, URL como a Cisco vê | Consulta pública | Neutro ≠ seguro; CDN mistura reputação |
| [Spamhaus Checker](https://check.spamhaus.org) [Blue] | IP/domínio/ASN nas listas Spamhaus e caminho de remoção | Grátis, sem conta | Fora da lista não garante entrega |
| [proxycheck.io](https://proxycheck.io) [Blue] | Parece proxy/VPN/Tor/hosting? Risco e operador | 100/dia sem chave, 1.000/dia com chave grátis | Intenção do usuário |
| [IP2Location.io](https://www.ip2location.io) [Blue] | Geo, ASN e `is_proxy` | 1.000/dia sem chave, 50.000/mês com chave grátis; VPN/datacenter é pago | Ausência de VPN |
| [ip-api.com](https://ip-api.com/docs/api:json) [Blue] | Geo, ISP, ASN, proxy/VPN/Tor/mobile em JSON | 45 req/min, só HTTP e não comercial | Geo exata; proxy ≠ malicioso |
| [HackerTarget Reverse IP](https://hackertarget.com/reverse-ip-lookup/) [Blue] [Red autorizado] | Hostnames que apontam pro IP ou /24 | 20 consultas/dia, 50 resultados | Co-hospedagem atual; CDN vira ruído |
| [ViewDNS.info](https://viewdns.info) [Blue] [Red autorizado] | Reverse IP/whois/NS/MX, histórico de IP do domínio | Web grátis; API paga após teste | Vínculo real entre domínios |

Fluxo: HE/bgp.tools (de quem é) → GreyNoise (escaneia?) → Talos/Spamhaus (reputação) → proxycheck (VPN?). IPinfo/AbuseIPDB/Shodan/Censys estão em [`ip-e-rede.md`](ip-e-rede.md).

## Tenho um ASN ou prefixo

| Site | Pra que serve | Limite | Não prova |
|---|---|---|---|
| [PeeringDB](https://www.peeringdb.com/) [Blue] [Red autorizado] | Cadastro da rede: política de peering, AS-SET, presença em IXP (incl. IX.br), contato NOC/abuse | Leitura sem conta | Presença real agora; é autodeclarado |
| [IRR Explorer](https://irrexplorer.nlnog.net) [Blue] | BGP observado × IRR × RPKI/ROA, divergências apontadas | Aberto, sem conta | Divergência pode ser registro velho de terceiro |
| [RouteViews LG](https://lg.routeviews.org/) [Blue] | Tabela BGP vista por coletores no mundo: AS-PATH, visibilidade, hijack | Público, com rate limit | Caminho real do tráfego |
| [NLNOG Ring LG](https://lg.ring.nlnog.net/) [Blue] | Segundo olhar de looking glass, forte na Europa | Interface pública | Visão global completa |
| [Cloudflare Radar](https://radar.cloudflare.com) [Blue] | Tráfego por ASN/país, hijack/leak detectado, anomalia | Web pública; API com conta grátis | Detecção é heurística, não prova desvio |
| [IODA](https://ioda.live) [Blue] | Queda de conectividade por país/região/AS quase em tempo real | Dashboard público | Causa da queda |
| [Internet Health Report](https://www.ihr.live) [Blue] | Dependência de AS, roteamento, DNS, séries temporais | Público | Dependência inferida ≠ contrato |

## Tenho um domínio

| Site | Pra que serve | Limite | Não prova |
|---|---|---|---|
| [Registro.br Whois](https://registro.br/tecnologia/ferramentas/whois) [Blue] [Red autorizado] | Fonte oficial .br: titular, datas, DNS, DNSSEC; também IP/CIDR/ASN brasileiro | Sem cadastro, anti-abuso | Onde o site está hospedado |
| [ICANN Lookup](https://lookup.icann.org) [Blue] [Red autorizado] | RDAP de domínio/IP/ASN: criação, expiração, registrar, NS | Público | Dono real; dado vem redigido |
| [Google Dig](https://toolbox.googleapps.com/apps/dig/) [Blue] [Red autorizado] | Registro DNS como o resolver do Google vê, com TTL | Sem login | O que outros resolvers veem |
| [DNSChecker](https://dnschecker.org/) [Blue] [Red autorizado] | Propagação em resolvers pelo mundo | Sem conta, com anúncio | Correção no autoritativo |
| [IntoDNS](https://intodns.com/) [Blue] | Relatório de saúde DNS + e-mail num domínio | Sem conta, 1 por relatório | Estado contínuo |
| [Zonemaster](https://zonemaster.net) [Blue] | Delegação e DNSSEC a fundo, teste antes de publicar NS | Público, open source | Saúde de site/e-mail |
| [DNSViz](https://dnsviz.net/) [Blue] | Grafo da cadeia DNSSEC, onde a confiança quebra | Aberto; em manutenção | Que usuário valida DNSSEC |
| [check-host.net](https://check-host.net) [Blue] [Red autorizado] | Ping/HTTP/TCP/DNS de nós em vários países: caiu pra todos ou só pra mim? | Sem conta; relatório é público | Experiência do usuário final |
| [MXToolbox](https://mxtoolbox.com) [Blue] | MX/SPF/DKIM/DMARC, blacklist em 100+ listas, cabeçalho | Consulta web sem conta; monitoramento limitado | Entregabilidade real |
| [internet.nl](https://en.internet.nl) [Blue] | Nota de padrões: IPv6, DNSSEC, HTTPS, RPKI; e-mail SPF/DKIM/DMARC/DANE | Sem conta | Segurança geral da aplicação |

## Quero subdomínio, certificado e TLS

| Site | Pra que serve | Limite | Não prova |
|---|---|---|---|
| [Cert Spotter API](https://api.certspotter.com/v1/issuances?domain=example.com&include_subdomains=true&expand=dns_names) [Blue] [Red autorizado] | Certificado não expirado de domínio/subdomínio via CT, em JSON; alternativa ao crt.sh fora do ar | Sem chave: 100 hostname/hora, 10 domínio/hora | Host existe hoje |
| [crt.name](https://crt.name) [Blue] [Red autorizado] | Índice de subdomínio com primeira aparição | API 100 req/dia por IP | Nome ainda resolve |
| [SSL Labs](https://www.ssllabs.com/ssltest/) [Blue] [Red autorizado] | Nota TLS A+–F, cadeia, protocolo, cifra, vulnerabilidade conhecida | Sem conta; 1–2 min por IP | Segurança da aplicação; atrás de CDN testa a borda |
| [MDN Observatory](https://developer.mozilla.org/en-US/observatory) [Blue] [Red autorizado] | Nota de header de segurança HTTP com correção sugerida | Sem conta; histórico público | Ausência de SQLi/XSS |

crt.sh e DNSDumpster estão em [`dominios-e-sites.md`](dominios-e-sites.md). Certificado emitido não prova host ativo nem dentro do escopo.

## Tenho um link suspeito

Ordem: expandir encurtador → Safe Browsing/PhishTank → reputação → idade do domínio → sandbox só se precisar e sem dado sensível.

| Site | Pra que serve | Limite | Não prova |
|---|---|---|---|
| [CheckShortURL](https://checkshorturl.com) [Blue] | Expandir encurtador e ver destino sem clicar | ~120 req/dia, sem cadastro | Destino seguro; redirect muda |
| [Safe Browsing Transparency](https://transparencyreport.google.com/safe-browsing/search) [Blue] | Google classifica como malware/phishing? | Público, 1 por vez | Site confiável |
| [PhishTank](https://www.phishtank.org) [Blue] | Base comunitária de URL de phishing (Cisco Talos) | Consulta grátis; cadastro novo estava desativado em dez/2026 | Ausência = seguro |
| [OpenPhish Feed](https://openphish.com/feed.txt) [Blue] | Lista de URL de phishing ativa pra comparar | ~300 URL, atualiza ~12h; uso pessoal/pesquisa | Cobertura completa |
| [Sucuri SiteCheck](https://sitecheck.sucuri.net) [Blue] [Red autorizado] | Scan externo: malware visível, blacklist, CMS velho | Scan remoto grátis | Servidor limpo; só vê navegador |

## Tenho um e-mail suspeito

| Site | Pra que serve | Limite | Não prova |
|---|---|---|---|
| [Google Messageheader](https://toolbox.googleapps.com/apps/messageheader/) [Blue] | Ler cabeçalho: saltos, atraso, SPF/DKIM/DMARC | Grátis | Autoria; autenticação ≠ honestidade |
| [MXToolbox EmailHeaders](https://mxtoolbox.com/EmailHeaders.aspx) [Blue] | Cabeçalho + blacklist de domínio/IP | Consulta individual grátis | E-mail legítimo |

Cabeçalho pode conter IP/e-mail interno: cole só o necessário, conforme política da empresa.

## Tenho um arquivo suspeito ou um hash

Hash primeiro. Sandbox público só com amostra descartável: submissão gratuita é compartilhada/publicável.

| Site | Pra que serve | Limite | Não prova |
|---|---|---|---|
| [MetaDefender Cloud](https://metadefender.com) [Blue] | Arquivo/URL/IP/domínio/hash em 20+ engines | Sem conta ~30 scan/dia; conta grátis ~150/dia; arquivo até 750 MB | Arquivo limpo |
| [Jotti](https://virusscan.jotti.org) [Blue] | Segunda opinião multiantivírus | 5 arquivos, 250 MB cada; compartilha com antivírus | Proteção total |
| [Hybrid Analysis](https://hybrid-analysis.com) [Blue] [Red autorizado] | Busca por hash/IOC e detonação com comportamento e rede | Comunitário grátis, upload até 250 MB, cota mensal | Sem comportamento = seguro; malware detecta sandbox |
| [ANY.RUN Community](https://any.run) [Blue] [Red autorizado] | Sandbox interativo no navegador | Grátis público, 60s de VM, arquivo até 16 MB | Nada em 60s ≠ seguro |
| [Joe Sandbox Basic](https://www.joesecurity.org/products/joe-sandbox-cloud) [Blue] [Red autorizado] | Análise profunda com IOC e screenshot | 10 análises/dia, upload até 100 MB, resultado público | Veredito absoluto |

VirusTotal e urlscan estão em [`ip-e-rede.md`](ip-e-rede.md).

## Tenho uma foto

Comece por ferramenta que roda local no navegador. Foto de rede social perde EXIF e é recomprimida.

| Site | Pra que serve | Limite | Não prova |
|---|---|---|---|
| [exif.tools](https://exif.tools) [Blue] [Red autorizado] | EXIF/XMP/IPTC, GPS, câmera, data, hash; local no navegador | Grátis, sem conta | Local/data reais; metadado é editável |
| [Forensically](https://29a.ch/photo-forensics/) [Blue] | ELA, clone, ruído, metadado, C2PA; imagem fica no computador | Grátis, sem conta | Foto verdadeira; ELA é hipótese |
| [FotoForensics](https://fotoforensics.com) [Blue] | ELA e metadado com tutorial bom | Pessoal grátis, até 10 MB; **sem privacidade**, só imagem já pública | Edição/autenticidade sozinho |
| [TinEye](https://tineye.com) [Blue] [Red autorizado] | Cópia exata/recortada, ordenada por aparição | Não comercial: 100 buscas/dia, 300/semana | Primeira publicação real |
| [Google Lens](https://lens.google.com) [Blue] [Red autorizado] | Objeto, texto, lugar, semelhante | Grátis | Identidade ou origem |
| [Yandex Images](https://yandex.com/images) [Blue] [Red autorizado] | Busca reversa forte, acha o que outros não acham | Grátis; upload vai pra servidor Yandex | Origem/autoria |
| [Bing Visual Search](https://www.bing.com/images) [Blue] [Red autorizado] | Semelhante, página com a imagem, objeto | Grátis no navegador | Correspondência exata |
| [SunCalc](https://www.suncalc.org) [Blue] [Red autorizado] | Sol, sombra, nascer/pôr por lugar+data+hora | Grátis, sem conta | Local sozinho |
| [Mapillary](https://www.mapillary.com) [Blue] [Red autorizado] | Imagem de rua colaborativa onde Street View falta | Explorar grátis | Cobertura/atualidade |

Busca facial tipo PimEyes fica fora: risco de doxxing e geralmente pago. Foto serve pra origem, objeto e lugar público, não pra identificar pessoa.

## Tenho uma localização / quero mapa e satélite

| Site | Pra que serve | Limite | Não prova |
|---|---|---|---|
| [OpenStreetMap](https://www.openstreetmap.org) [Blue] [Red autorizado] | Mapa aberto: rua, prédio, trilha, POI | Navegar sem conta | Existência atual |
| [Overpass Turbo](https://overpass-turbo.eu) [Blue] [Red autorizado] | Consultar OSM por combinação de elemento pra gerar candidato de geolocalização | Grátis; consulta exige prática | Que a foto foi tirada ali |
| [Wikimapia](https://www.wikimapia.org) [Blue] | Anotação colaborativa de lugar, muita histórica | Grátis; qualidade irregular | Cadastro oficial |
| [NASA Worldview](https://worldview.earthdata.nasa.gov) [Blue] | Satélite diário: fumaça, fogo, tempestade, comparação temporal | Grátis sem conta; resolução baixa | Não ver ≠ não aconteceu |
| [Copernicus Browser](https://browser.dataspace.copernicus.eu) [Blue] | Sentinel-1/2 por área e data: obra, queimada, enchente | Grátis; download pode pedir login grátis | Causa do evento |

## Quero acompanhar avião ou navio público

| Site | Pra que serve | Limite | Não prova |
|---|---|---|---|
| [Flightradar24](https://www.flightradar24.com) [Blue] | Voo ao vivo, rota, altitude, playback recente | Grátis com anúncio; histórico ~7 dias | Não aparecer ≠ não voou |
| [ADS-B Exchange](https://globe.adsbexchange.com/) [Blue] | ADS-B comunitário sem filtrar tráfego recebido | Mapa grátis com anúncio | Missão ou passageiro |
| [MarineTraffic](https://www.marinetraffic.com) [Blue] | Posição AIS de navio, porto, rumo | Grátis costeiro, 5 navios, ~1 dia de trilha | Destino/ETA declarados |

## Tenho um username

| Site | Pra que serve | Limite | Não prova |
|---|---|---|---|
| [WhatsMyName](https://whatsmyname.app) [Blue] [Red autorizado] | Username parece existir em centenas de sites públicos, com link pra conferir | Grátis; projeto original encerrado em nov/2026, lista congelada | Mesmo username ≠ mesma pessoa |

Uso seguro: auditar o próprio handle e conta oficial da empresa. Conferir cada perfil na mão e parar em conteúdo privado.

## Tenho um e-mail / vazamento

| Site | Pra que serve | Limite | Não prova |
|---|---|---|---|
| [Intelligence X](https://intelx.io/) [Blue] [Red autorizado] | Busca por e-mail/domínio/IP/URL em paste, documento e vazamento indexado | Conta grátis ~50 buscas/dia, prévia limitada | Dado autêntico ou atual; não baixar dado de terceiro |

Have I Been Pwned está em [`usuarios-e-vazamentos.md`](usuarios-e-vazamentos.md), só pro seu e-mail/domínio.

## Tenho um CNPJ / quero verificar empresa

Base aberta oficial da Receita servida por projeto comunitário; consulta só por número, sem busca por nome grátis confiável.

| Site | Pra que serve | Limite | Não prova |
|---|---|---|---|
| [BrasilAPI CNPJ](https://brasilapi.com.br/api/cnpj/v1/{cnpj}) [Blue] [Red autorizado] | Razão social, situação, CNAE, abertura, endereço cadastral | Grátis sem chave; base mensal pode atrasar | Empresa idônea ou site oficial |
| [Minha Receita](https://minhareceita.org/{cnpj}) [Blue] [Red autorizado] | Mesma base em API aberta | Grátis, sem SLA | Cadastro atualizado |
| [ReceitaWS](https://receitaws.com.br/v1/cnpj/{cnpj}) [Blue] | Consulta JSON de CNPJ | Grátis ~3 req/min | Reputação ou legitimidade da oferta |

## Quero histórico de site / salvar página

| Site | Pra que serve | Limite | Não prova |
|---|---|---|---|
| [Arquivo.pt](https://arquivo.pt) [Blue] [Red autorizado] | Arquivo web português desde 1996, busca por URL/texto/imagem | Grátis; página recente pode ter embargo | Não ter captura ≠ nunca existiu |
| [archive.today](https://archive.today) [Blue] | Segunda cópia de página, inclusive com JavaScript | Grátis; só o que alguém salvou | **Prova única não**: relatos de captura alterada em 2026, corrobore |
| [Common Crawl](https://index.commoncrawl.org) [Blue] [Red autorizado] | Índice de crawl mensal gigante por URL/domínio | Grátis; busca por endereço, não palavra-chave | Página era pública pra todos |

Wayback Machine está em [`dominios-e-sites.md`](dominios-e-sites.md).

## Tenho texto codificado, hash ou dado estranho

| Site | Pra que serve | Limite | Não prova |
|---|---|---|---|
| [CyberChef](https://gchq.github.io/CyberChef) [Blue] [Red autorizado] | Base64/hex/URL, XOR, hash, parsing, receita encadeada; local no navegador | Grátis, sem conta | Saída legível ≠ codificação original; hash não decodifica |
| [DorkSearch](https://dorksearch.com/) [Blue] [Red autorizado] | Biblioteca e construtor de dork: `site:`, `filetype:`, `inurl:` | Básico grátis | Indexado ≠ devia estar público; achou exposição, é incidente |

## Descartados (não são grátis confiável)

- **SecurityTrails** — sem plano grátis oficial; Professional US$ 500/mês. Use ViewDNS/HackerTarget/CT.
- **DeHashed** — busca em registro é paga; só checagem rápida/monitoramento limitado grátis.
- **ipapi.com (APILayer)** — ~100 consultas grátis com cadastro; não confundir com ipapi.co, cujo trial também é curto (~100/dia por tempo limitado), não conte pra produção.
- **Jeffrey's Exif Viewer** — fora do ar (410 Gone). Use exif.tools/Forensically.
- **Entrust CT, Meta CT Monitoring, Google Transparency busca de certificado** — mortos/descontinuados. Use Cert Spotter/crt.name/crt.sh.
- **Sentinel Hub EO Browser** — aposentado em 2026; use Copernicus Browser.

## Fluxo blue × red autorizado

- **Blue:** IP suspeito → HE/GreyNoise/Talos; superfície própria → crt.name + Cert Spotter + SSL Labs; link → Safe Browsing/PhishTank/urlscan; exposição → HIBP/IntelX; fornecedor → BrasilAPI.
- **Red autorizado:** planejar com OSINT Framework/IntelTechniques, inventário passivo com CT/Common Crawl/urlscan, dork só no domínio do escopo, CyberChef no artefato do lab. Passo ativo (scan, submissão, conexão ao alvo) só com autorização e escopo escritos.
- **Registro:** guarde URL consultada, data/hora, consulta exata e resultado. Reputação e índice mudam; "não encontrado hoje" não é prova permanente.
