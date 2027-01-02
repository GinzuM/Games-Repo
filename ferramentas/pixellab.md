# PixelLab — IA de pixel art pra jogo, verificada

Origem: short do YouTube que o Ginzu mandou em 2027-01-02 ([youtube.com/shorts/V9Vn0ARLjXQ](https://youtube.com/shorts/V9Vn0ARLjXQ)), cuja descrição aponta pro [PixelLab](https://www.pixellab.ai/). Verificado em **2027-01-02** nas páginas oficiais: [site](https://www.pixellab.ai/), [docs — formas de usar](https://www.pixellab.ai/docs/ways-to-use-pixellab), [página do MCP](https://www.pixellab.ai/mcp), [página da API](https://www.pixellab.ai/pixellab-api), [FAQ](https://www.pixellab.ai/docs/faq) e [termos de serviço](https://www.pixellab.ai/termsofservice). Preço de assinatura conferido no mesmo dia na lista oficial que a própria página de preços carrega. Limites de gerações/tamanho vêm da tabela de preços oficial (que carrega via JavaScript e não renderiza em leitura simples), conferidos contra registros datados dela de dezembro de 2026 — se for assinar, reconfira na página antes.

**Resumo honesto antes do detalhe:** o [PixelLab](https://www.pixellab.ai/) é um gerador de IA **só de pixel art de jogo**, não um gerador de imagem genérico disfarçado. O diferencial de verdade é o que gerador comum não faz: mesmo personagem em **4 ou 8 direções**, animação frame a frame, tileset que encaixa, PNG com transparência, tudo em grade de pixel de verdade. Roda na nuvem (GPU deles), então funciona no navegador e no celular sem PC forte. O trial gratuito é generoso o bastante pra testar de verdade e o uso comercial é permitido até nele. Os poréns: é assinatura em dólar, ferramenta de mapa/tileset fica fora do trial, "geração" não é "imagem" (ferramenta avançada gasta várias), e animação deriva nos frames finais — sai 80% pronto, os 20% finais são limpeza manual.

---

## O que é e pra que serve

- **[PixelLab](https://www.pixellab.ai/)** — finalidade: gerar asset pixel art pronto pra jogo a partir de texto, imagem de referência ou concept art. Quando usar: quando o gargalo do jogo é sprite (personagem, inimigo, objeto, tile, UI) e desenhar tudo à mão travaria o projeto. Quando **não** usar: jogo 3D/low-poly, arte em alta resolução, ou quando o estilo já está fechado à mão e consistência total importa mais que velocidade.
- **Personagem e rotação** — gera o mesmo personagem/objeto em 4 ou 8 direções (top-down, isométrico, oblíquo), a partir de descrição, sprite de referência ou concept art. É o recurso mais difícil de replicar em gerador genérico e o coração da ferramenta.
- **Animação** — andar, correr, atacar e ação customizada por texto, por esqueleto (pose frame a frame) ou pelo criador automático de personagem; exporta spritesheet ou frames individuais, com preview. Finalidade: ciclo de movimento sem animar pixel a pixel.
- **Tileset, mapa e ambiente** — tileset Wang top-down, set de plataforma side-scroller, tile isométrico/hexagonal, mapa top-down/side-scroller, textura que repete sem emenda e cena/fundo em pixel art. Finalidade: chão e cenário que encaixam sem costura visível. **Atenção:** ferramenta de mapa não entra no trial gratuito.
- **UI, fonte e efeito** — elemento de interface (barra de vida, botão, slot, menu), fonte pixel exportável e efeito animado. Finalidade: HUD no mesmo estilo do sprite, sem desenhar botão por botão.
- **Edição e consistência de estilo** — inpainting de verdade (muda roupa/acessório vendo a imagem original), imagem de referência de estilo pra manter o conjunto parecido, remover fundo, reduzir paleta, converter imagem comum em pixel art de grade limpa ([image-to-pixel-art](https://www.pixellab.ai/image-to-pixel-art) — finalidade: resgatar arte gerada fora ou foto e virar sprite utilizável).
- **Saída** — PNG com fundo transparente, spritesheet e frames separados; personagem/objeto também exporta em formato do [Aseprite](https://www.aseprite.org/) (editor de pixel art profissional, pago) pela API. Finalidade: entrar direto no jogo web (Phaser/canvas) sem etapa de recorte.

## Formas de usar (escolha pela fricção, não pelo hype)

1. **[Criador web simples](https://www.pixellab.ai/docs/ways-to-use-pixellab)** — finalidade: gerar rápido no navegador, inclusive no celular. Quando usar: primeiro teste, sprite avulso, ideia rápida. É o caminho de menor fricção pro Ginzu.
2. **[Criador de personagens](https://www.pixellab.ai/docs/ways-to-use-pixellab)** — finalidade: personagem 4/8 direções já animado a partir de texto, com exportação de spritesheet. Quando usar: montar elenco de RPG top-down/3/4.
3. **[Editor no navegador baseado no Pixelorama](https://www.pixellab.ai/docs/ways-to-use-pixellab)** — finalidade: editar pixel a pixel e gerar com IA no mesmo lugar, sem instalar nada; o [Pixelorama](https://orama-interactive.itch.io/pixelorama) é o editor open source gratuito por baixo. Limite: só navegador desktop, não funciona no celular.
4. **[Extensão pro Aseprite](https://www.pixellab.ai/docs/installation)** — finalidade: gerar dentro do editor profissional, pra quem já desenha lá. Exige [Aseprite](https://www.aseprite.org/) completo **v1.3.7 ou mais novo** (a versão trial do Aseprite não aceita plugin). Quando usar: só se um dia houver fluxo Aseprite no PC; hoje é peso morto.
5. **[MCP / AI Agent Toolkit](https://www.pixellab.ai/mcp)** — finalidade: agente de código ([Claude Code](https://claude.com/product/claude-code), [Cursor](https://cursor.com/), Codex e outros clientes MCP) gera sprite, animação e tileset enquanto programa, com **mais de 120 ferramentas** expostas no servidor remoto oficial. Quando usar: projeto em que o agente já está construindo o jogo e o asset entra direto no código. **Exige assinatura ativa ou créditos** segundo a [documentação oficial](https://www.pixellab.ai/docs/ways-to-use-pixellab) — não conte com ele no trial, mesmo que algum material de marketing sugira o contrário.
6. **[API REST](https://www.pixellab.ai/pixellab-api)** — finalidade: gerar asset por código, em pipeline próprio ou dentro do jogo ao vivo; tem [SDK Python oficial](https://github.com/pixellab-code/pixellab-python) (`pip install pixellab`) e SDK JavaScript. Quando usar: automação em lote ou recurso do próprio jogo. Uso programático só pela API oficial, pelos [termos](https://www.pixellab.ai/termsofservice); revender/montar serviço em cima pede conversa com eles.

## Preço e o que o gratuito permite de verdade

Verificado em 2027-01-02 (assinatura na lista oficial; limites na tabela de preços oficial registrada em dezembro de 2026):

| Plano | Preço | Gerações/mês | Tamanho máx. | O que destrava |
|---|---|---|---|---|
| Trial gratuito | US$ 0, **sem cartão** | 40 rápidas, depois 5 lentas/dia (acumula até 20) | 200×200 | Criação, rotação, inpainting básico, animação por texto simples, uso comercial. **Sem ferramenta de mapa** |
| Pixel Apprentice (Tier 1) | US$ 12/mês ou US$ 99/ano | 2.000 | 320×320 | Animação por esqueleto, mapa/tileset |
| Pixel Artisan (Tier 2) | US$ 24/mês ou US$ 220/ano | 5.000 | 512×512 | Fila prioritária, até 10 jobs em paralelo, ferramentas experimentais |
| Pixel Architect (Tier 3) | US$ 50/mês ou US$ 500/ano | 10.000 | 512×512 | Prioridade máxima, até 20 jobs em paralelo |

- **"Geração" não é "imagem".** Ferramenta avançada gasta várias gerações por saída (edição caprichada, tileset e UI custam 10 ou mais). Na prática, as 40 do trial rendem um punhado de personagens animados, não 40 sprites finais — suficiente pra julgar qualidade, insuficiente pra produzir um jogo inteiro.
- **API por chamada** (estimativa oficial, preço provisório que varia com o pedido): imagem Pro Flash 64×64 ≈ **US$ 0,024** e 128×128 ≈ **US$ 0,029**; personagem em 8 direções ≈ US$ 0,053–0,059; gerador Pro ≈ US$ 0,08 até 256×256 e US$ 0,15 até 512×512. Ou seja, centavos por asset, mas **não** a fração de centavo que post de rede social costuma anunciar.
- Sem pagamento único: é assinatura, justificada por eles pelo custo de GPU na nuvem ([FAQ oficial](https://www.pixellab.ai/docs/faq)). Preço em dólar, sem preço regional brasileiro encontrado — pro Ginzu, o Tier 1 só se paga em mês de produção de asset de verdade, não como assinatura esquecida.

## Licença (o ponto forte)

- Pelos [termos de serviço](https://www.pixellab.ai/termsofservice) (cláusulas 1.3 e 3.3): **você é dono do direito autoral do que cria**, uso comercial e não comercial liberado sem pedir permissão — e a tabela de preços lista uso comercial **inclusive no trial gratuito**. Dá pra vender jogo com sprite gerado no trial.
- A exceção: **proibido usar as saídas pra treinar outros modelos** sem permissão escrita (cláusulas 1.2 e 3.3). Também vale a licença Open RAIL-M sobre o modelo (restrições de uso abusivo) e a responsabilidade por não infringir direito de terceiro é sua — não suba arte alheia como referência esperando que a licença cubra.
- Eles declaram não treinar modelo com entrada/saída do usuário e não armazenar imagem fora do que a ferramenta avisar ([FAQ oficial](https://www.pixellab.ai/docs/faq) e cláusula 3.4). Como toda cláusula de serviço, pode mudar com aviso (2.1/2.3): reconfira antes de lançar comercialmente.
- Se o jogo for pra Steam um dia: a própria FAQ lembra que a Valve pede declaração de uso de IA no formulário da loja. Declarar, não esconder.

## Limitações honestas

- **Animação deriva.** Relato consistente de quem testou: os primeiros frames seguram forma e paleta, os finais escorregam — fivela muda de lugar, cabelo desloca, arma muda de espessura. É primeira passada rápida, não arte final: reserve tempo de limpeza manual no editor (o próprio Pixelorama do navegador ou Aseprite) frame a frame.
- **Consistência de conjunto é o outro calcanhar.** Dez assets gerados em sessões diferentes podem não parecer do mesmo artista; referência de estilo ajuda, não resolve. Paleta travada e uma passada de normalização fazem parte do fluxo, não são opcionais.
- **Trial não testa o melhor da ferramenta.** Mapa/tileset e animação por esqueleto são pagos; o trial julga personagem/rotação/animação simples. Não decida assinatura pelo trial achando que viu tudo, nem descarte a ferramenta só pelo trial.
- **Tamanho pequeno por plano.** 200×200 no trial e 320×320 no Tier 1 bastam pra sprite de jogo 2D, mas cena grande detalhada pede Tier 2. Pra pixel art de verdade isso raramente é problema — sprite bom é pequeno.
- **Dependência de serviço.** Modelo roda na nuvem deles: sem internet, sem geração; se o serviço mudar preço/regra ou fechar, o pipeline para. Asset já exportado é seu e continua funcionando — exporte e guarde no repo, não deixe só na conta.
- **Não testamos aqui.** Esta entrada é verificação de fonte oficial, não teste prático: ninguém criou conta nem gerou imagem pra escrever isto. Qualidade real no estilo do Ginzu só o trial dele responde.

## Relação com os projetos do Ginzu

- **Reino Minado — candidato a testar, não solução prometida.** O jogo usa sprite pixel art 3/4 sobre grade reta (castelo de 1 tile, tile fechado esconde conteúdo, número grande e legível). Personagem/objeto em 4/8 direções, objeto com volume e UI no mesmo estilo são exatamente o tipo de asset que o PixelLab promete. O teste honesto no trial: gerar **um** prédio/objeto e **um** personagem no tamanho real do tile, pôr na grade ao lado dos sprites atuais e julgar no celular — leitura, paleta e encaixe 3/4. Se o volume sair "top-down genérico" ou brigar com a interface A (pedra, madeira e ouro), descarta sem custo. Tileset de chão, que seria o uso mais óbvio, **não dá pra julgar no trial** porque mapa é pago.
- **BuddyPoke Party e Quartinho do Ginzu — não serve.** Os dois são 3D low-poly/PS1; PixelLab é 2D pixel. No máximo geraria ícone/UI pixel, o que quebraria a identidade visual dos dois. Não forçar.
- **Halloween Brasileiro e jogo 2D futuro** — se um dia precisar de elenco pixel animado rápido (carta, inimigo, NPC), é a ferramenta certa pra prototipar; arte final continua pedindo limpeza e direção.
- **Agente gerando asset (MCP)** combina com o fluxo dele (agente constrói, Ginzu julga por print), mas exige assinatura/crédito e token na configuração do agente — segredo fora de repo, como sempre. Só depois de o trial provar que o estilo serve; MCP sem estilo validado é só gastar geração mais rápido.

## Veredito

Vale testar no trial gratuito, sem cartão e sem compromisso, com um objetivo só: um objeto e um personagem no tamanho e no ângulo do Reino Minado, julgados na grade e no celular. Se encaixar, o Tier 1 (US$ 12) se justifica **num mês de produção de asset**, destravando tileset e esqueleto; fora de mês de produção, cancela. Não assinar pelo hype do short, não esperar arte final sem limpeza, e não usar em projeto 3D.
