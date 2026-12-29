# Tem alguém conectado no meu celular? — verificar o próprio Android

Guia prático pra responder, no seu próprio aparelho, à pergunta que o caso Phantom-Droid ([`pentest-ferramentas.md`](pentest-ferramentas.md)) levanta: **alguém tem acesso remoto ao meu Android?** Vale pro celular do dia a dia e pro celular comprado usado — ou até novo de fonte duvidosa, que pode vir com coisa instalada de fábrica. Tudo aqui é no **seu** aparelho e na **sua** rede; verificar celular de outra pessoa sem consentimento é invasão, não defesa.

**O limite honesto, antes de qualquer ferramenta:** nenhuma ferramenta prova 100% que um celular está limpo. Scanner procura o que já é conhecido; malware novo, spyware profissional e firmware adulterado podem não aparecer em checagem nenhuma. O que dá pra fazer é juntar evidência: se todas as checagens abaixo derem limpas, o risco é baixo; se uma der estranha, trate como incidente. E o caso extremo tem resposta simples: **celular usado ou de origem duvidosa que você não consegue confiar só resolve com reset de fábrica e, se a desconfiança for no sistema, reinstalação da imagem oficial do fabricante — ou troca do aparelho.** Se nem a imagem oficial é confiável (aparelho falsificado, bootloader adulterado), nenhuma checagem salva: troque.

Ordem sugerida: checagem manual primeiro (5 minutos, pega o grosso), depois rede, depois scanner, e MVT só se a suspeita for séria.

---

## 1. Checagem manual no celular (comece aqui)

Não precisa instalar nada. Nomes de menu variam por fabricante (Samsung, Xiaomi, Motorola têm caminhos um pouco diferentes); use a busca das Configurações quando não achar.

- **Opções do desenvolvedor e depuração sem fio.** Configurações → Sistema → Opções do desenvolvedor → Depuração sem fio → Dispositivos pareados. Se você nunca pareou nada e tem dispositivo na lista, é sinal grave: esqueça o pareamento e desligue a depuração sem fio. Nome conhecido de malware real: um RAT documentado pela ESET em 2026 (TZRat) se pareava consigo mesmo e aparecia como `tz-admin@android`, mantendo ADB aberto na porta 5555. Se as Opções do desenvolvedor estão ligadas e **você** nunca ligou, trate como alerta por si só. No uso normal, depuração sem fio fica **desligada**; ligou pra usar, desligou depois. Também vale "Revogar autorizações de depuração USB" pra limpar pareamento antigo por cabo.
- **Acessibilidade.** Configurações → Acessibilidade → Apps instalados/baixados. Serviço de acessibilidade lê a tela e toca por você — é a permissão que malware mais abusa pra se instalar sozinho, aprovar o próprio pareamento e impedir a desinstalação. Chrome de verdade não pede acessibilidade; app que você não reconhece com isso ligado, desligue e desinstale.
- **Administrador do aparelho.** Configurações → Segurança → Apps de administração do dispositivo (busque "administrador"). Admin impede desinstalação e pode apagar o aparelho. Só deve estar aí o que você colocou (ex.: Encontrar meu dispositivo, app da empresa). Desconhecido: revogue e desinstale. Se o botão de desinstalar estiver cinza ou o app "fugir" da tela, reinicie em **modo de segurança** (segurar o botão de energia → segurar "Desligar" → Modo de segurança) e desinstale por lá, onde app de terceiro não roda.
- **VPN.** Configurações → Rede → VPN. VPN que você não instalou pode estar interceptando seu tráfego. Atenção: monitor de rede legítimo (PCAPdroid, GlassWire, abaixo) aparece aqui como VPN local — esse é esperado enquanto você usa; o estranho é VPN que você não reconhece.
- **Apps recentes e desconhecidos.** Configurações → Apps → ver todos, ordenando por instalação recente se der. Procure: app que você não instalou, dois "Chrome" (um é falso), app sem ícone ou com nome genérico ("Atualização do sistema", "Serviços"), app instalado fora da Play Store que você não lembra de ter instalado. Confira também quem pode instalar de fontes desconhecidas (Configurações → Apps → Acesso especial → Instalar apps desconhecidos): navegador e mensageiro **não** precisam disso ligado.
- **Permissões sensíveis.** Câmera, microfone, localização sempre, SMS, sobrepor a outros apps e "acesso a notificações": revise quem tem e tire de quem não precisa. App de lanterna com SMS e acessibilidade é o retrato do problema.
- **Contas e sessões.** Conta Google → Segurança → seus dispositivos: sessão que não é sua, encerre e troque a senha de um aparelho limpo. O mesmo vale pra WhatsApp (Aparelhos conectados), Instagram e banco. Às vezes "alguém no meu celular" é, na verdade, alguém na sua conta.

Achou pareamento desconhecido, acessibilidade/admin de app estranho ou sessão alheia? Não tente "limpar na mão" e seguir usando pra banco: troque senhas importantes **de outro aparelho limpo**, avise o banco se digitou senha nele, e considere reset de fábrica (seção 5).

## 2. No PC: olhar a sua rede e o celular por fora

Na sua rede doméstica, do seu computador:

- **Quem está na rede:** `nmap -sn 192.168.0.0/24` (ajuste pra sua faixa) lista os aparelhos vivos; compare com o que você conhece. No celular, o **Fing** faz o mesmo com interface amigável e ainda aponta porta aberta por aparelho. Aparelho desconhecido na rede é problema de Wi-Fi (senha fraca/vazada), não necessariamente do celular — troque a senha do Wi-Fi e confira o roteador.
- **O celular expõe ADB ou serviço estranho?** Com o IP do celular (Configurações → Wi-Fi → rede conectada), rode `nmap -p 5555,5037,22,23,80,443,8080 <ip-do-celular>` ou um scan de portas comuns `nmap -F <ip-do-celular>`. **Porta 5555 aberta num celular que não está em depuração é achado crítico**: é ADB por rede, controle quase total pra quem estiver na mesma rede — foi exatamente o canal do caso Phantom-Droid e do TZRat. Celular normal, sem depuração, não deveria ter praticamente nenhuma porta aberta escutando.
- **`adb devices`:** com o platform-tools instalado no PC, `adb devices` lista o que está conectado/pareado com aquele computador. Serve pra confirmar o que o seu PC enxerga — e, se aparecer algo que você não conectou, investigar. (Não tente conectar no celular de outra pessoa "pra testar": isso é o crime que esta seção ensina a defender.)
- **Wireshark:** capture na sua rede e filtre pelo IP do celular (`ip.addr == <ip-do-celular>`), olhando pra onde ele conversa quando está parado, sem você mexer. Conexão periódica pra IP/domínio estranho, em horário que ninguém usa, é pista. Limites honestos: tráfego é quase todo TLS (você vê destino e volume, não conteúdo), e app legítimo conversa com nuvem o tempo todo — Wireshark mostra comportamento, não veredito. Pra saber **qual app** gerou cada conexão, o PCAPdroid (abaixo) é melhor, porque ele roda dentro do celular.

## 3. No celular: ver pra onde os apps conectam

- **PCAPdroid** ([emanuele-f/PCAPdroid](https://github.com/emanuele-f/PCAPdroid), GPL-3.0, Play Store/F-Droid): monitor de rede sem root que simula uma VPN local (processa tudo no aparelho, sem servidor remoto) e lista conexão por conexão — qual app, pra qual domínio/IP, porta, quanto enviou/recebeu —, exporta PCAP pra abrir no Wireshark e tem firewall por app/domínio (parte paga). É a ferramenta certa pra responder "esse app tá mandando dado pra onde?". Interface técnica: assume que você sabe o que é DNS e TLS. Enquanto ele roda, ocupa o slot de VPN do Android (uma por vez).
- **GlassWire** (Play Store, gratuito com premium): o mesmo olhar, mas em gráfico amigável de uso de dados por app, com alerta de conexão nova e firewall. Menos detalhe que o PCAPdroid, mais fácil de ler no dia a dia. Também usa VPN local.
- **Fing** (Play Store, gratuito com premium): quem está na sua rede Wi-Fi, com nome/fabricante e portas abertas de cada aparelho. Bom pra achar intruso na rede e confirmar se o seu celular está expondo porta (cruza com o nmap da seção 2).

Como ler o resultado sem paranoia: app conhecido falando com domínio do próprio serviço e de CDN/analytics é o normal da vida moderna. O que merece investigação é app desconhecido ou de sistema genérico com envio constante pra domínio que não combina com nada, conexão em horário morto com volume de upload, e destino em país/serviço sem relação com o que você usa. Um destino estranho sozinho não prova infecção; padrão repetido + app estranho + permissão abusiva, juntos, provam que vale resetar.

## 4. Scanner de malware

- **Google Play Protect:** já vem ligado; force uma verificação em Play Store → perfil → Play Protect → Verificar. É a primeira linha e bloqueia amostra conhecida (inclusive as do TZRat citado acima). Não desligue "pra instalar um APK rapidinho" — é assim que o problema entra.
- **Malwarebytes** (Play Store, verificação gratuita): scanner comercial respeitável, bom segundo olhar, inclusive pra stalkerware conhecido. Rode, veja o relatório, e não precisa manter assinatura se não quiser.
- **Hypatia** (F-Droid, AGPL): scanner livre e offline baseado em assinaturas estilo ClamAV, historicamente bom contra stalkerware comum. **Ressalva verificada em 2026-12-29:** o projeto foi arquivado em dezembro de 2024 e a última versão é dessa época — assinatura pode estar velha. Serve como olhar extra, nunca como única prova.
- Regra de leitura: scanner limpo = "nada conhecido foi achado", não "está limpo". Scanner apontando algo = leve a sério, pesquise o nome da detecção e, na dúvida, reset.

## 5. Ir fundo: MVT da Amnesty (suspeita séria)

O **Mobile Verification Toolkit** ([docs.mvt.re](https://docs.mvt.re/en/latest/android/methodology/), Amnesty International Security Lab) é a ferramenta forense que confirmou infecções de Pegasus e similares. Ele **não é antivírus**: compara artefatos coletados do aparelho com indicadores de comprometimento (IOC) de campanhas de spyware já documentadas. No Android atual, a coleta é feita com a ferramenta companheira **AndroidQF** e a análise com `mvt-android check-androidqf <pasta>`; análise direta via ADB foi removida, backup via `adb backup` só cobre basicamente SMS, e no Windows o caminho é WSL. É ferramenta de investigador: pede tempo, cabo, Python e leitura de relatório.

Limites que a própria Amnesty declara: Android oferece menos fonte forense completa que iOS, indicador público não prova aparelho limpo, e depender só disso gera falsa sensação de segurança. Use MVT quando houver motivo concreto (jornalista, ativista, ameaça dirigida, evidência nas checagens acima) — pro uso comum, as seções 1–4 e um reset bem feito valem mais.

## 6. Celular comprado usado ou "já infectado": o procedimento

1. **Antes de logar em qualquer conta sua**, faça a checagem manual da seção 1. Se já logou, troque as senhas de outro aparelho.
2. **Reset de fábrica** (Configurações → Sistema → Opções de redefinição → Apagar todos os dados) e configure **como novo**, sem restaurar backup do dono anterior. Reset apaga app e dado de usuário — resolve a imensa maioria dos casos.
3. **Confira o básico pós-reset:** Play Protect ligado, sistema e apps atualizados, depuração desligada, nenhum app estranho pré-instalado que não desinstala, bootloader bloqueado (aparelho com bootloader desbloqueado ou "custom ROM" de origem desconhecida não é confiável pra banco).
4. **Se a desconfiança continua** (app de sistema estranho que volta após reset, comportamento esquisito, aparelho de marca/modelo falsificado): reinstale a **imagem oficial do fabricante** pelo método oficial dele, ou devolva/troque o aparelho. Firmware adulterado sobrevive a reset comum, e nenhuma ferramenta desta página conserta isso.
5. Só depois disso: contas, banco, autenticação em dois fatores — e senha nova, não a mesma de antes.

## Resumo de bolso

Pareamento de depuração que você não fez, acessibilidade/admin de app estranho, porta 5555 aberta e sessão de conta alheia são os quatro sinais que importam. PCAPdroid mostra pra onde cada app fala; Fing/nmap mostram quem está na rede e o que o celular expõe; Play Protect + Malwarebytes são o scanner; MVT é forense pra suspeita séria. Nada prova 100% limpo — e celular em que você não confia se resolve com reset/imagem oficial ou troca, não com mais um app "antivírus milagroso".
