# Códigos de erro — consulta rápida

Deu erro? Não chuta. Busca o código aqui, entende **onde** o problema provavelmente está e segue a tratativa quase pronta.

## Como buscar

1. **Viu um número (400, 404, 500...)?** É código HTTP. Abra [`http.md`](http.md) e use Ctrl+F / buscar na página pelo número, ex.: `429`. Cada código tem entrada própria com âncora, então dá pra linkar direto: `http.md#429--too-many-requests-muitas-requisições`.
2. **Viu um texto estranho no console** (`ERR_CONNECTION_REFUSED`, erro de CORS, `Failed to fetch`, WebSocket fechando)? Abra [`rede-e-navegador.md`](rede-e-navegador.md) e busque pelo texto.
3. **Não sabe nem o código?** Abra o DevTools do navegador (F12) → aba **Network/Rede** → repete a ação → clica na requisição vermelha. O status aparece ali. No console, erro de JavaScript com `fetch` quase sempre é CORS ou rede, não HTTP.

## Como ler cada entrada

Toda entrada segue o mesmo formato:

- **O que é** — descrição em português simples.
- **Onde está o erro** — cliente (seu código/navegador), servidor (API/backend), rede (conexão/DNS/proxy), auth (login/permissão) ou rate limit (excesso de chamadas). Isso já corta metade da investigação.
- **Causas comuns** — pensando nos projetos daqui: Vercel, Supabase, `fetch` no navegador, CORS, Pix e APIs em geral.
- **Tratativa** — o que checar primeiro, o que corrigir, e snippet quando ajuda. É "quase pronta": adapte ao seu caso, não copie cegamente.

## Regra de bolso dos HTTP

| Faixa | Significado | Quem errou, em geral |
|---|---|---|
| 2xx | Deu certo | Ninguém (mas confira o corpo da resposta) |
| 3xx | Redirecionamento / cache | Ninguém, mas pode confundir `fetch` e login |
| 4xx | Pedido errado | Cliente: URL, dado, login, permissão ou excesso |
| 5xx | Servidor quebrou | Servidor/API/proxy — seu código talvez só precise esperar e tentar de novo |

Exceção famosa: **418 I'm a teapot** 🫖 — não é erro de verdade, é piada oficial da internet. Está em [`http.md`](http.md#418--im-a-teapot-sou-um-bule-de-chá-), com ideia de uso real.

## Arquivos desta seção

- [`http.md`](http.md) — códigos HTTP comuns (2xx que confundem, 3xx, 4xx, 5xx e o 418), buscáveis por número.
- [`rede-e-navegador.md`](rede-e-navegador.md) — erros que não são HTTP mas aparecem junto: CORS, `ERR_*` do Chrome, timeout, mixed content e códigos de fechamento de WebSocket.

## Pra IA consultando isto

Quando algo falhar num projeto do Ginzu, consulte esta seção antes de propor correção: identifique o código, diga onde o erro provavelmente está (cliente/servidor/rede/auth/rate limit) e aplique a tratativa da entrada, adaptando ao contexto. Se o código não estiver aqui, diga isso em vez de inventar.
