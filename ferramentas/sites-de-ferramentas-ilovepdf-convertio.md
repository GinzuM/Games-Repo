# Sites de ferramentas online — iLovePDF e Convertio

> Análise pedida pelo Ginzu em 2026-12-26, a partir das páginas públicas dos dois sites (home, página de ferramenta, preços/termos) e de fontes de terceiros citadas no fim. Objetivo: aprender o que eles fazem para reaproveitar em projetos web próprios. Nada aqui é cópia de marca, texto ou design deles — só o modelo.

## Os dois em uma frase

- **iLovePDF** (Barcelona, desde 2010): um nicho só, PDF, com ~30 ferramentas de uma tarefa cada. Cada ferramenta é uma página, cada página é uma busca do Google. Escala absurda: a própria empresa fala em 860 milhões de visitantes únicos/ano e 20 milhões de usuários/dia (out/2026); estimativas de terceiros variam, mas ficam na casa das centenas de milhões de visitas/mês, com Brasil entre os maiores países.
- **Convertio**: o oposto, largura total — mais de 300 formatos e 25.600 pares de conversão (imagem, documento, vídeo, áudio, ebook, fonte, arquivo). A home exibe um contador ao vivo de bilhões de arquivos convertidos como prova social.

Os dois são o mesmo negócio por ângulos diferentes: **ferramenta gratuita que resolve uma tarefa urgente em 3 cliques, tráfego orgânico de busca, e assinatura para quem usa muito.**

## Catálogo: cada ferramenta vira uma página

### iLovePDF — profundidade num nicho

A home em português lista as ferramentas em grade, agrupadas por abas: Organizar PDF, Otimizar PDF, Converter PDF, Editar PDF, Segurança de PDF, PDF Intelligence (IA). São ~30 ferramentas: juntar, dividir, comprimir, PDF→Word/PowerPoint/Excel/JPG/Markdown, Word/PowerPoint/Excel/HTML/JPG→PDF, editar, assinar, marca d'água, rodar, desbloquear, proteger, organizar, PDF/A, reparar, números de página, digitalizar, OCR, comparar, ocultar (redact), recortar, formulários, resumir com IA, traduzir com IA.

Cada ferramenta tem URL curta nomeada pela tarefa, traduzida por idioma: `/pt/juntar_pdf`, `/merge_pdf`, `/compress_pdf`, `/pdf_to_word`. A página da ferramenta é quase só a ferramenta: título, uma frase de explicação, botão gigante "Selecionar arquivos PDF" e "ou arraste e solte os PDFs aqui". Sem texto longo, sem tutorial — **a ferramenta é a página**.

O sitemap tem ~1.415 URLs e só ~50 posts de blog: ou seja, o site é quase inteiro páginas de ferramenta × idiomas. Não é conteúdo que atrai tráfego, é utilidade.

### Convertio — largura combinatória

O catálogo não é uma lista de ferramentas, é uma matriz: formato de origem × formato de destino. Cada par vira uma página própria (`/heic-to-jpg/`, `/png-to-webp/`, `/mp4-to-gif/`...), centenas delas, cada uma mirando exatamente a busca "heic to jpg", "converter png para webp". Isso é **SEO programático**: páginas geradas de dados (um template + tabela de formatos), cada uma respondendo uma busca específica de cauda longa.

A home, em contraste, é genérica de propósito: um único botão "Selecionar arquivos", você solta qualquer arquivo e escolhe o formato de saída depois. Quem chega pela busca cai direto na página do par certo; quem chega pela home usa o conversor universal.

### A lição de SEO dos dois

1. **Uma página por intenção de busca.** Ninguém busca "ferramentas de PDF", busca "juntar pdf online". A página que responde exatamente isso, com a ferramenta funcionando acima da dobra, ganha.
2. **URL é a palavra-chave.** Curta, legível, na língua do usuário.
3. **A ferramenta funciona sem conta e sem instalação.** O Google premia porque o usuário resolve e não volta pra busca.
4. **Idioma multiplica o catálogo.** As mesmas 30 ferramentas em dezenas de idiomas viram 1.400 páginas. O Brasil é um dos maiores públicos do iLovePDF — traduzir não é detalhe, é o negócio.
5. **Cuidado com página fina:** gerar 500 páginas trocando só as variáveis do template é padrão "doorway" e hoje é punido. Cada página precisa de valor próprio (dados do formato, opções reais da conversão, FAQ específico).

## UX do fluxo: 3 passos e nenhum atrito

O fluxo dos dois é idêntico e é o coração do produto:

1. **Arrastar ou selecionar** o arquivo (botão gigante, área de drop na página inteira, também aceita Google Drive/Dropbox/URL no iLovePDF).
2. **Ajustar opções mínimas** (ordem das páginas, nível de compressão, formato de saída, qualidade/codec no vídeo) e clicar no botão de ação com o nome da tarefa ("Juntar PDF", "Converter").
3. **Baixar** o resultado. Na tela de download aparecem as próximas ferramentas relacionadas ("agora comprima", "converta para Word") — o usuário entra numa esteira de tarefas.

Detalhes que importam:

- **Zero cadastro para usar.** Conta só aparece quando há limite, histórico, assinatura ou ferramenta de IA. Pedir login antes de entregar valor mataria o modelo.
- **O limite aparece no momento da dor, não antes.** Você usa de graça até bater no teto (arquivo grande demais, lote grande demais, muitas tarefas), e aí o upsell Premium surge exatamente quando você já sabe que a ferramenta funciona. É o freemium clássico bem executado.
- **Confiança visual:** selos ISO 27001, HTTPS, associação do PDF, contador de arquivos convertidos, nota de avaliação. Quem vai subir um documento pessoal precisa de um empurrão de confiança — e ele está na página, sem atrapalhar o fluxo.
- **Anúncios no plano grátis** (iLovePDF e Convertio mostram ads para quem não paga; Premium remove). É a segunda receita e também um empurrão suave para assinar.
- **Produtos irmãos como funil:** iLovePDF empurra iLoveIMG (imagens), versão Desktop (offline), Mobile, Business e fluxos de trabalho (encadear ferramentas). Cada um captura o usuário que cresceu além da ferramenta avulsa.

## Tecnologia: servidor, fila e o custo de cada conversão

- **Processamento no servidor (nuvem).** Os dois sobem o arquivo, processam numa fila de workers e devolvem o download. O Convertio diz isso abertamente ("todas as conversões ocorrem na nuvem", meta de 1–2 minutos por conversão). Isso permite formatos pesados (vídeo, Office, OCR) e arquivo de até 1 GB no grátis do Convertio, mas significa: **cada uso grátis custa CPU e banda de verdade**, e é esse custo que os limites e a assinatura precisam pagar.
- **Privacidade por promessa, não por arquitetura.** Convertio: arquivo enviado é apagado na hora, o convertido em 24h. iLovePDF: uploads apagados pouco depois do processamento (API pode reter até 48h; documentos assinados ficam 5 anos por exigência legal da assinatura). Planos pagos do iLovePDF deixam escolher a região de processamento (7 no Premium, 11 no Business) — privacidade vira feature de plano caro.
- **A alternativa que eles não usam (e é a brecha):** processar **no navegador**. Hoje dá pra fazer muita coisa sem upload: pdf-lib (juntar/dividir/rodar/reordenar PDF), pdf.js (renderizar página, extrair texto), Canvas/createImageBitmap (imagem), jSquash (codecs de imagem em WASM), ffmpeg.wasm (áudio/vídeo curto, pesado ~25 MB), heic2any (HEIC→JPG). Vantagens: custo de servidor ~zero, privacidade real ("seu arquivo nunca sai do aparelho" é verificável), sem fila. Limites: memória e CPU do celular, formatos Office/OCR continuam difíceis, download inicial do WASM.
- **API como segundo produto:** os dois vendem o mesmo motor para desenvolvedores (iLoveAPI, Convertio API), com créditos separados da assinatura do site. Quem automatiza paga por volume e não expira tão fácil — receita B2B em cima da mesma infraestrutura.

## Modelo de negócio: como ganham dinheiro

### iLovePDF

| Plano | Preço (referência 2026) | O que muda |
|---|---|---|
| Free/Basic | €0 | Ferramentas essenciais na web, com teto por tarefa e anúncios |
| Premium | ~€5/mês no anual (€60/ano) ou €9 mensal; até 25 usuários | Todas as ferramentas, desktop+mobile, fluxos, assinaturas, 2.000 créditos de IA/mês, sem anúncios |
| Business | Sob consulta (25+) | SSO, gerente de conta, regiões de processamento, contrato |

Os tetos do grátis são **por ferramenta**, calibrados para doer no uso profissional e não no ocasional: juntar até 25 arquivos/100 MB (Premium: 500 arquivos/4 GB); comprimir 2 arquivos/200 MB; conversão Office e OCR só 1 arquivo de 15 MB. Ou seja: o estudante junta o trabalho de graça; o escritório que converte documento escaneado todo dia assina. Estudante ganha 1 ano de Premium grátis — semeadura de hábito.

Receitas: assinatura Premium/Business, anúncios no grátis, API (créditos), e produtos irmãos (iLoveIMG, iLoveSign). Sem capital de risco, crescimento orgânico por busca — a história clássica do fundador solo que só queria juntar dois PDFs.

### Convertio

| Plano | Preço (referência 2026) | Limites |
|---|---|---|
| Free | €0 | Arquivo até 1 GB, ~10 créditos/minutos de conversão por 24h, até 10 conversões simultâneas |
| Lite | US$ 11,99/mês ou US$ 6,99/mês no anual | 1 GB, 1.000 créditos/mês, 50 simultâneas, sem anúncios |
| Basic | US$ 22,99/mês ou US$ 13,99/mês no anual | 3 GB, 3.000 créditos/mês, 100 simultâneas |
| Pro | US$ 44,99/mês ou US$ 25,99/mês no anual | 10 GB, 10.000 créditos/mês, simultâneas ilimitadas |
| Custom | A partir de US$ 54/mês | 20 GB, 11 mil a 1 milhão de créditos/mês |

Detalhe esperto: o medidor é **tempo/créditos de conversão**, não número de arquivos — um vídeo grande queima a cota do dia, porque é ele que custa CPU. OCR e API são cobrados à parte (pacotes pré-pagos por página/conversão, sem expiração), porque são os serviços mais caros de rodar.

### O padrão comum

1. **Tráfego orgânico é o marketing.** Nenhum dos dois depende de anúncio pago: a página da ferramenta rankeia, resolve, e o usuário volta direto da próxima vez (marca vira sinônimo da tarefa).
2. **Grátis generoso o bastante para virar hábito, apertado o bastante para profissional pagar.** O limite é desenhado por custo real (tamanho, lote, minutos de CPU), não por feature travada à toa.
3. **Assinatura barata, anual empurrado** (desconto de ~40% no anual nos dois).
4. **API e B2B por cima do mesmo motor**, cobrados separados.
5. **Expansão lateral:** do PDF para imagem, assinatura, IA, desktop, mobile, fluxos. Quem já confia na marca aceita a ferramenta vizinha.

## O que roubar para os projetos do Ginzu

1. **Uma página por ferramenta/tarefa, com a ferramenta funcionando na página.** Vale para utilitário, gerador, conversor, até para jogo: a página que resolve a busca exata ("converter heic para jpg", "juntar pdf", "calcular X") é o canal de aquisição mais barato que existe. URL curta na língua do usuário, título = a tarefa, zero cadastro.
2. **Processar no navegador como diferencial.** Com pdf-lib, pdf.js, Canvas, jSquash e ffmpeg.wasm dá pra oferecer juntar/dividir PDF, converter imagem, comprimir, extrair áudio etc. sem custo de servidor e com a frase que eles não podem dizer: "seu arquivo nunca sai do seu aparelho". Hospedagem estática na Vercel aguenta tráfego de ferramenta sem fila nem conta de CPU.
3. **Fluxo de 3 passos com botão gigante e drop na página inteira.** Selecionar/arrastar → opção mínima → baixar. Na tela final, sugerir a próxima ferramenta. Nada de menu, cadastro ou tutorial antes do valor.
4. **Freemium desenhado pelo custo.** Se um dia houver servidor/IA, limite por tamanho/lote/minutos e upsell no momento da dor. Se for tudo no navegador, o limite pode ser recurso premium de verdade (lote, histórico, sem anúncios) ou Pix avulso barato em vez de assinatura — brasileiro paga Pix mais fácil que cartão recorrente.
5. **Catálogo gerado de dados (SEO programático com valor próprio).** Uma tabela de pares de conversão + um template bom gera dezenas de páginas; cada uma com dados reais do formato e opções de verdade, não texto trocado.
6. **Prova social e confiança na página:** contador de uso, nota, selo de privacidade, "sem instalar, sem conta". É o que faz o visitante subir o arquivo.
7. **Produtos irmãos e esteira de tarefas:** quem converteu quer comprimir; quem comprimiu quer juntar. Ferramenta vizinha a um clique vale mais que anúncio.

## O que não copiar

- Marca, nome, textos, ícones e design literal dos dois — o modelo é livre, a identidade não.
- Página fina gerada em massa só trocando palavra-chave (doorway): hoje é punido e queima o domínio.
- Prometer privacidade processando no servidor sem deixar claro: se subir arquivo, dizer o que apaga e quando; se processar no navegador, provar (funciona offline).
- Limite grátis mesquinho a ponto de a primeira experiência falhar: os dois deixam a tarefa comum passar; o teto pega o uso pesado.
- Assinatura como única saída: para público brasileiro ocasional, Pix avulso ou plano anual barato converte melhor que mensal em dólar.

## Ideia de produto que sai daqui

Um "canivete" de ferramentas 100% no navegador, em português, uma página por tarefa (juntar PDF, dividir PDF, comprimir imagem, HEIC→JPG, PNG→WebP, MP4→MP3 curto, QR code, etc.), hospedado estático, sem upload e sem conta. Monetização depois que houver tráfego: anúncios leves, Pix para lote/sem anúncios, ou API. O custo de operar é quase zero justamente onde iLovePDF e Convertio gastam fortunas em servidor — essa é a brecha.

## Fontes

- iLovePDF (home e ferramenta): https://www.ilovepdf.com/pt e https://www.ilovepdf.com/pt/juntar_pdf
- Convertio (home e termos/preços): https://convertio.co/pt/ e https://convertio.co/terms/
- Estudo de SEO do iLovePDF: https://www.aeogeolabs.com/case-studies/ilovepdf
- História/tráfego do iLovePDF: https://yourstory.com/2026/02/ilovepdf-beats-amazon-india-traffic
- SEO programático de conversores (Convertio como exemplo): https://danieladk.medium.com/32-image-converter-pages-in-a-weekend-a-programmatic-seo-experiment-6e43c1263a07
- Conversão no navegador (WASM, pdf-lib, ffmpeg.wasm): https://codebyjawad.com/blog/browser-only-tools-webassembly/ e https://file-converts.com/blog/how-browser-based-conversion-works
- Preços/limites conferidos em páginas de comparação de dez/2026: https://listopedia.io/company/ilovepdf/ e https://toollers.com/pricing/convertio-pricing/

Preços e limites mudam; conferir nas páginas oficiais antes de usar como referência comercial.
