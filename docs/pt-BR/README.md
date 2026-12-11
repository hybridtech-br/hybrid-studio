# HYBRID Studio — documentação em português

O **HYBRID Studio** é o painel visual para Home Assistant, configurado no editor Studio e apresentado por uma Skill Alexa em aparelhos compatíveis com APL.

**Base documentada:** versão 0.0.28 instalada e validada com **quatro idiomas visuais** no Studio, Fire TV Stick 4K e Echo Show 8, conforme confirmação do usuário. Este repositório continua dedicado à documentação até existir um instalador público verificado.

## O que já existe

- Studio administrativo via ingress do Home Assistant e ícone HS exclusivo na barra lateral.
- Perfis de tela salvos em SQLite: nome, tema, fundo, opacidade, favoritos, grade e sensor de temperatura opcional.
- Painel APL em aparelhos compatíveis, navegação, controle de luzes/interruptores elegíveis e descoberta automática no HA.
- Endpoint da Skill Alexa com validação criptográfica e lista de usuários permitidos no piloto.
- Seleção de idioma en-US/pt-BR/es-ES/fr-FR **por tela** no Studio, pré-visualização traduzida, preferência salva no perfil e inglês como contingência; quatro idiomas confirmados no F4K e ES8.

## O que ainda falta

- Instalador público com configuração independente para terceiros.
- Outros idiomas além de en-US/pt-BR/es-ES/fr-FR, cobertura de traduções (categorias `Lighting`/`Switch` ainda em inglês em algumas capturas), regionalização mais abrangente, acessibilidade e testes para distribuição pública.
- Validação/publicação internacional da Skill Alexa.
- Gestão de múltiplas contas/instalações e suporte técnico comercial.

## Leia nesta ordem

1. [Arquitetura](architecture.md)
2. [Instalação e configuração](setup.md)
3. [Como usar o Studio](studio.md)
4. [Alexa e APL](alexa.md)
5. [Internacionalização](i18n.md)
6. [Testes e critérios de entrega](testing.md)
7. [Solução de problemas](troubleshooting.md)

Complementos: [minutas de privacidade para revisão](../privacy/README.md), [validação 0.0.28](../releases/v0.0.28.md), [validação 0.0.27](../releases/v0.0.27.md), [preparação Alexa internacional](../../alexa/README.md), [segurança](../../SECURITY.md), [roadmap](../../ROADMAP.md) e [decisões](../decisions.md).

**Produto único:** sem versões Community/Plus/Professional. Personalização de marca por cliente, gestão centralizada de instalações e suporte especializado ficam para depois.
