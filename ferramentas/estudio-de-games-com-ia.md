# "Estúdio de games com IA" — os 14 repositórios do carrossel, verificados

Origem: carrossel do @guilhermemorais.ia que o Ginzu mandou em 2026-12-31 ("14 repositórios que transformam seu agente de IA num estúdio de games"). Verificado em 2026-12-31 no GitHub público (existência, dono, licença, atividade) e nos requisitos oficiais de hardware dos modelos.

**Resumo honesto antes do detalhe:** os 14 existem de verdade — não é lista fantasma. Mas "estúdio" é marketing: são quatro coisas diferentes misturadas. (1) **Instrução pra agente** (01, 02): texto que muda como a IA trabalha, custo em token. (2) **Ponte MCP pra editor desktop** (03, 04, 06) e um app desktop que orquestra agentes (05): só servem se você usa Unity/Unreal/Blender no PC. (3) **Modelo de IA pesado** (07, 08, 09, 12): gera 3D/rig/animação/música, mas pede GPU NVIDIA de 16 a 26 GB de VRAM nos três primeiros — fora da realidade de quem faz jogo web no celular. (4) **Ferramenta leve que serve hoje** (10, 11, 13, 14): animação 2D, textura procedural, SFX no navegador e voz que roda em CPU. Pro Ginzu, o ganho real está no grupo 4 e nas ideias do grupo 1; o resto é guardar pra quando houver PC com GPU ou migração de engine.

| # | Repo | Dono | Licença | Serve pro Ginzu hoje? |
|---|---|---|---|---|
| 01 | [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | Donchitos | MIT | Ideias sim, instalar inteiro não |
| 02 | [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | gamedev-skills | Apache-2.0 | Sim, recortado (Phaser/three.js) |
| 03 | [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp) | CoplayDev | MIT | Só se for pra Unity |
| 04 | [chongdashu/unreal-mcp](https://github.com/chongdashu/unreal-mcp) | chongdashu | **sem licença declarada** | Não (e parado desde 2025-04) |
| 05 | [genex-games/genex-desktop](https://github.com/genex-games/genex-desktop) | genex-games | MIT | Observar; cedo e desktop |
| 06 | [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | ahujasid | GPL-3.0 | Só se for pra Blender |
| 07 | [microsoft/TRELLIS](https://github.com/microsoft/TRELLIS) | Microsoft | MIT | Não local (16 GB VRAM; TRELLIS.2 pede 24) |
| 08 | [VAST-AI-Research/UniRig](https://github.com/VAST-AI-Research/UniRig) | VAST-AI-Research | MIT | Não local (código de pesquisa, GPU) |
| 09 | [Tencent-Hunyuan/HY-Motion-1.0](https://github.com/Tencent-Hunyuan/HY-Motion-1.0) | Tencent Hunyuan | Licença comunitária própria | Não (24–26 GB VRAM) |
| 10 | [jaisurya-dev-art/rigby2d](https://github.com/jaisurya-dev-art/rigby2d) | jaisurya-dev-art | Apache-2.0 | Sim, se animar sprite 2D |
| 11 | [RodZill4/material-maker](https://github.com/RodZill4/material-maker) | RodZill4 | MIT | Sim (já era escolha nossa) |
| 12 | [ACE-Step/ACE-Step-1.5](https://github.com/ACE-Step/ACE-Step-1.5) | ACE Studio + StepFun | MIT | Talvez (4–6 GB VRAM no modo leve) |
| 13 | [grumdrig/jsfxr](https://github.com/grumdrig/jsfxr) | grumdrig | Unlicense | Sim, já está no catálogo |
| 14 | [hexgrad/kokoro](https://github.com/hexgrad/kokoro) | hexgrad | Apache-2.0 (pesos) | Sim (roda em CPU, tem português) |

Estrela/fork mudam todo dia e estão inflados pelo ciclo de hype de agente; não use como critério. Atividade conferida na data: quase todos com push em dezembro de 2026, exceto Unreal MCP (2025-04), jsfxr (2023, mas é ferramenta acabada) e UniRig (2026-06).

---

## Grupo 1 — Instrução pra agente (texto, não mágica)

### 01. Claude Code Game Studios — 49 agentes e 75 skills, conferido

- **O que é:** framework de agentes/skills que simula a hierarquia de um estúdio (diretor, produtor, programadores, artistas, QA) dentro do Claude Code. Os números do post batem com a descrição oficial do repo: **49 agentes, 75 skills de workflow**.
- **Alegação × realidade:** 49 "agentes" são 49 arquivos de instrução com persona e responsabilidade; quem trabalha continua sendo um modelo só, lendo contexto. O custo é o mesmo do Superpowers (ver `skills-para-agentes-do-reel.md`): mais contexto, mais token, mais espera, e instrução brigando com instrução em projeto pequeno.
- **Pro Ginzu:** roubar as ideias (papel de QA que verifica no aparelho, produtor que corta escopo, artista que valida visual antes) vale mais que instalar o estúdio inteiro pra ajustar HUD de jogo web. Projeto grande do zero, talvez; iteração por print, não.

### 02. Gamedev Agent Skills — 82 skills, conferido, e tem Phaser/three.js

- **O que é:** coleção de skills de gamedev pra Claude Code, Codex, Cursor e outros. O número bate: **82 skills**, cobrindo Godot, Unity, Unreal, Bevy, **Phaser e three.js** — ou seja, tem pedaço feito pra stack web do Ginzu, diferente do resto da lista.
- **Pro Ginzu:** é o item do grupo 1 com uso mais direto: recortar só as skills de Phaser/three.js/web e ignorar as de engine desktop. Como toda skill, é texto: funciona enquanto o modelo obedece.

## Grupo 2 — Ponte MCP e app desktop (só com o editor no PC)

MCP aqui significa: um servidor local que deixa o agente de IA **clicar dentro do editor** (mexer em cena, asset, script) em vez de só escrever arquivo. Sem o editor instalado e aberto, não há o que controlar.

### 03. Unity MCP (CoplayDev) — o mais sólido dos três

MIT, ativo (push no dia da verificação), ponte entre assistente de IA e Unity Editor: gerenciar asset, controlar cena, editar script. Se um dia o Ginzu migrar pra Unity, é este. Hoje, com jogo web, é peso morto.

### 04. Unreal MCP — o elo fraco da lista

O repo mais conhecido com esse nome, chongdashu/unreal-mcp, está **sem licença declarada** e sem push desde abril de 2025. Sem licença = sem permissão de uso por padrão, por mais que o código esteja público. Existem forks e alternativas mais novas, mas o post não diz qual — e Unreal é a engine mais pesada das três pra máquina modesta. **Descartar** até haver um projeto Unreal de verdade e um MCP mantido e licenciado.

### 05. Genex — app desktop que orquestra agentes, cedo demais pra adotar

MIT, ativo, app desktop (macOS Apple Silicon, Linux, Windows preview sem assinatura) que usa a assinatura de IA que você já paga (Claude Code, Codex, Cursor...) com agente principal + workers + revisores, construindo em Unreal, Unity, Godot, Roblox ou Three.js, com geração de asset via serviços pagos por geração (Meshy, Tripo, ElevenLabs, fal) e publicação web. O próprio projeto se declara **cedo, com arestas**. Pro Ginzu: interessante de observar porque tem caminho Three.js/web, mas hoje troca o fluxo que já funciona (agente + print + veredito) por um app desktop imaturo com custo por asset gerado. Guardar, não adotar.

### 06. Blender MCP (ahujasid/mcp-for-blender) — popular, GPL, desktop

GPL-3.0, ativo, plugin comunitário (não é da Blender Foundation) pra controlar o Blender com LLM. Se o Quartinho ou o Labubu 3D um dia pedirem modelagem séria no Blender, é a ponte. Licença GPL importa se for redistribuir ferramenta derivada; usar pra gerar modelo próprio, não. Hoje: guardar.

## Grupo 3 — Modelo pesado (GPU de verdade ou nada)

### 07. Microsoft TRELLIS — imagem vira 3D, 16 GB de VRAM no mínimo

MIT (código e pesos), modelo de geração 3D a partir de imagem/texto (mesh, Gaussian splat, radiance field), CVPR'25. Requisito oficial: **GPU NVIDIA com pelo menos 16 GB**, testado em A100/A6000, Linux. O sucessor TRELLIS.2 (4B, materiais PBR) pede **24 GB**. Qualidade é real, mas localmente está fora; o caminho prático pro Ginzu seria demo hospedada ou serviço pago por geração, exportando glTF leve e otimizando com gltfpack (ver `repos-3d-do-reel.md`) — e mesmo assim modelo gerado costuma vir pesado e com topologia suja pra low-poly PS1, que é justamente o estilo dele. Promessa de post pra realidade dele.

### 08. UniRig — rig automático, código de pesquisa

MIT, SIGGRAPH 2025, "um modelo pra rigar todos": gera esqueleto e skinning pra mesh 3D arbitrária. É código de pesquisa da VAST-AI-Research, pensado pra GPU NVIDIA e pipeline 3D desktop; sem o modelo 3D pronto e sem GPU, não entra no fluxo web. Se um dia houver personagem 3D pra animar (Quartinho), a alternativa leve já documentada é Mesh2Motion no navegador. Guardar como referência, não como ferramenta.

### 09. Tencent HY-Motion — texto vira animação, 24–26 GB de VRAM

Modelo texto→movimento humano 3D (DiT + flow matching), 1.0B padrão e 0.46B Lite. Requisito oficial: **26 GB de VRAM** (Lite: 24 GB), mais encoders de texto grandes. Licença **comunitária própria da Tencent**, não é MIT/Apache: exclui UE, Reino Unido e Coreia do Sul e pede licença separada acima de certo tamanho de produto. É o item mais pesado e mais restrito da lista. **Descartar** pra realidade do Ginzu; animação de personagem web continua sendo sprite, rig 2D (item 10) ou biblioteca pronta.

### 12. ACE-Step — música gerada, o único pesado que quase cabe

MIT (código e pesos da linha 1.5), gera música completa com vocal a partir de descrição e letra. O modo leve (DiT 2B sem o modelo planejador) roda em **menos de 4 GB de VRAM**; com planejador, 6–8 GB; o XL pede 12 GB com offload e 20 GB confortável. Ou seja: num PC com GPU modesta de 6–8 GB, dá pra gerar trilha de jogo localmente com licença limpa pra uso comercial — o que não dá é no celular. Qualidade e "dados de treino licenciados" são alegação dos desenvolvedores, não verificada aqui. Guardar pra quando houver PC/GPU; até lá, chiptune (Furnace/MilkyTracker) e biblioteca livre seguem no catálogo.

## Grupo 4 — Serve hoje

### 10. Rigby2D — animação esquelética 2D aberta

Apache-2.0, ativo, editor de animação 2D estilo Spine: auto-rig de PSD em camadas, mesh, IK, física, lip-sync a partir de áudio. É o tipo de ferramenta que combina com sprite 2D web (Reino Minado, Halloween) se um dia o Ginzu quiser personagem articulado em vez de sprite quadro a quadro. Editor desktop, mas leve — não pede GPU. Runtime web precisa ser conferido na hora de integrar; exportar spritesheet continua sendo a saída segura.

### 11. Material Maker — textura procedural, já era escolha nossa

MIT, ativo, ferramenta de textura procedural por nós e pintura 3D, feita em Godot. Já estava neste repertório como a escolha de textura em `repos-3d-do-reel.md` — o carrossel só confirmou. Serve pra gerar textura tileável (pedra, madeira, chão) sem depender de banco de imagem, exportando PNG pro jogo web. Desktop leve.

### 13. JSFXR — SFX 8-bit no navegador, já está no catálogo

Unlicense, port HTML5 do sfxr: gera efeito sonoro de jogo (pulo, moeda, explosão, laser) com sliders e presets, direto no navegador, exporta WAV. Já consta no catálogo (`grumdrig/jsfxr`) e na stack de som. Sem push desde 2023 porque está acabado, não abandonado. É o item mais "celular na mão" da lista inteira: abre, gera, baixa, usa.

### 14. Kokoro — voz que roda em CPU, com português

Pesos Apache-2.0, TTS de 82M parâmetros, 54 vozes em 8–9 idiomas incluindo português (código `p`), arquivo de ~327 MB, roda em CPU sem GPU e tem versão ONNX pra navegador. O catálogo já tinha a variante de API (remsky/Kokoro-FastAPI); o modelo em si é este. Uso pro Ginzu: narração de tutorial, voz de NPC gerada uma vez e servida como arquivo, leitura de post do Instech — gerar offline e publicar o áudio, não rodar modelo no celular do jogador. Conferir a voz pt específica antes de prometer qualidade; TTS aberto em português varia muito.

---

## Veredito final, sem marketing

- **O post acerta** na existência: 14 de 14 reais, e os números de vitrine (49 agentes, 75 e 82 skills) batem com os repos.
- **O post esconde** que "estúdio" mistura instrução em texto, ponte pra editor desktop que o Ginzu não usa, modelo que pede GPU de 16–26 GB e ferramenta leve — como se fosse um pacote só. Também esconde a licença comunitária restritiva do HY-Motion e a ausência de licença do Unreal MCP.
- **Pro Ginzu hoje, em ordem:** (1) JSFXR pra SFX no navegador — já catalogado, usar sem cerimônia; (2) Material Maker pra textura procedural; (3) recorte Phaser/three.js do Gamedev Agent Skills e as ideias de papel (QA/produtor) do Game Studios, sem instalar estúdio inteiro; (4) Kokoro pra voz gerada offline; (5) Rigby2D se animar personagem 2D articulado.
- **Se migrar de engine:** Unity MCP (Unity) e Blender MCP (Blender) são as pontes certas; Genex observar de longe até amadurecer.
- **Descartar por enquanto:** TRELLIS, UniRig e HY-Motion localmente (GPU e, no HY-Motion, licença), Unreal MCP sem licença e parado, ACE-Step só quando houver GPU de 6 GB+ no PC.
- Nenhum dos 14 muda o que decide a qualidade dos jogos dele: escopo pequeno, protótipo validado no aparelho e veredito por print.
</content:parameter>
</atem:invoke>
</atem:function_calls>