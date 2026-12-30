# Cinco repositórios pra estudar cibersegurança — um por vez, no lab

Do carrossel do sidneyrodrigobr que o Ginzu mandou: estudar cibersegurança no GitHub com PayloadsAllTheThings, awesome-osint, SecLists, OWASP e HackTricks, **um por vez, com laboratório próprio e sempre com autorização**. Verificado no GitHub público em **2026-12-30**: os quatro repositórios existem, são públicos e estavam ativos naquele dia; OWASP não é um repositório, é uma fundação (ver abaixo).

Enquadramento da casa, red pra blue: pra cada um, **o que é, onde vaza/falha, a defesa que enxerga**. Uso só em laboratório próprio ou com autorização expressa — a regra de ouro do [`README.md`](README.md) desta seção vale pra tudo aqui. Nenhum payload, lista ou técnica deste documento é pra apontar pra sistema de terceiro.

## 1. OWASP — a fundação, não um repo

**O que é.** OWASP (Open Worldwide Application Security Project) é uma fundação sem fins lucrativos, mantida por voluntários, que publica orientação gratuita e neutra de segurança de aplicação. Não é um repositório único: são centenas de projetos. Os quatro que importam pra começar:

- **Top 10** — as dez categorias de risco web mais críticas, documento de conscientização. Leia uma vez, inteiro; é o mapa do território.
- **Cheat Sheet Series** — orientação defensiva curta e prática, um problema por folha (autenticação, validação de entrada, headers, upload...). É o que você abre **enquanto programa**.
- **Web Security Testing Guide (WSTG)** — como testar, caso a caso, com identificador por teste. É o que você abre **enquanto testa no lab**.
- **ASVS** — padrão de verificação: requisitos que a aplicação tem que cumprir, por nível. É o checklist de "o que tem que ser verdade".

**Onde vaza/falha.** O erro clássico é tratar o Top 10 como padrão completo ou selo de conformidade. Ele é conscientização; quem verifica é o ASVS, quem ensina a corrigir é a Cheat Sheet, quem ensina a testar é o WSTG. E projeto OWASP já citado neste repo: Juice Shop e WebGoat em [`labs-e-treino.md`](labs-e-treino.md), Amass e ZAP em [`pentest-ferramentas.md`](pentest-ferramentas.md) (o ZAP hoje é mantido fora da OWASP).

**A defesa que enxerga.** É a própria defesa: OWASP é o lado blue organizado. Cada categoria do Top 10 vira exercício no lab: quebrar no Juice Shop (red), ler a Cheat Sheet correspondente e corrigir o entendimento (blue).

## 2. SecLists — as listas que alimentam as ferramentas

**O que é.** [danielmiessler/SecLists](https://github.com/danielmiessler/SecLists) (MIT, ativo, ~76 mil estrelas em 2026-12-30): a coleção clássica de listas pra avaliação de segurança — usernames, senhas, caminhos de URL, padrões de dado sensível, payloads de fuzzing e mais, tudo num lugar só. Já vem no Kali em `/usr/share/seclists`.

**Onde vaza/falha.** Lista não é técnica: rodar wordlist gigante contra alvo sem entender o que cada requisição faz é barulho, não estudo — e contra terceiro sem autorização é crime, não pentest. O valor está em escolher a lista certa e pequena pro caso (a de caminhos comuns antes da de milhões de linhas).

**A defesa que enxerga.** No seu lab, rode um Gobuster/ffuf com uma lista do SecLists contra o alvo local e depois abra o log do servidor: centenas de 404 em sequência, user-agent da ferramenta, ritmo de máquina. A defesa é rate limit, WAF/regra de detecção por volume de 404, e não expor caminho administrativo com nome óbvio. Quem já viu a própria varredura no log reconhece a dos outros.

## 3. PayloadsAllTheThings — o catálogo por classe de vulnerabilidade

**O que é.** [swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) (MIT, ativo, ~84 mil estrelas em 2026-12-30): referência de payloads e bypasses organizada por classe de vulnerabilidade web — injeção, XSS, SSRF, upload, XXE, etc. É a página aberta no segundo monitor **durante** o lab, não um curso pra ler de capa a capa.

**Onde vaza/falha.** Copiar payload sem entender por que ele funciona é o caminho do script kiddie: quando o alvo filtra diferente, a pessoa trava. Cada pasta tem a explicação da classe; leia a explicação antes do payload. E payload em sistema alheio sem autorização é invasão, mesmo "só pra testar se pega".

**A defesa que enxerga.** Pra cada classe que estudar, feche o ciclo: reproduza no DVWA/Juice Shop local, veja o rastro no log e a resposta da aplicação, depois leia a Cheat Sheet da OWASP da mesma classe e entenda a correção (query parametrizada, encoding de saída, validação de tipo de arquivo...). Payload que você sabe defender é conhecimento; payload decorado é risco.

## 4. HackTricks — a enciclopédia de metodologia

**O que é.** [HackTricks-wiki/hacktricks](https://github.com/HackTricks-wiki/hacktricks) (ativo, ~13 mil estrelas em 2026-12-30; conteúdo também como wiki em hacktricks.wiki): base de conhecimento comunitária de técnicas de pentest — web, rede, Active Directory, cloud, escalação de privilégio, metodologia por serviço/porta. É onde você consulta "achei a porta X aberta no meu lab, e agora?".

**Onde vaza/falha.** É enciclopédia, não trilha: entrar sem base vira coleção de truque solto. E técnica de pós-exploração/escalação fora de lab/autorização é o crime do art. 154-A com nome bonito. Dentro do lab, é ouro.

**A defesa que enxerga.** Cada técnica do HackTricks tem um pré-requisito que a defesa pode negar: serviço exposto, credencial fraca, permissão errada, patch faltando. Estude ao contrário também: pegue a técnica, liste o que ela precisa pra funcionar e confira se o seu lab (e depois, com autorização, o ambiente de trabalho) entrega isso. Negar o pré-requisito é a defesa.

## 5. awesome-osint — o índice, com o limite defensivo da casa

**O que é.** [jivoi/awesome-osint](https://github.com/jivoi/awesome-osint) (ativo, ~32 mil estrelas em 2026-12-30; licença não padronizada detectável pelo GitHub): lista curada de ferramentas e recursos de OSINT por categoria. É índice, não ferramenta — aponta pra fora.

**Onde vaza/falha.** Aqui mora o limite mais importante deste documento: neste repertório, **OSINT é defensivo** (regra 8 do `AGENTS.md`). Nada de montar dossiê de terceiro, doxxing ou coleta de dado pessoal alheio — LGPD não some porque o dado estava público. O uso certo: auditar a **própria** exposição e a da infraestrutura que você tem autorização pra defender, cruzando com [`../osint/`](../osint/README.md) e [`osint-pessoas.md`](osint-pessoas.md), que já cobrem o catálogo online grátis por pergunta.

**A defesa que enxerga.** Rode as categorias contra você mesmo: seu username, seu domínio, seu e-mail no Have I Been Pwned. O que você achar de si, um atacante acharia — e aí você reduz a pegada antes dele.

## Ordem de estudo, um por vez

A legenda do post acerta: um por vez. Ordem sugerida pro Ginzu, que já trabalha com rede e programa web:

1. **OWASP Top 10 + Cheat Sheets** (semanas 1–2, junto do Juice Shop local): mapa e defesa primeiro, porque é o que paga no trabalho e no código dele.
2. **SecLists** (semana 3): listas pequenas, varredura no lab, log do outro lado. Ferramenta sem barulho.
3. **PayloadsAllTheThings** (semanas 4–6): uma classe por vez, sempre com a Cheat Sheet da mesma classe do lado, ciclo red→blue fechado.
4. **HackTricks** (a partir daí, como consulta permanente): metodologia por serviço conforme o lab pedir, nunca como leitura linear.
5. **awesome-osint** (quando for auditar a própria exposição): índice de consulta, limite defensivo sempre.

Regra de avanço: só passa pro próximo quando conseguir explicar o anterior sem abrir o repo — o que é, onde falha e qual defesa enxerga. Se não explica, ainda é consulta, não conhecimento.

## Fontes

- Repositórios verificados no GitHub público em 2026-12-30: swisskyrepo/PayloadsAllTheThings, danielmiessler/SecLists, jivoi/awesome-osint, HackTricks-wiki/hacktricks (dono, descrição, atividade e estrelas conferidos na data).
- OWASP: owasp.org — Top 10, Cheat Sheet Series, Web Security Testing Guide e ASVS como projetos distintos da fundação.
- Post de origem: carrossel do sidneyrodrigobr sobre estudar cibersegurança no GitHub, um por vez, laboratório próprio e autorização.
