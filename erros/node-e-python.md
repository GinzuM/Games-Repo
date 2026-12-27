# Erros de Node e Python — o que é, onde está e como resolver

Busque pelo texto do erro (Ctrl+F). Cada entrada: **o que é**, **onde está o erro**, **causas comuns** e **tratativa** quase pronta.

Índice rápido: [MODULE_NOT_FOUND](#module_not_found-node) · [ERESOLVE](#eresolve-npm) · [Versão errada](#versão-errada-de-node-nvm) · [ModuleNotFoundError](#modulenotfounderror-python) · [pip/venv](#pip-e-venv-python) · [IndentationError](#indentationerror-python) · [Encoding](#encoding-unicodedecodeerror-e-acentos-quebrados)

---

## Node / npm

### MODULE_NOT_FOUND (Node)

- **O que é:** `Error: Cannot find module 'x'` — o Node não achou o pacote ou o arquivo importado.
- **Onde está o erro:** **dependência não instalada** ou caminho de import errado.
- **Causas comuns:** esqueceu `npm install` depois de clonar; import com caminho errado (`./utils` vs `./src/utils`, maiúscula diferente no Linux); pacote instalado global mas o projeto espera local.
- **Tratativa:** na raiz do projeto (onde está o `package.json`): `npm install`. Se o módulo é arquivo seu, confira o caminho letra por letra. `node_modules` suspeito: apague a pasta e o `package-lock.json` só se souber o que faz — normalmente `npm install` basta.

### ERESOLVE (npm)

- **O que é:** `npm ERR! ERESOLVE unable to resolve dependency tree` — pacotes pedem versões conflitantes de uma dependência (muito comum com peer dependency de React).
- **Onde está o erro:** **versões incompatíveis** no `package.json`.
- **Tratativa:** leia o trecho "Could not resolve dependency": ele diz quem pede o quê. Atualize o pacote atrasado pra versão que aceita a nova. Último recurso, sabendo do risco: `npm install --legacy-peer-deps` ignora o conflito (pode quebrar em runtime). Não use `--force` como reflexo.

### Versão errada de Node (nvm)

- **O que é:** projeto exige Node 20/22 e o seu é outro: erro de sintaxe moderna, pacote que recusa instalar (`EBADENGINE`), build que quebra só na sua máquina.
- **Onde está o erro:** **ambiente**.
- **Tratativa:** `node -v` pra ver a sua; o projeto costuma declarar em `package.json` (`engines`) ou `.nvmrc`. Com nvm:

```bash
nvm install 22
nvm use 22        # ou só: nvm use, lendo o .nvmrc
```

Na Vercel, a versão se define em Settings → Node.js Version ou no `engines` — alinhe os dois lados pra "funciona aqui, quebra lá" sumir.

## Python

### ModuleNotFoundError (Python)

- **O que é:** `ModuleNotFoundError: No module named 'x'` — o Python que rodou não tem o pacote.
- **Onde está o erro:** **ambiente/venv** — quase sempre o pacote foi instalado num Python e o script roda em outro.
- **Causas comuns:** venv não ativado; `pip` de um Python e `python` de outro; pacote instalado com `pip install --user` e script rodando em venv.
- **Tratativa:** instale pelo mesmo Python que executa:

```bash
python -m pip install nome-do-pacote
python -c "import sys; print(sys.executable)"   # qual Python é esse?
```

### pip e venv (Python)

- **O que é:** família de confusões: `externally-managed-environment` (distro Linux bloqueando pip global), pacote some, versão errada.
- **Onde está o erro:** **ambiente** — Python de sistema não é lugar de instalar pacote de projeto.
- **Tratativa:** um venv por projeto:

```bash
python -m venv .venv
source .venv/bin/activate        # Linux/macOS
.venv\Scripts\Activate.ps1       # Windows PowerShell (ver execution policy)
python -m pip install -r requirements.txt
```

`externally-managed-environment` é o sistema te protegendo: crie o venv em vez de usar `--break-system-packages`.

### IndentationError (Python)

- **O que é:** indentação inconsistente — mistura de tab e espaço, ou bloco desalinhado. Python usa indentação como sintaxe.
- **Onde está o erro:** **no arquivo**, na linha apontada (ou na anterior).
- **Tratativa:** configure o editor pra 4 espaços e mostrar caracteres invisíveis; no VS Code, "Convert Indentation to Spaces". Não misture: escolha espaços e fique neles.

### Encoding (UnicodeDecodeError e acentos quebrados)

- **O que é:** texto com acento vira `Ã©`, `�` ou explode com `UnicodeDecodeError: 'utf-8' codec can't decode`.
- **Onde está o erro:** **arquivo salvo numa codificação e lido em outra** (Windows antigo usa cp1252/latin-1; o resto do mundo, UTF-8).
- **Tratativa:** padronize UTF-8 em tudo. Lendo arquivo:

```python
open('dados.csv', encoding='utf-8')
# arquivo vindo de Excel/Windows antigo:
open('dados.csv', encoding='cp1252')
```

No Node, `fs.readFileSync('arquivo.txt', 'utf8')`. Editor sempre salvando em UTF-8 evita a família inteira.
