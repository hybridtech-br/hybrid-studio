# Instalação e configuração — piloto existente (0.0.27)

**Ainda não existe instalador público universal validado.** Esta página documenta o funcionamento do código efetivamente instalado, não promete instalação em qualquer residência.

## Requisitos observados

- Home Assistant OS com suporte a aplicativos; o piloto usa Raspberry Pi 5 (aarch64).
- Conta Alexa e Skill personalizada configurada no Alexa Developer Console.
- Dispositivo com suporte a APL, como os equipamentos usados no piloto (Fire TV Stick 4K e Echo Show 8).
- Endpoint HTTPS acessível para `/alexa`; o piloto usa um túnel Cloudflare particular.
- Acesso à API do Home Assistant por token do Supervisor, não exposto em documentos.
- Dependências Python de `requirements.txt`, construídas em `python:3.13-slim`.

## Manifesto observado no piloto 0.0.27

- Slug técnico `hybrid_ha_painel`; arquitetura `aarch64`; `ingress: true`, porta 8099, `panel_title: HYBRID Studio`.
- `homeassistant_api: true`, `host_network: false`, `full_access: false`.
- `log_level`: debug/info/warning/error.
- `alexa_skill_id`: identificador da Skill.
- `alexa_allowed_users`: lista privada de usuários autorizados; **válida apenas para o piloto**, não para distribuição pública.
- `ha_discovery_mode`: automático ou manual.
- `ha_excluded_entities`: entidades excluídas.
- `ha_allowed_entities`: seleção do modo manual.
- `ha_control_allowed_entities`: opção legada; não presumir que substitui as regras atuais de elegibilidade do controle automático.

## Operação do piloto

1. Faça backup privado do código-fonte, configurações e do SQLite em `/data`.
2. Preserve o slug e a instalação funcional; não substitua arquivos sem atualização compatível.
3. O Dockerfile executa **seis módulos de testes** durante o build e interrompe quando encontra falhas.
4. Confirme início do aplicativo e acesso ao Studio pela barra lateral do HA.
5. Abra a Skill em cada aparelho para que sua tela seja registrada e recarregue o Studio.
6. Configure nome, favoritos, grade, tema, sensor de temperatura, fundo, opacidade e **Idioma da tela** (en-US/pt-BR); salve e atualize o dispositivo. O usuário confirmou inglês no F4K após corrigir o erro 400.
7. Valide entrada de comandos pela Skill e navegação APL sem expor credenciais.

O ícone HS usa registro de ícone personalizado no frontend do HA e `frontend.extra_module_url`. Uma atualização futura do HA poderá exigir revisão de compatibilidade.

## Não disponível ainda

Instalação genérica para terceiros, vinculação de contas de múltiplas residências, distribuição pública da Skill ou ferramentas centralizadas de gestão.

**Nunca envie tokens, IDs particulares ou opções privadas para issues públicos.**
