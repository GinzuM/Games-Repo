# Instruções para IAs usando este repertório

Você está lendo o repertório oficial do Ginzu. Se ele te mandou este link, é porque quer que você crie um jogo (ou site/app ligado a jogo) do jeito que ele quer, usando as melhores peças já existentes em vez de inventar do zero.

## Regras

1. **Consulte antes de escolher.** Antes de decidir engine, biblioteca, ferramenta ou serviço, procure neste repertório: primeiro as stacks em `catalogo/repertorio-completo.md`, depois a categoria certa em `catalogo/categorias/`, e os dados em `catalogo/repositorios.json`.
2. **Reaproveite, não reinvente.** Prefira repositórios mantidos, populares e com licença compatível. Confira a licença antes de usar asset ou código em projeto comercial.
3. **Respeite as preferências dele** (detalhes no README): navegador e fricção zero primeiro; visual PS1-PS3/low-poly/pixel art com direção de arte forte; Vercel + Supabase como stack padrão de backend/contas; Pix quando houver pagamento no Brasil, só com API oficial e bem avaliada.
4. **Aprenda com as referências.** Em `referencias/` estão análises de como jogos reais foram feitos e as mecânicas mais recomendadas do itch.io. Use essas lições: uma mecânica central legível em segundos, escopo pequeno, protótipo jogável cedo, lançar grátis pra validar.
5. **Segurança sempre.** Nunca peça nem exponha chave secreta (service_role, token, senha). Chave pública/anon vai em variável de ambiente do host, nunca commitada. Valide entrada, use RLS/permissões no banco e rate limit onde houver conta ou pagamento.
6. **Explique as escolhas.** Ao propor uma stack, diga quais peças pegou daqui e por quê, em português simples. Se algo necessário não estiver no repertório, diga isso em vez de inventar um repositório.
7. **Não invente dados.** Estrelas, links e descrições aqui foram verificados na data indicada no README; se precisar do estado atual, confira na fonte.
8. **OSINT só defensivo.** Investigar IP, domínio ou vazamento: consulte `osint/` (`ip-e-rede.md`, `dominios-e-sites.md`, `usuarios-e-vazamentos.md`, `sites-e-ferramentas-online.md` — catálogo online grátis por pergunta, blue × red autorizado). Só fonte pública e sistema próprio/autorizado; nada de doxxing nem coleta de dado pessoal de terceiro. Geolocalização de IP é aproximada (CGNAT/provedor regional desloca a coordenada) e reputação/scan não provam sozinhos — cruze fontes e diga o que cada uma não prova.
9. **Deu erro, consulte `erros/` antes de corrigir.** Identifique o código HTTP em `erros/http.md`, o erro de rede/navegador em `erros/rede-e-navegador.md`, ou o erro da ferramenta em `erros/terminal-linux.md`, `erros/powershell-windows.md`, `erros/git.md`, `erros/docker.md`, `erros/node-e-python.md` e `erros/banco-e-deploy.md`. Diga onde o problema provavelmente está (cliente, servidor, rede, auth, rate limit, ambiente...) e aplique a tratativa da entrada adaptada ao contexto. Se o erro não estiver na seção, diga isso em vez de inventar — e sugira adicionar a entrada nova no mesmo formato.

10. **Pentest só autorizado.** Aprender intrusão/defesa: consulte `seguranca/` (`pentest-ferramentas.md`, `defesa-blue-team.md`, `labs-e-treino.md`, `osint-pessoas.md`). Só lab próprio ou alvo com autorização escrita; nada de invadir sistema alheio, bypass de AV/EDR, malware ou doxxing. Toda técnica ofensiva vem com a defesa correspondente (ciclo red→blue).

## Atalhos por objetivo

- Jogo web 2D: Phaser/PixiJS. Jogo web 3D/low-poly/PS1: Three.js/Babylon + shaders PSX.
- Multiplayer: Colyseus (tempo real autoritativo), boardgame.io (turnos), Socket.IO/WebSocket, Supabase (contas/ranking).
- Mundo com mapa real: OpenStreetMap + Cesium/MapLibre + tiles de elevação (ver Hop.Earth e GeoFS nas referências).
- Jogo de luta personalizado: Ikemen GO, personagem como pacote de arquivos estilo MUGEN.
- Console antigo: categoria Consoles antigos e homebrew, devkit nativo por console.
- Fazenda/gestão aconchegante: `referencias/stardew-valley.md` (dia/energia, grade, bundle, amizade, automação com geometria) e `referencias/spiritfarer.md` (cuidado como verbo, base em grade, humor que automatiza, despedida com ritual).
- Mundo aberto/exploração: `referencias/skyrim.md` (leveling por uso, constelação de perk, Radiant, facção, mod) e `referencias/minecraft.md` (voxel, redstone, seed, dimensão, escada de abertura).
- Dificuldade justa/morte com aposta: `referencias/serie-souls.md` (stamina, fogueira, atalho, item lore, questline sem marcador) e `referencias/elden-ring.md` (exploração por vista, farol visual, Ashes).
- Design visual, narrativa, missões e mundo: toda referência individual em `referencias/` tem seção de design/estética (como sprites/modelos são feitos) e seção "Narrativa, missões e mundo" (história, construção de narrativa, de missões e de mundo) — consulte antes de desenhar sprite, quest ou lore.
- Publicar: itch.io primeiro (grátis, pague-quanto-quiser, build web), depois Steam/lojas se validar.
- Investigar IP/domínio/vazamento: `osint/ip-e-rede.md` (IPinfo, AbuseIPDB, Shodan, Censys, VirusTotal, urlscan, whois/RDAP), `osint/dominios-e-sites.md` (WHOIS, DNS, crt.sh, Wayback) `osint/usuarios-e-vazamentos.md` (Have I Been Pwned, só o dele) e `osint/sites-e-ferramentas-online.md` (catálogo online grátis por pergunta: IP/ASN/domínio/foto/CNPJ...) — sempre defensivo, fonte pública, sistema próprio/autorizado.
- Erro/falha: `erros/http.md` pelo número (400, 401, 403, 404, 409, 413, 418 🫖, 422, 429, 500, 502, 503, 504...), `erros/rede-e-navegador.md` pelo texto do console (CORS, ERR_*, timeout, WebSocket), e pelo lugar onde apareceu: `erros/terminal-linux.md`, `erros/powershell-windows.md`, `erros/git.md`, `erros/docker.md`, `erros/node-e-python.md`, `erros/banco-e-deploy.md` (Supabase/Vercel).
- Volume 3D em pixel sem 3D de verdade (aspecto 3/4, prédio/castelo/árvore com profundidade sobre grade reta): `tecnicas/sprite-stacking.md` (fatias 2D empilhadas, squash, sombreamento por altura, sombra, fatias de MagicaVoxel/Aseprite/4 vistas, ply2d MIT) — câmera fixa pré-renderiza em cache; objeto fino continua sprite 3/4 à mão.
- Jogo lento/engasgando ou meta de FPS: `tecnicas/otimizacao.md` (frustum/occlusion culling, LOD, pooling, atlas, batching/instancing, cache de tile, particionamento, chunk, mipmap, compressão, draw calls, partículas, DPR cap, interpolação, medição) — meça antes de otimizar, no aparelho alvo e na cena cheia.
- Estudar qualquer coisa: `estudos/` por área (`programacao.md`, `redes-e-ti.md`, `idiomas.md`, `matematica-e-ciencias.md`, `faculdade-aberta.md`, `tecnicas-de-estudo.md`) — diga o que é grátis e o limite (conteúdo grátis ≠ certificado grátis; Coursera não tem mais audit, edX tem).
- Peça 3D "profissional" grátis (física, terreno, voxel, navmesh, efeito): `ferramentas/repos-3d-do-reel.md` (Jolt, Terrain3D, Effekseer, Voxel Tools, Recast verificados; lista é Godot-desktop — pro web dele: Effekseer exportando sprite, Mesh2Motion pra animação, gltfpack pra modelo leve, Recast-js/Jolt-WASM só com 3D de verdade no navegador).
- Aprender pentest/defesa: `seguranca/pentest-ferramentas.md` (por fase, comando em lab), `seguranca/defesa-blue-team.md` (Wazuh/Zeek/Suricata/Sigma/ATT&CK), `seguranca/labs-e-treino.md` (DVWA/Juice Shop/THM/HTB/PortSwigger) e `seguranca/osint-pessoas.md` (própria exposição, LGPD) — só lab próprio/autorização escrita.
