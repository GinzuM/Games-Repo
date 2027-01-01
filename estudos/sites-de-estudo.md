# Sites de estudo — pra que serve cada um

Panorama rápido de **todos os sites de estudo do repertório**: finalidade de cada um, quando usar e o que é grátis ou pago. É o mapa pra escolher sem abrir dez abas — o detalhe (limite do grátis, idioma, nível, pegadinha) fica na página de cada área, linkada em cada grupo. Verificado nas páginas oficiais em 2026-12-29 (SadServers em 2027-01-01); preço e catálogo mudam sem aviso.

Regra que vale pra tabela inteira: **conteúdo grátis ≠ certificado grátis**, e um site por vez com exercício/projeto junto (método em [`tecnicas-de-estudo.md`](tecnicas-de-estudo.md)).

## Programação e dev — detalhe em [`programacao.md`](programacao.md)

| Site | Finalidade | Quando usar | Grátis × pago |
|---|---|---|---|
| **freeCodeCamp** | Trilha interativa no navegador + projetos, do zero ao avançado | Aprender web/programação do zero, com português parcial | 100% grátis, certificado incluso (não é credencial acadêmica) |
| **CS50 (Harvard)** | Curso universitário de computação: videoaula, problem sets, projeto final | Base de computação de verdade, ritmo de faculdade | Curso e certificado CS50 grátis; pago é só o verificado via edX |
| **Exercism** | Exercício por trilha de linguagem com mentoria humana voluntária | Praticar uma linguagem com feedback de gente | Grátis de verdade, mentoria inclusa |
| **Codewars** | Exercício curto da comunidade (kata), rank por dificuldade | Treino diário rápido, 10–20 min | Kata grátis; pago só tira anúncio/estatística |
| **LeetCode** | Banco de algoritmo/estrutura de dados focado em entrevista | Preparar entrevista técnica | Milhares de problemas grátis; Premium libera filtro por empresa e solução oficial |
| **The Odin Project** | Currículo full-stack com projeto no seu PC (Git/GitHub) | Virar dev web mão na massa, só inglês | 100% grátis, sem certificado — o diploma é o portfólio |
| **MDN Web Docs** | Referência séria de HTML/CSS/JS/Web APIs + guias | Consultar como a web funciona de verdade | Documentação grátis, sem conta, pt-BR |
| **W3Schools** | Tutorial curto + referência + editor pra testar | Resposta rápida e simples de sintaxe | Grátis com anúncio; certificado é produto à parte |
| **Roadmap.sh** | Mapa visual do que estudar por cargo/habilidade | "O que estudo agora?" sem se perder | Roadmap grátis; Pro libera IA ilimitada |
| **Kaggle Learn** | Microcurso prático em notebook: Python, pandas, SQL, ML | Entrar em dados/IA com exercício curto | 100% grátis, certificado de conclusão |

## Redes, TI e Linux — detalhe em [`redes-e-ti.md`](redes-e-ti.md)

| Site | Finalidade | Quando usar | Grátis × pago |
|---|---|---|---|
| **Cisco NetAcad / Skills for All** | Curso autoinstrucional de redes, cibersegurança, Python e TI com laboratório simulado | Base de redes com lab e badge, boa parte em português | Skills for All grátis com badge; certificação Cisco (CCNA) é prova paga à parte |
| **Professor Messer** | Videoaula completa pras certificações CompTIA A+/Network+/Security+ | Estudar pra prova CompTIA seguindo os objetivos oficiais | Vídeos grátis sem cadastro; apostila/simulado pagos, prova paga à parte |
| **NIC.br / EGI** | Capacitação de quem opera rede no Brasil: IPv6, BGP, RPKI, BCOP, governança | Operação real de ISP/AS e internet brasileira, em português | Grátis, mas turma com calendário, vaga limitada e pré-requisito |
| **Linux Foundation Training** | Treinamento oficial de Linux/open source (LFS101 introdutório) | Linux do zero com material, lab e badge | Introdutórios a US$ 0 com prazo de acesso; curso avançado e exame pagos |

## Prática em laboratório — onde a teoria vira reflexo

Aqui não é assistir aula: é **fazer**, com máquina de verdade e teste cobrando. Segurança a fundo fica em [`../seguranca/labs-e-treino.md`](../seguranca/labs-e-treino.md); esta é a visão de conjunto.

| Site | Finalidade | Quando usar | Grátis × pago |
|---|---|---|---|
| **SadServers** [sadservers.com](https://sadservers.com/) | **Servidor Linux quebrado pra diagnosticar e consertar** no terminal do navegador, com relógio e teste automático (`check.sh` confere o estado final). Trilhas Linux/Bash, web, banco, Docker, Kubernetes, Python e Hack | Depois de uma categoria dos [100 comandos](../seguranca/comandos-essenciais-lab.md): transformar comando decorado em diagnóstico sob pressão — treino de sysadmin/SRE/blue e de entrevista ao vivo. Primeiro: **"Saint John"**, fácil, 10 min, **sem cadastro** | Cenários sem cadastro e seleção grátis com conta (Hobbyist, limite diário); Pro US$ 9/mês (catálogo 150+, ilimitado, tempo dobrado), Pro+ US$ 11/mês (+ SSH direto/CLI). Inglês. Detalhe e veredito em [`../seguranca/labs-e-treino.md`](../seguranca/labs-e-treino.md) |
| **OverTheWire (Bandit)** | Wargame por SSH, nível a nível, só terminal | Ficar confortável no terminal Linux | Tudo grátis |
| **PortSwigger Web Security Academy** | Teoria + laboratório por falha web (SQLi, XSS, SSRF…) | Aprender segurança web a fundo, guiado | Tudo grátis |
| **TryHackMe** | Sala guiada de red e blue (SOC/defesa), máquina no navegador | Começo guiado em segurança, sem montar lab | Centenas de salas grátis, AttackBox com limite diário; premium libera o resto |
| **Hack The Box** | Máquina realista pra invadir em lab autorizado, menos mão dada | Passo seguinte ao guiado, máquina inteira | Tier grátis com máquina ativa rotativa; pago libera aposentadas/write-up |
| **picoCTF / CyLab** | Desafio curto de CTF: web, cripto, forense, reversa | Treino de CTF pra iniciante, fim de semana | Tudo grátis |
| **Hacker101** | Videoaula da HackerOne + CTF de falha web real | Clima de bug bounty: achar, explorar e reportar | Tudo grátis, conta HackerOne gratuita |
| **pwn.college** | Currículo universitário de baixo nível: Linux, assembly, reversa, exploração | Aprofundar com constância, dojo por dojo | Tudo grátis |
| **CyberDefenders / BTLO** | Lab de investigação blue: PCAP, memória, log, SIEM, phishing | Treinar o lado defensor com evidência de verdade | Desafio grátis com limite; Pro libera catálogo maior |
| **DVWA / Juice Shop / WebGoat** | App vulnerável de propósito pra rodar local (Docker, `127.0.0.1`) | Atacar o próprio lab e ler a correção do lado | Grátis e local; custo é sua máquina |

## Faculdade aberta e certificado — detalhe em [`faculdade-aberta.md`](faculdade-aberta.md)

| Site | Finalidade | Quando usar | Grátis × pago |
|---|---|---|---|
| **Coursera** | Curso de universidade/empresa, certificado com nome forte | Testar tema ou pagar por certificado reconhecido | Só prévia do 1º módulo na maioria; certificado pago |
| **edX** | Curso universitário (Harvard, MIT…) em modo audit | Estudar de verdade sem pagar, se inglês não for barreira | Audit grátis por tempo limitado; certificado verificado pago |
| **MIT OpenCourseWare** | Material completo de disciplina do MIT aberto | Aprofundar como biblioteca, sem precisar de papel | Tudo grátis, sem certificado nem correção |
| **Fundação Estudar / Na Prática** | Curso curto de carreira e soft skill | Currículo, processo seletivo, comunicação | Grátis com certificado digital |
| **Sebrae** | Empreendedorismo e gestão: MEI, finanças, marketing, vendas | Abrir/tocar negócio, em português | Curso marcado "Gratuito" com certificado grátis; filtre |
| **FGV** | Catálogo grande autoinstrucional com nome forte | Conteúdo em português de administração, direito, dados/IA | Grátis, mas gera **declaração de participação**, não certificado |
| **Escola Virtual Fundação Bradesco** | Curso livre de informática, Excel, IA, programação, dados | Base pra currículo com certificado em português | Grátis com certificado digital |
| **DIO** | Bootcamp de tecnologia patrocinado por empresa, com projeto | Portfólio no GitHub e processo seletivo de parceira | Bootcamp patrocinado grátis com certificado; plano pago libera ilimitado |
| **Alura** | Catálogo de formação em tecnologia em português | Só assinando; ação aberta pontual não libera catálogo | Pago (assinatura) |
| **SENAI Play** | Microcurso industrial/tecnologia/gestão | Conteúdo rápido em português | Estudar grátis; avaliação/certificado pagos |

Curso grátis de post de rede social, conferido um por um: [`cursos-gratuitos-do-post.md`](cursos-gratuitos-do-post.md) (Python EV.G/ENAP, Cibersegurança Cisco, IA generativa IBM, Inteligência Emocional Sebrae, Lógica IFRS — certificado de verdade × badge Credly) e [`nove-cursos-do-post.md`](nove-cursos-do-post.md) (IBM Data Analysis/SQL, DataCamp pago, AWS Prompt Engineering sem certificado, CS50 11 semanas, Microsoft Python fora do catálogo, Cisco Data Science badge, simulações Forage Deloitte/Siemens — só SQL e prompt entram na trilha).

## Planos e roadmaps de cibersegurança no GitHub — detalhe em [`../seguranca/repos-de-estudo-do-post.md`](../seguranca/repos-de-estudo-do-post.md)

Mapa de ordem, não conteúdo: dizem o que estudar em que sequência e linkam pra fora. Verificados em 2027-01-01. Regra da casa: **não empilhar plano em cima de plano** — a ordem que manda é a trilha do repertório; estes entram como calendário, checklist de função ou índice de link.

| Repo | Finalidade | Quando usar | Grátis × pago |
|---|---|---|---|
| **90DaysOfCyberSecurity** (farhanashrafdev) | Calendário de 90 dias em blocos: Network+, Security+, Linux, Python, tráfego, Git, ELK, nuvem, hacking, currículo | Quando faltar ritmo/hábito diário; pular bloco que já vive no trabalho | Grátis, MIT; **versão em português existe** mas resumida e sem acento, material linkado em inglês |
| **security-study-plan** (jassics) | **25 planos por função**: pentest web, AppSec, cloud, DevSecOps, blue team, rede, mobile, GRC… | Ao escolher ênfase (red/blue) e querer o checklist daquela função — um plano, não os 25 | Grátis pra ler/estudar, inglês, **sem licença declarada** (não republicar como seu) |
| **Cybersecurity-Mastery-Roadmap** (Hamed233) | README gigante do iniciante ao avançado, recurso curado por tópico + carreira | Índice de link quando um tópico específico aparecer | Grátis pra ler/estudar, inglês, **sem licença declarada**; risco de colecionar tópico sem praticar |

## Idiomas, base e método

| Site | Finalidade | Quando usar | Grátis × pago |
|---|---|---|---|
| **Duolingo** | Hábito diário de idioma em lição curta | Inglês (e outros) todo dia sem fricção | Grátis com limite/anúncio; pago tira fricção. Detalhe em [`idiomas.md`](idiomas.md) |
| **Anki** | Flashcard de repetição espaçada | Memorizar vocabulário, termo técnico e comando | Grátis no PC/Android; iOS é pago. Método em [`tecnicas-de-estudo.md`](tecnicas-de-estudo.md) |
| **Khan Academy (Brasil)** | Matemática e ciências em português, alinhada à BNCC | Reconstruir base que aparece em subnetting, porcentagem e lógica | Grátis. Detalhe em [`matematica-e-ciencias.md`](matematica-e-ciencias.md) |

## Como montar a combinação (exemplo TI/SI)

- **Base:** NetAcad (redes) + LFS101 ou 100 comandos (Linux) + Khan se a matemática travar.
- **Prática:** SadServers pro diagnóstico de servidor, OverTheWire pro terminal, PortSwigger/DVWA pra web, CyberDefenders pro blue — um por vez, na ordem de [`../seguranca/labs-e-treino.md`](../seguranca/labs-e-treino.md).
- **Papel:** badge/certificado grátis de NetAcad, EV.G, Bradesco ou DIO quando precisar mostrar; nome forte sem pagar é FGV (declaração) e edX/MIT (conteúdo).
- **Hábito:** Duolingo + Anki todo dia, Pomodoro e prática ativa segurando a rotina.

Se um site novo aparecer num post, ele entra aqui só depois de conferido na fonte oficial: finalidade, limite do grátis e onde encaixa — igual foi feito com o SadServers em 2027-01-01.
