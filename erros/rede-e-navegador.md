# Erros de rede e navegador (que não são HTTP)

Esses aparecem no console sem número HTTP, ou disfarçados de "falha genérica". Busque pelo texto do erro (Ctrl+F).

Índice rápido: [CORS](#cors--blocked-by-cors-policy) · [Failed to fetch](#failed-to-fetch--networkerror) · [ERR_CONNECTION_REFUSED](#err_connection_refused) · [ERR_NAME_NOT_RESOLVED](#err_name_not_resolved) · [ERR_CONNECTION_TIMED_OUT](#err_connection_timed_out--timeout) · [ERR_CERT](#err_cert_authority_invalid-e-família-ssl) · [Mixed content](#mixed-content-conteúdo-misto) · [WebSocket](#websocket--códigos-de-fechamento)

---

### CORS — blocked by CORS policy

- **O que é:** o navegador bloqueou a leitura da resposta porque o servidor não autorizou sua origem. A requisição muitas vezes **chegou** ao servidor — quem barrou foi o navegador, por segurança.
- **Onde está o erro:** **servidor** (falta o header de permissão) — não adianta mexer só no frontend.
- **Causas comuns:** API própria sem `Access-Control-Allow-Origin`; chamar API de terceiro direto do navegador quando ela exige servidor intermediário; preflight (OPTIONS) não tratado em POST com JSON/header customizado.
- **Tratativa:** no servidor, libere a origem certa (evite `*` com credenciais):

```js
res.setHeader('Access-Control-Allow-Origin', 'https://seu-jogo.vercel.app');
res.setHeader('Access-Control-Allow-Methods', 'GET,POST,OPTIONS');
res.setHeader('Access-Control-Allow-Headers', 'Content-Type, Authorization');
if (req.method === 'OPTIONS') return res.status(204).end();
```

Se a API é de terceiro e não libera CORS, o caminho é um proxy seu (serverless function na Vercel) chamando ela do lado do servidor.

### Failed to fetch / NetworkError

- **O que é:** o `fetch` nem completou: sem resposta HTTP pra mostrar. É o erro guarda-chuva.
- **Onde está o erro:** **rede, CORS ou servidor fora do ar** — precisa investigar, ele não diz qual.
- **Causas comuns:** CORS (o console mostra a causa real na linha de cima); servidor desligado; URL com protocolo errado; usuário offline; requisição abortada.
- **Tratativa:** olhe a aba Network: se a requisição aparece vermelha, clique e veja o erro detalhado. Teste a URL direto no navegador ou com `curl -i <url>`. No código, trate como falha recuperável:

```js
try {
  const res = await fetch(url);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
} catch (e) {
  // rede/CORS/offline: mostrar "sem conexão, tentando de novo..."
}
```

### ERR_CONNECTION_REFUSED

- **O que é:** o endereço existe, mas ninguém está escutando naquela porta. Bateu na porta, casa vazia.
- **Onde está o erro:** **servidor desligado ou porta errada**.
- **Causas comuns:** esqueceu de subir o dev server (`npm run dev`); backend local parado; porta trocada (front chamando `:3001`, servidor na `:3000`); serviço caiu.
- **Tratativa:** confirme que o processo está rodando e em qual porta ele imprimiu no terminal. `curl -i http://localhost:PORTA` pra testar sem navegador no meio.

### ERR_NAME_NOT_RESOLVED

- **O que é:** o DNS não achou o domínio. O nome não existe ou não propagou.
- **Onde está o erro:** **DNS/domínio** ou typo.
- **Causas comuns:** domínio digitado errado; domínio recém-criado ainda propagando; registro DNS apagado; projeto deletado na Vercel (subdomínio some junto).
- **Tratativa:** confira a grafia; teste com `nslookup dominio` ou abra em outra rede (4G) pra separar DNS local de problema real. Domínio novo pode levar de minutos a horas pra propagar.

### ERR_CONNECTION_TIMED_OUT / timeout

- **O que é:** tentou conectar e ninguém respondeu dentro do prazo.
- **Onde está o erro:** **rede ou servidor travado/firewall**.
- **Causas comuns:** servidor no ar mas travado; firewall descartando pacotes silenciosamente; IP/porta de destino errados; rede do usuário instável.
- **Tratativa:** teste de outra rede; se só falha de um lugar, é caminho/firewall. No cliente, defina timeout próprio com `AbortController` pra não esperar pra sempre:

```js
const ctrl = new AbortController();
setTimeout(() => ctrl.abort(), 8000);
await fetch(url, { signal: ctrl.signal });
```

### ERR_CERT_AUTHORITY_INVALID e família SSL

- **O que é:** o certificado HTTPS não é confiável: autoassinado, expirado ou de outro domínio (`ERR_CERT_COMMON_NAME_INVALID`).
- **Onde está o erro:** **servidor/certificado**.
- **Causas comuns:** dev local com HTTPS autoassinado; certificado vencido em domínio próprio; relógio do aparelho errado (faz certificado válido parecer expirado).
- **Tratativa:** em produção, renove o certificado (Vercel/Let's Encrypt fazem sozinho se o DNS estiver certo). Local, prefira HTTP em `localhost` ou aceite a exceção só na sua máquina — nunca mande usuário clicar em "continuar mesmo assim".

### Mixed content (conteúdo misto)

- **O que é:** página HTTPS tentando carregar recurso HTTP. O navegador bloqueia (script/fetch) ou avisa (imagem).
- **Onde está o erro:** **cliente/URLs no código**.
- **Causas comuns:** API ou imagem com `http://` hardcoded; WebSocket `ws://` em página segura (tem que ser `wss://`).
- **Tratativa:** troque tudo pra HTTPS/WSS. Se o serviço só tem HTTP, passe por um proxy seu em HTTPS.

### WebSocket — códigos de fechamento

Quando a conexão WebSocket fecha, vem um código. Os comuns:

| Código | Significado | Onde está / tratativa |
|---|---|---|
| 1000 | Fechamento normal | Ninguém errou; foi de propósito |
| 1001 | Indo embora (página fechou, servidor reiniciando) | Normal em deploy/refresh; reconecte se a página continua aberta |
| 1005 | Sem código informado | O outro lado fechou sem explicar; olhe logs do servidor |
| 1006 | Fechamento anormal (caiu sem handshake) | Rede/servidor caiu; reconecte com backoff |
| 1008 | Violação de política | Auth/sala inválida no seu protocolo; confira token e regras de entrada |
| 1011 | Erro interno do servidor | Bug no servidor de socket; logs |
| 1012 | Servidor reiniciando | Deploy/restart; reconecte com backoff |
| 4000–4999 | Códigos da aplicação | Definidos pelo seu código/serviço (ex.: Supabase Realtime, MQTT) — documente os seus |

- **Tratativa geral:** reconexão automática com espera crescente e teto, e reentrar na sala/canal depois de reconectar. Reconectar em loop imediato vira [429](http.md#429--too-many-requests-muitas-requisições) ou derruba o servidor de novo.

```js
let espera = 1000;
function conectar() {
  const ws = new WebSocket(url);
  ws.onopen = () => { espera = 1000; };
  ws.onclose = (e) => {
    if (e.code === 1000) return; // fechou de propósito
    setTimeout(conectar, espera);
    espera = Math.min(espera * 2, 30000);
  };
}
```
