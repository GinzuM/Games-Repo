# Códigos HTTP — o que é, onde está o erro e como resolver

Busque pelo número (Ctrl+F). Cada entrada: **o que é**, **onde está o erro**, **causas comuns** nos projetos daqui (Vercel, Supabase, `fetch`, CORS, Pix, APIs) e **tratativa** quase pronta.

Índice rápido: [200](#200--ok) · [201](#201--created-criado) · [204](#204--no-content-sem-conteúdo) · [301](#301--moved-permanently-mudou-pra-sempre) · [302](#302--found-redirecionamento-temporário) · [304](#304--not-modified-não-mudou) · [307](#307--temporary-redirect) · [308](#308--permanent-redirect) · [400](#400--bad-request-pedido-inválido) · [401](#401--unauthorized-não-autenticado) · [403](#403--forbidden-proibido) · [404](#404--not-found-não-encontrado) · [405](#405--method-not-allowed-método-não-permitido) · [408](#408--request-timeout) · [409](#409--conflict-conflito) · [410](#410--gone-sumiu-pra-sempre) · [413](#413--payload-too-large-grande-demais) · [415](#415--unsupported-media-type) · [418](#418--im-a-teapot-sou-um-bule-de-chá-) · [422](#422--unprocessable-entity) · [429](#429--too-many-requests-muitas-requisições) · [500](#500--internal-server-error) · [501](#501--not-implemented) · [502](#502--bad-gateway) · [503](#503--service-unavailable) · [504](#504--gateway-timeout)

---

## 2xx e 3xx que confundem

### 200 — OK

- **O que é:** deu certo. Mas "certo" é só o transporte: a API pode devolver 200 com `{ "error": "..." }` no corpo.
- **Onde está o erro:** se algo falhou com 200, está no **corpo da resposta** ou na sua leitura dele.
- **Causas comuns:** Supabase/PostgREST devolvendo lista vazia `[]` (consulta válida, zero linhas — RLS pode estar filtrando tudo); API de Pix retornando status `PENDING` dentro de um 200.
- **Tratativa:** sempre leia o corpo antes de comemorar. `const data = await res.json(); console.log(data)` e confira campos de status/erro. Lista vazia inesperada no Supabase = suspeite de RLS antes de suspeitar da query.

### 201 — Created (criado)

- **O que é:** criou o recurso (POST que insere). Sucesso, não erro.
- **Onde está o erro:** em lugar nenhum; confunde quem só aceita 200 no código.
- **Tratativa:** trate sucesso como faixa, não número exato: `if (res.ok) { ... }` cobre 200–299.

### 204 — No Content (sem conteúdo)

- **O que é:** deu certo e não há corpo de resposta (DELETE e UPDATE costumam devolver 204).
- **Onde está o erro:** no seu código, se ele tentar `res.json()` num 204 — vai explodir com "Unexpected end of JSON input".
- **Tratativa:**

```js
const text = await res.text();
const data = text ? JSON.parse(text) : null;
```

### 301 — Moved Permanently (mudou pra sempre)

- **O que é:** o endereço mudou de forma definitiva; navegador e buscador atualizam o favorito.
- **Onde está o erro:** em lugar nenhum, mas pode quebrar API: `fetch` segue o redirect e um POST pode virar GET no caminho (perdendo o corpo).
- **Causas comuns:** domínio sem `www` redirecionando pro com `www` (ou o contrário) na Vercel; URL antiga de API.
- **Tratativa:** chame direto a URL final. Confira em DevTools → Network a cadeia de redirects e corrija a URL no código/configuração.

### 302 — Found (redirecionamento temporário)

- **O que é:** "vai pra outro endereço por enquanto". Login que manda pra página de autenticação costuma ser 302.
- **Onde está o erro:** se você esperava JSON e recebeu HTML de login, o erro é **auth**: a sessão caiu ou o cookie não foi junto.
- **Causas comuns:** `fetch` sem `credentials: 'include'` em API que usa cookie; sessão do Supabase expirada.
- **Tratativa:** veja pra onde o `Location` aponta. Se é login, renove a sessão/token antes de repetir a chamada.

### 304 — Not Modified (não mudou)

- **O que é:** o navegador perguntou "mudou desde a última vez?" e o servidor disse "não, usa seu cache". Sucesso disfarçado.
- **Onde está o erro:** em lugar nenhum — mas explica "atualizei o site e continua velho": é cache.
- **Tratativa:** pra testar, hard reload (Ctrl+Shift+R) ou DevTools → Network → "Disable cache". Em produção, arquivo com hash no nome (build do Vite/Next já faz) resolve.

### 307 — Temporary Redirect

- **O que é:** igual ao 302, mas **preserva o método e o corpo**: POST continua POST.
- **Onde está o erro:** em lugar nenhum; é o redirect "correto" pra API.
- **Causas comuns:** Vercel redirecionando HTTP→HTTPS ou domínio; Next.js com `redirects` configurado.
- **Tratativa:** se aparece toda hora, aponte o cliente direto pra URL final e economize uma viagem.

### 308 — Permanent Redirect

- **O que é:** 301 que preserva método e corpo. Mudança definitiva, POST continua POST.
- **Tratativa:** atualize a URL no código; o navegador vai cachear esse redirect com força, então teste em aba anônima depois de corrigir.

---

## 4xx — o pedido está errado (cliente)

### 400 — Bad Request (pedido inválido)

- **O que é:** o servidor não entendeu ou recusou o pedido: JSON malformado, campo faltando, tipo errado.
- **Onde está o erro:** **cliente** — o que você mandou.
- **Causas comuns:** `JSON.stringify` esquecido ou duplicado; campo obrigatório faltando; no Supabase, filtro com sintaxe errada; em Pix, valor formatado errado (`"10,00"` em vez de `10.00`) ou chave inválida.
- **Tratativa:** leia o corpo da resposta — quase toda API diz qual campo deu problema. Compare com a documentação/exemplo. Logue exatamente o que foi enviado:

```js
console.log(JSON.stringify(payload, null, 2));
```

### 401 — Unauthorized (não autenticado)

- **O que é:** "quem é você?" — falta login/token, ou o token é inválido/expirado. Apesar do nome, é autenticação, não permissão.
- **Onde está o erro:** **auth/cliente**.
- **Causas comuns:** header `Authorization: Bearer <token>` faltando ou com token velho; chave anon do Supabase errada ou de outro projeto (ex.: chave do study-lab no projeto Poke); sessão expirada sem refresh.
- **Tratativa:** confira se o token existe, se é do projeto certo e se não expirou. No Supabase, `supabase.auth.getSession()` antes da chamada; se `null`, é login que falta, não bug da query.

### 403 — Forbidden (proibido)

- **O que é:** "sei quem você é, mas você não pode". Autenticado, sem permissão.
- **Onde está o erro:** **auth/permissão** (ou proteção anti-bot).
- **Causas comuns:** RLS do Supabase bloqueando insert/update; tentar usar chave anon onde precisa de permissão maior; Vercel/Cloudflare barrando por região, bot ou rate limit de borda; CORS na verdade é outra coisa (ver `rede-e-navegador.md`).
- **Tratativa:** no Supabase, revise a policy da tabela pra operação (SELECT/INSERT/UPDATE/DELETE são policies separadas). Nunca "resolva" 403 colocando `service_role` no frontend — isso troca um erro por um vazamento.

### 404 — Not Found (não encontrado)

- **O que é:** o endereço ou o recurso não existe (ou o servidor finge que não existe pra não vazar informação).
- **Onde está o erro:** **cliente** (URL errada) ou **deploy** (arquivo/rota não subiu).
- **Causas comuns:** typo na rota; na Vercel, SPA sem rewrite — recarregar em `/jogo` dá 404 porque só existe `index.html`; projeto/repo apagado ou renomeado; ID de registro inexistente na API.
- **Tratativa:** confira a URL letra por letra e se o deploy mais recente está no ar. SPA na Vercel precisa de rewrite pra `index.html`:

```json
{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }
```

### 405 — Method Not Allowed (método não permitido)

- **O que é:** a rota existe, mas não aceita esse método (ex.: POST numa rota só de GET).
- **Onde está o erro:** **cliente** ou rota mal definida no servidor.
- **Causas comuns:** serverless function na Vercel que só trata GET recebendo POST; chamar `fetch` sem `method` (vira GET) numa rota de criação.
- **Tratativa:** confira o método dos dois lados. Na function, responda explicitamente:

```js
if (req.method !== 'POST') return res.status(405).json({ error: 'Use POST' });
```

### 408 — Request Timeout

- **O que é:** o servidor cansou de esperar você terminar de mandar o pedido.
- **Onde está o erro:** **rede/cliente lento** (upload travado, conexão ruim).
- **Tratativa:** tente de novo; se for upload, diminua o arquivo ou mande em partes. Persistindo, teste em outra rede pra separar problema local de problema do servidor.

### 409 — Conflict (conflito)

- **O que é:** o pedido briga com o estado atual: registro duplicado, versão desatualizada.
- **Onde está o erro:** **dados/cliente** — não é falha do servidor, é regra de negócio.
- **Causas comuns:** insert com e-mail/username que já existe (unique constraint no Supabase/Postgres); salvar por cima de edição mais nova; criar cobrança Pix com `txid` repetido.
- **Tratativa:** trate como fluxo normal, não como exceção: mostre "já existe" pro usuário ou faça upsert quando fizer sentido:

```js
await supabase.from('perfis').upsert({ id, nome }, { onConflict: 'id' });
```

### 410 — Gone (sumiu pra sempre)

- **O que é:** existia, foi removido de propósito e não volta. É o 404 definitivo.
- **Onde está o erro:** **cliente/link velho**.
- **Tratativa:** atualize o link/integração; não adianta retry. Se é seu, considere deixar redirect (301) em vez de 410 pra não quebrar quem salvou.

### 413 — Payload Too Large (grande demais)

- **O que é:** o corpo do pedido passou do limite do servidor.
- **Onde está o erro:** **cliente** (arquivo/corpo gigante) ou limite da plataforma.
- **Causas comuns:** upload de imagem/vídeo sem compressão; na Vercel, body de serverless function tem limite (~4,5 MB); base64 de arquivo dentro de JSON infla tudo em ~33%.
- **Tratativa:** comprima/redimensione antes de enviar; arquivo grande vai direto pro storage (Supabase Storage) com URL assinada, não pelo corpo da function.

### 415 — Unsupported Media Type

- **O que é:** o servidor não aceita esse formato de conteúdo.
- **Onde está o erro:** **cliente** — header `Content-Type` errado ou ausente.
- **Causas comuns:** mandar JSON sem `'Content-Type': 'application/json'`; mandar `FormData` com Content-Type manual (quebra o boundary).
- **Tratativa:**

```js
fetch(url, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(payload),
});
```

Com `FormData`, **não** defina Content-Type: o navegador põe o certo sozinho.

### 418 — I'm a teapot (sou um bule de chá) 🫖

- **O que é:** a piada mais famosa da internet, e é oficial. Em 1998, a RFC 2324 definiu o **HTCPCP** (Hyper Text Coffee Pot Control Protocol), um protocolo de brincadeira pra controlar cafeteira via HTTP. Nele, se você pedir café pra um **bule de chá**, ele responde **418 I'm a teapot**: "sou um bule, não faço café". A piada pegou tanto que o código ficou reservado pra sempre — tentaram reaproveitar o 418 pra outra coisa em 2017 e a comunidade defendeu o bule. Google, GitHub e vários sites têm páginas 418 escondidas como easter egg.
- **Onde está o erro:** em lugar nenhum. Quem responde 418 está fazendo graça de propósito.
- **Causas comuns:** easter egg, honeypot (rota isca pra bot/scanner), ou desenvolvedor recusando um pedido absurdo com humor.
- **Ideias de uso real nos projetos do Ginzu:**
  - **Easter egg:** rota secreta `/cafe` ou botão escondido que responde 418 com um bule pixel-art. Quem achar, achou.
  - **Honeypot:** rota que nenhum usuário legítimo chama (`/wp-admin`, `/.env`): responde 418, registra o IP e ignora. Bot se denuncia sozinho.
  - **Recusa bem-humorada:** pedir algo impossível no jogo (comprar item que não existe, café pro bule) retorna 418 com mensagem engraçada em vez de erro seco.

```js
// serverless / Express
if (req.url === '/cafe') {
  return res.status(418).json({ error: "I'm a teapot", dica: 'Aqui só sai chá.' });
}
```

- **Tratativa:** se você **recebeu** 418 de uma API de verdade, leia o corpo: provavelmente é bloqueio disfarçado de piada (alguns serviços usam 418 pra barrar bot). Se foi você que mandou, parabéns, cultura.

### 422 — Unprocessable Entity

- **O que é:** o pedido está bem formado, mas o conteúdo não passa na validação (e-mail inválido, valor fora do permitido, regra de negócio).
- **Onde está o erro:** **cliente/dados**.
- **Causas comuns:** validação de formulário no backend; no Supabase Auth, cadastro com senha fraca ou e-mail já usado em alguns fluxos; Pix com valor abaixo do mínimo do provedor.
- **Tratativa:** o corpo da resposta costuma listar os campos inválidos — mostre cada um do lado do campo no formulário, não um erro genérico.

### 429 — Too Many Requests (muitas requisições)

- **O que é:** você passou do limite de chamadas (rate limit). O servidor pede pra maneirar.
- **Onde está o erro:** **rate limit** — cliente chamando demais, ou todo mundo chamando junto.
- **Causas comuns:** loop de polling apertado (ex.: consultar sala de jogo a cada segundo no banco — já estourou cota assim); retry sem espera virando enxurrada; plano grátis da Vercel/Supabase/API atingido.
- **Tratativa:** respeite o header `Retry-After` se vier; implemente espera crescente (backoff) com teto; diminua polling ou troque por tempo real (WebSocket/Realtime). Nunca retry imediato em loop:

```js
async function fetchComBackoff(url, tentativas = 4) {
  let espera = 500;
  for (let i = 0; i < tentativas; i++) {
    const res = await fetch(url);
    if (res.status !== 429) return res;
    await new Promise(r => setTimeout(r, espera));
    espera *= 2;
  }
  throw new Error('429 persistente');
}
```

---

## 5xx — o servidor quebrou

### 500 — Internal Server Error

- **O que é:** erro genérico do servidor: exceção não tratada, bug, configuração faltando.
- **Onde está o erro:** **servidor** (seu backend/function ou o da API).
- **Causas comuns:** variável de ambiente faltando na Vercel (funciona local, quebra no deploy); exceção em serverless function; chave do Supabase errada no servidor.
- **Tratativa:** o navegador não sabe o motivo — quem sabe é o log. Vercel → projeto → Logs/Functions; Supabase → Logs. Reproduza, leia a stack trace, corrija a causa. Retry sem corrigir só repete o 500.

### 501 — Not Implemented

- **O que é:** o servidor não suporta essa função/método (diferente do 405: aqui nem a capacidade existe).
- **Onde está o erro:** **servidor/API** — você pediu algo que ele não faz.
- **Tratativa:** confira a documentação da API; provavelmente o caminho é outro endpoint ou outra abordagem.

### 502 — Bad Gateway

- **O que é:** um servidor intermediário (proxy/CDN) recebeu resposta inválida ou nenhuma do servidor de origem.
- **Onde está o erro:** **servidor/proxy** — origem caiu, reiniciando ou respondendo lixo.
- **Causas comuns:** function crashando antes de responder; deploy no meio; backend fora do ar atrás da Vercel/Cloudflare.
- **Tratativa:** geralmente é transitório: espere e tente de novo. Se persiste e o servidor é seu, veja logs da origem; se é de terceiro, é problema deles — mostre mensagem amigável e retry com backoff.

### 503 — Service Unavailable

- **O que é:** serviço temporariamente indisponível: manutenção, sobrecarga ou cota estourada.
- **Onde está o erro:** **servidor/plataforma**.
- **Causas comuns:** cota do plano grátis estourada (banco, bandwidth, invocações); manutenção programada; pico de tráfego derrubando instância pequena.
- **Tratativa:** respeite `Retry-After`; confira o painel de uso da plataforma (Vercel/Supabase) antes de mexer no código. Pro usuário: "volte em alguns minutos", sem tela branca.

### 504 — Gateway Timeout

- **O que é:** o intermediário esperou, esperou, e a origem não respondeu a tempo.
- **Onde está o erro:** **servidor lento** ou consulta pesada demais.
- **Causas comuns:** query sem índice varrendo tabela grande; function chamando API externa lenta e estourando o limite de tempo da Vercel; cold start + trabalho pesado.
- **Tratativa:** meça onde o tempo vai (log com timestamps), crie índice, pagine, cacheie, ou tire o trabalho pesado da requisição (fila/job em segundo plano). Aumentar timeout sem atacar a causa só adia o 504.

---

## Fontes pra aprofundar

- MDN, HTTP response status codes: <https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Reference/Status>
- RFC 2324 (HTCPCP, a do bule): <https://www.rfc-editor.org/rfc/rfc2324>
- http.cat (cada código com um gato): <https://http.cat>
