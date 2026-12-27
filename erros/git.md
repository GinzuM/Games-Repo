# Erros de Git — o que é, onde está e como resolver

Busque pelo texto do erro (Ctrl+F). Cada entrada: **o que é**, **onde está o erro**, **causas comuns** e **tratativa** quase pronta.

Índice rápido: [Merge conflict](#merge-conflict-conflito-de-merge) · [Detached HEAD](#detached-head) · [Push rejeitado](#push-rejeitado-non-fast-forward) · [Autenticação](#autenticação-falhou) · [CRLF](#crlf-no-git) · [Arquivo grande](#arquivo-grande-demais) · [.gitignore](#gitignore-não-está-pegando)

---

### Merge conflict (conflito de merge)

- **O que é:** duas versões mexeram nas mesmas linhas e o Git não sabe qual vale. O arquivo fica marcado:

```text
<<<<<<< HEAD
sua versão
=======
versão que veio
>>>>>>> branch
```

- **Onde está o erro:** **no arquivo**, decisão humana — não é bug.
- **Tratativa:** abra cada arquivo em conflito (`git status` lista), escolha/misture o conteúdo, apague as marcas `<<<<<<<`, `=======`, `>>>>>>>`, depois:

```bash
git add arquivo-resolvido
git commit            # ou git merge --continue
```

Se embolou tudo e quer desistir do merge: `git merge --abort` volta ao estado anterior. VS Code tem editor visual de conflito que facilita muito.

### Detached HEAD

- **O que é:** você está num commit solto, fora de qualquer branch (geralmente depois de `git checkout <hash>` ou clicar num commit antigo). Commit feito aqui pode se perder.
- **Onde está o erro:** **posição no histórico**, não nos arquivos.
- **Tratativa:** se só estava olhando: `git switch main` (ou sua branch) e pronto. Se fez commit que quer guardar, crie uma branch dele antes de sair:

```bash
git switch -c minha-branch-salva
```

### Push rejeitado (non-fast-forward)

- **O que é:** `! [rejected] main -> main (non-fast-forward)` — o remoto tem commit que você não tem; push direto apagaria trabalho alheio (ou seu, de outra máquina).
- **Onde está o erro:** **histórico divergiu**.
- **Causas comuns:** commitou de outro PC/IA direto no GitHub; alguém pushou antes; você reescreveu histórico local (rebase/amend).
- **Tratativa:** traga e integre antes de empurrar:

```bash
git pull --rebase origin main
# resolva conflito se houver, depois:
git push
```

`--force` só em branch sua, sabendo exatamente o que está apagando. Em `main` compartilhada, quase nunca.

### Autenticação falhou

- **O que é:** `Authentication failed` / `Permission denied (publickey)` / pede senha e recusa.
- **Onde está o erro:** **credencial**.
- **Causas comuns:** senha da conta não funciona mais pra Git no GitHub (desde 2021): precisa de token (PAT) ou SSH; chave SSH não cadastrada na conta; token expirado/sem permissão no repo.
- **Tratativa:** prefira SSH: `ssh-keygen -t ed25519`, cadastre a chave pública (`~/.ssh/id_ed25519.pub`) no GitHub, teste com `ssh -T git@github.com` e use a URL `git@github.com:usuario/repo.git` (`git remote set-url origin ...`). Nunca cole token em chat, código ou commit.

### CRLF no Git

- **O que é:** arquivo inteiro aparece como modificado sem você ter mexido, ou script quebra no Linux com `bad interpreter` (ver [terminal-linux](terminal-linux.md#crlf-vs-lf-bad-interpreter)).
- **Onde está o erro:** **fim de linha** Windows (CRLF) vs Linux (LF).
- **Tratativa:** padronize LF no repo com `.gitattributes` na raiz:

```text
* text=auto eol=lf
*.sh text eol=lf
*.bat text eol=crlf
```

E no seu Git: Windows `git config --global core.autocrlf true`, Linux `git config --global core.autocrlf input`.

### Arquivo grande demais

- **O que é:** GitHub recusa arquivo acima de 100 MB no push (`GH001: Large files detected`); acima de 50 MB já avisa.
- **Onde está o erro:** **arquivo que não devia estar no Git** (vídeo, zip, build, modelo 3D pesado, dataset).
- **Tratativa:** tire do histórico antes de pushar — apagar e commitar não basta, o arquivo continua nos commits antigos. Se ainda não pushou: `git rm --cached arquivo-grande`, ponha no `.gitignore`, commite. Se já entrou no histórico, precisa reescrever (`git filter-repo`) ou usar Git LFS pra arquivo grande legítimo.

### .gitignore não está pegando

- **O que é:** você pôs no `.gitignore`, mas o arquivo continua aparecendo no `git status`/commit.
- **Onde está o erro:** **arquivo já rastreado** — `.gitignore` só ignora arquivo que o Git ainda não conhece.
- **Tratativa:** tire do índice mantendo no disco:

```bash
git rm --cached arquivo-ignorado
git commit -m "Para de rastrear arquivo ignorado"
```

Confira o padrão com `git check-ignore -v caminho`. E lembre: `.env` ignorado depois de já commitado continua no histórico — se tinha segredo, troque o segredo, não só ignore.
