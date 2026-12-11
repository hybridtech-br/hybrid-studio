# HYBRID Studio — guia do editor

## Como abrir

Na barra lateral do Home Assistant, abra **HYBRID Studio**, identificado pelo ícone HS. O painel utiliza ingress e é restrito a administradores.

## Configurar uma tela

Cada equipamento Alexa é registrado quando abre a Skill. Escolha a tela no Studio e configure:

| Opção | Implementação na v0.0.26 |
|---|---|
| Nome da tela | Editável; até 80 caracteres |
| Colunas | 3 ou 4 |
| Fileiras | 2 ou 3 |
| Favoritos | Adicionar/remover, arrastar ou usar setas para ordenar |
| Tema | `Escuro` ou `Claro` |
| Fundo | `HYBRID` ou `Sólido` |
| Opacidade | Número inteiro de 70% a 100% |
| Temperatura | Sensor opcional selecionado do catálogo do HA |
| Pré-visualização | Representação da configuração e estados atuais |
| Salvar | Validação, controle de revisão e histórico em SQLite |

Os nomes dos cômodos e dispositivos vêm do Home Assistant. O Studio não os altera.

## Segurança e limites

- O perfil salvo pertence à tela selecionada, não a todos os aparelhos automaticamente.
- Uma gravação com revisão desatualizada é rejeitada; recarregue e reconcilie, sem sobrescrever indevidamente.
- O Studio organiza a **apresentação** de entidades elegíveis. Não modifica cadastro de equipamentos do HA.
- Não exclua `/data/hybrid_studio.sqlite3` para resolver problemas visuais: ali estão os perfis e históricos.
- O perfil da 0.0.26 ainda **não armazena idioma**.

## Planejado para 0.0.27

O seletor de idioma existirá **somente no Studio**, individual por tela. Tanto a pré-visualização quanto a tela real deverão usar o idioma escolhido. **Não haverá seletor na TV ou no Echo Show.** O próprio editor também será traduzido, sem alterar nomes personalizados do HA.

Veja [internacionalização](i18n.md).
