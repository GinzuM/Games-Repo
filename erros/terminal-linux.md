# Erros de terminal Linux — o que é, onde está e como resolver

Busque pelo texto do erro (Ctrl+F). Cada entrada: **o que é**, **onde está o erro**, **causas comuns** e **tratativa** quase pronta.

Índice rápido: [exit codes](#exit-codes-o-número-que-o-comando-devolve) · [Permission denied](#permission-denied-permissão-negada) · [command not found](#command-not-found-comando-não-encontrado) · [No such file](#no-such-file-or-directory) · [EADDRINUSE](#eaddrinuse--endereçoporta-em-uso) · [Disco cheio](#no-space-left-on-device-disco-cheio) · [Zumbi](#processo-zumbi-defunct) · [Sinais](#sinais-comuns-kill) · [sudo](#sudo) · [PATH](#path) · [CRLF](#crlf-vs-lf-bad-interpreter) · [+x](#arquivo-executável-sem-x)

---

### Exit codes (o número que o comando devolve)

- **O que é:** todo comando termina com um número: `0` = sucesso, qualquer outro = erro. Veja com `echo $?` logo depois do comando.
- **Onde está o erro:** depende do número:

| Código | Significado |
|---|---|
| 0 | Sucesso |
| 1 | Erro genérico |
| 2 | Uso errado do comando (flag/argumento inválido) — leia o `--help` |
| 126 | Achou o arquivo, mas não pode executar (permissão) |
| 127 | Comando não encontrado |
| 130 | Interrompido por Ctrl+C (128 + sinal 2) |
| 137 | Morto por SIGKILL (128 + 9) — comum: falta de memória (OOM killer) |
| 139 | Segfault (128 + 11) — bug no programa |
| 143 | Terminado por SIGTERM (128 + 15) |

- **Tratativa:** em script, falhe cedo e alto: `set -euo pipefail` no topo faz o script parar no primeiro erro em vez de continuar quebrado.

### Permission denied (permissão negada)

- **O que é:** seu usuário não pode ler/escrever/executar aquilo.
- **Onde está o erro:** **permissão do arquivo/pasta** ou dono errado.
- **Causas comuns:** arquivo criado pelo root (rodou com sudo uma vez, agora sem sudo não mexe); script sem `+x`; tentar escrever em pasta do sistema (`/usr`, `/etc`) sem sudo.
- **Tratativa:** veja dono e permissões com `ls -l arquivo`. Devolva o arquivo pra você: `sudo chown -R $USER:$USER pasta`. Evite `chmod 777` — resolve hoje, vira buraco amanhã; `chmod +x script.sh` ou `chmod 644 arquivo` costuma bastar.

### command not found (comando não encontrado)

- **O que é:** o shell não achou um executável com esse nome.
- **Onde está o erro:** **instalação ou PATH**.
- **Causas comuns:** programa não instalado; instalado mas fora do PATH (ex.: `~/.local/bin`); typo; comando que só existe no PowerShell/cmd (ou o contrário).
- **Tratativa:** `which nome` (ou `command -v nome`) pra ver se existe; `echo $PATH` pra ver onde o shell procura. Instale pelo gerenciador (`sudo apt install nome`) ou adicione a pasta ao PATH (ver entrada PATH).

### No such file or directory

- **O que é:** o caminho que você passou não existe — ou o interpretador do script não existe (ver CRLF).
- **Onde está o erro:** **caminho errado** ou pasta atual diferente da que você imagina.
- **Causas comuns:** rodar o comando da pasta errada; caminho relativo quebrado; arquivo renomeado; maiúscula/minúscula (Linux diferencia `Foto.png` de `foto.png`).
- **Tratativa:** `pwd` pra saber onde você está, `ls` pra ver o que tem aí, e use Tab pra completar caminho em vez de digitar de cabeça.

### EADDRINUSE — endereço/porta em uso

- **O que é:** outro processo já está escutando na porta que seu servidor quer (ex.: 3000, 5173, 8787).
- **Onde está o erro:** **processo antigo ainda rodando** — geralmente um dev server que você esqueceu aberto.
- **Tratativa:** descubra quem é e mate, ou troque a porta:

```bash
ss -tlnp | grep :3000        # quem está na porta
kill <PID>                   # encerra com educação
# ou, direto:
fuser -k 3000/tcp
```

### No space left on device (disco cheio)

- **O que é:** acabou o espaço (ou os inodes) do disco/partição.
- **Onde está o erro:** **disco**.
- **Causas comuns:** imagens/containers Docker acumulados; logs gigantes; `node_modules` de mil projetos; downloads esquecidos.
- **Tratativa:** `df -h` pra ver o tamanho, `du -sh ~/* | sort -h` pra achar o culpado. Docker: `docker system df` e `docker system prune` (cuidado: apaga container parado e imagem sem uso).

### Processo zumbi (defunct)

- **O que é:** processo que já morreu, mas o pai não recolheu o cadáver; aparece como `<defunct>` no `ps aux`.
- **Onde está o erro:** **processo pai** que não fez `wait()` — zumbi em si não consome CPU/memória, só ocupa linha na tabela.
- **Tratativa:** não dá pra matar zumbi (já está morto). Mate ou reinicie o pai; quando o pai morre, o init recolhe. Muitos zumbis = bug no pai, investigue ele.

### Sinais comuns (kill)

- **O que é:** sinais são recados pro processo. `kill PID` manda SIGTERM (15, "encerra por favor"); `kill -9 PID` manda SIGKILL (9, "morre agora", sem chance de salvar nada).
- **Onde está o erro:** processo travado que não responde ao Ctrl+C (SIGINT, 2).
- **Tratativa:** escada de educação: Ctrl+C → `kill PID` (TERM) → esperou e nada → `kill -9 PID`. SIGKILL em banco/servidor pode corromper estado; é último recurso. `pkill -f nome` mata por nome; confira antes com `pgrep -af nome`.

### sudo

- **O que é:** roda o comando como root. Erros comuns: "user is not in the sudoers file" (seu usuário não tem permissão de sudo) e senha errada repetida (bloqueia por alguns minutos).
- **Onde está o erro:** **permissão do usuário** ou uso desnecessário.
- **Causas comuns:** rodar `sudo npm install`/`sudo pip install` e depois o programa sem sudo não consegue mexer nos arquivos criados pelo root.
- **Tratativa:** regra de bolso: sudo só pra sistema (apt, systemctl, /etc). Ferramenta de desenvolvimento (node, pip, git) roda como você; se pediu sudo, provavelmente o caminho está errado (use nvm/venv).

### PATH

- **O que é:** lista de pastas onde o shell procura comandos, separada por `:`.
- **Onde está o erro:** programa instalado numa pasta fora da lista.
- **Tratativa:** veja com `echo $PATH | tr ':' '\n'`. Adicione pra sessão atual: `export PATH="$HOME/.local/bin:$PATH"`. Pra valer sempre, ponha a linha no `~/.bashrc` (ou `~/.zshrc`) e abra um terminal novo.

### CRLF vs LF (bad interpreter)

- **O que é:** arquivo criado no Windows usa fim de linha CRLF (`\r\n`); o Linux espera LF (`\n`). Script `.sh` com CRLF falha com `bash\r: bad interpreter: No such file or directory` ou `command not found` fantasma.
- **Onde está o erro:** **arquivo**, não o comando.
- **Tratativa:** converta: `dos2unix script.sh` ou `sed -i 's/\r$//' script.sh`. No Git, configure `git config --global core.autocrlf input` no Linux pra não voltar.

### Arquivo executável sem +x

- **O que é:** script existe, mas sem permissão de execução: `./script.sh` → Permission denied.
- **Tratativa:** `chmod +x script.sh` e rode de novo. Alternativa sem mexer em permissão: `bash script.sh`.
