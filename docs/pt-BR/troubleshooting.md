# Solução de problemas — piloto

## Comando de abertura não funciona

- Confira a Skill, a conta e o idioma da Alexa.
- Comando pt-BR validado: **“Alexa, abrir painel casa”**.
- Verifique os logs do aplicativo/Supervisor, sem divulgar tokens, IDs ou dados privados.
- Confirme o encaminhamento HTTPS de `/alexa` para o aplicativo correto.
- Não desative autenticação, assinatura ou verificação da Skill para facilitar testes.

## Erro no build do app

- Leia a primeira falha concreta de teste e a fase do Docker nos logs.
- Na 0.0.26, quatro asserts esperavam português onde a aplicação já respondia em inglês.
- Nunca desinstale o HA, apague o banco ou pule a suíte para contornar testes.

## Studio não aparece na barra lateral

- Confirme aplicativo iniciado, ingress ativo e conta HA administrativa.
- O ícone HS depende de módulo frontend personalizado; confira a URL do JavaScript e atualize o navegador.
- Falha no ícone não significa necessariamente falha do aplicativo.

## Tela não aparece no Studio

- Abra a Skill naquele Echo Show/Fire TV, permitindo registrar a tela.
- Atualize a página do Studio; registro exige contexto Alexa e suporte APL.
- Não exponha IDs de dispositivos em documentação pública.

## Cartão ou sensor indisponível

- Verifique disponibilidade no HA, filtros, domínios permitidos e exclusões.
- Sensores de leitura e controles de luz/interruptor têm regras distintas.
- Selecionar favorito no Studio não altera autorização nem cadastra entidade no HA.

## Idioma não muda na televisão

- Confira se selecionou a tela correta e clicou em **Salvar** depois de alterar **Idioma da tela**.
- Pré-visualização traduzida não confirma gravação. Procure **Configuration saved. Revision ...**.
- O erro `Save failed: 400` ocorreu em uma atualização inicial da 0.0.27 quando textos traduzidos alteraram valores internos de tema/fundo. Utilize a **correção final validada**, preservando o banco SQLite. Não altere manualmente os valores internos.
- Reabra ou atualize a Skill no equipamento correspondente; cada tela pode ter idioma próprio.

## Alteração salva não aparece na televisão

- Confirme salvamento/revisão e qual tela foi selecionada.
- Reabra/atualize a Skill; cache de APL pode retardar atualização.
- Não apague banco de perfis nem sobrescreva todas as telas indiscriminadamente.
