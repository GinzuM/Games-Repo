# Erros de Docker — o que é, onde está e como resolver

Busque pelo texto do erro (Ctrl+F). Cada entrada: **o que é**, **onde está o erro**, **causas comuns** e **tratativa** quase pronta.

Índice rápido: [Daemon](#cannot-connect-to-the-docker-daemon) · [Porta alocada](#port-is-already-allocated-porta-já-alocada) · [Container saindo](#container-sai-na-hora-exit-code) · [Volume/permissão](#volume-e-permissão) · [Imagem não encontrada](#imagem-não-encontrada-pull-access-denied) · [buildx](#buildx-faltando-failed-to-parse-platform) · [Variável vazia](#compose-recusando-variável-vazia)

---

### Cannot connect to the Docker daemon

- **O que é:** o cliente `docker` não achou o serviço Docker rodando.
- **Onde está o erro:** **Docker parado** ou seu usuário sem permissão no socket.
- **Causas comuns:** Docker Desktop fechado (Windows/macOS); serviço não iniciado no Linux; usuário fora do grupo `docker` (`permission denied` no socket).
- **Tratativa:** Linux: `sudo systemctl enable --now docker`. Permissão sem sudo toda vez:

```bash
sudo usermod -aG docker $USER
# saia e entre de novo (ou abra terminal novo) pra valer
docker run hello-world
```

Windows: abra o Docker Desktop e espere o ícone ficar verde antes de rodar comando.

### Port is already allocated (porta já alocada)

- **O que é:** `Bind for 0.0.0.0:3000 failed: port is already allocated` — a porta do host já está em uso, por outro container ou programa.
- **Onde está o erro:** **porta do host ocupada** (mesma família do EADDRINUSE).
- **Causas comuns:** stack anterior ainda de pé (`docker compose up` duas vezes); outro serviço na mesma porta (8787, 5432...).
- **Tratativa:** `docker ps` pra ver quem usa; `docker compose down` na stack velha; ou mude a porta do host no compose (`"3001:3000"` — esquerda é host, direita é container).

### Container sai na hora (exit code)

- **O que é:** `docker compose up -d` sobe e o container morre segundos depois; `docker ps -a` mostra `Exited (1)` ou outro código.
- **Onde está o erro:** **dentro do container** — o processo principal quebrou ou terminou.
- **Causas comuns:** erro de configuração/variável faltando; comando principal que termina (container vive enquanto o processo principal vive); banco ainda não pronto e app desiste; exit 137 = morto por falta de memória.
- **Tratativa:** o log sabe o motivo:

```bash
docker compose ps -a
docker compose logs nome-do-servico --tail=100
```

Corrija a causa do log; `restart: unless-stopped` ajuda em queda transitória, mas loop de restart é sintoma, não solução.

### Volume e permissão

- **O que é:** container não consegue ler/escrever na pasta montada (`permission denied` dentro do log), ou dado "some" quando o container recria.
- **Onde está o erro:** **dono/permissão da pasta** ou volume errado.
- **Causas comuns:** container roda como usuário diferente (ex.: UID 10001) e a pasta do host é sua; bind mount por cima de pasta que a imagem já tinha conteúdo; dado gravado na camada do container (sem volume) some no `down`/rebuild.
- **Tratativa:** dado que precisa sobreviver vai em volume nomeado ou bind mount explícito no compose. Permissão: ajuste o dono da pasta pro UID do container (`sudo chown -R 10001:10001 pasta`) ou rode o serviço com `user: "${UID}:${GID}"` quando a imagem permite. No Windows/macOS com Docker Desktop, prefira volume nomeado a bind mount de pasta do sistema.

### Imagem não encontrada (pull access denied)

- **O que é:** `pull access denied for X, repository does not exist or may require 'docker login'`.
- **Onde está o erro:** **nome/tag da imagem** ou imagem privada.
- **Causas comuns:** typo no nome; tag que não existe (ex.: pedir `:latest` de imagem que só publica versão); imagem em registry privado sem login; fork/versão alternativa de projeto — confira sempre o repo oficial.
- **Tratativa:** confira nome e tag na página oficial da imagem. Privada: `docker login` no registry certo. Projeto open source: prefira build do checkout oficial a imagem de terceiro desconhecido.

### buildx faltando (failed to parse platform)

- **O que é:** build para no começo com `failed to parse platform` ou pedindo BuildKit — falta o plugin buildx.
- **Onde está o erro:** **instalação do Docker incompleta** (pacote da distro costuma vir sem).
- **Tratativa:** `docker buildx version` pra confirmar; instale o plugin: `sudo apt install -y docker-buildx-plugin` (ou `docker-buildx`, conforme a distro). Docker Desktop já traz.

### Compose recusando variável vazia

- **O que é:** `docker compose up` aborta porque uma variável obrigatória do `.env` está vazia ou faltando (ex.: token/senha que o compose exige com `${VAR:?erro}`).
- **Onde está o erro:** **`.env` incompleto** — geralmente de propósito, pra você não subir com segredo padrão.
- **Causas comuns:** copiou `.env.example` e não preencheu; gerou o valor mas não colou; `.env` na pasta errada (tem que ficar junto do `docker-compose.yml`).
- **Tratativa:** gere valor forte e preencha cada variável pedida:

```bash
cp .env.example .env
openssl rand -hex 32   # um valor novo pra cada segredo
nano .env
docker compose config  # valida e mostra o resultado final antes de subir
```

Senha de Postgres dentro de DSN quebra com `@ / # ? $` — use só letras e números (o `openssl rand -hex` já garante isso). `.env` nunca vai pro Git nem pro chat.
