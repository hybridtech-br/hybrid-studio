# HYBRID Studio — documentação em português

O **HYBRID Studio** é o painel visual para Home Assistant, configurado no editor Studio e apresentado por uma Skill Alexa em aparelhos compatíveis com APL.

**Base documentada:** versão 0.0.26 instalada e validada no piloto. A internacionalização completa planejada para 0.0.27 **ainda não foi entregue**. Este repositório publica documentação; ainda não contém instalador público verificado.

## O que já existe

- Studio administrativo via ingress do Home Assistant e ícone HS exclusivo na barra lateral.
- Perfis de tela salvos em SQLite: nome, tema, fundo, opacidade, favoritos, grade e sensor de temperatura opcional.
- Painel APL em aparelhos compatíveis, navegação, controle de luzes/interruptores elegíveis e descoberta automática no HA.
- Endpoint da Skill Alexa com validação criptográfica e lista de usuários permitidos no piloto.
- Estrutura inicial de idiomas en-US/pt-BR, com inglês como contingência.

## O que ainda falta

- Instalador público com configuração independente para terceiros.
- Tradução completa do Studio e preferência de idioma salva por tela.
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

Complementos: [segurança](../../SECURITY.md), [roadmap](../../ROADMAP.md) e [decisões](../decisions.md).

**Produto único:** sem versões Community/Plus/Professional. Personalização de marca por cliente, gestão centralizada de instalações e suporte especializado ficam para depois.
