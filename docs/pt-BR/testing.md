# Testes, build e critérios de entrega

## Testes existentes no Dockerfile da 0.0.26

```bash
python -m services.selftest
python -m services.test_homeassistant
python -m services.test_apl
python -m services.test_discovery
python -m services.test_navigation
python -m services.test_control
```

As seis suítes são executadas durante o build da imagem, com as dependências instaladas. Se alguma falhar, o build deve falhar. Não elimine testes para forçar uma instalação.

## Incidente real da 0.0.26

Na primeira compilação, **quatro testes** (`34`, `35`, `37`, `46`) falharam porque esperavam frases em português e o aplicativo passou a responder em inglês. Os testes foram ajustados e o build seguinte concluiu com sucesso. O usuário validou o funcionamento do piloto.

Na evolução multilíngue, além de adaptar expectativas será necessário testar explicitamente **inglês e português**, não só um dos dois.

## Validação do piloto 0.0.27 e pendências para distribuição

O usuário confirmou a tradução do Studio, o salvamento da configuração na **revisão 40** e o idioma selecionado no **Fire TV Stick 4K** após a correção final. As primeiras atualizações apresentaram divergência entre pré-visualização/perfil e depois **HTTP 400 em `POST /studio/save`**; ambas foram corrigidas no piloto. Veja o [registro da versão](../releases/v0.0.27.md).

Os itens seguintes são **testes ainda exigidos para uma distribuição pública**; não significam que todos tenham sido executados na instalação final:

- Migração SQLite sem perder perfis, favoritos nem histórico.
- Salvar rejeita valores de idioma inválidos.
- Isolamento de idioma por tela e entre requisições concorrentes.
- Pré-visualização e APL real coerentes em cada tema e grade.
- Verificação de chaves faltantes, pluralização, unidades, números e nomes de usuário.
- Controle de `light`/`switch` autorizado e confirmação de comando sem repetição indevida.
- Segurança Alexa inalterada: assinatura, certificados, horário, usuário e replay.
- Regressão da navegação remota, duração de tela, tamanho APL e Studio responsivo.
- Rodar as seis suítes existentes e testes novos de localização em conjunto no build.
- Só depois realizar a validação curta no Fire TV 4K e Echo Show 8.

A compilação automatizada não substitui teste real nos dispositivos. Registrar resultados com clareza.
