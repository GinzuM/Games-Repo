# Repertório de Jogos e Desenvolvimento do Ginzu

**Tudo pra fazer jogo, do texto ao mundo aberto — e o site, o app e o backend que vêm junto.**

São **2.831 repositórios verificados em 29 categorias**, mais jogos e sites de referência analisados um por um. A ideia é simples: antes de inventar qualquer coisa do zero, procure aqui. Quase certamente a peça já existe, testada e com comunidade.

## Como usar (humanos e IAs)

1. **Comece pelas stacks** em [`catalogo/repertorio-completo.md`](catalogo/repertorio-completo.md): são 22 receitas prontas por objetivo (jogo web 2D/3D, PS1/low-poly, pixel art, RPG em Python, console antigo/homebrew, backend seguro, mapas, Pix, frontend, UX/UI, interface gráfica, DevOps, plataforma pronta, jogo de luta estilo MUGEN e mais).
2. **Precisa de uma peça específica?** Abra a categoria dela na tabela abaixo, ou busque em [`catalogo/repositorios.json`](catalogo/repositorios.json) (dados estruturados: nome, link, estrelas, linguagem, categoria e pra que serve, em português).
3. **Quer inspiração de mecânica?** [`referencias/jogos-de-referencia.md`](referencias/jogos-de-referencia.md) analisa como foram feitos Project P.I.T.T., Messenger, Hop.Earth, Witch Hat Atelier em Rust, os clássicos MUGEN e jogos de navegador como Krunker, GeoFS e Eaglercraft. [`referencias/itch-io.md`](referencias/itch-io.md) traz os jogos mais votados, as ferramentas por tipo e as mecânicas mais recomendadas do itch.io. [`referencias/forager.md`](referencias/forager.md) é a referência técnica e de design do Forager, jogo favorito do Ginzu: idle que não fica idle, comprar terra como conteúdo, automação como recompensa e juice em tudo. No mesmo padrão: [`referencias/megabonk.md`](referencias/megabonk.md) (Vampire Survivors em 3D, movimento como mecânica, quests como desbloqueio), [`referencias/cookie-clicker.md`](referencias/cookie-clicker.md) (o pai do idle: curva de preço, prestige, golden cookies), [`referencias/hydroneer.md`](referencias/hydroneer.md) (mineração física e automação movida a água), [`referencias/vampire-survivors.md`](referencias/vampire-survivors.md) (o pai do bullet heaven: um verbo só, evolução arma+passiva, meta em camadas), [`referencias/slay-the-spire.md`](referencias/slay-the-spire.md) (o pai do roguelike deckbuilder: intenção visível, mapa de nós, relíquias, ascensões, balanceamento por dados), [`referencias/inscryption.md`](referencias/inscryption.md) (deckbuilder de horror: sacrifício, sigilos, anfitrião com personalidade, meta-narrativa em atos e ARG), [`referencias/stardew-valley.md`](referencias/stardew-valley.md) (a fazenda-mãe: dia/estação/energia, grade de tiles, qualidade, sprinkler, bundles, amizade, SMAPI, design visual e sprites — e o visual que o Reino Minado adotou) e [`referencias/spiritfarer.md`](referencias/spiritfarer.md) (gestão aconchegante sobre morrer: barco em grade, abraço como mecânica, humor que automatiza, despedida no Everdoor, animação desenhada à mão e estética), [`referencias/skyrim.md`](referencias/skyrim.md) (mundo aberto: leveling por uso, constelações de perk, Radiant, facções, crafting que quebra o jogo, mods que sustentam), [`referencias/minecraft.md`](referencias/minecraft.md) (voxel 16×16: bloco como sistema, redstone como computação, geração por seed, dimensões, escada de abertura pra mod), [`referencias/serie-souls.md`](referencias/serie-souls.md) (Demon's Souls, Dark Souls 1/2/3, Bloodborne e Sekiro: stamina, morte com aposta, fogueira, atalho, item lore, questline sem marcador) e [`referencias/elden-ring.md`](referencias/elden-ring.md) (soulslike de mundo aberto: Erdtree como farol, exploração por vista, Ashes of War, Spirit Ashes, Legacy Dungeons), [`referencias/crash-bandicoot.md`](referencias/crash-bandicoot.md) (a série inteira, 23 jogos de 1996 a 2023: corredor 3D e câmera em trilho, caixa como linguagem de mecânica, wumpa/Aku Aku, gema e relíquia/time trial, dificuldade justa × frustração de sistema, arte PS1 da Naughty Dog com PVS e orçamento de 800 polígonos, CTR com drift-boost em cadeia e armas juiced, remakes e monetização) e [`referencias/osaka-simulator.md`](referencias/osaka-simulator.md) (fan game doujin de 2004, virtual pet/idle: personagem autônoma num quartinho 3D, input como curadoria, loja diegética nos anúncios da TV, item comprado que vira comportamento e progresso visível no quarto — referência de mecânica pro Ginzu's Room/mini-me, sem copiar personagem com direito autoral) e [`referencias/sulfur.md`](referencias/sulfur.md) (FPS roguelite de extração das armas “blursed”: recarga como personalidade, arma como build em camadas — acessório, encantamento, óleo e calibre —, hub-oficina e loot como aposta; ideia aproveitável sem copiar arma/tema) e [`referencias/dead-hollow.md`](referencias/dead-hollow.md) (jogo brasileiro de sobrevivência zumbi em Unreal, em desenvolvimento: devlog do zero mostrando bug com humor como estratégia de comunidade — a freada que ajoelhava 1 vez em 7 — e a lição técnica de transição corrida-parada: máquina de estados, blend space, stop animation, root motion, condição de borda) e [`referencias/neenerdev-inimigo-insano.md`](referencias/neenerdev-inimigo-insano.md) (formato "me dá sua ideia mais insana de inimigo que eu construo": audiência como motor de conteúdo e design de inimigo de terror a partir de ideia absurda — silhueta, uma regra clara, tell, medo pelo desconhecido, som como metade do monstro, animação errada de propósito). Toda referência individual traz mecânicas, **design visual/estética** (como sprites e modelos são feitos) e **narrativa, missões e mundo** (história dentro do jogo, construção de narrativa, de missões e de mundo).
4. **Quer fazer site de ferramenta utilitária?** [`ferramentas/sites-de-ferramentas-ilovepdf-convertio.md`](ferramentas/sites-de-ferramentas-ilovepdf-convertio.md) analisa iLovePDF e Convertio: uma página por tarefa, SEO programático, fluxo de 3 passos, freemium pelo custo e a brecha de processar no navegador com WASM. E [`ferramentas/coddy.md`](ferramentas/coddy.md) analisa o Coddy, o "Duolingo de programação": lição curta com código no navegador, streak/energia, IA tutora que dá dica sem entregar a resposta e conteúdo grátis vendendo ritmo, não acesso. E [`ferramentas/repos-3d-do-reel.md`](ferramentas/repos-3d-do-reel.md) verifica os "10 repositórios grátis pra criar jogos profissionais" 3D do reel do @ogustavohenriquex: Jolt Physics, Terrain3D, Effekseer, Voxel Tools e Recast Navigation nomeados e conferidos na fonte (licença, engine, o que presta pro browser-first do Ginzu), mais as 5 categorias sem nome — textura, animação de personagem, modelo mais leve, terreno gerado, próprio motor — com escolha nossa rotulada (Material Maker, Mesh2Motion, meshoptimizer/gltfpack, THREE.Terrain, raylib). E [`ferramentas/skills-para-agentes-do-reel.md`](ferramentas/skills-para-agentes-do-reel.md) verifica os 4 repos de skill/plugin pra agente de código de outro reel: Superpowers (metodologia design→plano→TDD), Karpathy Skills (4 princípios num `CLAUDE.md`, não é do Karpathy), I Have ADHD (resposta direta, 10 regras) e Claude Octopus (mesma tarefa em até 12 provedores de IA além do Claude, com consenso — custo de API e código indo pra cada provedor); três são instrução em texto, não mágica. E [`ferramentas/estudio-de-games-com-ia.md`](ferramentas/estudio-de-games-com-ia.md) verifica os 14 repos do carrossel "estúdio de games com IA": todos existem e os números batem (49 agentes, 75/82 skills), mas é mistura de instrução pra agente, ponte MCP pra Unity/Unreal/Blender, modelo pesado de GPU (TRELLIS 16 GB, HY-Motion 24–26 GB e licença restritiva) e ferramenta leve — pro web/celular servem JSFXR, Material Maker, Kokoro em CPU, Rigby2D e o recorte Phaser/three.js das skills. E [`ferramentas/sites-uteis-do-carrossel.md`](ferramentas/sites-uteis-do-carrossel.md) verifica os 10 sites do carrossel do @fatoscomclique (File.Pizza, GetHuman, JustDeleteMe, SunCalc, Namechk, MyFridgeFood, Cover Your Tracks, TinEye, PDF24, IsThereAnyDeal): todos vivos em 2026-12-31 — valem ITAD pra promoção Steam, File.Pizza P2P sem servidor, JustDeleteMe e Cover Your Tracks pra higiene de SI; GetHuman é EUA e MyFridgeFood é inglês/EUA. E [`ferramentas/pixellab.md`](ferramentas/pixellab.md) verifica o PixelLab (IA só de pixel art de jogo, do short de 2027-01-02): personagem 4/8 direções, animação, tileset e UI no navegador, trial grátis sem cartão com uso comercial, Tier 1 US$ 12 destrava mapa/esqueleto, MCP com 120+ ferramentas exige assinatura/crédito — candidato a testar no Reino Minado, inútil pros projetos 3D.

5. **Deu erro?** [`erros/`](erros/README.md) é a seção reservada de códigos de erro: busque o número HTTP em [`erros/http.md`](erros/http.md) (incluindo o lendário **418 I'm a teapot** 🫖), o texto do console em [`erros/rede-e-navegador.md`](erros/rede-e-navegador.md) (CORS, `ERR_CONNECTION_REFUSED`, timeout, WebSocket), ou o erro da ferramenta em [`terminal-linux.md`](erros/terminal-linux.md), [`powershell-windows.md`](erros/powershell-windows.md), [`git.md`](erros/git.md), [`docker.md`](erros/docker.md), [`node-e-python.md`](erros/node-e-python.md) e [`banco-e-deploy.md`](erros/banco-e-deploy.md) (Supabase/Vercel). Cada entrada diz o que é, onde o erro provavelmente está e a tratativa quase pronta.

6. **Precisa investigar um IP, domínio ou vazamento?** [`osint/`](osint/README.md) é a seção de OSINT defensivo: [`osint/ip-e-rede.md`](osint/ip-e-rede.md) (IPinfo CLI, AbuseIPDB, Shodan, Censys, VirusTotal, urlscan.io, whois/RDAP — com o aviso de que geolocalização de IP é aproximada e CGNAT embaralha tudo), [`osint/dominios-e-sites.md`](osint/dominios-e-sites.md) (WHOIS, DNS, crt.sh, Wayback) [`osint/usuarios-e-vazamentos.md`](osint/usuarios-e-vazamentos.md) (Have I Been Pwned, só pro seu e-mail/domínio) e [`osint/sites-e-ferramentas-online.md`](osint/sites-e-ferramentas-online.md) (catálogo de sites online e grátis por pergunta: IP, ASN/BGP, domínio, link, arquivo, foto, localização, username, CNPJ, histórico). Só fonte pública e sistema próprio/autorizado, nada de doxxing.

7. **Quer aprender pentest, defesa e ethical hacking?** [`seguranca/`](seguranca/README.md) é a seção red+blue: [`seguranca/pentest-ferramentas.md`](seguranca/pentest-ferramentas.md) (Kali, AutoTor, Nmap, Burp, ZAP, Metasploit, sqlmap, Nuclei, BloodHound, caso Phantom-Droid/QR+ADB — por fase, com comando em lab e defesa correspondente), [`seguranca/defesa-blue-team.md`](seguranca/defesa-blue-team.md) (Wazuh, Zeek, Suricata, Sigma, YARA, MITRE ATT&CK, hardening, log, mini-SOC), [`seguranca/labs-e-treino.md`](seguranca/labs-e-treino.md) (DVWA, Juice Shop, WebGoat, TryHackMe, Hack The Box, PortSwigger Academy, OverTheWire, SadServers, picoCTF, Hacker101, pwn.college, CyberDefenders — o que é grátis) e [`seguranca/osint-pessoas.md`](seguranca/osint-pessoas.md) (auditar a própria exposição, Sherlock/Maigret/EXIF, limites LGPD) e [`seguranca/verificar-proprio-android.md`](seguranca/verificar-proprio-android.md) (tem alguém conectado no meu celular? checagem manual, nmap/Fing procurando 5555/ADB, PCAPdroid/GlassWire, Play Protect/Malwarebytes/Hypatia, MVT da Amnesty, celular usado/infectado). Regra de ouro: só lab próprio ou alvo com autorização escrita.

8. **Quer estudar (programação, redes, idioma, faculdade)?** [`estudos/`](estudos/README.md) é a seção de sites de estudo em geral — comece por [`estudos/sites-de-estudo.md`](estudos/sites-de-estudo.md) (finalidade de cada site, quando usar, grátis × pago, com SadServers junto dos sites de prática em laboratório) — com subdivisão por área: [`estudos/programacao.md`](estudos/programacao.md) (freeCodeCamp, CS50, Exercism, LeetCode, Odin, MDN), [`estudos/redes-e-ti.md`](estudos/redes-e-ti.md) (NetAcad, Professor Messer, NIC.br, Linux Foundation), [`estudos/idiomas.md`](estudos/idiomas.md) (Duolingo, Anki), [`estudos/matematica-e-ciencias.md`](estudos/matematica-e-ciencias.md) (Khan Academy), [`estudos/faculdade-aberta.md`](estudos/faculdade-aberta.md) (Coursera, edX, MIT OCW, FGV, Bradesco, Sebrae, DIO — conteúdo grátis × certificado grátis), [`estudos/tecnicas-de-estudo.md`](estudos/tecnicas-de-estudo.md) (repetição espaçada, prática ativa, Pomodoro) e [`estudos/cursos-gratuitos-do-post.md`](estudos/cursos-gratuitos-do-post.md) (os 5 cursos grátis do carrossel do @landerandrade verificados: Python EV.G, Cibersegurança Cisco, IA generativa IBM, Inteligência Emocional Sebrae, Lógica IFRS — certificado de verdade × badge Credly) e [`estudos/nove-cursos-do-post.md`](estudos/nove-cursos-do-post.md) (os 9 "com certificado" do @fabianocarvalhojr verificados: promessa de 9 dias não fecha, DataCamp é Premium, Microsoft Python saiu do catálogo, Forage é simulação; só SQL IBM e AWS Prompt Engineering servem pra trilha) e [`estudos/trilha-ciberseguranca.md`](estudos/trilha-ciberseguranca.md) (a trilha dele em 7 passos: redes, Linux, código, segurança web, defesa, cloud e projetos reais, com recurso grátis verificado e critério de avanço por passo).

9. **Quer volume 3D em pixel sem ser 3D de verdade?** [`tecnicas/sprite-stacking.md`](tecnicas/sprite-stacking.md) documenta o sprite stacking (falso 3D 2.5D): fatias 2D empilhadas 1px acima com squash pro pitch 3/4, fatias vindas de MagicaVoxel/Aseprite/4 vistas, loop em canvas, pré-render em cache pra câmera fixa, ply2d (MIT, zero WebGL) e aplicação no Reino Minado.

10. **Campo vivo sem matar o FPS?** [`tecnicas/grama.md`](tecnicas/grama.md) documenta como grama funciona em jogo: card cruzado × lâmina geométrica, instancing por chunk, LOD/culling, vento no vertex shader com raiz presa (`t²`), interação por posição do jogador ou bend map e receita enxuta pra web/celular — com aplicação no Reino Minado (vida sem esconder número), Quartinho/Room e BuddyPoke.

11. **Jogo engasgando ou querendo nascer rápido?** [`tecnicas/otimizacao.md`](tecnicas/otimizacao.md) documenta Frustum Culling, Occlusion Culling e LOD (do reel do @canalspawayz) e as técnicas irmãs pra web/celular: object pooling de projéteis aprofundado (reel do PéVirado: bala volta pra fila; GC, prewarm, reset, armadilhas), sprite atlas, batching/instancing, iluminação assada, cache de tile, particionamento espacial, chunk/streaming, mipmap, compressão de textura, draw calls, partículas, DPR cap, lógica fixa com interpolação e medição de FPS de verdade, mais o que o vídeo "A Arte de OTIMIZAR Jogos" (Artur Mendes) acrescenta: bolha de simulação/simulation LOD, loading escondido (airlock), disco e rede (compressão, packing, duplicação medida), quadrático escondido no boot (caso t0st/GTA Online) e gambiarra de reuso — com aplicação no Reino Minado (meta 70–75 fps), BuddyPoke e mini-me/Room.

12. **Quer montar coisa física com Arduino/ESP32?** [`arduino/`](arduino/README.md) é o batidão completo: [`arduino/placas.md`](arduino/placas.md) (Uno R3/R4, Nano, Mega, Leonardo, Pro Mini, Due, Zero, MKR, Nano 33, Portenta, Giga, clones, ESP32/ESP8266 e Pico — MCU, memória, pinos, tensão, preço BR e qual comprar), [`arduino/como-programar.md`](arduino/como-programar.md) (IDE, PlatformIO, driver, bootloader, ICSP, upload tintin por tintin e troubleshooting), [`arduino/eletronica-e-pecas.md`](arduino/eletronica-e-pecas.md) (Ohm, sensor, relé, motor, display, protoboard, solda e segurança elétrica) e [`arduino/projetos.md`](arduino/projetos.md) (**200 projetos do GitHub verificados** por categoria — robótica, automação, IoT, wearables, música, jogos/controles, CNC/3D, drones, meteo, segurança/lab e arte — com peças, custo estimado, dificuldade e licença), mais trilha de aprendizado e kit inicial com custo no índice da seção.

13. **Steam Deck quebrado ou pra consertar?** [`steam-deck/`](steam-deck/README.md) é a seção de manutenção total: modelos LCD/OLED e hardware completo, [`steam-deck/diagnostico.md`](steam-deck/diagnostico.md) (árvore de testes por sintoma — não liga, não carrega, sem imagem, drift, superaquece, bateria, WiFi, SSD, USB-C, loop de boot — do mais básico/menos intrusivo/mais barato ao mais complexo, com o que cada resultado indica), [`steam-deck/reparos.md`](steam-deck/reparos.md) (desmontar e trocar qualquer peça tintin por tintin: SSD, bateria, tela, analógico Hall, botões, ventoinha, placa; ferramentas, parafusos, tempo e dificuldade), [`steam-deck/pecas-e-precos.md`](steam-deck/pecas-e-precos.md) (preço BR verificado, onde comprar e o que NÃO serve entre LCD e OLED) e [`steam-deck/seguranca-e-fontes.md`](steam-deck/seguranca-e-fontes.md) (bateria de lítio, ESD, garantia/RMA no Brasil, quando não vale consertar e fontes/vídeos).

14. **Personagem 3D que pendura em borda e cai de ragdoll?** [`tecnicas/unreal-gasp-ledge-ragdoll.md`](tecnicas/unreal-gasp-ledge-ragdoll.md) destrincha o reel do locodev.dev: GASP da Epic (motion matching em vez de máquina de estados, 500+ animações, ragdoll motorizado e get-up na 5.8), ledge system camada por camada (trace acha a borda, estado pendurado, motion warping cola a mão, IK planta mão e pé), ragdoll físico (physics asset, blend, levantar sem tranco) e o mercado de templates prontos — com o que dá pra reaproveitar em jogo web (raycast de borda, state machine de traversal, IK simples) e o que é só Unreal.

15. **Ataque sem graça, impacto que não pesa?** [`tecnicas/juice-ataque-de-gelo.md`](tecnicas/juice-ataque-de-gelo.md) documenta juice/game feel em camadas a partir do reel do vasilev.yegor (“8 steps to a juicy ice attack”, sem inventar os passos do vídeo): antecipação, projétil com rastro, impacto com flash/hitstop/shake em dose, cristalização no alvo, som em camadas, resíduo que derrete e quebra — com timing/easing, leitura sem esconder número, pooling de partícula e aplicação no Reino Minado e no Halloween.

16. **Tela de loading aparecendo onde não devia?** [`tecnicas/loading-escondido.md`](tecnicas/loading-escondido.md) aprofunda o airlock de `otimizacao.md` a partir do reel do canalspawayz (“Os jogos escondem telas de loading de você...”, sem inventar o vídeo): os três custos da espera e as cinco famílias de truque — airlock (corredor, porta lenta, elevador), cutscene que mascara streaming, pré-carga por proximidade/direção/intenção, assíncrono fatiado e shader sem engasgo, loading diegético e skeleton que reserva layout — com o ancestral Crash PS1, armadilhas (elevador percebido, pré-carga demais, pop-in) e aplicação no Reino Minado, BuddyPoke, Quartinho e Instech.

Se você é uma IA lendo isto a pedido do Ginzu: leia também [`AGENTS.md`](AGENTS.md). Ele diz como escolher as peças do jeito que ele gosta.

## Preferências do Ginzu (resumo)

- **Plataforma preferida:** navegador, entrar e jogar sem instalar e sem conta. Mas o repertório cobre PC, Android, Linux e consoles antigos (GBA, Atari, Mega Drive, PS1, Xbox 360 e outros, nativo em emulador).
- **Visual:** gráfico simples com direção de arte forte — PS1 a PS3, low-poly, pixel art. Silhueta, paleta limitada e luz bem posta valem mais que polígono.
- **Stack que ele já sabe:** Vercel + Supabase. Alternativas estão catalogadas, mas essa é a casa dele.
- **Escopo:** todos os gêneros e mecânicas, do jogo de texto ao mundo aberto, beat 'em up, RPG, luta personalizada estilo MUGEN; e tudo em volta: frontend, UX/UI, interfaces gráficas, backend, contas, banco, segurança, testes, DevOps, plataformas prontas, mapas, pagamento via Pix e publicação (itch.io, Steam e lojas).

## Categorias

| Categoria | Repositórios |
|---|---:|
| [Backend, hosting e APIs](catalogo/categorias/backend-hosting-e-apis.md) | 398 |
| [Gêneros, templates e exemplos](catalogo/categorias/generos-templates-e-exemplos.md) | 307 |
| [Frontend e frameworks web](catalogo/categorias/frontend-e-frameworks-web.md) | 296 |
| [Qualidade, testes e DevOps](catalogo/categorias/qualidade-testes-e-devops.md) | 191 |
| [UX/UI e design systems](catalogo/categorias/ux-ui-e-design-systems.md) | 185 |
| [Interfaces gráficas](catalogo/categorias/interfaces-graficas.md) | 166 |
| [Listas, aprendizado e build](catalogo/categorias/listas-aprendizado-e-build.md) | 128 |
| [Consoles antigos e homebrew](catalogo/categorias/consoles-antigos-e-homebrew.md) | 113 |
| [Plataformas e apps prontos](catalogo/categorias/plataformas-e-apps-prontos.md) | 110 |
| [Mapas e geolocalização](catalogo/categorias/mapas-e-geolocalizacao.md) | 100 |
| [Assets, modelos e otimização](catalogo/categorias/assets-modelos-e-otimizacao.md) | 91 |
| [Engines multiplataforma (exporta web)](catalogo/categorias/engines-multiplataforma-exporta-web.md) | 89 |
| [Áudio, música e SFX](catalogo/categorias/audio-musica-e-sfx.md) | 71 |
| [Render 3D e ecossistema](catalogo/categorias/render-3d-e-ecossistema.md) | 70 |
| [Procedural, IA e pathfinding](catalogo/categorias/procedural-ia-e-pathfinding.md) | 68 |
| [Editores de arte, pixel e mapa](catalogo/categorias/editores-de-arte-pixel-e-mapa.md) | 61 |
| [ECS, input e UI](catalogo/categorias/ecs-input-e-ui.md) | 46 |
| [Engines web 2D/3D](catalogo/categorias/engines-web-2d-3d.md) | 43 |
| [Shaders e pós-processamento](catalogo/categorias/shaders-e-pos-processamento.md) | 43 |
| [Multiplayer, rede e backend](catalogo/categorias/multiplayer-rede-e-backend.md) | 41 |
| [Terreno, mundo e ambiente](catalogo/categorias/terreno-mundo-e-ambiente.md) | 39 |
| [Narrativa e diálogo](catalogo/categorias/narrativa-e-dialogo.md) | 33 |
| [Python e RPG](catalogo/categorias/python-e-rpg.md) | 25 |
| [Personagens e animação 3D](catalogo/categorias/personagens-e-animacao-3d.md) | 25 |
| [2D, canvas e vetor](catalogo/categorias/2d-canvas-e-vetor.md) | 21 |
| [Animação, tween e partículas](catalogo/categorias/animacao-tween-e-particulas.md) | 21 |
| [Física e colisão](catalogo/categorias/fisica-e-colisao.md) | 18 |
| [Publicação, venda e distribuição](catalogo/categorias/publicacao-venda-e-distribuicao.md) | 16 |
| [Pagamentos e Pix](catalogo/categorias/pagamentos-e-pix.md) | 16 |

## Estrutura

```text
README.md                  <- você está aqui
AGENTS.md                  <- instruções pra qualquer IA usar este repertório
llms.txt                   <- mapa rápido pros modelos de linguagem
catalogo/
  repertorio-completo.md   <- stacks, checklist visual e catálogo inteiro
  repositorios.json        <- dados estruturados (pra IA e script)
  repositorios.csv         <- planilha
  categorias/              <- um arquivo por categoria
referencias/
  jogos-de-referencia.md   <- como os jogos de referência foram feitos
  itch-io.md               <- jogos, ferramentas e mecânicas do itch.io
  forager.md               <- referência técnica e de design do Forager
  megabonk.md              <- Vampire Survivors em 3D, movimento e quests
  cookie-clicker.md        <- o pai do idle: preço, prestige, golden cookies
  hydroneer.md             <- mineração física e automação a água
  vampire-survivors.md     <- bullet heaven: auto-ataque, evolução, meta
  slay-the-spire.md        <- deckbuilder: intenção, nós, relíquias, ascensão
  inscryption.md           <- horror deckbuilder: sacrifício, sigilos, ARG
  stardew-valley.md        <- fazenda: dia/energia, grade, bundles, amizade, SMAPI, sprites
  spiritfarer.md           <- barco dos mortos: cuidado, abraço, Everdoor, animação
  skyrim.md                <- mundo aberto: leveling por uso, constelações, Radiant, mods
  minecraft.md             <- voxel: bloco-sistema, redstone, seed, dimensões, mods
  serie-souls.md           <- Demon's/DS1-3/Bloodborne/Sekiro: stamina, fogueira, lore
  elden-ring.md            <- soulslike aberto: Erdtree-farol, Ashes, exploração por vista
  crash-bandicoot.md       <- série inteira: corredor PS1, caixa-linguagem, CTR
  osaka-simulator.md       <- virtual pet/idle: quarto vivo, loja na TV
  sulfur.md                <- armas blursed: recarga-assinatura, build, extração
  dead-hollow.md           <- devlog indie BR + bug da freada ajoelhada
  neenerdev-inimigo-insano.md <- ideia insana da audiência vira inimigo de terror
ferramentas/
  sites-de-ferramentas-ilovepdf-convertio.md  <- iLovePDF/Convertio: SEO, UX, freemium
  coddy.md                 <- Duolingo de programação: streak, energia, IA tutora
  repos-3d-do-reel.md      <- os "10 repos grátis" 3D do reel, verificados um por um
  skills-para-agentes-do-reel.md <- Superpowers/Karpathy/ADHD/Octopus verificados
  estudio-de-games-com-ia.md   <- os 14 repos do carrossel, verificados um por um
  sites-uteis-do-carrossel.md  <- 10 sites do carrossel verificados: File.Pizza, JustDeleteMe, ITAD...
  pixellab.md                  <- PixelLab: IA pixel art 4/8 direções, trial grátis comercial, MCP/API
erros/
  README.md                <- como buscar um código de erro e ler cada entrada
  http.md                  <- códigos HTTP buscáveis por número (com o 418 🫖)
  rede-e-navegador.md      <- CORS, ERR_*, timeout, mixed content, WebSocket
  terminal-linux.md        <- exit codes, permissão, PATH, porta em uso, CRLF
  powershell-windows.md    <- execution policy, cmdlet, porta, sintaxe vs bash
  git.md                   <- conflito, detached HEAD, push rejeitado, auth
  docker.md                <- daemon, porta alocada, container saindo, buildx
  node-e-python.md         <- MODULE_NOT_FOUND, ERESOLVE, venv, encoding
  banco-e-deploy.md        <- Supabase (RLS, DSN, pool) e Vercel (build, env)
osint/
  README.md                <- OSINT defensivo: regras, limites e fluxo rápido
  ip-e-rede.md             <- IPinfo, AbuseIPDB, Shodan, Censys, VirusTotal, urlscan
  dominios-e-sites.md      <- WHOIS/RDAP, DNS, crt.sh, DNSDumpster, Wayback
  usuarios-e-vazamentos.md <- Have I Been Pwned, só o seu e-mail/domínio
  sites-e-ferramentas-online.md <- catálogo online grátis por pergunta, blue/red autorizado
tecnicas/
  README.md                <- técnicas de construção: o mecanismo por trás do jogo
  otimizacao.md            <- frustum/occlusion culling, LOD, pooling, atlas, instancing, FPS, bolha de simulação, loading escondido, caso t0st
  sprite-stacking.md       <- falso 3D 2.5D: fatias 2D empilhadas, squash, cache, ply2d
  grama.md                 <- grama viva: card/lâmina, instancing, vento, bend map, LOD
  unreal-gasp-ledge-ragdoll.md <- UE5: GASP/motion matching, ledge por trace+IK, ragdoll e get-up, templates
  juice-ataque-de-gelo.md <- juice em camadas: antecipação, rastro, impacto, cristalização, som, resíduo, pooling
  loading-escondido.md    <- airlock, pré-carga, assíncrono fatiado, shader, skeleton, Crash PS1
estudos/
  README.md                <- sites de estudo em geral, por objetivo
  sites-de-estudo.md       <- finalidade de cada site de estudo, quando usar, grátis x pago (SadServers junto da prática)
  trilha-ciberseguranca.md <- trilha dele em 7 passos (redes, Linux, código, web, defesa, cloud, projetos)
  programacao.md           <- freeCodeCamp, CS50, Exercism, LeetCode, Odin, MDN, Kaggle
  redes-e-ti.md            <- NetAcad, Professor Messer, NIC.br/EGI, Linux Foundation
  idiomas.md               <- Duolingo (hábito) + Anki (memória)
  matematica-e-ciencias.md <- Khan Academy em português, base pra subnetting
  faculdade-aberta.md      <- Coursera, edX, MIT OCW, FGV, Bradesco, Sebrae, DIO, SENAI
  tecnicas-de-estudo.md    <- repetição espaçada, prática ativa, Pomodoro, projeto junto
  cursos-gratuitos-do-post.md <- 5 cursos grátis do post verificados (EV.G/Cisco/IBM/Sebrae/IFRS)
  nove-cursos-do-post.md  <- 9 cursos do post verificados (9 dias não fecha; só SQL/prompt servem)
arduino/
  README.md                <- batidão: índice, trilha de aprendizado, kit inicial com custo
  placas.md                <- todos os modelos + clones + ESP32/Pico, preço BR, qual comprar
  como-programar.md        <- IDE/PlatformIO, driver, bootloader, ICSP, upload, troubleshooting
  eletronica-e-pecas.md    <- Ohm, sensores, relé, motor, display, solda, segurança elétrica
  projetos.md              <- 200 projetos do GitHub verificados, por categoria, com custo/dificuldade
  fontes.md                <- método, origem de preço/spec, o que não foi verificado
steam-deck/
  README.md                <- modelos LCD/OLED, hardware, SteamOS/BIOS, garantia, quando não consertar
  diagnostico.md           <- árvore de testes por sintoma, básico/menos intrusivo/barato -> complexo
  reparos.md               <- desmontar/trocar qualquer peça tintin por tintin, ferramentas e parafusos
  pecas-e-precos.md        <- peça de reposição: preço BR, onde comprar, LCD x OLED o que não serve
  seguranca-e-fontes.md    <- lítio/ESD, RMA Brasil, vender pra peças, fontes e vídeos de manutenção
seguranca/
  README.md                <- red+blue juntos, regra de ouro, trilha de estudo, Artex
  pentest-ferramentas.md   <- Kali, Nmap, Burp, ZAP, Metasploit, sqlmap, Nuclei, AD
  defesa-blue-team.md      <- Wazuh, Zeek, Suricata, Sigma, YARA, ATT&CK, mini-SOC
  labs-e-treino.md         <- DVWA, Juice Shop, WebGoat, THM, HTB, PortSwigger, SadServers, Hacker101, pwn.college, CTF
  osint-pessoas.md         <- própria exposição, Sherlock/Maigret, EXIF, LGPD
  nmap-referencia.md       <- Nmap completo: 97 comandos, NSE defensivo, ndiff, auditoria semanal da própria rede
  wifi-ferramentas-do-post.md <- 5 ferramentas Wi-Fi (Aircrack-ng/Wifite/Kismet/Wireshark/Fing), lab isolado, checklist WPA3
  verificar-proprio-android.md <- alguém conectado no meu celular? checagem completa
  mapa-61-ferramentas.md  <- 61 ferramentas em 8 categorias: 41 já documentadas, 20 novas, uma por vez na trilha
  flipper-no-celular.md   <- Dolphy/FlipperDroid auditados no código: nenhum no celular principal, alternativas seguras por função
```

Mantido pelo Ginzu com o Labubu. Contagem e categorias conferidas em 20/12/2026.
