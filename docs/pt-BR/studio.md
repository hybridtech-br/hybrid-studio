# HYBRID Studio — guia do editor

## Como abrir

Na barra lateral do Home Assistant, abra **HYBRID Studio**, identificado pelo ícone HS. O painel utiliza ingress e é restrito a administradores.

## Configurar uma tela

Cada equipamento Alexa é registrado quando abre a Skill. Escolha a tela no Studio e configure:

| Opção | Implementação na v0.0.27 (piloto) |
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
| Idioma da tela | Português (Brasil) ou English (US), definido e salvo por equipamento no Studio |

Os nomes dos cômodos e dispositivos vêm do Home Assistant. O Studio não os altera.

## Segurança e limites

- O perfil salvo pertence à tela selecionada, não a todos os aparelhos automaticamente.
- Uma gravação com revisão desatualizada é rejeitada; recarregue e reconcilie, sem sobrescrever indevidamente.
- O Studio organiza a **apresentação** de entidades elegíveis. Não modifica cadastro de equipamentos do HA.
- Não exclua `/data/hybrid_studio.sqlite3` para resolver problemas visuais: ali estão os perfis e históricos.
- Perfis criados antes da 0.0.27 podem não ter `locale`; o aplicativo preserva suas configurações existentes.

## Idioma na versão 0.0.27

No Studio, escolha o equipamento, selecione **Português (Brasil)** ou **English (US)** em **Idioma da tela**, confira a pré-visualização e clique em **Salvar**. Na abertura/atualização do painel Alexa, a tela deve apresentar o idioma salvo no perfil. O usuário confirmou inglês no Fire TV 4K após a última correção. **Não existe seletor na TV ou no Echo Show**, e os nomes personalizados do HA não são traduzidos.

**Falha corrigida:** houve **Save failed: 400** porque a tradução de rótulos alterou valores internos do tema. A correção preservou os valores internos e traduziu apenas os rótulos. O usuário confirmou **Configuration saved. Revision 40**. Consulte o [registro da 0.0.27](../releases/v0.0.27.md).

Veja [internacionalização](i18n.md).
