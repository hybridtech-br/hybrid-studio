# HYBRID Studio — Política de Privacidade (minuta para revisão)

**Versão da minuta:** 0.1 — 11 de dezembro de 2026  
**Status:** **MINUTA PÚBLICA EM REVISÃO. Não utilizar ainda como política definitiva na Alexa Skills Store ou em processos de certificação.**  
**Escopo:** implementação-piloto privada do HYBRID Studio e sua Skill personalizada da Amazon Alexa. A disponibilização para outras residências ainda não está concluída.

## 1. Quem desenvolve e como entrar em contato

O HYBRID Studio é um projeto apresentado pela **HYBRID Tecnologia & Sustentabilidade**, sob a marca HYBRID.

**Canal oficial de contato para privacidade e solicitações de titulares:** [contato@hybridtech.com.br](mailto:contato@hybridtech.com.br), autorizado pelo responsável pelo projeto em 11 de dezembro de 2026. A identificação jurídica formal do controlador e, quando aplicável, do encarregado ainda precisa ser confirmada.

O papel de cada parte em futuras instalações independentes — operador do software, proprietário da residência, eventual provedor de hospedagem e desenvolvedor da Skill — deverá ser definido antes de qualquer lançamento público.

## 2. O que o serviço faz

O HYBRID Studio permite configurar, pelo Home Assistant, um painel visual para aparelhos compatíveis com Alexa Presentation Language (APL), como Fire TV e Echo Show. O editor permite selecionar cartões, sensores, tema, idioma visual e disposição por equipamento. A Skill comunica-se com uma instância do aplicativo que consulta estados e, nos domínios elegíveis, solicita comandos ao Home Assistant autorizado.

A versão-piloto utiliza uma instalação específica; **não há, no momento, serviço público de instalação ou vinculação de contas para qualquer residência**.

## 3. Categorias de dados utilizadas no piloto

Com base na revisão do código-fonte de referência da versão 0.0.26 e na evolução visual validada até a 0.0.28:

- **Identificadores da Alexa:** identificador da conta/usuário da Skill para validação da lista de acesso; identificador do aparelho para selecionar seu perfil de tela; identificadores técnicos de requisição para impedir repetição.
- **Configuração da tela:** nome atribuído ao painel, favoritos, identificadores de entidades selecionadas, colunas/fileiras, tema, fundo, opacidade, sensor de temperatura, idioma e histórico de revisão.
- **Dados obtidos do Home Assistant:** nomes de cômodos e dispositivos, identificadores de entidades, estados de luzes/interruptores, disponibilidade, informações de sensores e outros atributos permitidos pelas regras de descoberta. Nomes escolhidos pelo morador podem conter informações pessoais.
- **Informações de operação:** eventos técnicos, horários, tipo de falha e metadados que possam constar nos registros do aplicativo, do Home Assistant, da infraestrutura de acesso e da plataforma Alexa.

No código revisado, o identificador bruto do aparelho é transformado por SHA-256 antes de servir como chave persistida do perfil de tela. **Esse resumo ainda pode ser um dado pessoal pseudonimizado** quando associado a outros dados; não constitui anonimização garantida.

Não foi identificada nessa implementação a exigência de nome completo, telefone, e-mail ou endereço postal como campo obrigatório do editor. **Isso não significa que nenhum dado pessoal seja tratado.**

## 4. Finalidades do tratamento

Os dados descritos são necessários ou podem ser utilizados para:

- reconhecer a tela correta e apresentar o painel configurado;
- consultar dispositivos e sensores permitidos do Home Assistant;
- executar comandos de controle autorizados e verificar seus resultados;
- proteger o acesso à Skill, limitar ações e reduzir requisições duplicadas;
- registrar alterações, facilitar recuperação de configurações e diagnosticar falhas técnicas;
- manter e aprimorar o funcionamento e a segurança do aplicativo.

**Base legal:** as hipóteses legais aplicáveis a cada tratamento e o papel do controlador ainda deverão ser formalmente documentados antes da disponibilização pública. Não pressupomos que todo processamento seja baseado em consentimento.

## 5. Onde os dados ficam e por quanto tempo

Na implementação-piloto, os perfis e seu histórico são armazenados em um banco **SQLite no armazenamento persistente do aplicativo Home Assistant** (diretório interno `/data`). A descoberta de entidades e as sessões de navegação usam também memória temporária da aplicação.

No código de referência, o cache de descoberta tem duração nominal de aproximadamente **30 segundos**. As sessões de navegação podem expirar por inatividade em **15 minutos**, com limite máximo nominal de **seis horas**. Os identificadores de requisições usados para proteção contra repetição são mantidos por um período limitado em memória. Esses prazos **não são prazos gerais de retenção dos dados pessoais**.

Os perfis, o histórico de revisões, backups, registros de servidor e eventuais registros mantidos por serviços de terceiros podem persistir por períodos diferentes. **Não foi confirmada uma política completa de retenção e expurgo**, nem a duração dos registros mantidos pela Amazon ou por provedores de rede.

## 6. Compartilhamento e serviços externos

O funcionamento envolve comunicação com **Amazon Alexa** e com o **Home Assistant** da instalação. O piloto utiliza ainda infraestrutura de acesso HTTPS/túnel para disponibilizar o endpoint da Skill, cuja configuração é específica do ambiente.

A Amazon e demais provedores podem processar informações técnicas e de interação de acordo com suas próprias práticas, termos e políticas. A transferência internacional, os destinatários efetivos e as atribuições contratuais de cada fornecedor precisam ser mapeados antes do lançamento público.

Não há evidência no código de referência de integração destinada à venda de dados ou anúncios comportamentais pelo HYBRID Studio. Essa observação **não deve ser interpretada como auditoria de todos os serviços externos**.

## 7. Segurança

A versão-piloto usa verificações de assinatura e identidade das requisições Alexa, restrição de usuários autorizados, mecanismos contra repetição de comandos, integração local com a API do Home Assistant e validações de operações de dispositivos. O Studio administrativo utiliza o acesso pelo Home Assistant ingress.

Nenhum mecanismo elimina todos os riscos. A instalação do Home Assistant, a rede, os certificados, os backups e os serviços integrados também precisam ser mantidos com segurança. A arquitetura atual ainda não foi auditada para distribuição pública a múltiplos usuários.

## 8. Direitos dos titulares e solicitações

De acordo com a legislação aplicável, usuários podem ter direitos de confirmação, acesso, correção, informação sobre compartilhamento, oposição, portabilidade e eliminação, sujeitos aos requisitos e exceções legais.

**Canal oficial para solicitar informações, acesso ou exclusão de dados:** [contato@hybridtech.com.br](mailto:contato@hybridtech.com.br). O recebimento da solicitação não equivale a exclusão automática; os procedimentos de atendimento ainda precisam ser formalizados e testados.

As solicitações de acesso ou exclusão precisarão de confirmação adequada da identidade e de um procedimento documentado. A desativação da Skill ou a desinstalação do aplicativo **não garantem, isoladamente, a exclusão dos bancos, backups ou registros**. A ferramenta ainda não oferece um fluxo público de autoatendimento para exclusão, e esse processo deverá ser definido antes da distribuição.

## 9. Crianças e publicidade

O HYBRID Studio não foi desenvolvido como serviço dirigido especificamente a crianças e a implementação revisada não contém funcionalidade de publicidade exibida pelo aplicativo. Condições de elegibilidade, distribuição por país e declarações à Amazon deverão ser revisadas antes de publicação.

## 10. Atualizações e versões

As alterações materiais deste documento deverão ser registradas no repositório do produto e comunicadas de forma apropriada quando houver usuários externos. A política definitiva terá identificação de versão, vigência e responsável formal.

## 11. Pontos a confirmar antes da aprovação

Esta minuta depende de validação de: **(a)** identificação jurídica e papel do controlador; **(c)** tabela de retenção e descarte, incluindo backups e logs; **(d)** fluxo comprovado de exclusão; **(e)** fornecedores, fluxos e eventuais transferências internacionais; **(f)** base legal por finalidade; **(g)** diferenças entre o piloto e futuras instalações independentes.

**Enquanto esses itens estiverem pendentes, não classificar esta minuta como política final aprovada.**
