# Usuários e vazamentos — só o que é seu

Esta página é defensiva e tem limite claro: **checar o seu e-mail, a sua senha e o domínio da sua empresa**. Não é ferramenta pra levantar dado pessoal de terceiro, montar perfil de alguém ou caçar credencial vazada pra usar. Isso é doxxing/invasão, fica fora do repertório.

## Have I Been Pwned — seu e-mail já vazou?

[haveibeenpwned.com](https://haveibeenpwned.com/), do Troy Hunt, indexa vazamentos conhecidos e divulgados. Você digita **o seu** e-mail e ele lista em quais vazamentos ele apareceu e que tipo de dado vazou (senha, telefone etc.). Tem alerta grátis ("Notify me") pra avisar quando seu e-mail entrar num vazamento novo, e busca por domínio pra empresa que prova que controla o domínio.

- **Apareceu?** Troque a senha daquele serviço e de qualquer lugar onde você reusou a mesma, ative 2FA e desconfie de phishing usando seus dados reais.
- **Não apareceu?** Não é garantia: só cobre vazamento que chegou até eles e foi carregado. Vazamento que ninguém divulgou não aparece.
- Digite o endereço você mesmo no navegador; site imitando o HIBP pra colher e-mail é golpe conhecido.

## Pwned Passwords — essa senha já é conhecida?

Na mesma casa: você testa uma senha e ele diz quantas vezes ela já apareceu em vazamento. A consulta usa k-anonymity — só os 5 primeiros caracteres do hash SHA-1 saem do seu aparelho, a senha nunca é enviada. Senha que aparece na lista não deve ser usada em lugar nenhum, nem "só aqui".

## Username: o cuidado inverso

Buscar o mesmo nome de usuário em várias redes é técnica clássica de OSINT — e é exatamente o tipo de coleta sobre pessoa que esta seção **não** documenta. O uso defensivo que vale: saber que reusar o mesmo nick + mesma foto em tudo facilita te rastrearem entre contextos. Separe identidade de trabalho, de jogo e pessoal quando isso importar pra você.

## Regras práticas

1. Senha única por serviço + gerenciador de senhas + 2FA onde der. Vazamento vira só um susto, não uma invasão em cadeia.
2. E-mail da empresa em vazamento = troque a senha, revogue sessões e avise o responsável; não tente "testar" a credencial vazada em outro sistema.
3. Nunca baixe nem compre base vazada. Além do problema legal/ético, é isca clássica de malware.
