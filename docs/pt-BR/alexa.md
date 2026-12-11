# Alexa e APL

## Estado do piloto

Frase de abertura confirmada pelo usuário:

> **Alexa, abrir painel casa.**

O nome de invocação em pt-BR é **`painel casa`**, alterado e compilado no Alexa Developer Console, com funcionamento confirmado no piloto. Isso não garante aprovação em outras regiões ou instalações.

A Skill possui intents para abrir o painel, atualizar, mostrar cômodos, dispositivos e sensores. Os documentos APL suportam navegação por controle remoto em TV e por toque em Echo Show compatível. O painel pode controlar entidades elegíveis de `light` e `switch`.

## Segurança da Skill

As chamadas ao endpoint `/alexa` são assinadas pela Amazon. O servidor valida URL/cadeia do certificado, assinatura criptográfica, horário, ID da Skill, usuário autorizado e proteção contra repetição. Depois realiza navegação, descoberta, registro de tela e controles permitidos.

Não se trata de um site público que qualquer navegador pode abrir. Requisições não autenticadas devem ser recusadas.

## Voz e idioma do painel são coisas diferentes

Alterar o idioma visual no Studio **não reconfigura a Alexa**. Para funcionar em outra localidade, a Skill precisa de um modelo de interação próprio, nome de invocação e testes/certificação conforme regras Amazon.

“home dashboard”, “panel hogar”, “tableau maison” etc. são **propostas não homologadas**, não funcionalidades disponíveis.

## Compatibilidade

- Fire TV Stick 4K e Echo Show 8 foram validados no piloto.
- Fire TV HD foi considerado, mas a equivalência de validação ainda não está estabelecida.
- A duração da sessão/tela depende do runtime e políticas Alexa; o painel não é um aplicativo de TV autônomo.
- Publicação pública da Skill ainda é trabalho futuro.

## Privacidade e certificação

As [minutas bilíngues de privacidade](../privacy/README.md) documentam operações observadas e pendências. **Não utilizar as minutas como políticas definitivas da Skill** nem solicitar certificação até confirmar responsável, contato, exclusão/retenção e ambiente de testes independente.

## Preparação de outros idiomas

O idioma selecionado no Studio v0.0.27 controla **apenas a interface visual**. Modelos de interação internacionais precisam ser configurados, compilados e testados separadamente no Alexa Developer Console. Os rascunhos, matriz de idiomas e checklist estão em [alexa/](../../alexa/README.md). Esta documentação não ativa novas localidades na Skill.
