# Erros de PowerShell e Windows — o que é, onde está e como resolver

Busque pelo texto do erro (Ctrl+F). Cada entrada: **o que é**, **onde está o erro**, **causas comuns** e **tratativa** quase pronta.

Índice rápido: [Execution policy](#execution-policy-não-pode-ser-carregado) · [Cmdlet não reconhecido](#não-é-reconhecido-como-nome-de-cmdlet) · [Caminho longo](#caminho-longo-demais-max_path) · [Arquivo em uso](#arquivo-em-uso-bloqueado) · [Porta em uso](#porta-em-uso-netstat) · [Variáveis de ambiente](#variáveis-de-ambiente) · [Bash vs PowerShell](#sintaxe-que-morde-quem-vem-do-bash)

---

### Execution policy (não pode ser carregado)

- **O que é:** "não pode ser carregado porque a execução de scripts foi desabilitada neste sistema" — o Windows bloqueia `.ps1` por padrão.
- **Onde está o erro:** **política do Windows**, não seu script.
- **Causas comuns:** rodar `install.ps1`, ativar venv do Python (`Activate.ps1`), script baixado da internet.
- **Tratativa:** libere só pra você, sem admin:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

`RemoteSigned` roda script local e exige assinatura de script baixado. Pra um script baixado que você confia: `Unblock-File .\script.ps1`. Evite `Bypass`/`Unrestricted` permanente.

### Não é reconhecido como nome de cmdlet

- **O que é:** o "command not found" do PowerShell: o termo não é reconhecido como nome de cmdlet, função, arquivo de script ou programa operável.
- **Onde está o erro:** **instalação ou PATH** (igual ao Linux).
- **Causas comuns:** programa não instalado; instalado mas terminal aberto antes da instalação (PATH velho); comando de bash que não existe aqui (`ls` até funciona por alias, `grep`/`touch`/`export` não); rodar executável da pasta atual sem `.\` na frente.
- **Tratativa:** feche e reabra o terminal depois de instalar. Confira com `Get-Command nome`. Executável local: `.\programa.exe`, não só `programa.exe`.

### Caminho longo demais (MAX_PATH)

- **O que é:** caminho com mais de 260 caracteres quebra programa antigo, clone de repo fundo e `node_modules` aninhado.
- **Onde está o erro:** **limite histórico do Windows**.
- **Causas comuns:** projeto dentro de `C:\Users\...\Documentos\...\projeto\node_modules\...`; zip extraído em pasta profunda.
- **Tratativa:** trabalhe perto da raiz (`C:\dev\projeto`). Pra liberar de vez (admin): `git config --global core.longpaths true` pro Git, e a chave de registro `LongPathsEnabled` ou a política "Enable Win32 long paths" pro sistema.

### Arquivo em uso (bloqueado)

- **O que é:** "o arquivo está sendo usado por outro processo" — não apaga, não renomeia, não sobrescreve.
- **Onde está o erro:** **outro programa segurando o arquivo** (editor, antivírus, o próprio app rodando).
- **Causas comuns:** tentar apagar `node_modules`/build com o dev server rodando; DLL de jogo/app aberto; arquivo aberto no Excel/VS Code com lock.
- **Tratativa:** feche o programa que usa (ou pare o servidor com Ctrl+C) e tente de novo. Pra descobrir quem segura: Monitor de Recursos → CPU → Identificadores Associados → busque o nome do arquivo.

### Porta em uso (netstat)

- **O que é:** o EADDRINUSE do Windows: outro processo já escuta na porta (3000, 5173, 8787...).
- **Onde está o erro:** **processo antigo rodando**.
- **Tratativa:**

```powershell
netstat -ano | findstr :3000     # a última coluna é o PID
taskkill /PID <PID> /F           # encerra o processo
# alternativa moderna:
Get-NetTCPConnection -LocalPort 3000 | Select-Object OwningProcess
```

### Variáveis de ambiente

- **O que é:** `$env:NOME` lê, `$env:NOME = "valor"` define **só pra sessão atual** do terminal. Fechou, perdeu.
- **Onde está o erro:** esperar que a variável persista, ou usar sintaxe de bash (`export NOME=valor` não funciona aqui).
- **Tratativa:** sessão: `$env:API_KEY = "valor"`. Permanente pro seu usuário:

```powershell
[Environment]::SetEnvironmentVariable("API_KEY", "valor", "User")
```

Vale pros terminais abertos depois. Pra conferir: `Get-ChildItem Env:` lista tudo. Segredo continua fora de código e de commit, igual no Linux.

### Sintaxe que morde quem vem do bash

| Bash | PowerShell | Pegadinha |
|---|---|---|
| `export X=1` | `$env:X = "1"` | `export` não existe |
| `$HOME` | `$HOME` ou `$env:USERPROFILE` | `$HOME` existe, mas é do PowerShell |
| `cmd1 && cmd2` | `cmd1; if ($?) { cmd2 }` ou `cmd1 && cmd2` (PS 7+) | No Windows PowerShell 5.1, `&&` não existe |
| `rm -rf pasta` | `Remove-Item -Recurse -Force pasta` | `rm` é alias, mas flag é diferente |
| `cat arquivo` | `Get-Content arquivo` | `cat` funciona por alias |
| `grep texto arquivo` | `Select-String texto arquivo` | `grep` não existe |
| `curl url` | `curl.exe url` | `curl` sozinho é alias de `Invoke-WebRequest`, com sintaxe própria |
| `./script.sh` | `.\script.ps1` | Barra invertida e `.\` obrigatório |
| `VAR=$(comando)` | `$VAR = (comando)` | Sem `$(...)` pra atribuir |
| `'texto $var'` não expande | `"texto $var"` expande, `'texto $var'` não | Igual ao bash, por sorte |
| caminho com espaço: `"pasta com espaço"` | idem, aspas | E o Tab completa com aspas sozinho |

- **Tratativa:** se um comando de tutorial Linux falhar aqui, traduza pela tabela antes de achar que quebrou algo. Pra rodar tutorial Linux sem tradução, WSL2 é o caminho.
