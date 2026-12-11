# Arquitetura (piloto v0.0.27)

```text
Echo Show / Fire TV -- Skill Alexa --> HTTPS /alexa
                                         |
                                  App Python/Flask
                                   /          \
                        APL (painel)         Studio (ingress HA)
                             |                     |
                    API REST/WebSocket        SQLite /data
                             |
                      Home Assistant Core
```

## Mapa do código

| Arquivo/pasta | Função |
|---|---|
| `app.py` | Endpoints, autenticação Alexa, integração com descoberta |
| `config.yaml` | Manifesto do app, ingress, permissões e opções |
| `Dockerfile` | Imagem Python 3.13 e testes automáticos no build |
| `services/studio.py` | Interface HTML/JS, banco SQLite, perfis por tela |
| `services/i18n.py` | Idioma por contexto de requisição e fallback en-US |
| `services/locales/` | Catálogos en-US e pt-BR |
| `services/alexa_*.py` | Validação, navegação e sessões Alexa |
| `services/ha_*.py` | Descoberta, permissões, cache e controle do HA |
| `services/apl_*.py`, `apl/` | Renderização APL, temas e imagens |
| `services/selftest.py`, `services/test_*.py` | Testes de regressão |

## Limites e persistência

- Configuração no Studio; apresentação no painel; comandos de voz pela Alexa.
- `/data/hybrid_studio.sqlite3`: tabelas `screens` e `history`. O perfil contém itens/favoritos, colunas, fileiras, tema, temperatura, fundo e opacidade.
- As alterações do Studio usam controle de revisão, preservando histórico.
- O ID do dispositivo é resumido em hash SHA-256 antes de servir como chave da tela.
- O perfil da 0.0.27 inclui **`locale` por tela**, persistido no SQLite, com preservação dos perfis anteriores. Os valores internos de tema e fundo são mantidos, independentemente da tradução dos rótulos.
- Há um controle de usuários permitidos da Skill no piloto. Isso **não equivale** a isolamento seguro de múltiplos clientes.
- Descoberta HA via REST/WebSocket; comandos físicos apenas em entidades elegíveis `light` e `switch`.
- O slug técnico `hybrid_ha_painel` continua em uso por compatibilidade e não deve ser renomeado sem migração.
- A URL de imagens atualmente usada pela Skill pertence ao ambiente piloto e precisa de parametrização antes da distribuição.

Leia também a [política de segurança](../../SECURITY.md).
