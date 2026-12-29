# Repertório de repositórios para criar jogos e software

Levantamento no GitHub em 20/12/2026, escopo aberto: **2831 repositórios verificados** (nome, link e estrelas conferidos na API) úteis para criar jogos em qualquer plataforma — navegador, PC, Android, Linux e consoles antigos via homebrew — e qualquer gênero ou mecânica: mundo aberto, linear, beat 'em up, jogo de luta personalizado estilo MUGEN, RPG (inclusive Python), texto, 2D e 3D. Renders, mecânicas, cenários, modelos, sons, ferramentas, frontend, UX/UI e design systems, interfaces gráficas desktop/mobile/terminal, backend/hosting/contas/banco/segurança, qualidade/testes/DevOps, plataformas prontas (CMS, loja, fórum, chat), mapas, pagamentos Pix e publicação/venda. A preferência do Ginzu é navegador, gráfico simples (PS1–PS3, low-poly, pixel art) e a stack Vercel + Supabase, mas o repertório não se limita a isso, pensando também em itch.io, lojas e emuladores.

Foram revisados milhares de candidatos de buscas por categoria; o ruído (debloat do Windows via `.ps1`, gráfico de dados, terminal web, companion de IA, ROM hack/decompilação sem ferramenta reutilizável, emulador puro sem valor de criação, joguinho tutorial sem destaque, crypto/aposta) foi removido. Restou só o que serve para criar jogo, montar a interface e o site em volta dele ou botar tudo online com segurança. Estrelas são sinal de adoção, não de qualidade absoluta.

## Categorias

- **Backend, hosting e APIs:** 398
- **Gêneros, templates e exemplos:** 307
- **Frontend e frameworks web:** 296
- **Qualidade, testes e DevOps:** 191
- **UX/UI e design systems:** 185
- **Interfaces gráficas:** 166
- **Listas, aprendizado e build:** 128
- **Consoles antigos e homebrew:** 113
- **Plataformas e apps prontos:** 110
- **Mapas e geolocalização:** 100
- **Assets, modelos e otimização:** 91
- **Engines multiplataforma (exporta web):** 89
- **Áudio, música e SFX:** 71
- **Render 3D e ecossistema:** 70
- **Procedural, IA e pathfinding:** 68
- **Editores de arte, pixel e mapa:** 61
- **ECS, input e UI:** 46
- **Engines web 2D/3D:** 43
- **Shaders e pós-processamento:** 43
- **Multiplayer, rede e backend:** 41
- **Terreno, mundo e ambiente:** 39
- **Narrativa e diálogo:** 33
- **Python e RPG:** 25
- **Personagens e animação 3D:** 25
- **2D, canvas e vetor:** 21
- **Animação, tween e partículas:** 21
- **Física e colisão:** 18
- **Publicação, venda e distribuição:** 16
- **Pagamentos e Pix:** 16

## Stacks recomendadas por objetivo

- **Jogo web 2D (preferência):** Phaser ou PixiJS + Matter/Planck, mapa no Tiled/LDtk, sprite no Aseprite/Piskel, som Howler + ZzFX. Publica em qualquer site e no itch.io como HTML5.
- **Jogo web 3D / PS1–PS3 / low-poly:** Three.js ou Babylon.js, física Rapier, glTF com Draco/meshoptimizer, shader PSX p/ estilo retrô, Blockbench/Blender p/ modelo. Resolução baixa + nearest + fog = PS1.
- **Pixel art:** Phaser/PixiJS ou Godot com escala inteira, Aseprite/Pixelorama, Tiled/LDtk, paleta curta.
- **Realista:** Babylon/Three WebGPU com PBR e HDRI, gaussian splatting, fotogrametria (Meshroom), Filament como referência.
- **PC / Linux / Android:** Godot (2D/3D, exporta tudo), MonoGame/FNA (C#), libGDX (Java/Android), SDL/SFML/raylib (C/C++), Ebitengine (Go), Defold/Cocos (mobile). Unreal/Unity p/ projeto grande comercial.
- **RPG em Python:** pygame/pygame-ce, Arcade, Ursina ou Panda3D (3D), pygbag p/ rodar pygame no navegador. Solarus p/ action-RPG estilo Zelda, EasyRPG p/ estudar JRPG.
- **Texto e visual novel:** Ink, Yarn Spinner, Twine, ChoiceScript, Ren'Py, Dialogic (Godot).
- **Mundo aberto / voxel:** Veloren, OpenMW, Luanti/Minetest, Terasology como estudo; terreno procedural, navmesh Recast, streaming 3D Tiles.
- **Beat 'em up / luta / ação:** Ikemen GO (luta), templates de platformer/metroidvania do catálogo, física de platformer e behavior tree p/ inimigo.
- **Multiplayer:** Colyseus (tempo real autoritativo), boardgame.io (turno), geckos.io (UDP), PeerJS/Trystero/MQTT (amigos, sem servidor), Nakama/Supabase (conta, ranking).
- **Console antigo / homebrew nativo:** GBA com butano ou devkitPro/libgba; Game Boy com GBDK-2020 ou RGBDS; NES com cc65/neslib; SNES com PVSnesLib; Mega Drive com SGDK; Atari 2600 com batari Basic/dasm; PS1 com PSn00bSDK; PS2/PSP/PS3/Vita com os SDKs homebrew da categoria; Dreamcast com KallistiOS; Nintendo 64 com libdragon; GameCube/Wii/DS/3DS/Switch com devkitPro/libnx; Xbox original com nxdk e Xbox 360 via libxenon/homebrew. Testar em emulador (RetroArch/libretro, EmulatorJS no navegador) e simular TV antiga com shader CRT/slang. Fantasy console rápido: TIC-80, WASM-4, PICO-8.
- **Backend seguro: Vercel + Supabase e alternativas:** Site/jogo na Vercel (Next.js, Turborepo) + Supabase (auth, Postgres, realtime, storage, Edge Functions) é a stack principal. Alternativas: Firebase, Convex, Appwrite, PocketBase, Cloudflare Workers/D1/R2, Neon/Turso p/ banco, Clerk/Auth.js/Better Auth p/ contas, Prisma/Drizzle p/ ORM, Upstash Redis p/ ranking/rate limit. Segurança sempre: validação com Zod, rate limit, headers com Helmet, passkey/WebAuthn, nunca confiar no cliente, chave secreta só no servidor. Observabilidade com Sentry e analytics com PostHog/Umami.
- **Mapas e geolocalização:** Leaflet ou MapLibre GL p/ mapa web, OpenLayers p/ camadas complexas, PMTiles/Protomaps p/ tiles sem servidor, Nominatim/Photon p/ geocoding, OSRM/Valhalla/GraphHopper p/ rotas, Turf p/ cálculo geoespacial, Cesium p/ globo 3D e terreno real. Jogo baseado em lugar real: mapa + geocoding + rota + grade H3.
- **Pagamentos Pix:** SDK oficial ou bem avaliado: Mercado Pago, Efí, Asaas, OpenPix/Woovi, Stripe onde disponível; payload BR Code/EMV e QR Code com biblioteca mantida; especificação oficial da API Pix do Banco Central como referência. Cobrança e confirmação sempre no servidor, com webhook validado e idempotência — nunca confirmar pagamento só pelo cliente.
- **Publicar e vender:** itch.io com butler p/ enviar build, Steamworks (NET/GodotSteam/greenworks) p/ Steam, Electron/Tauri/Capacitor p/ empacotar web como app, fastlane p/ lojas mobile.
- **Som e música:** ZzFX/jsfxr (SFX por código), Tone.js/Howler (web), LMMS/Audacity (produção), Furnace/MilkyTracker/BambooTracker (chiptune).
- **Frontend moderno:** React + Next.js (a stack do BuddyPoke) ou Vue/Nuxt, Svelte/SvelteKit e Astro p/ site rápido e leve; Vite como build, TypeScript sempre, Tailwind CSS p/ estilo, componentes prontos com shadcn/ui, Radix, MUI ou Ant Design, estado com Zustand/Pinia, dados com TanStack Query, formulário com React Hook Form + Zod, gráfico com D3/ECharts/Chart.js e animação de interface com Framer Motion/GSAP/Lottie. Site do jogo, loja, ranking e painel admin saem daqui.
- **UX/UI e design system:** desenhar no Figma ou Penpot (open-source), wireframe e ideia no Excalidraw/tldraw, tokens de design com Style Dictionary, ícones com Lucide/Tabler/Phosphor, ilustração com unDraw, paleta e contraste checados antes de codar, acessibilidade (ARIA, foco de teclado, contraste) desde o começo e Storybook p/ catalogar componente. UI de jogo retrô: NES.css, 98.css e afins p/ menu com cara de console/Windows antigo sem desenhar tudo na mão.
- **Interface gráfica desktop/mobile:** empacotar web como app com Tauri (leve) ou Electron (compatível); mobile com Flutter ou React Native/Expo e Capacitor p/ reaproveitar o site; nativo com Qt/PySide, GTK, Avalonia ou Compose Multiplatform; ferramenta/editor de jogo com Dear ImGui, egui ou Slint; interface de terminal (TUI) com Ratatui, Textual ou Bubble Tea. Python rápido p/ ferramenta interna: Flet, NiceGUI, Streamlit ou Gradio.
- **Qualidade e DevOps:** teste unitário com Vitest/Jest/pytest, teste de navegador e multiplayer com Playwright/Cypress, teste de carga com k6, CI no GitHub Actions, Docker/Compose p/ rodar igual em qualquer máquina, deploy com Coolify/Caddy/Nginx/Traefik, monitoramento com Prometheus/Grafana/Uptime Kuma, erro com Sentry e analytics com PostHog/Matomo/Plausible. Antes de publicar: testar no celular de verdade, não só no código.
- **Plataforma pronta (não reinventar):** CMS com Strapi/Directus/Payload/Ghost, loja com Medusa/Saleor, fórum com Discourse, chat com Rocket.Chat/Mattermost/Matrix, vídeo com Jitsi, documentação com Docusaurus/VitePress/MkDocs, wiki, kanban e painel admin prontos da categoria Plataformas e apps prontos. Só construir do zero o que for o coração do jogo; o resto, pegar pronto e customizar.
- **Jogo de luta personalizado estilo MUGEN:** Ikemen GO é o clássico aberto compatível com recursos MUGEN — personagem, cenário, tela e som entram como arquivos (sprite, animação, comando e IA em arquivos de texto), então dá p/ montar luta com qualquer coisa: boneco original, meme, amigo desenhado em pixel art. Ikemen Plus Ultra é o ramo clássico; p/ fazer do zero com rollback netcode, Sakuga Engine e Castagne (Godot) e NightSkyEngine (Unreal); beat 'em up personalizado no mesmo espírito é o OpenBOR. Referência de mecânica desenhada à mão: Witch Hat Atelier em Rust/Bevy, onde o jogador desenha o selo e o jogo reconhece e dispara a magia.

## Por que o boneco sai feio (checklist visual)

1. **Silhueta e proporção** primeiro: se não lê em preto sólido, textura nenhuma salva.
2. **Paleta limitada e consistente**: 5–8 cores que combinam vencem arco-íris aleatório.
3. **Luz com direção** + sombra de contato: sem sombra, o boneco flutua e parece colado.
4. **Fog e fundo** da mesma cor dão profundidade de graça.
5. **Pós leve**: bloom discreto, vinheta e correção de cor unificam a cena.
6. **Animação com peso**: squash & stretch, antecipação e easing.
7. **Textura no mesmo estilo**: tudo pintado à mão ou tudo PBR, sem misturar.
8. **Escala consistente** entre personagem, porta e props.

## Top 30 geral (por estrelas)

| # | Repositório | ⭐ | Categoria | Para que serve |
|---|---|---|---|---|
| 1 | [react/react](https://github.com/react/react) | 251.5k | Frontend e frameworks web | Biblioteca base para interfaces web e nativas. |
| 2 | [flutter/flutter](https://github.com/flutter/flutter) | 181.7k | Interfaces gráficas | Framework multiplataforma para apps mobile, desktop e web com uma base de código |
| 3 | [twbs/bootstrap](https://github.com/twbs/bootstrap) | 175.2k | Frontend e frameworks web | Framework CSS/JS responsivo clássico para sites e painéis. |
| 4 | [vercel/next.js](https://github.com/vercel/next.js) | 144.1k | Backend, hosting e APIs | Framework React full-stack p/ site do jogo, páginas, API routes e deploy na Vercel. |
| 5 | [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | 137.7k | UX/UI e design systems | Quadro branco virtual estilo desenho à mão para diagramas e wireframes |
| 6 | [shadcn-ui/ui](https://github.com/shadcn-ui/ui) | 131.1k | UX/UI e design systems | Componentes React acessíveis e customizáveis para montar sua própria biblioteca de UI |
| 7 | [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | 127.8k | Qualidade, testes e DevOps | Orquestração de contêineres em produção. |
| 8 | [react/react-native](https://github.com/react/react-native) | 127.2k | Interfaces gráficas | Apps nativos iOS/Android com React |
| 9 | [electron/electron](https://github.com/electron/electron) | 124.4k | Listas, aprendizado e build | Empacotar jogo web como app desktop (Chromium). |
| 10 | [godotengine/godot](https://github.com/godotengine/godot) | 122.5k | Engines multiplataforma (exporta web) | Engine 2D/3D completa e gratuita; exporta p/ navegador, PC e mobile. |
| 11 | [mrdoob/three.js](https://github.com/mrdoob/three.js) | 121.8k | Render 3D e ecossistema | A biblioteca 3D do navegador: WebGL/WebGPU, loaders, materiais, exemplos p/ tudo. |
| 12 | [supabase/supabase](https://github.com/supabase/supabase) | 116.2k | Multiplayer, rede e backend | Postgres + auth + realtime + storage; backend do BuddyPoke. |
| 13 | [d3/d3](https://github.com/d3/d3) | 114.2k | Frontend e frameworks web | Visualização de dados com SVG, Canvas e HTML |
| 14 | [tauri-apps/tauri](https://github.com/tauri-apps/tauri) | 113.9k | Listas, aprendizado e build | Empacotar jogo web como app desktop leve. |
| 15 | [microsoft/TypeScript](https://github.com/microsoft/TypeScript) | 112.1k | Listas, aprendizado e build | JS com tipos; projeto grande de jogo sem quebrar. |
| 16 | [fastapi/fastapi](https://github.com/fastapi/fastapi) | 105.6k | Backend, hosting e APIs | Framework Python rápido para APIs REST com validação e docs automáticas. |
| 17 | [microsoft/playwright](https://github.com/microsoft/playwright) | 103k | Listas, aprendizado e build | Testar jogo no navegador automatizado (screenshot, clique, multiplayer). |
| 18 | [ant-design/ant-design](https://github.com/ant-design/ant-design) | 100.7k | UX/UI e design systems | Design system e biblioteca de componentes React de nível empresarial |
| 19 | [mui/material-ui](https://github.com/mui/material-ui) | 99.5k | UX/UI e design systems | Biblioteca de componentes React no Material Design do Google |
| 20 | [tailwindlabs/tailwindcss](https://github.com/tailwindlabs/tailwindcss) | 99.2k | Frontend e frameworks web | CSS utilitário para montar interfaces rápido. |
| 21 | [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) | 95.8k | Qualidade, testes e DevOps | Monitoramento self-hosted de sites e serviços com alertas |
| 22 | [storybookjs/storybook](https://github.com/storybookjs/storybook) | 92k | UX/UI e design systems | Workshop para construir, documentar e testar componentes de UI isolados |
| 23 | [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) | 91.6k | Frontend e frameworks web | Gera fluxogramas e diagramas a partir de texto, como Markdown |
| 24 | [gin-gonic/gin](https://github.com/gin-gonic/gin) | 89.8k | Backend, hosting e APIs | Framework HTTP rápido em Go para APIs REST |
| 25 | [laravel/laravel](https://github.com/laravel/laravel) | 85.6k | Backend, hosting e APIs | Framework PHP completo para aplicações web. |
| 26 | [vitejs/vite](https://github.com/vitejs/vite) | 84.6k | Listas, aprendizado e build | Build/dev server rápido; padrão atual p/ jogo web. |
| 27 | [spring-projects/spring-boot](https://github.com/spring-projects/spring-boot) | 82k | Backend, hosting e APIs | Framework Java para aplicações e serviços prontos para produção |
| 28 | [AppFlowy-IO/AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) | 80.7k | Plataformas e apps prontos | Workspace colaborativo open source estilo Notion, com dados sob seu controle. |
| 29 | [caddyserver/caddy](https://github.com/caddyserver/caddy) | 80.3k | Backend, hosting e APIs | Servidor web rápido com HTTPS automático, ótimo reverse proxy |
| 30 | [elastic/elasticsearch](https://github.com/elastic/elasticsearch) | 79.6k | Backend, hosting e APIs | Motor de busca distribuído e RESTful |

## Catálogo completo (2831 repositórios)

### Engines web 2D/3D (43)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [pixijs/pixijs](https://github.com/pixijs/pixijs) | 49.2k | TypeScript | Render 2D WebGL/WebGPU rapidíssimo; base p/ jogo 2D customizado com performance. |
| [phaserjs/phaser](https://github.com/phaserjs/phaser) | 41.1k | JavaScript | Framework 2D completo p/ navegador: cenas, sprites, física arcade, input, áudio e tilemaps. |
| [4ian/GDevelop](https://github.com/4ian/GDevelop) | 30.3k | JavaScript | Engine visual sem código (eventos), 2D/3D e multiplayer; prototipar rápido. |
| [BabylonJS/Babylon.js](https://github.com/BabylonJS/Babylon.js) | 26.7k | TypeScript | Engine 3D completa no navegador: PBR, física, animação, XR, editor e inspector. |
| [aframevr/aframe](https://github.com/aframevr/aframe) | 17.8k | JavaScript | Framework VR/3D declarativo em HTML sobre Three.js. |
| [playcanvas/engine](https://github.com/playcanvas/engine) | 17.5k | JavaScript | Engine 3D WebGL2/WebGPU leve, ótima p/ jogo 3D web e editor visual na nuvem. |
| [boardgameio/boardgame.io](https://github.com/boardgameio/boardgame.io) | 12.5k | TypeScript | Estado e multiplayer p/ jogos de turno (cartas, tabuleiro) sem montar servidor na mão. |
| [cocos/cocos-engine](https://github.com/cocos/cocos-engine) | 10k | C++ | Cocos Creator: engine 2D/3D multiplataforma com editor, exporta p/ web. |
| [melonjs/melonJS](https://github.com/melonjs/melonJS) | 6.6k | JavaScript | Engine HTML5 2D/3D com Tiled, física e WebGL. |
| [WhiteTowerAI/ohmygame](https://github.com/WhiteTowerAI/ohmygame) | 6.6k | TypeScript | Estúdio open-source para fazer jogo com IA em um app só, com canvas de jogo. |
| [galacean/engine](https://github.com/galacean/engine) | 5.9k | TypeScript | Engine TypeScript 2D/3D com animação e física sobre WebGL e glTF, direto no navegador. |
| [hiloteam/Hilo](https://github.com/hiloteam/Hilo) | 5.9k | JavaScript | Solução HTML5 multiplataforma para desenvolvimento de jogo; alternativa 2D para navegador e mobile. |
| [KilledByAPixel/LittleJS](https://github.com/KilledByAPixel/LittleJS) | 4.5k | JavaScript | Engine 2D/3D minúscula sem dependências, física e partículas embutidas. |
| [egret-labs/egret-core](https://github.com/egret-labs/egret-core) | 4k | JavaScript | Engine HTML5 mobile 2D/3D muito usada em jogos web asiáticos. |
| [HeapsIO/heaps](https://github.com/HeapsIO/heaps) | 3.5k | Haxe | Engine Haxe 2D/3D de alta performance (Dead Cells), compila p/ web. |
| [danielwh2/ply2d](https://github.com/danielwh2/ply2d) | 3k | TypeScript | Engine pixel-art 2.5D minúscula sem WebGL, com importadores de modelo e componentes React; jogo retrô leve no navegador. |
| [pixijs/pixi-react](https://github.com/pixijs/pixi-react) | 2.9k | TypeScript | PixiJS declarativo em React p/ jogo 2D no navegador. |
| [excaliburjs/Excalibur](https://github.com/excaliburjs/Excalibur) | 2.4k | TypeScript | Engine 2D em TypeScript, API limpa estilo Unity (actors, scenes). |
| [layabox/LayaAir](https://github.com/layabox/LayaAir) | 2.3k | TypeScript | Engine de renderização 2D/3D multiplataforma com ambiente de desenvolvimento integrado, forte em jogo web/mobile. |
| [tentone/nunuStudio](https://github.com/tentone/nunuStudio) | 2.2k | JavaScript | Engine 3D/WebXR no navegador com editor próprio. |
| [HaxeFlixel/flixel](https://github.com/HaxeFlixel/flixel) | 2.2k | Haxe | Engine 2D Haxe estilo Flixel, ótima p/ platformer pixel art. |
| [openfl/openfl](https://github.com/openfl/openfl) | 2.2k | Haxe | API estilo Flash/AS3 multiplataforma, compila p/ HTML5. |
| [kaplayjs/kaplay](https://github.com/kaplayjs/kaplay) | 1.9k | TypeScript | Engine 2D divertida e simples (sucessora do Kaboom), ótima p/ jam/protótipo. |
| [eva-engine/eva.js](https://github.com/eva-engine/eva.js) | 1.8k | JavaScript | Engine front-end para projetos de jogo interativos no navegador. |
| [playcanvas/editor](https://github.com/playcanvas/editor) | 1.4k | TypeScript | Editor visual no navegador para montar jogo WebGL, WebGPU e WebXR com PlayCanvas. |
| [esengine/estella](https://github.com/esengine/estella) | 1.4k | TypeScript | Engine TS com núcleo C++/WASM e editor visual, 2D e 3D. |
| [codepawl/crucible](https://github.com/codepawl/crucible) | 1.2k | JavaScript | Engine 3D WebGL2/WebGPU aberta com servidor MCP para agentes de IA. |
| [pmgl/microstudio](https://github.com/pmgl/microstudio) | 1.2k | JavaScript | Engine de jogo online gratuita e open-source, direto no navegador. |
| [hackclub/sprig](https://github.com/hackclub/sprig) | 1.1k | JavaScript | Editor web de jogos em JavaScript para aprender programando jogo. |
| [increpare/PuzzleScript](https://github.com/increpare/PuzzleScript) | 1.1k | JavaScript | Engine HTML5 de puzzle por regras em grade; prototipar jogo de quebra-cabeça sem programar engine. |
| [factory797/quadplay](https://github.com/factory797/quadplay) | 974 | JavaScript | Console de fantasia com limitações retrô; fazer jogo pixel art com estética e regras de console antigo. |
| [KalambaGames/react-pixi-fiber](https://github.com/KalambaGames/react-pixi-fiber) | 880 | TypeScript | PixiJS declarativo em React, estilo react-three-fiber p/ 2D. |
| [cloud9c/taro](https://github.com/cloud9c/taro) | 823 | JavaScript | Engine 3D leve para web; alternativa enxuta para jogo 3D no navegador. |
| [jamesroutley/24a2](https://github.com/jamesroutley/24a2) | 709 | TypeScript | Engine de jogo ultraminimalista; prototipar ideia em grade com quase zero de estrutura. |
| [voxelize/voxelize](https://github.com/voxelize/voxelize) | 705 | TypeScript | Engine voxel full-stack em TypeScript: mundo de blocos no navegador com servidor. |
| [suchipi/hex-engine](https://github.com/suchipi/hex-engine) | 673 | TypeScript | Engine 2D moderna para navegador em TypeScript; alternativa enxuta para jogo 2D web. |
| [hiloteam/Hilo3d](https://github.com/hiloteam/Hilo3d) | 666 | TypeScript | Engine gráfica web moderna para experiências 2D e 3D de produção. |
| [8thwall/web](https://github.com/8thwall/web) | 609 | JavaScript | AR no navegador (8th Wall open-source). |
| [hiloteam/Sein.js](https://github.com/hiloteam/Sein.js) | 586 | TypeScript | Engine progressiva de jogo 3D para web. |
| [luckyyyyy/miu2d](https://github.com/luckyyyyy/miu2d) | 513 | TypeScript | Engine de RPG 2D web em Rust + TypeScript + React + Canvas. |
| [hairyf/vue3-pixi](https://github.com/hairyf/vue3-pixi) | 303 | TypeScript | Biblioteca Vue 3 p/ criar aplicação/jogo com PixiJS. |
| [verekia/manapotion](https://github.com/verekia/manapotion) | 256 | TypeScript | Toolkit JavaScript para desenvolvimento de jogo e experiência interativa (React, Vue, Svelte ou vanilla). |
| [kitao/playload](https://github.com/kitao/playload) | 128 | JavaScript | Engine de jogo minúscula que compartilha o jogo como URL. |

### Render 3D e ecossistema (70)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [mrdoob/three.js](https://github.com/mrdoob/three.js) | 121.8k | JavaScript | A biblioteca 3D do navegador: WebGL/WebGPU, loaders, materiais, exemplos p/ tudo. |
| [ocornut/imgui](https://github.com/ocornut/imgui) | 77.6k | C++ | UI de debug/editor imediata; padrão em ferramentas de jogo. |
| [pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber) | 34.5k | TypeScript | Three.js declarativo em React; montar cena 3D como componentes. |
| [google/filament](https://github.com/google/filament) | 20.9k | C++ | Renderizador PBR físico do Google; referência de qualidade realista (WASM). |
| [gfx-rs/wgpu](https://github.com/gfx-rs/wgpu) | 18.9k | Rust | API gráfica Rust multiplataforma (base do WebGPU); render 3D de baixo nível para engine própria. |
| [bkaradzic/bgfx](https://github.com/bkaradzic/bgfx) | 17.8k | C++ | Biblioteca de render C++ agnóstica de API gráfica; montar engine 3D própria multiplataforma. |
| [CesiumGS/cesium](https://github.com/CesiumGS/cesium) | 16.1k | JavaScript | Globo 3D e mapas geoespaciais realistas no navegador. |
| [jeromeetienne/AR.js](https://github.com/jeromeetienne/AR.js) | 15.8k | HTML | Realidade aumentada eficiente no navegador mobile; jogo AR com marcador/câmera sem app nativo. |
| [gpujs/gpu.js](https://github.com/gpujs/gpu.js) | 15.5k | JavaScript | Computação acelerada por GPU em JavaScript; serve para simulação pesada (partículas, fluidos, procedural) fora da CPU. |
| [visgl/deck.gl](https://github.com/visgl/deck.gl) | 14.9k | TypeScript | Visualização geoespacial WebGL em camadas (mapas 3D, arcos, hexágonos). |
| [maplibre/maplibre-gl-js](https://github.com/maplibre/maplibre-gl-js) | 12.4k | TypeScript | Mapas vetoriais WebGL estilo Mapbox, base p/ jogo de mapa/mundo real. |
| [pmndrs/drei](https://github.com/pmndrs/drei) | 10.3k | JavaScript | Helpers prontos p/ R3F: câmera, ambiente, texto 3D, controles, loaders. |
| [godotengine/godot-demo-projects](https://github.com/godotengine/godot-demo-projects) | 10k | GDScript | Projetos de demonstração oficiais do Godot p/ estudar mecânica pronta. |
| [google/model-viewer](https://github.com/google/model-viewer) | 8.4k | TypeScript | Exibir modelo 3D/AR na página com um componente HTML. |
| [AR-js-org/AR.js](https://github.com/AR-js-org/AR.js) | 6k | JavaScript | Realidade aumentada na web: rastreio de imagem, marcador e localização; jogo AR sem app nativo. |
| [regl-project/regl](https://github.com/regl-project/regl) | 5.6k | JavaScript | WebGL funcional e enxuto p/ shader/effects na mão. |
| [gpuweb/gpuweb](https://github.com/gpuweb/gpuweb) | 5.6k | Bikeshed | Especificação e trabalho oficial do WebGPU; referência para render moderno no navegador. |
| [mosra/magnum](https://github.com/mosra/magnum) | 5.2k | C++ | Middleware gráfico C++ leve e modular para jogos; base de render multiplataforma. |
| [Orillusion/orillusion](https://github.com/Orillusion/orillusion) | 5.2k | TypeScript | Engine de render Web3D baseada em WebGPU para jogo 3D no navegador. |
| [mpetroff/pannellum](https://github.com/mpetroff/pannellum) | 4.9k | JavaScript | Visualizador de panorama 360 na web; cenário imersivo, tour virtual e fundo de visual novel. |
| [OGRECave/ogre](https://github.com/OGRECave/ogre) | 4.7k | C++ | Renderizador 3D C++ clássico e modular. |
| [thi-ng/umbrella](https://github.com/thi-ng/umbrella) | 3.8k | TypeScript | Ecossistema TypeScript de creative coding com centenas de projetos e exemplos gráficos. |
| [Tresjs/tres](https://github.com/Tresjs/tres) | 3.8k | Vue | Three.js declarativo com componentes Vue; montar cena 3D web em projeto Vue. |
| [gkjohnson/three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) | 3.7k | JavaScript | BVH p/ raycast e colisão em malha complexa muito mais rápido. |
| [PixelsCommander/HTML-GL](https://github.com/PixelsCommander/HTML-GL) | 3.5k | JavaScript | Renderiza HTML/CSS em WebGL com efeitos; HUD e interface de jogo com visual rico sem perder performance. |
| [software-mansion/TypeGPU](https://github.com/software-mansion/TypeGPU) | 3.4k | TypeScript | Toolkit WebGPU para escrever shader em TypeScript com tipagem. |
| [threlte/threlte](https://github.com/threlte/threlte) | 3.4k | Svelte | Framework 3D para Svelte sobre Three.js; montar cena/jogo 3D web declarativo fora do React. |
| [greggman/twgl.js](https://github.com/greggman/twgl.js) | 3k | JavaScript | Helper WebGL enxuto; render e shader na mão sem boilerplate. |
| [xelatihy/yocto-gl](https://github.com/xelatihy/yocto-gl) | 2.9k | C++ | Bibliotecas C++ enxutas para gráficos fisicamente baseados orientados a dados. |
| [pissang/claygl](https://github.com/pissang/claygl) | 2.9k | JavaScript | Biblioteca WebGL para aplicações 3D escaláveis; render 3D web alternativo ao Three.js. |
| [hiukim/mind-ar-js](https://github.com/hiukim/mind-ar-js) | 2.8k | JavaScript | Realidade aumentada web com rastreamento de imagem e rosto; jogo AR no navegador. |
| [pmndrs/xr](https://github.com/pmndrs/xr) | 2.6k | TypeScript | VR/AR p/ react-three-fiber (controles, mãos, teleporte). |
| [NASA-AMMOS/3DTilesRendererJS](https://github.com/NASA-AMMOS/3DTilesRendererJS) | 2.6k | JavaScript | Streaming de cidades/terrenos 3D enormes (3D Tiles) no Three.js. |
| [yomotsu/camera-controls](https://github.com/yomotsu/camera-controls) | 2.5k | TypeScript | Controle de câmera para Three.js com transições suaves, além do OrbitControls. |
| [spite/THREE.MeshLine](https://github.com/spite/THREE.MeshLine) | 2.4k | JavaScript | Linhas grossas e bonitas em 3D (trilhas, raios, contornos). |
| [erichlof/THREE.js-PathTracing-Renderer](https://github.com/erichlof/THREE.js-PathTracing-Renderer) | 2.3k | GLSL | Path tracing em tempo real com iluminação global sobre Three.js; render realista no navegador. |
| [Hubs-Foundation/hubs](https://github.com/Hubs-Foundation/hubs) | 2.2k | JavaScript | Espaços sociais 3D multiusuário no navegador (referência de mundo virtual web). |
| [gkjohnson/three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer) | 2.2k | JavaScript | Path tracing na GPU para three.js; render realista de cena estática, foto de divulgação e prévia de iluminação. |
| [protectwise/troika](https://github.com/protectwise/troika) | 2k | JavaScript | Texto 3D SDF nítido e instancing p/ Three.js. |
| [lume/lume](https://github.com/lume/lume) | 1.9k | TypeScript | 3D acelerado por GPU escrito como HTML; cena 3D declarativa no navegador. |
| [martinlaxenaire/curtainsjs](https://github.com/martinlaxenaire/curtainsjs) | 1.8k | JavaScript | WebGL aplicado a elementos HTML (distorção de imagem, planos 3D). |
| [vasturiano/three-globe](https://github.com/vasturiano/three-globe) | 1.7k | JavaScript | Globo terrestre 3D pronto p/ Three.js (pontos, arcos, polígonos). |
| [the3deer/android-3D-model-viewer](https://github.com/the3deer/android-3D-model-viewer) | 1.6k | Java | App Android OpenGL para visualizar modelos 3D; referência de render 3D no Android. |
| [margelo/react-native-filament](https://github.com/margelo/react-native-filament) | 1.4k | C++ | Render 3D fisicamente baseado (Filament) em React Native; jogo 3D mobile com visual realista. |
| [sceneview/sceneview](https://github.com/sceneview/sceneview) | 1.4k | Kotlin | 3D e AR declarativos para Android/Jetpack Compose (Filament + ARCore) e multiplataforma; jogo AR/3D no celular. |
| [FarazzShaikh/THREE-CustomShaderMaterial](https://github.com/FarazzShaikh/THREE-CustomShaderMaterial) | 1.4k | TypeScript | Injetar shader customizado em material padrão do Three.js sem perder luz/sombra. |
| [pmndrs/triplex](https://github.com/pmndrs/triplex) | 1.3k | TypeScript | Workspace visual open-source para React Three Fiber; editar cena 2D/3D web visualmente. |
| [wcandillon/react-native-webgpu](https://github.com/wcandillon/react-native-webgpu) | 1.3k | TypeScript | WebGPU no React Native via Dawn; gráficos modernos em jogo mobile. |
| [markaren/threepp](https://github.com/markaren/threepp) | 1.3k | C++ | Biblioteca 3D C++ com API estilo three.js e bindings Python. |
| [De-Panther/unity-webxr-export](https://github.com/De-Panther/unity-webxr-export) | 1.3k | JavaScript | Desenvolver e exportar experiências WebXR usando Unity WebGL. |
| [creativelifeform/three-nebula](https://github.com/creativelifeform/three-nebula) | 1.3k | JavaScript | Sistema de partículas WebGL p/ Three.js (fumaça, magia, explosões). |
| [google/dawn](https://github.com/google/dawn) | 1.3k | C++ | Implementação nativa do WebGPU; base para render moderno em jogo desktop e web. |
| [SaschaWillems/Vulkan-glTF-PBR](https://github.com/SaschaWillems/Vulkan-glTF-PBR) | 1.2k | C++ | Exemplo de render PBR com Vulkan e modelo glTF; estudar iluminação física em código nativo. |
| [immersive-web/webxr-samples](https://github.com/immersive-web/webxr-samples) | 1.2k | HTML | Exemplos oficiais da WebXR Device API; ponto de partida para VR/AR no navegador. |
| [WilliamLiu-1997/Gaussian-Splat-Lite](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite) | 912 | JavaScript | Renderizador de Gaussian Splatting 3D de alta performance para Three.js, com LOD e streaming de cenas. |
| [brianpeiris/RiftSketch](https://github.com/brianpeiris/RiftSketch) | 897 | JavaScript | Ambiente de live coding em VR com WebXR; prototipar cena e mecânica dentro do headset. |
| [brianzinn/react-babylonjs](https://github.com/brianzinn/react-babylonjs) | 890 | TypeScript | Babylon.js dentro do React de forma declarativa; cena 3D web com componentes. |
| [jbikker/lighthouse2](https://github.com/jbikker/lighthouse2) | 879 | C++ | Framework de ray tracing em tempo real; referência para render realista e estudo de luz. |
| [pmndrs/three-stdlib](https://github.com/pmndrs/three-stdlib) | 864 | JavaScript | Coleção de utilitários Three.js (controles, loaders, efeitos) em TS. |
| [jnsmalm/pixi3d](https://github.com/jnsmalm/pixi3d) | 844 | TypeScript | Renderizador 3D p/ PixiJS, integrando 3D em app/jogo 2D. |
| [sloemo01/diorama](https://github.com/sloemo01/diorama) | 829 | JavaScript | Kit Three.js para diorama detalhado em pixel art ou toon, com paleta e contorno. |
| [playcanvas/model-viewer](https://github.com/playcanvas/model-viewer) | 714 | TypeScript | Visualizador de modelo glTF e gaussian splat; conferir asset e cenário capturado antes de usar no jogo. |
| [needle-tools/needle-engine-support](https://github.com/needle-tools/needle-engine-support) | 613 | JavaScript | Experiência 3D web que roda do navegador ao headset VR e AR mobile sem loja de app. |
| [Rufus31415/Simple-WebXR-Unity](https://github.com/Rufus31415/Simple-WebXR-Unity) | 612 | C# | Leva WebXR para a Unity; publicar experiência VR/AR da Unity direto no navegador. |
| [playcanvas/react](https://github.com/playcanvas/react) | 556 | TypeScript | Construir apps e jogos 3D PlayCanvas com React. |
| [google/xrblocks](https://github.com/google/xrblocks) | 547 | TypeScript | Biblioteca WebXR + IA para prototipar experiência XR avançada rápido no navegador. |
| [Visionary-Laboratory/visionary](https://github.com/Visionary-Laboratory/visionary) | 539 | Python | Plataforma de gaussian splatting acelerada por WebGPU; cenário capturado fotorrealista. |
| [doodlewind/beam](https://github.com/doodlewind/beam) | 527 | TypeScript | Biblioteca expressiva de WebGPU para gráficos na web. |
| [yszhao91/cga.js](https://github.com/yszhao91/cga.js) | 473 | JavaScript | Geometria computacional TypeScript p/ editor Web3D e ferramentas de malha. |
| [but0n/Ashes](https://github.com/but0n/Ashes) | 347 | TypeScript | Engine 3D WebGL2 com iluminação global e ray tracing. |

### 2D, canvas e vetor (21)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [airbnb/lottie-web](https://github.com/airbnb/lottie-web) | 33.2k | JavaScript | Animação vetorial do After Effects rodando na web. |
| [fabricjs/fabric.js](https://github.com/fabricjs/fabric.js) | 31.6k | TypeScript | Canvas interativo com objetos editáveis (editor de imagem/sprite). |
| [processing/p5.js](https://github.com/processing/p5.js) | 24.6k | JavaScript | Creative coding acessível; prototipar mecânica/visual 2D rápido. |
| [konvajs/konva](https://github.com/konvajs/konva) | 15.4k | TypeScript | Canvas 2D com objetos, arrastar, camadas e eventos; editor/diagrama/jogo 2D. |
| [paperjs/paper.js](https://github.com/paperjs/paper.js) | 15.3k | TypeScript | Gráficos vetoriais e geometria 2D no canvas. |
| [dicebear/dicebear](https://github.com/dicebear/dicebear) | 10.3k | TypeScript | Avatares procedurais em SVG; NPC/perfil gerado por seed. |
| [jonobr1/two.js](https://github.com/jonobr1/two.js) | 9.1k | JavaScript | API de desenho 2D independente de renderizador (canvas/SVG/WebGL) para gráficos vetoriais e animação 2D. |
| [CreateJS/EaselJS](https://github.com/CreateJS/EaselJS) | 8.2k | JavaScript | Display list estilo Flash p/ canvas (sprites, tween, som). |
| [EsotericSoftware/spine-runtimes](https://github.com/EsotericSoftware/spine-runtimes) | 5.4k | C++ | Runtime do Spine: animação esquelética 2D profissional (personagem articulado). |
| [spritejs/spritejs](https://github.com/spritejs/spritejs) | 5.4k | JavaScript | Sistema gráfico 2D multiplataforma de alta performance para sprite e cena em canvas. |
| [bradley/Blotter](https://github.com/bradley/Blotter) | 3.1k | JavaScript | Efeitos de texto não convencionais na web; títulos e telas de menu chamativas. |
| [nosir/obelisk.js](https://github.com/nosir/obelisk.js) | 2.3k | JavaScript | Gráficos isométricos em pixel no canvas HTML5; montar cenário iso estilo tático/RPG 2D. |
| [vsmode/pixel8](https://github.com/vsmode/pixel8) | 2.1k | JavaScript | Primitivas de baixa resolução para arte e jogo pixel em React. |
| [thorvg/thorvg](https://github.com/thorvg/thorvg) | 2k | C++ | Engine de gráficos vetoriais C++ com SVG e Lottie e backend WebGPU; UI e animação vetorial em jogo nativo. |
| [pixijs-userland/pixi-viewport](https://github.com/pixijs-userland/pixi-viewport) | 1.2k | TypeScript | Câmera/viewport 2D configurável para PixiJS: pan, zoom, seguir personagem e limites do mundo. |
| [made-in-common/img-auto-parallax](https://github.com/made-in-common/img-auto-parallax) | 1.2k | TypeScript | Componente que dá profundidade e parallax a foto comum no dispositivo; fundo/cenário 2D vivo. |
| [rive-app/rive-wasm](https://github.com/rive-app/rive-wasm) | 1.1k | TypeScript | Animações interativas Rive (personagem/UI animada com state machine). |
| [pixijs-userland/particle-emitter](https://github.com/pixijs-userland/particle-emitter) | 857 | TypeScript | Emissor de partículas oficial do PixiJS. |
| [bfanger/pixi-inspector](https://github.com/bfanger/pixi-inspector) | 421 | TypeScript | Devtools para inspecionar cena e objetos PixiJS durante o desenvolvimento. |
| [ShukantPal/pixi-essentials](https://github.com/ShukantPal/pixi-essentials) | 306 | TypeScript | Utilitários de performance e boas práticas para aplicações PixiJS. |
| [pdevine/go-asciisprite](https://github.com/pdevine/go-asciisprite) | 75 | Go | Biblioteca Go de sprites ASCII/Unicode para jogo de terminal. |

### Física e colisão (18)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [liabru/matter-js](https://github.com/liabru/matter-js) | 18.8k | JavaScript | Física 2D rígida clássica da web (corpos, restrições, pilhas). |
| [jrouwe/JoltPhysics](https://github.com/jrouwe/JoltPhysics) | 13.3k | C++ | Engine de física AAA (Horizon) com port WASM; colisão 3D de alto nível. |
| [recastnavigation/recastnavigation](https://github.com/recastnavigation/recastnavigation) | 8.8k | C++ | Navmesh e pathfinding 3D (Recast/Detour) com bindings JS/WASM. |
| [dimforge/rapier](https://github.com/dimforge/rapier) | 6.4k | Rust | Física 2D/3D em Rust/WASM, rápida e moderna; padrão atual p/ web. |
| [piqnt/planck.js](https://github.com/piqnt/planck.js) | 5.3k | TypeScript | Box2D em JS/TS: física 2D estável p/ platformer e veículos. |
| [schteppe/cannon.js](https://github.com/schteppe/cannon.js) | 5k | JavaScript | Física 3D leve em JS (caixas, esferas, veículos, ragdoll simples). |
| [kripken/ammo.js](https://github.com/kripken/ammo.js) | 4.6k | C++ | Bullet Physics compilado p/ JS/WASM; física 3D completa e pesada. |
| [schteppe/p2.js](https://github.com/schteppe/p2.js) | 2.7k | JavaScript | Física 2D leve com molas, veículos e materiais. |
| [pmndrs/react-three-rapier](https://github.com/pmndrs/react-three-rapier) | 2.4k | TypeScript | Rapier declarativo no react-three-fiber. |
| [amandaghassaei/gpu-io](https://github.com/amandaghassaei/gpu-io) | 1.5k | TypeScript | Computação acelerada por GPU para simulações físicas e GPGPU no navegador. |
| [enable3d/enable3d](https://github.com/enable3d/enable3d) | 1.2k | JavaScript | Three.js + Ammo com API amigável p/ jogo 3D com física. |
| [saharan/OimoPhysics](https://github.com/saharan/OimoPhysics) | 962 | JavaScript | Física 3D JS simples de integrar com Three.js. |
| [anuraghazra/Verly.js](https://github.com/anuraghazra/Verly.js) | 712 | JavaScript | Engine de física Verlet fácil de integrar; corda, pano, ragdoll e corpo mole em 2D. |
| [amerkoleci/JoltPhysicsSharp](https://github.com/amerkoleci/JoltPhysicsSharp) | 438 | C# | Bindings C# da Jolt Physics para física 3D em projeto .NET/Unity-like. |
| [Birch-san/box2d-wasm](https://github.com/Birch-san/box2d-wasm) | 306 | TypeScript | Box2D original em WASM, performance máxima em 2D. |
| [Altanis/kinetics](https://github.com/Altanis/kinetics) | 215 | TypeScript | Engine de física rápida em TypeScript para servidor e web; colisão/movimento em jogo JS. |
| [aecsocket/jolt-java](https://github.com/aecsocket/jolt-java) | 28 | Java | Bindings Java do Jolt Physics; física 3D de alto nível em jogo Java/libGDX. |
| [jobtalle/PlatformerPhysics](https://github.com/jobtalle/PlatformerPhysics) | 24 | JavaScript | Sistema de física simples e sólido para platformer em grade em JavaScript: pulo e colisão de tile bem resolvidos. |

### Multiplayer, rede e backend (41)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [supabase/supabase](https://github.com/supabase/supabase) | 116.2k | TypeScript | Postgres + auth + realtime + storage; backend do BuddyPoke. |
| [socketio/socket.io](https://github.com/socketio/socket.io) | 63.3k | TypeScript | WebSocket com fallback, salas e reconexão; o padrão p/ tempo real web. |
| [pocketbase/pocketbase](https://github.com/pocketbase/pocketbase) | 61.6k | Go | Backend em um binário só (SQLite, auth, realtime); prototipar rápido. |
| [appwrite/appwrite](https://github.com/appwrite/appwrite) | 59.1k | TypeScript | Backend open-source: auth, banco, storage, funções e realtime. |
| [yjs/yjs](https://github.com/yjs/yjs) | 23.2k | JavaScript | CRDT p/ estado compartilhado sem conflito (editor/mundo colaborativo). |
| [websockets/ws](https://github.com/websockets/ws) | 22.9k | JavaScript | Servidor WebSocket Node enxuto e rápido. |
| [heroiclabs/nakama](https://github.com/heroiclabs/nakama) | 13.9k | Go | Servidor de jogo open-source: contas, matchmaking, chat, ranking, storage. |
| [peers/peerjs](https://github.com/peers/peerjs) | 13.5k | TypeScript | WebRTC P2P simplificado com sinalização pública. |
| [egametang/ET](https://github.com/egametang/ET) | 10k | C# | Framework Unity3D no cliente com servidor C# para jogo online. |
| [uNetworking/uWebSockets.js](https://github.com/uNetworking/uWebSockets.js) | 9.2k | C++ | WebSocket/HTTP de altíssima performance p/ servidor de jogo Node. |
| [mqttjs/MQTT.js](https://github.com/mqttjs/MQTT.js) | 9.1k | TypeScript | Cliente MQTT JS; mensagens via broker (transporte atual do Panteão). |
| [feross/simple-peer](https://github.com/feross/simple-peer) | 7.8k | JavaScript | WebRTC P2P minimalista (dados, vídeo, arquivo). |
| [colyseus/colyseus](https://github.com/colyseus/colyseus) | 7.7k | TypeScript | Framework multiplayer autoritativo p/ Node: salas, estado sincronizado, matchmaking. |
| [versatica/mediasoup](https://github.com/versatica/mediasoup) | 7.4k | C++ | SFU WebRTC p/ voz/vídeo em escala (chat de voz no jogo). |
| [partykit/partykit](https://github.com/partykit/partykit) | 5.8k | TypeScript | Salas em tempo real na edge (Cloudflare) p/ jogo/colaboração. |
| [ketoo/NoahGameFrame](https://github.com/ketoo/NoahGameFrame) | 4.2k | C++ | Framework de servidor de jogo C++ distribuído para MMO RPG/MOBA em tempo real. |
| [AmbientRun/Ambient](https://github.com/AmbientRun/Ambient) | 3.9k | Rust | Engine Rust focada em jogo multiplayer; referência de arquitetura de rede e ECS em tempo real. |
| [pond3r/ggpo](https://github.com/pond3r/ggpo) | 3.6k | C++ | Rollback netcode original (referência p/ jogo de luta online). |
| [dmotz/trystero](https://github.com/dmotz/trystero) | 2.9k | TypeScript | P2P WebRTC sem servidor próprio (sinalização via torrent/MQTT/Nostr). |
| [ferrumc-rs/ferrumc](https://github.com/ferrumc-rs/ferrumc) | 2.5k | Rust | Servidor Minecraft reimplementado em Rust; referência de servidor de mundo voxel multiplayer. |
| [lance-gg/lance](https://github.com/lance-gg/lance) | 1.7k | TypeScript | Servidor multiplayer Node com sincronização de estado e lag compensation. |
| [jwpttcg66/NettyGameServer](https://github.com/jwpttcg66/NettyGameServer) | 1.7k | Java | Servidor de jogo distribuído em Java/Netty: TCP, UDP, WebSocket, RPC e protobuf. |
| [ylmbtm/GameProject3](https://github.com/ylmbtm/GameProject3) | 1.6k | C++ | Framework de servidor de jogo em C++ (Socket/Asio/libuv, filas lock-free, pools) com cliente Unity 3D de MMORPG: estudar arquitetura de servidor. |
| [geckosio/geckos.io](https://github.com/geckosio/geckos.io) | 1.5k | TypeScript | UDP via WebRTC p/ jogo rápido (tiro/movimento) com servidor Node. |
| [jzyong/game-server](https://github.com/jzyong/game-server) | 1.2k | Java | Servidor de jogo distribuído em Java: gateway, lobby, lógica, behavior tree, A* e navmesh. |
| [networked-aframe/networked-aframe](https://github.com/networked-aframe/networked-aframe) | 1.2k | JavaScript | Framework web para experiências de realidade virtual multiusuário; mundo social 3D no navegador. |
| [eclipse-paho/paho.mqtt.javascript](https://github.com/eclipse-paho/paho.mqtt.javascript) | 1.2k | JavaScript | Cliente MQTT p/ navegador via WebSocket seguro. |
| [wqaetly/NKGMobaBasedOnET](https://github.com/wqaetly/NKGMobaBasedOnET) | 1k | C# | MOBA completo com frame sync, predição/rollback e skills por behavior tree p/ estudar netcode. |
| [dobyte/due](https://github.com/dobyte/due) | 1k | Go | Framework Go de servidor de jogo distribuído de alta performance. |
| [Golangltd/LollipopGo](https://github.com/Golangltd/LollipopGo) | 909 | Go | Framework de servidor MMO em Go com sincronização de estado e de frame via WebSocket. |
| [geektcp/UeCore](https://github.com/geektcp/UeCore) | 857 | C++ | Framework de servidor MMO RPG open-source para estudar arquitetura de mundo online. |
| [cherry-game/cherry](https://github.com/cherry-game/cherry) | 840 | Go | Framework de servidor de jogo em Go com modelo de atores e conectores TCP/WebSocket/HTTP. |
| [PrismarineJS/flying-squid](https://github.com/PrismarineJS/flying-squid) | 611 | JavaScript | Servidor Minecraft em JavaScript com API de alto nível: referência de servidor de mundo voxel multiplayer. |
| [damian-pastorini/reldens](https://github.com/damian-pastorini/reldens) | 595 | JavaScript | Plataforma open-source de MMORPG; base pronta de servidor, mapa, batalha e personagem online. |
| [rameshvarun/netplayjs](https://github.com/rameshvarun/netplayjs) | 576 | TypeScript | Rollback netcode p/ jogo P2P estilo luta/arcade no navegador. |
| [vircadia/vircadia-native-core](https://github.com/vircadia/vircadia-native-core) | 543 | C++ | Ecossistema open-source de metaverso com agentes; mundo virtual multiusuário. |
| [mantou132/nesbox](https://github.com/mantou132/nesbox) | 465 | TypeScript | Plataforma de jogos multiplayer online; referência de lobby/partida online na web. |
| [rune/rune](https://github.com/rune/rune) | 437 | TypeScript | Plataforma que cuida de backend e rede de jogo multiplayer web (JS/TS com qualquer framework); publicar jogo online sem montar servidor. |
| [Cysharp/LogicLooper](https://github.com/Cysharp/LogicLooper) | 286 | C# | Biblioteca .NET de servidor com modelo de loop de ações: tick de servidor de jogo organizado e performático. |
| [pojol/gobot](https://github.com/pojol/gobot) | 152 | Go | Bot universal de teste de servidor de jogo; simular jogadores e carga. |
| [TalesMUD/talesmud](https://github.com/TalesMUD/talesmud) | 68 | Go | Framework/plataforma de MUD em Go para mundo de texto multiplayer. |

### Áudio, música e SFX (71)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [goldfire/howler.js](https://github.com/goldfire/howler.js) | 25.5k | JavaScript | Áudio web confiável: sprite de som, espacial, fade, codecs. |
| [audacity/audacity](https://github.com/audacity/audacity) | 19.4k | C++ | Editor de áudio gratuito: gravar, limpar e cortar SFX/voz. |
| [Tonejs/Tone.js](https://github.com/Tonejs/Tone.js) | 15.1k | TypeScript | Framework Web Audio p/ música interativa, synth, sequencer e efeitos. |
| [LMMS/lmms](https://github.com/LMMS/lmms) | 10.9k | C++ | DAW gratuita p/ compor trilha e chiptune. |
| [katspaugh/wavesurfer.js](https://github.com/katspaugh/wavesurfer.js) | 10.5k | TypeScript | Player com forma de onda; editor/seleção de áudio. |
| [ggerganov/ggwave](https://github.com/ggerganov/ggwave) | 8k | C++ | Transmite dados por som entre dispositivos; mecânica local criativa sem rede. |
| [tildearrow/furnace](https://github.com/tildearrow/furnace) | 4k | C++ | Tracker chiptune multi-sistema compatível com módulos DefleMask; música retrô p/ dezenas de chips. |
| [freeman-jiang/beatsync](https://github.com/freeman-jiang/beatsync) | 3.2k | TypeScript | Player web de alta precisão com reprodução sincronizada em vários dispositivos e áudio espacial; útil para jogo rítmico/party. |
| [tidalcycles/strudel](https://github.com/tidalcycles/strudel) | 3.1k |  | Live coding musical no navegador; trilha algorítmica. |
| [chaosprint/glicol](https://github.com/chaosprint/glicol) | 3k | Rust | Linguagem de live coding musical e biblioteca DSP em Rust; trilha e som gerados por grafo/código. |
| [riffusion/riffusion-app-hobby](https://github.com/riffusion/riffusion-app-hobby) | 2.7k | TypeScript | Geração de música em tempo real com diffusion no navegador; experimentar trilha gerada para o jogo. |
| [milkytracker/MilkyTracker](https://github.com/milkytracker/MilkyTracker) | 2.2k | C++ | Tracker de música estilo FastTracker II; compor chiptune/módulos para trilha retrô. |
| [magenta/magenta-js](https://github.com/magenta/magenta-js) | 2.1k | TypeScript | Modelos de música com ML no navegador (melodia, bateria). |
| [gridsound/daw](https://github.com/gridsound/daw) | 1.9k | JavaScript | DAW gratuita no navegador com Web Audio; compor e editar a trilha do jogo sem instalar programa. |
| [Theodeus/tuna](https://github.com/Theodeus/tuna) | 1.8k | JavaScript | Biblioteca de efeitos de áudio p/ Web Audio API. |
| [FL33TW00D/whisper-turbo](https://github.com/FL33TW00D/whisper-turbo) | 1.8k | TypeScript | Reconhecimento de fala Whisper acelerado por GPU e multiplataforma; comando de voz e diálogo falado no jogo. |
| [alemangui/pizzicato](https://github.com/alemangui/pizzicato) | 1.7k | JavaScript | Efeitos Web Audio simples (reverb, delay, distorção). |
| [steffest/BassoonTracker](https://github.com/steffest/BassoonTracker) | 1.2k | JavaScript | Tracker estilo Amiga no navegador: toca e edita módulos MOD/XM. |
| [kmatheussen/radium](https://github.com/kmatheussen/radium) | 1.1k | C++ | Editor musical gráfico estilo tracker de nova geração: compor trilha com padrão de tracker e recursos modernos. |
| [Renakoni/VoiceBag](https://github.com/Renakoni/VoiceBag) | 1k | Kotlin | TTS e clonagem de voz offline no Android; gerar fala de NPC e narração. |
| [Tonejs/Midi](https://github.com/Tonejs/Midi) | 1k | TypeScript | Ler/parsear arquivo MIDI em JS (trilha gerada, ritmo). |
| [surikov/webaudiofont](https://github.com/surikov/webaudiofont) | 991 | HTML | Instrumentos/soundfonts tocados via Web Audio (MIDI no navegador). |
| [hvianna/audioMotion-analyzer](https://github.com/hvianna/audioMotion-analyzer) | 987 | JavaScript | Analisador de espectro em tempo real; visualizador de música. |
| [DominikScholz/walzer](https://github.com/DominikScholz/walzer) | 975 | TypeScript | Escrever música em poucas linhas de JavaScript e tocar no app com engine Rust/WASM. |
| [audiojs/web-audio-api](https://github.com/audiojs/web-audio-api) | 956 | JavaScript | Web Audio API fora do navegador; processar/gerar áudio de jogo em Node. |
| [nexus-js/ui](https://github.com/nexus-js/ui) | 872 | JavaScript | Interfaces Web Audio (botões, sliders, dials) para instrumento e controle de som no jogo. |
| [KilledByAPixel/ZzFX](https://github.com/KilledByAPixel/ZzFX) | 849 | JavaScript | SFX retro gerado por código em ~1KB (tiro, pulo, moeda) sem arquivo. |
| [OpenMPT/openmpt](https://github.com/OpenMPT/openmpt) | 816 | C++ | Tracker clássico de música modular (MOD/XM/IT). |
| [chrisguttandin/standardized-audio-context](https://github.com/chrisguttandin/standardized-audio-context) | 782 | JavaScript | Wrapper da Web Audio API fiel ao padrão entre navegadores; áudio do jogo consistente em Chrome, Firefox e Safari. |
| [vovanphuc/HarmoChrono](https://github.com/vovanphuc/HarmoChrono) | 770 | JavaScript | Separar vocal e reduzir ruído de música localmente; extrair trilha e voz para o jogo. |
| [vincentriemer/io-808](https://github.com/vincentriemer/io-808) | 753 | JavaScript | Recriação da bateria eletrônica TR-808 na web; criar beat e percussão para a trilha. |
| [stechyo/godot-steam-audio](https://github.com/stechyo/godot-steam-audio) | 685 | C++ | Áudio espacial Steam Audio no Godot p/ som 3D imersivo. |
| [BambooTracker/BambooTracker](https://github.com/BambooTracker/BambooTracker) | 601 | C++ | Tracker de música do chip YM2608 (PC-98): chiptune FM autêntico para trilha retrô. |
| [jazz-soft/JZZ](https://github.com/jazz-soft/JZZ) | 598 | JavaScript | Biblioteca MIDI para Node e navegador; tocar e ler música MIDI no jogo. |
| [squiggythings/WaveTracker](https://github.com/squiggythings/WaveTracker) | 559 | C# | Software de música por wavetable e sampling; compor trilha chiptune no Windows. |
| [nbrosowsky/tonejs-instruments](https://github.com/nbrosowsky/tonejs-instruments) | 558 | JavaScript | Biblioteca de amostras de instrumentos para Tone.js com carregamento rápido; trilha procedural com timbre real. |
| [kometbomb/klystrack](https://github.com/kometbomb/klystrack) | 556 | C | Tracker chiptune leve p/ compor música retrô. |
| [Dn-Programming-Core-Management/Dn-FamiTracker](https://github.com/Dn-Programming-Core-Management/Dn-FamiTracker) | 550 | C | Tracker estilo NES/Famicom melhorado; música 8-bit autêntica para o jogo. |
| [mjhydri/BeatNet](https://github.com/mjhydri/BeatNet) | 546 | Python | Detecção de batida, tempo e compasso em música (tempo real e offline): base para jogo de ritmo sincronizado com a trilha. |
| [jthlim/impulse-tracker](https://github.com/jthlim/impulse-tracker) | 459 | Assembly | Código-fonte original do Impulse Tracker; referência histórica de tracker musical. |
| [mywave82/opencubicplayer](https://github.com/mywave82/opencubicplayer) | 458 | C | Player e visualizador de música tracker/chiptune (MOD, S3M, IT) para estudar formatos clássicos. |
| [b1rdmania/motif](https://github.com/b1rdmania/motif) | 452 | TypeScript | Engine de síntese MIDI estilo Game Boy: transformar música em versão 8-bit de Game Boy. |
| [mason369/music-to-midi](https://github.com/mason369/music-to-midi) | 451 | Python | Converte áudio em MIDI multitrack, útil para reaproveitar melodia como dado editável. |
| [mbitsnbites/soundbox](https://github.com/mbitsnbites/soundbox) | 449 | JavaScript | Tracker/synth HTML5 p/ música de demo JS pequena (4K/8K) gerada por código. |
| [tommitytom/RetroPlug](https://github.com/tommitytom/RetroPlug) | 402 | TypeScript | Frontend de emuladores Game Boy/NES focado em criar música chiptune, também como plugin. |
| [fabox-os/Pro-Wave](https://github.com/fabox-os/Pro-Wave) | 396 | Rust | DAW de produção musical em Rust (pistas, MIDI, piano roll, mixer, synth) para Windows/Mac/Linux: compor e mixar trilha. |
| [HertzDevil/0CC-FamiTracker](https://github.com/HertzDevil/0CC-FamiTracker) | 333 | C++ | FamiTracker estendido: compor música de NES/Famicom com mais canais e efeitos. |
| [bbbradsmith/nsfplay](https://github.com/bbbradsmith/nsfplay) | 327 | C++ | Player de arquivos de som NSF do NES: tocar e estudar chiptune de NES no PC. |
| [grumdrig/jsfxr](https://github.com/grumdrig/jsfxr) | 284 | JavaScript | Gerador de SFX 8-bit estilo sfxr no navegador. |
| [nukeykt/Nuked-OPN2](https://github.com/nukeykt/Nuked-OPN2) | 274 | C | Emulação precisa do chip YM2612, o som FM do Mega Drive. |
| [astriiddev/Ami-Sampler-VST](https://github.com/astriiddev/Ami-Sampler-VST) | 239 | C++ | Sampler VST 8-bit inspirado no Commodore Amiga para timbre chiptune. |
| [dgrfactory/spcplay](https://github.com/dgrfactory/spcplay) | 202 | Pascal | Player de música SPC700 do SNES com biblioteca de áudio. |
| [danfrz/PLEBTracker](https://github.com/danfrz/PLEBTracker) | 198 | C++ | Tracker de áudio em terminal (ncurses), inspirado em GoatTracker e MilkyTracker. |
| [jturcotte/chiptrack](https://github.com/jturcotte/chiptrack) | 191 | Rust | Sequenciador programável multiplataforma para o chip de som do Game Boy Advance. |
| [tmhglnd/total-serialism](https://github.com/tmhglnd/total-serialism) | 190 | JavaScript | Caixa de métodos de composição algorítmica; gerar melodia e padrão musical por código. |
| [hakihakii/bibibobo](https://github.com/hakihakii/bibibobo) | 175 | HTML | Gera voz blip estilo Animal Crossing/Undertale para diálogo de jogo indie. |
| [SthephanShinkufag/bytebeat-composer](https://github.com/SthephanShinkufag/bytebeat-composer) | 161 | JavaScript | Player/compositor bytebeat: música gerada por fórmulas curtas de código. |
| [Megus/chipnomad-tracker](https://github.com/Megus/chipnomad-tracker) | 148 | C++ | Tracker chiptune p/ portáteis tipo Anbernic RG35xx. |
| [kometbomb/prototracker](https://github.com/kometbomb/prototracker) | 132 | C++ | Tracker musical minimalista p/ chiptune. |
| [jpage8580/GTUltra](https://github.com/jpage8580/GTUltra) | 118 | C | GoatTracker estendido p/ compor música de Commodore 64 (SID) em estéreo. |
| [libsidplayfp/libsidplayfp](https://github.com/libsidplayfp/libsidplayfp) | 113 | C++ | Biblioteca p/ tocar música do chip SID do Commodore 64. |
| [igorski/VSTSID](https://github.com/igorski/VSTSID) | 109 | C++ | Plugin VST do sintetizador SID do Commodore 64; som chiptune autêntico na DAW. |
| [dannye/crystal-tracker](https://github.com/dannye/crystal-tracker) | 72 | C++ | Editor de música e som para engines de som estilo pokecrystal (Game Boy): chiptune de GBC. |
| [Arhythmetic-Units/PotatoChips](https://github.com/Arhythmetic-Units/PotatoChips) | 59 | C++ | Chips de som clássicos no VCV Rack: osciladores chiptune, FM e wavetables. |
| [cagpie/PicoAudio.js](https://github.com/cagpie/PicoAudio.js) | 57 | JavaScript | Biblioteca JavaScript para tocar arquivo MIDI na web: trilha MIDI leve no navegador. |
| [MightyPrinny/godot-FLMusicLib](https://github.com/MightyPrinny/godot-FLMusicLib) | 54 | C | Biblioteca Godot para tocar MP3, chiptune e música tracker (Game Music Emu, OpenMPT). |
| [kometbomb/prototracker-modular](https://github.com/kometbomb/prototracker-modular) | 52 | C++ | Tracker com síntese modular para compor música de jogo. |
| [akustikrausch/protracker4](https://github.com/akustikrausch/protracker4) | 49 | Assembly | ProTracker 4.1 do Amiga (8 canais): o tracker clássico de MOD para trilha retrô autêntica. |
| [uilianks/chirp](https://github.com/uilianks/chirp) | 44 | TypeScript | SFX e música como código: DSL de síntese que exporta WAV/OGG, loops chiptune e bancos de áudio. |
| [detomon/BlipKit](https://github.com/detomon/BlipKit) | 44 | C | Biblioteca C que emula o som de chips antigos: SFX e música chiptune gerados no código. |
| [patausx/descry](https://github.com/patausx/descry) | 44 | C++ | Tracker e instrumento ao vivo para Nintendo 3DS, com síntese e samples. |

### Animação, tween e partículas (21)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [juliangarnier/anime](https://github.com/juliangarnier/anime) | 76.2k | JavaScript | Animação JS leve p/ DOM, SVG e objetos (UI e sprite). |
| [motiondivision/motion](https://github.com/motiondivision/motion) | 37k | TypeScript | Animação declarativa moderna (sucessor do Framer Motion). |
| [greensock/GSAP](https://github.com/greensock/GSAP) | 32.6k | JavaScript | O padrão de animação web: tween, timeline, ScrollTrigger, física de movimento. |
| [pmndrs/react-spring](https://github.com/pmndrs/react-spring) | 29.4k | TypeScript | Animação com física de mola p/ React/Three. |
| [liriliri/eruda](https://github.com/liriliri/eruda) | 21.3k | JavaScript | Console de debug no celular (ver erro sem PC). |
| [PavelDoGreat/WebGL-Fluid-Simulation](https://github.com/PavelDoGreat/WebGL-Fluid-Simulation) | 17.1k | JavaScript | Simulação de fluido WebGL famosa; efeito de fumaça/tinta interativo. |
| [theatre-js/theatre](https://github.com/theatre-js/theatre) | 13.4k | TypeScript | Editor de animação/cinemática p/ Three.js e DOM (keyframes visuais). |
| [catdad/canvas-confetti](https://github.com/catdad/canvas-confetti) | 12.9k | JavaScript | Confete de vitória em uma linha. |
| [tweenjs/tween.js](https://github.com/tweenjs/tween.js) | 10.2k | TypeScript | Tween simples e leve p/ valores/objetos em jogo. |
| [tsparticles/tsparticles](https://github.com/tsparticles/tsparticles) | 9.2k | TypeScript | Partículas configuráveis (fundo, confete, neve, rede). |
| [mrdoob/stats.js](https://github.com/mrdoob/stats.js) | 9.2k | JavaScript | Medidor de FPS/ms p/ otimizar o jogo. |
| [tengbao/vanta](https://github.com/tengbao/vanta) | 7.6k | JavaScript | Fundos 3D animados prontos; menu principal e tela de título com movimento sem modelar nada. |
| [drawcall/Proton](https://github.com/drawcall/Proton) | 2.6k | JavaScript | Engine de partículas 2D/3D p/ canvas/WebGL. |
| [georgealways/lil-gui](https://github.com/georgealways/lil-gui) | 1.7k | JavaScript | Painel de controles p/ ajustar parâmetro ao vivo (luz, física, shader). |
| [filippocalippo/StykAnimate-App](https://github.com/filippocalippo/StykAnimate-App) | 1.7k | JavaScript | App de animação de boneco de palito para Windows, Linux e navegador; rascunhar movimento e cutscene simples. |
| [Alchemist0823/three.quarks](https://github.com/Alchemist0823/three.quarks) | 1.5k | TypeScript | Sistema de partículas e VFX para three.js; explosão, fumaça, magia e rastro em jogo 3D web. |
| [mapbox/webgl-wind](https://github.com/mapbox/webgl-wind) | 1.1k | JavaScript | Partículas de vento em GPU; referência de compute em shader. |
| [LottieFiles/dotlottie-web](https://github.com/LottieFiles/dotlottie-web) | 982 | TypeScript | Player Lottie/dotLottie rápido em Rust/WASM; animação vetorial leve em menu e HUD web. |
| [nudibranchrecords/hedron](https://github.com/nudibranchrecords/hedron) | 518 | JavaScript | Apresentações visuais ao vivo com criações Three.js; fundos e efeitos reativos para jogo/show. |
| [HarukiExplorer/TsubuNova](https://github.com/HarukiExplorer/TsubuNova) | 180 | JavaScript | Editor de VFX 3D no navegador: partículas e shaders exportáveis p/ engines. |
| [effekseer/Effekseer](https://github.com/effekseer/Effekseer) | 3.0k | C | Editor de efeito de partícula (magia/explosão/hit) com runtime Unity/Unreal/Godot/WebGL e export de sprite 2D; ver ferramentas/repos-3d-do-reel.md. |

### Assets, modelos e otimização (91)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 33.8k | Rust | Motor de modelagem 3D em Rust com CLI e servidor MCP; gerar/editar modelo 3D por código e automação. |
| [blender/blender](https://github.com/blender/blender) | 24k | C++ | Modelagem, rig, animação, sculpt e render; a fábrica de assets 3D. |
| [img2threejs/img2threejs](https://github.com/img2threejs/img2threejs) | 23.5k | Python | Reconstrói objeto de imagem de referência como modelo Three.js procedural pronto para animar; gerar prop 3D a partir de foto/conceito. |
| [assimp/assimp](https://github.com/assimp/assimp) | 13.4k | C++ | Importa 40+ formatos 3D e converte p/ o seu pipeline. |
| [alicevision/Meshroom](https://github.com/alicevision/Meshroom) | 13.2k | Python | Fotogrametria: foto vira modelo 3D realista. |
| [nerfstudio-project/nerfstudio](https://github.com/nerfstudio-project/nerfstudio) | 12.4k | Python | NeRF/gaussian splatting; cena real capturada virando 3D. |
| [playcanvas/supersplat](https://github.com/playcanvas/supersplat) | 10.9k | TypeScript | Editor de Gaussian Splats 3D: limpar e preparar cenário capturado/fotorrealista para usar no jogo. |
| [zeux/meshoptimizer](https://github.com/zeux/meshoptimizer) | 9.6k | C++ | Otimização/compressão de malha e gltfpack; render mais rápido. |
| [agmmnn/awesome-blender](https://github.com/agmmnn/awesome-blender) | 8.1k | TypeScript | Lista curada de add-ons, assets e tutoriais de Blender para pipeline 3D. |
| [google/draco](https://github.com/google/draco) | 7.6k | C++ | Compressão de malha 3D; modelo baixa muito mais rápido. |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | 6.9k | Python | Gera sprite sheets 2D, mapas, frames PNG transparentes e GIFs animados a partir de prompt. |
| [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) | 6.9k | Python | Workflows de Blender para agentes de IA: modelagem, UV, PBR, baking, rig, animação e exportação. |
| [RodZill4/material-maker](https://github.com/RodZill4/material-maker) | 6.6k | GDScript | Cria material PBR procedural por nós (textura sem pintar na mão). |
| [JannisX11/blockbench](https://github.com/JannisX11/blockbench) | 6.4k | JavaScript | Editor low-poly/voxel no navegador; modelo estilo Minecraft/PS1 fácil. |
| [wjakob/instant-meshes](https://github.com/wjakob/instant-meshes) | 6.4k | C++ | Retopologia automática; transformar sculpt pesado em malha leve. |
| [lxfater/inpaint-web](https://github.com/lxfater/inpaint-web) | 6.1k | TypeScript | Inpainting e upscale de imagem com IA direto no navegador (WebGPU/WASM); limpar e ampliar textura/sprite sem instalar nada. |
| [cnr-isti-vclab/meshlab](https://github.com/cnr-isti-vclab/meshlab) | 6k | C++ | Processamento e limpeza de malha 3D; corrigir modelo escaneado ou importado. |
| [pmndrs/gltfjsx](https://github.com/pmndrs/gltfjsx) | 5.9k | JavaScript | Transforma glTF em componente React Three pronto. |
| [scenario-labs/skills](https://github.com/scenario-labs/skills) | 5.3k | Python | Skills para gerar imagem, vídeo, áudio e 3D com IA mantendo personagem consistente; pipeline de asset assistido por agente. |
| [f3d-app/f3d](https://github.com/f3d-app/f3d) | 5.2k | C++ | Visualizador 3D rápido e minimalista; conferir modelo exportado antes de importar no jogo. |
| [xiangechen/chili3d](https://github.com/xiangechen/chili3d) | 5.1k | TypeScript | CAD 3D no navegador com modelagem paramétrica e direta; criar props e peças para o jogo. |
| [aldegad/sprite-gen](https://github.com/aldegad/sprite-gen) | 4.8k | Python | Gera sprites 2D e atlas de animação limpos, com linhas de estado, limpeza de alfa e extração de frames. |
| [build123d/build123d](https://github.com/build123d/build123d) | 4.2k | Python | Biblioteca Python de CAD programático; gerar modelos/props 3D por código. |
| [kovacsv/Online3DViewer](https://github.com/kovacsv/Online3DViewer) | 3.8k | JavaScript | Visualizador de modelos 3D no navegador; conferir asset antes de importar para a engine. |
| [AcademySoftwareFoundation/openvdb](https://github.com/AcademySoftwareFoundation/openvdb) | 3.6k | C++ | Estrutura de dados volumétrica esparsa (fumaça, nuvem, terreno voxel) usada em produção 3D. |
| [nidorx/matcaps](https://github.com/nidorx/matcaps) | 3.4k | JavaScript | Biblioteca enorme de texturas matcap por cor; dar material bonito a modelo low-poly sem montar iluminação complexa. |
| [guillaumechereau/goxel](https://github.com/guillaumechereau/goxel) | 3.3k | C++ | Editor voxel open-source multiplataforma. |
| [BinomialLLC/basis_universal](https://github.com/BinomialLLC/basis_universal) | 3.2k | C++ | Compressão de textura GPU (KTX2/Basis); textura leve sem perder qualidade. |
| [mkkellogg/GaussianSplats3D](https://github.com/mkkellogg/GaussianSplats3D) | 3k | JavaScript | Gaussian splatting no Three.js; cenário fotorrealista no navegador. |
| [gildor2/UEViewer](https://github.com/gildor2/UEViewer) | 3k | C++ | Visualizar e exportar assets de Unreal Engine 1-4; estudar formato e modelo de jogo. |
| [syoyo/tinygltf](https://github.com/syoyo/tinygltf) | 2.6k | HTML | Biblioteca pequena em C para carregar modelo glTF 2.0 em engine própria. |
| [fougue/mayo](https://github.com/fougue/mayo) | 2.4k | C++ | Visualizador e conversor 3D CAD; converter e inspecionar modelo de formatos de engenharia. |
| [facebookincubator/FBX2glTF](https://github.com/facebookincubator/FBX2glTF) | 2.4k | C++ | Converte FBX (Mixamo/Unity) p/ glTF web. |
| [Achno/gowall](https://github.com/Achno/gowall) | 2.3k | Go | Extrair e converter paleta de cores de imagem e upscale; padronizar cor de asset e sprite. |
| [fanvanzh/3dtiles](https://github.com/fanvanzh/3dtiles) | 2.3k | C++ | Ferramentas rápidas de conversão para 3D Tiles; preparar cidade/terreno grande para streaming no jogo. |
| [KhronosGroup/UnityGLTF](https://github.com/KhronosGroup/UnityGLTF) | 2.3k | C# | Loader glTF 2.0 em tempo de execução para Unity; importar modelo web/moderno no projeto Unity. |
| [donmccurdy/glTF-Transform](https://github.com/donmccurdy/glTF-Transform) | 2.2k | TypeScript | CLI/SDK p/ inspecionar, otimizar e converter glTF. |
| [CesiumGS/gltf-pipeline](https://github.com/CesiumGS/gltf-pipeline) | 2.1k | JavaScript | Ferramentas de pipeline para otimizar assets glTF antes de publicar o jogo. |
| [jkuhlmann/cgltf](https://github.com/jkuhlmann/cgltf) | 2k | C | Loader/escritor glTF 2.0 em um arquivo C99 para engine própria. |
| [scenario-labs/blender-plugin](https://github.com/scenario-labs/blender-plugin) | 2k | Python | Plugin de IA no Blender que gera imagem, 3D e material PBR na viewport; acelerar asset e textura. |
| [fogleman/sdf](https://github.com/fogleman/sdf) | 2k | Python | Geração de malha 3D por SDF (signed distance field) em Python; criar modelo procedural por fórmula. |
| [JetBrains/svg-sprite-loader](https://github.com/JetBrains/svg-sprite-loader) | 2k | JavaScript | Loader Webpack para sprite SVG; empacotar ícone e arte vetorial do jogo. |
| [svg-sprite/svg-sprite](https://github.com/svg-sprite/svg-sprite) | 2k | JavaScript | Otimiza arquivos SVG e os empacota em sprites com folhas de estilo; ícones e UI vetorial leves. |
| [WASasquatch/was-node-suite-comfyui](https://github.com/WASasquatch/was-node-suite-comfyui) | 1.9k | Python | Nós ComfyUI de imagem, filtro, máscara, texto e animação; gerar e tratar asset com IA. |
| [CesiumGS/obj2gltf](https://github.com/CesiumGS/obj2gltf) | 1.9k | JavaScript | Converte OBJ p/ glTF. |
| [xibyte/jsketcher](https://github.com/xibyte/jsketcher) | 1.8k | JavaScript | Modelador paramétrico 2D/3D em JavaScript puro; criar peça e objeto procedural no navegador. |
| [daavoo/pyntcloud](https://github.com/daavoo/pyntcloud) | 1.5k | Python | Biblioteca Python para nuvem de pontos 3D; tratar captura e cenário escaneado. |
| [atteneder/glTFast](https://github.com/atteneder/glTFast) | 1.5k | C# | Importação/exportação glTF eficiente para Unity; trazer modelo web/Blender para dentro da Unity. |
| [lakshaybhushan/vecto3d](https://github.com/lakshaybhushan/vecto3d) | 1.5k | TypeScript | Converter SVG em modelo 3D; transformar logo e ícone em objeto do jogo. |
| [Bingeljell/image-to-3dlab](https://github.com/Bingeljell/image-to-3dlab) | 1.5k | Python | Pipeline imagem/texto para personagem 3D texturizado, com rig e animação, rodando local; asset de personagem gerado por IA para indie. |
| [vengi-voxel/vengi](https://github.com/vengi-voxel/vengi) | 1.5k | C | Ferramentas voxel open-source: editor, conversor e thumbnailer. |
| [GPUOpen-Tools/compressonator](https://github.com/GPUOpen-Tools/compressonator) | 1.5k | C++ | Suíte da AMD para compressão e otimização de textura e modelo 3D; jogo mais leve e rápido de carregar. |
| [KhronosGroup/KTX-Software](https://github.com/KhronosGroup/KTX-Software) | 1.4k | C++ | Ferramentas de textura KTX2 p/ web/mobile. |
| [DreamTechAI/Direct3D-S2](https://github.com/DreamTechAI/Direct3D-S2) | 1.3k | Python | Modelo de geração 3D em larga escala (NeurIPS 2025); criar modelo 3D com IA para asset de jogo. |
| [odrick/free-tex-packer](https://github.com/odrick/free-tex-packer) | 1.3k | JavaScript | Empacota sprites em atlas (menos draw call, carregamento rápido). |
| [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | 1.3k | Python | Skill para gerar sprite de personagem pixel art com manequins CC0 em 8 direções e montagem de sheet. |
| [KhronosGroup/glTF-Sample-Assets](https://github.com/KhronosGroup/glTF-Sample-Assets) | 1.2k | TypeScript | Modelos glTF oficiais de teste (PBR, animação, morph). |
| [lucas-martinic/polyfork-catalog](https://github.com/lucas-martinic/polyfork-catalog) | 1.2k |  | Catálogo de milhares de modelos low-poly GLB gratuitos (CC BY 4.0) para Three.js e web. |
| [Siccity/GLTFUtility](https://github.com/Siccity/GLTFUtility) | 1.1k | C# | Importador glTF simples para Unity; trazer modelo web para a engine. |
| [thi-ng/geom](https://github.com/thi-ng/geom) | 1k | Clojure | Toolkit de geometria 2D/3D para Clojure/ClojureScript: formas, interseção e malha para jogo procedural web. |
| [JustinSDK/dotSCAD](https://github.com/JustinSDK/dotSCAD) | 940 | OpenSCAD | Biblioteca que facilita a matemática ao modelar no OpenSCAD; props procedurais. |
| [storytold/texturecraft](https://github.com/storytold/texturecraft) | 929 | Rust | Fluxo open-source de pintura de textura 3D. |
| [islandmed/SculptForge](https://github.com/islandmed/SculptForge) | 887 | C++ | Escultura 3D gratuita multiplataforma com remeshing, pintura, LODs prontos para jogo e envio ao Unreal. |
| [visgl/loaders.gl](https://github.com/visgl/loaders.gl) | 866 | TypeScript | Loaders de formatos grandes de visualização, incluindo 3D Tiles; carregar cenário e nuvem de pontos no jogo web. |
| [PrincessGod/objTo3d-tiles](https://github.com/PrincessGod/objTo3d-tiles) | 839 | JavaScript | Converte modelo OBJ para 3D Tiles; preparar cenário grande para streaming progressivo. |
| [Nieobie/game-icon-pack](https://github.com/Nieobie/game-icon-pack) | 749 | JavaScript | Pacote com mais de 800 ícones em estilo arredondado para UI/inventário de jogo. |
| [HotpotDesign/Game-Assets-And-Resources](https://github.com/HotpotDesign/Game-Assets-And-Resources) | 747 |  | Coleção de assets e recursos gratuitos e pagos para jogo 2D, 3D, mobile, Steam e Unity. |
| [sgenoud/replicad](https://github.com/sgenoud/replicad) | 741 | TypeScript | Biblioteca para construir modelos 3D por código no navegador. |
| [onuncapca1973/patchmind-free-api-for-blender](https://github.com/onuncapca1973/patchmind-free-api-for-blender) | 717 |  | IA gratuita no Blender que retexturiza, muda estilo, esculpe ou troca apenas a região selecionada do modelo. |
| [BabylonJS/Exporters](https://github.com/BabylonJS/Exporters) | 710 | Wolfram Language | Exportadores para Babylon.js e glTF; levar modelo de ferramenta 3D para o jogo web. |
| [Sunghwan0112/spritecast](https://github.com/Sunghwan0112/spritecast) | 667 | Python | Plugin para gerar sprite de jogo no ângulo exato da câmera e no estilo da arte, com personagem em 8 direções. |
| [playcanvas/supersplat-viewer](https://github.com/playcanvas/supersplat-viewer) | 656 | TypeScript | Visualizador rápido de Gaussian Splats; exibir cenário fotorrealista capturado no navegador. |
| [gltf-rs/gltf](https://github.com/gltf-rs/gltf) | 651 | Rust | Crate Rust para carregar glTF 2.0 em engine própria. |
| [spnda/fastgltf](https://github.com/spnda/fastgltf) | 639 | C++ | Biblioteca C++ moderna de glTF 2.0 focada em velocidade e correção; carregar modelo rápido no jogo nativo. |
| [microsoft/glTF-SDK](https://github.com/microsoft/glTF-SDK) | 635 | C++ | SDK C++ oficial para ler/escrever glTF; pipeline de modelo 3D em ferramenta/engine própria. |
| [cpetry/NormalMap-Online](https://github.com/cpetry/NormalMap-Online) | 617 | JavaScript | Gera normal map a partir de imagem, no navegador. |
| [vpenades/SharpGLTF](https://github.com/vpenades/SharpGLTF) | 605 | C# | Leitor e escritor glTF para .NET; pipeline de modelo em C#. |
| [samalexander/three-csg-ts](https://github.com/samalexander/three-csg-ts) | 593 | TypeScript | Biblioteca CSG para Three.js; cortar e fundir geometria 3D (porta em parede, terreno destrutível). |
| [LoHhhha/LATO.2](https://github.com/LoHhhha/LATO.2) | 590 | Python | Geração de malha 3D por IA a partir de fluxo de vértices e topologia; experimentar asset gerado. |
| [DSchroer/dslcad](https://github.com/DSchroer/dslcad) | 542 | Rust | Linguagem para construir modelo 3D por código; objeto e cenário paramétrico reproduzível. |
| [LucasDower/ObjToSchematic](https://github.com/LucasDower/ObjToSchematic) | 538 | TypeScript | Converte modelo 3D para formatos do Minecraft; transformar cenário em construção voxel jogável. |
| [Zarbuz/FileToVox](https://github.com/Zarbuz/FileToVox) | 528 | C# | Converte arquivos para o formato voxel do MagicaVoxel. |
| [jpaver/opengametools](https://github.com/jpaver/opengametools) | 431 | C++ | Ferramentas C++ leves de gamedev, incluindo loader completo de cena .vox do MagicaVoxel. |
| [mifsopo1/MifBlender](https://github.com/mifsopo1/MifBlender) | 387 | Python | Servidor MCP e add-on do Blender com ferramentas para modelagem, escultura, rig e animação assistidos por IA. |
| [instruktlabs/kiln](https://github.com/instruktlabs/kiln) | 376 | JavaScript | Construir e revisar assets 3D procedurais com agente de código, com exportação GLB. |
| [HappyOnigiri/PixelRefiner](https://github.com/HappyOnigiri/PixelRefiner) | 305 | TypeScript | Limpa pixel art gerada, detecta grade, converte paleta e otimiza sprite no navegador. |
| [mvximenko/rpg-card](https://github.com/mvximenko/rpg-card) | 276 | JavaScript | Gerador de cartas de RPG estilo Magic; prototipar carta de jogo de cartas. |
| [DeerTears/GB-Studio-Community-Assets](https://github.com/DeerTears/GB-Studio-Community-Assets) | 241 | Assembly | Assets originais da comunidade para GB Studio, sem exigência de atribuição. |
| [CTR-tools/CTR-tools](https://github.com/CTR-tools/CTR-tools) | 191 | C# | Ferramentas para ler arquivos do Crash Team Racing (PS1); estudar formato de asset retrô. |
| [ace-dent/8x8.me](https://github.com/ace-dent/8x8.me) | 127 | Lua | Padrões de preenchimento 8x8 monocromáticos para arte pixel/retrô. |
| [BrianMacIntosh/icon-machine](https://github.com/BrianMacIntosh/icon-machine) | 127 | JavaScript | Gerador procedural de ícones pixel art no navegador. |

### Editores de arte, pixel e mapa (61)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [aseprite/aseprite](https://github.com/aseprite/aseprite) | 41.7k | C++ | O editor de pixel art/sprite animado padrão da indústria indie. |
| [mapeditor/tiled](https://github.com/mapeditor/tiled) | 13.2k | C++ | Editor de tilemap padrão; Phaser/Godot/Unity importam o formato. |
| [piskelapp/piskel](https://github.com/piskelapp/piskel) | 13.1k | TypeScript | Editor de sprite/pixel art direto no navegador. |
| [Orama-Interactive/Pixelorama](https://github.com/Orama-Interactive/Pixelorama) | 11.5k | GDScript | Editor pixel art open-source completo (Godot). |
| [KDE/krita](https://github.com/KDE/krita) | 11k | C++ | Pintura digital profissional gratuita (concept, textura, sprite). |
| [open-pencil/open-pencil](https://github.com/open-pencil/open-pencil) | 10.9k | TypeScript | Editor de design open-source estilo Figma; desenhar telas, HUD e menus do jogo. |
| [chrismaltby/gb-studio](https://github.com/chrismaltby/gb-studio) | 9.5k | TypeScript | Criar jogo de Game Boy sem código; referência de editor amigável. |
| [LibreSprite/LibreSprite](https://github.com/LibreSprite/LibreSprite) | 9k | C++ | Fork gratuito do Aseprite antigo. |
| [opentoonz/opentoonz](https://github.com/opentoonz/opentoonz) | 8.6k | C++ | Animação 2D quadro a quadro profissional e gratuita. |
| [PixiEditor/PixiEditor](https://github.com/PixiEditor/PixiEditor) | 8.2k | C# | Editor 2D universal (pixel, vetor, animação). |
| [GNOME/gimp](https://github.com/GNOME/gimp) | 6.7k | C | Editor de imagem gratuito completo (textura, sprite, UI). |
| [jvalen/pixel-art-react](https://github.com/jvalen/pixel-art-react) | 6.1k | JavaScript | App web em React para desenhar e animar pixel art direto no navegador. |
| [deepnight/ldtk](https://github.com/deepnight/ldtk) | 5.2k | Haxe | Editor de nível moderno (auto-tile, entidades) do criador de Dead Cells. |
| [inkscape/inkscape](https://github.com/inkscape/inkscape) | 4.2k |  | Editor vetorial gratuito p/ UI, ícone e arte 2D. |
| [Hugo-Dz/spritefusion-pixel-snapper](https://github.com/Hugo-Dz/spritefusion-pixel-snapper) | 3.7k | Rust | Encaixa pixel art bagunçada (inclusive gerada por IA) numa grade perfeita; conserta sprite antes de usar. |
| [cloudhead/rx](https://github.com/cloudhead/rx) | 3.5k | Rust | Editor de pixel art moderno e minimalista para sprite. |
| [TrenchBroom/TrenchBroom](https://github.com/TrenchBroom/TrenchBroom) | 3k | C++ | Editor de fases 3D multiplataforma estilo Quake/Hammer, com brushes e texturização. |
| [IndieSmiths/nodezator](https://github.com/IndieSmiths/nodezator) | 2.8k | Python | Editor de nós em Python de uso geral: montar ferramenta visual própria (diálogo, quest, pipeline) sem começar do zero. |
| [pencil2d/pencil](https://github.com/pencil2d/pencil) | 2k | C++ | Animação 2D desenhada à mão, simples e gratuita. |
| [giventofly/pixelit](https://github.com/giventofly/pixelit) | 1.8k | JavaScript | Converte imagem em pixel art; gerar sprite/base pixelada a partir de foto ou arte. |
| [HaD0Yun/CozyClay](https://github.com/HaD0Yun/CozyClay) | 1.8k | JavaScript | Previs no navegador: bloquear cena, posar personagem e autorar movimento/corte de câmera; planejar cutscene e enquadramento. |
| [tengge1/ShadowEditor](https://github.com/tengge1/ShadowEditor) | 1.7k | JavaScript | Editor de cena 3D multiplataforma baseado em Three.js, para desktop e web. |
| [rgab1508/PixelCraft](https://github.com/rgab1508/PixelCraft) | 1.6k | JavaScript | Editor de pixel art no navegador para sprite. |
| [cvdlab/react-planner](https://github.com/cvdlab/react-planner) | 1.5k | JavaScript | Editor de planta 2D com navegação 3D; desenhar interior de casa/mapa e testar o espaço em 3D. |
| [SonyWWS/LevelEditor](https://github.com/SonyWWS/LevelEditor) | 1.4k | C# | Editor de nível WYSIWYG da Sony para montar fase, posicionar objeto e editar terreno; referência de ferramenta de level design. |
| [dsoft20/psx_retroshader](https://github.com/dsoft20/psx_retroshader) | 1.2k | GLSL | Shader que emula o render do PS1 (vertex snap, affine, dither). |
| [Sprytile/Sprytile](https://github.com/Sprytile/Sprytile) | 1.2k | Python | Addon Blender p/ montar cenário low-poly com tiles pintados. |
| [mitchcurtis/slate](https://github.com/mitchcurtis/slate) | 1.2k | C++ | Editor de pixel art direto ao ponto para sprite e tile. |
| [lospec/pixel-editor](https://github.com/lospec/pixel-editor) | 1.2k | JavaScript | Ferramenta online de pixel art em canvas, do Lospec. |
| [LogicalError/realtime-CSG-for-unity](https://github.com/LogicalError/realtime-CSG-for-unity) | 1k | C# | Editor de fases CSG em tempo real para Unity, desenhando geometria com brushes. |
| [jenissimo/unfake.js](https://github.com/jenissimo/unfake.js) | 1k | JavaScript | Corrige pixel art gerada por IA no navegador; limpar sprite borrado e recuperar a grade de pixels. |
| [vnen/godot-tiled-importer](https://github.com/vnen/godot-tiled-importer) | 900 | GDScript | Plugin Godot para importar tilemap e tileset do Tiled. |
| [MenacingMecha/godot-psx-style-demo](https://github.com/MenacingMecha/godot-psx-style-demo) | 748 | GDScript | Demo Godot com shaders/materiais estilo PS1 prontos p/ estudar. |
| [Hubs-Foundation/Spoke](https://github.com/Hubs-Foundation/Spoke) | 679 | JavaScript | Editor visual de ambiente 3D do Mozilla Hubs; montar cenário e sala virtual sem código. |
| [jaisurya-dev-art/rigby2d](https://github.com/jaisurya-dev-art/rigby2d) | 641 | JavaScript | Editor open-source de animação esquelética 2D com auto-rig de PSD, IK, física e lip-sync; personagem 2D articulado estilo Spine. |
| [zhangbo126/threejs-3dmodel-edit](https://github.com/zhangbo126/threejs-3dmodel-edit) | 635 | Vue | Editor visual de modelos/cenas Three.js com importação/exportação, materiais, luz e animação. |
| [Kully/pixel-paint](https://github.com/Kully/pixel-paint) | 601 | JavaScript | Ferramenta de arte para sprite 32x32. |
| [Seanba/Tiled2Unity](https://github.com/Seanba/Tiled2Unity) | 505 | C# | Exportar mapa do Tiled (TMX) para Unity. |
| [Garux/netradiant-custom](https://github.com/Garux/netradiant-custom) | 476 | C++ | Editor de nível multiplataforma p/ jogos id Tech (Quake/Doom): brush, textura e luz. |
| [rednblackgames/HyperLap2D](https://github.com/rednblackgames/HyperLap2D) | 451 | Java | Editor visual de mundos e cenas 2D complexas, independente de plataforma. |
| [setchi/NoteEditor](https://github.com/setchi/NoteEditor) | 446 | C# | Editor de notas/fases p/ jogo de ritmo. |
| [Cammin/LDtkToUnity](https://github.com/Cammin/LDtkToUnity) | 430 | C# | Importador de mapa LDtk p/ Unity. |
| [H2xDev/GodotVMF](https://github.com/H2xDev/GodotVMF) | 425 | GDScript | Roda mapas VMF do Valve Hammer dentro do Godot. |
| [naveenpeng/pyxel-edit](https://github.com/naveenpeng/pyxel-edit) | 393 | Rust | Editor pixel art por tiles com prévia ao vivo do mapa. |
| [irokaru/pixel-scaler](https://github.com/irokaru/pixel-scaler) | 264 | TypeScript | Ferramenta de upscale de pixel art mantendo o pixel nítido. |
| [idanarye/bevy-yoleck](https://github.com/idanarye/bevy-yoleck) | 233 | Rust | Kit para criar o próprio editor de níveis dentro do Bevy (Rust): ferramenta de fase sob medida. |
| [codereader/DarkRadiant](https://github.com/codereader/DarkRadiant) | 180 | C++ | Editor de mapa p/ The Dark Mod e jogos idTech4/Doom 3. |
| [handsupmin/mono-pix](https://github.com/handsupmin/mono-pix) | 170 | TypeScript | Converte pixel art falsa/borrada em pixel art de verdade, no navegador. |
| [laleksic/tiny_csg](https://github.com/laleksic/tiny_csg) | 167 | C++ | Biblioteca C++ de CSG em tempo real a partir de brushes, base para editor de fases 3D. |
| [radiatoryang/scopa](https://github.com/radiatoryang/scopa) | 165 | C# | Plugin Unity de level design com suporte a mapas Quake/Half-Life (.MAP/.RMF/.VMF) e texturas WAD. |
| [RadicalCSG/com.chisel](https://github.com/RadicalCSG/com.chisel) | 156 | C# | Editor de níveis CSG para Unity: construir cenário por blocos somando e cortando volumes. |
| [IrishBruse/LDtkMonogame](https://github.com/IrishBruse/LDtkMonogame) | 117 | C# | Importador, renderizador e gerador de código LDtk para MonoGame. |
| [albin-johansson/tactile](https://github.com/albin-johansson/tactile) | 111 | C++ | Editor de tilemap simples, rápido e leve. |
| [TheGreatSimon/AnvilCSG](https://github.com/TheGreatSimon/AnvilCSG) | 92 |  | Level design por brush estilo Hammer dentro do Unity (CSG). |
| [Psychronic-Games/RPGReactor](https://github.com/Psychronic-Games/RPGReactor) | 76 | JavaScript | Editor de RPG open-source com runtime PixiJS/Three.js e compatibilidade com projetos RPG Maker MV/MZ. |
| [dannygaray60/godot-gamelevels-blueprint](https://github.com/dannygaray60/godot-gamelevels-blueprint) | 75 | GDScript | Blueprint no Godot para organizar salas/níveis e interligações, útil em metroidvania e jogo não-linear. |
| [Neop/mudmap2](https://github.com/Neop/mudmap2) | 53 | Java | Ferramenta de mapeamento p/ adventure de texto, MUD e MUSH. |
| [saworbit/hammerforge](https://github.com/saworbit/hammerforge) | 53 | GDScript | Plugin Godot de editor 3D por brushes estilo Hammer/TrenchBroom com CSG. |
| [SinlessDevil/UnityGridLevelEditor](https://github.com/SinlessDevil/UnityGridLevelEditor) | 51 | C# | Editor de níveis em grade para Unity, no editor e em runtime, para prototipar fase rápido. |
| [swordmaster2k/rpgwizard](https://github.com/swordmaster2k/rpgwizard) | 47 | Java | Criador de RPG 2D em Java. |
| [LBarimi/metroidvania-studio](https://github.com/LBarimi/metroidvania-studio) | 6 | C# | Editor de mapa 2D p/ metroidvania: salas conectadas, tilemap e minimapa, exporta JSON. |

### Shaders e pós-processamento (43)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [lettier/3d-game-shaders-for-beginners](https://github.com/lettier/3d-game-shaders-for-beginners) | 20.3k | C++ | Guia passo a passo: SSAO, DOF, normal map, iluminação. |
| [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) | 13.4k | JavaScript | 244 efeitos de pixel art em código pequeno; aplicar efeito retrô em sprite e cena 2D. |
| [openscad/openscad](https://github.com/openscad/openscad) | 10.9k | C++ | CAD por código; peça/objeto procedural preciso. |
| [patriciogonzalezvivo/thebookofshaders](https://github.com/patriciogonzalezvivo/thebookofshaders) | 7.1k | GLSL | O livro interativo p/ aprender shader do zero. |
| [patriciogonzalezvivo/glslViewer](https://github.com/patriciogonzalezvivo/glslViewer) | 5.4k | C++ | Sandbox GLSL por console para testar shader 2D/3D rápido, do autor do Book of Shaders. |
| [gdquest-demos/godot-shaders](https://github.com/gdquest-demos/godot-shaders) | 4.3k | GDShader | Biblioteca grande de shaders 2D e 3D gratuitos para Godot, com demos jogáveis para copiar e adaptar. |
| [paper-design/shaders](https://github.com/paper-design/shaders) | 4.2k | TypeScript | Shaders de canvas sem dependência, instaláveis via npm; fundos e efeitos prontos para tela de jogo web. |
| [patriciogonzalezvivo/lygia](https://github.com/patriciogonzalezvivo/lygia) | 3.6k | GLSL | Biblioteca de funções GLSL reutilizáveis (ruído, cor, SDF, luz). |
| [ruucm/shadergradient](https://github.com/ruucm/shadergradient) | 3.4k | TypeScript | Gradientes animados em shader para React/Framer/Figma; fundo vivo para menu e tela inicial. |
| [jscad/OpenJSCAD.org](https://github.com/jscad/OpenJSCAD.org) | 3.3k | JavaScript | Modelagem 3D por código no navegador (CAD paramétrico). |
| [pmndrs/postprocessing](https://github.com/pmndrs/postprocessing) | 3.1k | JavaScript | Pós-processamento Three.js: bloom, DOF, glitch, SMAA, vinheta. |
| [gre/gl-react](https://github.com/gre/gl-react) | 3k | TypeScript | Escrever e compor shaders WebGL em React; efeito de tela, distorção e transição em jogo web. |
| [hydra-synth/hydra](https://github.com/hydra-synth/hydra) | 2.8k | JavaScript | Live coding visual; fundo psicodélico/reativo em tempo real. |
| [patriciogonzalezvivo/glslEditor](https://github.com/patriciogonzalezvivo/glslEditor) | 2.6k | JavaScript | Editor de fragment shader WebGL para prototipar efeito visual. |
| [CrossGL/crosstl](https://github.com/CrossGL/crosstl) | 2.6k | Python | Traduz shader entre GLSL, HLSL, Metal, SPIR-V, Slang e WGSL; portar efeito entre engine/plataforma. |
| [elalish/manifold](https://github.com/elalish/manifold) | 2.5k | C++ | Geometria sólida (CSG) robusta; cortar/fundir malha sem quebrar. |
| [gl-transitions/gl-transitions](https://github.com/gl-transitions/gl-transitions) | 2.3k | GLSL | Coleção aberta de transições GL; troca de tela e efeito entre cenas. |
| [patriciogonzalezvivo/glslCanvas](https://github.com/patriciogonzalezvivo/glslCanvas) | 2.3k | JavaScript | Carrega shader GLSL em canvas HTML com WebGL; testar efeito de fundo e pós-processamento rápido. |
| [glslify/glslify](https://github.com/glslify/glslify) | 2.3k | JavaScript | Módulos GLSL com require/import no build. |
| [pmndrs/react-postprocessing](https://github.com/pmndrs/react-postprocessing) | 2k | TypeScript | Pós-processamento (bloom, DOF, glitch etc.) para react-three-fiber; acabamento visual em jogo 3D React. |
| [0beqz/realism-effects](https://github.com/0beqz/realism-effects) | 1.8k | Roff | Efeitos SSGI, motion blur e TRAA para deixar cena Three.js mais realista. |
| [Friduric/voxel-cone-tracing](https://github.com/Friduric/voxel-cone-tracing) | 960 | C++ | Iluminação global em tempo real com voxel cone tracing em C++ e GLSL. |
| [Kodrin/URP-PSX](https://github.com/Kodrin/URP-PSX) | 941 | C# | Plugin de gráfico retrô PSX para Unity URP com Shadergraph; visual de PS1 dentro da Unity. |
| [shader-park/shader-park-core](https://github.com/shader-park/shader-park-core) | 833 | JavaScript | Shader 2D/3D escrito em JS simples (SDF escultural). |
| [DeadlyRedCube/Cathode-Retro](https://github.com/DeadlyRedCube/Cathode-Retro) | 827 | HLSL | Shaders que emulam sinal NTSC em TV CRT, p/ visual retrô autêntico. |
| [basementstudio/shader-lab](https://github.com/basementstudio/shader-lab) | 741 | TypeScript | Toolkit para criar, empilhar e animar shaders; prototipar efeito visual de jogo. |
| [blurbusters/crt-beam-simulator](https://github.com/blurbusters/crt-beam-simulator) | 631 | GLSL | Shader que simula o feixe de elétrons de um CRT em tempo real. |
| [mausimus/ShaderBeam](https://github.com/mausimus/ShaderBeam) | 582 | C++ | Overlay de shaders CRT beam simulation no desktop Windows. |
| [AmesingFlank/taichi.js](https://github.com/AmesingFlank/taichi.js) | 536 | TypeScript | Computação e render em GPU no JavaScript; simulação e efeito pesado no navegador. |
| [RetroCrisis/Retro-Crisis-GDV-NTSC](https://github.com/RetroCrisis/Retro-Crisis-GDV-NTSC) | 487 |  | Presets de shader CRT/NTSC p/ libretro com visual de TV antiga. |
| [gjtorikian/Earthbound-Battle-Backgrounds-JS](https://github.com/gjtorikian/Earthbound-Battle-Backgrounds-JS) | 453 | JavaScript | Gera fundos psicodélicos estilo EarthBound em JavaScript. |
| [henriquelalves/SimpleGodotCRTShader](https://github.com/henriquelalves/SimpleGodotCRTShader) | 400 | GDScript | Shader CRT simples p/ Godot, efeito de TV antiga no jogo. |
| [viler-int10h/FFmpeg-CRT-transform](https://github.com/viler-int10h/FFmpeg-CRT-transform) | 360 | Batchfile | Simulação de CRT via FFmpeg; referência do visual tubo/scanline para render retrô. |
| [Zorochase/ultimate-retro-shader-collection](https://github.com/Zorochase/ultimate-retro-shader-collection) | 349 | GDShader | Shaders que trazem a estética de console de 5ª geração (PS1) ao Godot 4. |
| [hiulit/Godot-3-2D-CRT-Shader](https://github.com/hiulit/Godot-3-2D-CRT-Shader) | 309 | GLSL | Shader 2D p/ Godot que simula tela CRT retrô. |
| [marmitoTH/godot-psx-shaders](https://github.com/marmitoTH/godot-psx-shaders) | 296 | GLSL | Shaders de visual PS1 para Godot 3.1, arquivado; referência direta do efeito retrô para adaptar ao Godot atual. |
| [Cyanilux/URP_RetroCRTShader](https://github.com/Cyanilux/URP_RetroCRTShader) | 267 | C# | Shader Unity de TV retrô/VHS: curvatura CRT, scanlines e estática. |
| [dmitrykurash/vhs-productions](https://github.com/dmitrykurash/vhs-productions) | 216 | TypeScript | 69 filtros de vídeo analógico no navegador (VHS, CRT, filme) em shaders WebGL2. |
| [GarrettGunnell/Godot-PSX](https://github.com/GarrettGunnell/Godot-PSX) | 199 | GDScript | Shader PS1 fiel para Godot; visual serrilhado de PlayStation no Godot. |
| [ckosmic/minecraft-psx](https://github.com/ckosmic/minecraft-psx) | 106 | GLSL | Shaders estilo PlayStation 1 para Minecraft; referência do visual PS1 aplicado a mundo voxel. |
| [wyvernbw/godot-psxlike](https://github.com/wyvernbw/godot-psxlike) | 92 | GDShader | Shaders Godot para render fiel ao PSX; visual de PlayStation 1. |
| [jmickle66666666/PSX-Dither-Shader](https://github.com/jmickle66666666/PSX-Dither-Shader) | 82 | ShaderLab | Shader de dithering estilo PSX para Unity; o pontilhado clássico do PlayStation 1 na imagem. |
| [lferreira457/threejs-psx-shader](https://github.com/lferreira457/threejs-psx-shader) | 54 | JavaScript | Shader e efeitos estilo PSX para Three.js; gráfico de PS1 direto no jogo web 3D. |

### Procedural, IA e pathfinding (68)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [google-ai-edge/mediapipe](https://github.com/google-ai-edge/mediapipe) | 38.3k | C++ | Tracking de corpo/mão/rosto em tempo real (controle por câmera). |
| [mxgmn/WaveFunctionCollapse](https://github.com/mxgmn/WaveFunctionCollapse) | 25.6k | C# | WFC original; referência p/ geração procedural de nível/cidade. |
| [tensorflow/tfjs](https://github.com/tensorflow/tfjs) | 19.2k | TypeScript | Machine learning no navegador (visão, pose, classificação). |
| [BrainJS/brain.js](https://github.com/BrainJS/brain.js) | 14.8k | TypeScript | Rede neural simples em JS (NPC que aprende padrão). |
| [qiao/PathFinding.js](https://github.com/qiao/PathFinding.js) | 8.7k | JavaScript | Algoritmos de pathfinding em grade (A*, Dijkstra, JPS). |
| [mxgmn/MarkovJunior](https://github.com/mxgmn/MarkovJunior) | 8.7k | C# | Linguagem probabilística de geração procedural por padrões e restrições, com 153 exemplos: mapa, nível e textura gerados por regra. |
| [ml5js/ml5-library](https://github.com/ml5js/ml5-library) | 6.6k | JavaScript | ML amigável p/ criativo: pose, mão, rosto, som. |
| [BehaviorTree/BehaviorTree.CPP](https://github.com/BehaviorTree/BehaviorTree.CPP) | 4.3k | C++ | Behavior tree C++ robusta p/ IA de NPC. |
| [bitbrain/beehave](https://github.com/bitbrain/beehave) | 3.4k | GDScript | Behavior tree de IA p/ NPCs no Godot. |
| [limbonaut/limboai](https://github.com/limbonaut/limboai) | 3.2k | C++ | Behavior trees e máquinas de estado para Godot 4; IA de inimigo e NPC no editor. |
| [Tencent/behaviac](https://github.com/Tencent/behaviac) | 3.1k | C# | Framework de IA de jogo com behavior tree, máquina de estados e HTN, com ferramenta de design. |
| [ondras/rot.js](https://github.com/ondras/rot.js) | 2.7k | JavaScript | Toolkit roguelike: mapa procedural, FOV, pathfinding, RNG. |
| [mapbox/delaunator](https://github.com/mapbox/delaunator) | 2.7k | JavaScript | Triangulação Delaunay rapidíssima (mapa, terreno, malha). |
| [LingDong-/fishdraw](https://github.com/LingDong-/fishdraw) | 2.6k | JavaScript | Desenhos de peixes gerados proceduralmente; exemplo charmoso de geração procedural de criatura/sprite. |
| [galaxykate/tracery](https://github.com/galaxykate/tracery) | 2.2k | JavaScript | Gramática geradora de texto: nome, diálogo e quest procedural. |
| [davidbau/seedrandom](https://github.com/davidbau/seedrandom) | 2.1k | JavaScript | Aleatório com seed reproduzível (mesmo mundo p/ todos). |
| [prettymuchbryce/easystarjs](https://github.com/prettymuchbryce/easystarjs) | 1.9k | JavaScript | A* assíncrono p/ grade 2D (NPC andando no tilemap). |
| [jwagner/simplex-noise.js](https://github.com/jwagner/simplex-noise.js) | 1.9k | TypeScript | Ruído simplex rápido; terreno, nuvem, variação procedural. |
| [amethyst/bracket-lib](https://github.com/amethyst/bracket-lib) | 1.7k | Rust | Toolkit Rust para roguelike: mapa, FOV, pathfinding e render em terminal/2D. |
| [YGYOOO/WorldX](https://github.com/YGYOOO/WorldX) | 1.7k | TypeScript | Mundo dirigido por IA a partir de uma frase: gera mapas e personagens e simula histórias; referência de mundo/NPC autônomo. |
| [AsPJT/DungeonTemplateLibrary](https://github.com/AsPJT/DungeonTemplateLibrary) | 1.5k | C++ | Recursos e geração procedural de terreno e masmorra para roguelike. |
| [donmccurdy/three-pathfinding](https://github.com/donmccurdy/three-pathfinding) | 1.4k | JavaScript | Pathfinding em navmesh p/ Three.js. |
| [pravj/geopattern](https://github.com/pravj/geopattern) | 1.3k | Go | Gera padrões de imagem generativos a partir de texto; fundos e texturas procedurais. |
| [ashblue/fluid-behavior-tree](https://github.com/ashblue/fluid-behavior-tree) | 1.2k | C# | Behavior trees para Unity com API fluente em código. |
| [Sollimann/bonsai](https://github.com/Sollimann/bonsai) | 1.1k | Rust | Behavior trees determinísticas em Rust (com bindings Python) p/ IA de NPC. |
| [friggog/tree-gen](https://github.com/friggog/tree-gen) | 981 | Python | Geração procedural de árvores no Blender; vegetação de cenário sem modelar uma a uma. |
| [trekhleb/self-parking-car-evolution](https://github.com/trekhleb/self-parking-car-evolution) | 766 | TypeScript | Carro que aprende a estacionar com algoritmo genético; exemplo de IA evolutiva para NPC e veículo. |
| [SebLague/Pathfinding](https://github.com/SebLague/Pathfinding) | 709 | C# | A* explicado com código e visualização. |
| [FaronBracy/RogueSharp](https://github.com/FaronBracy/RogueSharp) | 637 | C# | Biblioteca .NET de geração de mapa, pathfinding e campo de visão para roguelike e jogo 2D em grade (inspirada no libtcod). |
| [PhiloLabs/fable51-worlds](https://github.com/PhiloLabs/fable51-worlds) | 537 | JavaScript | Mundos gerados via código; referência de geração procedural de cenário/mundo. |
| [linkdd/aitoolkit](https://github.com/linkdd/aitoolkit) | 533 | C++ | Toolkit para dar cérebro/comportamento a NPCs. |
| [kchapelier/wavefunctioncollapse](https://github.com/kchapelier/wavefunctioncollapse) | 529 | JavaScript | Wave Function Collapse em JS: gerar mapa/fase por regras de tile. |
| [quabug/EntitiesBT](https://github.com/quabug/EntitiesBT) | 497 | C# | Behavior tree para Unity ECS/DOTS; IA de NPC em arquitetura de entidades. |
| [Tw1ddle/MarkovNameGenerator](https://github.com/Tw1ddle/MarkovNameGenerator) | 472 | JavaScript | Gerador procedural de nomes e palavras com cadeia de Markov; nome de NPC, cidade e item. |
| [redblobgames/mapgen2](https://github.com/redblobgames/mapgen2) | 456 | JavaScript | Gerador de mapa procedural comentado (Red Blob Games). |
| [behavior3/behavior3js](https://github.com/behavior3/behavior3js) | 430 | JavaScript | Behavior tree p/ IA de NPC/inimigo. |
| [chengmarc/minecraft-citygen](https://github.com/chengmarc/minecraft-citygen) | 415 | Python | Gera uma cidade inteira a partir das suas construções no Minecraft. |
| [honzaap/Pathfinding](https://github.com/honzaap/Pathfinding) | 412 | JavaScript | Pathfinding sobre mapa real em qualquer lugar do mundo; rota de NPC/unidade em mapa de verdade. |
| [mikewesthad/navmesh](https://github.com/mikewesthad/navmesh) | 381 | JavaScript | Pathfinding com navmesh em JS, com wrappers para Phaser; NPC andando pelo cenário 2D. |
| [Azgaar/Armoria](https://github.com/Azgaar/Armoria) | 373 | JavaScript | Gerador e editor de heráldica; brasão procedural para reino, guilda e facção de RPG. |
| [LingDong-/ndwfc](https://github.com/LingDong-/ndwfc) | 343 | JavaScript | Wave Function Collapse N-dimensional com canvas infinito; gerar mapa e padrão procedural por regra. |
| [StarKnightt/jungle-trail](https://github.com/StarKnightt/jungle-trail) | 327 | JavaScript | Selva em primeira pessoa 100% procedural em Three.js, sem asset externo: textura, malha e som gerados em código. |
| [PrismarineJS/mineflayer-pathfinder](https://github.com/PrismarineJS/mineflayer-pathfinder) | 319 | JavaScript | Pathfinding que leva bot do ponto A ao B em mundo voxel; base para NPC que navega em terreno 3D em blocos. |
| [paulofmandown/rotLove](https://github.com/paulofmandown/rotLove) | 292 | Lua | Toolkit roguelike para LÖVE/Lua (port do rot.js): mapa procedural, FOV e pathfinding. |
| [Zengkailin/parametric-topdown-pixel-architecture](https://github.com/Zengkailin/parametric-topdown-pixel-architecture) | 291 | JavaScript | Ferramenta web que renderiza arquitetura 3D paramétrica como pixel art top-down 2D. |
| [AkiKurisu/AkiBT](https://github.com/AkiKurisu/AkiBT) | 269 | C# | Editor visual de behavior tree para Unity com GraphView. |
| [xcoding1024/behavior3editor](https://github.com/xcoding1024/behavior3editor) | 267 | TypeScript | Editor de behavior tree web; desenhar IA de NPC em grafo e exportar. |
| [kchapelier/poisson-disk-sampling](https://github.com/kchapelier/poisson-disk-sampling) | 256 | JavaScript | Amostragem Poisson disk p/ espalhar objetos/árvores sem sobreposição. |
| [arvidsson/BrainTree](https://github.com/arvidsson/BrainTree) | 246 | C++ | Behavior tree C++ em um header só p/ IA de NPC. |
| [marukrap/ProceduralMapGenerator](https://github.com/marukrap/ProceduralMapGenerator) | 225 | C++ | Gerador procedural de mapa para roguelike em C++. |
| [randovania/randovania](https://github.com/randovania/randovania) | 223 | Python | Plataforma de randomizer para vários jogos; referência de embaralhar itens/mundo com lógica de progressão. |
| [kagenash1/godot-behavior-tree](https://github.com/kagenash1/godot-behavior-tree) | 219 | GDScript | Plugin de behavior tree p/ IA de NPC no Godot. |
| [yantra-core/Labyrinthos.js](https://github.com/yantra-core/Labyrinthos.js) | 206 | JavaScript | Gerador procedural de labirintos, terrenos e biomas em JavaScript com API simples. |
| [Rubonnek/quest-manager](https://github.com/Rubonnek/quest-manager) | 202 | GDScript | Sistema de gerenciamento de quests para Godot. |
| [Sollimann/Dstar-lite-pathplanner](https://github.com/Sollimann/Dstar-lite-pathplanner) | 198 | Python | Implementação Python do algoritmo D* Lite de replanejamento de caminho. |
| [pruttned/owl-bt](https://github.com/pruttned/owl-bt) | 187 | JavaScript | Editor visual de behavior trees estilo Unreal p/ IA de NPC. |
| [yurkth/astraea](https://github.com/yurkth/astraea) | 177 | JavaScript | Gerador procedural de planeta inspirado em Planetarium. |
| [shun126/DungeonGenerator](https://github.com/shun126/DungeonGenerator) | 173 | C++ | Plugin Unreal 5 que gera dungeon 3D procedural com minimapa e missões. |
| [Al-Asl/AutoLevel](https://github.com/Al-Asl/AutoLevel) | 152 | C# | Gerador procedural gratuito de fases para Unity. |
| [nikkorn/mistreevous](https://github.com/nikkorn/mistreevous) | 150 | TypeScript | Construir e executar behaviour trees em JavaScript/TypeScript. |
| [kietran99/BehaviorTree](https://github.com/kietran99/BehaviorTree) | 147 | C# | Editor visual de behavior tree p/ criar IA no Unity. |
| [xcoding1024/behavior3lua](https://github.com/xcoding1024/behavior3lua) | 145 | Lua | Behavior tree em Lua p/ IA de inimigos e NPCs. |
| [don-tnowe/godot-worldmap-builder](https://github.com/don-tnowe/godot-worldmap-builder) | 144 | GDScript | Construtor de árvore de habilidades e tela de seleção de fases no Godot 4. |
| [SnoringCatGames/surfacer](https://github.com/SnoringCatGames/surfacer) | 119 |  | IA e pathfinding para platformer 2D em Godot. |
| [active-logic/activelogic-cs](https://github.com/active-logic/activelogic-cs) | 112 | C# | Behavior trees e lógica de decisão em C# p/ IA de jogo. |
| [SilenceSu/Easy3dNav](https://github.com/SilenceSu/Easy3dNav) | 65 | Java | Componente Java de pathfinding 3D com NavMesh (recast4j) para servidor: NPC achando caminho no servidor. |
| [mpewsey/ManiaMap](https://github.com/mpewsey/ManiaMap) | 60 | C# | Geração procedural de mapa estilo metroidvania (salas conectadas). |
| [mpewsey/ManiaMap.Unity](https://github.com/mpewsey/ManiaMap.Unity) | 45 | C# | Geração procedural de mapas estilo metroidvania para Unity. |

### ECS, input e UI (46)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [hammerjs/hammer.js](https://github.com/hammerjs/hammer.js) | 24.3k | JavaScript | Gestos touch: swipe, pinch, rotate, tap. |
| [Tencent/vConsole](https://github.com/Tencent/vConsole) | 17.5k | TypeScript | Console mobile p/ debugar jogo no celular. |
| [skypjack/entt](https://github.com/skypjack/entt) | 13.3k | C++ | ECS C++ de referência (Minecraft usa); arquitetura de entidade. |
| [ccampbell/mousetrap](https://github.com/ccampbell/mousetrap) | 11.8k | JavaScript | Atalhos de teclado simples e confiáveis. |
| [MengTo/threeui](https://github.com/MengTo/threeui) | 7.9k | HTML | Catálogo de componentes interativos para Three.js com código-fonte; referência para UI/menus em cena 3D web. |
| [sschmid/Entitas](https://github.com/sschmid/Entitas) | 7.7k | C# | ECS rápido em C# feito para Unity: organizar entidades/componentes de jogo grande sem virar espaguete. |
| [bilalgursen/liquid-glass](https://github.com/bilalgursen/liquid-glass) | 7.4k | TypeScript | Controles React com efeito de vidro refratando via WebGL e física de mola; visual caprichado para menu/HUD de jogo web. |
| [jaywcjlove/hotkeys-js](https://github.com/jaywcjlove/hotkeys-js) | 7.1k | JavaScript | Hotkeys com escopo p/ jogo/editor. |
| [pmndrs/leva](https://github.com/pmndrs/leva) | 6.3k | TypeScript | GUI de controles p/ React Three (ajustar cena ao vivo). |
| [DavidHDev/canvas-ui](https://github.com/DavidHDev/canvas-ui) | 6k | TypeScript | Componentes canvas criativos com efeitos WebGL sobre HTML real; menus e HUD de jogo estilizados. |
| [opentrack/opentrack](https://github.com/opentrack/opentrack) | 5.4k | C++ | Head tracking p/ Windows/Linux/macOS; entrada por movimento de cabeça em simulador/VR. |
| [cocopon/tweakpane](https://github.com/cocopon/tweakpane) | 4.9k | TypeScript | Painel de ajuste fino de parâmetro (debug de jogo). |
| [pmndrs/uikit](https://github.com/pmndrs/uikit) | 3.3k | TypeScript | Interfaces de usuário 3D para react-three-fiber; HUD e menu dentro da cena. |
| [gkngkc/UnityStandaloneFileBrowser](https://github.com/gkngkc/UnityStandaloneFileBrowser) | 2.5k | C# | Navegador de arquivos nativo para jogos Unity standalone (abrir/salvar arquivo do jogador). |
| [yoannmoinet/nipplejs](https://github.com/yoannmoinet/nipplejs) | 2k | TypeScript | Joystick virtual touch p/ celular. |
| [NateTheGreatt/bitECS](https://github.com/NateTheGreatt/bitECS) | 1.6k | TypeScript | ECS data-oriented minimalista e rápido em TS. |
| [sebas77/Svelto.ECS](https://github.com/sebas77/Svelto.ECS) | 1.4k | C# | Entity Component System em C# para organizar entidades e sistemas com performance. |
| [hmans/miniplex](https://github.com/hmans/miniplex) | 1.1k | TypeScript | Gerenciador de entidades amigável p/ jogo em TS. |
| [esengine/ecs-framework](https://github.com/esengine/ecs-framework) | 934 | TypeScript | Framework ECS em TypeScript de alta performance p/ arquitetura de jogo. |
| [friflo/Friflo.Engine.ECS](https://github.com/friflo/Friflo.Engine.ECS) | 836 | C# | ECS C# de alta performance para organizar entidades e sistemas do jogo. |
| [pmndrs/koota](https://github.com/pmndrs/koota) | 779 | TypeScript | Estado reativo estilo ECS p/ React/Three. |
| [Doraku/DefaultEcs](https://github.com/Doraku/DefaultEcs) | 765 | C# | ECS em C# focado em sintaxe simples e alta performance para jogos. |
| [gogpu/ui](https://github.com/gogpu/ui) | 572 | Go | Toolkit de GUI em Go sobre GPU (widgets, layout, estilo); interface de jogo/ferramenta em Go. |
| [czyzby/gdx-skins](https://github.com/czyzby/gdx-skins) | 534 |  | Temas gratuitos de GUI para libGDX Scene2D; menu e HUD prontos para jogo Java/Android. |
| [Ohjurot/DualSense-Windows](https://github.com/Ohjurot/DualSense-Windows) | 456 | C++ | API Windows para controle DualSense do PS5; usar gatilho adaptativo e recursos do controle. |
| [jeromeetienne/virtualjoystick.js](https://github.com/jeromeetienne/virtualjoystick.js) | 432 | JavaScript | Joystick virtual touch para controlar jogo no celular. |
| [yohamta0/donburi-ecs](https://github.com/yohamta0/donburi-ecs) | 407 | Go | Biblioteca ECS para Go/Ebitengine. |
| [dominion-dev/dominion-ecs-java](https://github.com/dominion-dev/dominion-ecs-java) | 401 | Java | ECS Java muito rápido para jogos e simulações. |
| [andrico1234/beautiful-skill-tree](https://github.com/andrico1234/beautiful-skill-tree) | 391 | TypeScript | Componente de árvore de habilidades p/ web, pronto p/ RPG. |
| [JibbSmart/JoyShockLibrary](https://github.com/JibbSmart/JoyShockLibrary) | 319 | C++ | Lê input de DualSense, DualShock 4, Joy-Con e Pro Controller no PC. |
| [maomentai817/pixel-ui](https://github.com/maomentai817/pixel-ui) | 317 | TypeScript | Componentes Vue de UI pixel estilo NES.css para menu/HUD retrô. |
| [fritzy/ape-ecs](https://github.com/fritzy/ape-ecs) | 312 | TypeScript | Biblioteca ECS (entidade-componente-sistema) para JavaScript. |
| [LastOliveGames/becsy](https://github.com/LastOliveGames/becsy) | 300 | TypeScript | ECS multithreaded para TypeScript/JavaScript, inspirado em ECSY e bitECS. |
| [alvaromontoro/gamecontroller.js](https://github.com/alvaromontoro/gamecontroller.js) | 271 | JavaScript | Gamepad API simplificada (controle Xbox/PS no navegador). |
| [shika-works/pixelium-design](https://github.com/shika-works/pixelium-design) | 262 | TypeScript | Biblioteca de componentes UI pixel art p/ Vue com temas claro/escuro. |
| [BeanCheeseBurrito/Flecs.NET](https://github.com/BeanCheeseBurrito/Flecs.NET) | 258 | C# | Wrapper C# do Flecs, ECS rápido e maduro. |
| [kirikayakazuto/CocosCreator_ECS](https://github.com/kirikayakazuto/CocosCreator_ECS) | 218 | TypeScript | ECS + behavior tree no Cocos Creator com demo de IA de luta; arquitetura e IA de inimigo em exemplo prático. |
| [typeonce-dev/ritmo](https://github.com/typeonce-dev/ritmo) | 217 | TypeScript | Toolkit TypeScript para desenvolvimento de jogo: ECS, assets, efeitos, sons e música. |
| [nidorx/ecs-lib](https://github.com/nidorx/ecs-lib) | 216 | TypeScript | Biblioteca ECS pequena e fácil para programação de jogos; organizar entidade e sistema sem framework pesado. |
| [Felid-Force-Studios/StaticEcs](https://github.com/Felid-Force-Studios/StaticEcs) | 216 | C# | Framework ECS hierárquico em C# baseado em bitmap invertido. |
| [3mcd/javelin](https://github.com/3mcd/javelin) | 210 | TypeScript | Toolkit de ECS e desenvolvimento de jogo multiplayer. |
| [ddmills/geotic](https://github.com/ddmills/geotic) | 199 | JavaScript | Biblioteca ECS leve em JavaScript. |
| [nikomatsakis/skill-tree](https://github.com/nikomatsakis/skill-tree) | 171 | Rust | Renderização de árvore de habilidades (skill tree) em Rust. |
| [Eniripsa96/SkillAPI](https://github.com/Eniripsa96/SkillAPI) | 114 | Java | API de skills e classes com árvore visual p/ RPG. |
| [sedyh/mizu](https://github.com/sedyh/mizu) | 95 | Go | Framework ECS p/ Ebitengine (engine 2D Go). |
| [oliverbestmann/byke](https://github.com/oliverbestmann/byke) | 32 | Go | Engine ECS em Go sobre Ebitengine, inspirada no Bevy. |

### Engines multiplataforma (exporta web) (89)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [godotengine/godot](https://github.com/godotengine/godot) | 122.5k | C++ | Engine 2D/3D completa e gratuita; exporta p/ navegador, PC e mobile. |
| [bevyengine/bevy](https://github.com/bevyengine/bevy) | 50.6k | Rust | Engine Rust data-driven (ECS) que roda em WASM no navegador. |
| [raysan5/raylib](https://github.com/raysan5/raylib) | 36k | C | Biblioteca de jogo C simples e didática; compila p/ web. |
| [libgdx/libgdx](https://github.com/libgdx/libgdx) | 25.6k | Java | Framework Java de jogos para desktop, Android, iOS e HTML5; base clássica para 2D/3D multiplataforma. |
| [cocos2d/cocos2d-x](https://github.com/cocos2d/cocos2d-x) | 19.3k | C++ | Suite clássica de ferramentas 2D multiplataforma (C++), base do Cocos Creator; serve para jogo mobile/PC e estudar engine 2D madura. |
| [kitao/pyxel](https://github.com/kitao/pyxel) | 18.7k | Rust | Engine retrô Python (paleta e resolução limitadas) estilo console antigo. |
| [libsdl-org/SDL](https://github.com/libsdl-org/SDL) | 17.2k | C | Camada multiplataforma padrão da indústria: janela, input, áudio, GPU. |
| [MonoGame/MonoGame](https://github.com/MonoGame/MonoGame) | 14.7k | C# | Framework C# multiplataforma estilo XNA para jogos 2D/3D em PC, console e mobile. |
| [luanti-org/luanti](https://github.com/luanti-org/luanti) | 14k | C++ | Plataforma voxel estilo Minecraft modável (ex-Minetest). |
| [hajimehoshi/ebiten](https://github.com/hajimehoshi/ebiten) | 13.7k | Go | Engine 2D simples em Go, multiplataforma e com exportação para navegador via WASM. |
| [SFML/SFML](https://github.com/SFML/SFML) | 12.2k | C++ | Biblioteca multimídia C++ simples: janela, 2D, áudio, rede. |
| [o3de/o3de](https://github.com/o3de/o3de) | 10k | C++ | Engine 3D AAA open-source (Amazon) p/ projeto grande. |
| [FyroxEngine/Fyrox](https://github.com/FyroxEngine/Fyrox) | 9.8k | Rust | Engine 3D/2D Rust com editor de cena. |
| [love2d/love](https://github.com/love2d/love) | 9.1k | C++ | Framework 2D Lua amado por indie; ports p/ web via WASM. |
| [amethyst/amethyst](https://github.com/amethyst/amethyst) | 8k | Rust | Engine Rust data-oriented arquivada; referência histórica de arquitetura ECS para estudar, não para projeto novo. |
| [stride3d/stride](https://github.com/stride3d/stride) | 8k | C# | Engine 3D C# multiplataforma gratuita (ex-Xenko), alternativa open-source ao Unity. |
| [turanszkij/WickedEngine](https://github.com/turanszkij/WickedEngine) | 7.5k | C++ | Engine 3D moderna com render avançado; referência gráfica. |
| [BoomingTech/Piccolo](https://github.com/BoomingTech/Piccolo) | 6.8k | C++ | Mini engine C++ didática (curso GAMES104); boa para estudar como uma engine 3D é montada por dentro. |
| [defold/defold](https://github.com/defold/defold) | 6.5k | C++ | Engine 2D/3D leve da King, ótima p/ mobile/web. |
| [Redot-Engine/redot-engine](https://github.com/Redot-Engine/redot-engine) | 6.2k | C++ | Engine 2D/3D multiplataforma (fork do Godot) para PC, mobile e web. |
| [armory3d/armory](https://github.com/armory3d/armory) | 5.6k | C | Engine 3D integrada ao Blender, exporta p/ web. |
| [dotnet/Silk.NET](https://github.com/dotnet/Silk.NET) | 5.3k | C# | Bindings C# de OpenGL, Vulkan, SDL, OpenAL e OpenXR; montar engine/jogo desktop em .NET do zero. |
| [google-ar/arcore-android-sdk](https://github.com/google-ar/arcore-android-sdk) | 5.3k | C++ | AR nativo Android (ARCore). |
| [urho3d/urho3d](https://github.com/urho3d/urho3d) | 4.8k | C++ | Engine 3D/2D C++ clássica e completa (arquivada, mas referência histórica de arquitetura de engine). |
| [not-fl3/macroquad](https://github.com/not-fl3/macroquad) | 4.8k | Rust | Engine Rust minimalista estilo raylib, WASM fácil. |
| [KaijuEngine/kaiju](https://github.com/KaijuEngine/kaiju) | 4.8k | Go | Engine 2D/3D em Go com Vulkan, ferramentas visuais e automação em Lua. |
| [ggez/ggez](https://github.com/ggez/ggez) | 4.7k | Rust | Biblioteca Rust para fazer jogo 2D sem montar engine inteira, estilo LÖVE. |
| [faiface/pixel](https://github.com/faiface/pixel) | 4.5k | Go | Biblioteca 2D artesanal em Go: janela, sprite, texto e desenho para jogo 2D desktop. |
| [spring/spring](https://github.com/spring/spring) | 4.1k | C++ | Engine gratuita multiplataforma especializada em RTS; estudar/criar jogo de estratégia em tempo real. |
| [nem0/LumixEngine](https://github.com/nem0/LumixEngine) | 3.9k | C++ | Engine 3D open-source em C++ para jogo de PC. |
| [OpenXRay/xray-16](https://github.com/OpenXRay/xray-16) | 3.6k | C++ | Engine X-Ray do S.T.A.L.K.E.R. melhorada; referência de FPS mundo aberto, IA e atmosfera. |
| [opentk/opentk](https://github.com/opentk/opentk) | 3.5k | C# | Wrapper C# de baixo nível para OpenGL/OpenAL/OpenCL com janela e input: escrever o próprio render/engine. |
| [isadorasophia/murder](https://github.com/isadorasophia/murder) | 3.4k | C# | Engine C# pixel art baseada em ECS; referência de arquitetura ECS para jogo 2D. |
| [PanosK92/SpartanEngine](https://github.com/PanosK92/SpartanEngine) | 3.3k | C++ | Engine C++ com render GPU-driven, iluminação global com path tracing em tempo real e física a 200Hz; referência gráfica avançada. |
| [g3n/engine](https://github.com/g3n/engine) | 3.1k | Go | Engine 3D em Go com cena, luz, material e áudio para jogo desktop. |
| [bberak/react-native-game-engine](https://github.com/bberak/react-native-game-engine) | 3.1k | JavaScript | Engine leve para React Native; jogo 2D para Android e iOS com JavaScript. |
| [korlibs/korge](https://github.com/korlibs/korge) | 3.1k | Kotlin | Engine Kotlin multiplataforma para JVM, web, Android e iOS; um código para vários alvos. |
| [FNA-XNA/FNA](https://github.com/FNA-XNA/FNA) | 3.1k | C# | Reimplementação fiel do XNA4 em C#, foco PC/desktop. |
| [coronalabs/corona](https://github.com/coronalabs/corona) | 2.9k | C++ | Solar2D: engine 2D Lua p/ mobile e desktop. |
| [zig-gamedev/zig-gamedev](https://github.com/zig-gamedev/zig-gamedev) | 2.9k | Zig | Bibliotecas e exemplos de gamedev em Zig para jogo nativo. |
| [ahwootech/BRUTAL](https://github.com/ahwootech/BRUTAL) | 2.7k | C# | Framework C# de baixo nível com acesso a APIs nativas e Vulkan para montar jogo ou engine própria. |
| [cogentcore/core](https://github.com/cogentcore/core) | 2.4k | Go | Framework Go 2D/3D que roda em Windows, Linux, macOS, Android, iOS e web com um código só. |
| [ppy/osu-framework](https://github.com/ppy/osu-framework) | 2.1k | C# | Framework C# do osu!: referência de jogo de ritmo, input preciso, áudio e UI animada. |
| [EngoEngine/engo](https://github.com/EngoEngine/engo) | 1.8k | Go | Engine 2D em Go, multiplataforma. |
| [oakmound/oak](https://github.com/oakmound/oak) | 1.7k | Go | Engine de jogos escrita em Go puro. |
| [JoelOtter/termloop](https://github.com/JoelOtter/termloop) | 1.5k | Go | Engine de jogo em terminal p/ Go; roguelike/texto sem janela gráfica. |
| [Thraka/SadConsole](https://github.com/Thraka/SadConsole) | 1.4k | C# | Engine C# de console ASCII/ANSI para roguelike de texto sobre MonoGame/SFML. |
| [ProwlEngine/Prowl](https://github.com/ProwlEngine/Prowl) | 1.4k | C# | Engine 3D C# open-source inspirada no Unity, com editor completo. |
| [castle-engine/castle-engine](https://github.com/castle-engine/castle-engine) | 1.3k | Pascal | Engine 2D/3D multiplataforma (desktop, mobile, console, web) com editor visual e suporte a glTF, em Pascal. |
| [StereoKit/StereoKit](https://github.com/StereoKit/StereoKit) | 1.1k | C++ | Engine XR fácil de usar para apps AR/VR em C# com OpenXR. |
| [meshy-dev/ThreeRT](https://github.com/meshy-dev/ThreeRT) | 944 | TypeScript | Runtime nativo para three.js, muito menor que Electron; levar jogo three.js para desktop como app leve. |
| [FosterFramework/Foster](https://github.com/FosterFramework/Foster) | 903 | C# | Framework C# pequeno para jogos 2D, do ecossistema MonoGame/FNA. |
| [brettchalupa/usagi](https://github.com/brettchalupa/usagi) | 885 | Rust | Engine 2D simples em Lua com live reload e exportação multiplataforma. |
| [gurkenlabs/litiengine](https://github.com/gurkenlabs/litiengine) | 844 | Java | Engine 2D Java completa, com editor e sistema de entidades. |
| [cmilr/Unity2D-Components](https://github.com/cmilr/Unity2D-Components) | 824 | C# | Componentes Unity 2D prontos: câmera pixel art, eventos, save e mais. |
| [Hexworks/zircon](https://github.com/Hexworks/zircon) | 798 | Kotlin | Engine de tiles multiplataforma em Kotlin, boa para roguelike e jogo baseado em grade. |
| [space-wizards/RobustToolbox](https://github.com/space-wizards/RobustToolbox) | 721 | C# | Engine multiplayer robusta em C# usada pelo Space Station 14. |
| [fynnfluegge/oreon-engine](https://github.com/fynnfluegge/oreon-engine) | 684 | Java | Engine 3D Java com OpenGL/Vulkan. |
| [cping/LGame](https://github.com/cping/LGame) | 664 | Java | Engine Java multiplataforma: Android, iOS, HTML5, Linux, Mac e Windows. |
| [hotstreams/limitless-engine](https://github.com/hotstreams/limitless-engine) | 655 | C++ | Engine gráfica C++ em OpenGL; base para jogo 3D nativo. |
| [NoelFB/blah](https://github.com/NoelFB/blah) | 604 | C++ | Framework 2D pequeno em C++ para jogos multiplataforma. |
| [kool-engine/kool](https://github.com/kool-engine/kool) | 603 | Kotlin | Engine Kotlin com Vulkan/WebGPU/OpenGL para desktop, Android e JavaScript; 3D multiplataforma fora do eixo Unity/Godot. |
| [vchelaru/FlatRedBall](https://github.com/vchelaru/FlatRedBall) | 583 | C# | Engine 2D C#/.NET multiplataforma focada em produtividade. |
| [calico-games/react-native-godot](https://github.com/calico-games/react-native-godot) | 582 | TypeScript | Godot dentro do React Native; jogo 3D do Godot em app Android/iOS. |
| [ButterscotchRunner/Butterscotch](https://github.com/ButterscotchRunner/Butterscotch) | 451 | C | Reimplementação open-source do runner do GameMaker: Studio. |
| [Martenfur/Monofoxe](https://github.com/Martenfur/Monofoxe) | 449 | C# | Framework sobre MonoGame que simplifica criar jogo 2D em C#. |
| [paladin-t/bitty](https://github.com/paladin-t/bitty) | 352 | C++ | Engine 2D pequena em Lua com editores embutidos. |
| [Mormert/jle](https://github.com/Mormert/jle) | 319 | C++ | Engine C++/Lua para Windows, Linux, Mac e navegador. |
| [AscensionGameDev/Intersect-Engine](https://github.com/AscensionGameDev/Intersect-Engine) | 296 | C# | Suíte completa p/ criar MMORPG 2D sem programar: editor, cliente e servidor. |
| [bliporg/blip](https://github.com/bliporg/blip) | 292 | Go | Engine de jogo multiplataforma totalmente scriptável em Go, com plataforma de distribuição própria. |
| [OpenDreamProject/OpenDream](https://github.com/OpenDreamProject/OpenDream) | 285 | C# | Runtime open-source p/ jogos na linguagem DM (BYOND), estilo Space Station 13. |
| [NeoAxis/NeoAxisEngine](https://github.com/NeoAxis/NeoAxisEngine) | 270 | C# | Engine C# versátil para jogo e aplicativo 3D em tempo real, com editor próprio. |
| [ForgeAX/forgeax-engine](https://github.com/ForgeAX/forgeax-engine) | 251 | TypeScript | Engine TypeScript com render WebGPU, ECS e assets procedurais mirando as principais plataformas. |
| [a1076559139/XForge](https://github.com/a1076559139/XForge) | 251 | TypeScript | Framework para cliente de jogo em Cocos Creator, progressivo e performático; estrutura pronta para projeto Cocos. |
| [cmilr/DeadSimple-Pixel-Perfect-Camera](https://github.com/cmilr/DeadSimple-Pixel-Perfect-Camera) | 240 | C# | Câmera ortográfica pixel-perfect p/ cena 2D no Unity sem tremida de pixel. |
| [KiwanoEngine/Kiwano](https://github.com/KiwanoEngine/Kiwano) | 210 | C++ | Framework C++ simples para jogos 2D no Windows. |
| [StudioSyndiCatCaius/OmegaGameFramework](https://github.com/StudioSyndiCatCaius/OmegaGameFramework) | 162 | C++ | Framework de gameplay p/ Unreal: habilidades, atributos e sistemas modulares. |
| [b3dgs/lionengine](https://github.com/b3dgs/lionengine) | 146 | Java | Engine 2D Java multiplataforma, usada em jogos completos. |
| [fallahn/crogine](https://github.com/fallahn/crogine) | 108 | C++ | Framework de jogo em C++ sobre SDL2, ativo: base enxuta para jogo 2D desktop. |
| [libcna/cna](https://github.com/libcna/cna) | 107 | C++ | Ecossistema multiplataforma da API XNA 4.0 com núcleo C++ de alta performance. |
| [fastjengine/FastJ](https://github.com/fastjengine/FastJ) | 84 | Java | Engine 2D Java open-source para desktop. |
| [mirkosertic/GameComposer](https://github.com/mirkosertic/GameComposer) | 75 | Java | Ferramenta de autoria e runtime de jogo em Java para desktop e mobile. |
| [elgopher/pi](https://github.com/elgopher/pi) | 73 | Go | Engine Go estilo PICO-8 para jogos retrô em computadores modernos, sobre Ebitengine. |
| [TheDudeFromCI/WraithEngine](https://github.com/TheDudeFromCI/WraithEngine) | 60 | Java | Engine Java sobre LWJGL no estilo use só o que precisar. |
| [KelvinShadewing/brux-gdk](https://github.com/KelvinShadewing/brux-gdk) | 48 | C++ | Runtime e kit de desenvolvimento gratuito com SDL e Squirrel: engine 2D scriptável estilo retrô. |
| [allegroflare/allegro_flare](https://github.com/allegroflare/allegro_flare) | 39 | C++ | Toolkit de aplicação para Allegro 5, base C++ para jogo 2D. |
| [orsinium-labs/wasm4go](https://github.com/orsinium-labs/wasm4go) | 29 | Go | Framework p/ jogos WASM-4 (console de fantasia) em Go/TinyGo. |
| [srcimon/screwbox](https://github.com/srcimon/screwbox) | 23 | Java | Engine 2D Java minimalista para começar jogo sem sair da IDE. |
| [Levye-Studio/LevyeKit](https://github.com/Levye-Studio/LevyeKit) | 2 | C++ | Framework C++20 sobre raylib com hot reload e fluxo unificado de build/exportação. |

### Python e RPG (25)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [pygame/pygame](https://github.com/pygame/pygame) | 9k | C | Biblioteca Python sobre SDL para jogos 2D no PC; o caminho clássico para RPG e protótipo em Python. |
| [CharlesPikachu/Games](https://github.com/CharlesPikachu/Games) | 5.4k | Python | Coleção de jogos completos em Python puro p/ estudar mecânica e estrutura. |
| [panda3d/panda3d](https://github.com/panda3d/panda3d) | 5.3k | C++ | Engine 3D madura para Python e C++; fazer jogo 3D programando em Python. |
| [pokepetter/ursina](https://github.com/pokepetter/ursina) | 2.6k | Python | Engine 3D/2D Python simples de aprender, boa p/ protótipo rápido. |
| [pythonarcade/arcade](https://github.com/pythonarcade/arcade) | 2.1k | Python | Framework 2D Python moderno sobre OpenGL, com física e tilemap. |
| [pygame-community/pygame-ce](https://github.com/pygame-community/pygame-ce) | 1.7k | C | Edição comunitária do pygame sobre SDL: biblioteca Python para jogo 2D, som e input. |
| [EasyRPG/Player](https://github.com/EasyRPG/Player) | 1.3k | C++ | Interpretador open-source de RPG Maker 2000/2003; estudar engine de JRPG. |
| [viblo/pymunk](https://github.com/viblo/pymunk) | 1.1k | Python | Física 2D de corpos rígidos em Python (Chipmunk), p/ usar com pygame. |
| [AnyRPG/AnyRPGCore](https://github.com/AnyRPG/AnyRPGCore) | 1k | C# | Engine de RPG open-source para Unity 3D em C#: sistemas de RPG (personagem, quest, combate) sobre a Unity. |
| [milos-agathon/forge3d](https://github.com/milos-agathon/forge3d) | 910 | Rust | Renderizador 3D wgpu/WebGPU exposto para Python; cena 3D em jogo e ferramenta feita em Python. |
| [RPG-Paper-Maker/RPG-Paper-Maker](https://github.com/RPG-Paper-Maker/RPG-Paper-Maker) | 783 | TypeScript | Engine de RPG com universo 3D e sprites 2D por interface simples, para Windows/Linux/Mac: RPG estilo papel/diroma sem programar tudo. |
| [solarus-games/solarus](https://github.com/solarus-games/solarus) | 732 | C++ | Engine de action-RPG 2D estilo Zelda, com editor de quest. |
| [pygfx/wgpu-py](https://github.com/pygfx/wgpu-py) | 710 | Python | WebGPU para Python; gráficos modernos em jogo/protótipo Python. |
| [lordmauve/pgzero](https://github.com/lordmauve/pgzero) | 612 | Python | Pygame Zero: framework Python sem boilerplate para começar jogo 2D rápido. |
| [ppizarror/pygame-menu](https://github.com/ppizarror/pygame-menu) | 610 | Python | Menu pronto e configurável p/ pygame/pygame-ce. |
| [pygame-web/pygbag](https://github.com/pygame-web/pygbag) | 529 | Python | Empacota pygame p/ rodar no navegador via WASM, com servidor de teste. |
| [Grimmys/rpg_tactical_fantasy_game](https://github.com/Grimmys/rpg_tactical_fantasy_game) | 524 | Python | RPG tático por turnos em pygame; exemplo de combate em grade e projeto Python aberto. |
| [rpgboss/rpgboss](https://github.com/rpgboss/rpgboss) | 325 | Scala | Editor e engine de RPG point-and-click sem programar. |
| [gdquest-demos/godot-2d-jrpg-combat](https://github.com/gdquest-demos/godot-2d-jrpg-combat) | 320 | GDScript | Demo de combate JRPG 2D com Active Time Battle em Godot: turno, fila de ação e party. |
| [overdev/raylib-py](https://github.com/overdev/raylib-py) | 254 | Python | Binding Python da raylib: jogo 2D/3D simples com a API da raylib. |
| [Rabbid76/PyGameExamplesAndAnswers](https://github.com/Rabbid76/PyGameExamplesAndAnswers) | 241 | Python | Coleção de exemplos e respostas práticas de pygame para aprender mecânicas 2D. |
| [SirFroweey/PyDark](https://github.com/SirFroweey/PyDark) | 220 | Python | Framework Python/pygame 2D com multiplayer online. |
| [Nearoo/pygame-text-input](https://github.com/Nearoo/pygame-text-input) | 149 | Python | Entrada de texto pelo teclado dentro do pygame (nome do jogador, chat, console). |
| [coppolaemilio/Stellar](https://github.com/coppolaemilio/Stellar) | 137 | Python | IDE open-source voltada a desenvolvimento de jogos. |
| [Dungeons-of-Kathallion/Bane-Of-Wargs](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs) | 17 | Python | Engine modular de RPG ASCII em Python p/ terminal, focada em criar conteúdo. |

### Gêneros, templates e exemplos (307)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [fastapi/full-stack-fastapi-template](https://github.com/fastapi/full-stack-fastapi-template) | 46.5k | TypeScript | Template full-stack FastAPI + React + Postgres + Tailwind |
| [ant-design/ant-design-pro](https://github.com/ant-design/ant-design-pro) | 39k | TypeScript | Template de painel administrativo completo com Ant Design |
| [Anuken/Mindustry](https://github.com/Anuken/Mindustry) | 30.2k | Java | Tower defense + RTS de automação open-source completo para estudar gênero, multiplayer e modding. |
| [akveo/ngx-admin](https://github.com/akveo/ngx-admin) | 25.7k | TypeScript | Template de dashboard admin em Angular |
| [electron-react-boilerplate/electron-react-boilerplate](https://github.com/electron-react-boilerplate/electron-react-boilerplate) | 24.2k | TypeScript | Base pronta para app desktop Electron com React |
| [kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit) | 23.7k | TypeScript | Starter React moderno com tRPC, Stripe e Cloudflare |
| [electronicarts/CnC_Remastered_Collection](https://github.com/electronicarts/CnC_Remastered_Collection) | 21.4k | C++ | Código-fonte oficial liberado do Command & Conquer Remastered; estudar RTS clássico por dentro. |
| [id-Software/DOOM](https://github.com/id-Software/DOOM) | 20.1k | C++ | Código-fonte do Doom; referência histórica de engine FPS. |
| [lin-xin/vue-manage-system](https://github.com/lin-xin/vue-manage-system) | 19.6k | Vue | Template de painel administrativo Vue 3 + Element Plus + TypeScript |
| [OpenRA/OpenRA](https://github.com/OpenRA/OpenRA) | 18k | C# | Engine RTS open-source estilo Command & Conquer (C#/SDL/OpenGL, Win/Linux/Mac): referência completa de estratégia em tempo real, rede e modding. |
| [satnaing/shadcn-admin](https://github.com/satnaing/shadcn-admin) | 17.4k | TypeScript | Template de dashboard admin com shadcn/ui. |
| [OpenRCT2/OpenRCT2](https://github.com/OpenRCT2/OpenRCT2) | 16.7k | C++ | Reimplementação do RollerCoaster Tycoon 2; simulação/gestão. |
| [nextjs/saas-starter](https://github.com/nextjs/saas-starter) | 16.3k | TypeScript | Starter SaaS com Next.js, Postgres, Stripe e shadcn/ui |
| [soybeanjs/soybean-admin](https://github.com/soybeanjs/soybean-admin) | 15.4k | TypeScript | Template admin Vue 3 completo. |
| [horizon-rust/horizon](https://github.com/horizon-rust/horizon) | 15.4k | Rust | Minecraft reescrito em Rust: referência aberta para estudar mundo voxel, chunks e sandbox em primeira pessoa. |
| [CleverRaven/Cataclysm-DDA](https://github.com/CleverRaven/Cataclysm-DDA) | 13.7k | C++ | Roguelike de sobrevivência gigante em texto/tiles; sistema profundo p/ estudar. |
| [gabrielecirulli/2048](https://github.com/gabrielecirulli/2048) | 13.5k | JavaScript | Código do 2048: exemplo clássico de puzzle web enxuto p/ estudar mecânica e UI. |
| [ixartz/Next-js-Boilerplate](https://github.com/ixartz/Next-js-Boilerplate) | 13.1k | TypeScript | Starter Next.js completo com Tailwind, Drizzle, lint e testes |
| [OpenDiablo2/OpenDiablo2](https://github.com/OpenDiablo2/OpenDiablo2) | 11.1k | Go | Reimplementação open-source do Diablo 2 em Go (arquivada em 2021): estudar ARPG isométrico, loot e dungeon, não como base ativa. |
| [cotes2020/jekyll-theme-chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) | 10.4k | HTML | Tema Jekyll responsivo e completo para escrita técnica e blogs. |
| [ValveSoftware/source-sdk-2013](https://github.com/ValveSoftware/source-sdk-2013) | 10.3k | C++ | SDK da Source Engine; estudar FPS e level design clássico. |
| [electron/electron-api-demos](https://github.com/electron/electron-api-demos) | 10.2k | HTML | Exemplos interativos das APIs do Electron |
| [antfu-collective/vitesse](https://github.com/antfu-collective/vitesse) | 9.4k | TypeScript | Template opinativo Vite + Vue para começar projetos |
| [OpenTTD/OpenTTD](https://github.com/OpenTTD/OpenTTD) | 8.6k | C++ | Simulador de transporte open-source completo (Tycoon). |
| [barryclark/jekyll-now](https://github.com/barryclark/jekyll-now) | 8.4k | CSS | Blog Jekyll pronto em minutos |
| [HalseySpicy/Geeker-Admin](https://github.com/HalseySpicy/Geeker-Admin) | 8.1k | Vue | Template de painel admin Vue 3 + TypeScript + Vite + Pinia + Element Plus. |
| [vercel/next-forge](https://github.com/vercel/next-forge) | 7.8k | TypeScript | Template Next.js de produção em monorepo Turborepo |
| [veloren/veloren](https://github.com/veloren/veloren) | 7.8k | Rust | RPG voxel de mundo aberto open-source em Rust; referência de mundo aberto, voxel e multiplayer em escala. |
| [hagopj13/node-express-boilerplate](https://github.com/hagopj13/node-express-boilerplate) | 7.7k | JavaScript | Boilerplate de API REST com Node, Express e MongoDB |
| [Kiranism/next-shadcn-dashboard-starter](https://github.com/Kiranism/next-shadcn-dashboard-starter) | 7.4k | TypeScript | Template de dashboard Next.js + shadcn/ui com auth e billing |
| [abuanwar072/Flutter-Responsive-Admin-Panel-or-Dashboard](https://github.com/abuanwar072/Flutter-Responsive-Admin-Panel-or-Dashboard) | 7.1k | Dart | Template de painel administrativo responsivo em Flutter |
| [un-pany/v3-admin-vite](https://github.com/un-pany/v3-admin-vite) | 7.1k | Vue | Template de painel admin Vue 3 com Vite |
| [transitive-bullshit/nextjs-notion-starter-kit](https://github.com/transitive-bullshit/nextjs-notion-starter-kit) | 7k | TypeScript | Site Next.js alimentado pelo Notion |
| [wesnoth/wesnoth](https://github.com/wesnoth/wesnoth) | 7k | C++ | Estratégia por turnos open-source com campanha e multiplayer. |
| [OpenMW/openmw](https://github.com/OpenMW/openmw) | 6.9k | C++ | Engine open-source de RPG de mundo aberto compatível com Morrowind; referência de mundo aberto e sistemas de RPG. |
| [pshenok/server-survival](https://github.com/pshenok/server-survival) | 6.5k | JavaScript | Tower defense open-source no navegador; estudar mecânica de ondas, torres e economia. |
| [id-Software/Quake](https://github.com/id-Software/Quake) | 6.2k | C | Código-fonte do Quake; render 3D e netcode clássicos. |
| [srizzon/git-city](https://github.com/srizzon/git-city) | 6k | TypeScript | Cidade 3D pixel art interativa; referência visual e de código para cenário urbano isométrico/voxel. |
| [samarthagarwal/FlutterScreens](https://github.com/samarthagarwal/FlutterScreens) | 6k | Dart | Telas e UIs Flutter prontas para usar |
| [cypress-io/cypress-realworld-app](https://github.com/cypress-io/cypress-realworld-app) | 5.9k | TypeScript | App real de exemplo para testes Cypress. |
| [daattali/beautiful-jekyll](https://github.com/daattali/beautiful-jekyll) | 5.8k | HTML | Tema Jekyll bonito e simples para sites |
| [belnadris/angular-electron](https://github.com/belnadris/angular-electron) | 5.7k | TypeScript | Starter Angular + Electron para apps desktop com stack web. |
| [rappasoft/laravel-boilerplate](https://github.com/rappasoft/laravel-boilerplate) | 5.6k | PHP | Boilerplate Laravel com autenticação e painel prontos |
| [electron-vite/electron-vite-vue](https://github.com/electron-vite/electron-vite-vue) | 4.9k | TypeScript | Boilerplate simples de Electron com Vite e Vue |
| [AlmasB/FXGL](https://github.com/AlmasB/FXGL) | 4.9k | Kotlin | Biblioteca/engine de jogos Java/JavaFX/Kotlin |
| [AhmadHassan-BTed/CursedTomorrow](https://github.com/AhmadHassan-BTed/CursedTomorrow) | 4.9k | C++ | Horror-survival 2D em C++ do zero, com core próprio e documentação de arquitetura. |
| [AhmadHassan-BTed/RoseWish](https://github.com/AhmadHassan-BTed/RoseWish) | 4.7k | Python | Mini-jogo narrativo interativo em Python com diálogo dinâmico, partículas e áudio; exemplo de narrativa. |
| [cookiecutter-flask/cookiecutter-flask](https://github.com/cookiecutter-flask/cookiecutter-flask) | 4.7k | Python | Template Flask com Bootstrap, autenticação e bundling de assets. |
| [tomlooman/ActionRoguelike](https://github.com/tomlooman/ActionRoguelike) | 4.7k | C++ | Template de action roguelike cooperativo em Unreal C++; exemplo de mecânicas, habilidades e co-op. |
| [brocoders/nestjs-boilerplate](https://github.com/brocoders/nestjs-boilerplate) | 4.4k | TypeScript | Boilerplate NestJS com auth, TypeORM, i18n e Docker |
| [obytes/react-native-template-obytes](https://github.com/obytes/react-native-template-obytes) | 4.4k | TypeScript | Template React Native completo com Expo, testes e CI |
| [Warzone2100/warzone2100](https://github.com/Warzone2100/warzone2100) | 4.1k | C++ | RTS open-source completo e mantido p/ estudar estratégia em tempo real. |
| [NetHack/NetHack](https://github.com/NetHack/NetHack) | 4k | C | O roguelike clássico oficial, ainda mantido: referência máxima de dungeon procedural, sistemas e permadeath em texto/tiles. |
| [google/eleventy-high-performance-blog](https://github.com/google/eleventy-high-performance-blog) | 4k | JavaScript | Template de blog Eleventy de alta performance |
| [zclzone/vue-naive-admin](https://github.com/zclzone/vue-naive-admin) | 4k | Vue | Template de admin leve Vue 3 + Vite + Pinia + Naive UI |
| [actix/examples](https://github.com/actix/examples) | 4k | Rust | Exemplos oficiais do ecossistema Actix Web. |
| [MovingBlocks/Terasology](https://github.com/MovingBlocks/Terasology) | 3.9k | Java | Mundo voxel open-source em Java, estilo Minecraft, para estudar voxel, chunks e modding. |
| [PixelGuys/Cubyz](https://github.com/PixelGuys/Cubyz) | 3.8k | Zig | Sandbox voxel em Zig com grande distância de render e mundo procedural: estudar voxel moderno e performance. |
| [ihhub/fheroes2](https://github.com/ihhub/fheroes2) | 3.8k | C++ | Recriação open-source da engine de Heroes of Might and Magic II; estudar estratégia/RPG tático em grade. |
| [dotnet/maui-samples](https://github.com/dotnet/maui-samples) | 3.7k | C# | Exemplos oficiais do .NET MAUI |
| [iczer/vue-antd-admin](https://github.com/iczer/vue-antd-admin) | 3.6k | Vue | Implementação do Ant Design Pro em Vue para painéis administrativos. |
| [ionic-team/ionic-conference-app](https://github.com/ionic-team/ionic-conference-app) | 3.6k | TypeScript | App de exemplo completo com Ionic e Angular |
| [fullstackhero/blazor-starter-kit](https://github.com/fullstackhero/blazor-starter-kit) | 3.6k | C# | Template Blazor WebAssembly com Clean Architecture e MudBlazor. |
| [Renovamen/playground-macos](https://github.com/Renovamen/playground-macos) | 3.5k | TypeScript | Portfólio que simula a interface do macOS em React |
| [arhamkhnz/next-shadcn-admin-dashboard](https://github.com/arhamkhnz/next-shadcn-admin-dashboard) | 3.4k | TypeScript | Template de dashboard administrativo Next.js com shadcn/ui |
| [lujakob/nestjs-realworld-example-app](https://github.com/lujakob/nestjs-realworld-example-app) | 3.4k | TypeScript | API real de exemplo com NestJS e ORM. |
| [kitian616/jekyll-TeXt-theme](https://github.com/kitian616/jekyll-TeXt-theme) | 3.3k | SCSS | Tema Jekyll customizável p/ site, blog e documentação |
| [BulmaTemplates/bulma-templates](https://github.com/BulmaTemplates/bulma-templates) | 3.3k | HTML | Templates gratuitos com o framework CSS Bulma |
| [victorqribeiro/isocity](https://github.com/victorqribeiro/isocity) | 3.3k | JavaScript | City builder isométrico em JavaScript; exemplo de grade isométrica e construção de cidade no navegador. |
| [MaxBittker/sandspiel](https://github.com/MaxBittker/sandspiel) | 3.2k | JavaScript | Jogo de autômato celular no navegador; referência de simulação de areia/água/fogo estilo falling-sand. |
| [crawl/crawl](https://github.com/crawl/crawl) | 3.1k | C++ | Dungeon Crawl Stone Soup: roguelike completo e balanceado. |
| [nsidnev/fastapi-realworld-example-app](https://github.com/nsidnev/fastapi-realworld-example-app) | 3.1k | Python | Exemplo RealWorld completo em FastAPI |
| [DescentDevelopers/Descent3](https://github.com/DescentDevelopers/Descent3) | 3k | C++ | Código-fonte do Descent 3; estudar engine e gameplay de shooter 3D clássico. |
| [vercel/next-app-router-playground](https://github.com/vercel/next-app-router-playground) | 3k | TypeScript | Playground oficial para explorar layouts, streaming e data fetching do Next.js. |
| [jsynowiec/node-typescript-boilerplate](https://github.com/jsynowiec/node-typescript-boilerplate) | 3k | TypeScript | Boilerplate Node.js + TypeScript pronto para produção com testes e CI. |
| [dragonir/3d](https://github.com/dragonir/3d) | 2.9k | JavaScript | Coleção de demos 3D em Three.js (cidade, personagem, carro) para estudar cena e efeito. |
| [pmndrs/react-three-next](https://github.com/pmndrs/react-three-next) | 2.9k | JavaScript | Starter pronto de React Three Fiber + Three.js + Next.js para começar projeto 3D web sem montar boilerplate. |
| [poole/poole](https://github.com/poole/poole) | 2.8k | CSS | Tema Jekyll responsivo e sem firula para blogs |
| [0ad/0ad](https://github.com/0ad/0ad) | 2.8k | C++ | RTS histórico open-source completo; referência de jogo grande. |
| [NarHakobyan/awesome-nest-boilerplate](https://github.com/NarHakobyan/awesome-nest-boilerplate) | 2.8k | TypeScript | Boilerplate NestJS com TypeScript, Postgres e TypeORM |
| [minimal-ui-kit/material-kit-react](https://github.com/minimal-ui-kit/material-kit-react) | 2.8k | TypeScript | Template de dashboard React com Material UI |
| [eduard-permyakov/permafrost-engine](https://github.com/eduard-permyakov/permafrost-engine) | 2.8k | C | Engine de RTS em C com OpenGL, feita p/ jogo de estratégia. |
| [microsoft/dotnet-podcasts](https://github.com/microsoft/dotnet-podcasts) | 2.8k | C# | App de referência .NET completo: ASP.NET Core, Blazor, MAUI e microserviços. |
| [in0finite/SanAndreasUnity](https://github.com/in0finite/SanAndreasUnity) | 2.7k | C# | Reimplementação open-source do GTA San Andreas em Unity; estudar mundo aberto, streaming e missões. |
| [serverless/serverless-graphql](https://github.com/serverless/serverless-graphql) | 2.7k | JavaScript | Exemplos de GraphQL serverless com AWS AppSync e Apollo. |
| [TailAdmin/free-nextjs-admin-dashboard](https://github.com/TailAdmin/free-nextjs-admin-dashboard) | 2.6k | TypeScript | Template de dashboard Next.js + Tailwind gratuito |
| [laravel-frontend-presets/tall](https://github.com/laravel-frontend-presets/tall) | 2.6k | Blade | Preset Tailwind, Alpine, Laravel e Livewire. |
| [Buuntu/fastapi-react](https://github.com/Buuntu/fastapi-react) | 2.6k | Python | Template FastAPI com React, PostgreSQL e Docker |
| [phongnguyend/Practical.CleanArchitecture](https://github.com/phongnguyend/Practical.CleanArchitecture) | 2.5k | C# | Template full-stack Clean Architecture com vários frontends e mobiles. |
| [magefree/mage](https://github.com/magefree/mage) | 2.4k | Java | Engine/jogo de cartas Magic completo em Java; referência de regras, IA e multiplayer de card game. |
| [zubairehman/flutter_boilerplate_project](https://github.com/zubairehman/flutter_boilerplate_project) | 2.4k | Dart | Boilerplate Flutter com MobX e Provider |
| [agmmnn/tauri-ui](https://github.com/agmmnn/tauri-ui) | 2.4k | TypeScript | Scaffolder Tauri com shadcn/ui pronto. |
| [CytopiaTeam/Cytopia](https://github.com/CytopiaTeam/Cytopia) | 2.2k | C++ | Jogo open-source de construção e simulação de cidade em C++; estudar gênero city builder. |
| [stepmania/stepmania](https://github.com/stepmania/stepmania) | 2.1k | C++ | Jogo de ritmo avançado open-source p/ casa e arcade; referência do gênero. |
| [realworld-apps/aspnetcore-realworld-example-app](https://github.com/realworld-apps/aspnetcore-realworld-example-app) | 2.1k | C# | Backend de exemplo RealWorld em ASP.NET Core. |
| [decaporg/gatsby-starter-decap-cms](https://github.com/decaporg/gatsby-starter-decap-cms) | 2k | JavaScript | Starter Gatsby com CMS Decap para editar conteúdo |
| [mlynch/nextjs-tailwind-ionic-capacitor-starter](https://github.com/mlynch/nextjs-tailwind-ionic-capacitor-starter) | 1.9k | TypeScript | Starter Next.js + Tailwind + Ionic + Capacitor para iOS, Android e PWA. |
| [enkodellc/blazorboilerplate](https://github.com/enkodellc/blazorboilerplate) | 1.9k | C# | Template inicial Blazor com MudBlazor |
| [fishfolk/jumpy](https://github.com/fishfolk/jumpy) | 1.9k | Rust | Shooter 2D tático em pixel art feito com Rust + Bevy; jogo completo aberto para estudar estrutura e gameplay. |
| [FreezingMoon/AncientBeast](https://github.com/FreezingMoon/AncientBeast) | 1.9k | TypeScript | Jogo de estratégia por turnos open-source; estudar mecânica, tabuleiro e multiplayer de turno. |
| [LekoArts/gatsby-themes](https://github.com/LekoArts/gatsby-themes) | 1.9k | TypeScript | Temas Gatsby prontos para bootstrapar sites |
| [liyupi/yulegeyu](https://github.com/liyupi/yulegeyu) | 1.8k | TypeScript | Jogo de combinar peças em camadas feito em Vue 3; estudar mecânica match, dificuldade e embaralhamento. |
| [MengTo/kage](https://github.com/MengTo/kage) | 1.8k | HTML | Caminhada noturna interativa em templo de Kyoto renderizada em Three.js; referência de cena atmosférica e iluminação web. |
| [StartBootstrap/startbootstrap-clean-blog](https://github.com/StartBootstrap/startbootstrap-clean-blog) | 1.8k | Pug | Tema de blog limpo em Bootstrap |
| [viandwi24/nuxt3-awesome-starter](https://github.com/viandwi24/nuxt3-awesome-starter) | 1.8k | Vue | Starter Nuxt 3 com Tailwind e vários recursos prontos |
| [swift502/Sketchbook](https://github.com/swift502/Sketchbook) | 1.8k | TypeScript | Playground 3D em Three.js e cannon.js; exemplo de personagem e física (arquivado, valor de estudo). |
| [TeamHypersomnia/Hypersomnia](https://github.com/TeamHypersomnia/Hypersomnia) | 1.7k | C++ | Shooter top-down multiplayer feito do zero em C++ com versão web; estudar netcode e gameplay. |
| [ikemen-engine/Ikemen-GO](https://github.com/ikemen-engine/Ikemen-GO) | 1.7k | Go | Engine de jogo de luta compatível com recursos MUGEN, em Go. |
| [reZach/secure-electron-template](https://github.com/reZach/secure-electron-template) | 1.7k | JavaScript | Template Electron focado em segurança |
| [phaserjs/examples](https://github.com/phaserjs/examples) | 1.7k | JavaScript | Exemplos oficiais do Phaser por mecânica. |
| [Uriopass/Egregoria](https://github.com/Uriopass/Egregoria) | 1.7k | Rust | City builder 3D sem grade em Rust; exemplo de simulação urbana. |
| [OpenSAGE/OpenSAGE](https://github.com/OpenSAGE/OpenSAGE) | 1.7k | C# | Reimplementação open-source da engine RTS SAGE (Command & Conquer Generals); estudar RTS 3D em C#. |
| [mumuy/pacman](https://github.com/mumuy/pacman) | 1.6k | JavaScript | Pac-Man em HTML5; exemplo clássico de grade, IA de fantasma e colisão para estudar. |
| [electronicarts/CnC_Renegade](https://github.com/electronicarts/CnC_Renegade) | 1.6k | C++ | Código-fonte liberado do Command & Conquer: Renegade p/ estudar FPS/RTS. |
| [KoBeWi/Metroidvania-System](https://github.com/KoBeWi/Metroidvania-System) | 1.6k | GDScript | Framework de metroidvania para Godot: mapa interligado, salas, habilidades e progressão prontos para adaptar. |
| [vercel/nextjs-postgres-nextauth-tailwindcss-template](https://github.com/vercel/nextjs-postgres-nextauth-tailwindcss-template) | 1.6k | TypeScript | Template de dashboard Next.js com Postgres e NextAuth |
| [triplea-game/triplea](https://github.com/triplea-game/triplea) | 1.6k | Java | Engine de estratégia por turnos/tabuleiro open-source p/ estudar e criar o seu. |
| [JetBrains/compose-multiplatform-ios-android-template](https://github.com/JetBrains/compose-multiplatform-ios-android-template) | 1.6k | Kotlin | Template Compose Multiplatform iOS e Android. |
| [angband/angband](https://github.com/angband/angband) | 1.6k | C | Roguelike clássico completo e mantido; referência de dungeon, itens, monstros e progressão. |
| [BrogueCE/BrogueCE](https://github.com/BrogueCE/BrogueCE) | 1.6k | C | Roguelike minimalista completo e mantido pela comunidade; referência de design e geração de masmorra. |
| [Vagr9K/gatsby-advanced-starter](https://github.com/Vagr9K/gatsby-advanced-starter) | 1.6k | TypeScript | Starter Gatsby de alta performance com recursos avançados. |
| [11ty/eleventy-base-blog](https://github.com/11ty/eleventy-base-blog) | 1.5k | JavaScript | Template inicial de blog com Eleventy |
| [rohitg00/k8sgames](https://github.com/rohitg00/k8sgames) | 1.5k | JavaScript | Jogo 3D de navegador que ensina Kubernetes jogando; exemplo de jogo educativo com comandos reais. |
| [hauptrolle/chakra-templates](https://github.com/hauptrolle/chakra-templates) | 1.5k | TypeScript | Templates responsivos prontos com Chakra UI |
| [creativetimofficial/notus-nextjs](https://github.com/creativetimofficial/notus-nextjs) | 1.5k | JavaScript | UI kit e admin Tailwind para Next.js. |
| [shadcn-ui/next-template](https://github.com/shadcn-ui/next-template) | 1.5k | TypeScript | Template Next.js com Radix UI e Tailwind |
| [alan345/AI-Fullstack-SaaS-Boilerplate](https://github.com/alan345/AI-Fullstack-SaaS-Boilerplate) | 1.4k | TypeScript | Boilerplate SaaS com tRPC, Fastify e React |
| [LekoArts/gatsby-starter-portfolio-cara](https://github.com/LekoArts/gatsby-starter-portfolio-cara) | 1.4k | TypeScript | Starter Gatsby de portfólio colorido com parallax e animações. |
| [liyupi/daxigua](https://github.com/liyupi/daxigua) | 1.4k | JavaScript | Jogo casual web de física (estilo Suika) open-source e customizável; template de puzzle físico. |
| [mugnavo/cove](https://github.com/mugnavo/cove) | 1.4k | TypeScript | Template TanStack Start com Better Auth, Drizzle ORM e shadcn/ui. |
| [codebygina/mediumish-theme-jekyll](https://github.com/codebygina/mediumish-theme-jekyll) | 1.4k | JavaScript | Tema Jekyll estilo Medium |
| [gatsbyjs/gatsby-starter-default](https://github.com/gatsbyjs/gatsby-starter-default) | 1.4k | JavaScript | Starter oficial padrão do Gatsby para sites estáticos. |
| [flareteam/flare-game](https://github.com/flareteam/flare-game) | 1.4k | CMake | Action RPG de fantasia completo na engine FLARE: exemplo jogável de ARPG 2D isométrico com dados abertos. |
| [cataclysmbn/Cataclysm-BN](https://github.com/cataclysmbn/Cataclysm-BN) | 1.3k | C++ | Roguelike de sobrevivência zumbi enorme e ativo (fork do Cataclysm DDA): sistemas profundos, mundo aberto e modding. |
| [doukutsu-rs/doukutsu-rs](https://github.com/doukutsu-rs/doukutsu-rs) | 1.3k | Rust | Remake fiel da engine de Cave Story em Rust; estudar platformer/metroidvania clássico por dentro. |
| [kevinshen56714/SkyOffice](https://github.com/kevinshen56714/SkyOffice) | 1.3k | TypeScript | Escritório virtual 2D com Phaser, PeerJS e Colyseus; exemplo completo de mundo multiplayer no navegador. |
| [TailAdmin/free-react-tailwind-admin-dashboard](https://github.com/TailAdmin/free-react-tailwind-admin-dashboard) | 1.3k | JavaScript | Template gratuito de dashboard admin React com Tailwind |
| [DCurrent/openbor](https://github.com/DCurrent/openbor) | 1.3k | C | Engine 2D de beat 'em up e shooters estilo clássico |
| [s010s/prehistoric-animal-museum](https://github.com/s010s/prehistoric-animal-museum) | 1.3k | TypeScript | Museu 3D open-source explorável; exemplo de cena 3D navegável e educativa. |
| [nginxinc/NGINX-Demos](https://github.com/nginxinc/NGINX-Demos) | 1.3k | HTML | Demos oficiais de configurações e recursos do NGINX. |
| [bemusic/bemuse](https://github.com/bemusic/bemuse) | 1.3k | TypeScript | Jogo de ritmo web com React e PixiJS; exemplo completo do gênero. |
| [yvt/openspades](https://github.com/yvt/openspades) | 1.3k | C++ | Cliente voxel FPS compatível com Ace of Spades: exemplo de shooter voxel com terreno destrutível. |
| [gothinkster/react-mobx-realworld-example-app](https://github.com/gothinkster/react-mobx-realworld-example-app) | 1.2k | JavaScript | App real de exemplo React + MobX no padrão RealWorld. |
| [chansee97/nova-admin](https://github.com/chansee97/nova-admin) | 1.2k | Vue | Template admin Vue 3 com Vite e Naive UI |
| [Massad/gin-boilerplate](https://github.com/Massad/gin-boilerplate) | 1.2k | Go | API REST em Go com Gin, JWT, Redis e Swagger prontos |
| [nuxt-ui-templates/dashboard](https://github.com/nuxt-ui-templates/dashboard) | 1.1k | Vue | Template de dashboard com Nuxt UI. |
| [Unvanquished/Unvanquished](https://github.com/Unvanquished/Unvanquished) | 1.1k | C++ | FPS/RTS híbrido open-source completo; estudar tiro, construção e estratégia no mesmo jogo. |
| [LekoArts/gatsby-starter-minimal-blog](https://github.com/LekoArts/gatsby-starter-minimal-blog) | 1.1k | MDX | Tema de blog minimalista para Gatsby. |
| [huangkaoya/ts-redalert2](https://github.com/huangkaoya/ts-redalert2) | 1.1k | TypeScript | Engine RTS de navegador inspirada em Red Alert 2, com Three.js otimizado para mapa grande e milhares de unidades; estudar estratégia em tempo real web. |
| [launchbadge/realworld-axum-sqlx](https://github.com/launchbadge/realworld-axum-sqlx) | 1.1k | Rust | Exemplo RealWorld em Rust com Axum e SQLx |
| [create-go-app/fiber-go-template](https://github.com/create-go-app/fiber-go-template) | 1.1k | Go | Template backend pronto para produção com Fiber em Go. |
| [cxong/cdogs-sdl](https://github.com/cxong/cdogs-sdl) | 1.1k | C | Run-and-gun clássico visto de cima, open-source; estudar gameplay e estrutura do gênero. |
| [robbins23/daisyui-admin-dashboard-template](https://github.com/robbins23/daisyui-admin-dashboard-template) | 1.1k | JavaScript | Template de dashboard admin com DaisyUI e React |
| [TryGhost/gatsby-starter-ghost](https://github.com/TryGhost/gatsby-starter-ghost) | 1.1k | JavaScript | Starter de site rápido com Ghost e Gatsby |
| [BluestormDNA/ProjectPSX](https://github.com/BluestormDNA/ProjectPSX) | 1.1k | C# | Emulador de PlayStation em C#; estudar como o hardware do PS1 renderiza para reproduzir o estilo com fidelidade. |
| [boona13/mykonos-island-voxels](https://github.com/boona13/mykonos-island-voxels) | 1.1k | JavaScript | Construtor de ilha voxel isométrica no navegador, sem bundler e amigável no celular; exemplo de editor de cenário. |
| [Tencent/tdesign-vue-next-starter](https://github.com/Tencent/tdesign-vue-next-starter) | 1k | Vue | Starter-kit com componentes TDesign para Vue 3. |
| [iniside/ActionRPGGame](https://github.com/iniside/ActionRPGGame) | 1k | C++ | Starter kit de action RPG em Unreal; base de combate, habilidades e inventário para estudar. |
| [digitsensitive/phaser3-typescript](https://github.com/digitsensitive/phaser3-typescript) | 1k | TypeScript | Template e exemplos de Phaser 3 com TypeScript para começar projeto 2D web já estruturado. |
| [peter-kish/gloot](https://github.com/peter-kish/gloot) | 1k | GDScript | Sistema de inventário universal p/ Godot. |
| [ramaureirac/godot-tactical-rpg](https://github.com/ramaureirac/godot-tactical-rpg) | 993 | GDScript | Demo de RPG tático no Godot; grade, movimento e turno prontos p/ estudar. |
| [rollup/rollup-starter-lib](https://github.com/rollup/rollup-starter-lib) | 990 | JavaScript | Exemplo mínimo de biblioteca com Rollup |
| [themeselection/materio-vuetify-vuejs-admin-template-free](https://github.com/themeselection/materio-vuetify-vuejs-admin-template-free) | 972 | Vue | Template admin gratuito Vuetify pronto para produção. |
| [Mudlet/Mudlet](https://github.com/Mudlet/Mudlet) | 932 | C++ | Cliente MUD multiplataforma com scripting Lua; referência de jogo de texto multiplayer. |
| [y7kim/agency-jekyll-theme](https://github.com/y7kim/agency-jekyll-theme) | 916 | JavaScript | Tema Jekyll estilo agência/landing page de uma página. |
| [AlmasB/FXGLGames](https://github.com/AlmasB/FXGLGames) | 893 | Java | Jogos de exemplo da engine Java FXGL p/ estudar mecânicas 2D. |
| [ZeroK-RTS/Zero-K](https://github.com/ZeroK-RTS/Zero-K) | 893 | Lua | RTS open-source completo sobre a engine Spring/Recoil para estudar estratégia em tempo real. |
| [pratik227/quasar-admin](https://github.com/pratik227/quasar-admin) | 863 | Vue | Template admin gratuito com Quasar Framework e Vue |
| [UnityTechnologies/ATerribleKingdom](https://github.com/UnityTechnologies/ATerribleKingdom) | 856 | C# | Exemplo Unity de RTS pequeno usando Timeline de forma criativa para cinemática e gameplay. |
| [agustinusnathaniel/nextarter-chakra](https://github.com/agustinusnathaniel/nextarter-chakra) | 836 | TypeScript | Template Next.js com Chakra UI e TypeScript |
| [gdquest-demos/godot-platformer-2d](https://github.com/gdquest-demos/godot-platformer-2d) | 827 | GDScript | Platformer 2D estilo metroidvania em Godot do curso GDQuest: template de movimento, inimigo e fase para estudar. |
| [gdquest-demos/godot-platformer-2d](https://github.com/gdquest-demos/godot-platformer-2d) | 827 | GDScript | Template de platformer 2D em Godot p/ estudar movimento e fases. |
| [Quaver/Quaver](https://github.com/Quaver/Quaver) | 818 | C# | Jogo de ritmo competitivo open-source completo p/ estudar mecânica, editor e ranking. |
| [exch-bms2/beatoraja](https://github.com/exch-bms2/beatoraja) | 806 | Java | Jogo de ritmo multiplataforma em Java/libGDX p/ estudar mecânica musical. |
| [jeddygong/vite-templates](https://github.com/jeddygong/vite-templates) | 795 | TypeScript | Coleção de templates Vite para vários frameworks. |
| [delvedor/fastify-example](https://github.com/delvedor/fastify-example) | 784 | JavaScript | App de exemplo completo Fastify + Svelte mostrando boas práticas. |
| [graphql-boilerplates/node-graphql-server](https://github.com/graphql-boilerplates/node-graphql-server) | 778 | JavaScript | Boilerplate de servidor GraphQL escalável |
| [Kaetram/Kaetram-Open](https://github.com/Kaetram/Kaetram-Open) | 764 | TypeScript | MMORPG 2D HTML5 open-source (evolução do BrowserQuest); estudar mundo online, mapa, combate e servidor de jogo web. |
| [alexeagleson/nextjs-fullstack-app-template](https://github.com/alexeagleson/nextjs-fullstack-app-template) | 738 | TypeScript | Template full-stack Next.js pronto para começar um produto. |
| [delmarle/RPG-Core](https://github.com/delmarle/RPG-Core) | 734 | C# | Framework de RPG para Unity; sistemas de personagem, itens e combate prontos para estudar. |
| [victoriadrake/hugo-theme-introduction](https://github.com/victoriadrake/hugo-theme-introduction) | 723 | HTML | Tema Hugo minimalista de página única com rolagem suave. |
| [Hopson97/open-builder](https://github.com/Hopson97/open-builder) | 716 | C++ | Jogo estilo Minecraft aberto com multiplayer e scripting Lua no cliente e no servidor. |
| [soonfx-engine/core](https://github.com/soonfx-engine/core) | 715 | TypeScript | Engine numérica TypeScript para RPG e estratégia: fórmulas, batalha e atributos sem dependências. |
| [Kamona-WD/kwd-dashboard](https://github.com/Kamona-WD/kwd-dashboard) | 699 | HTML | Template de dashboard Tailwind + Alpine.js |
| [aframevr/a-painter](https://github.com/aframevr/a-painter) | 696 | JavaScript | Pintura em VR no navegador (A-Frame); exemplo completo de interação WebXR com controles. |
| [fogbender/b2b-saaskit](https://github.com/fogbender/b2b-saaskit) | 684 | TypeScript | Starter kit gratuito para montar um SaaS B2B rapidamente. |
| [snowlyg/iris-admin](https://github.com/snowlyg/iris-admin) | 682 | Go | Template admin web em Go com Gin e Iris |
| [Euterpe-org/App](https://github.com/Euterpe-org/App) | 677 | C# | Plataforma comunitária de charts customizados e ferramentas de criador p/ jogo de ritmo. |
| [imranhsayed/nextjs-headless-wordpress](https://github.com/imranhsayed/nextjs-headless-wordpress) | 671 | JavaScript | Template Next.js com WordPress headless |
| [supermedium/moonrider](https://github.com/supermedium/moonrider) | 668 | JavaScript | Jogo musical WebXR de surfar entre estrelas; exemplo de jogo VR web feito por duas pessoas. |
| [LambdaHack/LambdaHack](https://github.com/LambdaHack/LambdaHack) | 663 | Haskell | Biblioteca Haskell de roguelike dungeon crawler com jogo de exemplo e frontend web. |
| [openjfx/samples](https://github.com/openjfx/samples) | 658 | Java | Exemplos oficiais de JavaFX. |
| [d-ivashchuk/cascade](https://github.com/d-ivashchuk/cascade) | 656 | TypeScript | Boilerplate SaaS open source gratuito e extensível. |
| [devshane/zork](https://github.com/devshane/zork) | 655 | C | Código-fonte original do Zork I (DUNGEON); a referência histórica de adventure de texto. |
| [stuntrally/stuntrally](https://github.com/stuntrally/stuntrally) | 653 | C++ | Jogo de corrida 3D open-source com editor de pistas próprio. |
| [111116/webosu](https://github.com/111116/webosu) | 648 | JavaScript | Jogo de ritmo estilo osu! rodando no navegador; referência de mecânica rítmica web. |
| [Flaque/merchant.js](https://github.com/Flaque/merchant.js) | 647 | JavaScript | Framework JavaScript p/ criar idle/clicker game. |
| [Vivify-Ideas/nestjs-boilerplate](https://github.com/Vivify-Ideas/nestjs-boilerplate) | 645 | TypeScript | Boilerplate NestJS com auth, TypeORM e Swagger |
| [MattSurabian/DuckHunt-JS](https://github.com/MattSurabian/DuckHunt-JS) | 642 | JavaScript | Duck Hunt portado para JS/HTML5; estudar tiro com mouse, alvo em movimento e pontuação. |
| [Blecki/dwarfcorp](https://github.com/Blecki/dwarfcorp) | 635 | C# | Jogo 3D open-source de gerenciamento de colônia p/ PC/Mac/Linux; estudar simulação e IA de colonos. |
| [JetBrains/compose-multiplatform-template](https://github.com/JetBrains/compose-multiplatform-template) | 635 | Kotlin | Template oficial de app Compose Multiplatform |
| [madrilene/eleventy-excellent](https://github.com/madrilene/eleventy-excellent) | 616 | Nunjucks | Starter Eleventy com CUBE CSS e design tokens |
| [Amjad50/plastic](https://github.com/Amjad50/plastic) | 589 | Rust | Emulador de NES em Rust com interface egui e TUI, ótimo estudo de emulação. |
| [dimartarmizi/web-flight-simulator](https://github.com/dimartarmizi/web-flight-simulator) | 584 | JavaScript | Simulador de voo arcade no navegador com Three.js e Cesium sobre terreno real; exemplo de gênero. |
| [kivy/kivent](https://github.com/kivy/kivent) | 576 | Cython | Motor de jogos baseado em entidades para Kivy/Python |
| [nuxt-ui-templates/saas](https://github.com/nuxt-ui-templates/saas) | 569 | Vue | Template SaaS Nuxt com Nuxt UI e Nuxt Content. |
| [Dreamtowards/Ethertum](https://github.com/Dreamtowards/Ethertum) | 565 | Rust | Sandbox voxel multiplayer de sobrevivência em Rust + Bevy; exemplo completo do gênero. |
| [garkimasera/rusted-ruins](https://github.com/garkimasera/rusted-ruins) | 564 | Rust | Roguelike de mundo aberto em pixel art e extensível, para estudar exploração e ruínas procedurais. |
| [SakaDream/actix-web-rest-api-with-jwt](https://github.com/SakaDream/actix-web-rest-api-with-jwt) | 564 | Rust | API REST de exemplo com Actix e JWT. |
| [ndelvalle/rustapi](https://github.com/ndelvalle/rustapi) | 553 | Rust | Template de API REST em Rust. |
| [KevinVandy/react-data-fetching](https://github.com/KevinVandy/react-data-fetching) | 551 | TypeScript | Mesmo app em vários frameworks React para comparar. |
| [trevortylerlee/astro-micro](https://github.com/trevortylerlee/astro-micro) | 544 | Astro | Tema de blog Astro com busca e comentários |
| [danurbanowicz/eleventy-netlify-boilerplate](https://github.com/danurbanowicz/eleventy-netlify-boilerplate) | 543 | Nunjucks | Template de blog Eleventy + Decap CMS |
| [creativetimofficial/purity-ui-dashboard](https://github.com/creativetimofficial/purity-ui-dashboard) | 543 | JavaScript | Dashboard gratuito em Chakra UI para painéis administrativos. |
| [setube/ogame-vue-ts](https://github.com/setube/ogame-vue-ts) | 537 | TypeScript | Jogo de estratégia espacial estilo OGame em Vue 3/TypeScript p/ estudar gênero web. |
| [saasykits/nextjs-sessionauth-template](https://github.com/saasykits/nextjs-sessionauth-template) | 535 | TypeScript | Template Next.js com auth por sessão, Drizzle, Tailwind e Stripe |
| [ionic-team/ionic-react-conference-app](https://github.com/ionic-team/ionic-react-conference-app) | 527 | TypeScript | App de exemplo Ionic com React. |
| [kinngh/shopify-nextjs-prisma-app](https://github.com/kinngh/shopify-nextjs-prisma-app) | 517 | JavaScript | Starter de app Shopify com Next.js e Prisma |
| [felixpy/tailfin](https://github.com/felixpy/tailfin) | 514 | TypeScript | Simulador de voo WebGPU no navegador com Terra e clima; referência de mundo aberto e voo. |
| [Arcthesia/ArcCreate](https://github.com/Arcthesia/ArcCreate) | 513 | C# | Editor e player de jogo de ritmo da comunidade, feito em Unity. |
| [mantinedev/next-pages-template](https://github.com/mantinedev/next-pages-template) | 510 | TypeScript | Template Mantine com Next.js |
| [binyamin/eleventy-garden](https://github.com/binyamin/eleventy-garden) | 502 | HTML | Starter de site jardim digital com Eleventy |
| [kotcity/kotcity](https://github.com/kotcity/kotcity) | 492 | Kotlin | Simulador de cidade open-source em Kotlin p/ estudar o gênero. |
| [SandroMaglione/inkline-town](https://github.com/SandroMaglione/inkline-town) | 473 | TypeScript | Simulação de cidade isométrica com ECS e PixiJS; estudar agente, grade e render 2D estilizado. |
| [pixijs/examples](https://github.com/pixijs/examples) | 469 | JavaScript | Exemplos oficiais do PixiJS. |
| [dungeons-of-moria/umoria](https://github.com/dungeons-of-moria/umoria) | 464 | C++ | Roguelike clássico Moria, dungeon crawler completo em C++. |
| [CTR-tools/ctr-native](https://github.com/CTR-tools/ctr-native) | 462 | C | Projeto de descompilação do Crash Team Racing; estudar engine de kart clássica. |
| [fofix/fofix](https://github.com/fofix/fofix) | 451 | Python | Frets on Fire X: jogo de ritmo estilo Guitar Hero open-source para estudar chart e timing. |
| [halftheopposite/TOSIOS](https://github.com/halftheopposite/TOSIOS) | 449 | TypeScript | Shooter multiplayer open-source no navegador; exemplo completo de IO game com rede e tiro. |
| [Moonzel/Godot-PerfBullets](https://github.com/Moonzel/Godot-PerfBullets) | 426 | C++ | Plugin Godot p/ renderizar milhares de projéteis com lógica em C++; bullet hell performático. |
| [jobtalle/Koi](https://github.com/jobtalle/Koi) | 415 | JavaScript | Jogo de criação de carpas koi; referência de simulação relaxante, genética e render aquático 2D. |
| [Larkenx/Rotten-Soup](https://github.com/Larkenx/Rotten-Soup) | 408 | JavaScript | Roguelike web completo com Vue, Tiled, rot.js e PixiJS; exemplo de stack de navegador. |
| [vahabahmadvand/ActionRPG_UE5](https://github.com/vahabahmadvand/ActionRPG_UE5) | 406 | C++ | Projeto de exemplo Action RPG na Unreal 5: referência prática do Gameplay Ability System (habilidades, atributos, efeitos). |
| [wolandark/bash-dungeon](https://github.com/wolandark/bash-dungeon) | 397 | Shell | Dungeon crawler educacional no terminal; exemplo enxuto de jogo de texto. |
| [jbreckmckye/nortis](https://github.com/jbreckmckye/nortis) | 388 | C | Clone de Tetris para PlayStation 1; exemplo de homebrew/retrô rodando no hardware original. |
| [mikeyk730/Rogue-Collection](https://github.com/mikeyk730/Rogue-Collection) | 382 | C | Coleção de versões clássicas de Rogue com gráficos retrô customizáveis. |
| [Dark-Peace/BulletUpHell](https://github.com/Dark-Peace/BulletUpHell) | 372 | GDScript | Engine/plugin de bullet hell para Godot 3 e 4; padrões de tiro e chefes estilo danmaku. |
| [Attnam/ivan](https://github.com/Attnam/ivan) | 364 | C++ | Roguelike gráfico clássico mantido pela comunidade, com sistemas profundos de itens e corpo. |
| [Liquidream/scumm-8](https://github.com/Liquidream/scumm-8) | 362 | Lua | Engine de aventura point-and-click estilo SCUMM feita em PICO-8. |
| [WistfulHopes/NightSkyEngine](https://github.com/WistfulHopes/NightSkyEngine) | 348 | C++ | Framework de jogo de luta em Unreal Engine. |
| [egordorichev/BurningKnight](https://github.com/egordorichev/BurningKnight) | 343 | C# | Roguelike top-down completo em C# (goblins, lâmpadas e magia): exemplo de dungeon, item e combate 2D. |
| [jongallant/Unity-Bullet-Hell](https://github.com/jongallant/Unity-Bullet-Hell) | 331 | C# | Gerador eficiente de projéteis bullet hell no Unity. |
| [oskarrough/slaytheweb](https://github.com/oskarrough/slaytheweb) | 325 | JavaScript | Deckbuilder roguelike de cartas para web inspirado em Slay the Spire; referência de mecânica de cartas. |
| [facundoolano/advenjure](https://github.com/facundoolano/advenjure) | 320 | Clojure | Engine declarativa de adventure de texto em Clojure. |
| [Nashet/Prosperity-Wars](https://github.com/Nashet/Prosperity-Wars) | 320 | C# | Simulador econômico baseado em agentes p/ estudar economia emergente de jogo. |
| [Robosturm/Commander_Wars](https://github.com/Robosturm/Commander_Wars) | 312 | C++ | Clone de Advance Wars com modding; exemplo de estratégia por turnos. |
| [NYRDS/remixed-dungeon](https://github.com/NYRDS/remixed-dungeon) | 304 | Java | Roguelike tradicional em pixel art derivado do Pixel Dungeon, forte no Android. |
| [setube/vue-idle-xiuxian](https://github.com/setube/vue-idle-xiuxian) | 299 | Vue | Jogo idle/放置 web em Vue p/ estudar progressão offline e loop incremental. |
| [KilledByAPixel/SpaceHuggers](https://github.com/KilledByAPixel/SpaceHuggers) | 291 | JavaScript | Roguelike platformer com ambiente destrutível em 13KB de JavaScript; estudar jogo enxuto. |
| [Kermalis/PokemonGameEngine](https://github.com/Kermalis/PokemonGameEngine) | 277 | C# | Engine 2D estilo Pokémon em C# com editor de mapa. |
| [nanolathe-gg/nanolathe](https://github.com/nanolathe-gg/nanolathe) | 270 | Go | Reimplementação da engine de Total Annihilation em Go; estudar RTS clássico. |
| [NoisyChain/Sakuga-Engine](https://github.com/NoisyChain/Sakuga-Engine) | 267 | C# | Engine de jogo de luta p/ Godot 4 em C#, com rollback netcode. |
| [chrislo27/PolyrhythmMania](https://github.com/chrislo27/PolyrhythmMania) | 265 | Kotlin | Jogo de ritmo com editor de fases embutido p/ estudar o gênero. |
| [Patashu/break_infinity.js](https://github.com/Patashu/break_infinity.js) | 255 | TypeScript | Números gigantes rápidos p/ jogo incremental/idle além de 1e308. |
| [GoMudEngine/GoMud](https://github.com/GoMudEngine/GoMud) | 244 | Go | Servidor de MUD em Go: MMORPG de texto completo e extensível. |
| [tapio/rlutil](https://github.com/tapio/rlutil) | 240 | C++ | Utilitários C/C++ para roguelike de console multiplataforma: tela, cor, tecla e tempo no terminal. |
| [AllureOfTheStars/Allure](https://github.com/AllureOfTheStars/Allure) | 238 | Haskell | Roguelike sci-fi de combate tático em Haskell, com versão web; exemplo de gênero completo. |
| [stuntrally/stuntrally3](https://github.com/stuntrally/stuntrally3) | 238 | C++ | Jogo de corrida 3D open-source com editor de pistas p/ estudar gênero e ferramenta. |
| [Praytic/youtd2](https://github.com/Praytic/youtd2) | 233 | GDScript | Tower defense com elementos de RPG em Godot, orientado à comunidade. |
| [harfang3d/dogfight-sandbox-hg2](https://github.com/harfang3d/dogfight-sandbox-hg2) | 228 | Python | Sandbox de combate aéreo em Python com HARFANG 3D; exemplo de simulação/voo. |
| [rustcraft-dev/rustcraft](https://github.com/rustcraft-dev/rustcraft) | 227 | Rust | Sandbox voxel em Rust/Bevy com mods WASM e servidor multiplayer oficial. |
| [PieKing1215/FallingSandSurvival](https://github.com/PieKing1215/FallingSandSurvival) | 226 | C++ | Sobrevivência 2D com simulação de areia/pixel estilo Noita. |
| [Patashu/break_eternity.js](https://github.com/Patashu/break_eternity.js) | 214 | TypeScript | Números gigantes para jogo incremental/idle; economia que passa de 1e308 sem quebrar. |
| [TinyTakinTeller/GodotProjectZero](https://github.com/TinyTakinTeller/GodotProjectZero) | 213 | GDScript | Jogo idle/incremental minimalista em Godot p/ estudar o gênero. |
| [jurerotar/Pillage-First-Ask-Questions-Later](https://github.com/jurerotar/Pillage-First-Ask-Questions-Later) | 208 | TypeScript | Alternativa open-source single-player ao Travian; estratégia de navegador com aldeia e recursos. |
| [chrisdiana/TinyCity](https://github.com/chrisdiana/TinyCity) | 207 | Python | Simulação de cidade estilo SimCity em MicroPython. |
| [BigJk/end_of_eden](https://github.com/BigJk/end_of_eden) | 206 | Go | Roguelite estilo Slay the Spire jogável inteiro no console, em Go. |
| [chr15m/rogule.com](https://github.com/chr15m/rogule.com) | 205 | JavaScript | Dungeon diária jogável no navegador; exemplo de roguelike web enxuto e compartilhável. |
| [maxilevi/project-hedra](https://github.com/maxilevi/project-hedra) | 201 | C# | Jogo 3D de mundo aberto escrito do zero em C# (mais de 100 mil linhas): estudar mundo aberto, render e sistemas em código real. |
| [rakugoteam/VisualNovelKit](https://github.com/rakugoteam/VisualNovelKit) | 200 | CSS | Template e addons p/ criar visual novel no Godot estilo Ren'Py. |
| [arcomage/arcomage-hd](https://github.com/arcomage/arcomage-hd) | 197 | TypeScript | Jogo de cartas web open-source com IA, multiplayer P2P WebRTC e PWA. |
| [Rhythia/Client](https://github.com/Rhythia/Client) | 185 | C# | Cliente de jogo de ritmo de mira em Godot 4 p/ estudar mecânica e UI. |
| [SoftbearStudios/kiomet](https://github.com/SoftbearStudios/kiomet) | 185 | Rust | RTS web em tempo real open-source p/ estudar estratégia online. |
| [ihtasham42/progress-knight](https://github.com/ihtasham42/progress-knight) | 184 | TypeScript | Jogo idle em JavaScript; exemplo de progressão, prestígio e números grandes. |
| [RiddleTime/Race-Element](https://github.com/RiddleTime/Race-Element) | 182 | C# | Soluções p/ simulador de direção, voo e espaço em C#. |
| [hyvanmielenpelit/GnollHack](https://github.com/hyvanmielenpelit/GnollHack) | 176 | C | NetHack moderno multiplataforma com gráficos, até Android/iOS e Steam Deck. |
| [nikoladevelops/godot-blast-bullets-2d](https://github.com/nikoladevelops/godot-blast-bullets-2d) | 171 | GDScript | Plugin bullet hell p/ Godot 4 com milhares de projéteis e padrões danmaku. |
| [mizanxali/uno-online](https://github.com/mizanxali/uno-online) | 160 | JavaScript | Jogo de cartas online p/ dois jogadores com React e Socket.IO. |
| [panthavma/castagne](https://github.com/panthavma/castagne) | 157 | GDScript | Engine e toolkit de jogo de luta em Godot. |
| [ArchaicQuest/ArchaicQuest-II](https://github.com/ArchaicQuest/ArchaicQuest-II) | 153 | C# | MUD multiplayer de RPG em texto jogável pelo navegador: referência de mundo de texto com vários jogadores. |
| [kennedyvnak/unity-metroidvania](https://github.com/kennedyvnak/unity-metroidvania) | 152 | C# | Metroidvania open-source em Unity p/ usar de template e estudar. |
| [RuolinZheng08/renpy-rhythm](https://github.com/RuolinZheng08/renpy-rhythm) | 151 | Ren'Py | Engine leve de jogo de ritmo no Ren'Py com geração automática de beatmap. |
| [SLASHEM-Extended/SLASHEM-Extended](https://github.com/SLASHEM-Extended/SLASHEM-Extended) | 149 | C | Variante expandida de SLASH'EM/NetHack; referência de roguelike clássico gigante. |
| [LiamKenneth/ArchaicQuest](https://github.com/LiamKenneth/ArchaicQuest) | 144 | C# | MUD/MMORPG de texto completo em C#. |
| [philipcass/uClicker](https://github.com/philipcass/uClicker) | 141 | C# | Biblioteca Unity p/ jogo clicker/idle. |
| [winchxyz/moon-rover](https://github.com/winchxyz/moon-rover) | 140 | JavaScript | Jogo 3D WebGL2 sem assets externos, tudo gerado em runtime. |
| [ondras/trw](https://github.com/ondras/trw) | 133 | JavaScript | Roguelike curto com história, iluminação e zumbis, do autor do ROT.js: exemplo compacto de roguelike web completo. |
| [rhythm-game-utilities/rhythm-game-utilities](https://github.com/rhythm-game-utilities/rhythm-game-utilities) | 131 | C++ | Utilitários p/ criar jogo de ritmo em Unity, Unreal, Godot e outras engines. |
| [InventiveRhythm/fluXis](https://github.com/InventiveRhythm/fluXis) | 131 | C# | Jogo de ritmo comunitário focado em criatividade e expressão, código aberto para estudar. |
| [Sesu8642/FeudalTactics](https://github.com/Sesu8642/FeudalTactics) | 127 | Java | Jogo de estratégia completo com muitos níveis p/ estudar o gênero. |
| [painfulmoments/lockdown_breakout](https://github.com/painfulmoments/lockdown_breakout) | 126 | C# | Horror VR em Unity com OpenXR, nível jogável e assets incluídos. |
| [Kenton-GMI/sakuragaoka-station](https://github.com/Kenton-GMI/sakuragaoka-station) | 123 | JavaScript | Cidade/estação procedural explorável em primeira pessoa com Three.js puro. |
| [kenamick/game-off-2017](https://github.com/kenamick/game-off-2017) | 118 | JavaScript | Beat 'em up retrô 8-bit com gráficos de Game Boy em JavaScript; exemplo do gênero para estudar. |
| [Bagoum/danmokou](https://github.com/Bagoum/danmokou) | 117 | C# | Engine de bullet hell p/ Unity. |
| [imaxs/CityBuilder-and-Traffic-System](https://github.com/imaxs/CityBuilder-and-Traffic-System) | 116 | C# | Sistema simples de city builder e tráfego em Unity 3D. |
| [CableDorado2/Ikemen-Plus-Ultra](https://github.com/CableDorado2/Ikemen-Plus-Ultra) | 109 | C | Ramo clássico do Ikemen, engine de luta 2D compatível com recursos MUGEN. |
| [semyon422/rizu](https://github.com/semyon422/rizu) | 104 | Lua | Jogo de ritmo completo p/ estudar chart, timing e julgamento de nota. |
| [quiver-dev/tower-defense-godot4](https://github.com/quiver-dev/tower-defense-godot4) | 100 | GDScript | Template de tower defense p/ Godot 4. |
| [YAVSRG/YAVSRG](https://github.com/YAVSRG/YAVSRG) | 100 | F# | Interlude: jogo de ritmo de teclado open-source; chart, timing e julgamento de nota. |
| [Valkryst/VTerminal](https://github.com/Valkryst/VTerminal) | 91 | Java | Display em grade de caracteres Unicode para Java, feito para roguelike: terminal colorido com pseudo-shaders. |
| [quou/openmv](https://github.com/quou/openmv) | 71 | C | Engine open-source de metroidvania em C. |
| [2600th/Kinema](https://github.com/2600th/Kinema) | 69 | TypeScript | Framework de platformer 3D no navegador (Three.js WebGPU + Rapier) com controlador, criaturas, portais, veículos e editor de nível embutido. |
| [andreas-jonsson/openwar](https://github.com/andreas-jonsson/openwar) | 59 | Go | RTS clássico estilo Warcraft: Orcs & Humans, em Go. |
| [hlorenzi/galaxy](https://github.com/hlorenzi/galaxy) | 57 | JavaScript | Protótipo WebGL de plataforma 3D com gravidade orbital estilo Mario Galaxy. |
| [Ggross98/Unity-RhythmLane](https://github.com/Ggross98/Unity-RhythmLane) | 51 | C# | Jogo de ritmo Unity com notas caindo e editor de partitura/fase. |
| [ostef/GMS2-MetroidvaniaEngine](https://github.com/ostef/GMS2-MetroidvaniaEngine) | 24 | Game Maker Language | Engine de metroidvania para GameMaker Studio 2; base de mapa, habilidades e exploração. |
| [hiyokun-d/witch-hat-alterier-in-rust](https://github.com/hiyokun-d/witch-hat-alterier-in-rust) | 0 | Rust | Referência do Ginzu: desenhar o selo à mão e o app reconhece e dispara a magia, Rust + Bevy. |

### Consoles antigos e homebrew (113)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [Swordfish90/cool-retro-term](https://github.com/Swordfish90/cool-retro-term) | 26.6k | QML | Simulação de terminal CRT; referência visual retrô. |
| [nostalgic-css/NES.css](https://github.com/nostalgic-css/NES.css) | 21.9k | SCSS | Framework CSS estilo NES p/ UI retrô de jogo/site com cara de console antigo. |
| [ruffle-rs/ruffle](https://github.com/ruffle-rs/ruffle) | 19.1k | Rust | Emulador Flash em Rust/WASM; jogo Flash antigo no navegador. |
| [libretro/RetroArch](https://github.com/libretro/RetroArch) | 14.9k | C | Frontend libretro p/ testar ROM homebrew e shaders CRT de vários consoles. |
| [LumaTeam/Luma3DS](https://github.com/LumaTeam/Luma3DS) | 7k | C | Custom firmware de Nintendo 3DS, base p/ rodar e testar homebrew no aparelho. |
| [nesbox/TIC-80](https://github.com/nesbox/TIC-80) | 6.2k | C | Fantasy console para criar, jogar e compartilhar joguinhos retrô com limitações 8-bit. |
| [gbdev/awesome-gbdev](https://github.com/gbdev/awesome-gbdev) | 4.6k | JavaScript | Lista curada de desenvolvimento Game Boy: ferramentas, docs, emuladores e ROMs open-source. |
| [mausimus/ShaderGlass](https://github.com/mausimus/ShaderGlass) | 4.5k | C++ | Overlay de shaders GPU estilo CRT sobre a tela; visual retrô em qualquer jogo Windows. |
| [EmulatorJS/EmulatorJS](https://github.com/EmulatorJS/EmulatorJS) | 4.4k | JavaScript | Frontend web do RetroArch para rodar jogo retrô/homebrew direto no navegador. |
| [pico-8/awesome-PICO-8](https://github.com/pico-8/awesome-PICO-8) | 3.1k |  | Lista curada de recursos, ferramentas e carts do console fantasia PICO-8. |
| [cc65/cc65](https://github.com/cc65/cc65) | 2.7k | C | Compilador C p/ NES, C64, Atari e outros 6502. |
| [giongto35/cloud-game](https://github.com/giongto35/cloud-game) | 2.5k | Go | Serviço de cloud gaming retrô no navegador; referência p/ streaming de emulador. |
| [gbdk-2020/gbdk-2020](https://github.com/gbdk-2020/gbdk-2020) | 2.3k | C | Compilador C, assembler e bibliotecas p/ criar jogo de Game Boy, NES, Master System e Game Gear. |
| [Stephane-D/SGDK](https://github.com/Stephane-D/SGDK) | 2.2k | C | Devkit open-source de Sega Mega Drive p/ criar jogo nativo em C. |
| [MuxaJlbl4/Awesome-PlayStation-Vita](https://github.com/MuxaJlbl4/Awesome-PlayStation-Vita) | 1.9k | Markdown | Lista de recursos e homebrew para PlayStation Vita. |
| [GValiente/butano](https://github.com/GValiente/butano) | 1.9k | C++ | Engine GBA moderna em C++ de alto nível para criar jogo que roda em emulador/hardware de Game Boy Advance. |
| [redasm-dev/redasm](https://github.com/redasm-dev/redasm) | 1.8k | C++ | Desassemblador open-source p/ estudar binário de console antigo e homebrew. |
| [JohnEarnest/Decker](https://github.com/JohnEarnest/Decker) | 1.7k | C | Sketchpad multimídia estilo HyperCard para criar joguinhos e interativos retrô. |
| [gbdev/rgbds](https://github.com/gbdev/rgbds) | 1.7k | C++ | Toolchain assembly oficial da comunidade p/ criar jogo de Game Boy/GBC nativo. |
| [paladin-t/fantasy](https://github.com/paladin-t/fantasy) | 1.6k |  | Lista curada de fantasy consoles/computadores disponíveis para criar jogo retrô com limites de hardware. |
| [aduros/wasm4](https://github.com/aduros/wasm4) | 1.6k | TypeScript | Fantasy console em WebAssembly: jogo retrô com resolução e paleta limitadas, roda no navegador. |
| [switchbrew/libnx](https://github.com/switchbrew/libnx) | 1.5k | C | Biblioteca oficial da comunidade para homebrew de Nintendo Switch. |
| [gbadev-org/awesome-gbadev](https://github.com/gbadev-org/awesome-gbadev) | 1.4k |  | Lista curada de recursos de desenvolvimento p/ Game Boy Advance. |
| [ps2dev/ps2sdk](https://github.com/ps2dev/ps2sdk) | 1.3k | C | SDK homebrew p/ PlayStation 2. |
| [drhelius/Gearboy](https://github.com/drhelius/Gearboy) | 1.2k | C++ | Emulador de Game Boy/Color com debugger, útil para testar e depurar homebrew. |
| [pspdev/pspsdk](https://github.com/pspdev/pspsdk) | 1.2k | C | SDK homebrew p/ PSP. |
| [aappleby/metroboy](https://github.com/aappleby/metroboy) | 1.2k | C++ | Simuladores e ferramentas em nível de porta lógica do Game Boy original. |
| [Lameguy64/PSn00bSDK](https://github.com/Lameguy64/PSn00bSDK) | 1.2k | C | SDK open-source p/ PlayStation 1: 3D, CD, controle, memory card. |
| [alekmaul/pvsneslib](https://github.com/alekmaul/pvsneslib) | 1.1k | C | Kit de desenvolvimento aberto p/ criar jogo de SNES em C. |
| [arianrhodsandlot/nostalgist](https://github.com/arianrhodsandlot/nostalgist) | 991 | TypeScript | Biblioteca JS p/ rodar emuladores retrô no navegador; testar/publicar homebrew na web. |
| [devkitPro/libctru](https://github.com/devkitPro/libctru) | 980 | C | Biblioteca oficial de homebrew para Nintendo 3DS (devkitPro). |
| [Gigoteur/UnicornConsole](https://github.com/Gigoteur/UnicornConsole) | 899 | Lua | Console de fantasia p/ criar jogo retrô rápido em Rust/Python/Lua/Wasm. |
| [jtothebell/fake-08](https://github.com/jtothebell/fake-08) | 895 | C++ | Player de PICO-8 para homebrew de console; rodar cartucho fantasy console em hardware retrô. |
| [JohnEarnest/Octo](https://github.com/JohnEarnest/Octo) | 880 | JavaScript | IDE de CHIP-8 p/ criar e testar jogo retrô minimalista. |
| [gbdev/pandocs](https://github.com/gbdev/pandocs) | 813 | Markdown | Referência técnica completa do Game Boy p/ programar homebrew. |
| [Zal0/ZGB](https://github.com/Zal0/ZGB) | 796 | C++ | Engine de Game Boy/Color com sprites, mapas e som prontos. |
| [jonathanpeppers/dotnes](https://github.com/jonathanpeppers/dotnes) | 779 | C# | .NET para o NES: escrever jogo de Nintendinho em C#. |
| [h4570/tyra](https://github.com/h4570/tyra) | 717 | C++ | Engine de jogo para PlayStation 2; criar homebrew que roda no PS2/emulador. |
| [libretro/ludo](https://github.com/libretro/ludo) | 709 | Go | Frontend libretro em Go; referência para montar player retrô com cores de emulação e shaders. |
| [andwn/cave-story-md](https://github.com/andwn/cave-story-md) | 674 | C | Port homebrew de Cave Story p/ Mega Drive; exemplo real de código do console. |
| [KallistiOS/KallistiOS](https://github.com/KallistiOS/KallistiOS) | 663 | C | SDK homebrew/pseudo-OS p/ desenvolver jogo de Sega Dreamcast. |
| [devkitPro/3ds-examples](https://github.com/devkitPro/3ds-examples) | 629 | C | Exemplos oficiais de Nintendo 3DS com devkitARM, libctru, citro3d e citro2d. |
| [XboxDev/nxdk](https://github.com/XboxDev/nxdk) | 612 | C | SDK open-source multiplataforma para desenvolver para o Xbox original. |
| [FreeMyXe/FreeMyXe](https://github.com/FreeMyXe/FreeMyXe) | 594 | C | Patches que desbloqueiam Xbox 360 p/ rodar homebrew. |
| [command-tab/awesome-n64-development](https://github.com/command-tab/awesome-n64-development) | 592 | Python | Lista curada de desenvolvimento Nintendo 64: toolchains, docs, emuladores e exemplos. |
| [DC-SWAT/DreamShell](https://github.com/DC-SWAT/DreamShell) | 572 | C | Sistema operacional homebrew p/ Sega Dreamcast e NAOMI. |
| [Rangi42/tilemap-studio](https://github.com/Rangi42/tilemap-studio) | 544 | C++ | Editor de tilemap para projetos Game Boy, Color, Advance, DS e SNES. |
| [devkitPro/libnds](https://github.com/devkitPro/libnds) | 536 | C | Biblioteca homebrew p/ Nintendo DS. |
| [mikeakohn/java_grinder](https://github.com/mikeakohn/java_grinder) | 532 | C++ | Compila bytecode Java p/ CPUs nativas antigas; caminho p/ homebrew retrô. |
| [agbrs/agb](https://github.com/agbrs/agb) | 508 | Rust | Biblioteca p/ escrever jogos de Game Boy Advance em Rust. |
| [AntonioND/ucity](https://github.com/AntonioND/ucity) | 492 | Assembly | City builder open-source de Game Boy Color p/ estudar jogo de gestão em hardware limitado. |
| [markmoxon/elite-source-code-commodore-64](https://github.com/markmoxon/elite-source-code-commodore-64) | 482 | Assembly | Código-fonte documentado do Elite no Commodore 64; estudar 3D vetorial e mundo procedural em 8 bits. |
| [devkitPro/libogc](https://github.com/devkitPro/libogc) | 482 | C | Biblioteca homebrew p/ GameCube e Wii. |
| [libretro/libretro-super](https://github.com/libretro/libretro-super) | 477 | Shell | Build dos cores libretro (emuladores) p/ vários sistemas. |
| [afska/gba-remote-play](https://github.com/afska/gba-remote-play) | 469 | C | Stream de jogos do Raspberry Pi p/ o GBA via cabo link; truque de hardware p/ estudar. |
| [tfdsoft/famidash](https://github.com/tfdsoft/famidash) | 412 | Assembly | Geometry Dash para NES; exemplo de homebrew de ação/rítmo rodando no hardware 8 bits. |
| [dansanderson/picotool](https://github.com/dansanderson/picotool) | 408 | Python | Ferramentas Python p/ manipular arquivos de jogo do PICO-8. |
| [JeffRuLz/Celeste-Classic-GBA](https://github.com/JeffRuLz/Celeste-Classic-GBA) | 405 | C | Celeste Classic portado p/ Game Boy Advance; exemplo real de homebrew GBA. |
| [ArtemioUrbina/240pTestSuite](https://github.com/ArtemioUrbina/240pTestSuite) | 377 | C | Suíte homebrew de testes de vídeo 240p p/ vários consoles antigos. |
| [BinBashBanana/webretro](https://github.com/BinBashBanana/webretro) | 369 | GLSL | RetroArch no navegador; referência de frontend libretro web com shaders retrô. |
| [spicyjpeg/ps1-bare-metal](https://github.com/spicyjpeg/ps1-bare-metal) | 366 | C | Exemplos PS1 bare-metal p/ aprender o hardware. |
| [drojaazu/megadev](https://github.com/drojaazu/megadev) | 346 | C | Framework de desenvolvimento Sega Mega CD em C e assembly 68k. |
| [devkitPro/citro3d](https://github.com/devkitPro/citro3d) | 339 | C | Biblioteca GPU PICA200 p/ homebrew de Nintendo 3DS. |
| [SquirrelJME/SquirrelJME](https://github.com/SquirrelJME/SquirrelJME) | 337 | Java | VM Java ME 8 p/ dispositivos embarcados; jogos estilo celular antigo. |
| [SimonLarsen/tobutobugirl](https://github.com/SimonLarsen/tobutobugirl) | 308 | C | Platformer homebrew de Game Boy completo p/ estudar criação p/ o console. |
| [MLXXXp/Arduboy2](https://github.com/MLXXXp/Arduboy2) | 308 | C++ | Biblioteca p/ Arduboy (console portátil Arduino). |
| [OffBroadway/cubeboot](https://github.com/OffBroadway/cubeboot) | 306 | C | Componentes de IPL/boot do GameCube para FlippyDrive; base de homebrew no console. |
| [Jakz/retro8](https://github.com/Jakz/retro8) | 299 | C++ | Implementação do PICO-8 com backends SDL e RetroArch. |
| [gyrovorbis/sh4zam](https://github.com/gyrovorbis/sh4zam) | 286 | C | Biblioteca matemática rápida p/ CPU SH4 do Dreamcast e outros alvos. |
| [KarolS/millfork](https://github.com/KarolS/millfork) | 281 | Scala | Linguagem p/ micros e consoles 6502/Z80 (C64, NES e afins). |
| [vitasdk/vdpm](https://github.com/vitasdk/vdpm) | 278 | Shell | SDK homebrew p/ PS Vita. |
| [RetroAchievements/RALibretro](https://github.com/RetroAchievements/RALibretro) | 276 | C++ | Multi-emulador libretro p/ desenvolver conquistas retrô. |
| [drhelius/Geargrafx](https://github.com/drhelius/Geargrafx) | 270 | C++ | Emulador e debugger de PC Engine/TurboGrafx p/ desenvolver homebrew. |
| [emmanuel-marty/lzsa](https://github.com/emmanuel-marty/lzsa) | 265 | C | Compressor eficiente com descompressão rápida em micros de 8 bits; caber jogo em ROM pequena. |
| [dasm-assembler/dasm](https://github.com/dasm-assembler/dasm) | 265 | C | Assembler p/ Atari 2600/6502. |
| [bazz1tv/snestracker](https://github.com/bazz1tv/snestracker) | 250 | C++ | Software de música p/ Super Nintendo/Super Famicom. |
| [paladin-t/b8](https://github.com/paladin-t/b8) | 249 |  | BASIC8, fantasy computer/console para criar jogo retrô em BASIC. |
| [Javanaise/mrboom-libretro](https://github.com/Javanaise/mrboom-libretro) | 233 | C | Clone de Bomberman para até 8 jogadores em RetroArch/libretro; exemplo de jogo libretro. |
| [devkitPro/libgba](https://github.com/devkitPro/libgba) | 227 | C | Biblioteca oficial homebrew p/ Game Boy Advance (devkitARM). |
| [drpaneas/libgodc](https://github.com/drpaneas/libgodc) | 226 | C | Runtime Go para Dreamcast com gccgo e KOS; programar homebrew de Dreamcast em Go. |
| [devkitPro/citro2d](https://github.com/devkitPro/citro2d) | 219 | C | Desenho 2D na GPU do Nintendo 3DS p/ homebrew. |
| [gyrovorbis/libgimbal](https://github.com/gyrovorbis/libgimbal) | 218 | C | Biblioteca C17 multiplataforma mirando Dreamcast, GameCube, PSP, Vita, PC, mobile e WASM. |
| [andwn/marsdev](https://github.com/andwn/marsdev) | 214 | Makefile | Toolchain multiplataforma p/ desenvolver p/ Mega Drive/32X. |
| [irmen/prog8](https://github.com/irmen/prog8) | 204 | Kotlin | Linguagem e compilador de alto nível p/ máquinas 6502 como C64 e Commander X16. |
| [libretro/libretro-lutro](https://github.com/libretro/libretro-lutro) | 199 | C | Framework Lua para libretro seguindo a API do LÖVE; jogo retrô que roda em frontend libretro. |
| [aoineko-fr/MSXgl](https://github.com/aoineko-fr/MSXgl) | 194 | C | Biblioteca C p/ criar jogo de MSX. |
| [Konamiman/MSX2-Technical-Handbook](https://github.com/Konamiman/MSX2-Technical-Handbook) | 192 |  | Manual técnico oficial do MSX2 em markdown p/ homebrew. |
| [gamercade-io/gamercade_console](https://github.com/gamercade-io/gamercade_console) | 187 | Rust | Console fantasia neo-retrô: jogos WASM com multiplayer em rede. |
| [thisismypassport/shrinko8](https://github.com/thisismypassport/shrinko8) | 181 | Lua | Ferramentas p/ carts PICO-8/Picotron: minificar, lint e converter formato. |
| [rust-console/cargo-n64](https://github.com/rust-console/cargo-n64) | 169 | Rust | Ferramenta p/ fazer jogo de Nintendo 64 em Rust. |
| [EdouardBERGE/rasm](https://github.com/EdouardBERGE/rasm) | 169 | C | Assembler Z80 rápido p/ homebrew de MSX, ZX Spectrum e afins. |
| [ricardoquesada/regenerator2000](https://github.com/ricardoquesada/regenerator2000) | 166 | Rust | Desassemblador interativo da CPU 6502 focado em Commodore 8-bit, com debugger VICE. |
| [emmachase/Riko4](https://github.com/emmachase/Riko4) | 164 | Lua | Fantasy console para desenvolvimento de jogo pixel art com limites retrô. |
| [seleb/PICO-8-Token-Optimizations](https://github.com/seleb/PICO-8-Token-Optimizations) | 160 |  | Técnicas para economizar tokens no PICO-8 e caber mais jogo no limite do fantasy console. |
| [agn453/HI-TECH-Z80-C](https://github.com/agn453/HI-TECH-Z80-C) | 160 | C | Compilador C p/ Z80/CP-M, base p/ homebrew de MSX e micros 8-bit. |
| [dreamsdk/dreamsdk](https://github.com/dreamsdk/dreamsdk) | 159 | Python | Ambiente pronto p/ desenvolvimento Dreamcast no Windows. |
| [batari-Basic/batari-Basic](https://github.com/batari-Basic/batari-Basic) | 143 | C | Basic p/ Atari 2600: jogo nativo sem assembly puro. |
| [clbr/neslib](https://github.com/clbr/neslib) | 138 | C | Biblioteca C p/ NES (fundo, sprite, som) usada em homebrew. |
| [Scottcjn/legend-of-elya-n64](https://github.com/Scottcjn/legend-of-elya-n64) | 137 | C | Jogo homebrew de N64 com libdragon; exemplo de desenvolvimento nativo. |
| [rhargreaves/mega-drive-midi-interface](https://github.com/rhargreaves/mega-drive-midi-interface) | 135 | C | Controla os chips de som YM2612 e PSG do Mega Drive via MIDI. |
| [afska/piugba](https://github.com/afska/piugba) | 132 | C | Simulador de Pump It Up rodando no GBA; exemplo de jogo de ritmo homebrew. |
| [ArthurReboulSalze/RetroRecomp](https://github.com/ArthurReboulSalze/RetroRecomp) | 131 | Python | Recompilador estático de 33 máquinas retrô com netplay rollback; portar dump próprio para PC. |
| [gseidler/The-MSX-Red-Book](https://github.com/gseidler/The-MSX-Red-Book) | 128 | Assembly | The MSX Red Book em Markdown: referência técnica p/ programar MSX. |
| [laqieer/opencartgba](https://github.com/laqieer/opencartgba) | 123 | VHDL | Flashcard open-source de GBA p/ testar jogo homebrew no aparelho real. |
| [emmanuel-marty/apultra](https://github.com/emmanuel-marty/apultra) | 122 | C | Compressor apLib p/ caber mais jogo em ROM de console antigo. |
| [JohnEarnest/c-octo](https://github.com/JohnEarnest/c-octo) | 121 | Assembly | IDE do CHIP-8 (Octo) reescrita em C p/ criar jogo retrô minimalista. |
| [movAX13h/P8Coder](https://github.com/movAX13h/P8Coder) | 111 | C# | Ferramenta p/ programar cartucho PICO-8 com editor externo. |
| [Kannagi/LMP3D](https://github.com/Kannagi/LMP3D) | 109 | C | Biblioteca 3D multiplataforma p/ PS2, Dreamcast, GameCube, Wii e PSP. |
| [emmanuel-marty/salvador](https://github.com/emmanuel-marty/salvador) | 107 | C | Compressor ZX0 p/ reduzir asset e caber em ROM/homebrew retrô. |
| [jonthysell/SegaController](https://github.com/jonthysell/SegaController) | 106 | C++ | Biblioteca Arduino para ler controles de Mega Drive e Master System. |
| [paladin-t/gbb](https://github.com/paladin-t/gbb) | 104 | C++ | Fantasy console que gera ROM compatível com Game Boy. |
| [bbbbbr/gimp-rom-bin](https://github.com/bbbbbr/gimp-rom-bin) | 103 | C | Plugin do GIMP p/ ler e gravar tiles/sprites de ROM de SNES, NES, GB, GBA e Mega Drive. |
| [AerialX/PSL1GHT](https://github.com/AerialX/PSL1GHT) | 58 | C | SDK open-source p/ PlayStation 3 homebrew. |

### Personagens e animação 3D (25)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [vrm-c/UniVRM](https://github.com/vrm-c/UniVRM) | 3.5k | C# | Implementação do formato VRM (avatar 3D) para Unity; importar personagem estilo VTuber/anime. |
| [jeeliz/jeelizFaceFilter](https://github.com/jeeliz/jeelizFaceFilter) | 3k | JavaScript | Detecção e tracking de rosto em tempo real no navegador; jogo controlado por expressão facial e filtro AR. |
| [shinshin86/mesh-avatar-studio](https://github.com/shinshin86/mesh-avatar-studio) | 2.7k | TypeScript | Transforma uma ilustração em avatar 2D animado por malha, com editor local; personagem 2D articulado a partir de desenho. |
| [pixiv/three-vrm](https://github.com/pixiv/three-vrm) | 2.4k | TypeScript | Avatar VRM (VTuber) rodando no Three.js com expressões e ossos. |
| [ButzYung/SystemAnimatorOnline](https://github.com/ButzYung/SystemAnimatorOnline) | 2.1k | JavaScript | Motion capture por webcam e XR no navegador. |
| [livliv-dev/player](https://github.com/livliv-dev/player) | 1.8k | TypeScript | Player de personagem 2.5D web com lip sync e rastreio facial por webcam. |
| [saturday06/VRM-Addon-for-Blender](https://github.com/saturday06/VRM-Addon-for-Blender) | 1.8k | Python | Importar/exportar VRM no Blender. |
| [met4citizen/TalkingHead](https://github.com/met4citizen/TalkingHead) | 1.8k | JavaScript | Cabeça 3D falante com lip-sync p/ NPC/avatar web. |
| [hecomi/uLipSync](https://github.com/hecomi/uLipSync) | 1.7k | C# | Lip-sync para Unity baseado em MFCC; boca do personagem acompanha a voz do diálogo. |
| [jofizcd/Soul-of-Waifu](https://github.com/jofizcd/Soul-of-Waifu) | 1.5k | TypeScript | Companion 3D com IA; referência de personagem interativo. |
| [guansss/pixi-live2d-display](https://github.com/guansss/pixi-live2d-display) | 1.5k | TypeScript | Plugin PixiJS para exibir modelo Live2D; personagem 2D animado em visual novel/jogo web. |
| [uezo/ChatdollKit](https://github.com/uezo/ChatdollKit) | 1.3k | C# | Transforma modelo 3D em chatbot conversável; NPC 3D que fala com o jogador. |
| [TimoBolkart/voca](https://github.com/TimoBolkart/voca) | 1.3k | Python | Sintetizar animação facial 3D a partir de fala; lip sync de personagem. |
| [EvelynFan/FaceFormer](https://github.com/EvelynFan/FaceFormer) | 916 | Python | Animação facial 3D dirigida por fala (CVPR 2022); lip-sync e expressão de personagem a partir de áudio. |
| [sh-akira/VirtualMotionCapture](https://github.com/sh-akira/VirtualMotionCapture) | 831 | C# | Controle de modelo/avatar durante jogo VR; motion capture para personagem virtual. |
| [TimoBolkart/FLAME-Universe](https://github.com/TimoBolkart/FLAME-Universe) | 728 |  | Recursos do modelo de cabeça 3D FLAME; gerar e animar rosto de personagem a partir de parâmetro. |
| [pengx17/live2d-forge](https://github.com/pengx17/live2d-forge) | 611 | JavaScript | Pipeline de uma imagem para personagem Live2D animável com palco WebGPU; avatar 2D vivo para jogo/visual novel. |
| [sketchpunklabs/ossos](https://github.com/sketchpunklabs/ossos) | 511 | TypeScript | Sistema web de animação de personagem; rig/animação no navegador. |
| [V-Sekai/godot-vrm](https://github.com/V-Sekai/godot-vrm) | 493 | GDScript | Importador/exportador de avatar VRM com shader MToon para Godot; personagem anime dentro do Godot. |
| [gpsnmeajp/EasyVirtualMotionCaptureForUnity](https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity) | 452 | C# | Receber motion capture virtual (VMC) e aplicar no personagem dentro da Unity. |
| [M3-org/CharacterStudio](https://github.com/M3-org/CharacterStudio) | 409 | JavaScript | Plataforma web open-source de criação de avatar VRM customizado. |
| [Kirakun0328/text-to-vrma](https://github.com/Kirakun0328/text-to-vrma) | 235 | JavaScript | Gera animação de avatar VRM a partir de texto (text-to-motion); movimento de personagem sem captura. |
| [Kariaro/VRigUnity](https://github.com/Kariaro/VRigUnity) | 227 | C# | Rastreamento de mãos para avatar VRM no Unity usando MediaPipe. |
| [tattn/VRMKit](https://github.com/tattn/VRMKit) | 207 | Swift | Loader e renderizador VRM em Swift; avatar 3D em app Apple. |
| [Mesh2Motion/mesh2motion-app](https://github.com/Mesh2Motion/mesh2motion-app) | 4.0k | TypeScript | Mixamo aberto no navegador sem conta: encaixa esqueleto (humano/animal) e exporta GLB animado; ver ferramentas/repos-3d-do-reel.md. |

### Terreno, mundo e ambiente (39)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view) | 69.8k | JavaScript | Globo 3D fotorrealista no navegador; referência para jogo de mapa/mundo aberto em escala planetária. |
| [openlayers/openlayers](https://github.com/openlayers/openlayers) | 12.7k | JavaScript | Mapas web completos (tiles, vetor, projeções). |
| [mapbox/mapbox-gl-js](https://github.com/mapbox/mapbox-gl-js) | 12.5k | TypeScript | Mapas interativos WebGL com tiles vetoriais no navegador; base para jogo que usa mapa do mundo real. |
| [Turfjs/turf](https://github.com/Turfjs/turf) | 10.6k | TypeScript | Análise geoespacial JS (distância, polígono, grade) p/ jogo de mapa. |
| [visgl/react-map-gl](https://github.com/visgl/react-map-gl) | 8.5k | TypeScript | Wrapper React para Mapbox GL; base para jogo que usa mapa real como cenário. |
| [s-macke/VoxelSpace](https://github.com/s-macke/VoxelSpace) | 6.9k | C | Algoritmo clássico de render de terreno voxel estilo Comanche em poucas linhas; base p/ voo sobre paisagem simples. |
| [shuding/cobe](https://github.com/shuding/cobe) | 6.1k | TypeScript | Globo WebGL de só 5KB; tela de seleção de região/mapa-múndi leve para jogo web. |
| [vasturiano/globe.gl](https://github.com/vasturiano/globe.gl) | 3.3k | HTML | Globo 3D interativo pronto (pontos, arcos, calor). |
| [BlueMap-Minecraft/BlueMap](https://github.com/BlueMap-Minecraft/BlueMap) | 2.9k | Java | Gera modelos 3D de mundos Minecraft e exibe em visualizador web; referência de mapa/mundo voxel. |
| [cartesiancs/map3d](https://github.com/cartesiancs/map3d) | 2.7k | TypeScript | Gera mapa 3D de cidade com prédios e ruas em react-three-fiber; cenário urbano a partir de dados reais. |
| [CesiumGS/3d-tiles](https://github.com/CesiumGS/3d-tiles) | 2.7k | Batchfile | Especificação 3D Tiles para streaming de cenários geoespaciais enormes; mundo/cidade gigante carregando por partes. |
| [tangrams/tangram](https://github.com/tangrams/tangram) | 2.3k | JavaScript | Engine WebGL de renderização de mapas para cartografia criativa; mundo baseado em mapa real. |
| [VoxelPlugin/VoxelPluginFreeLegacy](https://github.com/VoxelPlugin/VoxelPluginFreeLegacy) | 1.8k | C++ | Plugin voxel legado para Unreal: terreno voxel editável dentro da Unreal Engine. |
| [scallyw4g/bonsai](https://github.com/scallyw4g/bonsai) | 1.5k | C | Engine voxel procedural em C: geração e render de mundo voxel para estudar por dentro. |
| [w3reality/three-geo](https://github.com/w3reality/three-geo) | 1.4k | JavaScript | Visualização geográfica 3D com Three.js; terreno e mapa do mundo real. |
| [SebLague/Procedural-Landmass-Generation](https://github.com/SebLague/Procedural-Landmass-Generation) | 1.3k | C# | Geração procedural de terreno/mapa em Unity, série completa. |
| [IceCreamYou/THREE.Terrain](https://github.com/IceCreamYou/THREE.Terrain) | 940 | JavaScript | Terreno procedural p/ Three.js (heightmap, textura por altura). |
| [tordanik/OSM2World](https://github.com/tordanik/OSM2World) | 907 | Java | Converte dados do OpenStreetMap em modelo 3D do mundo; gerar cidade/cenário a partir de mapa real. |
| [radiatoryang/hedera](https://github.com/radiatoryang/hedera) | 815 | C# | Pinta hera 3D no editor da Unity com crescimento procedural; vegetação trepadeira em parede e ruína. |
| [hyqzz/Solar-Wanderer](https://github.com/hyqzz/Solar-Wanderer) | 800 | JavaScript | Explorador do sistema solar em tempo real no navegador com Three.js; referência de mundo/escala espacial. |
| [ZyFou/ProceduralTerrains](https://github.com/ZyFou/ProceduralTerrains) | 779 | JavaScript | Terreno infinito/planeta com nuvem volumétrica em Three.js. |
| [fenomas/noa](https://github.com/fenomas/noa) | 695 | JavaScript | Engine voxel experimental em JavaScript: mundo voxel no navegador para estudar chunk, meshing e colisão. |
| [Eldemarkki/Marching-Cubes-Terrain](https://github.com/Eldemarkki/Marching-Cubes-Terrain) | 601 | C# | Terreno marching cubes em Unity com Job System e Burst; caverna/mundo voxel escavável. |
| [bw2012/UE4VoxelTerrain](https://github.com/bw2012/UE4VoxelTerrain) | 592 | C++ | Exemplo de terreno voxel suave (marching cubes) na Unreal 4: caverna e montanha editável. |
| [matsuoka-601/WebGPU-Ocean](https://github.com/matsuoka-601/WebGPU-Ocean) | 581 | TypeScript | Simulação de fluido/oceano 3D em tempo real em WebGPU; água para cenário. |
| [alexanderperrin/threejs-ballooning](https://github.com/alexanderperrin/threejs-ballooning) | 560 | JavaScript | Pesquisa com Three.js: terreno procedural, merge de geometria e sombra. |
| [Scrawk/Marching-Cubes](https://github.com/Scrawk/Marching-Cubes) | 522 | C# | Marching cubes no Unity: gerar terreno/malha a partir de campo de densidade (voxel suave). |
| [karimnaaji/vectiler](https://github.com/karimnaaji/vectiler) | 505 | C++ | Gera tiles vetoriais, terreno e modelo 3D de cidade a partir de mapa. |
| [Geodan/pg2b3dm](https://github.com/Geodan/pg2b3dm) | 501 | C# | Cria 3D Tiles a partir de geometria PostGIS; cidade real virando cenário 3D em streaming. |
| [theSoenke/ProceduralTerrain](https://github.com/theSoenke/ProceduralTerrain) | 394 | C# | Geração procedural de terreno voxel em Unity. |
| [Erkaman/wireframe-world](https://github.com/Erkaman/wireframe-world) | 364 | JavaScript | Mundo wireframe infinito em WebGL; referência de terreno procedural sem fim e estética retrô. |
| [Game4all/vx_bevy](https://github.com/Game4all/vx_bevy) | 331 | Rust | Protótipo de engine voxel em Bevy para experimentar terreno e geração voxel. |
| [Token-Gremlin/natural-disasters](https://github.com/Token-Gremlin/natural-disasters) | 317 | JavaScript | Simulação procedural de oceano e clima extremo no navegador (ondas FFT, nuvem volumétrica, furacão) em Three.js/GLSL. |
| [dengxiaoning/cesium_dev_kit](https://github.com/dengxiaoning/cesium_dev_kit) | 273 | TypeScript | Kit Cesium para GIS 3D: terreno, materiais, clima e integração com Three.js; mundo em mapa real. |
| [cyanfish-x/tellux](https://github.com/cyanfish-x/tellux) | 224 | TypeScript | Engine 3D de Terra em Three.js: terreno, 3D Tiles, atmosfera e nuvens para mundo aberto. |
| [raguilar011095/planet_heightmap_generation](https://github.com/raguilar011095/planet_heightmap_generation) | 173 | JavaScript | Estúdio web de geração de planeta: tectônica, clima e heightmap. |
| [maxliebscher/WeedsJS](https://github.com/maxliebscher/WeedsJS) | 161 | JavaScript | Grama, plantação e flores procedurais para Three.js/WebGPU; vegetação de cenário. |
| [TokisanGames/Terrain3D](https://github.com/TokisanGames/Terrain3D) | 5.8k | C++ | Terreno editável grande no Godot 4 (esculpir, pintar, plantar, clipmap/LOD); só Godot, ver ferramentas/repos-3d-do-reel.md. |
| [Zylann/godot_voxel](https://github.com/Zylann/godot_voxel) | 4.6k | C++ | Voxel Tools: mundo voxel cavável/destrutível no Godot 4 (bloco ou suave, caverna e túnel); só Godot, ver ferramentas/repos-3d-do-reel.md. |

### Narrativa e diálogo (33)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [renpy/renpy](https://github.com/renpy/renpy) | 7.2k | Ren'Py | Engine de visual novel mais usada; exporta p/ web. |
| [dialogic-godot/dialogic](https://github.com/dialogic-godot/dialogic) | 6.3k | GDScript | Plugin do Godot para diálogos, visual novels e RPGs, com gerenciamento de personagens. |
| [inkle/ink](https://github.com/inkle/ink) | 5.2k | C# | Linguagem de narrativa interativa (80 Days); diálogo ramificado profissional. |
| [OpenWebGAL/WebGAL](https://github.com/OpenWebGAL/WebGAL) | 4.1k | TypeScript | Engine de visual novel para navegador; história ramificada rodando direto na web. |
| [klembot/twinejs](https://github.com/klembot/twinejs) | 3k | TypeScript | Criar ficção interativa/história ramificada no navegador. |
| [YarnSpinnerTool/YarnSpinner](https://github.com/YarnSpinnerTool/YarnSpinner) | 2.9k | C# | Diálogo estilo roteiro p/ jogo (Night in the Woods). |
| [mhgolkar/Arrow](https://github.com/mhgolkar/Arrow) | 1.4k | GDScript | Ferramenta de design narrativo para estruturar história e diálogo de jogo. |
| [Monogatari/Monogatari](https://github.com/Monogatari/Monogatari) | 903 | TypeScript | Engine de visual novel web. |
| [YarnSpinnerTool/YarnSpinner-Unity](https://github.com/YarnSpinnerTool/YarnSpinner-Unity) | 863 | C# | Yarn Spinner no Unity p/ diálogo de NPC. |
| [RimoChan/Librian](https://github.com/RimoChan/Librian) | 789 | Python | Engine Python de visual novel/galgame com script simples. |
| [inkle/ink-unity-integration](https://github.com/inkle/ink-unity-integration) | 733 | C# | Ink integrado ao Unity p/ diálogo profissional. |
| [Lunatic-Works/Nova](https://github.com/Lunatic-Works/Nova) | 725 | C# | Framework de visual novel e aventura de texto para Unity, pensado para programador. |
| [Kirilllive/tuesday-js](https://github.com/Kirilllive/tuesday-js) | 713 | HTML | Editor e engine de visual novel no navegador, sem dependências. |
| [OpenWebGAL/WebGAL_Terre](https://github.com/OpenWebGAL/WebGAL_Terre) | 671 | TypeScript | Editor de visual novel/galgame; montar história ramificada com cena, personagem e diálogo. |
| [dfabulich/choicescript](https://github.com/dfabulich/choicescript) | 464 | JavaScript | Engine de história ramificada estilo Choice of Games. |
| [okaybenji/text-engine](https://github.com/okaybenji/text-engine) | 377 | JavaScript | Engine de aventura de texto no navegador, com jogo de exemplo. |
| [YunYouJun/advjs](https://github.com/YunYouJun/advjs) | 333 | TypeScript | Engine web de aventura de texto/visual novel em TypeScript para rodar no navegador. |
| [Sisyphe42/ReignsAgent](https://github.com/Sisyphe42/ReignsAgent) | 289 | JavaScript | Ferramentas para criar e jogar narrativa de cartas com escolha binária estilo Reigns. |
| [rakugoteam/Rakugo-Dialogue-System](https://github.com/rakugoteam/Rakugo-Dialogue-System) | 282 | GDScript | Sistema de diálogo e narrativa para Godot inspirado no Ren'Py, para visual novel e point-and-click. |
| [Uni-Gal/Ayaka](https://github.com/Uni-Gal/Ayaka) | 244 | Rust | Engine de visual novel escrita em Rust: VN nativa leve fora do navegador. |
| [novelrt/NovelRT](https://github.com/novelrt/NovelRT) | 219 | C++ | Engine 2D multiplataforma em C++ com toolset forte para visual novel. |
| [johanberntsson/PunyInform](https://github.com/johanberntsson/PunyInform) | 205 | C | Biblioteca compacta para aventura de texto na Z-machine, do retrô ao moderno. |
| [emptygamer/flower](https://github.com/emptygamer/flower) | 179 | C# | Sistema de diálogo para Unity com formato de palavras-chave estilo KrKr. |
| [DRincs-Productions/pixi-vn](https://github.com/DRincs-Productions/pixi-vn) | 165 | TypeScript | Criar visual novel multiplataforma com PixiJS e o framework JS que quiser. |
| [jcubic/gaiman](https://github.com/jcubic/gaiman) | 144 | JavaScript | Engine e linguagem de jogo baseado em texto em JavaScript: aventura textual no navegador. |
| [johanberntsson/ozmoo](https://github.com/johanberntsson/ozmoo) | 143 | Assembly | Interpretador Z-machine para computadores retrô; rodar aventura de texto clássica. |
| [bbuck/dragon-mud](https://github.com/bbuck/dragon-mud) | 124 | Go | Engine de jogo de texto/MUD em Go com scripting Lua. |
| [benpollarduk/NetAF](https://github.com/benpollarduk/NetAF) | 91 | C# | Biblioteca .NET leve para construir aventuras de texto. |
| [McFunkypants/CYOAwesome](https://github.com/McFunkypants/CYOAwesome) | 45 | JavaScript | Engine HTML5 simples de adventure de texto / escolha sua aventura. |
| [invicticide/fractive](https://github.com/invicticide/fractive) | 39 | TypeScript | Ferramenta de ficção interativa em Markdown para escrever história ramificada. |
| [btimofeev/instead-launcher-android](https://github.com/btimofeev/instead-launcher-android) | 35 | Kotlin | Engine de ficção interativa INSTEAD portada para Android: aventura de texto no celular. |
| [MattFiler/TextAdventureToolkit](https://github.com/MattFiler/TextAdventureToolkit) | 28 | C# | Toolkit p/ adventure de texto narrativo sem programar, focado no designer. |
| [PPKFS/yaifl](https://github.com/PPKFS/yaifl) | 22 | Haskell | Biblioteca de ficção interativa/aventura de texto em Haskell inspirada no Inform 7. |

### Frontend e frameworks web (296)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [react/react](https://github.com/react/react) | 251.5k | JavaScript | Biblioteca base para interfaces web e nativas. |
| [twbs/bootstrap](https://github.com/twbs/bootstrap) | 175.2k | JavaScript | Framework CSS/JS responsivo clássico para sites e painéis. |
| [d3/d3](https://github.com/d3/d3) | 114.2k | Shell | Visualização de dados com SVG, Canvas e HTML |
| [tailwindlabs/tailwindcss](https://github.com/tailwindlabs/tailwindcss) | 99.2k | TypeScript | CSS utilitário para montar interfaces rápido. |
| [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) | 91.6k | TypeScript | Gera fluxogramas e diagramas a partir de texto, como Markdown |
| [apache/echarts](https://github.com/apache/echarts) | 68k | TypeScript | Biblioteca poderosa de gráficos interativos e visualização de dados no navegador. |
| [webpack/webpack](https://github.com/webpack/webpack) | 66k | JavaScript | Empacotador clássico de módulos JavaScript. |
| [withastro/astro](https://github.com/withastro/astro) | 64.8k | TypeScript | Framework web focado em sites de conteúdo, rápido e com ilhas de interatividade |
| [reduxjs/redux](https://github.com/reduxjs/redux) | 61.4k | TypeScript | Gerenciamento de estado global previsível. |
| [nuxt/nuxt](https://github.com/nuxt/nuxt) | 61.1k | TypeScript | Framework full-stack Vue com SSR e rotas automáticas |
| [pmndrs/zustand](https://github.com/pmndrs/zustand) | 59.1k | TypeScript | Gerenciamento de estado leve e simples para React. |
| [remix-run/react-router](https://github.com/remix-run/react-router) | 56.7k | TypeScript | Roteamento declarativo padrão para aplicações React |
| [gatsbyjs/gatsby](https://github.com/gatsbyjs/gatsby) | 55.9k | JavaScript | Framework React para sites rápidos gerados estaticamente |
| [tldraw/tldraw](https://github.com/tldraw/tldraw) | 51.9k | TypeScript | SDK React para apps de canvas infinito, quadros e editores visuais. |
| [jekyll/jekyll](https://github.com/jekyll/jekyll) | 51.8k | Ruby | Gerador de site estático em Ruby, clássico do GitHub Pages |
| [jgthms/bulma](https://github.com/jgthms/bulma) | 50k | CSS | Framework CSS moderno baseado em Flexbox, sem JavaScript. |
| [bigskysoftware/htmx](https://github.com/bigskysoftware/htmx) | 49.7k | JavaScript | Interatividade no HTML sem framework JavaScript pesado |
| [microsoft/monaco-editor](https://github.com/microsoft/monaco-editor) | 47.1k | JavaScript | Editor de código do VS Code embutível no navegador |
| [react-hook-form/react-hook-form](https://github.com/react-hook-form/react-hook-form) | 45k | TypeScript | Formulários React com validação leve. |
| [meteor/meteor](https://github.com/meteor/meteor) | 44.8k | JavaScript | Plataforma JavaScript full-stack em tempo real |
| [nolimits4web/swiper](https://github.com/nolimits4web/swiper) | 41.9k | TypeScript | Slider/carrossel touch moderno com transições aceleradas por hardware. |
| [dcloudio/uni-app](https://github.com/dcloudio/uni-app) | 41.7k | JavaScript | Framework Vue para publicar em web, Android, iOS e mini-apps |
| [styled-components/styled-components](https://github.com/styled-components/styled-components) | 41k | TypeScript | Estilização CSS-in-JS expressiva para React e React Native |
| [videojs/video.js](https://github.com/videojs/video.js) | 40.3k | TypeScript | Player de vídeo open-source para HTML e React |
| [ueberdosis/tiptap](https://github.com/ueberdosis/tiptap) | 39.3k | TypeScript | Framework headless de editor de texto rico para a web |
| [preactjs/preact](https://github.com/preactjs/preact) | 39.1k | JavaScript | Alternativa leve ao React, com a mesma API moderna em poucos KB. |
| [refinedev/refine](https://github.com/refinedev/refine) | 36.2k | TypeScript | Framework React para painéis e ferramentas internas. |
| [airbnb/lottie-android](https://github.com/airbnb/lottie-android) | 35.8k | Java | Animações do After Effects leves em apps e web |
| [swc-project/swc](https://github.com/swc-project/swc) | 34.2k | Rust | Compilador/transpilador web rápido em Rust |
| [remix-run/remix](https://github.com/remix-run/remix) | 33.5k | TypeScript | Framework web full-stack React com foco em padrões da web |
| [ianstormtaylor/slate](https://github.com/ianstormtaylor/slate) | 31.8k | TypeScript | Framework customizável para editores de texto rico |
| [parallax/jsPDF](https://github.com/parallax/jsPDF) | 31.3k | JavaScript | Geração de PDF no cliente com JavaScript, útil para relatórios e recibos. |
| [statelyai/xstate](https://github.com/statelyai/xstate) | 30.7k | TypeScript | Máquinas de estado para lógica complexa de interface e jogo |
| [postcss/postcss](https://github.com/postcss/postcss) | 29k | TypeScript | Transformação de CSS com plugins em JS |
| [TanStack/table](https://github.com/TanStack/table) | 28.7k | TypeScript | Tabelas e grades de dados headless para React, Vue e Solid |
| [mobxjs/mobx](https://github.com/mobxjs/mobx) | 28.2k | TypeScript | Gerenciamento de estado reativo simples e escalável |
| [recharts/recharts](https://github.com/recharts/recharts) | 27.9k | TypeScript | Gráficos React sobre D3. |
| [quasarframework/quasar](https://github.com/quasarframework/quasar) | 27.2k | JavaScript | Framework Vue para web, mobile e desktop. |
| [bvaughn/react-virtualized](https://github.com/bvaughn/react-virtualized) | 27.1k | TypeScript | Renderização eficiente de listas e tabelas grandes em React |
| [marmelab/react-admin](https://github.com/marmelab/react-admin) | 27k | TypeScript | Framework frontend para painéis admin sobre APIs REST/GraphQL com React e Material Design. |
| [airbnb/lottie-ios](https://github.com/airbnb/lottie-ios) | 27k | Swift | Renderiza animações vetoriais do After Effects no iOS |
| [rollup/rollup](https://github.com/rollup/rollup) | 26.3k | JavaScript | Bundler de módulos ES para bibliotecas e apps |
| [reduxjs/react-redux](https://github.com/reduxjs/react-redux) | 23.4k | TypeScript | Bindings oficiais do Redux para React |
| [jlmakes/scrollreveal](https://github.com/jlmakes/scrollreveal) | 22.5k | JavaScript | Anima elementos ao rolar a página |
| [redux-saga/redux-saga](https://github.com/redux-saga/redux-saga) | 22.4k | JavaScript | Efeitos colaterais assíncronos no Redux. |
| [bevacqua/dragula](https://github.com/bevacqua/dragula) | 22.1k | JavaScript | Arrastar e soltar simples em JavaScript |
| [handsontable/handsontable](https://github.com/handsontable/handsontable) | 22.1k | TypeScript | Grade de dados tipo planilha para web. |
| [QwikDev/qwik](https://github.com/QwikDev/qwik) | 22.1k | TypeScript | Apps web que carregam instantaneamente, sem hidratação pesada |
| [lit/lit](https://github.com/lit/lit) | 21.9k | TypeScript | Biblioteca leve para web components rápidos |
| [airbnb/visx](https://github.com/airbnb/visx) | 21.1k | TypeScript | Componentes de visualização de dados para React baseados em D3. |
| [basecamp/trix](https://github.com/basecamp/trix) | 20k | JavaScript | Editor de texto rico simples para escrita do dia a dia |
| [reduxjs/reselect](https://github.com/reduxjs/reselect) | 19k | TypeScript | Seletores memoizados para Redux |
| [unocss/unocss](https://github.com/unocss/unocss) | 19k | TypeScript | Engine CSS atômica sob demanda, alternativa instantânea ao Tailwind. |
| [vuejs/vitepress](https://github.com/vuejs/vitepress) | 18.6k | TypeScript | Gerador de site estático rápido com Vite e Vue |
| [plotly/plotly.js](https://github.com/plotly/plotly.js) | 18.4k | JavaScript | Biblioteca de gráficos interativos para a web |
| [enyo/dropzone](https://github.com/enyo/dropzone) | 18.4k | JavaScript | Upload de arquivos com drag-and-drop, prévia de imagens e barra de progresso. |
| [wangeditor-team/wangEditor](https://github.com/wangeditor-team/wangEditor) | 18.3k | TypeScript | Editor de texto rico para web |
| [ffmpegwasm/ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) | 18k | C | FFmpeg rodando no navegador via WebAssembly |
| [darkroomengineering/lenis](https://github.com/darkroomengineering/lenis) | 17.9k | TypeScript | Rolagem suave de alta qualidade para sites com animações de scroll. |
| [reduxjs/redux-thunk](https://github.com/reduxjs/redux-thunk) | 17.6k | TypeScript | Middleware assíncrono oficial do Redux. |
| [udecode/plate](https://github.com/udecode/plate) | 16.7k | TypeScript | Editor de texto rico com shadcn/ui |
| [yabwe/medium-editor](https://github.com/yabwe/medium-editor) | 16.1k | JavaScript | Editor de texto rico WYSIWYG estilo Medium usando contenteditable. |
| [umijs/umi](https://github.com/umijs/umi) | 16.1k | TypeScript | Framework React com roteamento e build integrados |
| [pyecharts/pyecharts](https://github.com/pyecharts/pyecharts) | 15.8k | Python | Gráficos ECharts a partir de Python. |
| [TanStack/router](https://github.com/TanStack/router) | 15.5k | TypeScript | Roteador type-safe e framework full-stack para React |
| [vuejs/pinia](https://github.com/vuejs/pinia) | 14.8k | TypeScript | Store oficial e tipada do Vue. |
| [BuilderIO/mitosis](https://github.com/BuilderIO/mitosis) | 14.5k | TypeScript | Escreve componente uma vez e compila para vários frameworks |
| [reduxjs/redux-devtools](https://github.com/reduxjs/redux-devtools) | 14.4k | TypeScript | Depurar estado Redux com viagem no tempo e replay de ações |
| [fuma-nama/fumadocs](https://github.com/fuma-nama/fumadocs) | 13.9k | TypeScript | Framework de documentação em React. |
| [fkhadra/react-toastify](https://github.com/fkhadra/react-toastify) | 13.4k | TypeScript | Notificações toast fáceis em React |
| [PlasmoHQ/plasmo](https://github.com/PlasmoHQ/plasmo) | 13.4k | TypeScript | Framework para criar extensões de navegador com React |
| [taye/interact.js](https://github.com/taye/interact.js) | 13k | TypeScript | Arrastar, redimensionar e gestos multi-touch no navegador |
| [VerbalExpressions/JSVerbalExpressions](https://github.com/VerbalExpressions/JSVerbalExpressions) | 12.1k | JavaScript | Constrói expressões regulares legíveis em JavaScript |
| [vega/vega](https://github.com/vega/vega) | 12.1k | JavaScript | Gramática de visualização para gráficos e dashboards |
| [CodeSeven/toastr](https://github.com/CodeSeven/toastr) | 12.1k | JavaScript | Notificações toast simples em JavaScript |
| [wenzhixin/bootstrap-table](https://github.com/wenzhixin/bootstrap-table) | 11.8k | JavaScript | Tabela avançada integrável a vários frameworks CSS |
| [FormidableLabs/victory](https://github.com/FormidableLabs/victory) | 11.3k | HTML | Componentes React de visualização de dados. |
| [reduxjs/redux-toolkit](https://github.com/reduxjs/redux-toolkit) | 11.2k | TypeScript | Toolkit oficial e opinativo para desenvolvimento com Redux |
| [timolins/react-hot-toast](https://github.com/timolins/react-hot-toast) | 11k | TypeScript | Notificações toast bonitas e leves para React. |
| [ecomfe/vue-echarts](https://github.com/ecomfe/vue-echarts) | 10.8k | TypeScript | Componente Vue para os gráficos do Apache ECharts. |
| [jantimon/html-webpack-plugin](https://github.com/jantimon/html-webpack-plugin) | 10.7k | JavaScript | Gera HTML a partir dos bundles webpack. |
| [alexfoxy/lax.js](https://github.com/alexfoxy/lax.js) | 10.4k | JavaScript | Animações leves ligadas ao scroll |
| [i18next/react-i18next](https://github.com/i18next/react-i18next) | 10.1k | JavaScript | Tradução e internacionalização em React |
| [dellacmatt/WOW](https://github.com/dellacmatt/WOW) | 9.9k | JavaScript | Revelar elementos com animações CSS ao rolar a página |
| [Hopding/pdf-lib](https://github.com/Hopding/pdf-lib) | 8.7k | TypeScript | Cria e modifica PDFs em JavaScript |
| [i18next/i18next](https://github.com/i18next/i18next) | 8.7k | JavaScript | Internacionalização de sites e apps com arquivos de tradução |
| [davidjerleke/embla-carousel](https://github.com/davidjerleke/embla-carousel) | 8.6k | TypeScript | Carrossel leve com movimento fluido e ótima precisão de swipe. |
| [NorthwoodsSoftware/GoJS](https://github.com/NorthwoodsSoftware/GoJS) | 8.5k | JavaScript | Diagramas interativos e fluxogramas na web. |
| [gridsome/gridsome](https://github.com/gridsome/gridsome) | 8.5k | JavaScript | Framework Jamstack para Vue.js, sites estáticos rápidos com GraphQL. |
| [rematch/rematch](https://github.com/rematch/rematch) | 8.4k | TypeScript | Framework que simplifica o uso do Redux |
| [molefrog/wouter](https://github.com/molefrog/wouter) | 7.9k | TypeScript | Roteador minúsculo para React e Preact. |
| [codemirror/dev](https://github.com/codemirror/dev) | 7.8k | JavaScript | Editor de código embutível no navegador. |
| [visionmedia/page.js](https://github.com/visionmedia/page.js) | 7.7k | JavaScript | Roteador client-side micro estilo Express |
| [go-echarts/go-echarts](https://github.com/go-echarts/go-echarts) | 7.7k | Go | Gráficos ECharts gerados em Go. |
| [0xGF/boneyard](https://github.com/0xGF/boneyard) | 7.6k | TypeScript | Geração automática de telas skeleton de carregamento |
| [dc-js/dc.js](https://github.com/dc-js/dc.js) | 7.4k | JavaScript | Gráficos multidimensionais interligados com crossfilter e D3. |
| [jspreadsheet/ce](https://github.com/jspreadsheet/ce) | 7.3k | JavaScript | Grade de dados interativa estilo planilha para a web |
| [TanStack/virtual](https://github.com/TanStack/virtual) | 7.3k | TypeScript | Virtualização headless de listas enormes para React, Vue, Svelte e Solid. |
| [jwilber/roughViz](https://github.com/jwilber/roughViz) | 7.2k | JavaScript | Gráficos com visual desenhado à mão no navegador |
| [mobxjs/mobx-state-tree](https://github.com/mobxjs/mobx-state-tree) | 7k | TypeScript | Gerenciamento de estado reativo tipado sobre MobX |
| [reactchartjs/react-chartjs-2](https://github.com/reactchartjs/react-chartjs-2) | 6.9k | TypeScript | Chart.js como componentes React. |
| [voidzero-dev/vite-plus](https://github.com/voidzero-dev/vite-plus) | 6.8k | TypeScript | Toolchain unificada de desenvolvimento web. |
| [tailwindlabs/tailwindcss-typography](https://github.com/tailwindlabs/tailwindcss-typography) | 6.5k | JavaScript | Tipografia bonita automática para HTML com Tailwind |
| [petyosi/react-virtuoso](https://github.com/petyosi/react-virtuoso) | 6.5k | TypeScript | Lista virtual poderosa para React |
| [windicss/windicss](https://github.com/windicss/windicss) | 6.5k | TypeScript | CSS utilitário rápido sob demanda. |
| [zensical/zensical](https://github.com/zensical/zensical) | 6.5k | Rust | Gerador de site estático moderno da equipe do Material for MkDocs |
| [ecomfe/zrender](https://github.com/ecomfe/zrender) | 6.3k | TypeScript | Motor gráfico 2D leve do ECharts. |
| [i18next/next-i18next](https://github.com/i18next/next-i18next) | 6.2k | TypeScript | Internacionalização i18next para Next.js |
| [jonschlinkert/remarkable](https://github.com/jonschlinkert/remarkable) | 5.8k | JavaScript | Parser Markdown rápido e compatível com CommonMark |
| [apertureless/vue-chartjs](https://github.com/apertureless/vue-chartjs) | 5.7k | TypeScript | Gráficos Chart.js dentro do Vue |
| [nadbm/react-datasheet](https://github.com/nadbm/react-datasheet) | 5.4k | JavaScript | Grade editável tipo Excel em React. |
| [kartik-v/bootstrap-fileinput](https://github.com/kartik-v/bootstrap-fileinput) | 5.3k | JavaScript | Input de arquivo aprimorado com preview para Bootstrap |
| [Hufe921/canvas-editor](https://github.com/Hufe921/canvas-editor) | 5.3k | TypeScript | Editor de texto rico baseado em Canvas/SVG |
| [mermaid-js/mermaid-cli](https://github.com/mermaid-js/mermaid-cli) | 5.2k | JavaScript | Gera imagens de diagramas Mermaid pela linha de comando |
| [pdfme/pdfme](https://github.com/pdfme/pdfme) | 5.2k | TypeScript | Gerar PDFs com designer visual no navegador e no Node |
| [hustcc/echarts-for-react](https://github.com/hustcc/echarts-for-react) | 5k | TypeScript | Wrapper React para os gráficos Apache ECharts |
| [fastmail/Squire](https://github.com/fastmail/Squire) | 4.9k | TypeScript | Editor de texto rico leve para HTML arbitrário |
| [babel/babel-loader](https://github.com/babel/babel-loader) | 4.8k | JavaScript | Integra Babel ao webpack. |
| [mobxjs/mobx-react](https://github.com/mobxjs/mobx-react) | 4.8k | TypeScript | Bindings oficiais do MobX para React, estado reativo simples. |
| [suren-atoyan/monaco-react](https://github.com/suren-atoyan/monaco-react) | 4.8k | TypeScript | Editor Monaco (VS Code) como componente React |
| [tangbc/vue-virtual-scroll-list](https://github.com/tangbc/vue-virtual-scroll-list) | 4.5k | JavaScript | Lista virtualizada Vue para milhares de itens sem travar |
| [muicss/mui](https://github.com/muicss/mui) | 4.5k | JavaScript | Framework CSS leve estilo Material Design para sites rápidos. |
| [swimlane/ngx-charts](https://github.com/swimlane/ngx-charts) | 4.4k | TypeScript | Framework declarativo de gráficos para Angular |
| [vite-pwa/vite-plugin-pwa](https://github.com/vite-pwa/vite-plugin-pwa) | 4.3k | TypeScript | PWA sem configuração para projetos Vite. |
| [react-monaco-editor/react-monaco-editor](https://github.com/react-monaco-editor/react-monaco-editor) | 4.2k | TypeScript | Editor de código Monaco integrado ao React |
| [dvtng/react-loading-skeleton](https://github.com/dvtng/react-loading-skeleton) | 4.2k | TypeScript | Telas skeleton que se adaptam automaticamente ao layout do app React. |
| [shadowwalker/next-pwa](https://github.com/shadowwalker/next-pwa) | 4.1k | JavaScript | Plugin PWA sem configuração para Next.js usando Workbox. |
| [terwanerik/ScrollTrigger](https://github.com/terwanerik/ScrollTrigger) | 4k | JavaScript | Reagir a eventos de scroll na página |
| [webpack/sass-loader](https://github.com/webpack/sass-loader) | 3.9k | JavaScript | Compila Sass dentro do webpack. |
| [rollup/plugins](https://github.com/rollup/plugins) | 3.8k | JavaScript | Plugins oficiais do Rollup em um só lugar |
| [mdx-editor/editor](https://github.com/mdx-editor/editor) | 3.7k | TypeScript | Editor Markdown rico como componente React |
| [mciastek/sal](https://github.com/mciastek/sal) | 3.7k | HTML | Biblioteca leve de animação ao rolar a página |
| [JohannesKlauss/react-hotkeys-hook](https://github.com/JohannesKlauss/react-hotkeys-hook) | 3.5k | TypeScript | Hook React para atalhos de teclado em componentes. |
| [mbrn/material-table](https://github.com/mbrn/material-table) | 3.5k | JavaScript | Tabela de dados React baseada no Material-UI |
| [surmon-china/vue-codemirror](https://github.com/surmon-china/vue-codemirror) | 3.5k | TypeScript | Editor de código CodeMirror para Vue |
| [Maronato/vue-toastification](https://github.com/Maronato/vue-toastification) | 3.4k | TypeScript | Notificações toast fáceis para Vue |
| [evrone/postcss-px-to-viewport](https://github.com/evrone/postcss-px-to-viewport) | 3.1k | JavaScript | Plugin PostCSS que converte px em unidades de viewport para layout escalável. |
| [palantir/plottable](https://github.com/palantir/plottable) | 3.1k | TypeScript | Componentes modulares de gráficos sobre D3. |
| [wa0x6e/cal-heatmap](https://github.com/wa0x6e/cal-heatmap) | 3.1k | TypeScript | Gráfico de heatmap de calendário estilo GitHub em JavaScript. |
| [originjs/vite-plugin-federation](https://github.com/originjs/vite-plugin-federation) | 3k | TypeScript | Module Federation para Vite e Rollup. |
| [honojs/honox](https://github.com/honojs/honox) | 3k | TypeScript | Meta-framework baseado no Hono |
| [mar10/fancytree](https://github.com/mar10/fancytree) | 3k | JavaScript | Árvore/grid JavaScript com drag-and-drop e edição |
| [f5/unovis](https://github.com/f5/unovis) | 2.9k | TypeScript | Framework modular de visualização de dados para vários frameworks |
| [dai-shi/react-tracked](https://github.com/dai-shi/react-tracked) | 2.8k | TypeScript | Otimiza re-renders rastreando uso de estado com Proxies em React. |
| [ecomfe/echarts-gl](https://github.com/ecomfe/echarts-gl) | 2.7k | JavaScript | Extensão ECharts para visualização 3D e globo |
| [gregnb/mui-datatables](https://github.com/gregnb/mui-datatables) | 2.7k | JavaScript | Tabelas de dados React com Material UI |
| [leandrowd/react-responsive-carousel](https://github.com/leandrowd/react-responsive-carousel) | 2.7k | TypeScript | Carrossel responsivo com swipe para React. |
| [marcelodolza/iziToast](https://github.com/marcelodolza/iziToast) | 2.7k | JavaScript | Plugin leve de notificações toast sem dependências |
| [d3/d3-shape](https://github.com/d3/d3-shape) | 2.5k | JavaScript | Primitivas gráficas para visualizações D3. |
| [apvarun/toastify-js](https://github.com/apvarun/toastify-js) | 2.5k | JavaScript | Biblioteca leve de notificações toast em JS puro |
| [prazdevs/pinia-plugin-persistedstate](https://github.com/prazdevs/pinia-plugin-persistedstate) | 2.5k | TypeScript | Persistência configurável de stores Pinia |
| [clauderic/react-tiny-virtual-list](https://github.com/clauderic/react-tiny-virtual-list) | 2.5k | TypeScript | Virtualização de listas minúscula (3kb) para React com alturas variáveis. |
| [mobxjs/mobx.dart](https://github.com/mobxjs/mobx.dart) | 2.5k | Dart | Estado reativo MobX para Dart e Flutter. |
| [quantizor/markdown-to-jsx](https://github.com/quantizor/markdown-to-jsx) | 2.4k | TypeScript | Compila Markdown para React, Vue, Solid e HTML |
| [posva/pinia-colada](https://github.com/posva/pinia-colada) | 2.3k | TypeScript | Busca e cache de dados para Vue e Pinia. |
| [react-hook-form/resolvers](https://github.com/react-hook-form/resolvers) | 2.3k | TypeScript | Validação de formulários com Zod, Yup e outros esquemas |
| [uiwjs/react-codemirror](https://github.com/uiwjs/react-codemirror) | 2.3k | TypeScript | Componente React do editor de código CodeMirror 6. |
| [rcdexta/react-trello](https://github.com/rcdexta/react-trello) | 2.3k | JavaScript | Componentes de quadro kanban para React |
| [ant-design/ant-design-charts](https://github.com/ant-design/ant-design-charts) | 2.2k | TypeScript | Biblioteca de gráficos React do ecossistema Ant Design |
| [jbetancur/react-data-table-component](https://github.com/jbetancur/react-data-table-component) | 2.2k | TypeScript | Tabela React responsiva com ordenação, paginação e seleção |
| [Shopify/hydrogen](https://github.com/Shopify/hydrogen) | 2.2k | TypeScript | Primitivas de comércio Shopify para construir lojas headless com Remix. |
| [louisnw01/lightweight-charts-python](https://github.com/louisnw01/lightweight-charts-python) | 2.2k | TypeScript | Gráficos financeiros TradingView utilizáveis a partir do Python |
| [jossmac/react-toast-notifications](https://github.com/jossmac/react-toast-notifications) | 2.2k | JavaScript | Sistema de notificações toast para React |
| [cuth/postcss-pxtorem](https://github.com/cuth/postcss-pxtorem) | 2.1k | JavaScript | Converte px para rem via PostCSS. |
| [Elderjs/elderjs](https://github.com/Elderjs/elderjs) | 2.1k | TypeScript | Gerador estático Svelte focado em SEO. |
| [mobxjs/mobx-react-lite](https://github.com/mobxjs/mobx-react-lite) | 2.1k | TypeScript | Bindings leves de MobX para React com hooks |
| [ascorbic/unpic-img](https://github.com/ascorbic/unpic-img) | 2.1k | TypeScript | Componente de imagem responsiva para vários frameworks |
| [nuxt-modules/i18n](https://github.com/nuxt-modules/i18n) | 2.1k | TypeScript | Módulo de internacionalização oficial para Nuxt. |
| [nick-keller/react-datasheet-grid](https://github.com/nick-keller/react-datasheet-grid) | 2k | TypeScript | Grade editável estilo planilha/Airtable para React |
| [adamchainz/django-htmx](https://github.com/adamchainz/django-htmx) | 2k | JavaScript | Extensões para usar htmx com Django |
| [ecyrbe/zodios](https://github.com/ecyrbe/zodios) | 1.9k | TypeScript | Cliente e servidor HTTP type-safe com validação Zod |
| [kentcdodds/mdx-bundler](https://github.com/kentcdodds/mdx-bundler) | 1.9k | JavaScript | Compila MDX e TSX em componentes React. |
| [nuxt-modules/tailwindcss](https://github.com/nuxt-modules/tailwindcss) | 1.9k | TypeScript | Módulo Tailwind oficial para Nuxt. |
| [weapp-tailwindcss/weapp-tailwindcss](https://github.com/weapp-tailwindcss/weapp-tailwindcss) | 1.9k | TypeScript | Tailwind CSS em mini-programas e várias plataformas |
| [ratiw/vue-table](https://github.com/ratiw/vue-table) | 1.8k | Vue | Tabela de dados paginada para Vue. |
| [ecomfe/echarts-wordcloud](https://github.com/ecomfe/echarts-wordcloud) | 1.8k | JavaScript | Extensão de nuvem de palavras para ECharts |
| [angulardart/angular](https://github.com/angulardart/angular) | 1.8k | Dart | Framework web produtivo em Dart |
| [chenqingspring/react-lottie](https://github.com/chenqingspring/react-lottie) | 1.7k | JavaScript | Renderiza animações Lottie no React |
| [whitphx/streamlit-webrtc](https://github.com/whitphx/streamlit-webrtc) | 1.7k | Python | Vídeo e áudio em tempo real dentro do Streamlit |
| [basementstudio/scrollytelling](https://github.com/basementstudio/scrollytelling) | 1.7k | TypeScript | Animações de storytelling guiadas pela rolagem com GSAP |
| [scniro/react-codemirror2](https://github.com/scniro/react-codemirror2) | 1.7k | TypeScript | Editor de código CodeMirror como componente React |
| [lukemorales/query-key-factory](https://github.com/lukemorales/query-key-factory) | 1.7k | TypeScript | Chaves de cache padronizadas e tipadas para TanStack Query |
| [react-bootstrap/react-router-bootstrap](https://github.com/react-bootstrap/react-router-bootstrap) | 1.7k | JavaScript | Integra React Router com React Bootstrap. |
| [woutdp/live_svelte](https://github.com/woutdp/live_svelte) | 1.7k | Elixir | Svelte dentro do Phoenix LiveView com reatividade ponta a ponta |
| [lukasoppermann/html5sortable](https://github.com/lukasoppermann/html5sortable) | 1.6k | TypeScript | Listas e grades ordenáveis com drag-and-drop nativo HTML5, sem dependências. |
| [madyankin/postcss-modules](https://github.com/madyankin/postcss-modules) | 1.6k | JavaScript | Plugin PostCSS para usar CSS Modules em qualquer lugar. |
| [esm-dev/modern-monaco](https://github.com/esm-dev/modern-monaco) | 1.6k | TypeScript | Editor Monaco moderno e leve no navegador. |
| [akveo/ng2-smart-table](https://github.com/akveo/ng2-smart-table) | 1.6k | TypeScript | Tabela de dados inteligente para Angular |
| [hanford/next-offline](https://github.com/hanford/next-offline) | 1.6k | JavaScript | App Next.js offline com service worker do Workbox |
| [rails/tailwindcss-rails](https://github.com/rails/tailwindcss-rails) | 1.6k | Ruby | Integração oficial do Tailwind CSS com Ruby on Rails |
| [JedWatson/react-codemirror](https://github.com/JedWatson/react-codemirror) | 1.5k | JavaScript | CodeMirror como componente React. |
| [ecomfe/echarts-liquidfill](https://github.com/ecomfe/echarts-liquidfill) | 1.5k | JavaScript | Gráfico de líquido animado para ECharts. |
| [excid3/tailwindcss-stimulus-components](https://github.com/excid3/tailwindcss-stimulus-components) | 1.5k | JavaScript | Componentes interativos Tailwind com Stimulus, estilo Bootstrap JS |
| [eisman/neo4jd3](https://github.com/eisman/neo4jd3) | 1.5k | JavaScript | Visualização de grafos Neo4j com D3.js. |
| [python-babel/babel](https://github.com/python-babel/babel) | 1.5k | Python | Biblioteca de internacionalização para Python |
| [sadmann7/file-uploader](https://github.com/sadmann7/file-uploader) | 1.4k | TypeScript | Uploader de arquivos com shadcn/ui e Radix |
| [postcss/postcss-import](https://github.com/postcss/postcss-import) | 1.4k | JavaScript | Plugin PostCSS para importar e juntar arquivos CSS |
| [justinribeiro/lite-youtube](https://github.com/justinribeiro/lite-youtube) | 1.4k | TypeScript | Embed leve e rápido de vídeo do YouTube |
| [TypeFox/monaco-languageclient](https://github.com/TypeFox/monaco-languageclient) | 1.4k | TypeScript | Usar language servers em editores Monaco na web |
| [styled-components/vue-styled-components](https://github.com/styled-components/vue-styled-components) | 1.4k | JavaScript | CSS-in-JS styled-components adaptado para Vue |
| [schrodinger/fixed-data-table-2](https://github.com/schrodinger/fixed-data-table-2) | 1.3k | JavaScript | Tabela React para milhões de linhas com virtualização |
| [PablocFonseca/streamlit-aggrid](https://github.com/PablocFonseca/streamlit-aggrid) | 1.3k | Python | Componente Ag-Grid para Streamlit |
| [d3/d3-hierarchy](https://github.com/d3/d3-hierarchy) | 1.3k | JavaScript | Algoritmos de layout 2D para dados hierárquicos |
| [justpy-org/justpy](https://github.com/justpy-org/justpy) | 1.3k | JavaScript | Framework web Python sem programar frontend |
| [joe223/tiny-swiper](https://github.com/joe223/tiny-swiper) | 1.3k | TypeScript | Carrossel JavaScript leve e extensível. |
| [nuxt-community/pwa-module](https://github.com/nuxt-community/pwa-module) | 1.3k | TypeScript | PWA sem configuração para Nuxt. |
| [marmelab/EventDrops](https://github.com/marmelab/EventDrops) | 1.2k | JavaScript | Visualização de eventos no tempo com D3.js |
| [albingroen/react-cmdk](https://github.com/albingroen/react-cmdk) | 1.2k | TypeScript | Command palette rápido e acessível para React |
| [mobxjs/mobx-utils](https://github.com/mobxjs/mobx-utils) | 1.2k | TypeScript | Utilitários e padrões para MobX. |
| [fabian-hiller/modular-forms](https://github.com/fabian-hiller/modular-forms) | 1.2k | TypeScript | Formulários tipados para Solid, Qwik e Preact. |
| [rive-app/rive-react](https://github.com/rive-app/rive-react) | 1.2k | TypeScript | Runtime React para animações interativas Rive |
| [postcss/postcss-nested](https://github.com/postcss/postcss-nested) | 1.2k | JavaScript | Plugin PostCSS para regras CSS aninhadas estilo Sass. |
| [couds/react-bulma-components](https://github.com/couds/react-bulma-components) | 1.2k | JavaScript | Componentes React para Bulma |
| [realrashid/sweet-alert](https://github.com/realrashid/sweet-alert) | 1.2k | PHP | Popups acessíveis e customizáveis para Laravel |
| [glimmerjs/glimmer-vm](https://github.com/glimmerjs/glimmer-vm) | 1.1k | TypeScript | Motor de renderização do Ember. |
| [PaloAltoNetworks/docusaurus-openapi-docs](https://github.com/PaloAltoNetworks/docusaurus-openapi-docs) | 1.1k | TypeScript | Gera referência de API OpenAPI dentro do Docusaurus |
| [KevinVandy/mantine-react-table](https://github.com/KevinVandy/mantine-react-table) | 1.1k | TypeScript | Tabela de dados completa Mantine baseada em TanStack Table. |
| [foxhound87/mobx-formkit](https://github.com/foxhound87/mobx-formkit) | 1.1k | TypeScript | Estado reativo de formulários com MobX. |
| [pdfslick/pdfslick](https://github.com/pdfslick/pdfslick) | 1.1k | TypeScript | Visualizador de PDF interativo para React, Solid, Svelte e JS puro. |
| [react-native-skia/react-native-skia](https://github.com/react-native-skia/react-native-skia) | 1.1k | Python | Gráficos 2D de alta performance via Skia no React Native |
| [styled-components/babel-plugin-styled-components](https://github.com/styled-components/babel-plugin-styled-components) | 1.1k | JavaScript | Melhora debug e SSR do styled-components. |
| [csstools/postcss-plugins](https://github.com/csstools/postcss-plugins) | 1.1k | CSS | Coleção oficial de plugins PostCSS. |
| [preactjs/preact-router](https://github.com/preactjs/preact-router) | 1.1k | JavaScript | Roteador de URL para Preact |
| [causaly/zod-validation-error](https://github.com/causaly/zod-validation-error) | 1k | TypeScript | Transforma erros de validação Zod em mensagens amigáveis ao usuário. |
| [react-component/field-form](https://github.com/react-component/field-form) | 1k | TypeScript | Gerenciador de formulários React performático. |
| [tldraw/signia](https://github.com/tldraw/signia) | 989 | TypeScript | Sinais reativos escaláveis do tldraw para estado no frontend |
| [HoudiniGraphql/houdini](https://github.com/HoudiniGraphql/houdini) | 984 | Go | Framework GraphQL para SvelteKit |
| [rintoj/ngx-virtual-scroller](https://github.com/rintoj/ngx-virtual-scroller) | 982 | TypeScript | Rolagem virtual/infinita de listas grandes em Angular. |
| [i18next/i18next-browser-languageDetector](https://github.com/i18next/i18next-browser-languageDetector) | 973 | JavaScript | Detector de idioma do navegador para i18next |
| [mjackson/remix-the-web](https://github.com/mjackson/remix-the-web) | 969 | TypeScript | Ferramentas open source para Remix e outros frameworks |
| [wsmd/react-use-form-state](https://github.com/wsmd/react-use-form-state) | 924 | JavaScript | Hook React para estado de formulários e campos |
| [TanStack/store](https://github.com/TanStack/store) | 921 | TypeScript | Store reativo tipado e agnóstico de framework |
| [easyops-cn/docusaurus-search-local](https://github.com/easyops-cn/docusaurus-search-local) | 916 | TypeScript | Busca local/offline para sites Docusaurus |
| [ardeora/solid-toast](https://github.com/ardeora/solid-toast) | 906 | TypeScript | Notificações toast customizáveis para SolidJS |
| [charkour/zundo](https://github.com/charkour/zundo) | 904 | TypeScript | Middleware de desfazer/refazer para Zustand |
| [BrockReece/vue-kanban](https://github.com/BrockReece/vue-kanban) | 823 | JavaScript | Quadro Kanban drag-and-drop como componente Vue. |
| [Aejkatappaja/phantom-ui](https://github.com/Aejkatappaja/phantom-ui) | 820 | TypeScript | Skeleton loader inteligente como Web Component para qualquer framework |
| [chartjs/chartjs-chart-financial](https://github.com/chartjs/chartjs-chart-financial) | 813 | JavaScript | Gráficos financeiros para Chart.js |
| [react-component/virtual-list](https://github.com/react-component/virtual-list) | 813 | TypeScript | Lista virtualizada para React. |
| [777genius/tiptap-vuetify](https://github.com/777genius/tiptap-vuetify) | 811 | TypeScript | Editor Tiptap integrado ao Vuetify |
| [donatso/family-chart](https://github.com/donatso/family-chart) | 811 | TypeScript | Visualização de árvore genealógica/familiar construída com D3. |
| [angelofallars/htmx-go](https://github.com/angelofallars/htmx-go) | 806 | Go | Projetos HTMX com Go de forma rápida |
| [sveltejs/svelte-virtual-list](https://github.com/sveltejs/svelte-virtual-list) | 772 | JavaScript | Lista virtualizada para Svelte. |
| [ThibaultJanBeyer/DragSelect](https://github.com/ThibaultJanBeyer/DragSelect) | 767 | HTML | Seleção e arrastar elementos com mouse, sem dependências. |
| [floodfx/liveviewjs](https://github.com/floodfx/liveviewjs) | 761 | TypeScript | Apps reativos estilo LiveView em Node e Deno |
| [LucasLeandro1204/vue-content-loading](https://github.com/LucasLeandro1204/vue-content-loading) | 745 | Vue | Skeleton loading em SVG para Vue |
| [preactjs/preact-render-to-string](https://github.com/preactjs/preact-render-to-string) | 734 | JavaScript | Renderização universal/SSR para Preact |
| [folke/esbuild-runner](https://github.com/folke/esbuild-runner) | 732 | TypeScript | Transpilação rápida de JS/TS/JSX com esbuild |
| [snehilvj/dash-mantine-components](https://github.com/snehilvj/dash-mantine-components) | 727 | TypeScript | Componentes Mantine para Plotly Dash |
| [mariusmuntean/ChartJs.Blazor](https://github.com/mariusmuntean/ChartJs.Blazor) | 710 | C# | Gráficos Chart.js dentro do Blazor |
| [4lejandrito/next-plausible](https://github.com/4lejandrito/next-plausible) | 710 | TypeScript | Integração do Plausible Analytics com Next.js |
| [egoist/vue-monaco](https://github.com/egoist/vue-monaco) | 702 | JavaScript | Componente Monaco Editor para Vue |
| [wimdeblauwe/htmx-spring-boot](https://github.com/wimdeblauwe/htmx-spring-boot) | 690 | Java | Helpers HTMX para Spring Boot e Thymeleaf |
| [egoist/rollup-plugin-postcss](https://github.com/egoist/rollup-plugin-postcss) | 688 | JavaScript | Integração Rollup + PostCSS |
| [hCaptcha/react-hcaptcha](https://github.com/hCaptcha/react-hcaptcha) | 687 | TypeScript | Componente hCaptcha para React e Preact, proteção contra bots. |
| [eduardoborges/use-mask-input](https://github.com/eduardoborges/use-mask-input) | 686 | TypeScript | Máscaras de input p/ React/Vue c/ React Hook Form |
| [team-innovation/vue-sfc-rollup](https://github.com/team-innovation/vue-sfc-rollup) | 680 | JavaScript | Gerar componentes Vue redistribuíveis com Rollup |
| [sadmann7/sortable](https://github.com/sadmann7/sortable) | 671 | TypeScript | Lista ordenável drag-and-drop com shadcn/ui, Radix e dnd-kit. |
| [AlgusDark/bloomer](https://github.com/AlgusDark/bloomer) | 669 | TypeScript | Componentes React para Bulma |
| [i18next/i18next-scanner](https://github.com/i18next/i18next-scanner) | 669 | JavaScript | Extrai chaves de tradução do código. |
| [postcss/postcss-load-config](https://github.com/postcss/postcss-load-config) | 661 | JavaScript | Carregamento automático de configuração do PostCSS |
| [blaze-slider/blaze-slider](https://github.com/blaze-slider/blaze-slider) | 652 | TypeScript | Slider rápido e leve para sites de alta performance. |
| [kutlugsahin/smooth-dnd](https://github.com/kutlugsahin/smooth-dnd) | 650 | TypeScript | Biblioteca de arrastar e soltar suave para JavaScript |
| [asseinfo/react-kanban](https://github.com/asseinfo/react-kanban) | 646 | JavaScript | Quadro kanban embutível em React. |
| [dohomi/react-hook-form-mui](https://github.com/dohomi/react-hook-form-mui) | 644 | JavaScript | Componentes Material-UI prontos para react-hook-form. |
| [jonasgeiler/svelte-tiny-virtual-list](https://github.com/jonasgeiler/svelte-tiny-virtual-list) | 642 | Svelte | Lista virtualizada leve para Svelte |
| [stacksjs/stacks](https://github.com/stacksjs/stacks) | 640 | TypeScript | Framework moderno para apps, nuvens e bibliotecas |
| [ecomfe/echarts-stat](https://github.com/ecomfe/echarts-stat) | 635 | HTML | Ferramentas estatísticas para os gráficos do Apache ECharts. |
| [maxatwork/form2js](https://github.com/maxatwork/form2js) | 633 | TypeScript | Converte formulários do navegador em objetos estruturados |
| [Mamboleoo/DecorativeBackgrounds](https://github.com/Mamboleoo/DecorativeBackgrounds) | 632 | HTML | Fundos decorativos animados com WebGL e GSAP para landing pages. |
| [chartjs/chartjs-plugin-annotation](https://github.com/chartjs/chartjs-plugin-annotation) | 625 | JavaScript | Anotações e linhas de referência em gráficos Chart.js |
| [willmendesneto/ngx-skeleton-loader](https://github.com/willmendesneto/ngx-skeleton-loader) | 623 | TypeScript | Skeleton loading animado para Angular |
| [chartjs/chartjs-plugin-zoom](https://github.com/chartjs/chartjs-plugin-zoom) | 622 | JavaScript | Zoom e pan em gráficos Chart.js. |
| [developerdizzle/react-virtual-list](https://github.com/developerdizzle/react-virtual-list) | 620 | JavaScript | Componente simples de lista virtualizada em React |
| [galaxuslabs/yak](https://github.com/galaxuslabs/yak) | 619 | TypeScript | CSS-in-JS com sintaxe CSS pura em TypeScript e zero runtime. |
| [onesine/react-tailwindcss-datepicker](https://github.com/onesine/react-tailwindcss-datepicker) | 609 | TypeScript | Seletor de datas React com Tailwind |
| [postcss/postcss-custom-properties](https://github.com/postcss/postcss-custom-properties) | 595 | JavaScript | Variáveis CSS compiladas via PostCSS. |
| [serdarciplak/BlazorMonaco](https://github.com/serdarciplak/BlazorMonaco) | 593 | C# | Componente Monaco Editor para Blazor |
| [Valian/live_vue](https://github.com/Valian/live_vue) | 590 | Elixir | Reatividade de ponta a ponta entre Phoenix LiveView e Vue |
| [randyzwitch/streamlit-folium](https://github.com/randyzwitch/streamlit-folium) | 589 | Python | Componente de mapas Folium dentro do Streamlit |
| [zwhGithub/vue-swiper](https://github.com/zwhGithub/vue-swiper) | 582 | JavaScript | Carrossel touch para Vue. |
| [vite-pwa/nuxt](https://github.com/vite-pwa/nuxt) | 580 | TypeScript | Plugin PWA zero-config para Nuxt |
| [nagix/chartjs-plugin-streaming](https://github.com/nagix/chartjs-plugin-streaming) | 579 | JavaScript | Plugin Chart.js p/ dados em tempo real |
| [khalidabuhakmeh/Htmx.Net](https://github.com/khalidabuhakmeh/Htmx.Net) | 577 | C# | Helpers HTMX para ASP.NET |
| [HC200ok/vue3-easy-data-table](https://github.com/HC200ok/vue3-easy-data-table) | 552 | Vue | Tabela de dados customizável e fácil para Vue 3. |
| [pinqy520/mobx-persist](https://github.com/pinqy520/mobx-persist) | 551 | TypeScript | Persiste stores MobX no armazenamento local |
| [i18next/i18next-parser](https://github.com/i18next/i18next-parser) | 551 | JavaScript | Extrair chaves de tradução do código e gerenciar catálogos |
| [trainline/react-skeletor](https://github.com/trainline/react-skeletor) | 545 | TypeScript | Skeleton loading para React |
| [ui-router/react](https://github.com/ui-router/react) | 542 | TypeScript | Roteamento por estados para React. |
| [cloud-annotations/docusaurus-openapi](https://github.com/cloud-annotations/docusaurus-openapi) | 536 | TypeScript | Referência de API OpenAPI no Docusaurus. |
| [typesense/typesense-instantsearch-adapter](https://github.com/typesense/typesense-instantsearch-adapter) | 531 | JavaScript | Interface de busca instantânea ligada ao Typesense |
| [IvanJosipovic/BlazorTable](https://github.com/IvanJosipovic/BlazorTable) | 530 | C# | Tabela Blazor com ordenação, paginação e filtros |
| [CodeDredd/pinia-orm](https://github.com/CodeDredd/pinia-orm) | 527 | TypeScript | Acesso estilo ORM ao estado Pinia no Vue |
| [i18next/i18next-http-backend](https://github.com/i18next/i18next-http-backend) | 524 | JavaScript | Carrega traduções i18next via HTTP no navegador e Node. |
| [CodinGame/monaco-vscode-api](https://github.com/CodinGame/monaco-vscode-api) | 521 | TypeScript | API pública do VS Code plugada no editor Monaco na web. |
| [zouhir/preact-habitat](https://github.com/zouhir/preact-habitat) | 518 | JavaScript | Widgets Preact em qualquer página hospedeira. |

### UX/UI e design systems (185)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | 137.7k | TypeScript | Quadro branco virtual estilo desenho à mão para diagramas e wireframes |
| [shadcn-ui/ui](https://github.com/shadcn-ui/ui) | 131.1k | TypeScript | Componentes React acessíveis e customizáveis para montar sua própria biblioteca de UI |
| [ant-design/ant-design](https://github.com/ant-design/ant-design) | 100.7k | TypeScript | Design system e biblioteca de componentes React de nível empresarial |
| [mui/material-ui](https://github.com/mui/material-ui) | 99.5k | JavaScript | Biblioteca de componentes React no Material Design do Google |
| [storybookjs/storybook](https://github.com/storybookjs/storybook) | 92k | TypeScript | Workshop para construir, documentar e testar componentes de UI isolados |
| [FortAwesome/Font-Awesome](https://github.com/FortAwesome/Font-Awesome) | 77.1k | JavaScript | Kit de ícones SVG, fonte e CSS |
| [ryanoasis/nerd-fonts](https://github.com/ryanoasis/nerd-fonts) | 65.5k | CSS | Fontes com milhares de ícones para terminal e interface |
| [penpot/penpot](https://github.com/penpot/penpot) | 63.6k | Clojure | Plataforma de design open-source, alternativa ao Figma para times |
| [ColorlibHQ/AdminLTE](https://github.com/ColorlibHQ/AdminLTE) | 45.7k | Astro | Template de painel administrativo gratuito baseado em Bootstrap. |
| [saadeghi/daisyui](https://github.com/saadeghi/daisyui) | 43.2k | JavaScript | Biblioteca de componentes prontos para Tailwind CSS |
| [tabler/tabler](https://github.com/tabler/tabler) | 42.3k | TypeScript | Kit de dashboard admin em Bootstrap com milhares de ícones |
| [vuetifyjs/vuetify](https://github.com/vuetifyjs/vuetify) | 41.1k | TypeScript | Componentes Material Design para Vue |
| [chakra-ui/chakra-ui](https://github.com/chakra-ui/chakra-ui) | 40.8k | TypeScript | Sistema de componentes React para construir produtos SaaS com rapidez. |
| [mantinedev/mantine](https://github.com/mantinedev/mantine) | 32.1k | TypeScript | Biblioteca completa de componentes React |
| [tailwindlabs/headlessui](https://github.com/tailwindlabs/headlessui) | 28.9k | TypeScript | Componentes acessíveis sem estilo para Tailwind. |
| [lucide-icons/lucide](https://github.com/lucide-icons/lucide) | 26.6k | TypeScript | Kit de mais de 2 mil ícones SVG consistentes |
| [react-native-elements/react-native-elements](https://github.com/react-native-elements/react-native-elements) | 25.9k | MDX | Kit de componentes de UI multiplataforma para React Native |
| [mdbootstrap/mdb-ui-kit](https://github.com/mdbootstrap/mdb-ui-kit) | 24.2k | SCSS | Kit de UI Bootstrap 5 com Material Design |
| [tailwindlabs/heroicons](https://github.com/tailwindlabs/heroicons) | 24k | JavaScript | Conjunto de ícones SVG gratuitos de alta qualidade para interfaces. |
| [tabler/tabler-icons](https://github.com/tabler/tabler-icons) | 23.1k | JavaScript | Milhares de ícones SVG livres. |
| [mitesh77/Best-Flutter-UI-Templates](https://github.com/mitesh77/Best-Flutter-UI-Templates) | 22.9k | Dart | Templates de telas Flutter gratuitos para reaproveitar |
| [vueComponent/ant-design-vue](https://github.com/vueComponent/ant-design-vue) | 21.8k | Vue | Componentes Ant Design para Vue |
| [radix-ui/primitives](https://github.com/radix-ui/primitives) | 19.8k | TypeScript | Primitivas acessíveis para construir design systems |
| [sweetalert2/sweetalert2](https://github.com/sweetalert2/sweetalert2) | 18.1k | JavaScript | Alertas e diálogos bonitos e acessíveis. |
| [material-components/material-components-android](https://github.com/material-components/material-components-android) | 17.5k | Java | Componentes oficiais Material Design para Android nativo |
| [material-components/material-components-web](https://github.com/material-components/material-components-web) | 17k | TypeScript | Componentes Material Design para web. |
| [thomaspark/bootswatch](https://github.com/thomaspark/bootswatch) | 14.8k | JavaScript | Temas prontos e gratuitos para Bootstrap |
| [callstack/react-native-paper](https://github.com/callstack/react-native-paper) | 14.5k | TypeScript | Componentes Material Design para React Native |
| [danilowoz/react-content-loader](https://github.com/danilowoz/react-content-loader) | 14k | TypeScript | Skeleton loading em SVG para React. |
| [lokesh/color-thief](https://github.com/lokesh/color-thief) | 13.7k | TypeScript | Extrai a paleta de cores dominante de uma imagem com JavaScript. |
| [segmentio/evergreen](https://github.com/segmentio/evergreen) | 12.4k | JavaScript | Framework de UI React da Segment |
| [creativetimofficial/ui](https://github.com/creativetimofficial/ui) | 12.2k | TypeScript | Componentes e blocos de UI open source reutilizáveis |
| [ant-design/ant-design-mobile](https://github.com/ant-design/ant-design-mobile) | 12.1k | TypeScript | Blocos de UI essenciais para apps web mobile no padrão Ant Design. |
| [mui/base-ui](https://github.com/mui/base-ui) | 11.7k | TypeScript | Componentes sem estilo e acessíveis para design systems |
| [jdan/98.css](https://github.com/jdan/98.css) | 11.7k | CSS | Design system para recriar interfaces retrô estilo Windows 98 |
| [material-components/material-web](https://github.com/material-components/material-web) | 11.6k | SCSS | Web Components oficiais do Material Design |
| [cosscom/ui](https://github.com/cosscom/ui) | 11.4k | TypeScript | Design system oficial do Cal.com, componentes React reutilizáveis. |
| [unovue/shadcn-vue](https://github.com/unovue/shadcn-vue) | 10.9k | TypeScript | Port do shadcn/ui para Vue, componentes copiáveis e customizáveis |
| [DouyinFE/semi-design](https://github.com/DouyinFE/semi-design) | 10.9k | TypeScript | Design system React com milhares de tokens. |
| [MudBlazor/MudBlazor](https://github.com/MudBlazor/MudBlazor) | 10.7k | C# | Componentes Material Design para Blazor com pouco JavaScript |
| [wix/react-native-calendars](https://github.com/wix/react-native-calendars) | 10.3k | TypeScript | Componentes de calendário prontos para React Native |
| [jgraph/drawio](https://github.com/jgraph/drawio) | 10k | JavaScript | Editor de diagramas no navegador (draw.io) |
| [vuematerial/vue-material](https://github.com/vuematerial/vue-material) | 9.8k | Vue | Componentes Material Design para Vue. |
| [hediet/vscode-drawio](https://github.com/hediet/vscode-drawio) | 9.5k | TypeScript | Editor de diagramas Draw.io no VS Code. |
| [huntabyte/shadcn-svelte](https://github.com/huntabyte/shadcn-svelte) | 9.3k | TypeScript | shadcn/ui adaptado para Svelte. |
| [NG-ZORRO/ng-zorro-antd](https://github.com/NG-ZORRO/ng-zorro-antd) | 9.2k | TypeScript | Componentes Angular baseados no Ant Design |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9.2k | TypeScript | Comportamentos de interface para agentes e apps. |
| [radix-ui/themes](https://github.com/radix-ui/themes) | 8.9k | TypeScript | Biblioteca de componentes acessível e rápida de desenvolver, da equipe Radix. |
| [givanz/VvvebJs](https://github.com/givanz/VvvebJs) | 8.8k | JavaScript | Construtor de páginas arrastar-e-soltar em JavaScript puro |
| [ariakit/ariakit](https://github.com/ariakit/ariakit) | 8.7k | TypeScript | Componentes acessíveis prontos para apps web |
| [twbs/icons](https://github.com/twbs/icons) | 8.2k | Astro | Biblioteca oficial de ícones SVG do Bootstrap |
| [unovue/reka-ui](https://github.com/unovue/reka-ui) | 7k | TypeScript | Componentes acessíveis para design systems Vue. |
| [mermaid-js/mermaid-live-editor](https://github.com/mermaid-js/mermaid-live-editor) | 7k | TypeScript | Editor online para criar e compartilhar diagramas Mermaid |
| [nordtheme/nord](https://github.com/nordtheme/nord) | 6.9k | SCSS | Paleta de cores ártica azulada para temas e interfaces |
| [kristopolous/BOOTSTRA.386](https://github.com/kristopolous/BOOTSTRA.386) | 6.9k | HTML | Tema Bootstrap retrô estilo DOS dos anos 80 |
| [ant-design/ant-design-landing](https://github.com/ant-design/ant-design-landing) | 6.5k | JavaScript | Páginas de landing do design system Ant Design |
| [iconify/iconify](https://github.com/iconify/iconify) | 6.5k | TypeScript | Framework universal de ícones: mais de 200 conjuntos e 300 mil ícones com uma sintaxe. |
| [sadmann7/tablecn](https://github.com/sadmann7/tablecn) | 6.4k | TypeScript | Tabelas de dados avançadas com shadcn/ui, filtro e paginação |
| [ant-design-blazor/ant-design-blazor](https://github.com/ant-design-blazor/ant-design-blazor) | 6.2k | C# | Componentes Ant Design para Blazor/.NET |
| [ekmas/neobrutalism-components](https://github.com/ekmas/neobrutalism-components) | 5.7k | TypeScript | Componentes Tailwind em estilo neobrutalista |
| [argyleink/open-props](https://github.com/argyleink/open-props) | 5.6k | HTML | Propriedades CSS prontas (cores, sombras, tamanhos) para design consistente. |
| [imskyleen/animate-ui](https://github.com/imskyleen/animate-ui) | 5.4k | TypeScript | Componentes animados React/Tailwind/shadcn instaláveis |
| [Manavarya09/design-extract](https://github.com/Manavarya09/design-extract) | 5.4k | JavaScript | Extrai o design system completo de qualquer site |
| [unovue/inspira-ui](https://github.com/unovue/inspira-ui) | 5.1k | Vue | Componentes bonitos para Vue e Nuxt inspirados em shadcn/ui. |
| [dotnetcore/BootstrapBlazor](https://github.com/dotnetcore/BootstrapBlazor) | 5k | C# | Componentes Bootstrap para Blazor nível empresarial |
| [ant-design/pro-components](https://github.com/ant-design/pro-components) | 4.9k | TypeScript | Componentes avançados Ant Design para painéis e formulários complexos. |
| [microsoft/fluentui-blazor](https://github.com/microsoft/fluentui-blazor) | 4.9k | C# | Componentes Fluent UI da Microsoft para Blazor |
| [iconoir-icons/iconoir](https://github.com/iconoir-icons/iconoir) | 4.8k | TypeScript | Mais de 1.300 ícones SVG gratuitos para várias plataformas |
| [ant-design/ant-motion](https://github.com/ant-design/ant-motion) | 4.6k | JavaScript | Especificação e componentes de animação do Ant Design |
| [tailwindlabs/tailwindcss-forms](https://github.com/tailwindlabs/tailwindcss-forms) | 4.6k | HTML | Reset bonito de formulários para Tailwind. |
| [radzenhq/radzen-blazor](https://github.com/radzenhq/radzen-blazor) | 4.4k | C# | Biblioteca grande de componentes Blazor. |
| [dembrandt/dembrandt](https://github.com/dembrandt/dembrandt) | 4.3k | TypeScript | Extrai o design system de qualquer site em tokens e temas |
| [melt-ui/melt-ui](https://github.com/melt-ui/melt-ui) | 4.2k | TypeScript | Componentes headless acessíveis para Svelte |
| [mantinedev/ui.mantine.dev](https://github.com/mantinedev/ui.mantine.dev) | 4k | TypeScript | Site e componentes prontos da biblioteca Mantine para copiar e adaptar. |
| [FortAwesome/react-fontawesome](https://github.com/FortAwesome/react-fontawesome) | 3.7k | TypeScript | Componente React oficial para os ícones Font Awesome. |
| [huntabyte/bits-ui](https://github.com/huntabyte/bits-ui) | 3.7k | TypeScript | Componentes headless para Svelte. |
| [salesforce-ux/design-system](https://github.com/salesforce-ux/design-system) | 3.7k | JavaScript | Design system Lightning da Salesforce |
| [hperrin/svelte-material-ui](https://github.com/hperrin/svelte-material-ui) | 3.4k | SCSS | Componentes Material UI para Svelte. |
| [thedevdojo/pines](https://github.com/thedevdojo/pines) | 3.4k | HTML | Componentes de interface para Alpine.js e Tailwind |
| [ant-design/ant-design-mobile-rn](https://github.com/ant-design/ant-design-mobile-rn) | 3.3k | TypeScript | Ant Design Mobile para React Native |
| [premieroctet/openchakra](https://github.com/premieroctet/openchakra) | 3k | TypeScript | Editor visual e gerador de código React com Chakra UI |
| [fangpenlin/avataaars-generator](https://github.com/fangpenlin/avataaars-generator) | 3k | TypeScript | Gerador de avatares estilo avataaars |
| [horizon-ui/horizon-ui-chakra](https://github.com/horizon-ui/horizon-ui-chakra) | 2.9k | JavaScript | Template de dashboard admin Chakra UI + React |
| [nank1ro/flutter-shadcn-ui](https://github.com/nank1ro/flutter-shadcn-ui) | 2.9k | Dart | shadcn/ui portado para Flutter. |
| [SamProf/MatBlazor](https://github.com/SamProf/MatBlazor) | 2.8k | HTML | Componentes Material Design para Blazor |
| [PrideChung/FontAwesomeKit](https://github.com/PrideChung/FontAwesomeKit) | 2.8k | Objective-C | Fontes de ícones para iOS |
| [shadcn-labs/form-builder](https://github.com/shadcn-labs/form-builder) | 2.7k | TypeScript | Construtor visual de formulários com validação Zod |
| [kevinchappell/formBuilder](https://github.com/kevinchappell/formBuilder) | 2.7k | JavaScript | Construtor visual de formulários arrastar e soltar. |
| [sainnhe/gruvbox-material](https://github.com/sainnhe/gruvbox-material) | 2.7k | Vim Script | Paleta de cores Gruvbox Material para temas |
| [elevenlabs/ui](https://github.com/elevenlabs/ui) | 2.5k | TypeScript | Componentes sobre shadcn/ui para agentes multimodais |
| [FortAwesome/vue-fontawesome](https://github.com/FortAwesome/vue-fontawesome) | 2.4k | JavaScript | Componente oficial do Font Awesome para Vue |
| [alxpez/vuegg](https://github.com/alxpez/vuegg) | 2.3k | JavaScript | Editor visual arrastar-e-soltar que gera mockup e código Vue |
| [zanwei/design-dna](https://github.com/zanwei/design-dna) | 2.3k | JavaScript | Extrai tokens e estilo de UIs de referência |
| [code-mc/material-icon-lib](https://github.com/code-mc/material-icon-lib) | 2.2k | Java | Biblioteca com mais de 2000 ícones Material vetoriais |
| [design-tokens/community-group](https://github.com/design-tokens/community-group) | 2.2k | HTML | Especificação oficial de design tokens |
| [dai-shi/excalidraw-animate](https://github.com/dai-shi/excalidraw-animate) | 2.1k | TypeScript | Anima desenhos do Excalidraw para apresentações e tutoriais. |
| [styled-icons/styled-icons](https://github.com/styled-icons/styled-icons) | 2.1k | JavaScript | Pacotes de ícones populares como styled-components |
| [riccardoperra/codeimage](https://github.com/riccardoperra/codeimage) | 2.1k | TypeScript | Ferramenta para criar imagens bonitas de trechos de código |
| [ekmas/cs16.css](https://github.com/ekmas/cs16.css) | 2k | CSS | CSS que imita a interface clássica do Counter-Strike 1.6 |
| [flatlogic/awesome-bootstrap-checkbox](https://github.com/flatlogic/awesome-bootstrap-checkbox) | 2k | CSS | Checkboxes e radios estilizados em CSS puro, compatível com Bootstrap. |
| [storybookjs/design-system](https://github.com/storybookjs/design-system) | 2k | TypeScript | Design system usado pelo próprio Storybook |
| [salesforce-ux/theo](https://github.com/salesforce-ux/theo) | 2k | JavaScript | Transforma design tokens em formatos para CSS, iOS, Android e mais. |
| [multiavatar/Multiavatar](https://github.com/multiavatar/Multiavatar) | 2k | JavaScript | Gerador de avatares multiculturais em JavaScript |
| [irsyadadl/intentui](https://github.com/irsyadadl/intentui) | 2k | TypeScript | Componentes React acessíveis com React Aria + Tailwind |
| [MahApps/MahApps.Metro.IconPacks](https://github.com/MahApps/MahApps.Metro.IconPacks) | 2k | C# | Pacotes de ícones para WPF e UWP |
| [kobaltedev/kobalte](https://github.com/kobaltedev/kobalte) | 1.9k | TypeScript | Componentes acessíveis para SolidJS |
| [figma/plugin-samples](https://github.com/figma/plugin-samples) | 1.9k | TypeScript | Exemplos oficiais de plugins para o Figma |
| [kuma-ui/kuma-ui](https://github.com/kuma-ui/kuma-ui) | 1.9k | TypeScript | Biblioteca de componentes headless utility-first sem runtime |
| [chakra-ui/chakra-ui-vue](https://github.com/chakra-ui/chakra-ui-vue) | 1.8k | JavaScript | Componentes Chakra UI acessíveis para Vue |
| [salimi-my/shadcn-ui-sidebar](https://github.com/salimi-my/shadcn-ui-sidebar) | 1.8k | TypeScript | Sidebar retrátil responsiva pronta com shadcn/ui |
| [rgossiaux/svelte-headlessui](https://github.com/rgossiaux/svelte-headlessui) | 1.8k | Svelte | Headless UI portado para Svelte. |
| [proksh/atomize](https://github.com/proksh/atomize) | 1.8k | JavaScript | Design system React baseado em styled-components |
| [saas-js/saas-ui](https://github.com/saas-js/saas-ui) | 1.7k | TypeScript | Biblioteca de componentes React para startups baseada em Chakra UI. |
| [jenil/bulmaswatch](https://github.com/jenil/bulmaswatch) | 1.6k | HTML | Temas prontos para Bulma |
| [tokens-studio/figma-plugin](https://github.com/tokens-studio/figma-plugin) | 1.6k | TypeScript | Design tokens gerenciados dentro do Figma. |
| [matyunya/smelte](https://github.com/matyunya/smelte) | 1.5k | Svelte | Componentes Material para Svelte + Tailwind |
| [FortAwesome/angular-fontawesome](https://github.com/FortAwesome/angular-fontawesome) | 1.5k | TypeScript | Componente oficial do Font Awesome para Angular |
| [lmsqueezy/wedges](https://github.com/lmsqueezy/wedges) | 1.5k | TypeScript | Biblioteca React com Radix e Tailwind, pronta para produção |
| [07akioni/xicons](https://github.com/07akioni/xicons) | 1.5k | JavaScript | Ícones SVG de vários pacotes p/ Vue e React |
| [zalog/placeholder-loading](https://github.com/zalog/placeholder-loading) | 1.5k | HTML | Animação de carregamento skeleton só com CSS |
| [robsontenorio/mary](https://github.com/robsontenorio/mary) | 1.5k | PHP | Componentes de UI Livewire com daisyUI e Tailwind |
| [ikun-svelte/ikun-ui](https://github.com/ikun-svelte/ikun-ui) | 1.5k | TypeScript | Biblioteca de UI Svelte baseada em UnoCSS |
| [uixmat/onborda](https://github.com/uixmat/onborda) | 1.4k | TypeScript | Tour guiado e onboarding animado para Next.js |
| [anl331/goey-toast](https://github.com/anl331/goey-toast) | 1.3k | TypeScript | Componente toast animado e morphing para React |
| [storybookjs/react-native](https://github.com/storybookjs/react-native) | 1.3k | TypeScript | Storybook para desenvolver e documentar componentes React Native isolados. |
| [masastack/MASA.Blazor](https://github.com/masastack/MASA.Blazor) | 1.3k | C# | Componentes Blazor Material Design |
| [creativetimofficial/vuetify-material-dashboard](https://github.com/creativetimofficial/vuetify-material-dashboard) | 1.3k | Vue | Dashboard admin Material Design com Vuetify |
| [draftbit/avatar-generator](https://github.com/draftbit/avatar-generator) | 1.3k | JavaScript | Gerador de avatares ilustrados Personas para perfis e placeholders. |
| [surveyjs/survey-creator](https://github.com/surveyjs/survey-creator) | 1.3k | TypeScript | Construtor visual de formulários e pesquisas. |
| [excalidraw/excalidraw-libraries](https://github.com/excalidraw/excalidraw-libraries) | 1.3k | JavaScript | Bibliotecas de elementos prontos para o Excalidraw |
| [icflorescu/mantine-datatable](https://github.com/icflorescu/mantine-datatable) | 1.3k | TypeScript | Tabela de dados completa para aplicações Mantine |
| [zaydek/heroicons.dev](https://github.com/zaydek/heroicons.dev) | 1.2k | TypeScript | Visualizador e busca dos Heroicons. |
| [ClickerMonkey/dayspan-vuetify](https://github.com/ClickerMonkey/dayspan-vuetify) | 1.2k | Vue | Componentes de calendário e agenda para Vuetify |
| [anubra266/choc-ui](https://github.com/anubra266/choc-ui) | 1.2k | TypeScript | Componentes prontos de alto nível sobre Chakra UI |
| [aws-amplify/amplify-ui](https://github.com/aws-amplify/amplify-ui) | 1.1k | TypeScript | Componentes acessíveis e temáveis da AWS Amplify |
| [lukasoppermann/design-tokens](https://github.com/lukasoppermann/design-tokens) | 1.1k | TypeScript | Plugin Figma para exportar design tokens em JSON |
| [yuanqing/create-figma-plugin](https://github.com/yuanqing/create-figma-plugin) | 1.1k | TypeScript | Toolkit completo para criar plugins e widgets do Figma |
| [ant-design/ant-design-icons](https://github.com/ant-design/ant-design-icons) | 1.1k | TypeScript | Ícones SVG oficiais do Ant Design |
| [daisyui/react-daisyui](https://github.com/daisyui/react-daisyui) | 1.1k | TypeScript | Componentes daisyUI em React |
| [bluzky/salad_ui](https://github.com/bluzky/salad_ui) | 1.1k | Elixir | Componentes Phoenix LiveView inspirados no shadcn |
| [gethopp/figma-mcp-bridge](https://github.com/gethopp/figma-mcp-bridge) | 1k | TypeScript | Plugin Figma + servidor MCP p/ contornar limites da API |
| [ed-asriyan/lottie-converter](https://github.com/ed-asriyan/lottie-converter) | 1k | C++ | Converter animações Lottie para GIF/PNG/WEBP/WEBM |
| [davidtheclark/react-aria-modal](https://github.com/davidtheclark/react-aria-modal) | 1k | JavaScript | Modal React acessível seguindo o padrão WAI-ARIA |
| [ChrisAbdo/MotionVariants](https://github.com/ChrisAbdo/MotionVariants) | 996 | TypeScript | Coleção de variantes de animação Framer Motion prontas para usar. |
| [Experience-Monks/nice-color-palettes](https://github.com/Experience-Monks/nice-color-palettes) | 983 | JavaScript | Paletas de cores bonitas em JSON prontas para usar |
| [excalidraw/mermaid-to-excalidraw](https://github.com/excalidraw/mermaid-to-excalidraw) | 928 | TypeScript | Converte diagramas Mermaid em desenhos Excalidraw editáveis |
| [bidyut10/opensourceui](https://github.com/bidyut10/opensourceui) | 921 | TypeScript | Componentes React/Next prontos p/ produção c/ Tailwind |
| [shadcnspace/shadcnspace](https://github.com/shadcnspace/shadcnspace) | 915 | TypeScript | Blocos, templates e layouts prontos com shadcn/ui |
| [phenixdigital/phoenix_storybook](https://github.com/phenixdigital/phoenix_storybook) | 887 | Elixir | Storybook plugável para componentes Phoenix LiveView. |
| [AMoreaux/Sketch-Icons](https://github.com/AMoreaux/Sketch-Icons) | 872 | JavaScript | Gera biblioteca de ícones dinâmica a partir de arquivos de design. |
| [mikaelvesavuori/figmagic](https://github.com/mikaelvesavuori/figmagic) | 861 | TypeScript | Gera design tokens e componentes React a partir de documentos Figma. |
| [Ogeon/palette](https://github.com/Ogeon/palette) | 841 | Rust | Biblioteca Rust de cor, conversão e cálculo linear de cores |
| [jiffyclub/palettable](https://github.com/jiffyclub/palettable) | 820 | Python | Paletas de cores para Python |
| [heygrady/scss-blend-modes](https://github.com/heygrady/scss-blend-modes) | 812 | CSS | Funções de mistura de cores em Sass e SCSS |
| [micah5/PSone.css](https://github.com/micah5/PSone.css) | 809 | CSS | Framework CSS estilo PS1 inspirado no NES.css |
| [yocontra/windows_98.css](https://github.com/yocontra/windows_98.css) | 789 | CSS | Estilos CSS retrô Windows 98 para sites e jogos nostálgicos. |
| [starwind-ui/starwind-ui](https://github.com/starwind-ui/starwind-ui) | 781 | TypeScript | Componentes Tailwind acessíveis p/ Astro, React, Vue e Svelte |
| [Invex-Games/MaterialUI](https://github.com/Invex-Games/MaterialUI) | 769 | C# | Kit de interface Material Design para Unity |
| [w3c/aria](https://github.com/w3c/aria) | 762 | HTML | Especificação oficial de acessibilidade ARIA. |
| [thomas-lowry/figma-plugin-ds](https://github.com/thomas-lowry/figma-plugin-ds) | 752 | SCSS | Design system leve para plugins do Figma |
| [swordev/suid](https://github.com/swordev/suid) | 748 | TypeScript | Port do Material-UI para SolidJS |
| [chramos/react-native-skeleton-placeholder](https://github.com/chramos/react-native-skeleton-placeholder) | 735 | TypeScript | Skeleton loading fácil para React Native |
| [blazorblueprintui/ui](https://github.com/blazorblueprintui/ui) | 718 | C# | Primitivas acessíveis e componentes estilo shadcn para Blazor |
| [lxsmnsyc/terracotta](https://github.com/lxsmnsyc/terracotta) | 710 | TypeScript | Componentes headless acessíveis para SolidJS |
| [99designs/colorific](https://github.com/99designs/colorific) | 701 | Python | Detecção automática de paleta de cores de imagens |
| [qwikifiers/qwik-ui](https://github.com/qwikifiers/qwik-ui) | 695 | TypeScript | Biblioteca de componentes headless e estilizados para Qwik. |
| [ant-design/ant-design-colors](https://github.com/ant-design/ant-design-colors) | 691 | TypeScript | Calculadora de paletas de cores do Ant Design |
| [UX-and-I/storybook-design-token](https://github.com/UX-and-I/storybook-design-token) | 685 | TypeScript | Documenta design tokens dentro do Storybook |
| [primer/prism](https://github.com/primer/prism) | 685 | TypeScript | Ferramenta para paletas de cores coesas e acessíveis |
| [una-ui/una-ui](https://github.com/una-ui/una-ui) | 680 | Vue | Framework UI atômico para Nuxt baseado no motor UnoCSS. |
| [onu-ui/onu-ui](https://github.com/onu-ui/onu-ui) | 669 | TypeScript | Biblioteca de interface leve baseada em UnoCSS |
| [quickdrawjs/quickdraw](https://github.com/quickdrawjs/quickdraw) | 664 | JavaScript | SDK de quadro branco infinito, alternativa aberta ao tldraw |
| [geoffgraham/animate.scss](https://github.com/geoffgraham/animate.scss) | 652 | SCSS | Mixins Sass de animações estilo Animate.css |
| [asabaylus/react-command-palette](https://github.com/asabaylus/react-command-palette) | 644 | JavaScript | Paleta de comandos acessível para React |
| [CityPulso/PulsoIcon-Package](https://github.com/CityPulso/PulsoIcon-Package) | 641 | TypeScript | Ícones Lucide animados prontos para React |
| [driesvints/blade-heroicons](https://github.com/driesvints/blade-heroicons) | 640 | PHP | Heroicons em views Blade do Laravel. |
| [laurentpayot/minidenticons](https://github.com/laurentpayot/minidenticons) | 624 | JavaScript | Gerador leve de avatares identicon pixelados em SVG. |
| [ng-icons/ng-icons](https://github.com/ng-icons/ng-icons) | 612 | TypeScript | Biblioteca de ícones para Angular |
| [CKGrafico/papanasi](https://github.com/CKGrafico/papanasi) | 601 | TypeScript | Componentes UI que funcionam em Angular, React, Vue, Svelte e Web Components. |
| [xiaoluoboding/vue-command-palette](https://github.com/xiaoluoboding/vue-command-palette) | 588 | Vue | Paleta de comandos sem estilo para Vue. |
| [AlexBSoft/win95.css](https://github.com/AlexBSoft/win95.css) | 588 | HTML | Tema Windows 95/98 responsivo sobre Bootstrap |
| [koumoul-dev/vuetify-jsonschema-form](https://github.com/koumoul-dev/vuetify-jsonschema-form) | 579 | Vue | Gera formulários Vuetify a partir de JSON Schema |
| [tuchk4/storybook-readme](https://github.com/tuchk4/storybook-readme) | 540 | JavaScript | Addon Storybook que renderiza README em estilo GitHub. |
| [penpot/penpot-mcp](https://github.com/penpot/penpot-mcp) | 539 | TypeScript | Servidor MCP oficial do Penpot. |
| [destefanis/design-lint](https://github.com/destefanis/design-lint) | 522 | TypeScript | Plugin do Figma que aponta problemas de design |

### Interfaces gráficas (166)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [flutter/flutter](https://github.com/flutter/flutter) | 181.7k | Dart | Framework multiplataforma para apps mobile, desktop e web com uma base de código |
| [react/react-native](https://github.com/react/react-native) | 127.2k | C++ | Apps nativos iOS/Android com React |
| [ionic-team/ionic-framework](https://github.com/ionic-team/ionic-framework) | 52.8k | TypeScript | Toolkit multiplataforma para apps iOS, Android e PWA com HTML/CSS/JS |
| [streamlit/streamlit](https://github.com/streamlit/streamlit) | 46.9k | Python | Framework Python para criar dashboards e apps de dados rapidamente. |
| [charmbracelet/bubbletea](https://github.com/charmbracelet/bubbletea) | 46.1k | Go | Framework Go para interfaces bonitas no terminal |
| [gradio-app/gradio](https://github.com/gradio-app/gradio) | 44.4k | Python | Criar interfaces web e apps de ML só com Python |
| [GyulyVGC/sniffnet](https://github.com/GyulyVGC/sniffnet) | 44.1k | Rust | Monitor de tráfego de rede com interface gráfica em Rust |
| [DioxusLabs/dioxus](https://github.com/DioxusLabs/dioxus) | 40.2k | Rust | Apps web, desktop e mobile em Rust. |
| [Textualize/textual](https://github.com/Textualize/textual) | 37.9k | Python | Interfaces ricas em Python no terminal e no navegador |
| [emilk/egui](https://github.com/emilk/egui) | 32.9k | Rust | GUI imediata em Rust para web e desktop. |
| [iced-rs/iced](https://github.com/iced-rs/iced) | 32.3k | Rust | Biblioteca GUI multiplataforma para Rust inspirada no Elm. |
| [AvaloniaUI/Avalonia](https://github.com/AvaloniaUI/Avalonia) | 32k | C# | Apps desktop, mobile e WebAssembly em C#. |
| [fyne-io/fyne](https://github.com/fyne-io/fyne) | 28.9k | Go | Toolkit GUI multiplataforma em Go, estilo Material Design |
| [slint-ui/slint](https://github.com/slint-ui/slint) | 25.1k | Rust | Toolkit GUI declarativo multiplataforma. |
| [react-navigation/react-navigation](https://github.com/react-navigation/react-navigation) | 24.5k | TypeScript | Roteamento e navegação para apps React Native e web. |
| [dotnet/maui](https://github.com/dotnet/maui) | 23.3k | C# | Framework .NET para apps nativos multiplataforma mobile, tablet e desktop. |
| [redis/RedisDesktopManager](https://github.com/redis/RedisDesktopManager) | 23.2k | C++ | Interface gráfica para inspecionar e gerenciar bancos Redis |
| [react/react-native-web](https://github.com/react/react-native-web) | 22.2k | TypeScript | Componentes e APIs do React Native rodando na web. |
| [JetBrains/compose-multiplatform](https://github.com/JetBrains/compose-multiplatform) | 19.5k | Kotlin | Framework UI moderno em Kotlin para interfaces desktop, mobile e web. |
| [kivy/kivy](https://github.com/kivy/kivy) | 19k | Python | Framework Python de interface para desktop e celular |
| [nicbarker/clay](https://github.com/nicbarker/clay) | 18.6k | C | Biblioteca de layout de UI rápida em C. |
| [flet-dev/flet](https://github.com/flet-dev/flet) | 17.6k | Python | Apps web, mobile e desktop em tempo real só com Python |
| [microsoft/react-native-windows](https://github.com/microsoft/react-native-windows) | 17.4k | C++ | Apps Windows nativos com React Native |
| [zauberzeug/nicegui](https://github.com/zauberzeug/nicegui) | 16.4k | Python | Interfaces web em Python puro |
| [react-native-maps/react-native-maps](https://github.com/react-native-maps/react-native-maps) | 16k | TypeScript | Componente de mapa nativo para React Native |
| [hoffstadt/DearPyGui](https://github.com/hoffstadt/DearPyGui) | 15.7k | C++ | Toolkit GUI rápido em Python baseado em Dear ImGui, ótimo para ferramentas. |
| [FaridSafi/react-native-gifted-chat](https://github.com/FaridSafi/react-native-gifted-chat) | 14.5k | TypeScript | UI de chat completa para React Native. |
| [vurtun/nuklear](https://github.com/vurtun/nuklear) | 14k | C | Biblioteca GUI em C de um único header, ideal para jogos e ferramentas |
| [PySimpleGUI/PySimpleGUI](https://github.com/PySimpleGUI/PySimpleGUI) | 13.8k | Python | Criar janelas em Python de forma simples e intuitiva |
| [TomSchimansky/CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) | 13.7k | Python | Tkinter moderno e personalizável em Python. |
| [wix/react-native-navigation](https://github.com/wix/react-native-navigation) | 13.2k | MDX | Navegação nativa completa para React Native |
| [Juanpe/SkeletonView](https://github.com/Juanpe/SkeletonView) | 12.9k | Swift | Telas skeleton elegantes em Swift/iOS enquanto o conteúdo carrega. |
| [coil-kt/coil](https://github.com/coil-kt/coil) | 12k | Kotlin | Carregamento de imagens para Android e Compose Multiplatform |
| [Immediate-Mode-UI/Nuklear](https://github.com/Immediate-Mode-UI/Nuklear) | 11.6k | C | GUI immediate-mode em C de um único header, ideal p/ jogos |
| [tui-cs/Terminal.Gui](https://github.com/tui-cs/Terminal.Gui) | 11.3k | C# | Toolkit de interface de terminal multiplataforma em .NET |
| [kivy/python-for-android](https://github.com/kivy/python-for-android) | 9k | Python | Transforma app Python em APK Android |
| [wcandillon/react-native-skia](https://github.com/wcandillon/react-native-skia) | 8.8k | TypeScript | Gráficos 2D de alta performance em React Native com Skia/WebGPU |
| [reactiveui/ReactiveUI](https://github.com/reactiveui/ReactiveUI) | 8.6k | C# | Framework MVVM reativo multiplataforma para .NET |
| [Squirrel/Squirrel.Windows](https://github.com/Squirrel/Squirrel.Windows) | 8k | C++ | Instalação e atualização de apps Windows. |
| [electron/fiddle](https://github.com/electron/fiddle) | 7.8k | TypeScript | Playground para experimentar com Electron |
| [TheWidlarzGroup/react-native-video](https://github.com/TheWidlarzGroup/react-native-video) | 7.8k | TypeScript | Componente de vídeo para React Native |
| [wxWidgets/wxWidgets](https://github.com/wxWidgets/wxWidgets) | 7.3k | C++ | GUI C++ multiplataforma com visual nativo. |
| [react-native-webview/react-native-webview](https://github.com/react-native-webview/react-native-webview) | 7.2k | TypeScript | WebView multiplataforma para React Native |
| [electron/forge](https://github.com/electron/forge) | 7.2k | TypeScript | Build e publicação de apps Electron. |
| [lxn/walk](https://github.com/lxn/walk) | 7.1k | Go | Toolkit GUI Windows para Go |
| [ChenYilong/CYLTabBarController](https://github.com/ChenYilong/CYLTabBarController) | 7.1k | Swift | Barra de abas animada multiplataforma. |
| [wasabeef/richeditor-android](https://github.com/wasabeef/richeditor-android) | 6.3k | Java | Editor de texto rico WYSIWYG para Android |
| [sshahine/JFoenix](https://github.com/sshahine/JFoenix) | 6.3k | Java | Componentes Material Design para JavaFX |
| [yarolegovich/DiscreteScrollView](https://github.com/yarolegovich/DiscreteScrollView) | 5.8k | Java | Lista rolável animada para Android. |
| [dotnet/SkiaSharp](https://github.com/dotnet/SkiaSharp) | 5.7k | C# | API gráfica 2D multiplataforma .NET sobre o Skia |
| [alex8088/electron-vite](https://github.com/alex8088/electron-vite) | 5.7k | TypeScript | Build rápido de apps Electron com Vite |
| [beeware/toga](https://github.com/beeware/toga) | 5.4k | Python | Toolkit Python com janelas nativas de cada sistema |
| [raysan5/raygui](https://github.com/raysan5/raygui) | 5.3k | C | GUI imediata simples do ecossistema raylib, ótima para jogos |
| [Kyant0/AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass) | 5.2k | Kotlin | Efeito liquid glass para Compose Multiplatform |
| [tauri-apps/wry](https://github.com/tauri-apps/wry) | 5.1k | Rust | WebView multiplataforma em Rust, base do Tauri |
| [react-native-webrtc/react-native-webrtc](https://github.com/react-native-webrtc/react-native-webrtc) | 5k | Java | Vídeo e voz WebRTC no React Native. |
| [squidowl/halloy](https://github.com/squidowl/halloy) | 4.7k | Rust | Cliente IRC desktop em Rust, bom exemplo de app GUI moderno |
| [thedmd/imgui-node-editor](https://github.com/thedmd/imgui-node-editor) | 4.6k | C++ | Editor de nós visual para Dear ImGui, ideal para ferramentas de jogo e shaders. |
| [flutter-webrtc/flutter-webrtc](https://github.com/flutter-webrtc/flutter-webrtc) | 4.5k | C++ | WebRTC para Flutter mobile, desktop e web. |
| [owu/wsl-dashboard](https://github.com/owu/wsl-dashboard) | 4.3k | Rust | Gerenciador gráfico leve de distribuições WSL no Windows |
| [wang-bin/QtAV](https://github.com/wang-bin/QtAV) | 4.3k | C++ | Reprodução multimídia Qt com FFmpeg. |
| [CedricGuillemet/ImGuizmo](https://github.com/CedricGuillemet/ImGuizmo) | 4.1k | C++ | Gizmo 3D immediate-mode para editores com Dear ImGui |
| [NativePHP/laravel](https://github.com/NativePHP/laravel) | 3.9k | PHP | Empacota apps Laravel como aplicativos nativos desktop e mobile. |
| [scalessec/Toast-Swift](https://github.com/scalessec/Toast-Swift) | 3.8k | Swift | Notificações toast simples para apps iOS em Swift. |
| [CommunityToolkit/dotnet](https://github.com/CommunityToolkit/dotnet) | 3.8k | C# | Helpers e APIs .NET agnósticos de plataforma de UI |
| [redox-os/orbtk](https://github.com/redox-os/orbtk) | 3.8k | Rust | Toolkit de interface em Rust |
| [paceholder/nodeeditor](https://github.com/paceholder/nodeeditor) | 3.7k | C++ | Editor de nós Qt para programação dataflow |
| [edvin/tornadofx](https://github.com/edvin/tornadofx) | 3.6k | Kotlin | Framework JavaFX leve para Kotlin, interfaces desktop na JVM. |
| [setchi/FancyScrollView](https://github.com/setchi/FancyScrollView) | 3.5k | C# | Scroll view animada e flexível para Unity |
| [zlgopen/awtk](https://github.com/zlgopen/awtk) | 3.3k | C | Toolkit GUI multiplataforma, inclusive embarcado. |
| [Textualize/frogmouth](https://github.com/Textualize/frogmouth) | 3.3k | Python | Navegador de Markdown no terminal |
| [openjdk/jfx](https://github.com/openjdk/jfx) | 3.3k | C++ | Desenvolvimento principal do JavaFX |
| [pedroCabrera/PyFlow](https://github.com/pedroCabrera/PyFlow) | 3.2k | Python | Scripting visual por nós para Python, estilo Blueprint |
| [adrielcafe/voyager](https://github.com/adrielcafe/voyager) | 3.1k | Kotlin | Navegação para Compose Multiplatform. |
| [imgui-rs/imgui-rs](https://github.com/imgui-rs/imgui-rs) | 3.1k | Rust | Bindings Rust do Dear ImGui para ferramentas e debug de jogos |
| [singerdmx/flutter-quill](https://github.com/singerdmx/flutter-quill) | 2.9k | Dart | Editor de texto rico para Flutter |
| [chrisbanes/haze](https://github.com/chrisbanes/haze) | 2.8k | Kotlin | Blur de fundo para Compose Multiplatform |
| [CommunityToolkit/Maui](https://github.com/CommunityToolkit/Maui) | 2.7k | C# | Toolkit comunitário com controles e comportamentos extras para .NET MAUI. |
| [JetBrains/skija](https://github.com/JetBrains/skija) | 2.7k | Java | Bindings Java da biblioteca gráfica Skia. |
| [Nelarius/imnodes](https://github.com/Nelarius/imnodes) | 2.5k | C++ | Editor de nós pequeno e sem dependências para Dear ImGui. |
| [kivymd/KivyMD](https://github.com/kivymd/KivyMD) | 2.5k | Python | Widgets Material Design para apps Kivy multiplataforma |
| [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | 2.5k | Rust | Apps desktop nativos em Rust renderizados na CPU |
| [vizia/vizia](https://github.com/vizia/vizia) | 2.4k | Rust | GUI declarativa e reativa em Rust. |
| [wxFormBuilder/wxFormBuilder](https://github.com/wxFormBuilder/wxFormBuilder) | 2.4k | C++ | Construtor visual de GUI wxWidgets |
| [idursun/jjui](https://github.com/idursun/jjui) | 2.3k | Go | Interface de terminal para o controle de versão Jujutsu |
| [alejandroautalan/pygubu](https://github.com/alejandroautalan/pygubu) | 2.2k | Python | Construtor visual de interfaces Tkinter para Python |
| [microcharts-dotnet/Microcharts](https://github.com/microcharts-dotnet/Microcharts) | 2.1k | C# | Gráficos simples multiplataforma em .NET |
| [gabdube/native-windows-gui](https://github.com/gabdube/native-windows-gui) | 2.1k | Rust | Toolkit GUI Windows leve em Rust |
| [compose-miuix-ui/miuix](https://github.com/compose-miuix-ui/miuix) | 2.1k | Kotlin | Biblioteca de UI para Compose Multiplatform com visual refinado. |
| [irihitech/Semi.Avalonia](https://github.com/irihitech/Semi.Avalonia) | 2k | C# | Tema Semi Design para Avalonia UI |
| [codenameone/CodenameOne](https://github.com/codenameone/CodenameOne) | 2k | Java | Apps nativos iOS, Android e desktop a partir de Java |
| [cjwirth/RichEditorView](https://github.com/cjwirth/RichEditorView) | 1.9k | Swift | Editor de texto rico embutível em apps iOS |
| [jchanvfx/NodeGraphQt](https://github.com/jchanvfx/NodeGraphQt) | 1.9k | Python | Framework de interface de grafos de nós em Python com Qt |
| [rust-skia/rust-skia](https://github.com/rust-skia/rust-skia) | 1.8k | Rust | Bindings Rust da biblioteca gráfica Skia. |
| [tauri-apps/create-tauri-app](https://github.com/tauri-apps/create-tauri-app) | 1.7k | Rust | Criar projeto Tauri novo com um comando |
| [golang-ui/nuklear](https://github.com/golang-ui/nuklear) | 1.6k | C | Bindings Go para a biblioteca GUI nuklear em C, leve para ferramentas e jogos. |
| [irihitech/Ursa.Avalonia](https://github.com/irihitech/Ursa.Avalonia) | 1.6k | C# | Biblioteca de UI empresarial para apps Avalonia multiplataforma |
| [pyimgui/pyimgui](https://github.com/pyimgui/pyimgui) | 1.5k | Cython | Bindings Python para Dear ImGui |
| [rive-app/rive-flutter](https://github.com/rive-app/rive-flutter) | 1.5k | Dart | Runtime Flutter para animações interativas Rive em UI e jogos. |
| [aiekick/ImGuiFileDialog](https://github.com/aiekick/ImGuiFileDialog) | 1.5k | C++ | Diálogo de arquivos completo para Dear ImGui |
| [juliettef/IconFontCppHeaders](https://github.com/juliettef/IconFontCppHeaders) | 1.5k | C | Headers de fontes de ícones para C/C++, C#, Python, Rust e Go |
| [Textualize/textual-web](https://github.com/Textualize/textual-web) | 1.5k | Python | Roda TUIs e terminais no navegador |
| [visualfc/goqt](https://github.com/visualfc/goqt) | 1.5k | Go | Bindings Go para o framework multiplataforma Qt. |
| [Samsung/rlottie](https://github.com/Samsung/rlottie) | 1.5k | C++ | Biblioteca C++ leve para tocar animações Lottie |
| [pthom/imgui_bundle](https://github.com/pthom/imgui_bundle) | 1.4k | Python | Apps interativos Python/C++ desktop, mobile e web com Dear ImGui |
| [ArthurHub/HTML-Renderer](https://github.com/ArthurHub/HTML-Renderer) | 1.4k | C# | Renderiza HTML em controles .NET e PDF. |
| [yatli/fvim](https://github.com/yatli/fvim) | 1.4k | F# | Interface gráfica multiplataforma para Neovim em Avalonia |
| [SFML/imgui-sfml](https://github.com/SFML/imgui-sfml) | 1.4k | C++ | Dear ImGui integrado ao SFML para ferramentas de jogo |
| [enkisoftware/imgui_markdown](https://github.com/enkisoftware/imgui_markdown) | 1.4k | C++ | Markdown dentro do Dear ImGui. |
| [FXMisc/RichTextFX](https://github.com/FXMisc/RichTextFX) | 1.3k | Java | Área de texto rico avançada para JavaFX |
| [fabulous-dev/Fabulous](https://github.com/fabulous-dev/Fabulous) | 1.3k | F# | Interface declarativa F# para celular e desktop |
| [xvrh/lottie-flutter](https://github.com/xvrh/lottie-flutter) | 1.3k | Dart | Player Lottie nativo em Dart/Flutter |
| [fsprojects/Avalonia.FuncUI](https://github.com/fsprojects/Avalonia.FuncUI) | 1.3k | F# | Interfaces Avalonia em F# no estilo funcional |
| [stdware/qwindowkit](https://github.com/stdware/qwindowkit) | 1.2k | C++ | Janelas sem moldura multiplataforma para Qt |
| [mikepenz/multiplatform-markdown-renderer](https://github.com/mikepenz/multiplatform-markdown-renderer) | 1.2k | Kotlin | Renderizador Markdown para Kotlin Multiplatform com Compose. |
| [ocornut/imgui_club](https://github.com/ocornut/imgui_club) | 1.2k | C | Extensões extras para a interface Dear ImGui |
| [1j01/textual-paint](https://github.com/1j01/textual-paint) | 1.1k | Python | MS Paint completo rodando no terminal com Textual |
| [jfilter/react-native-onboarding-swiper](https://github.com/jfilter/react-native-onboarding-swiper) | 1.1k | JavaScript | Onboarding deslizável para apps React Native |
| [alejandroautalan/pygubu-designer](https://github.com/alejandroautalan/pygubu-designer) | 1.1k | Python | Designer visual de GUI Tkinter |
| [flyover/imgui-js](https://github.com/flyover/imgui-js) | 1.1k | TypeScript | Bindings JavaScript/TypeScript do Dear ImGui via Emscripten, GUI de jogo na web. |
| [kordamp/bootstrapfx](https://github.com/kordamp/bootstrapfx) | 1k | Java | Estilo Bootstrap para JavaFX. |
| [kas-gui/kas](https://github.com/kas-gui/kas) | 1k | Rust | Toolkit GUI em Rust com layout declarativo |
| [p-e-w/plotinus](https://github.com/p-e-w/plotinus) | 1k | Vala | Paleta de comandos pesquisável para apps GTK |
| [margelo/react-native-skottie](https://github.com/margelo/react-native-skottie) | 1k | C++ | Animações Lottie eficientes no React Native via Skia |
| [KevinnZou/compose-webview-multiplatform](https://github.com/KevinnZou/compose-webview-multiplatform) | 1k | Kotlin | WebView para Compose Multiplatform em Android, iOS e desktop. |
| [aarzilli/nucular](https://github.com/aarzilli/nucular) | 995 | Go | Toolkit GUI imediato para Go, estilo Nuklear |
| [pop-os/libcosmic](https://github.com/pop-os/libcosmic) | 989 | Rust | Toolkit de GUI para apps do ambiente COSMIC em Rust |
| [jithurjacob/Windows-10-Toast-Notifications](https://github.com/jithurjacob/Windows-10-Toast-Notifications) | 988 | Python | Notificações toast do Windows a partir de Python. |
| [arnaudmiribel/streamlit-extras](https://github.com/arnaudmiribel/streamlit-extras) | 971 | Python | Componentes reutilizáveis extras para Streamlit |
| [CSolanaM/SkeletonUI](https://github.com/CSolanaM/SkeletonUI) | 968 | Swift | Animações skeleton de carregamento em SwiftUI |
| [dotnet-bluetooth-le/dotnet-bluetooth-le](https://github.com/dotnet-bluetooth-le/dotnet-bluetooth-le) | 958 | C# | Plugin Bluetooth LE para .NET/MAUI multiplataforma |
| [KDAB/KDDockWidgets](https://github.com/KDAB/KDDockWidgets) | 953 | C++ | Janelas encaixáveis avançadas para apps Qt |
| [wxik/react-native-rich-editor](https://github.com/wxik/react-native-rich-editor) | 942 | JavaScript | Editor de texto rico leve para React Native |
| [Tlaster/PreCompose](https://github.com/Tlaster/PreCompose) | 932 | Kotlin | Navegação e estado para Compose Multiplatform |
| [lrstanley/bubblezone](https://github.com/lrstanley/bubblezone) | 927 | Go | Rastreamento de mouse para TUIs BubbleTea |
| [ghaerr/microwindows](https://github.com/ghaerr/microwindows) | 882 | C | Sistema de janelas Nano-X para dispositivos embarcados |
| [kivy/kivy-ios](https://github.com/kivy/kivy-ios) | 858 | Python | Compila Python e Kivy para apps iOS |
| [SpaiR/imgui-java](https://github.com/SpaiR/imgui-java) | 830 | Java | Bindings Java do Dear ImGui |
| [NimbleMarkets/ntcharts](https://github.com/NimbleMarkets/ntcharts) | 825 | Go | Gráficos de terminal para BubbleTea |
| [specta-rs/tauri-specta](https://github.com/specta-rs/tauri-specta) | 824 | Rust | Comandos Tauri totalmente tipados entre Rust e frontend |
| [ranesr/SwiftIcons](https://github.com/ranesr/SwiftIcons) | 803 | Swift | Biblioteca Swift para usar fontes de ícones em apps iOS. |
| [skia4delphi/skia4delphi](https://github.com/skia4delphi/skia4delphi) | 796 | Pascal | API gráfica 2D multiplataforma Skia para Delphi |
| [simonkrauter/NiGui](https://github.com/simonkrauter/NiGui) | 791 | Nim | Toolkit GUI desktop multiplataforma em Nim |
| [kotcrab/vis-ui](https://github.com/kotcrab/vis-ui) | 773 | Java | Toolkit de UI para jogos libGDX, menus e HUDs |
| [rafallopatka/ToastNotifications](https://github.com/rafallopatka/ToastNotifications) | 764 | C# | Notificações toast ricas e configuráveis para WPF |
| [wieslawsoltes/Svg.Skia](https://github.com/wieslawsoltes/Svg.Skia) | 758 | C# | Renderização SVG com Skia em .NET. |
| [guark/guark](https://github.com/guark/guark) | 754 | Go | Apps desktop em Go com interface web Vue/React. |
| [Chaintech-Network/ComposeMultiplatformMediaPlayer](https://github.com/Chaintech-Network/ComposeMultiplatformMediaPlayer) | 742 | Kotlin | Player de mídia para Compose Multiplatform |
| [blitzarx1/egui_graphs](https://github.com/blitzarx1/egui_graphs) | 720 | Rust | Widget de grafos interativos para egui em Rust |
| [Federerer/Notifications.Wpf](https://github.com/Federerer/Notifications.Wpf) | 717 | C# | Notificações toast para aplicativos WPF em C#. |
| [terrakok/Compose-Multiplatform-Wizard](https://github.com/terrakok/Compose-Multiplatform-Wizard) | 714 | Kotlin | Gerador de projeto Compose Multiplatform |
| [gonzalonunez/Skeleton](https://github.com/gonzalonunez/Skeleton) | 687 | Swift | Skeleton screens animadas para apps iOS em Swift |
| [lucasmerlin/hello_egui](https://github.com/lucasmerlin/hello_egui) | 683 | Rust | Coleção de crates úteis para a GUI egui em Rust |
| [utelle/wxsqlite3](https://github.com/utelle/wxsqlite3) | 655 | C | SQLite integrado a apps wxWidgets. |
| [anhosh/egui_dock](https://github.com/anhosh/egui_dock) | 654 | Rust | Janelas encaixáveis para a GUI egui em Rust |
| [orhun/flawz](https://github.com/orhun/flawz) | 624 | Rust | Interface de terminal para navegar vulnerabilidades CVE |
| [jarvisteach/appJar](https://github.com/jarvisteach/appJar) | 610 | Python | GUIs Tkinter simples em Python. |
| [gusgard/react-native-swiper-flatlist](https://github.com/gusgard/react-native-swiper-flatlist) | 602 | TypeScript | Carrossel swiper para React Native com FlatList |
| [Akascape/py-window-styles](https://github.com/Akascape/py-window-styles) | 600 | Python | Temas Windows 11 para janelas Python |
| [AvaloniaUI/Citrus.Avalonia](https://github.com/AvaloniaUI/Citrus.Avalonia) | 596 | C# | Temas e estilos modernos para controles Avalonia |
| [accntech/shad-ui](https://github.com/accntech/shad-ui) | 593 | C# | Biblioteca UI Avalonia inspirada em shadcn para apps desktop .NET. |
| [raysan5/rfxgen](https://github.com/raysan5/rfxgen) | 531 | C | Gerador de efeitos sonoros simples do autor do raylib, ferramenta GUI para jogos. |
| [pyloid/pyloid](https://github.com/pyloid/pyloid) | 516 | Python | Apps desktop web em Python, estilo Electron. |
| [AvaloniaCommunity/Avalonia.Markup.Declarative](https://github.com/AvaloniaCommunity/Avalonia.Markup.Declarative) | 513 | C# | UI declarativa em C# para Avalonia |
| [emilk/egui_plot](https://github.com/emilk/egui_plot) | 502 | Rust | Biblioteca de gráficos 2D em Rust para interfaces egui. |
| [ggerganov/imgui-ws](https://github.com/ggerganov/imgui-ws) | 500 | C++ | Dear ImGui servido via WebSockets |

### Backend, hosting e APIs (398)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [vercel/next.js](https://github.com/vercel/next.js) | 144.1k | JavaScript | Framework React full-stack p/ site do jogo, páginas, API routes e deploy na Vercel. |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | 105.6k | Python | Framework Python rápido para APIs REST com validação e docs automáticas. |
| [gin-gonic/gin](https://github.com/gin-gonic/gin) | 89.8k | Go | Framework HTTP rápido em Go para APIs REST |
| [laravel/laravel](https://github.com/laravel/laravel) | 85.6k | Blade | Framework PHP completo para aplicações web. |
| [spring-projects/spring-boot](https://github.com/spring-projects/spring-boot) | 82k | Java | Framework Java para aplicações e serviços prontos para produção |
| [caddyserver/caddy](https://github.com/caddyserver/caddy) | 80.3k | Go | Servidor web rápido com HTTPS automático, ótimo reverse proxy |
| [elastic/elasticsearch](https://github.com/elastic/elasticsearch) | 79.6k | Java | Motor de busca distribuído e RESTful |
| [redis/redis](https://github.com/redis/redis) | 78.1k | C | Cache e banco em memória rápido para dados em tempo real |
| [nestjs/nest](https://github.com/nestjs/nest) | 77.3k | TypeScript | Framework Node estruturado p/ backend grande. |
| [pallets/flask](https://github.com/pallets/flask) | 73.7k | Python | Microframework Python simples para aplicações e APIs web. |
| [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) | 70k | C | Processamento de áudio e vídeo: converter, cortar e transmitir |
| [coollabsio/coolify](https://github.com/coollabsio/coolify) | 68.5k | PHP | Deploy self-hosted de site/API/banco num servidor seu. |
| [minio/minio](https://github.com/minio/minio) | 61.2k | Go | Storage S3 self-hosted p/ asset/save. |
| [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) | 60.3k | Rust | Motor de busca rápido via API para sites e apps |
| [prisma/orm](https://github.com/prisma/orm) | 47.8k | TypeScript | ORM TypeScript p/ banco do jogo (contas, ranking, save) com queries tipadas em vez de SQL cru. |
| [serverless/serverless](https://github.com/serverless/serverless) | 46.9k | JavaScript | Framework serverless p/ subir funções de backend do jogo (AWS Lambda e outros) sem servidor fixo. |
| [grpc/grpc](https://github.com/grpc/grpc) | 45.5k | C++ | RPC de alta performance entre serviços, com clientes em várias linguagens |
| [colinhacks/zod](https://github.com/colinhacks/zod) | 44.6k | TypeScript | Validação de dados/schema; nunca confiar no cliente. |
| [Kong/kong](https://github.com/Kong/kong) | 44.5k | Lua | API gateway p/ proteger backend do jogo com autenticação, rate limit e roteamento. |
| [PostHog/posthog](https://github.com/PostHog/posthog) | 41.7k | Python | Analytics de produto open-source (funil, retenção). |
| [gofiber/fiber](https://github.com/gofiber/fiber) | 41.1k | Go | Framework web rápido em Go. |
| [trpc/trpc](https://github.com/trpc/trpc) | 41k | TypeScript | API tipada de ponta a ponta sem escrever schema REST. |
| [umami-software/umami](https://github.com/umami-software/umami) | 40.9k | TypeScript | Analytics web privacy-first self-hosted ou cloud: tráfego, comportamento e conversão do site do jogo sem cookies. |
| [pingcap/tidb](https://github.com/pingcap/tidb) | 40.8k | Go | Banco de dados distribuído compatível com MySQL, com transações ACID e busca vetorial, p/ backend de jogo que cresce. |
| [directus/directus](https://github.com/directus/directus) | 39k | TypeScript | Backend headless que transforma o banco em CMS e APIs |
| [dotnet/aspnetcore](https://github.com/dotnet/aspnetcore) | 38.6k | C# | Framework web multiplataforma da Microsoft. |
| [fastify/fastify](https://github.com/fastify/fastify) | 37.5k | JavaScript | Framework Node rápido p/ API/servidor de jogo. |
| [rustfs/rustfs](https://github.com/rustfs/rustfs) | 37.4k | Rust | Storage de objetos compatível com S3 e self-hosted, para guardar assets, saves e uploads do jogo. |
| [typeorm/typeorm](https://github.com/typeorm/typeorm) | 36.7k | TypeScript | ORM TypeScript/Node p/ contas, ranking e saves em Postgres, MySQL ou SQLite. |
| [seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs) | 36.7k | Go | Storage distribuído compatível com S3 para guardar assets, saves e uploads do jogo em escala. |
| [drizzle-team/drizzle-orm](https://github.com/drizzle-team/drizzle-orm) | 36.6k | TypeScript | ORM TypeScript leve e type-safe p/ Postgres/MySQL/SQLite; camada de banco do servidor do jogo. |
| [NginxProxyManager/nginx-proxy-manager](https://github.com/NginxProxyManager/nginx-proxy-manager) | 35.1k | JavaScript | Interface simples para gerenciar proxies reversos Nginx em Docker. |
| [nginx/nginx](https://github.com/nginx/nginx) | 34.6k | C | Servidor web e proxy reverso. |
| [apache/kafka](https://github.com/apache/kafka) | 34.5k | Java | Streaming de eventos distribuído em larga escala |
| [honojs/hono](https://github.com/honojs/hono) | 33.5k | TypeScript | Framework web leve p/ edge/serverless (API do jogo). |
| [surrealdb/surrealdb](https://github.com/surrealdb/surrealdb) | 33.5k | Rust | Banco documento-grafo distribuído p/ web em tempo real; alternativa p/ estado e dados do jogo. |
| [lovell/sharp](https://github.com/lovell/sharp) | 32.9k | JavaScript | Redimensionar e converter imagens rápido no Node.js |
| [vercel/swr](https://github.com/vercel/swr) | 32.5k | TypeScript | Hooks React de busca/cache de dados; ranking, perfil e inventário no site do jogo. |
| [dokku/dokku](https://github.com/dokku/dokku) | 32.3k | Go | PaaS self-hosted estilo Heroku num VPS seu. |
| [vercel/turborepo](https://github.com/vercel/turborepo) | 31.5k | Rust | Monorepo rápido p/ jogo + site + API juntos. |
| [better-auth/better-auth](https://github.com/better-auth/better-auth) | 31.2k | TypeScript | Framework de autenticação completo para contas de jogador: login, sessão e provedores sociais. |
| [sequelize/sequelize](https://github.com/sequelize/sequelize) | 30.4k | TypeScript | ORM Node maduro p/ banco relacional do jogo, com migrations e transações. |
| [encode/django-rest-framework](https://github.com/encode/django-rest-framework) | 30.3k | Python | APIs web REST para Django |
| [authelia/authelia](https://github.com/authelia/authelia) | 30k | Go | Portal de login único (SSO) com autenticação multifator p/ proteger painel e contas do jogo. |
| [celery/celery](https://github.com/celery/celery) | 29.4k | Python | Fila de tarefas distribuídas em Python |
| [nextauthjs/next-auth](https://github.com/nextauthjs/next-auth) | 28.4k | TypeScript | Autenticação para Next.js/web, caminho padrão de conta e sessão em jogo hospedado na Vercel. |
| [tokio-rs/axum](https://github.com/tokio-rs/axum) | 28.3k | Rust | Framework HTTP ergonômico em Rust, do ecossistema Tokio |
| [digitalocean/nginxconfig.io](https://github.com/digitalocean/nginxconfig.io) | 28.2k | JavaScript | Gerador de configuração NGINX segura p/ hospedar site/API do jogo em VPS. |
| [typesense/typesense](https://github.com/typesense/typesense) | 27.3k | C++ | Busca rápida tolerante a erros, alternativa ao Algolia |
| [openfaas/faas](https://github.com/openfaas/faas) | 26.3k | Go | Funções serverless self-hosted; rodar lógica de backend (ranking, webhook) sem gerenciar servidor. |
| [pulumi/pulumi](https://github.com/pulumi/pulumi) | 26k | Go | Infraestrutura como código p/ provisionar servidor, banco e hosting do jogo de forma reproduzível. |
| [actix/actix-web](https://github.com/actix/actix-web) | 25k | Rust | Framework web Rust extremamente rápido |
| [redisson/redisson](https://github.com/redisson/redisson) | 24.4k | Java | Cliente Redis/Valkey para Java com filas, locks e estruturas distribuídas |
| [neondatabase/neon](https://github.com/neondatabase/neon) | 23.5k | Rust | Postgres serverless com branching e escala a zero; alternativa/complemento de banco ao Supabase. |
| [openobserve/openobserve](https://github.com/openobserve/openobserve) | 23.5k | TypeScript | Observabilidade open-source: logs, métricas e traces p/ monitorar servidor do jogo. |
| [grpc/grpc-go](https://github.com/grpc/grpc-go) | 23.1k | Go | Implementação gRPC em Go |
| [redis/go-redis](https://github.com/redis/go-redis) | 22.3k | Go | Cliente Redis para Go |
| [vitessio/vitess](https://github.com/vitessio/vitess) | 21.5k | Go | Clusterização e escala horizontal de MySQL |
| [parse-community/parse-server](https://github.com/parse-community/parse-server) | 21.4k | JavaScript | Backend open-source Node/Express com usuários, banco e push p/ jogo online. |
| [grpc-ecosystem/grpc-gateway](https://github.com/grpc-ecosystem/grpc-gateway) | 20k | Go | Gera proxy JSON/REST a partir de serviços gRPC seguindo a especificação HTTP. |
| [shadcn-ui/taxonomy](https://github.com/shadcn-ui/taxonomy) | 19.3k | TypeScript | App completo em Next.js (App Router e Server Components) para estudar a estrutura de um site de jogo moderno. |
| [redis/node-redis](https://github.com/redis/node-redis) | 17.6k | TypeScript | Cliente oficial Redis para Node.js, cache e filas em tempo real. |
| [tursodatabase/libsql](https://github.com/tursodatabase/libsql) | 17.5k | C | SQLite distribuído (Turso) p/ banco na edge. |
| [apache/apisix](https://github.com/apache/apisix) | 17.5k | Lua | API gateway cloud-native p/ proteger e rotear as APIs do jogo. |
| [emqx/emqx](https://github.com/emqx/emqx) | 17k | Erlang | Broker MQTT escalável para IoT e tempo real |
| [triggerdotdev/trigger.dev](https://github.com/triggerdotdev/trigger.dev) | 17k | TypeScript | Jobs e workflows duráveis em background: ranking, e-mail, recompensa e tarefas agendadas do jogo. |
| [pion/webrtc](https://github.com/pion/webrtc) | 17k | Go | WebRTC puro em Go para vídeo e dados em tempo real |
| [vercel/vercel](https://github.com/vercel/vercel) | 16.8k | TypeScript | CLI/plataforma Vercel p/ publicar site e funções serverless do jogo. |
| [casdoor/casdoor](https://github.com/casdoor/casdoor) | 15.1k | Go | Servidor de identidade/auth open-source com OAuth, OIDC, MFA e WebAuthn p/ contas de jogador. |
| [logto-io/logto](https://github.com/logto-io/logto) | 15.1k | TypeScript | Infraestrutura de autenticação OIDC/OAuth 2.1 com SSO e RBAC para contas e permissões. |
| [vercel/satori](https://github.com/vercel/satori) | 14.3k | TypeScript | Converte HTML/CSS em SVG/imagem; gerar card de compartilhamento e imagem social do jogo no servidor. |
| [QuestPDF/QuestPDF](https://github.com/QuestPDF/QuestPDF) | 14.2k | C# | Geração de PDFs com layouts complexos em C# |
| [arut/nginx-rtmp-module](https://github.com/arut/nginx-rtmp-module) | 14k | C | Servidor de streaming de vídeo RTMP/HLS sobre Nginx |
| [rabbitmq/rabbitmq-server](https://github.com/rabbitmq/rabbitmq-server) | 14k | JavaScript | Servidor de filas de mensagens RabbitMQ |
| [apollographql/apollo-server](https://github.com/apollographql/apollo-server) | 14k | TypeScript | Servidor GraphQL pronto para produção em JavaScript |
| [modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) | 14k | TypeScript | SDK oficial TypeScript para servidores e clientes MCP. |
| [QwikDev/partytown](https://github.com/QwikDev/partytown) | 13.8k | TypeScript | Move scripts de terceiros para web worker, deixando a thread principal livre para o jogo. |
| [redis/redis-py](https://github.com/redis/redis-py) | 13.7k | Python | Cliente oficial de Redis para Python |
| [spatie/laravel-permission](https://github.com/spatie/laravel-permission) | 13k | PHP | Papéis e permissões no Laravel. |
| [convex/convex-backend](https://github.com/convex/convex-backend) | 12.9k | TypeScript | Backend reativo TypeScript com banco em tempo real. |
| [encoredev/encore](https://github.com/encoredev/encore) | 12.9k | Rust | Framework backend p/ publicar API do jogo na própria nuvem com segurança e escala. |
| [codecentric/spring-boot-admin](https://github.com/codecentric/spring-boot-admin) | 12.9k | Java | Painel de administração e monitoramento para apps Spring Boot |
| [SpartnerNL/Laravel-Excel](https://github.com/SpartnerNL/Laravel-Excel) | 12.7k | PHP | Importação e exportação Excel no Laravel. |
| [grpc/grpc-rust](https://github.com/grpc/grpc-rust) | 12.7k | Rust | Cliente e servidor gRPC nativo em Rust com async |
| [redis/jedis](https://github.com/redis/jedis) | 12.4k | Java | Cliente Redis para Java. |
| [sqlalchemy/sqlalchemy](https://github.com/sqlalchemy/sqlalchemy) | 12.4k | Python | Toolkit de banco de dados e ORM para Python |
| [invertase/react-native-firebase](https://github.com/invertase/react-native-firebase) | 12.3k | TypeScript | Firebase completo no React Native: auth, banco, storage e push no jogo mobile. |
| [provectus/kafka-ui](https://github.com/provectus/kafka-ui) | 12.3k | Java | Interface web open source para gerenciar clusters Apache Kafka. |
| [firebase/functions-samples](https://github.com/firebase/functions-samples) | 12.2k | JavaScript | Exemplos oficiais de Cloud Functions Firebase: auth, banco, storage e triggers. |
| [grpc/grpc-java](https://github.com/grpc/grpc-java) | 12.1k | Java | Implementação gRPC em Java |
| [tadata-org/fastapi_mcp](https://github.com/tadata-org/fastapi_mcp) | 12k | Python | Expõe endpoints FastAPI como ferramentas MCP. |
| [0xJacky/nginx-ui](https://github.com/0xJacky/nginx-ui) | 12k | Go | Interface web para configurar e monitorar o Nginx. |
| [openresty/lua-nginx-module](https://github.com/openresty/lua-nginx-module) | 11.8k | C | Lua dentro do NGINX para lógica no servidor. |
| [php/frankenphp](https://github.com/php/frankenphp) | 11.6k | Go | Servidor de aplicações PHP moderno, rápido e com suporte a workers. |
| [eclipse-mosquitto/mosquitto](https://github.com/eclipse-mosquitto/mosquitto) | 11.6k | C | Broker MQTT leve, ideal para jogos, IoT e mensagens em tempo real |
| [serverless/examples](https://github.com/serverless/examples) | 11.5k | JavaScript | Boilerplates serverless p/ API do jogo em AWS, Azure ou Google Cloud. |
| [z-song/laravel-admin](https://github.com/z-song/laravel-admin) | 11.1k | PHP | Interface administrativa completa para Laravel |
| [aws/chalice](https://github.com/aws/chalice) | 11.1k | Python | Microframework Python serverless na AWS p/ API leve do jogo sem gerenciar servidor. |
| [kkroening/ffmpeg-python](https://github.com/kkroening/ffmpeg-python) | 11k | Python | Bindings Python para FFmpeg com filtros complexos |
| [99designs/gqlgen](https://github.com/99designs/gqlgen) | 10.8k | Go | Servidor GraphQL em Go gerado a partir do schema |
| [helmetjs/helmet](https://github.com/helmetjs/helmet) | 10.8k | TypeScript | Headers de segurança HTTP p/ Express/Node. |
| [foliojs/pdfkit](https://github.com/foliojs/pdfkit) | 10.8k | JavaScript | Geração de PDF em JavaScript, no Node e no navegador |
| [vercel/micro](https://github.com/vercel/micro) | 10.6k | TypeScript | Microframework HTTP assíncrono da Vercel p/ microsserviços e APIs enxutas. |
| [Flagsmith/flagsmith](https://github.com/Flagsmith/flagsmith) | 10.6k | Python | Feature flags, configuração remota e experimentos self-hosted ou cloud |
| [pennersr/django-allauth](https://github.com/pennersr/django-allauth) | 10.4k | Python | Autenticação, cadastro e login social p/ backend Django do jogo. |
| [phpredis/phpredis](https://github.com/phpredis/phpredis) | 10.2k | C | Extensão PHP para Redis |
| [ClickHouse/ClickStack](https://github.com/ClickHouse/ClickStack) | 10.2k | TypeScript | Observabilidade open-source: logs, métricas, erros e replay de sessão do jogo online. |
| [gomodule/redigo](https://github.com/gomodule/redigo) | 9.8k | Go | Cliente Redis para Go |
| [loco-rs/loco](https://github.com/loco-rs/loco) | 9.8k | Rust | Framework Rust estilo Rails para projetos solo |
| [taskforcesh/bullmq](https://github.com/taskforcesh/bullmq) | 9.7k | TypeScript | Filas e processamento em lote com Redis ou PostgreSQL |
| [aws/serverless-application-model](https://github.com/aws/serverless-application-model) | 9.6k | Python | AWS SAM: definir e publicar backend serverless (funções e APIs) na AWS por template. |
| [aws-amplify/amplify-js](https://github.com/aws-amplify/amplify-js) | 9.6k | TypeScript | Biblioteca JS da AWS p/ auth, API, storage e hosting de app/jogo web. |
| [nhost/nhost](https://github.com/nhost/nhost) | 9.4k | TypeScript | Alternativa open-source ao Firebase com GraphQL, auth e storage. |
| [mikro-orm/mikro-orm](https://github.com/mikro-orm/mikro-orm) | 9.3k | TypeScript | ORM TypeScript para Node com Postgres, MySQL, SQLite e MongoDB; camada de banco do backend do jogo. |
| [firebase/flutterfire](https://github.com/firebase/flutterfire) | 9.3k | Dart | Plugins do Firebase para apps Flutter |
| [grpc/grpc-web](https://github.com/grpc/grpc-web) | 9.3k | JavaScript | gRPC para clientes web |
| [meetecho/janus-gateway](https://github.com/meetecho/janus-gateway) | 9.2k | C | Servidor WebRTC para vídeo, áudio e dados em tempo real |
| [artilleryio/artillery](https://github.com/artilleryio/artillery) | 9.1k | TypeScript | Teste de carga de API HTTP/GraphQL/WebSocket; simular muitos jogadores antes do lançamento. |
| [teamhanko/hanko](https://github.com/teamhanko/hanko) | 9.1k | Go | Autenticação open-source alternativa a Auth0/Clerk p/ contas de jogador. |
| [GoAdminGroup/go-admin](https://github.com/GoAdminGroup/go-admin) | 9k | Go | Framework Go para painel administrativo e visualização de dados |
| [getsentry/sentry-javascript](https://github.com/getsentry/sentry-javascript) | 8.8k | TypeScript | Monitoramento de erro em produção (jogo/site). |
| [growthbook/growthbook](https://github.com/growthbook/growthbook) | 8.7k | TypeScript | Feature flags, testes A/B e analytics de produto open-source para ligar/desligar recursos do jogo online. |
| [segmentio/kafka-go](https://github.com/segmentio/kafka-go) | 8.6k | Go | Cliente Kafka para Go |
| [tinyauthapp/tinyauth](https://github.com/tinyauthapp/tinyauth) | 8.6k | Go | Servidor leve de autenticação/autorização OpenID |
| [graphql-hive/graphql-yoga](https://github.com/graphql-hive/graphql-yoga) | 8.5k | TypeScript | Servidor GraphQL fácil de configurar e performático |
| [openapi-ts/openapi-typescript](https://github.com/openapi-ts/openapi-typescript) | 8.5k | TypeScript | Gerar tipos TypeScript a partir de especificações OpenAPI |
| [fluent-ffmpeg/node-fluent-ffmpeg](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg) | 8.2k | JavaScript | API Node para processar vídeo com FFmpeg. |
| [SixLabors/ImageSharp](https://github.com/SixLabors/ImageSharp) | 8.1k | C# | Processamento de imagem 2D multiplataforma em .NET |
| [panva/jose](https://github.com/panva/jose) | 7.9k | TypeScript | JWT/JOSE seguro p/ token de sessão. |
| [midwayjs/midway](https://github.com/midwayjs/midway) | 7.8k | TypeScript | Framework Node serverless/full-stack p/ API do jogo em nuvem ou servidor próprio. |
| [supabase/realtime](https://github.com/supabase/realtime) | 7.7k | Elixir | Realtime do Supabase (broadcast, presença, mudanças no banco). |
| [labring/laf](https://github.com/labring/laf) | 7.5k | TypeScript | Plataforma cloud com funções, banco de dados e storage p/ backend do jogo. |
| [ixartz/SaaS-Boilerplate](https://github.com/ixartz/SaaS-Boilerplate) | 7.5k | TypeScript | Boilerplate Next.js com auth, papéis/permissões, banco e testes; esqueleto de conta e painel do jogo. |
| [Openpanel-dev/openpanel](https://github.com/Openpanel-dev/openpanel) | 7.4k | TypeScript | Analytics de produto open-source (alternativa ao Mixpanel) p/ medir retenção e funil do jogo. |
| [mher/flower](https://github.com/mher/flower) | 7.2k | Python | Monitor e painel web para filas de tarefas Celery |
| [deepstreamIO/deepstream.io](https://github.com/deepstreamIO/deepstream.io) | 7.2k | TypeScript | Servidor realtime de dados e eventos, opção para estado compartilhado e presença online. |
| [hexclave/hexclave](https://github.com/hexclave/hexclave) | 6.9k | TypeScript | Infraestrutura de usuários pronta: contas, auth e permissões p/ plugar no seu frontend/backend. |
| [flask-restful/flask-restful](https://github.com/flask-restful/flask-restful) | 6.9k | Python | Criação rápida de APIs REST com Flask |
| [grpc-ecosystem/go-grpc-middleware](https://github.com/grpc-ecosystem/go-grpc-middleware) | 6.8k | Go | Middlewares gRPC em Go: auth, log, retry e mais |
| [fastapi-users/fastapi-users](https://github.com/fastapi-users/fastapi-users) | 6.3k | Python | Gestão de usuários pronta para FastAPI |
| [express-validator/express-validator](https://github.com/express-validator/express-validator) | 6.2k | TypeScript | Middleware de validação para Express |
| [seredis/StackExchange.Redis](https://github.com/seredis/StackExchange.Redis) | 6.2k | C# | Cliente Redis de alto desempenho para .NET. |
| [pallets-eco/flask-admin](https://github.com/pallets-eco/flask-admin) | 6.1k | Python | Interface administrativa pronta para Flask |
| [elastic/go-elasticsearch](https://github.com/elastic/go-elasticsearch) | 6.1k | Go | Cliente oficial Go para Elasticsearch |
| [graphql-rust/juniper](https://github.com/graphql-rust/juniper) | 6k | Rust | Servidor GraphQL em Rust |
| [fullstorydev/grpcui](https://github.com/fullstorydev/grpcui) | 5.9k | JavaScript | Interface web interativa para testar serviços gRPC |
| [dpkp/kafka-python](https://github.com/dpkp/kafka-python) | 5.9k | Python | Cliente Kafka para Python |
| [arthenica/ffmpeg-kit](https://github.com/arthenica/ffmpeg-kit) | 5.9k | C | FFmpeg empacotado para Android, iOS, Flutter, React Native e desktop. |
| [middleapi/orpc](https://github.com/middleapi/orpc) | 5.8k | TypeScript | APIs type-safe em TypeScript entre cliente e servidor do jogo. |
| [redis/lettuce](https://github.com/redis/lettuce) | 5.8k | Java | Cliente Redis avançado para Java |
| [excalidraw/excalidraw-mcp](https://github.com/excalidraw/excalidraw-mcp) | 5.8k | TypeScript | Servidor MCP para criar diagramas Excalidraw a partir de agentes de IA. |
| [ChilliCream/graphql-platform](https://github.com/ChilliCream/graphql-platform) | 5.8k | C# | Servidor GraphQL Hot Chocolate e cliente para .NET |
| [kanidm/kanidm](https://github.com/kanidm/kanidm) | 5.7k | Rust | Plataforma de identidade segura e rápida (SSO, MFA) self-hosted em Rust. |
| [rmax/scrapy-redis](https://github.com/rmax/scrapy-redis) | 5.7k | Python | Componentes baseados em Redis para o Scrapy |
| [livebud/bud](https://github.com/livebud/bud) | 5.6k | JavaScript | Framework full-stack para Go |
| [domaindrivendev/Swashbuckle.AspNetCore](https://github.com/domaindrivendev/Swashbuckle.AspNetCore) | 5.5k | C# | Documentação Swagger automática para APIs ASP.NET Core |
| [pingdotgg/uploadthing](https://github.com/pingdotgg/uploadthing) | 5.4k | TypeScript | Upload de arquivo tipado p/ Next.js. |
| [elastic/elasticsearch-php](https://github.com/elastic/elasticsearch-php) | 5.3k | PHP | Cliente oficial PHP para busca e análise com Elasticsearch. |
| [elastic/elasticsearch-js](https://github.com/elastic/elasticsearch-js) | 5.3k | TypeScript | Cliente oficial do Elasticsearch para Node.js |
| [webrtc-rs/webrtc](https://github.com/webrtc-rs/webrtc) | 5.2k | Rust | WebRTC assíncrono em Rust. |
| [vercel/examples](https://github.com/vercel/examples) | 5.2k | TypeScript | Exemplos oficiais da Vercel de padrões de deploy, API, banco e autenticação para copiar a estrutura. |
| [firebase/firebase-js-sdk](https://github.com/firebase/firebase-js-sdk) | 5.2k | TypeScript | Firebase: auth, Firestore, storage, hosting (alternativa Google). |
| [jeremyevans/sequel](https://github.com/jeremyevans/sequel) | 5.1k | Ruby | Toolkit de banco de dados maduro e flexível para Ruby. |
| [dotnet/MQTTnet](https://github.com/dotnet/MQTTnet) | 5.1k | C# | Cliente e broker MQTT de alta performance em .NET |
| [deuxfleurs-org/garage](https://github.com/deuxfleurs-org/garage) | 5.1k | Rust | Armazenamento de objetos compatível com S3 e auto-hospedável p/ assets e saves. |
| [PHP-FFMpeg/PHP-FFMpeg](https://github.com/PHP-FFMpeg/PHP-FFMpeg) | 5k | PHP | Driver orientado a objetos em PHP para processar vídeo com FFmpeg. |
| [dpgaspar/Flask-AppBuilder](https://github.com/dpgaspar/Flask-AppBuilder) | 5k | Python | Framework sobre Flask com segurança, CRUD automático e gráficos. |
| [hunvreus/devpush](https://github.com/hunvreus/devpush) | 4.8k | TypeScript | PaaS self-hosted estilo Vercel p/ Docker Compose; publicar jogo/servidor no seu próprio VPS. |
| [grpc/grpc-node](https://github.com/grpc/grpc-node) | 4.8k | TypeScript | gRPC para Node.js |
| [cloudflare/workers-sdk](https://github.com/cloudflare/workers-sdk) | 4.8k | TypeScript | Cloudflare Workers/D1/R2: API e hosting global barato. |
| [orchidsoftware/platform](https://github.com/orchidsoftware/platform) | 4.8k | PHP | Painéis administrativos e dashboards rápidos em Laravel |
| [graph-gophers/graphql-go](https://github.com/graph-gophers/graphql-go) | 4.8k | Go | Servidor GraphQL em Go focado em facilidade de uso |
| [supabase/supabase-js](https://github.com/supabase/supabase-js) | 4.6k | TypeScript | Cliente JS oficial do Supabase: banco, realtime, storage, RPC e edge functions do jogo. |
| [php-amqplib/php-amqplib](https://github.com/php-amqplib/php-amqplib) | 4.6k | PHP | Cliente RabbitMQ para PHP |
| [sqlalchemy/alembic](https://github.com/sqlalchemy/alembic) | 4.5k | Python | Migrações de banco para SQLAlchemy |
| [kubero-dev/kubero](https://github.com/kubero-dev/kubero) | 4.5k | TypeScript | PaaS self-hosted em Kubernetes, alternativa a Heroku/Vercel p/ hospedar backend do jogo. |
| [grpc/grpc-dotnet](https://github.com/grpc/grpc-dotnet) | 4.5k | C# | gRPC para .NET |
| [elastic/elasticsearch-py](https://github.com/elastic/elasticsearch-py) | 4.4k | Python | Cliente oficial Python para Elasticsearch. |
| [jazzband/djangorestframework-simplejwt](https://github.com/jazzband/djangorestframework-simplejwt) | 4.3k | Python | Autenticação JWT para Django REST Framework |
| [nestjsx/crud](https://github.com/nestjsx/crud) | 4.3k | TypeScript | CRUD para APIs REST em NestJS |
| [pallets-eco/flask-sqlalchemy](https://github.com/pallets-eco/flask-sqlalchemy) | 4.3k | Python | Integração do SQLAlchemy com Flask para acesso a banco de dados. |
| [simov/grant](https://github.com/simov/grant) | 4.2k | JavaScript | Proxy OAuth p/ login social seguro no site do jogo. |
| [vvo/iron-session](https://github.com/vvo/iron-session) | 4.2k | TypeScript | Sessão segura em cookie criptografado, sem banco de sessão, para login leve no Next.js. |
| [tulios/kafkajs](https://github.com/tulios/kafkajs) | 4k | JavaScript | Cliente Kafka moderno para Node.js. |
| [flippercloud/flipper](https://github.com/flippercloud/flipper) | 4k | Ruby | Feature flags para ligar e desligar recursos sem deploy |
| [openai-php/laravel](https://github.com/openai-php/laravel) | 3.8k | PHP | Cliente OpenAI integrado ao Laravel. |
| [grpc-ecosystem/grpc-spring](https://github.com/grpc-ecosystem/grpc-spring) | 3.7k | Java | Integração gRPC para aplicações Spring Boot |
| [async-graphql/async-graphql](https://github.com/async-graphql/async-graphql) | 3.7k | Rust | Servidor GraphQL em Rust. |
| [Crinsane/LaravelShoppingcart](https://github.com/Crinsane/LaravelShoppingcart) | 3.7k | PHP | Carrinho de compras pronto para Laravel |
| [maxcountryman/flask-login](https://github.com/maxcountryman/flask-login) | 3.7k | Python | Gerenciamento de sessão e login de usuário no Flask |
| [elastic/elasticsearch-net](https://github.com/elastic/elasticsearch-net) | 3.6k | C# | Cliente oficial Elasticsearch para .NET |
| [animir/node-rate-limiter-flexible](https://github.com/animir/node-rate-limiter-flexible) | 3.6k | JavaScript | Rate limiting flexível em Node para proteger login, API e ranking contra abuso e força bruta. |
| [mpromonet/webrtc-streamer](https://github.com/mpromonet/webrtc-streamer) | 3.6k | C++ | Streaming de câmeras e tela via WebRTC. |
| [maticzav/graphql-shield](https://github.com/maticzav/graphql-shield) | 3.6k | TypeScript | Camada de permissões e autorização para GraphQL |
| [lynndylanhurley/devise_token_auth](https://github.com/lynndylanhurley/devise_token_auth) | 3.6k | Ruby | Autenticação por token para APIs Rails |
| [workos/authkit](https://github.com/workos/authkit) | 3.4k | TypeScript | Componentes de tela de login prontos p/ conta de jogador. |
| [express-rate-limit/express-rate-limit](https://github.com/express-rate-limit/express-rate-limit) | 3.3k | TypeScript | Middleware clássico de rate limit para Express; freio simples contra spam e ataque na API. |
| [remult/remult](https://github.com/remult/remult) | 3.2k | TypeScript | CRUD full-stack tipado em TypeScript p/ API e admin do jogo. |
| [stefanprodan/AspNetCoreRateLimit](https://github.com/stefanprodan/AspNetCoreRateLimit) | 3.2k | C# | Middleware de rate limit p/ ASP.NET Core, proteção contra abuso de API. |
| [jpadilla/django-rest-framework-jwt](https://github.com/jpadilla/django-rest-framework-jwt) | 3.2k | Python | Suporte JWT para Django REST Framework |
| [celery/kombu](https://github.com/celery/kombu) | 3.2k | Python | Camada de mensageria do Celery em Python. |
| [CacheControl/json-rules-engine](https://github.com/CacheControl/json-rules-engine) | 3.2k | JavaScript | Motor de regras de negócio expressas em JSON |
| [msgbyte/tianji](https://github.com/msgbyte/tianji) | 3.1k | TypeScript | Analytics de site + monitor de uptime e status do servidor em um painel só. |
| [aspen-cloud/triplit](https://github.com/aspen-cloud/triplit) | 3.1k | TypeScript | Banco com sincronização cliente-servidor via WebSocket; estado compartilhado e offline. |
| [elastic/elasticsearch-rails](https://github.com/elastic/elasticsearch-rails) | 3.1k | Ruby | Integração Elasticsearch com Ruby on Rails |
| [EasyNetQ/EasyNetQ](https://github.com/EasyNetQ/EasyNetQ) | 3.1k | C# | API simples de RabbitMQ para .NET |
| [zenstackhq/zenstack](https://github.com/zenstackhq/zenstack) | 3k | TypeScript | Camada de dados TypeScript com ORM e controle de acesso embutido, para proteger dados do jogador. |
| [spring-projects/spring-data-elasticsearch](https://github.com/spring-projects/spring-data-elasticsearch) | 3k | Java | Integração Spring com Elasticsearch no estilo repositório |
| [voidauth/voidauth](https://github.com/voidauth/voidauth) | 3k | TypeScript | Single Sign-On self-hosted para centralizar login das suas aplicações. |
| [sequelize/sequelize-auto](https://github.com/sequelize/sequelize-auto) | 2.9k | TypeScript | Gera modelos Sequelize automaticamente a partir de um banco existente. |
| [matrix-construct/tuwunel](https://github.com/matrix-construct/tuwunel) | 2.9k | Rust | Servidor Matrix em Rust para chat federado auto-hospedado |
| [aws-amplify/amplify-cli](https://github.com/aws-amplify/amplify-cli) | 2.9k | TypeScript | CLI da AWS Amplify para backend serverless web/mobile: auth, API, storage e hosting. |
| [smithyhq/sqladmin](https://github.com/smithyhq/sqladmin) | 2.9k | Python | Painel admin SQLAlchemy p/ FastAPI e Starlette |
| [sequelize/sequelize-typescript](https://github.com/sequelize/sequelize-typescript) | 2.8k | TypeScript | Decorators TypeScript para o ORM Sequelize |
| [golevelup/nestjs](https://github.com/golevelup/nestjs) | 2.8k | TypeScript | Módulos utilitários para NestJS. |
| [supabase/supabase-py](https://github.com/supabase/supabase-py) | 2.6k | Python | Cliente Python oficial do Supabase: Postgres, auth e políticas de segurança. |
| [supabase/auth](https://github.com/supabase/auth) | 2.6k | Go | Serviço de autenticação do Supabase: usuários, JWT e login social. |
| [sequelize/cli](https://github.com/sequelize/cli) | 2.6k | JavaScript | CLI do ORM Sequelize |
| [spring-projects/spring-kafka](https://github.com/spring-projects/spring-kafka) | 2.5k | Java | Abstrações Spring para Apache Kafka |
| [aspnet-contrib/AspNet.Security.OAuth.Providers](https://github.com/aspnet-contrib/AspNet.Security.OAuth.Providers) | 2.5k | C# | Provedores de login social OAuth para ASP.NET Core |
| [mercurius-js/mercurius](https://github.com/mercurius-js/mercurius) | 2.5k | JavaScript | GraphQL rápido sobre Fastify. |
| [supabase/cli](https://github.com/supabase/cli) | 2.5k | TypeScript | CLI oficial do Supabase: migrações, ambiente local, edge functions e tipos do banco. |
| [unjs/ipx](https://github.com/unjs/ipx) | 2.5k | TypeScript | Otimizador de imagens rápido e seguro para servidor |
| [moquette-io/moquette](https://github.com/moquette-io/moquette) | 2.5k | Java | Broker MQTT leve em Java |
| [MasterKale/SimpleWebAuthn](https://github.com/MasterKale/SimpleWebAuthn) | 2.4k | TypeScript | Bibliotecas WebAuthn/passkeys em TypeScript p/ login sem senha seguro no navegador e Node. |
| [go-eagle/eagle](https://github.com/go-eagle/eagle) | 2.4k | Go | Framework Go para APIs e microserviços com boas práticas embutidas. |
| [thomseddon/traefik-forward-auth](https://github.com/thomseddon/traefik-forward-auth) | 2.4k | Go | Autenticação OAuth/OpenID para o proxy Traefik |
| [agronholm/sqlacodegen](https://github.com/agronholm/sqlacodegen) | 2.4k | Python | Gera modelos SQLAlchemy a partir de um banco existente |
| [scosman/CMSaasStarter](https://github.com/scosman/CMSaasStarter) | 2.4k | Svelte | Template SaaS SvelteKit + Supabase com auth, assinaturas, dashboard e página de preços. |
| [Notifuse/notifuse](https://github.com/Notifuse/notifuse) | 2.3k | Go | E-mail transacional e newsletter self-hosted; confirmação de conta e avisos do jogo. |
| [rabbitmq/rabbitmq-delayed-message-exchange](https://github.com/rabbitmq/rabbitmq-delayed-message-exchange) | 2.3k | Erlang | Mensagens com atraso para RabbitMQ |
| [greenpau/caddy-security](https://github.com/greenpau/caddy-security) | 2.3k | Go | Autenticação/autorização p/ Caddy com OAuth, OIDC, SAML, MFA e JWT; proteger área do jogo. |
| [rabbitmq/rabbitmq-dotnet-client](https://github.com/rabbitmq/rabbitmq-dotnet-client) | 2.3k | C# | Cliente RabbitMQ para .NET. |
| [trpc/trpc-openapi](https://github.com/trpc/trpc-openapi) | 2.3k | TypeScript | Suporte a OpenAPI/Swagger para APIs tRPC. |
| [steebchen/prisma-client-go](https://github.com/steebchen/prisma-client-go) | 2.3k | Go | Cliente de banco type-safe gerado pelo Prisma para Go |
| [benvinegar/counterscale](https://github.com/benvinegar/counterscale) | 2.2k | TypeScript | Analytics web self-hosted na Cloudflare, leve e sob seu controle. |
| [sergiodxa/remix-auth](https://github.com/sergiodxa/remix-auth) | 2.2k | TypeScript | Autenticação simples p/ Remix (login social, credenciais) no site do jogo. |
| [samchon/nestia](https://github.com/samchon/nestia) | 2.2k | TypeScript | Helpers tipados e chatbot para NestJS. |
| [duckdb/duckdb-wasm](https://github.com/duckdb/duckdb-wasm) | 2.2k | TypeScript | Banco analítico DuckDB rodando no navegador via WASM; consultar dados e estatísticas localmente. |
| [phoenixframework/phoenix_live_dashboard](https://github.com/phoenixframework/phoenix_live_dashboard) | 2.2k | Elixir | Dashboard em tempo real de métricas e requisições Phoenix |
| [authgear/authgear-server](https://github.com/authgear/authgear-server) | 2.2k | Go | Servidor de auth open-source com passkeys, MFA e login sem senha. |
| [nestjs/typeorm](https://github.com/nestjs/typeorm) | 2.2k | TypeScript | Integração do ORM TypeORM com NestJS |
| [thomaspoignant/go-feature-flag](https://github.com/thomaspoignant/go-feature-flag) | 2.2k | Go | Feature flags self-hosted leve em Go, padrão OpenFeature. |
| [pycontribs/jira](https://github.com/pycontribs/jira) | 2.1k | Python | Cliente Python da API do Jira |
| [vyuldashev/laravel-queue-rabbitmq](https://github.com/vyuldashev/laravel-queue-rabbitmq) | 2.1k | PHP | Driver RabbitMQ para filas do Laravel |
| [rosenbjerg/FFMpegCore](https://github.com/rosenbjerg/FFMpegCore) | 2.1k | C# | Wrapper .NET para FFmpeg/FFProbe |
| [mkhorasani/Streamlit-Authenticator](https://github.com/mkhorasani/Streamlit-Authenticator) | 2.1k | Python | Autenticação segura de usuários para apps Streamlit. |
| [RobertCraigie/prisma-client-py](https://github.com/RobertCraigie/prisma-client-py) | 2.1k | Python | Cliente Prisma tipado para Python. |
| [talivia-group/talivia](https://github.com/talivia-group/talivia) | 2.1k | TypeScript | Analytics web self-hosted com replay de sessão e receita; medir jogadores sem depender de terceiros. |
| [upstash/ratelimit-js](https://github.com/upstash/ratelimit-js) | 2.1k | TypeScript | Rate limiting para runtime serverless/edge, combinando com deploy tipo Vercel. |
| [SGrondin/bottleneck](https://github.com/SGrondin/bottleneck) | 2k | JavaScript | Rate limiter e agendador de tarefas p/ proteger API do jogo contra abuso. |
| [scality/cloudserver](https://github.com/scality/cloudserver) | 2k | JavaScript | Implementação open-source do protocolo S3 p/ storage de arquivos/assets self-hosted. |
| [celery/django-celery-beat](https://github.com/celery/django-celery-beat) | 2k | Python | Tarefas periódicas Celery usando o ORM do Django |
| [marmelab/json-graphql-server](https://github.com/marmelab/json-graphql-server) | 1.9k | JavaScript | API GraphQL falsa instantânea a partir de um JSON, para prototipar |
| [FoalTS/foal](https://github.com/FoalTS/foal) | 1.9k | TypeScript | Framework Node.js completo p/ backend do jogo. |
| [YeautyYE/netty-websocket-spring-boot-starter](https://github.com/YeautyYE/netty-websocket-spring-boot-starter) | 1.9k | Java | Framework WebSocket leve e rápido para Spring Boot |
| [iMerica/dj-rest-auth](https://github.com/iMerica/dj-rest-auth) | 1.9k | Python | Autenticação para Django REST Framework |
| [mickhansen/graphql-sequelize](https://github.com/mickhansen/graphql-sequelize) | 1.9k | JavaScript | GraphQL e Relay sobre MySQL/Postgres usando Sequelize. |
| [yackermann/awesome-webauthn](https://github.com/yackermann/awesome-webauthn) | 1.9k |  | Lista curada de WebAuthn/passkeys; referência para login sem senha seguro. |
| [dj-bolt/django-bolt](https://github.com/dj-bolt/django-bolt) | 1.8k | Python | Framework web Python rápido com servidor Rust e ORM Django |
| [privacyidea/privacyidea](https://github.com/privacyidea/privacyidea) | 1.8k | Python | Sistema MFA/2FA open-source (OTP, FIDO) p/ proteger contas. |
| [clerk/javascript](https://github.com/clerk/javascript) | 1.8k | TypeScript | SDK oficial do Clerk p/ login, cadastro e sessão de jogadores. |
| [openappsec/openappsec](https://github.com/openappsec/openappsec) | 1.8k | C++ | WAF open-source p/ proteger aplicação e API do jogo contra ataques. |
| [chr0nzz/traefik-manager](https://github.com/chr0nzz/traefik-manager) | 1.8k | Python | Interface web self-hosted para gerenciar o proxy reverso Traefik. |
| [forwardemail/forwardemail.net](https://github.com/forwardemail/forwardemail.net) | 1.7k | JavaScript | Serviço de e-mail open-source self-hosted com API e webhooks p/ e-mails de conta do jogo. |
| [better-auth-ui/better-auth-ui](https://github.com/better-auth-ui/better-auth-ui) | 1.7k | TypeScript | Componentes de UI de autenticação prontos p/ Better Auth. |
| [pilcrowonpaper/arctic](https://github.com/pilcrowonpaper/arctic) | 1.7k | TypeScript | Clientes OAuth 2.0 p/ login com Google, Discord, GitHub e outros. |
| [reliese/laravel](https://github.com/reliese/laravel) | 1.7k | PHP | Gerador de models Laravel a partir do banco |
| [FrigadeHQ/trench](https://github.com/FrigadeHQ/trench) | 1.7k | TypeScript | Infraestrutura open-source de analytics de eventos p/ medir jogadores e retenção. |
| [haydenbleasel/files-sdk](https://github.com/haydenbleasel/files-sdk) | 1.6k | TypeScript | SDK TypeScript único de storage: mesma API para S3, R2, Vercel Blob, GCS e Azure. |
| [atinux/nuxt-auth-utils](https://github.com/atinux/nuxt-auth-utils) | 1.6k | TypeScript | Autenticação Nuxt com sessão em cookie selado e seguro. |
| [sebadob/rauthy](https://github.com/sebadob/rauthy) | 1.6k | Rust | SSO open-source via OpenID Connect/OAuth 2 p/ contas do jogo. |
| [sidebase/nuxt-auth](https://github.com/sidebase/nuxt-auth) | 1.5k | TypeScript | Autenticação p/ Nuxt com OAuth, credenciais e link mágico por e-mail. |
| [elixir-grpc/grpc](https://github.com/elixir-grpc/grpc) | 1.5k | Elixir | Implementação de gRPC para Elixir. |
| [Kononnable/typeorm-model-generator](https://github.com/Kononnable/typeorm-model-generator) | 1.5k | TypeScript | Gera modelos TypeORM a partir de um banco de dados existente. |
| [measure-sh/measure](https://github.com/measure-sh/measure) | 1.5k | TypeScript | Monitoramento open-source de crash, ANR e performance em app mobile, alternativa ao Crashlytics. |
| [passwordless-lib/fido2-net-lib](https://github.com/passwordless-lib/fido2-net-lib) | 1.5k | C# | Passkeys/WebAuthn em .NET p/ login sem senha. |
| [prisma/prisma-client-js](https://github.com/prisma/prisma-client-js) | 1.5k | TypeScript | Cliente de banco tipado para TypeScript. |
| [ff4j/ff4j](https://github.com/ff4j/ff4j) | 1.5k | Java | Feature flags simples para aplicações Java. |
| [pockethost/pockethost](https://github.com/pockethost/pockethost) | 1.4k | TypeScript | Servidor PocketBase multi-tenant open-source p/ hospedar backend de vários jogos. |
| [google-github-actions/auth](https://github.com/google-github-actions/auth) | 1.4k | TypeScript | Autenticação segura de CI/CD no Google Cloud sem chave fixa. |
| [jawj/zapatos](https://github.com/jawj/zapatos) | 1.4k | TypeScript | Acesso Postgres em TypeScript sem ORM pesado p/ backend do jogo. |
| [fhmq/hmq](https://github.com/fhmq/hmq) | 1.4k | Go | Broker MQTT de alta performance em Go |
| [go-webauthn/webauthn](https://github.com/go-webauthn/webauthn) | 1.4k | Go | Biblioteca backend Go de WebAuthn/passkeys conforme FIDO2. |
| [supabase/storage](https://github.com/supabase/storage) | 1.4k | TypeScript | Storage de objetos do Supabase compatível com S3, com metadados no Postgres; assets e uploads. |
| [kvesteri/sqlalchemy-utils](https://github.com/kvesteri/sqlalchemy-utils) | 1.3k | Python | Utilitários e tipos extras para SQLAlchemy |
| [MomenSherif/react-oauth](https://github.com/MomenSherif/react-oauth) | 1.3k | TypeScript | Login Google em React com a biblioteca oficial de identidade. |
| [rabbitmq/rabbitmq-java-client](https://github.com/rabbitmq/rabbitmq-java-client) | 1.3k | Java | Cliente RabbitMQ para Java |
| [supabase/supabase-swift](https://github.com/supabase/supabase-swift) | 1.3k | Swift | SDK Swift oficial do Supabase: banco, realtime e storage em jogo iOS. |
| [django-json-api/django-rest-framework-json-api](https://github.com/django-json-api/django-rest-framework-json-api) | 1.3k | Python | Suporte ao padrão JSON:API no Django REST |
| [trpc-group/trpc-go](https://github.com/trpc-group/trpc-go) | 1.2k | Go | Framework RPC performático em Go estilo tRPC |
| [php-amqplib/RabbitMqBundle](https://github.com/php-amqplib/RabbitMqBundle) | 1.2k | PHP | Integração RabbitMQ para o framework Symfony. |
| [Oudwins/zog](https://github.com/Oudwins/zog) | 1.2k | Go | Validação de esquemas em Go inspirada no Zod |
| [alisaifee/flask-limiter](https://github.com/alisaifee/flask-limiter) | 1.2k | Python | Rate limiting para Flask; proteger API do jogo contra abuso e força bruta. |
| [smpallen99/ex_admin](https://github.com/smpallen99/ex_admin) | 1.2k | Elixir | Painel administrativo automático para Phoenix/Elixir |
| [microsoft/FeatureManagement-Dotnet](https://github.com/microsoft/FeatureManagement-Dotnet) | 1.2k | C# | Feature flags padronizadas para apps .NET |
| [tompave/fun_with_flags](https://github.com/tompave/fun_with_flags) | 1.2k | Elixir | Feature flags para Elixir. |
| [awslabs/aws-lambda-go-api-proxy](https://github.com/awslabs/aws-lambda-go-api-proxy) | 1.2k | Go | Porta APIs Go (Gin e outros) para AWS Lambda e API Gateway. |
| [autokitteh/autokitteh](https://github.com/autokitteh/autokitteh) | 1.1k | Go | Automação de workflows duráveis com poucas linhas |
| [Flyrell/axios-auth-refresh](https://github.com/Flyrell/axios-auth-refresh) | 1.1k | TypeScript | Renova token de autenticação automaticamente nas chamadas da API. |
| [openwisp/django-rest-framework-gis](https://github.com/openwisp/django-rest-framework-gis) | 1.1k | Python | Recursos geográficos para Django REST Framework |
| [fastify/fastify-vite](https://github.com/fastify/fastify-vite) | 1.1k | TypeScript | Integração Vite para Fastify |
| [fastify/fastify-swagger](https://github.com/fastify/fastify-swagger) | 1.1k | JavaScript | Documentação Swagger automática para APIs Fastify |
| [rmqtt/rmqtt](https://github.com/rmqtt/rmqtt) | 1.1k | Rust | Broker MQTT distribuído e escalável em Rust |
| [duo-labs/py_webauthn](https://github.com/duo-labs/py_webauthn) | 1.1k | Python | WebAuthn em Python para login com passkey/biometria no backend. |
| [benbalter/wordpress-static-site-exporter](https://github.com/benbalter/wordpress-static-site-exporter) | 1.1k | PHP | Exporta WordPress para Markdown/YAML para migrar a geradores estáticos. |
| [ruma/homeserver](https://github.com/ruma/homeserver) | 1.1k |  | Servidor Matrix em Rust para chat auto-hospedado |
| [graphql/swapi-graphql](https://github.com/graphql/swapi-graphql) | 1.1k | JavaScript | Exemplo completo de servidor GraphQL |
| [supabase/supabase-flutter](https://github.com/supabase/supabase-flutter) | 1.1k | Dart | Integração oficial Supabase para Flutter; conta, banco e realtime em jogo mobile. |
| [sidequestjs/sidequest](https://github.com/sidequestjs/sidequest) | 1k | TypeScript | Jobs em background para Node sem Redis, com dashboard |
| [darkweak/souin](https://github.com/darkweak/souin) | 1k | Go | Cache HTTP conforme RFC para vários frameworks e proxies |
| [togglz/togglz](https://github.com/togglz/togglz) | 1k | Java | Feature flags para Java. |
| [supabase/edge-runtime](https://github.com/supabase/edge-runtime) | 1k | Rust | Edge Functions do Supabase (Deno) p/ lógica segura no servidor. |
| [wagslane/go-rabbitmq](https://github.com/wagslane/go-rabbitmq) | 1k | Go | RabbitMQ em Go com reconexão automática. |
| [resend/resend-node](https://github.com/resend/resend-node) | 996 | TypeScript | API de e-mail transacional (confirmação, recuperação). |
| [auth0/auth0-react](https://github.com/auth0/auth0-react) | 993 | TypeScript | SDK oficial do Auth0 para login seguro em app React SPA. |
| [upstash/redis-js](https://github.com/upstash/redis-js) | 988 | TypeScript | Redis serverless p/ ranking, sessão, fila e rate limit. |
| [Baroshem/nuxt-security](https://github.com/Baroshem/nuxt-security) | 983 | TypeScript | Configura segurança OWASP (headers e proteções) em app Nuxt automaticamente. |
| [VolantMQ/volantmq](https://github.com/VolantMQ/volantmq) | 983 | Go | Servidor MQTT de alta performance |
| [ConduitPlatform/Conduit](https://github.com/ConduitPlatform/Conduit) | 928 | TypeScript | Backend batteries-included (auth, banco, storage, chat) que pluga em qualquer stack. |
| [ExHammer/hammer](https://github.com/ExHammer/hammer) | 926 | Elixir | Rate limiter Elixir p/ proteger API, login e ranking contra abuso. |
| [nitrite/nitrite-java](https://github.com/nitrite/nitrite-java) | 921 | Java | Banco de documentos NoSQL embutido p/ Java, save local e dados do jogo. |
| [reingart/pyfpdf](https://github.com/reingart/pyfpdf) | 912 | Python | Geração simples de PDF em Python |
| [fabriziosalmi/caddy-waf](https://github.com/fabriziosalmi/caddy-waf) | 907 | Go | WAF p/ Caddy com rate limiting, filtro de IP/GeoIP e detecção de anomalia. |
| [w3tecch/typeorm-seeding](https://github.com/w3tecch/typeorm-seeding) | 906 | TypeScript | Seed de dados de teste para TypeORM |
| [supabase/auth-helpers](https://github.com/supabase/auth-helpers) | 894 | TypeScript | Helpers de autenticação Supabase p/ Next.js e outros. |
| [nestjsx/nestjs-typeorm-paginate](https://github.com/nestjsx/nestjs-typeorm-paginate) | 878 | TypeScript | Paginação para TypeORM + NestJS |
| [chrishoermann/zod-prisma-types](https://github.com/chrishoermann/zod-prisma-types) | 867 | TypeScript | Gera tipos Zod a partir de modelos Prisma |
| [dotnet/dev-proxy](https://github.com/dotnet/dev-proxy) | 861 | C# | Simula falhas, throttling e caos de API p/ testar como o jogo reage a servidor instável. |
| [icflorescu/trpc-sveltekit](https://github.com/icflorescu/trpc-sveltekit) | 834 | TypeScript | APIs type-safe tRPC para SvelteKit |
| [njouanin/hbmqtt](https://github.com/njouanin/hbmqtt) | 819 | Python | Cliente e broker MQTT assíncrono em Python |
| [featurevisor/featurevisor](https://github.com/featurevisor/featurevisor) | 818 | TypeScript | Feature flags, experimentos e configuração remota com controle de versão. |
| [rkusa/pdfjs](https://github.com/rkusa/pdfjs) | 818 | JavaScript | Geração de PDF em JavaScript no servidor e no navegador |
| [panva/oauth4webapi](https://github.com/panva/oauth4webapi) | 814 | TypeScript | Cliente OAuth 2/OpenID Connect de baixo nível para login social seguro em JS. |
| [eicrud/eicrud](https://github.com/eicrud/eicrud) | 808 | TypeScript | Framework backend opinativo sobre NestJS para subir CRUD com segurança rápido. |
| [jplhomer/superflare](https://github.com/jplhomer/superflare) | 808 | TypeScript | Toolkit full-stack p/ Cloudflare Workers: banco, filas e deploy na edge. |
| [antoinevastel/fpscanner](https://github.com/antoinevastel/fpscanner) | 807 | TypeScript | Detecção de bot/fingerprint auto-hospedável p/ proteger cadastro e ranking. |
| [cloudflare/workers-graphql-server](https://github.com/cloudflare/workers-graphql-server) | 797 | TypeScript | Servidor GraphQL Apollo rodando na borda com Workers |
| [only-cliches/Nano-SQL](https://github.com/only-cliches/Nano-SQL) | 789 | TypeScript | Camada de banco universal cliente/servidor/mobile p/ save e dados locais. |
| [celery/django-celery-results](https://github.com/celery/django-celery-results) | 786 | Python | Resultados de tarefas Celery salvos no Django |
| [wobsoriano/trpc-nuxt](https://github.com/wobsoriano/trpc-nuxt) | 779 | TypeScript | APIs tipadas de ponta a ponta em apps Nuxt |
| [bluerhinos/phpMQTT](https://github.com/bluerhinos/phpMQTT) | 775 | PHP | Cliente MQTT simples para PHP |
| [phoenixframework/phoenix_pubsub](https://github.com/phoenixframework/phoenix_pubsub) | 774 | Elixir | PubSub e presença distribuída para Phoenix |
| [convex/better-auth](https://github.com/convex/better-auth) | 769 | TypeScript | Integração Convex + Better Auth; backend realtime com autenticação pronta. |
| [meilisearch/meilisearch-php](https://github.com/meilisearch/meilisearch-php) | 761 | PHP | Cliente PHP para busca rápida com Meilisearch. |
| [caddyserver/forwardproxy](https://github.com/caddyserver/forwardproxy) | 745 | Go | Proxy forward para o servidor Caddy. |
| [SchumacherFM/wordpress-to-hugo-exporter](https://github.com/SchumacherFM/wordpress-to-hugo-exporter) | 742 | PHP | Exporta WordPress para Hugo, migrando blog para site estático. |
| [fastify/fastify-cli](https://github.com/fastify/fastify-cli) | 741 | JavaScript | Roda aplicações Fastify com um comando |
| [kanidm/webauthn-rs](https://github.com/kanidm/webauthn-rs) | 733 | Rust | Componentes WebAuthn p/ servidor em Rust. |
| [geoalchemy/geoalchemy2](https://github.com/geoalchemy/geoalchemy2) | 712 | Python | Extensão geoespacial do SQLAlchemy para dados de mapas no banco. |
| [xerions/phoenix_swagger](https://github.com/xerions/phoenix_swagger) | 709 | Elixir | Integração Swagger/OpenAPI para o framework Phoenix. |
| [peterhinch/micropython-mqtt](https://github.com/peterhinch/micropython-mqtt) | 691 | Python | Cliente MQTT resiliente para MicroPython. |
| [meilisearch/meilisearch-go](https://github.com/meilisearch/meilisearch-go) | 683 | Go | Cliente Go para a API do Meilisearch |
| [rhinobase/hono-rate-limiter](https://github.com/rhinobase/hono-rate-limiter) | 660 | TypeScript | Rate limit p/ Hono, protegendo API do jogo contra abuso e flood. |
| [alisaifee/limits](https://github.com/alisaifee/limits) | 660 | Python | Biblioteca de rate limiting com Redis/Memcached/MongoDB; proteger login e API. |
| [mennanov/limiters](https://github.com/mennanov/limiters) | 656 | Go | Rate limiters distribuídos em Go p/ proteger API/login contra abuso e força bruta. |
| [backup-manager/laravel](https://github.com/backup-manager/laravel) | 656 | PHP | Backup de aplicações Laravel |
| [ZhuoZhuoCrayon/throttled-py](https://github.com/ZhuoZhuoCrayon/throttled-py) | 655 | Python | Rate limiting Python com vários algoritmos e backend Redis/memória. |
| [sqlalchemy-continuum/sqlalchemy-continuum](https://github.com/sqlalchemy-continuum/sqlalchemy-continuum) | 645 | Python | Versionamento de registros para SQLAlchemy |
| [AndreRenaud/PDFGen](https://github.com/AndreRenaud/PDFGen) | 639 | C | Biblioteca simples em C para gerar arquivos PDF. |
| [trenpixster/addict](https://github.com/trenpixster/addict) | 638 | Elixir | Gerenciamento de usuários e autenticação para Phoenix |
| [edelvalle/reactor](https://github.com/edelvalle/reactor) | 637 | Python | LiveView estilo Phoenix para Django |
| [google/webauthndemo](https://github.com/google/webauthndemo) | 635 | TypeScript | Exemplo de servidor WebAuthn p/ login com passkey/biometria. |
| [ylsideas/feature-flags](https://github.com/ylsideas/feature-flags) | 626 | PHP | Feature flags para Laravel. |
| [passwordless-id/webauthn](https://github.com/passwordless-id/webauthn) | 622 | TypeScript | Helper de passkeys/WebAuthn cliente e servidor com demo, p/ login sem senha. |
| [umutbozkurt/django-rest-framework-mongoengine](https://github.com/umutbozkurt/django-rest-framework-mongoengine) | 615 | Python | Suporte MongoEngine para Django REST Framework. |
| [eggjs/egg-sequelize](https://github.com/eggjs/egg-sequelize) | 609 | JavaScript | Integração Sequelize para o framework Egg.js. |
| [meilisearch/meilisearch-python](https://github.com/meilisearch/meilisearch-python) | 608 | Python | Cliente Python para o Meilisearch |
| [fastify/fastify-rate-limit](https://github.com/fastify/fastify-rate-limit) | 606 | JavaScript | Rate limiter leve para Fastify; segurar abuso em API de jogo Node. |
| [webauthn4j/webauthn4j](https://github.com/webauthn4j/webauthn4j) | 603 | Java | Verificação WebAuthn/passkeys no servidor Java. |
| [lbuchs/WebAuthn](https://github.com/lbuchs/WebAuthn) | 602 | PHP | Biblioteca PHP de WebAuthn/FIDO2 p/ login sem senha. |
| [laravel/pennant](https://github.com/laravel/pennant) | 602 | PHP | Feature flags leves para Laravel |
| [donseba/go-htmx](https://github.com/donseba/go-htmx) | 601 | Go | Integração HTMX para aplicações Go |
| [graphql-dotnet/server](https://github.com/graphql-dotnet/server) | 600 | C# | Servidor GraphQL para ASP.NET Core. |
| [rwbutler/FeatureFlags](https://github.com/rwbutler/FeatureFlags) | 597 | Swift | Feature flags e testes A/B em Swift via arquivo JSON. |
| [achtungsoftware/alarik](https://github.com/achtungsoftware/alarik) | 594 | Swift | Object storage distribuído compatível com S3, alternativa aberta ao MinIO p/ assets e saves. |
| [fastify/fastify-jwt](https://github.com/fastify/fastify-jwt) | 588 | JavaScript | Utilitários JWT para autenticação em APIs Fastify. |
| [EpicGames/PixelStreamingInfrastructure](https://github.com/EpicGames/PixelStreamingInfrastructure) | 576 | TypeScript | Infraestrutura oficial de pixel streaming p/ rodar jogo pesado no servidor e transmitir ao navegador. |
| [typesense/typesense-js](https://github.com/typesense/typesense-js) | 574 | TypeScript | Cliente JavaScript/TypeScript do Typesense |
| [level09/enferno](https://github.com/level09/enferno) | 570 | HTML | Framework Flask enxuto com auth de produção, 2FA, passkeys e OAuth. |
| [Yubico/python-fido2](https://github.com/Yubico/python-fido2) | 557 | Python | Biblioteca FIDO2/WebAuthn em Python p/ passkey e chave de segurança. |
| [fastify/fastify-nextjs](https://github.com/fastify/fastify-nextjs) | 557 | JavaScript | Renderização React no servidor com Fastify e Next |
| [ovh/celery-director](https://github.com/ovh/celery-director) | 553 | Python | Workflows simples e rápidos com Celery |
| [excalidraw/excalidraw-room](https://github.com/excalidraw/excalidraw-room) | 544 | TypeScript | Servidor de colaboração em tempo real do Excalidraw |
| [cschleiden/go-workflows](https://github.com/cschleiden/go-workflows) | 543 | Go | Workflows duráveis embutidos em Go, estilo Temporal |
| [ClickHouse/clickhouse-connect](https://github.com/ClickHouse/clickhouse-connect) | 540 | Python | Driver Python/SQLAlchemy para ClickHouse |
| [fastify/fastify-multipart](https://github.com/fastify/fastify-multipart) | 540 | JavaScript | Upload de arquivos multipart para Fastify |
| [meilisearch/meilisearch-js-plugins](https://github.com/meilisearch/meilisearch-js-plugins) | 536 | TypeScript | Integra Meilisearch ao InstantSearch |
| [mholt/caddy-ratelimit](https://github.com/mholt/caddy-ratelimit) | 523 | Go | Rate limit HTTP no servidor Caddy p/ proteger site/API do jogo. |
| [opencoredev/email-sdk](https://github.com/opencoredev/email-sdk) | 522 | MDX | SDK único de e-mail transacional com vários provedores: confirmação de conta e recuperação de senha. |
| [odavid/typeorm-transactional-cls-hooked](https://github.com/odavid/typeorm-transactional-cls-hooked) | 522 | TypeScript | Transações declarativas para TypeORM |
| [aviabird/gringotts](https://github.com/aviabird/gringotts) | 503 | Elixir | Biblioteca de pagamentos para Elixir e Phoenix. |
| [Shopify/limiter](https://github.com/Shopify/limiter) | 432 | Ruby | Rate limiting simples em Ruby p/ proteger endpoints. |
| [MillionSend/millionsend](https://github.com/MillionSend/millionsend) | 315 | TypeScript | Plataforma de e-mail open-source auto-hospedável compatível com Resend p/ contas e avisos. |
| [0xdps/emailflare](https://github.com/0xdps/emailflare) | 296 | TypeScript | Plataforma self-hosted de envio de e-mail sobre Cloudflare, com API REST e templates. |
| [nestjs/sequelize](https://github.com/nestjs/sequelize) | 266 | TypeScript | Módulo Sequelize p/ NestJS; ORM SQL no backend Node do jogo. |
| [reloop-labs/reloop](https://github.com/reloop-labs/reloop) | 226 | TypeScript | API de e-mail transacional open-source e self-hostable, alternativa ao Resend. |
| [emailjs-com/emailjs-sdk](https://github.com/emailjs-com/emailjs-sdk) | 143 | TypeScript | Enviar e-mail pelo cliente sem servidor próprio; contato e avisos do jogo. |

### Qualidade, testes e DevOps (191)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | 127.8k | Go | Orquestração de contêineres em produção. |
| [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) | 95.8k | JavaScript | Monitoramento self-hosted de sites e serviços com alertas |
| [grafana/grafana](https://github.com/grafana/grafana) | 78.6k | Go | Dashboards de métricas, logs e observabilidade. |
| [nektos/act](https://github.com/nektos/act) | 73k | Go | Roda GitHub Actions localmente |
| [ansible/ansible](https://github.com/ansible/ansible) | 71.9k | Python | Automação de servidores e deploy. |
| [prometheus/prometheus](https://github.com/prometheus/prometheus) | 68.5k | Go | Monitoramento e banco de séries temporais para métricas |
| [traefik/traefik](https://github.com/traefik/traefik) | 66.1k | Go | Proxy reverso cloud-native com descoberta automática de serviços |
| [cypress-io/cypress](https://github.com/cypress-io/cypress) | 51.1k | TypeScript | Testes end-to-end rápidos no navegador |
| [hashicorp/terraform](https://github.com/hashicorp/terraform) | 50.5k | Go | Infraestrutura como código declarativa |
| [getsentry/sentry](https://github.com/getsentry/sentry) | 46k | Python | Rastreamento de erros e monitoramento de performance |
| [jestjs/jest](https://github.com/jestjs/jest) | 45.5k | TypeScript | Framework de testes JavaScript |
| [docker/compose](https://github.com/docker/compose) | 39.4k | Go | Define e roda vários containers juntos com um arquivo |
| [k3s-io/k3s](https://github.com/k3s-io/k3s) | 34.8k | Go | Kubernetes leve para servidor pequeno, homelab e edge |
| [SeleniumHQ/selenium](https://github.com/SeleniumHQ/selenium) | 34.7k | Java | Automação de navegador para testes |
| [certbot/certbot](https://github.com/certbot/certbot) | 33.4k | Python | Certificados HTTPS gratuitos via Let's Encrypt |
| [grafana/k6](https://github.com/grafana/k6) | 32.6k | Go | Teste de carga moderno com Go e JavaScript |
| [kubernetes/minikube](https://github.com/kubernetes/minikube) | 32.3k | Go | Roda Kubernetes localmente para testar e aprender |
| [GoogleChrome/lighthouse](https://github.com/GoogleChrome/lighthouse) | 31.4k | JavaScript | Auditoria de performance, acessibilidade e boas práticas web |
| [helm/helm](https://github.com/helm/helm) | 30.8k | Go | Gerenciador de pacotes e deploys do Kubernetes |
| [grafana/loki](https://github.com/grafana/loki) | 29.6k | Go | Agregação e consulta de logs estilo Prometheus |
| [argoproj/argo-cd](https://github.com/argoproj/argo-cd) | 24.9k | Go | Deploy contínuo declarativo para Kubernetes |
| [nginx-proxy/nginx-proxy](https://github.com/nginx-proxy/nginx-proxy) | 20k | Python | Reverse proxy Nginx automatizado para containers Docker |
| [kubernetes/ingress-nginx](https://github.com/kubernetes/ingress-nginx) | 19.4k | Go | Controlador de entrada Nginx para Kubernetes |
| [fruitcake/laravel-debugbar](https://github.com/fruitcake/laravel-debugbar) | 19.3k | PHP | Barra de debug para Laravel |
| [deviantony/docker-elk](https://github.com/deviantony/docker-elk) | 18.4k | Shell | Stack de logs Elasticsearch, Logstash e Kibana via Docker Compose |
| [vitest-dev/vitest](https://github.com/vitest-dev/vitest) | 17.6k | TypeScript | Framework de testes rápido integrado ao Vite |
| [upptime/upptime](https://github.com/upptime/upptime) | 17.2k | Markdown | Monitor de uptime e página de status usando GitHub Actions. |
| [argoproj/argo-workflows](https://github.com/argoproj/argo-workflows) | 17.2k | Go | Motor de workflows e pipelines dentro do Kubernetes |
| [typescript-eslint/typescript-eslint](https://github.com/typescript-eslint/typescript-eslint) | 16.5k | TypeScript | ESLint com suporte completo a TypeScript, pega erro antes de rodar |
| [kubernetes-sigs/kind](https://github.com/kubernetes-sigs/kind) | 15.7k | Go | Cluster Kubernetes local dentro do Docker para testar |
| [microsoft/playwright-python](https://github.com/microsoft/playwright-python) | 15.2k | Python | Testes e automação de navegador em Python com Playwright |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | 14.9k | Python | Framework de testes Python |
| [GoogleCloudPlatform/terraformer](https://github.com/GoogleCloudPlatform/terraformer) | 14.5k | Go | Gera arquivos Terraform a partir de infraestrutura existente (engenharia reversa). |
| [actions/runner-images](https://github.com/actions/runner-images) | 13.7k | PowerShell | Imagens dos runners do GitHub Actions |
| [zalmoxisus/redux-devtools-extension](https://github.com/zalmoxisus/redux-devtools-extension) | 13.4k | JavaScript | Extensão de navegador para inspecionar estado e ações do Redux. |
| [seleniumbase/SeleniumBase](https://github.com/seleniumbase/SeleniumBase) | 13.3k | Python | Automação e testes E2E em Python sobre Selenium |
| [fullstorydev/grpcurl](https://github.com/fullstorydev/grpcurl) | 12.9k | Go | Cliente de linha de comando para testar serviços gRPC |
| [webpack/webpack-bundle-analyzer](https://github.com/webpack/webpack-bundle-analyzer) | 12.7k | JavaScript | Visualiza o conteúdo do bundle webpack em treemap interativo para otimizar tamanho. |
| [actions/starter-workflows](https://github.com/actions/starter-workflows) | 12.4k | TypeScript | Workflows prontos de CI/CD para GitHub Actions |
| [hashicorp/terraform-provider-aws](https://github.com/hashicorp/terraform-provider-aws) | 11.2k | Go | Provider Terraform para provisionar infraestrutura na AWS |
| [prometheus-operator/prometheus-operator](https://github.com/prometheus-operator/prometheus-operator) | 10k | Go | Gerencia clusters Prometheus no Kubernetes de forma declarativa. |
| [openstatusHQ/openstatus](https://github.com/openstatusHQ/openstatus) | 9.3k | TypeScript | Página de status e monitoramento de uptime open-source |
| [onsi/ginkgo](https://github.com/onsi/ginkgo) | 9.1k | Go | Framework de testes BDD para Go |
| [prometheus/alertmanager](https://github.com/prometheus/alertmanager) | 8.8k | Go | Gerencia alertas do Prometheus: agrupar, silenciar e rotear notificações. |
| [SeleniumHQ/docker-selenium](https://github.com/SeleniumHQ/docker-selenium) | 8.7k | Go | Grid Selenium em containers para testar em vários navegadores |
| [samber/awesome-prometheus-alerts](https://github.com/samber/awesome-prometheus-alerts) | 8.3k | Astro | Coleção pronta de regras de alerta do Prometheus para vários serviços. |
| [elasticsearch-dump/elasticsearch-dump](https://github.com/elasticsearch-dump/elasticsearch-dump) | 7.9k | JavaScript | Importa e exporta dados do Elasticsearch |
| [open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector) | 7.9k | Go | Coletor de telemetria, traces, métricas e logs |
| [prometheus-operator/kube-prometheus](https://github.com/prometheus-operator/kube-prometheus) | 7.8k | Jsonnet | Stack Prometheus para monitorar Kubernetes e aplicações |
| [Raathigesh/majestic](https://github.com/Raathigesh/majestic) | 7.4k | TypeScript | Interface gráfica zero-config para rodar testes Jest |
| [tailwindlabs/prettier-plugin-tailwindcss](https://github.com/tailwindlabs/prettier-plugin-tailwindcss) | 7.1k | TypeScript | Plugin do Prettier que ordena classes Tailwind automaticamente. |
| [kulshekhar/ts-jest](https://github.com/kulshekhar/ts-jest) | 7.1k | TypeScript | Rodar testes Jest em projetos TypeScript |
| [open-telemetry/opentelemetry-go](https://github.com/open-telemetry/opentelemetry-go) | 6.6k | Go | Telemetria e tracing em Go. |
| [actions/runner](https://github.com/actions/runner) | 6.5k | C# | Executor self-hosted do GitHub Actions |
| [containers/podman-compose](https://github.com/containers/podman-compose) | 6.3k | Python | Roda arquivos docker-compose usando Podman sem daemon |
| [prometheus-community/helm-charts](https://github.com/prometheus-community/helm-charts) | 6.3k | Mustache | Charts Helm da comunidade Prometheus. |
| [prometheus/client_golang](https://github.com/prometheus/client_golang) | 6.1k | Go | Biblioteca de instrumentação Prometheus para aplicações Go. |
| [strimzi/strimzi-kafka-operator](https://github.com/strimzi/strimzi-kafka-operator) | 6k | Java | Opera clusters Kafka dentro do Kubernetes |
| [actions/toolkit](https://github.com/actions/toolkit) | 5.9k | TypeScript | Toolkit oficial para desenvolver GitHub Actions em TypeScript. |
| [Kaliiiiiiiiii-Vinyzu/patchright](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright) | 5.5k | TypeScript | Playwright para testes e automação de navegador |
| [peaceiris/actions-gh-pages](https://github.com/peaceiris/actions-gh-pages) | 5.4k | TypeScript | GitHub Action para publicar site estático no GitHub Pages |
| [certd/certd](https://github.com/certd/certd) | 5.2k | JavaScript | Gestão automática de certificados SSL: emissão, renovação e deploy |
| [nginx/kubernetes-ingress](https://github.com/nginx/kubernetes-ingress) | 5.1k | Go | Ingress controller NGINX para Kubernetes |
| [open-telemetry/opentelemetry-collector-contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib) | 5.1k | Go | Coletor de telemetria com integrações extras. |
| [actions/github-script](https://github.com/actions/github-script) | 5.1k | TypeScript | Scripts JavaScript dentro do GitHub Actions. |
| [terraform-aws-modules/terraform-aws-eks](https://github.com/terraform-aws-modules/terraform-aws-eks) | 5k | HCL | Módulo Terraform para criar cluster EKS na AWS |
| [hashicorp/terraform-provider-azurerm](https://github.com/hashicorp/terraform-provider-azurerm) | 5k | Go | Provider Terraform para Azure Resource Manager |
| [testing-library/jest-dom](https://github.com/testing-library/jest-dom) | 4.6k | JavaScript | Matchers de DOM para testes Jest. |
| [vegasbrianc/prometheus](https://github.com/vegasbrianc/prometheus) | 4.6k |  | Stack de monitoramento Prometheus pronta em Docker Compose |
| [prometheus/client_python](https://github.com/prometheus/client_python) | 4.4k | Python | Instrumentação Prometheus para aplicações Python |
| [Xabaril/AspNetCore.Diagnostics.HealthChecks](https://github.com/Xabaril/AspNetCore.Diagnostics.HealthChecks) | 4.4k | C# | Health checks completos para ASP.NET Core. |
| [lyc8503/UptimeFlare](https://github.com/lyc8503/UptimeFlare) | 4k | TypeScript | Monitoramento e página de status grátis no Cloudflare Workers |
| [linkedin/Burrow](https://github.com/linkedin/Burrow) | 4k | Go | Monitora atraso de consumidores Kafka |
| [ansible/ansible-lint](https://github.com/ansible/ansible-lint) | 3.9k | Python | Verifica playbooks Ansible e corrige práticas ruins automaticamente. |
| [americanexpress/jest-image-snapshot](https://github.com/americanexpress/jest-image-snapshot) | 3.9k | JavaScript | Teste de regressão visual comparando screenshots no Jest |
| [dotdc/grafana-dashboards-kubernetes](https://github.com/dotdc/grafana-dashboards-kubernetes) | 3.8k |  | Dashboards Grafana prontos para Kubernetes |
| [grafana/mcp-grafana](https://github.com/grafana/mcp-grafana) | 3.8k | Go | Servidor MCP para consultar o Grafana |
| [composerize/composerize](https://github.com/composerize/composerize) | 3.8k | JavaScript | Converte docker run em docker compose. |
| [open-telemetry/opentelemetry-dotnet](https://github.com/open-telemetry/opentelemetry-dotnet) | 3.8k | C# | Telemetria, traces e métricas padronizados para .NET |
| [jsx-eslint/eslint-plugin-jsx-a11y](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y) | 3.6k | JavaScript | Regras de acessibilidade para JSX no ESLint |
| [conduktor/kafka-stack-docker-compose](https://github.com/conduktor/kafka-stack-docker-compose) | 3.6k | Shell | Stack Kafka completa via Docker Compose para desenvolvimento |
| [fzaninotto/uptime](https://github.com/fzaninotto/uptime) | 3.6k | JavaScript | Aplicação de monitoramento remoto de sites em Node.js. |
| [open-telemetry/opentelemetry-js](https://github.com/open-telemetry/opentelemetry-js) | 3.6k | TypeScript | Telemetria e tracing em JavaScript. |
| [felixmosh/bull-board](https://github.com/felixmosh/bull-board) | 3.5k | TypeScript | Painel para inspecionar filas BullMQ. |
| [argos-ci/jest-puppeteer](https://github.com/argos-ci/jest-puppeteer) | 3.5k | TypeScript | Testes de navegador com Jest e Puppeteer |
| [nginx/docker-nginx](https://github.com/nginx/docker-nginx) | 3.5k | Shell | Imagens Docker oficiais do NGINX |
| [oh-my-mermaid/oh-my-mermaid](https://github.com/oh-my-mermaid/oh-my-mermaid) | 3.5k | TypeScript | Diagramas de arquitetura a partir do código. |
| [tailwindlabs/tailwindcss-intellisense](https://github.com/tailwindlabs/tailwindcss-intellisense) | 3.5k | TypeScript | Autocompletar Tailwind no VS Code. |
| [cypress-io/cypress-example-recipes](https://github.com/cypress-io/cypress-example-recipes) | 3.5k | JavaScript | Receitas de testes Cypress para cenários comuns |
| [feiyu563/PrometheusAlert](https://github.com/feiyu563/PrometheusAlert) | 3.4k | JavaScript | Encaminha alertas do Prometheus para vários canais |
| [nuxt/devtools](https://github.com/nuxt/devtools) | 3.3k | TypeScript | Ferramentas de desenvolvedor integradas para projetos Nuxt. |
| [terraform-aws-modules/terraform-aws-vpc](https://github.com/terraform-aws-modules/terraform-aws-vpc) | 3.3k | HCL | Módulo Terraform pronto para rede VPC na AWS |
| [wmnnd/nginx-certbot](https://github.com/wmnnd/nginx-certbot) | 3.2k | Shell | Configuração pronta de Nginx + Certbot com Docker Compose e HTTPS. |
| [SeleniumHQ/selenium-ide](https://github.com/SeleniumHQ/selenium-ide) | 3.1k | TypeScript | Grava e reproduz testes de navegador sem programar |
| [microsoft/playwright-dotnet](https://github.com/microsoft/playwright-dotnet) | 3k | C# | Playwright para testes em .NET |
| [jest-community/vscode-jest](https://github.com/jest-community/vscode-jest) | 2.9k | TypeScript | Rodar e depurar testes Jest dentro do VS Code |
| [sprintcube/docker-compose-lamp](https://github.com/sprintcube/docker-compose-lamp) | 2.8k | Dockerfile | Ambiente LAMP completo (Linux, Apache, MySQL, PHP) com Docker Compose. |
| [open-telemetry/opentelemetry-rust](https://github.com/open-telemetry/opentelemetry-rust) | 2.8k | Rust | Telemetria e tracing em Rust. |
| [open-telemetry/opentelemetry-python](https://github.com/open-telemetry/opentelemetry-python) | 2.8k | Python | Telemetria, traces e métricas padronizados para Python |
| [open-telemetry/opentelemetry-java-instrumentation](https://github.com/open-telemetry/opentelemetry-java-instrumentation) | 2.7k | Java | Instrumentação automática de telemetria em Java. |
| [tebeka/selenium](https://github.com/tebeka/selenium) | 2.7k | Go | Cliente Selenium WebDriver para Go |
| [aschmelyun/docker-compose-laravel](https://github.com/aschmelyun/docker-compose-laravel) | 2.6k | Dockerfile | Fluxo de desenvolvimento Laravel local com Docker Compose. |
| [myoung34/docker-github-actions-runner](https://github.com/myoung34/docker-github-actions-runner) | 2.6k | Shell | Runner self-hosted do GitHub Actions em Docker |
| [danielqsj/kafka_exporter](https://github.com/danielqsj/kafka_exporter) | 2.5k | Go | Exporta métricas do Kafka para o Prometheus monitorar. |
| [open-telemetry/opentelemetry-java](https://github.com/open-telemetry/opentelemetry-java) | 2.5k | Java | SDK Java de observabilidade OpenTelemetry |
| [pytest-dev/pytest-testinfra](https://github.com/pytest-dev/pytest-testinfra) | 2.5k | Python | Testar infraestrutura com pytest |
| [btd/rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer) | 2.4k | TypeScript | Visualiza e analisa o tamanho do bundle gerado pelo Rollup. |
| [jest-community/jest-extended](https://github.com/jest-community/jest-extended) | 2.3k | TypeScript | Matchers extras para testes Jest |
| [geerlingguy/ansible-role-docker](https://github.com/geerlingguy/ansible-role-docker) | 2.3k |  | Role Ansible para instalar Docker |
| [grafana/grafana-zabbix](https://github.com/grafana/grafana-zabbix) | 2.3k | TypeScript | Plugin Zabbix para dashboards Grafana |
| [rustrak/rustrak](https://github.com/rustrak/rustrak) | 2.2k | Rust | Alternativa auto-hospedada ao Sentry para rastrear erros |
| [prometheus/snmp_exporter](https://github.com/prometheus/snmp_exporter) | 2.2k | Go | Coleta métricas SNMP para Prometheus. |
| [traefik/mesh](https://github.com/traefik/mesh) | 2.1k | Go | Service mesh simples do Traefik. |
| [pytest-dev/pytest-cov](https://github.com/pytest-dev/pytest-cov) | 2.1k | Python | Cobertura de código nos testes pytest |
| [lensesio/fast-data-dev](https://github.com/lensesio/fast-data-dev) | 2.1k | Shell | Kafka em Docker para desenvolvimento com conectores |
| [pytest-dev/pytest-mock](https://github.com/pytest-dev/pytest-mock) | 2k | Python | Mocks fáceis em testes pytest. |
| [nezhar/wordpress-docker-compose](https://github.com/nezhar/wordpress-docker-compose) | 2k | Shell | WordPress pronto para desenvolvimento com Docker Compose. |
| [nginx/nginx-prometheus-exporter](https://github.com/nginx/nginx-prometheus-exporter) | 2k | Go | Métricas do NGINX para Prometheus. |
| [brotandgames/ciao](https://github.com/brotandgames/ciao) | 2k | Ruby | Monitoramento de URLs e checks HTTP. |
| [weaveworks/grafanalib](https://github.com/weaveworks/grafanalib) | 2k | Python | Criar dashboards Grafana com código Python |
| [evloghq/evlog](https://github.com/evloghq/evlog) | 2k | TypeScript | Observabilidade com eventos largos e erros estruturados em TypeScript |
| [pytest-dev/pytest-xdist](https://github.com/pytest-dev/pytest-xdist) | 1.9k | Python | Testes pytest distribuídos e em paralelo |
| [oblador/loki](https://github.com/oblador/loki) | 1.9k | JavaScript | Regressão visual de componentes Storybook. |
| [addyosmani/puppeteer-webperf](https://github.com/addyosmani/puppeteer-webperf) | 1.9k | JavaScript | Testes automatizados de performance web com Puppeteer e Lighthouse. |
| [testing-library/cypress-testing-library](https://github.com/testing-library/cypress-testing-library) | 1.8k | JavaScript | Comandos Cypress focados em boas práticas de teste |
| [rfmoz/grafana-dashboards](https://github.com/rfmoz/grafana-dashboards) | 1.8k |  | Dashboards Grafana prontos para importar. |
| [open-telemetry/opentelemetry-operator](https://github.com/open-telemetry/opentelemetry-operator) | 1.8k | Go | Operator Kubernetes para coletar telemetria com OpenTelemetry. |
| [nccgroup/sobelow](https://github.com/nccgroup/sobelow) | 1.8k | Elixir | Análise estática de segurança para Phoenix |
| [pytest-dev/pytest-asyncio](https://github.com/pytest-dev/pytest-asyncio) | 1.7k | Python | Suporte a testes assíncronos no pytest. |
| [jrottenberg/ffmpeg](https://github.com/jrottenberg/ffmpeg) | 1.6k | Python | Imagens Docker prontas do FFmpeg. |
| [tauri-apps/tauri-action](https://github.com/tauri-apps/tauri-action) | 1.6k | TypeScript | Build de app Tauri para macOS, Linux e Windows no CI |
| [bamlab/flashlight](https://github.com/bamlab/flashlight) | 1.6k | TypeScript | Auditoria de performance de apps mobile estilo Lighthouse |
| [elastic/ansible-elasticsearch](https://github.com/elastic/ansible-elasticsearch) | 1.6k | Ruby | Playbook Ansible para instalar e configurar Elasticsearch. |
| [microsoft/playwright-java](https://github.com/microsoft/playwright-java) | 1.6k | Java | Playwright para testes em Java |
| [styled-components/jest-styled-components](https://github.com/styled-components/jest-styled-components) | 1.6k | JavaScript | Utilitários Jest para styled-components. |
| [pytest-dev/pytest-django](https://github.com/pytest-dev/pytest-django) | 1.6k | Python | Plugin pytest para testar aplicações Django |
| [watir/watir](https://github.com/watir/watir) | 1.5k | Ruby | Automação de navegador em Ruby sobre Selenium |
| [Teemu/pytest-sugar](https://github.com/Teemu/pytest-sugar) | 1.5k | Python | Saída de testes pytest mais legível. |
| [pytest-dev/pytest-bdd](https://github.com/pytest-dev/pytest-bdd) | 1.5k | Python | Testes BDD com pytest. |
| [robotframework/SeleniumLibrary](https://github.com/robotframework/SeleniumLibrary) | 1.5k | Python | Biblioteca de testes web com Selenium para Robot Framework. |
| [cypress-io/github-action](https://github.com/cypress-io/github-action) | 1.5k | JavaScript | GitHub Action oficial para rodar testes Cypress no CI |
| [ionelmc/pytest-benchmark](https://github.com/ionelmc/pytest-benchmark) | 1.5k | Python | Benchmark de código como fixture do pytest |
| [traefik/traefik-helm-chart](https://github.com/traefik/traefik-helm-chart) | 1.4k | Go Template | Helm chart oficial do proxy Traefik |
| [open-telemetry/opentelemetry-cpp](https://github.com/open-telemetry/opentelemetry-cpp) | 1.4k | C++ | Telemetria e rastreamento OpenTelemetry em C++ |
| [grafana/grafana-operator](https://github.com/grafana/grafana-operator) | 1.4k | Go | Operador Kubernetes para gerenciar Grafana |
| [treosh/lighthouse-ci-action](https://github.com/treosh/lighthouse-ci-action) | 1.3k | JavaScript | Auditoria de performance Lighthouse automatizada no CI |
| [0xfurai/peekaping](https://github.com/0xfurai/peekaping) | 1.2k | Go | Monitoramento de uptime self-hosted |
| [VerySleepy/verysleepy](https://github.com/VerySleepy/verysleepy) | 1.2k | C++ | Profiler de CPU leve para Windows |
| [paulirish/pwmetrics](https://github.com/paulirish/pwmetrics) | 1.2k | TypeScript | Métricas de performance web progressivas via Lighthouse |
| [JonasAlfredsson/docker-nginx-certbot](https://github.com/JonasAlfredsson/docker-nginx-certbot) | 1.2k | Shell | Nginx em Docker com certificados Let's Encrypt automáticos |
| [jest-community/eslint-plugin-jest](https://github.com/jest-community/eslint-plugin-jest) | 1.2k | TypeScript | Regras ESLint para testes Jest |
| [gotempsh/temps](https://github.com/gotempsh/temps) | 1.2k | Rust | Plataforma auto-hospedada de deploy, analytics e monitoramento |
| [caddymanager/caddymanager](https://github.com/caddymanager/caddymanager) | 1.2k | Vue | Gerencia servidores Caddy 2 por interface web |
| [Owloops/updo](https://github.com/Owloops/updo) | 1.2k | Go | Monitoramento de uptime por CLI com alertas |
| [open-telemetry/opentelemetry-python-contrib](https://github.com/open-telemetry/opentelemetry-python-contrib) | 1.1k | Python | Instrumentações OpenTelemetry para bibliotecas Python. |
| [geerlingguy/ansible-role-mysql](https://github.com/geerlingguy/ansible-role-mysql) | 1.1k | Jinja | Role Ansible pronta para instalar e configurar MySQL |
| [rabbitmq/cluster-operator](https://github.com/rabbitmq/cluster-operator) | 1.1k | Go | Operador Kubernetes para clusters RabbitMQ |
| [ansible-collections/community.general](https://github.com/ansible-collections/community.general) | 1.1k | Python | Coleção geral de módulos Ansible da comunidade |
| [spatie/laravel-uptime-monitor](https://github.com/spatie/laravel-uptime-monitor) | 1.1k | PHP | Monitor de uptime e certificado SSL para Laravel |
| [tarpas/pytest-testmon](https://github.com/tarpas/pytest-testmon) | 1.1k | Python | Roda só os testes afetados pelas mudanças de código |
| [maxlerebourg/crowdsec-bouncer-traefik-plugin](https://github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin) | 1k | Go | Plugin Traefik de WAF/proteção de IP com CrowdSec |
| [zachleat/speedlify](https://github.com/zachleat/speedlify) | 978 | JavaScript | Mede performance e acessibilidade de sites ao longo do tempo |
| [emberjs/ember-inspector](https://github.com/emberjs/ember-inspector) | 971 | JavaScript | Extensão de DevTools para inspecionar apps Ember |
| [vitest-dev/vscode](https://github.com/vitest-dev/vscode) | 934 | TypeScript | Extensão Vitest para VS Code |
| [thymikee/jest-preset-angular](https://github.com/thymikee/jest-preset-angular) | 915 | TypeScript | Preset Jest para projetos Angular |
| [geerlingguy/ansible-role-certbot](https://github.com/geerlingguy/ansible-role-certbot) | 886 | Shell | Role Ansible para certificados Let's Encrypt com Certbot |
| [vitalets/playwright-bdd](https://github.com/vitalets/playwright-bdd) | 855 | TypeScript | Testes BDD com o runner do Playwright |
| [docker-library/rabbitmq](https://github.com/docker-library/rabbitmq) | 841 | Dockerfile | Imagem Docker oficial do RabbitMQ para filas de mensagens. |
| [filipsobol/sonda](https://github.com/filipsobol/sonda) | 789 | TypeScript | Visualizador e analisador de bundles JS/CSS |
| [pytest-dev/pytest-html](https://github.com/pytest-dev/pytest-html) | 779 | Python | Relatórios HTML de resultados do pytest |
| [akshayp7/playwright-typescript-playwright-test](https://github.com/akshayp7/playwright-typescript-playwright-test) | 757 | TypeScript | Boilerplate de testes Playwright com Docker e CI |
| [vuejs/vue-jest](https://github.com/vuejs/vue-jest) | 747 | JavaScript | Transformador Jest para testar componentes Vue. |
| [swc-project/jest](https://github.com/swc-project/jest) | 740 |  | Transformador Jest rápido com SWC |
| [Env-Kit/envkit-releases](https://github.com/Env-Kit/envkit-releases) | 734 | Python | Ambiente local completo com HTTPS para desenvolvimento. |
| [PostHog/posthog-js](https://github.com/PostHog/posthog-js) | 726 | TypeScript | Analytics de produto e autocaptura na web. |
| [ThePrimeagen/htmx-lsp](https://github.com/ThePrimeagen/htmx-lsp) | 710 | Rust | Servidor de linguagem para HTMX. |
| [MarketSquare/robotframework-browser](https://github.com/MarketSquare/robotframework-browser) | 674 | Python | Testes de navegador Robot Framework com Playwright. |
| [DoTheEvo/Traefik-v2-examples](https://github.com/DoTheEvo/Traefik-v2-examples) | 662 |  | Guia do proxy Traefik com exemplos práticos |
| [cypress-visual-regression/cypress-visual-regression](https://github.com/cypress-visual-regression/cypress-visual-regression) | 661 | TypeScript | Testes de regressão visual integrados ao Cypress. |
| [MEONMedical/Log4Qt](https://github.com/MEONMedical/Log4Qt) | 644 | C++ | Logging para apps Qt em C++ |
| [ziolko/aria-devtools](https://github.com/ziolko/aria-devtools) | 608 | TypeScript | Detecta problemas de acessibilidade ARIA e teclado no navegador |
| [alpine-collective/alpinejs-devtools](https://github.com/alpine-collective/alpinejs-devtools) | 595 | TypeScript | DevTools de navegador para Alpine.js |
| [prometheus-community/ansible](https://github.com/prometheus-community/ansible) | 593 | Python | Coleção Ansible para instalar e operar Prometheus |
| [RobinCK/typeorm-fixtures](https://github.com/RobinCK/typeorm-fixtures) | 581 | TypeScript | Carrega dados de teste fixtures no TypeORM |
| [dlapiduz/certbot-s3front](https://github.com/dlapiduz/certbot-s3front) | 580 | Python | Plugin Certbot para validar certificados via S3/CloudFront. |
| [adferrand/dnsrobocert](https://github.com/adferrand/dnsrobocert) | 565 | Python | Certificados Let's Encrypt via DNS c/ Certbot |
| [boyney123/garie](https://github.com/boyney123/garie) | 522 | Shell | Monitoramento de performance web open source. |
| [vitest-dev/eslint-plugin-vitest](https://github.com/vitest-dev/eslint-plugin-vitest) | 519 | TypeScript | Regras ESLint para testes Vitest |
| [aelbore/esbuild-jest](https://github.com/aelbore/esbuild-jest) | 518 | TypeScript | Transformador Jest usando esbuild |
| [grafana/terraform-provider-grafana](https://github.com/grafana/terraform-provider-grafana) | 518 | Go | Provider Terraform para gerenciar Grafana como código. |
| [foo-software/lighthouse-check-action](https://github.com/foo-software/lighthouse-check-action) | 515 | TypeScript | Auditoria Lighthouse automática no GitHub Actions |

### Plataformas e apps prontos (110)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [AppFlowy-IO/AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) | 80.7k | Dart | Workspace colaborativo open source estilo Notion, com dados sob seu controle. |
| [strapi/strapi](https://github.com/strapi/strapi) | 73.6k | TypeScript | CMS headless open-source em JavaScript/TypeScript, totalmente customizável |
| [meta/docusaurus](https://github.com/meta/docusaurus) | 67k | TypeScript | Sites de documentação fáceis de manter, feitos pela Meta |
| [jgraph/drawio-desktop](https://github.com/jgraph/drawio-desktop) | 64.5k | JavaScript | Editor de diagramas draw.io em aplicativo desktop via Electron. |
| [odoo/odoo](https://github.com/odoo/odoo) | 56.6k | Python | Suíte ERP open source com apps de negócio |
| [TryGhost/Ghost](https://github.com/TryGhost/Ghost) | 56.1k | TypeScript | Publicação, assinaturas e newsletter prontos. |
| [AlistGo/alist](https://github.com/AlistGo/alist) | 50.5k | Go | Lista de arquivos e WebDAV unificando vários armazenamentos |
| [discourse/discourse](https://github.com/discourse/discourse) | 48.2k | Ruby | Plataforma completa de fórum e comunidade |
| [RocketChat/Rocket.Chat](https://github.com/RocketChat/Rocket.Chat) | 46.7k | TypeScript | Chat corporativo open-source auto-hospedável, tipo Slack próprio |
| [payloadcms/payload](https://github.com/payloadcms/payload) | 46.3k | TypeScript | CMS headless e painel admin em Next.js. |
| [appsmithorg/appsmith](https://github.com/appsmithorg/appsmith) | 41.4k | TypeScript | Plataforma para painéis admin e ferramentas internas |
| [medusajs/medusa](https://github.com/medusajs/medusa) | 37.8k | TypeScript | Plataforma de e-commerce flexível e customizável |
| [DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io) | 37.6k | TypeScript | Criar e editar diagramas draw.io conversando com IA, web e desktop. |
| [jitsi/jitsi-meet](https://github.com/jitsi/jitsi-meet) | 30.5k | TypeScript | Videoconferência pronta e incorporável. |
| [hcengineering/platform](https://github.com/hcengineering/platform) | 28.4k | TypeScript | Plataforma tudo-em-um de gestão de projetos, alternativa a Linear/Jira/Slack/Notion. |
| [squidfunk/mkdocs-material](https://github.com/squidfunk/mkdocs-material) | 27.7k | Python | Gerador de documentação bonita a partir de Markdown |
| [mattermost-community/focalboard](https://github.com/mattermost-community/focalboard) | 26.6k | TypeScript | Quadros kanban self-hosted estilo Trello e Notion |
| [krayin/laravel-crm](https://github.com/krayin/laravel-crm) | 24.4k | PHP | CRM open source em Laravel |
| [yorukot/superfile](https://github.com/yorukot/superfile) | 24.3k | Go | Gerenciador de arquivos moderno no terminal. |
| [saleor/saleor](https://github.com/saleor/saleor) | 23.7k | Python | API de e-commerce headless completa. |
| [docmost/docmost](https://github.com/docmost/docmost) | 22.7k | TypeScript | Wiki colaborativa e documentação self-hosted, alternativa ao Notion/Confluence |
| [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft) | 22.3k | Rust | CAD paramétrico 3D open source em Rust, desktop e web |
| [matomo-org/matomo](https://github.com/matomo-org/matomo) | 22.1k | PHP | Analytics web open-source auto-hospedado, alternativa ao Google Analytics |
| [ahmedkhaleel2004/gitdiagram](https://github.com/ahmedkhaleel2004/gitdiagram) | 20.4k | TypeScript | Gera diagramas de arquitetura de qualquer repo do GitHub |
| [windmill-labs/windmill](https://github.com/windmill-labs/windmill) | 19.2k | Rust | Workflows, apps internos e automações self-hosted. |
| [apitable/apitable](https://github.com/apitable/apitable) | 15.7k | TypeScript | Plataforma low-code colaborativa estilo planilha/banco de dados |
| [HMCL-dev/HMCL](https://github.com/HMCL-dev/HMCL) | 11.3k | Java | Launcher de Minecraft multiplataforma feito em JavaFX |
| [ghostfolio/ghostfolio](https://github.com/ghostfolio/ghostfolio) | 9.9k | TypeScript | Gestão de investimentos open source com Angular e NestJS |
| [redis/RedisInsight](https://github.com/redis/RedisInsight) | 9k | TypeScript | Interface gráfica oficial do Redis. |
| [BuilderIO/builder](https://github.com/BuilderIO/builder) | 8.9k | TypeScript | Editor visual para React, Vue, Svelte e Qwik. |
| [vendurehq/vendure](https://github.com/vendurehq/vendure) | 8.7k | TypeScript | Plataforma de e-commerce headless em TypeScript, NestJS, React e GraphQL. |
| [Lake1059/FFmpegFreeUI](https://github.com/Lake1059/FFmpegFreeUI) | 8.7k | Visual Basic .NET | Interface gráfica completa para o FFmpeg no Windows |
| [usefathom/fathom](https://github.com/usefathom/fathom) | 8k | Go | Analytics de site simples e focado em privacidade |
| [42wim/matterbridge](https://github.com/42wim/matterbridge) | 7.6k | Go | Ponte que conecta Discord, Telegram, WhatsApp, Matrix e outros chats |
| [ajnart/homarr](https://github.com/ajnart/homarr) | 7.2k | TypeScript | Página inicial personalizável para serviços e containers em casa |
| [modelscope/FunClip](https://github.com/modelscope/FunClip) | 6.7k | Python | Transcrição e corte de vídeo com IA e UI Gradio |
| [obsidiandynamics/kafdrop](https://github.com/obsidiandynamics/kafdrop) | 6.2k | Java | Interface web para inspecionar Kafka. |
| [mongo-express/mongo-express](https://github.com/mongo-express/mongo-express) | 6k | JavaScript | Admin web para MongoDB. |
| [remsky/Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) | 5.8k | Python | API de texto para voz pronta em Docker. |
| [colanode/colanode](https://github.com/colanode/colanode) | 5.3k | TypeScript | Alternativa local-first a Slack e Notion |
| [immense/Remotely](https://github.com/immense/Remotely) | 5.1k | C# | Controle remoto e scripts remotos self-hosted em .NET/Blazor |
| [szabodanika/microbin](https://github.com/szabodanika/microbin) | 4.7k | Rust | App de compartilhamento de arquivos e encurtador em Rust |
| [tianma-if/edgeever](https://github.com/tianma-if/edgeever) | 4.5k | TypeScript | App de notas auto-hospedável estilo Notion, roda em Cloudflare ou Docker |
| [apankrat/nullboard](https://github.com/apankrat/nullboard) | 4.1k | HTML | Quadro kanban minimalista e leve. |
| [Smaug6739/Alexandrie](https://github.com/Smaug6739/Alexandrie) | 4k | TypeScript | Alternativa open-source offline-first ao Notion e Confluence |
| [Textualize/toolong](https://github.com/Textualize/toolong) | 4k | Python | App de terminal para ver e buscar em logs |
| [fastapi-admin/fastapi-admin](https://github.com/fastapi-admin/fastapi-admin) | 3.8k | Python | Painel admin pronto sobre FastAPI. |
| [Codennnn/vue-color-avatar](https://github.com/Codennnn/vue-color-avatar) | 3.8k | Vue | Gerador de avatar colorido feito só no frontend |
| [msgbyte/tailchat](https://github.com/msgbyte/tailchat) | 3.7k | TypeScript | App de chat/workspace self-hosted estilo Slack/Discord |
| [jitsi/docker-jitsi-meet](https://github.com/jitsi/docker-jitsi-meet) | 3.6k | Lua | Videoconferência Jitsi Meet via Docker |
| [diced/zipline](https://github.com/diced/zipline) | 3.6k | TypeScript | Servidor de upload e compartilhamento de arquivos self-hosted |
| [microweber/microweber](https://github.com/microweber/microweber) | 3.4k | HTML | Construtor de sites arrastar-e-soltar com CMS e e-commerce |
| [buqiyuan/vite-vue3-lowcode](https://github.com/buqiyuan/vite-vue3-lowcode) | 3.4k | TypeScript | Plataforma low-code visual drag-and-drop em Vue 3 para montar páginas H5. |
| [ospfranco/sol](https://github.com/ospfranco/sol) | 3.3k | TypeScript | Launcher e command palette para macOS |
| [veeso/termscp](https://github.com/veeso/termscp) | 3.2k | Rust | Explorador e transferência de arquivos no terminal via SFTP e S3 |
| [miroslavpejic85/mirotalksfu](https://github.com/miroslavpejic85/mirotalksfu) | 3.2k | JavaScript | Videoconferência WebRTC self-hosted alternativa ao Zoom/Meet |
| [dooit-org/dooit](https://github.com/dooit-org/dooit) | 3k | Python | Gerenciador de tarefas bonito no terminal |
| [gamosoft/NoteDiscovery](https://github.com/gamosoft/NoteDiscovery) | 2.9k | JavaScript | Base de conhecimento self-hosted |
| [beilunyang/moemail](https://github.com/beilunyang/moemail) | 2.9k | TypeScript | Serviço de e-mail temporário com Next.js e Cloudflare |
| [Darkatse/TauriTavern](https://github.com/Darkatse/TauriTavern) | 2.7k | JavaScript | SillyTavern reescrito em Tauri/Rust |
| [flaskbb/flaskbb](https://github.com/flaskbb/flaskbb) | 2.7k | Python | Software de fórum clássico em Flask |
| [revezone/revezone](https://github.com/revezone/revezone) | 2.7k | TypeScript | Ferramenta local-first de notas e quadro branco estilo segundo cérebro |
| [estruyf/vscode-front-matter](https://github.com/estruyf/vscode-front-matter) | 2.6k | TypeScript | CMS dentro do VS Code para sites estáticos Hugo, Jekyll e Next |
| [RocketChat/Rocket.Chat.ReactNative](https://github.com/RocketChat/Rocket.Chat.ReactNative) | 2.4k | TypeScript | Cliente mobile open source do Rocket.Chat |
| [documize/community](https://github.com/documize/community) | 2.4k | JavaScript | Wiki e documentação interna alternativa ao Confluence |
| [mrvautin/expressCart](https://github.com/mrvautin/expressCart) | 2.2k | JavaScript | Loja virtual completa em Node.js com Stripe, PayPal e outros pagamentos. |
| [Kopuz-org/kopuz](https://github.com/Kopuz-org/kopuz) | 2.1k | Rust | Player de música em Rust com Dioxus |
| [zhitongblog/solomd](https://github.com/zhitongblog/solomd) | 2k | TypeScript | Editor Markdown WYSIWYG leve em Tauri/Rust com quadros tldraw/Excalidraw. |
| [hashicorp-forge/hermes](https://github.com/hashicorp-forge/hermes) | 1.9k | TypeScript | Gestão de documentos da HashiCorp |
| [itswadesh/svelte-commerce](https://github.com/itswadesh/svelte-commerce) | 1.8k | Svelte | Storefront headless SvelteKit para vários backends de e-commerce |
| [security-union/videocall-rs](https://github.com/security-union/videocall-rs) | 1.8k | Rust | Plataforma de videoconferência open source em Rust via WebTransport/WebSocket. |
| [debiki/talkyard](https://github.com/debiki/talkyard) | 1.8k | TypeScript | Plataforma de comunidade que mistura fórum, chat e perguntas e respostas. |
| [Litlyx/litlyx](https://github.com/Litlyx/litlyx) | 1.7k | TypeScript | Analytics self-hosted simples e privado. |
| [RocketChat/Rocket.Chat.Electron](https://github.com/RocketChat/Rocket.Chat.Electron) | 1.7k | TypeScript | App desktop oficial do Rocket.Chat |
| [whitphx/stlite](https://github.com/whitphx/stlite) | 1.7k | TypeScript | Streamlit rodando direto no navegador. |
| [saleor/storefront](https://github.com/saleor/storefront) | 1.7k | TypeScript | Loja virtual pronta em Next.js ligada ao e-commerce Saleor |
| [GZTimeWalker/GZCTF](https://github.com/GZTimeWalker/GZCTF) | 1.6k | C# | Plataforma open source para competições CTF |
| [jitsi/jitsi-meet-electron](https://github.com/jitsi/jitsi-meet-electron) | 1.6k | TypeScript | App desktop do Jitsi Meet em Electron |
| [jitsi/lib-jitsi-meet](https://github.com/jitsi/lib-jitsi-meet) | 1.4k | TypeScript | API baixa de vídeo para apps web próprios. |
| [kiswa/TaskBoard](https://github.com/kiswa/TaskBoard) | 1.4k | TypeScript | Quadro Kanban simples para organizar tarefas. |
| [Oxygem/Kanmail](https://github.com/Oxygem/Kanmail) | 1.4k | Go | Cliente de e-mail que organiza a caixa como kanban |
| [fastapiadmin/FastapiAdmin](https://github.com/fastapiadmin/FastapiAdmin) | 1.4k | Python | Admin full-stack FastAPI com Vue 3. |
| [codelitdev/courselit](https://github.com/codelitdev/courselit) | 1.3k | TypeScript | Plataforma auto-hospedada para vender cursos e downloads |
| [moonshine-software/moonshine](https://github.com/moonshine-software/moonshine) | 1.3k | PHP | Painel administrativo Laravel com Blade, Alpine.js e Tailwind. |
| [author-more/penpot-desktop](https://github.com/author-more/penpot-desktop) | 1.3k | JavaScript | App desktop do Penpot, ferramenta de design open source |
| [uasoft-indonesia/badaso](https://github.com/uasoft-indonesia/badaso) | 1.3k | PHP | CMS/admin headless Laravel+Vue com gerador de CRUD e API |
| [continuwuity/continuwuity](https://github.com/continuwuity/continuwuity) | 1.2k | Rust | Servidor Matrix (homeserver) mantido pela comunidade |
| [CodingFeng101/CanvasAnvil](https://github.com/CodingFeng101/CanvasAnvil) | 1.2k | TypeScript | Editor de diagramas em canvas infinito que escreve arquivos .drawio editáveis. |
| [kottster/kottster](https://github.com/kottster/kottster) | 1.1k | TypeScript | Painel admin Node.js instantâneo, seguro e self-hosted. |
| [saleor/saleor-dashboard](https://github.com/saleor/saleor-dashboard) | 1.1k | TypeScript | Painel administrativo da plataforma de e-commerce Saleor |
| [matomo-org/docker](https://github.com/matomo-org/docker) | 1k | Shell | Analytics Matomo pronto em Docker, alternativa ao Google Analytics |
| [OCA/server-tools](https://github.com/OCA/server-tools) | 974 | Python | Ferramentas de administração para o ERP Odoo |
| [coollabsio/orbit](https://github.com/coollabsio/orbit) | 873 | TypeScript | Workspace self-hosted alternativa a Slack/Linear/Notion |
| [getmydia/mydia](https://github.com/getmydia/mydia) | 823 | Elixir | Companheiro pessoal de mídia em Phoenix LiveView |
| [eyeix/meilisearch-ui](https://github.com/eyeix/meilisearch-ui) | 790 | TypeScript | Painel administrativo bonito para o Meilisearch |
| [mq1/TinyWiiBackupManager](https://github.com/mq1/TinyWiiBackupManager) | 787 | Rust | Gerenciador de backups e homebrew do Wii |
| [nim-lang/nimforum](https://github.com/nim-lang/nimforum) | 786 | Nim | Fórum leve em Nim, alternativa ao Discourse |
| [tldraw/tldraw-office](https://github.com/tldraw/tldraw-office) | 732 |  | App desktop para usar o tldraw com arquivos locais. |
| [quotient-im/Quaternion](https://github.com/quotient-im/Quaternion) | 713 | C++ | Cliente Matrix em Qt para desktop |
| [RustWTM/RustWTM](https://github.com/RustWTM/RustWTM) | 662 | Rust | Gerenciador de tarefas e recursos do Windows em Rust |
| [bfritscher/typesense-dashboard](https://github.com/bfritscher/typesense-dashboard) | 659 | Vue | Dashboard para gerenciar coleções Typesense |
| [alswl/excalidraw-collaboration](https://github.com/alswl/excalidraw-collaboration) | 644 |  | Excalidraw colaborativo self-hosted. |
| [it-projects-llc/odoo-saas-tools](https://github.com/it-projects-llc/odoo-saas-tools) | 637 | Python | Ferramentas SaaS para vender e gerenciar instâncias Odoo |
| [jitsi/jigasi](https://github.com/jitsi/jigasi) | 616 | Java | Gateway SIP e transcrição para Jitsi Meet. |
| [niochat/nio](https://github.com/niochat/nio) | 557 | Swift | Cliente Matrix para iOS, chat descentralizado open source. |
| [wilsonglasser/oryxis](https://github.com/wilsonglasser/oryxis) | 541 | Rust | Cliente SSH e terminal em Rust com cofre criptografado |
| [tsirysndr/music-player](https://github.com/tsirysndr/music-player) | 538 | Rust | Servidor de música extensível em Rust, binário único sem dependências. |
| [ucraft-com/POS-Awesome](https://github.com/ucraft-com/POS-Awesome) | 524 | Vue | Ponto de venda open source p/ ERPNext em Vue |
| [angkosal/laravel-pos](https://github.com/angkosal/laravel-pos) | 513 | PHP | Aplicação web de ponto de venda (PDV) em Laravel. |
| [TryGhost/Ghost-CLI](https://github.com/TryGhost/Ghost-CLI) | 503 | JavaScript | CLI oficial para instalar e atualizar o CMS Ghost |

### Mapas e geolocalização (100)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [Leaflet/Leaflet](https://github.com/Leaflet/Leaflet) | 46.1k | JavaScript | Biblioteca JavaScript clássica de mapas interativos; base para jogo com mapa real, marcadores e rotas. |
| [keplergl/kepler.gl](https://github.com/keplergl/kepler.gl) | 12.2k | TypeScript | Análise geoespacial de grandes conjuntos de dados em mapa interativo. |
| [opengeos/GeoLibre](https://github.com/opengeos/GeoLibre) | 9.4k | TypeScript | Plataforma GIS leve no navegador/desktop/mobile para visualizar e analisar dados geoespaciais. |
| [rastapasta/mapscii](https://github.com/rastapasta/mapscii) | 9.3k | JavaScript | Renderiza mapa-múndi em ASCII/Braille no terminal; visual retrô p/ jogo de texto. |
| [Project-OSRM/osrm-backend](https://github.com/Project-OSRM/osrm-backend) | 8.3k | C++ | Motor de rotas sobre OpenStreetMap; caminho real entre pontos p/ jogo de mapa/entrega. |
| [graphhopper/graphhopper](https://github.com/graphhopper/graphhopper) | 6.9k | Java | Engine de rotas OpenStreetMap em Java ou servidor web p/ navegação no jogo. |
| [valhalla/valhalla](https://github.com/valhalla/valhalla) | 6.6k | C++ | Motor de rotas open-source sobre OpenStreetMap p/ caminho em mapa real. |
| [alexreisner/geocoder](https://github.com/alexreisner/geocoder) | 6.4k | Ruby | Geocoding completo em Ruby: endereço vira coordenada e vice-versa. |
| [pa7/heatmap.js](https://github.com/pa7/heatmap.js) | 6.4k | JavaScript | Heatmap em canvas HTML5; mapa de calor de mortes/movimento dos jogadores. |
| [PaulLeCam/react-leaflet](https://github.com/PaulLeCam/react-leaflet) | 5.6k | TypeScript | Componentes React para mapas Leaflet, para jogo React/Next com mapa interativo. |
| [geopy/geopy](https://github.com/geopy/geopy) | 4.9k | Python | Geocoding em Python: endereço vira coordenada e vice-versa. |
| [osm-search/Nominatim](https://github.com/osm-search/Nominatim) | 4.6k | Python | Busca e geocoding open-source sobre dados do OpenStreetMap: endereço vira coordenada e vice-versa. |
| [Leaflet/Leaflet.markercluster](https://github.com/Leaflet/Leaflet.markercluster) | 4.2k | JavaScript | Agrupa marcadores no Leaflet p/ mapa com muitos pontos sem virar bagunça. |
| [maplibre/martin](https://github.com/maplibre/martin) | 4.1k | Rust | Servidor de tiles vetoriais rápido a partir de PostGIS, MBTiles e PMTiles. |
| [antvis/L7](https://github.com/antvis/L7) | 4.1k | TypeScript | Engine de visualização geoespacial de alta performance p/ camadas e dados no mapa. |
| [openstreetmap/iD](https://github.com/openstreetmap/iD) | 4k | JavaScript | Editor web do OpenStreetMap p/ criar e corrigir dados de mapa real. |
| [protomaps/PMTiles](https://github.com/protomaps/PMTiles) | 3.3k | TypeScript | Tiles de mapa num arquivo só, sem servidor de tiles. |
| [openaddresses/openaddresses](https://github.com/openaddresses/openaddresses) | 3.3k | Python | Base aberta global de endereços, prédios e lotes p/ jogo baseado em lugar real. |
| [komoot/photon](https://github.com/komoot/photon) | 3.3k | Java | Geocoder open-source sobre dados OpenStreetMap: endereço vira coordenada. |
| [tilemill-project/tilemill](https://github.com/tilemill-project/tilemill) | 3.1k | JavaScript | Estúdio de design de mapas para criar estilo visual de mapa próprio. |
| [headwaymaps/headway](https://github.com/headwaymaps/headway) | 3k | Rust | Stack de mapas auto-hospedável baseada em OpenStreetMap p/ não depender de API paga. |
| [rnmapbox/maps](https://github.com/rnmapbox/maps) | 2.9k | Kotlin | Mapas Mapbox customizáveis em React Native p/ jogo mobile com mapa real. |
| [geoman-io/leaflet-geoman](https://github.com/geoman-io/leaflet-geoman) | 2.4k | TypeScript | Plugin Leaflet para desenhar e editar geometrias no mapa (áreas, rotas, polígonos). |
| [leaflet-extras/leaflet-providers](https://github.com/leaflet-extras/leaflet-providers) | 2.4k | JavaScript | Configurações prontas de provedores de tiles gratuitos p/ Leaflet. |
| [proj4js/proj4js](https://github.com/proj4js/proj4js) | 2.2k | JavaScript | Converte coordenadas entre sistemas e datums, para alinhar GPS, mapa e mundo do jogo. |
| [GIScience/openrouteservice](https://github.com/GIScience/openrouteservice) | 2k | Java | API aberta de rotas e planejamento de trajeto p/ mecânica baseada em mapa real. |
| [Leaflet/Leaflet.heat](https://github.com/Leaflet/Leaflet.heat) | 1.7k | JavaScript | Mapa de calor simples e rápido sobre Leaflet, ex.: onde os jogadores estão. |
| [umap-project/umap](https://github.com/umap-project/umap) | 1.7k | JavaScript | Criar mapa com camadas OpenStreetMap e embutir no site do jogo. |
| [TerriaJS/terriajs](https://github.com/TerriaJS/terriajs) | 1.4k | TypeScript | Biblioteca para plataforma geoespacial web 2D/3D rica em dados. |
| [wellyshen/use-places-autocomplete](https://github.com/wellyshen/use-places-autocomplete) | 1.3k | TypeScript | Hook React de autocomplete de lugares do Google Maps Places. |
| [JamesLMilner/terra-draw](https://github.com/JamesLMilner/terra-draw) | 1.2k | TypeScript | Desenho em mapa compatível com Mapbox, MapLibre, Google Maps, OpenLayers e Leaflet. |
| [smeijer/leaflet-geosearch](https://github.com/smeijer/leaflet-geosearch) | 1.1k | JavaScript | Busca de endereço/geocoding p/ Leaflet com vários provedores de API. |
| [uber/h3-js](https://github.com/uber/h3-js) | 1.1k | JavaScript | Índice geoespacial hexagonal H3 em JS; grade de mapa/mundo por localização. |
| [uber/h3-py](https://github.com/uber/h3-py) | 1.1k | Python | Grade hexagonal geoespacial H3 em Python, útil p/ mapa e estratégia por hexágonos. |
| [NASAWorldWind/WebWorldWind](https://github.com/NASAWorldWind/WebWorldWind) | 1k | JavaScript | SDK NASA p/ globo 3D e aplicação geoespacial no navegador. |
| [noncomputable/AgentMaps](https://github.com/noncomputable/AgentMaps) | 968 | JavaScript | Simulações sociais baseadas em agentes sobre mapas reais na web. |
| [windycom/API](https://github.com/windycom/API) | 913 | JavaScript | API/plugin Leaflet do Windy para mapa de clima animado no site. |
| [SuperMap/iClient-JavaScript](https://github.com/SuperMap/iClient-JavaScript) | 907 | JavaScript | Cliente GIS web sobre Leaflet/OpenLayers/MapboxGL, com gráficos e camadas geoespaciais. |
| [domoritz/leaflet-locatecontrol](https://github.com/domoritz/leaflet-locatecontrol) | 877 | JavaScript | Controle Leaflet para geolocalizar o jogador no mapa. |
| [vue-leaflet/vue-leaflet](https://github.com/vue-leaflet/vue-leaflet) | 858 | Vue | Componentes Vue 3 p/ mapas Leaflet interativos. |
| [stefanocudini/leaflet-search](https://github.com/stefanocudini/leaflet-search) | 815 | JavaScript | Busca de lugares dentro do mapa Leaflet. |
| [protomaps/basemaps](https://github.com/protomaps/basemaps) | 792 | Java | Mapa-base open-source a partir do OpenStreetMap. |
| [geocoder-php/GeocoderLaravel](https://github.com/geocoder-php/GeocoderLaravel) | 753 | PHP | Geocoding para Laravel: endereço e coordenada em backend PHP. |
| [tyrasd/osmtogeojson](https://github.com/tyrasd/osmtogeojson) | 750 | JavaScript | Converte dados OpenStreetMap para GeoJSON utilizável no jogo/site. |
| [kosmtik/kosmtik](https://github.com/kosmtik/kosmtik) | 749 | JavaScript | Criar e estilizar mapas OpenStreetMap com Mapnik. |
| [qgis2web/qgis2web](https://github.com/qgis2web/qgis2web) | 730 | JavaScript | Exporta projeto QGIS p/ mapa web Leaflet/OpenLayers sem servidor. |
| [koopjs/koop](https://github.com/koopjs/koop) | 717 | JavaScript | Transforma, consulta e baixa dados geoespaciais na web como serviço de mapa. |
| [sakitam-fdd/wind-layer](https://github.com/sakitam-fdd/wind-layer) | 714 | TypeScript | Camada de vento/clima animada p/ mapa Leaflet/MapLibre/Mapbox. |
| [geosolutions-it/MapStore2](https://github.com/geosolutions-it/MapStore2) | 689 | JavaScript | Plataforma web p/ criar e compartilhar mapas e dashboards com suporte 3D. |
| [Leaflet/Leaflet.VectorGrid](https://github.com/Leaflet/Leaflet.VectorGrid) | 674 | JavaScript | Exibe tiles vetoriais e GeoJSON fatiado no Leaflet. |
| [motis-project/motis](https://github.com/motis-project/motis) | 659 | C++ | Roteamento multimodal, geocoding e tiles de mapa em um serviço só. |
| [delfrrr/delaunator-cpp](https://github.com/delfrrr/delaunator-cpp) | 607 | C++ | Triangulação Delaunay rápida em C++ p/ malha, mapa e terreno. |
| [der-stefan/OpenTopoMap](https://github.com/der-stefan/OpenTopoMap) | 603 | JavaScript | Mapa topográfico a partir de OpenStreetMap e dados de elevação SRTM. |
| [mapbox/mapbox-maps-ios](https://github.com/mapbox/mapbox-maps-ios) | 601 | Swift | SDK Mapbox p/ iOS: mapa vetorial interativo e customizável. |
| [arthur-e/Wicket](https://github.com/arthur-e/Wicket) | 589 | JavaScript | Converte entre WKT e geometrias de frameworks de mapa. |
| [vivet/GoogleApi](https://github.com/vivet/GoogleApi) | 587 | C# | Cliente C# das APIs Google Maps, Places e Roads. |
| [Wildhoney/Leaflet.FreeDraw](https://github.com/Wildhoney/Leaflet.FreeDraw) | 575 | JavaScript | Desenhar formas à mão livre sobre camada de mapa Leaflet. |
| [codingsince1985/geo-golang](https://github.com/codingsince1985/geo-golang) | 553 | Go | Biblioteca Go para APIs de geocoding e geocoding reverso. |
| [erdem/django-map-widgets](https://github.com/erdem/django-map-widgets) | 465 | JavaScript | Widgets de mapa configuráveis para GeoDjango; selecionar ponto/área em painel e backend. |
| [GIScience/openrouteservice-py](https://github.com/GIScience/openrouteservice-py) | 459 | Python | Cliente Python da API openrouteservice: rotas, isócronas e geocoding. |
| [googlemaps/js-api-loader](https://github.com/googlemaps/js-api-loader) | 452 | TypeScript | Carregador oficial da API Google Maps JS. |
| [marselnenaj/tachyon](https://github.com/marselnenaj/tachyon) | 441 | Rust | Geocoder mundial em binário Rust único, compatível com API Photon. |
| [mapbox/mapbox-java](https://github.com/mapbox/mapbox-java) | 437 | Java | SDK Java das APIs Mapbox (geocoding, rotas, tiles). |
| [bugra9/gdal3.js](https://github.com/bugra9/gdal3.js) | 434 | JavaScript | Converte dados geoespaciais raster/vetor e sistemas de coordenadas direto no navegador. |
| [urbica/react-map-gl](https://github.com/urbica/react-map-gl) | 424 | JavaScript | Componentes React para Mapbox GL JS; mapa vetorial 3D em jogo React. |
| [sxguojf/three-tile](https://github.com/sxguojf/three-tile) | 402 | JavaScript | Mapa de tiles 3D leve com Three.js; terreno/mapa real dentro da cena 3D. |
| [gisgraphy/gisgraphy](https://github.com/gisgraphy/gisgraphy) | 390 | Java | Webservices de geocoding/geolocalização sobre OpenStreetMap e GeoNames. |
| [mapbox/mapbox-gl-geocoder](https://github.com/mapbox/mapbox-gl-geocoder) | 389 | JavaScript | Controle de busca de endereço para Mapbox GL usando a API de geocoding. |
| [mapbox/mapbox-maps-flutter](https://github.com/mapbox/mapbox-maps-flutter) | 383 | Dart | SDK Mapbox p/ Flutter: mapa interativo em app multiplataforma. |
| [cvalenzuela/Mappa](https://github.com/cvalenzuela/Mappa) | 368 | JavaScript | Wrapper de canvas sobre mapas p/ desenhar jogo/arte sobre mapa real. |
| [beyonk/svelte-mapbox](https://github.com/beyonk/svelte-mapbox) | 367 | Svelte | Componentes Mapbox e autocomplete para Svelte ou JS puro. |
| [routingpy/routingpy](https://github.com/routingpy/routingpy) | 351 | Python | Cliente Python unificado p/ APIs de rota, isócrona e matriz de distância. |
| [RodrigoHamuy/react-three-map](https://github.com/RodrigoHamuy/react-three-map) | 324 | TypeScript | React Three Fiber dentro de Mapbox/MapLibre; objeto 3D sobre mapa real. |
| [Fil/d3-geo-voronoi](https://github.com/Fil/d3-geo-voronoi) | 278 | JavaScript | Voronoi/Delaunay sobre a esfera p/ territórios e regiões em mapa/globo. |
| [symerio/pgeocode](https://github.com/symerio/pgeocode) | 273 | Python | Geocoding por código postal e cálculo de distância em Python. |
| [pelias/api](https://github.com/pelias/api) | 261 | JavaScript | API HTTP do geocoder Pelias p/ busca de endereço e lugar. |
| [Esri/esri-leaflet-geocoder](https://github.com/Esri/esri-leaflet-geocoder) | 254 | JavaScript | Geocoding do ArcGIS World Geocoding Service dentro do Leaflet. |
| [uber/geojson2h3](https://github.com/uber/geojson2h3) | 254 | JavaScript | Converte entre índices hexagonais H3 e GeoJSON p/ grade de mapa estilo estratégia. |
| [osm-americana/openstreetmap-americana](https://github.com/osm-americana/openstreetmap-americana) | 253 | JavaScript | Estilo de mapa OpenStreetMap pronto p/ usar como visual de jogo de mapa. |
| [GIScience/openrouteservice-js](https://github.com/GIScience/openrouteservice-js) | 250 | JavaScript | Cliente JS do OpenRouteService: rota, isócrona e matriz de distância para mapa de jogo. |
| [NASA-AMMOS/MMGIS](https://github.com/NASA-AMMOS/MMGIS) | 245 | JavaScript | Sistema de mapeamento web da NASA para visualização planetária e espacial. |
| [gkjohnson/three-geojson](https://github.com/gkjohnson/three-geojson) | 241 | JavaScript | Loaders GeoJSON/WKT para Three.js; desenhar território e fronteira em 3D. |
| [GIScience/openrouteservice-app](https://github.com/GIScience/openrouteservice-app) | 235 | JavaScript | Planejador de rotas open-source completo p/ estudar rota em mapa real. |
| [itinero/routing](https://github.com/itinero/routing) | 233 | C# | Núcleo de roteamento (rotas em rede viária) em C#. |
| [jenetics/jpx](https://github.com/jenetics/jpx) | 223 | Java | Biblioteca Java p/ ler/escrever GPX (trilhas e rotas GPS). |
| [heremaps/maps-api-for-javascript-examples](https://github.com/heremaps/maps-api-for-javascript-examples) | 222 | JavaScript | Exemplos oficiais da API de mapas HERE p/ JavaScript. |
| [tomayac/local-reverse-geocoder](https://github.com/tomayac/local-reverse-geocoder) | 218 | JavaScript | Geocoding reverso local em Node, sem depender de API externa. |
| [CartoDB/analytics-toolbox-core](https://github.com/CartoDB/analytics-toolbox-core) | 213 | JavaScript | Funções espaciais SQL para Postgres/BigQuery/Snowflake: análise geográfica no banco. |
| [maximn/google-maps](https://github.com/maximn/google-maps) | 199 | C# | Wrapper .NET das APIs do Google Maps p/ geocoding e rotas. |
| [radarlabs/react-native-radar](https://github.com/radarlabs/react-native-radar) | 196 | TypeScript | Geofencing e rastreio de localização em React Native; mecânica baseada em lugar real. |
| [aloisdeniel/flutter_geocoder](https://github.com/aloisdeniel/flutter_geocoder) | 191 | Dart | Plugin Flutter de geocoding direto e reverso p/ app Android/iOS. |
| [jperelli/osm-static-maps](https://github.com/jperelli/osm-static-maps) | 180 | JavaScript | Gera imagem de mapa estático OpenStreetMap via lib, CLI ou servidor. |
| [hotosm/osm-export-tool](https://github.com/hotosm/osm-export-tool) | 157 | JavaScript | Serviço p/ baixar dados do OpenStreetMap em vários formatos. |
| [Kohei-Wada/ttymap](https://github.com/Kohei-Wada/ttymap) | 155 | Rust | Mapa-múndi no terminal com pan, 3D e script Lua; visual p/ jogo de texto. |
| [huangserva/manhattan-free-roam](https://github.com/huangserva/manhattan-free-roam) | 141 | JavaScript | Manhattan explorável no navegador com Three.js e OpenStreetMap; pipeline de cidade real. |
| [nikkiluzader/mapng](https://github.com/nikkiluzader/mapng) | 128 | JavaScript | Transforma lugar real em nível jogável a partir de OpenStreetMap e elevação aberta. |
| [chrispahm/geos-wasm](https://github.com/chrispahm/geos-wasm) | 122 | JavaScript | GEOS em WASM/JS: operações geométricas (interseção, buffer, distância) no navegador. |
| [wq/wq.app](https://github.com/wq/wq.app) | 120 | JavaScript | Framework offline-first para coleta geoespacial e app de campo com MapLibre. |
| [openstreetmap/chef](https://github.com/openstreetmap/chef) | 112 | Ruby | Infra do OpenStreetMap (referência). |
| [makina-maps/makina-maps](https://github.com/makina-maps/makina-maps) | 100 | JavaScript | Stack p/ gerar e servir seus próprios tiles vetoriais/raster do OpenStreetMap. |

### Pagamentos e Pix (16)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [soldair/node-qrcode](https://github.com/soldair/node-qrcode) | 8.2k | JavaScript | Gerar QR Code (inclusive Pix) em Node/navegador. |
| [stripe/stripe-node](https://github.com/stripe/stripe-node) | 4.6k | TypeScript | SDK oficial Stripe Node (cartão e Pix onde disponível). |
| [bacen/pix-api](https://github.com/bacen/pix-api) | 3k |  | Especificação oficial da API Pix do Banco Central do Brasil. |
| [mercadopago/sdk-nodejs](https://github.com/mercadopago/sdk-nodejs) | 491 | TypeScript | SDK oficial Node.js do Mercado Pago; cobrar via Pix e outros meios com a API oficial. |
| [open-pix-br/open-pix](https://github.com/open-pix-br/open-pix) | 481 | TypeScript | OpenPix: plataforma/API brasileira de pagamentos via Pix. |
| [mercadopago/sdk-php](https://github.com/mercadopago/sdk-php) | 436 | PHP | SDK oficial PHP do Mercado Pago p/ cobrança, incluindo Pix, no backend. |
| [pagseguro/pagseguro-sdk-php](https://github.com/pagseguro/pagseguro-sdk-php) | 299 | PHP | SDK PagSeguro/PagBank (Pix e cartão). |
| [codespar/mcp-dev-latam](https://github.com/codespar/mcp-dev-latam) | 280 | TypeScript | Servidores MCP open-source de comércio latino: Pix, NF-e, banking e logística. |
| [mercadopago/sdk-python](https://github.com/mercadopago/sdk-python) | 240 | Python | SDK oficial do Mercado Pago para Python, incluindo cobrança Pix. |
| [joseviniciusnunes/qrcode-pix](https://github.com/joseviniciusnunes/qrcode-pix) | 225 | TypeScript | Gerador de QR Code do Pix (BR Code) em TypeScript. |
| [renatomb/php_qrcode_pix](https://github.com/renatomb/php_qrcode_pix) | 220 | PHP | Gerar QR Code Pix estático/dinâmico. |
| [mercadopago/sdk-java](https://github.com/mercadopago/sdk-java) | 178 | Java | SDK oficial Java do Mercado Pago, incluindo Pix. |
| [mercadopago/sdk-js](https://github.com/mercadopago/sdk-js) | 113 | JavaScript | SDK JavaScript oficial do Mercado Pago, incluindo Pix. |
| [mercadopago/sdk-dotnet](https://github.com/mercadopago/sdk-dotnet) | 108 | C# | SDK oficial .NET do Mercado Pago, incluindo Pix. |
| [mercadopago/sdk-react](https://github.com/mercadopago/sdk-react) | 88 | TypeScript | Componentes oficiais Mercado Pago p/ React. |
| [efipay/sdk-node-apis-efi](https://github.com/efipay/sdk-node-apis-efi) | 28 | TypeScript | SDK oficial Efí Bank Node: Pix, boleto, cartão. |

### Publicação, venda e distribuição (16)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [fastlane/fastlane](https://github.com/fastlane/fastlane) | 42.7k | Ruby | Automação de publicação Android/iOS (build, loja, screenshots). |
| [electron-userland/electron-builder](https://github.com/electron-userland/electron-builder) | 14.7k | TypeScript | Empacotar e publicar app/jogo Electron p/ Windows, Mac e Linux. |
| [nexu-io/opengame](https://github.com/nexu-io/opengame) | 7.3k | TypeScript | Agente para criar e publicar jogos Unity/Unreal em plataformas como itch.io e redes de anúncios jogáveis. |
| [Facepunch/Facepunch.Steamworks](https://github.com/Facepunch/Facepunch.Steamworks) | 3.8k | C# | Integração C# com a Steamworks: conquistas, lobby, inventário e recursos da Steam no jogo. |
| [GodotSteam/GodotSteam](https://github.com/GodotSteam/GodotSteam) | 3.8k |  | Steamworks p/ Godot: conquistas, multiplayer Steam, overlay. |
| [rlabrecque/Steamworks.NET](https://github.com/rlabrecque/Steamworks.NET) | 3.7k | C# | Wrapper Steamworks p/ Unity/C#: conquistas, nuvem, ranking e overlay na Steam. |
| [itchio/itch](https://github.com/itchio/itch) | 3k | TypeScript | App desktop do itch.io; referência de loja/distribuição indie. |
| [gronxb/hot-updater](https://github.com/gronxb/hot-updater) | 1.9k | TypeScript | Atualizações OTA self-hosted p/ app mobile React Native, sem passar pela loja a cada correção. |
| [greenheartgames/greenworks](https://github.com/greenheartgames/greenworks) | 1.6k | C++ | Plugin Node p/ integrar jogo Electron/NW.js ao Steamworks. |
| [abarichello/godot-ci](https://github.com/abarichello/godot-ci) | 1.2k | Dockerfile | Imagem Docker e templates de CI para exportar Godot e publicar em GitHub/GitLab Pages e itch.io. |
| [itchio/butler](https://github.com/itchio/butler) | 1k | Go | CLI oficial do itch.io p/ enviar e atualizar build do jogo (butler push). |
| [ceifa/steamworks.js](https://github.com/ceifa/steamworks.js) | 644 | Rust | Steamworks para jogos Electron/NW.js; publicar jogo web na Steam com conquistas e overlay. |
| [code-disaster/steamworks4j](https://github.com/code-disaster/steamworks4j) | 554 | Java | Wrapper Java da API Steamworks para integrar jogo Java à Steam. |
| [Noxime/steamworks-rs](https://github.com/Noxime/steamworks-rs) | 503 | Rust | Bindings Rust do Steamworks SDK p/ publicar jogo Rust/Bevy na Steam. |
| [HouraiTeahouse/bevy_steamworks](https://github.com/HouraiTeahouse/bevy_steamworks) | 304 | Rust | Plugin Bevy para integrar o SDK Steamworks em jogo Rust. |
| [philippj/SteamworksPy](https://github.com/philippj/SteamworksPy) | 273 | Python | API Python para Steamworks, para publicar e integrar jogo Python à Steam. |

### Listas, aprendizado e build (128)

| Repositório | ⭐ | Linguagem | Para que serve |
|---|---|---|---|
| [electron/electron](https://github.com/electron/electron) | 124.4k | C++ | Empacotar jogo web como app desktop (Chromium). |
| [tauri-apps/tauri](https://github.com/tauri-apps/tauri) | 113.9k | Rust | Empacotar jogo web como app desktop leve. |
| [microsoft/TypeScript](https://github.com/microsoft/TypeScript) | 112.1k | Go | JS com tipos; projeto grande de jogo sem quebrar. |
| [microsoft/playwright](https://github.com/microsoft/playwright) | 103k | TypeScript | Testar jogo no navegador automatizado (screenshot, clique, multiplayer). |
| [vitejs/vite](https://github.com/vitejs/vite) | 84.6k | TypeScript | Build/dev server rápido; padrão atual p/ jogo web. |
| [Solido/awesome-flutter](https://github.com/Solido/awesome-flutter) | 62.3k | Dart | Lista curada de bibliotecas e ferramentas Flutter |
| [docker/awesome-compose](https://github.com/docker/awesome-compose) | 46.9k | HTML | Exemplos prontos de stacks com Docker Compose |
| [babel/babel](https://github.com/babel/babel) | 44.1k | TypeScript | Compilador para JavaScript moderno |
| [evanw/esbuild](https://github.com/evanw/esbuild) | 40.3k | Go | Bundler web extremamente rápido |
| [jondot/awesome-react-native](https://github.com/jondot/awesome-react-native) | 35.7k |  | Lista focada de componentes e ferramentas de React Native |
| [tastejs/todomvc](https://github.com/tastejs/todomvc) | 29k | JavaScript | Mesmo app Todo implementado em vários frameworks para comparar sintaxe e arquitetura. |
| [sdras/awesome-actions](https://github.com/sdras/awesome-actions) | 28.5k |  | Lista curada de actions úteis para GitHub Actions |
| [alexpate/awesome-design-systems](https://github.com/alexpate/awesome-design-systems) | 26.6k |  | Coleção focada de design systems reais. |
| [microsoft/typescript-go](https://github.com/microsoft/typescript-go) | 26k | Go | Port nativo do compilador TypeScript em Go, build muito mais rápido. |
| [zhanymkanov/fastapi-best-practices](https://github.com/zhanymkanov/fastapi-best-practices) | 18.4k |  | Convenções e boas práticas reais de FastAPI |
| [ionic-team/capacitor](https://github.com/ionic-team/capacitor) | 17.3k | TypeScript | Empacotar jogo web como app Android/iOS. |
| [vitejs/awesome-vite](https://github.com/vitejs/awesome-vite) | 17.3k | JavaScript | Lista curada de plugins e recursos do Vite |
| [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 16.8k | Python | Skills de agente de IA para Godot, Unity, Unreal, Bevy, Phaser e three.js; ajuda a prototipar e refinar jogo com playtest. |
| [terkelg/awesome-creative-coding](https://github.com/terkelg/awesome-creative-coding) | 15.8k | HTML | Lista de creative coding, arte generativa e interação; referência de efeito e visual para jogo. |
| [webrtc/samples](https://github.com/webrtc/samples) | 14.6k | JavaScript | Demos e exemplos oficiais de WebRTC |
| [rolldown/rolldown](https://github.com/rolldown/rolldown) | 14.2k | Rust | Bundler rápido em Rust compatível com a API do Rollup. |
| [FormidableLabs/webpack-dashboard](https://github.com/FormidableLabs/webpack-dashboard) | 13.9k | JavaScript | Dashboard de CLI para o dev server do webpack |
| [nestjs/awesome-nestjs](https://github.com/nestjs/awesome-nestjs) | 13.2k |  | Recursos curados do ecossistema NestJS. |
| [Unity-Technologies/UnityCsReference](https://github.com/Unity-Technologies/UnityCsReference) | 13.1k | C# | Código C# de referência do Unity p/ estudar API. |
| [humiaozuzu/awesome-flask](https://github.com/humiaozuzu/awesome-flask) | 12.8k |  | Lista curada de recursos e plugins Flask |
| [JoeyDeVries/LearnOpenGL](https://github.com/JoeyDeVries/LearnOpenGL) | 12.7k | C++ | O tutorial clássico de OpenGL/render 3D. |
| [madd86/awesome-system-design](https://github.com/madd86/awesome-system-design) | 12.7k |  | Recursos curados de arquitetura e sistemas distribuídos |
| [ansible/ansible-examples](https://github.com/ansible/ansible-examples) | 12.1k | Shell | Exemplos iniciais de playbooks Ansible para automação de servidores. |
| [gibbok/typescript-book](https://github.com/gibbok/typescript-book) | 10.4k | TypeScript | Livro conciso e gratuito de TypeScript |
| [davidfowl/AspNetCoreDiagnosticScenarios](https://github.com/davidfowl/AspNetCoreDiagnosticScenarios) | 8.5k | C# | Exemplos de padrões quebrados e diagnóstico em ASP.NET Core |
| [tauri-apps/awesome-tauri](https://github.com/tauri-apps/awesome-tauri) | 8.2k |  | Lista curada de apps e plugins Tauri |
| [webpack/webpack-dev-server](https://github.com/webpack/webpack-dev-server) | 7.8k | JavaScript | Servidor de desenvolvimento do webpack com recarregamento no navegador. |
| [htdt/godogen](https://github.com/htdt/godogen) | 7.8k | Python | Skills para agentes de código construírem jogos e cenas renderizáveis por engine; fluxo de produção assistida por IA. |
| [jlfwong/speedscope](https://github.com/jlfwong/speedscope) | 6.8k | TypeScript | Visualizador de profile de performance; achar onde o jogo está gastando CPU e travando. |
| [godotengine/godot-docs](https://github.com/godotengine/godot-docs) | 6k | reStructuredText | Documentação oficial do Godot. |
| [dockersamples/example-voting-app](https://github.com/dockersamples/example-voting-app) | 5.9k | C# | Exemplo de app distribuído em vários contêineres Docker |
| [kornelski/pngquant](https://github.com/kornelski/pngquant) | 5.8k | C | Compressor de PNG com perda para otimizar imagens |
| [PerryTS/perry](https://github.com/PerryTS/perry) | 5.3k | Rust | Compila TypeScript direto para executável nativo. |
| [gfxfundamentals/webgl-fundamentals](https://github.com/gfxfundamentals/webgl-fundamentals) | 5k | HTML | WebGL explicado do zero, sem mágica. |
| [pythonguis/pythonguis-examples](https://github.com/pythonguis/pythonguis-examples) | 4.7k | Python | Exemplos de apps desktop Python com vários toolkits de GUI |
| [hepengwei/visualization-collection](https://github.com/hepengwei/visualization-collection) | 4.6k | TypeScript | Coleção com centenas de exemplos de efeito visual front-end: CSS, Canvas e Three.js para garimpar ideia de efeito. |
| [gmh5225/awesome-game-security](https://github.com/gmh5225/awesome-game-security) | 3.8k | Python | Lista de segurança em jogos: anti-cheat, proteção de cliente e servidor para jogo online. |
| [dawdle-deer/awesome-learn-gamedev](https://github.com/dawdle-deer/awesome-learn-gamedev) | 3.7k |  | Coleção curada de recursos para aprender desenvolvimento de jogos. |
| [unjs/unplugin](https://github.com/unjs/unplugin) | 3.6k | TypeScript | Sistema de plugins unificado para Vite, Rollup, Webpack e esbuild |
| [privatenumber/esbuild-loader](https://github.com/privatenumber/esbuild-loader) | 3.6k | TypeScript | Acelera o webpack usando esbuild |
| [open-telemetry/opentelemetry-demo](https://github.com/open-telemetry/opentelemetry-demo) | 3.5k | TypeScript | Exemplo realista de sistema distribuído instrumentado com OpenTelemetry |
| [michelpereira/awesome-open-source-games](https://github.com/michelpereira/awesome-open-source-games) | 3.5k |  | Jogos open-source p/ estudar código de verdade. |
| [SubmitGame/awesome-decomp-games](https://github.com/SubmitGame/awesome-decomp-games) | 3.4k | Python | Lista de jogos descompilados, source ports e remakes de engine; estudar código de jogo clássico. |
| [matschik/component-party.dev](https://github.com/matschik/component-party.dev) | 3.3k | TypeScript | Compara frameworks JS lado a lado pela sintaxe e recursos de componentes. |
| [Calinou/awesome-gamedev](https://github.com/Calinou/awesome-gamedev) | 3.3k |  | Lista gigante de recursos gratuitos p/ fazer jogo. |
| [immersive-web/webxr](https://github.com/immersive-web/webxr) | 3.2k | Bikeshed | Especificação oficial da WebXR Device API; referência para VR/AR no navegador. |
| [webpack/postcss-loader](https://github.com/webpack/postcss-loader) | 2.8k | JavaScript | Loader PostCSS para webpack |
| [rollup/awesome](https://github.com/rollup/awesome) | 2.7k |  | Lista curada de plugins e recursos Rollup |
| [jsuarezruiz/awesome-dotnet-maui](https://github.com/jsuarezruiz/awesome-dotnet-maui) | 2.7k |  | Lista curada de bibliotecas e recursos .NET MAUI |
| [fengyiqicoder/awesome-fable-5.2](https://github.com/fengyiqicoder/awesome-fable-5.2) | 2.7k |  | Coleção de jogos e mundos 3D web jogáveis com previews; repertório de exemplos para estudar. |
| [luruke/awesome-casestudy](https://github.com/luruke/awesome-casestudy) | 2.6k |  | Lista curada de estudos de caso técnicos de WebGL e desenvolvimento criativo. |
| [nature-of-code/noc-examples-processing](https://github.com/nature-of-code/noc-examples-processing) | 2.6k | Processing | Física, agentes e sistemas naturais em código (Nature of Code). |
| [roninoss/create-expo-stack](https://github.com/roninoss/create-expo-stack) | 2.6k | TypeScript | CLI p/ criar app React Native/Expo já com opção de backend Firebase ou Supabase. |
| [ykob/sketch-threejs](https://github.com/ykob/sketch-threejs) | 2.5k | JavaScript | Coleção de sketches interativos em three.js; garimpar efeito visual e técnica de render para reaproveitar. |
| [mattvh/jekyllthemes](https://github.com/mattvh/jekyllthemes) | 2.3k | CSS | Diretório de temas para blogs Jekyll |
| [MarcSkovMadsen/awesome-streamlit](https://github.com/MarcSkovMadsen/awesome-streamlit) | 2.3k | HTML | Recursos e exemplos do Streamlit |
| [csstools/postcss-preset-env](https://github.com/csstools/postcss-preset-env) | 2.2k | CSS | Converte CSS moderno para navegadores antigos |
| [michelpereira/awesome-games-of-coding](https://github.com/michelpereira/awesome-games-of-coding) | 2.2k |  | Lista curada de jogos que ensinam programação; referência de game design educativo e mecânicas de código. |
| [mobxjs/awesome-mobx](https://github.com/mobxjs/awesome-mobx) | 2.2k |  | Lista curada do ecossistema MobX |
| [zingchart/awesome-charting](https://github.com/zingchart/awesome-charting) | 2.1k |  | Lista curada de bibliotecas de gráficos e dataviz |
| [brabadu/awesome-fonts](https://github.com/brabadu/awesome-fonts) | 2.1k |  | Lista curada de fontes e ferramentas tipográficas |
| [Caerind/AwesomeCppGameDev](https://github.com/Caerind/AwesomeCppGameDev) | 2.1k | Markdown | Lista curada de bibliotecas e recursos C++ para desenvolvimento de jogos. |
| [mikbry/awesome-webgpu](https://github.com/mikbry/awesome-webgpu) | 2k |  | Lista curada do ecossistema WebGPU: bibliotecas, exemplos e recursos. |
| [Elanis/web-to-desktop-framework-comparison](https://github.com/Elanis/web-to-desktop-framework-comparison) | 2k | JavaScript | Comparação objetiva de frameworks desktop web. |
| [hstcscolor/awesome-gameserver-cn](https://github.com/hstcscolor/awesome-gameserver-cn) | 2k |  | Lista de recursos de servidor de jogo (em chinês); referência de backend multiplayer. |
| [jonschlinkert/markdown-toc](https://github.com/jonschlinkert/markdown-toc) | 1.8k | JavaScript | Gera sumário de arquivos Markdown |
| [vuetifyjs/awesome](https://github.com/vuetifyjs/awesome) | 1.8k |  | Recursos curados do ecossistema Vuetify |
| [radek-sprta/awesome-game-remakes](https://github.com/radek-sprta/awesome-game-remakes) | 1.7k |  | Lista mantida de remakes open-source de jogos para estudar código de gênero clássico. |
| [mxschmitt/awesome-playwright](https://github.com/mxschmitt/awesome-playwright) | 1.6k |  | Ferramentas e recursos curados do Playwright |
| [JesseTG/awesome-qt](https://github.com/JesseTG/awesome-qt) | 1.6k |  | Lista focada de ferramentas e bibliotecas do ecossistema Qt. |
| [sjfricke/awesome-webgl](https://github.com/sjfricke/awesome-webgl) | 1.6k |  | Lista curada de WebGL: libs, exemplos e tutoriais. |
| [stevinz/awesome-game-engine-dev](https://github.com/stevinz/awesome-game-engine-dev) | 1.5k |  | Lista de recursos para desenvolver engine de jogo. |
| [godotengine/godot-proposals](https://github.com/godotengine/godot-proposals) | 1.5k |  | Propostas e discussão de recursos do Godot. |
| [Yuan-ManX/ai-game-devtools](https://github.com/Yuan-ManX/ai-game-devtools) | 1.4k | JavaScript | Hub de ferramentas de IA para game dev: imagem, textura, shader, modelo 3D, animação, áudio e voz. |
| [puxiao/threejs-tutorial](https://github.com/puxiao/threejs-tutorial) | 1.3k |  | Tutorial completo de Three.js (em chinês) para estudar render 3D web passo a passo. |
| [PyHAT-stack/awesome-python-htmx](https://github.com/PyHAT-stack/awesome-python-htmx) | 1.3k |  | Lista curada de desenvolvimento web Python com htmx |
| [marukrap/RoguelikeDevResources](https://github.com/marukrap/RoguelikeDevResources) | 1.3k |  | Lista curada de recursos para desenvolver roguelike. |
| [Siilwyn/awesome-pixel-art](https://github.com/Siilwyn/awesome-pixel-art) | 1.3k |  | Lista curada de tudo sobre pixel art: ferramenta, tutorial, paleta e referência. |
| [sturobson/Awesome-Design-Tokens](https://github.com/sturobson/Awesome-Design-Tokens) | 1.3k |  | Recursos curados sobre design tokens |
| [yrgo/awesome-educational-games](https://github.com/yrgo/awesome-educational-games) | 1.2k |  | Lista de jogos educativos para aprender editor, linguagem e programação jogando. |
| [PostHog/posthog.com](https://github.com/PostHog/posthog.com) | 1.2k | TypeScript | Documentação e handbook do PostHog |
| [hzoo/awesome-gametalks](https://github.com/hzoo/awesome-gametalks) | 1.2k |  | Lista curada de palestras de desenvolvimento e design de jogos para estudar com quem faz. |
| [bestofjs/javascript-risingstars](https://github.com/bestofjs/javascript-risingstars) | 1.2k | Astro | Panorama anual do ecossistema JavaScript e frontend |
| [OTFCG/Awesome-Game-Analysis](https://github.com/OTFCG/Awesome-Game-Analysis) | 1.2k | Python | Coleção de recursos de análise técnica de videogames para estudar como jogos funcionam. |
| [xiaoiver/infinite-canvas-tutorial](https://github.com/xiaoiver/infinite-canvas-tutorial) | 1.1k | TypeScript | Tutorial de canvas infinito; base para editor, mapa ou mundo 2D navegável. |
| [simoninithomas/awesome-ai-tools-for-game-dev](https://github.com/simoninithomas/awesome-ai-tools-for-game-dev) | 1.1k |  | Lista curada de ferramentas de IA para desenvolvedores de jogos. |
| [webgpu/webgpufundamentals](https://github.com/webgpu/webgpufundamentals) | 1.1k | HTML | WebGPU explicado do zero com exemplos; aprender a API gráfica nova do navegador. |
| [spookylukey/django-htmx-patterns](https://github.com/spookylukey/django-htmx-patterns) | 1.1k | JavaScript | Padrões Django + htmx com código de exemplo completo |
| [stefanjudis/tiny-helpers](https://github.com/stefanjudis/tiny-helpers) | 1k | Nunjucks | Coleção de ferramentas web úteis para desenvolvimento |
| [egoist/esbuild-register](https://github.com/egoist/esbuild-register) | 1k | TypeScript | Transpila JSX, TypeScript e ESNext na hora usando esbuild. |
| [preactjs/awesome-preact](https://github.com/preactjs/awesome-preact) | 1k |  | Lista curada do ecossistema Preact |
| [proyecto26/awesome-jsgames](https://github.com/proyecto26/awesome-jsgames) | 1k |  | Lista curada de jogos em JavaScript para estudar e jogar. |
| [matt-auckland/retro-css](https://github.com/matt-auckland/retro-css) | 963 |  | Lista de frameworks CSS retrô p/ UI com cara de console antigo. |
| [module-federation/vite](https://github.com/module-federation/vite) | 908 | TypeScript | Plugin Vite para Module Federation, microfrontends compartilhando código. |
| [gkjohnson/threejs-sandbox](https://github.com/gkjohnson/threejs-sandbox) | 875 | Roff | Experimentos e extensões do Three.js de um dos principais contribuidores do ecossistema. |
| [Swatinem/rollup-plugin-dts](https://github.com/Swatinem/rollup-plugin-dts) | 873 | TypeScript | Gera arquivos de tipos .d.ts no build com Rollup |
| [looeee/discoverthreejs-site](https://github.com/looeee/discoverthreejs-site) | 841 | JavaScript | Site e código do livro Discover three.js; aprender Three.js com exemplos. |
| [mattpocock/xstate-catalogue](https://github.com/mattpocock/xstate-catalogue) | 835 | TypeScript | Catálogo interativo de máquinas de estado XState bem projetadas. |
| [javafx-maven-plugin/javafx-maven-plugin](https://github.com/javafx-maven-plugin/javafx-maven-plugin) | 830 | Java | Plugin Maven para build de apps JavaFX |
| [dragonir/threejs-odessey](https://github.com/dragonir/threejs-odessey) | 764 | JavaScript | Projeto de curso avançado de Three.js/WebGL com exemplos práticos de técnicas visuais. |
| [postcss/gulp-postcss](https://github.com/postcss/gulp-postcss) | 762 | JavaScript | Processar CSS com PostCSS no Gulp |
| [a7ul/esbuild-node-tsc](https://github.com/a7ul/esbuild-node-tsc) | 696 | JavaScript | Build rápido de projetos Node TypeScript com esbuild |
| [ritwickdey/vscode-live-sass-compiler](https://github.com/ritwickdey/vscode-live-sass-compiler) | 647 | TypeScript | Compila Sass/SCSS em tempo real no VS Code com live reload. |
| [eliemichel/LearnWebGPU](https://github.com/eliemichel/LearnWebGPU) | 643 | C++ | Guia para usar WebGPU em aplicações gráficas nativas em C++. |
| [egoist/rollup-plugin-esbuild](https://github.com/egoist/rollup-plugin-esbuild) | 640 | TypeScript | Usa esbuild dentro do Rollup |
| [uheartbeast/youtube-tutorials](https://github.com/uheartbeast/youtube-tutorials) | 628 | GDScript | Tutoriais de God/GameMaker com código. |
| [scssphp/scssphp](https://github.com/scssphp/scssphp) | 626 | PHP | Compilador SCSS em PHP |
| [droptheplot/awesome-phoenix](https://github.com/droptheplot/awesome-phoenix) | 617 | Elixir | Lista curada de apps e recursos Phoenix |
| [pradel/create-react-app-esbuild](https://github.com/pradel/create-react-app-esbuild) | 559 | JavaScript | Usa esbuild no Create React App p/ compilar mais rápido |
| [hjlld/LearningWebGPU](https://github.com/hjlld/LearningWebGPU) | 557 | TypeScript | Tutoriais de WebGPU com WGSL e GLSL/SPIR-V; aprender a API gráfica nova do navegador. |
| [raghur/mermaid-filter](https://github.com/raghur/mermaid-filter) | 551 | JavaScript | Filtro Pandoc para renderizar diagramas Mermaid em documentos Markdown. |
| [samdauwe/webgpu-native-examples](https://github.com/samdauwe/webgpu-native-examples) | 539 | C | Exemplos em C de renderização e computação em WebGPU nativo. |
| [DioxusLabs/example-projects](https://github.com/DioxusLabs/example-projects) | 527 | Rust | Projetos de exemplo de interfaces em Rust com Dioxus |
| [FatehAK/vite-plugin-image-optimizer](https://github.com/FatehAK/vite-plugin-image-optimizer) | 521 | TypeScript | Otimiza imagens do build Vite com Sharp e SVGO |
| [playcanvas/awesome-playcanvas](https://github.com/playcanvas/awesome-playcanvas) | 512 |  | Lista curada de assets e recursos de PlayCanvas para garimpar exemplo e ferramenta da engine. |
| [liveviews/liveviews](https://github.com/liveviews/liveviews) | 504 |  | Lista de equivalentes ao Phoenix LiveView em outras linguagens |
| [mikeroyal/Game-Console-Dev-Guide](https://github.com/mikeroyal/Game-Console-Dev-Guide) | 362 | C++ | Guia de desenvolvimento p/ Xbox Series, PS5, Switch e Steam Deck com Unreal/Unity/Godot. |
| [Bozar/GodotRoguelikeTutorial](https://github.com/Bozar/GodotRoguelikeTutorial) | 279 | GDScript | Guia passo a passo para construir um roguelike no Godot. |
| [ABelliqueux/nolibgs_hello_worlds](https://github.com/ABelliqueux/nolibgs_hello_worlds) | 217 | C | Exemplos básicos de programação PS1 (PsyQ sem libgs); estudar homebrew e render retrô. |
| [psx-spx/psx-spx.github.io](https://github.com/psx-spx/psx-spx.github.io) | 177 | Awk | Referência técnica do hardware original do PlayStation; base para homebrew e para emular o visual PS1 com fidelidade. |
| [wh0am1-dev/pico8-api](https://github.com/wh0am1-dev/pico8-api) | 156 | HTML | Documentação organizada da API do PICO-8, console de fantasia retrô. |
| [harismuneer/Awesome-Python-Games](https://github.com/harismuneer/Awesome-Python-Games) | 135 | Python | Coleção de jogos interativos em Python para aprender programando: exemplos pequenos e legíveis de mecânica. |
| [justxor/awesome-decomp-games-ru](https://github.com/justxor/awesome-decomp-games-ru) | 120 | Python | Catálogo de descompilações, recompilações e ports nativos de jogos clássicos para PC, mobile e navegador. |
