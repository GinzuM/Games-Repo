# OSINT de pessoas — só defensivo: audite a SUA exposição

Este arquivo é pra você descobrir **o que o mundo consegue saber sobre você** — e fechar as torneiras. Não é pra investigar ninguém.

## O limite, explícito e prático

**Pode (é o assunto daqui):**

- Rodar as ferramentas abaixo com o **seu** username, **seu** e-mail, **sua** foto, **suas** contas.
- Auditar a exposição de um sistema/empresa onde você trabalha, com autorização de quem responde por ele.
- Aprender a técnica em conta de teste que você mesmo criou.

**Não pode (fica fora do repertório, sem exceção):**

- **Doxxing:** levantar ou divulgar endereço, telefone, documento (CPF/RG), rotina, escola/trabalho ou qualquer dado pessoal de terceiro — mesmo que "esteja público em algum lugar". Juntar pedaços públicos pra expor alguém continua sendo exposição.
- Montar perfil/dossiê de pessoa real (ex, colega, desafeto, "só por curiosidade").
- Usar dado vazado, comprar/baixar base vazada, testar credencial de outra pessoa em qualquer sistema.
- Perseguir, chantagear ou facilitar que outro faça isso. Se alguém te pedir "descobre onde fulano mora", a resposta é não — e este arquivo não ajuda nisso.

**Por que, em linguagem simples:** a LGPD (Lei 13.709/2018) protege dado pessoal mesmo quando ele está acessível publicamente — o art. 7º, §§ 3º e 4º, exige finalidade, boa-fé e respeito aos direitos do titular; "achei no Google" não é base legal pra coletar e divulgar. E invadir conta/aparelho alheio pra obter dado é o crime do art. 154-A do Código Penal (Lei 12.737/2012, pena endurecida pela Lei 14.155/2021: 1 a 4 anos de reclusão e multa). Resumo pra estudo, não parecer jurídico — mas a regra prática é simples: **se o alvo não é você nem tem autorização escrita, não roda.**

Pra investigar IP, domínio e vazamento de infraestrutura, a seção certa é [`../osint/`](../osint/README.md) — aqui é só exposição pessoal, sem duplicar o que já está lá.

## 1. Seu username está em quantos lugares? — Sherlock e Maigret

Reusar o mesmo nick em tudo costura suas identidades: jogo, trabalho, fórum antigo e rede pessoal viram um perfil só pra quem procurar. Estas duas ferramentas checam, em sites públicos, onde um username **parece existir** — rode com o seu pra ver o tamanho da costura.

- **[Sherlock](https://github.com/sherlock-project/sherlock)** (verificado no GitHub em 2026-12-27, ~124 mil estrelas, Python): o clássico. Instala com `pipx install sherlock-project` e roda `sherlock SEU_USERNAME`. Ele testa centenas de sites e lista onde o nick existe.
- **[Maigret](https://github.com/soxoj/maigret)** (verificado em 2026-12-27, ~42 mil estrelas, Python): vai além — além de achar contas pelo username em milhares de sites, ele extrai o que o perfil público mostra (nome exibido, bio, links) e monta um relatório. Instala com `pipx install maigret`, roda `maigret SEU_USERNAME`.

Como ler o resultado sem se enganar:

- **Mesmo username ≠ mesma pessoa.** Nick comum gera falso positivo; confira conta por conta e marque quais são suas de verdade.
- **Não achou ≠ não existe.** Site fora da lista, perfil privado ou nick com variação escapam. É foto parcial, não certidão.
- Achou conta sua esquecida (fórum de 2015, serviço que você nem lembra)? É exatamente o achado útil: apague ou tranque, troque a senha se ela for reusada e confira se o e-mail de recuperação ainda é seu.
- Catálogo online equivalente (sem instalar) e outras buscas por username estão em [`../osint/sites-e-ferramentas-online.md`](../osint/sites-e-ferramentas-online.md), seção "Tenho um username".

## 2. Seu e-mail já vazou? — Have I Been Pwned

O [Have I Been Pwned](https://haveibeenpwned.com/) diz em quais vazamentos conhecidos o **seu** e-mail apareceu, e o Pwned Passwords diz se uma senha sua já é conhecida (sem enviar a senha). O passo a passo, o que fazer se aparecer e os limites do que ele prova já estão documentados em [`../osint/usuarios-e-vazamentos.md`](../osint/usuarios-e-vazamentos.md) — não duplico aqui. Resumo da ação: senha única por serviço + gerenciador de senhas + 2FA; vazamento vira susto, não invasão em cadeia.

## 3. Sua foto entrega onde você estava? — metadados EXIF

Foto tirada no celular pode carregar EXIF: modelo do aparelho, data/hora e, se a localização da câmera estiver ligada, **coordenadas GPS** de onde a foto foi tirada. Rede social grande geralmente remove isso ao publicar — mas arquivo enviado direto (e-mail, documento, site próprio, mensageiro em modo "arquivo") pode ir com tudo dentro.

- **[ExifTool](https://github.com/exiftool/exiftool)** (verificado em 2026-12-27, ~5,5 mil estrelas, Perl; site [exiftool.org](https://exiftool.org/)): o canivete de metadados. No Ubuntu/Debian: `sudo apt install libimage-exiftool-perl`.
  - Ver o que a foto carrega: `exiftool foto.jpg`
  - Remover **todos** os metadados: `exiftool -all= foto.jpg` (ele guarda um `foto.jpg_original` de backup; confira o resultado e apague o backup se for compartilhar)
  - Remover só o GPS, mantendo o resto: `exiftool -gps:all= foto.jpg`
- **Teste na sua própria foto** antes de mandar arquivo pra fora: rode o `exiftool` numa foto sua e veja se aparece `GPS Position`. Se aparece, sua câmera está marcando localização — decida conscientemente: desligar a localização da câmera resolve na origem; limpar com ExifTool resolve arquivo a arquivo.
- Metadado é editável: EXIF presente não prova sozinho onde/quando a foto foi tirada, e EXIF ausente não prova nada. Ferramentas online de foto (que rodam local no navegador) estão catalogadas em [`../osint/sites-e-ferramentas-online.md`](../osint/sites-e-ferramentas-online.md), seção "Tenho uma foto" — foto pessoal/sensível não se sobe em site de terceiro.

## 4. Sua foto/avatar aparece onde? — busca reversa de imagem

Busca reversa parte da imagem e acha páginas onde ela (ou algo muito parecido) aparece. Uso defensivo: descobrir onde **sua** foto de perfil/avatar foi parar — conta fake usando sua foto, perfil antigo esquecido, imagem sua em site que você não conhece.

- **Google Lens** ([lens.google.com](https://lens.google.com/)), **Bing Visual Search** ([bing.com/images](https://www.bing.com/images)), **Yandex Images** e **TinEye** ([tineye.com](https://tineye.com/)): envie a sua foto ou cole a URL pública dela e compare os resultados entre dois motores — cada um indexa um pedaço diferente da web.
- Achou conta fake com sua foto? Denuncie na plataforma como personificação, com link do seu perfil verdadeiro. Não tente "invadir de volta" nem expor a pessoa por trás — denúncia e registro bastam.
- Resultado parecido não é prova de identidade: foto de banco de imagem e avatar genérico geram correspondência sem relação nenhuma.

## 5. Pegada digital: o que reduzir, na prática

Auditoria boa termina em correção. Checklist enxuto, em ordem de retorno:

1. **Separe as identidades que importam:** username e foto diferentes pra trabalho, jogo e vida pessoal, se você não quer que um contexto leve ao outro. É a lição inversa do Sherlock/Maigret.
2. **Apague ou tranque conta esquecida** que a auditoria achou — conta morta com senha velha reusada é porta dos fundos.
3. **Senha única + gerenciador + 2FA** em tudo que importa (e-mail primeiro: ele reseta todo o resto). Confira vazamento no HIBP (item 2).
4. **Revise o que seus perfis públicos mostram:** bio, cidade, local de trabalho, links cruzados entre redes. Público por padrão nem sempre é público por escolha — confira a configuração de privacidade de cada rede.
5. **Foto sem GPS:** localização da câmera desligada ou EXIF limpo antes de enviar arquivo (item 3).
6. **E-mail descartável/alias pra cadastro descartável**, e seu e-mail principal só onde importa — menos vazamento ligando seu nome a serviço aleatório.
7. **Repita a auditoria de tempos em tempos** (ex.: a cada 6 meses): Sherlock/Maigret no seu nick, HIBP no seu e-mail, busca reversa no seu avatar. Anote data e o que mudou — pegada digital volta a crescer sozinha.

O objetivo não é sumir da internet — é **você** decidir o que está público, em vez de descobrir por acidente. Isso é blue team aplicado à própria vida, e é a mesma cabeça que defende a rede no trabalho: saber o que está exposto antes de quem quer abusar disso.
