# Erros de banco e deploy — Postgres/Supabase e Vercel

Busque pelo texto do erro (Ctrl+F). Cada entrada: **o que é**, **onde está o erro**, **causas comuns** (várias já vividas por aqui) e **tratativa** quase pronta.

Índice rápido: [Senha/DSN](#senha-ou-dsn-errada-postgres) · [RLS](#rls-negando-supabase) · [Conexão recusada](#conexão-recusada-com-o-banco) · [Pool esgotado](#pool-de-conexões-esgotado) · [Build falhou](#build-falhou-na-vercel) · [Env var](#variável-de-ambiente-faltando) · [Timeout de função](#timeout-de-função-serverless) · [Limite de uso](#limite-de-uso-estourado)

---

## Postgres / Supabase

### Senha ou DSN errada (Postgres)

- **O que é:** `password authentication failed` ou conexão que nem monta a partir da string `postgres://usuario:senha@host:5432/banco`.
- **Onde está o erro:** **credencial/DSN**.
- **Causas comuns:** senha com `@ / # ? $` quebrando a URL (o `@` da senha confunde com o `@` do host); senha trocada no painel e `.env` velho; usuário/host de outro projeto (ex.: credencial do study-lab no projeto Poke); porta errada (5432 direta vs 6543 do pooler no Supabase).
- **Tratativa:** gere senha só com letras e números (`openssl rand -hex 32`) ou codifique os símbolos em URL-encoding. Confira projeto, host e porta no painel do Supabase (Settings → Database) e copie a connection string de lá, sem digitar de cabeça.

### RLS negando (Supabase)

- **O que é:** Row Level Security bloqueando: SELECT volta lista vazia `[]` com status 200, INSERT/UPDATE volta 403 ou `new row violates row-level security policy`.
- **Onde está o erro:** **policy da tabela** — o banco está fazendo o trabalho dele.
- **Causas comuns:** RLS ligado sem policy pra operação (SELECT, INSERT, UPDATE e DELETE são policies separadas); policy exige `auth.uid()` mas a chamada vai sem login (chave anon); policy criada pra role errada (`authenticated` vs `anon`).
- **Tratativa:** no painel, Authentication/Database → Policies da tabela: confira se existe policy pra cada operação que o app faz e pra role certa. Teste logado e deslogado. Nunca "resolva" desligando RLS em tabela com dado de usuário, nem colocando `service_role` no frontend — a chave anon + policy certa é o caminho.

### Conexão recusada com o banco

- **O que é:** `ECONNREFUSED` / `could not connect to server` ao falar com Postgres.
- **Onde está o erro:** **rede/banco fora do ar/endereço errado**.
- **Causas comuns:** banco local/Docker parado; host/porta errados; projeto Supabase pausado (plano grátis pausa por inatividade); firewall/VPN bloqueando a porta 5432.
- **Tratativa:** confira se o banco está de pé (`docker compose ps` local; painel do Supabase no remoto — projeto pausado tem botão de restaurar). Teste a porta: `nc -vz host 5432`. Em rede que bloqueia 5432, o pooler na 6543 costuma passar.

### Pool de conexões esgotado

- **O que é:** `remaining connection slots are reserved` / timeout esperando conexão livre — o banco acabou as conexões simultâneas.
- **Onde está o erro:** **arquitetura de conexão**, típico de serverless: cada invocação abre conexão nova e o banco tem teto baixo.
- **Causas comuns:** função serverless conectando direto no Postgres sem pooler; polling apertado abrindo conexão sem fechar; vazamento de conexão (abre e não devolve).
- **Tratativa:** no Supabase, use a connection string do **pooler** (porta 6543, modo transaction) em ambiente serverless. Feche/devolva conexão sempre (ou use cliente HTTP do Supabase, que não segura conexão). Polling: diminua a frequência ou troque por Realtime — polling já estourou cota por aqui antes.

## Vercel / deploy

### Build falhou na Vercel

- **O que é:** deploy vermelho, "Build failed" — o erro de verdade está no log do build, não no resumo.
- **Onde está o erro:** **código ou configuração do build**.
- **Causas comuns:** erro de TypeScript/lint que local passava (versão de Node diferente); import com maiúscula diferente (Windows ignora, Linux da Vercel não); variável de ambiente usada no build e faltando; comando de build/output errados pro framework.
- **Tratativa:** abra o log completo do deploy e leia a **primeira** linha de erro, não a última. Reproduza local com a mesma versão de Node (`node -v` vs Settings → Node.js Version). Import quebrado por caixa: confira o nome real do arquivo no Git.

### Variável de ambiente faltando

- **O que é:** funciona local, quebra no deploy com `undefined`, 500 em function ou cliente sem chave.
- **Onde está o erro:** **configuração do host** — `.env` local não sobe junto (e nem deve).
- **Causas comuns:** variável criada só em Development e não em Production; nome com typo; variável pública sem prefixo (`NEXT_PUBLIC_`, `VITE_`) e o frontend não enxerga; mudou a variável e não fez redeploy.
- **Tratativa:** Vercel → Settings → Environment Variables: confira nome, valor e ambientes marcados. Mudou variável = redeploy pra valer. Chave pública/anon pode ir pro frontend com prefixo; segredo (`service_role`, token) fica sem prefixo, só no servidor.

### Timeout de função serverless

- **O que é:** function estoura o tempo limite e o cliente recebe 504/`FUNCTION_INVOCATION_TIMEOUT`.
- **Onde está o erro:** **trabalho pesado demais pra uma requisição** ou dependência lenta.
- **Causas comuns:** query lenta/sem índice; chamada a API externa lenta em sequência; cold start + processamento pesado; loop esperando algo que nunca vem.
- **Tratativa:** meça com log de timestamps onde o tempo vai. Paralelize chamadas independentes (`Promise.all`), pagine/cacheie, crie índice. Trabalho longo de verdade sai da requisição: fila/job em segundo plano e o cliente consulta o resultado depois.

### Limite de uso estourado

- **O que é:** serviço responde 429/503 ou para de funcionar porque a cota do plano acabou (bandwidth, invocações, operações de storage, banco).
- **Onde está o erro:** **plataforma/plano** — e geralmente um padrão de uso por trás.
- **Causas comuns:** polling em loop consultando banco/storage a cada segundo (já estourou cota de Blob assim num projeto de jogo por aqui); imagem/vídeo pesado servido sem compressão; bot/scanner batendo em rota pública.
- **Tratativa:** painel de uso da plataforma mostra o que estourou e quando. Ataque o padrão: polling vira tempo real (WebSocket/Realtime) ou intervalo maior com backoff; asset pesado ganha compressão/CDN. Subir de plano sem corrigir o padrão só adia o próximo estouro.
