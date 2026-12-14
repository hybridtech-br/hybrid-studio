# Product roadmap / Roteiro de produto

Status as of **2026-12-11**. Milestones are plans, **not promises of completed implementation**. The project is a **single complete edition**, never Community/Plus/Professional.

| Milestone | Goal | Status |
|---|---|---|
| 0.0.24 | Studio responsiveness, visual identity, light/dark artwork, Fire TV dashboard | Pilot validated |
| 0.0.25 | Custom monochrome HS sidebar icon for Home Assistant | Pilot validated |
| Alexa interaction | Invocation `painel casa` (pt-BR) | Compiled and device-tested by owner |
| 0.0.26 | Initial context-scoped localization, en-US fallback and pt-BR catalog | Installed; owner validated; four regression expectations corrected during build |
| **0.0.27** | **Studio-only per-screen en-US/pt-BR localization; translated preview and display; persisted language; localized states** | **Private pilot validated on Studio + Fire TV 4K after fixes. Other locales and comprehensive regional formatting remain pending.** |
| **0.0.28** | Visual language expansion: Spanish (es-ES), French (fr-FR), existing en-US/pt-BR; Alexa interaction model drafts | **Pilot validated on Studio, Fire TV 4K and Echo Show 8 for all four display languages. Alexa voice locales not activated; translation polish pending.** |
| **0.0.29** | Correct the remaining categories in es-ES/fr-FR | **Owner validated on Studio, Fire TV 4K and Echo Show 8** |
| **0.0.30 development candidate** | Reconstruct 0.0.29 source with SHA-256 checks; add offline installation-readiness diagnostics and regression tests | **Local development only; no owner/device validation or public release** |
| Next | Replace pilot-specific hardcoded APL asset URLs, prove independent deployment and run full Docker/device regression | In progress; release-blocking |
| Later | Independent HA onboarding, secrets, compatibility, updates and public deployment review | Planned |
| Later | International volunteer testing, accessibility, documentation in additional languages | Planned |
| Later (deferred) | Customer visual identity, centralized multi-installation management, specialized technical support | Deferred |

## Product rules

- Studio configures; dashboard presents; Alexa interacts.
- Language selectors belong **in Studio**, not on TVs/Echo Shows.
- One screen may use Portuguese while another uses English.
- English (en-US) is the default/fallback; pt-BR must remain usable on the owner's installation.
- Never translate user-entered HA room/device/entity names.
- Locale controls UI text, not Alexa voice recognition: a configured Alexa locale/interaction model is a separate requirement.
- Never change HA entities or devices as a side effect of display translation.
- Do not modify the technical slug `hybrid_ha_painel` merely because the product was renamed HYBRID Studio.

## v0.0.30 DEV6 — dual architecture test VM support (not deployed)

- The isolated HA-Dev VM was confirmed running **HAOS 18.4 / Core 2026.12.2 / Supervisor 2026.12.2** on **amd64**. Its SSH application does not expose the host's local app source directory, so deployment must use the Supervisor-supported **local_apps** share (available through the Samba share app) rather than writing to the SSH container's filesystem.
- Prior DEV5 manifest/build declared only `aarch64`; DEV6 adds `amd64` without removing `aarch64`, using the existing Python 3.13 slim base. Adds a read-only packaging audit assertion and test for both architectures.
- Private ZIP `HYBRID_Studio_v0.0.30_DEV6.zip` stored in the project Google Drive folder. SHA-256: `aadca2df1279d38c44c21195a941fb20a858a20f0ace19366c8eb9200d5792e7` (matched Drive metadata). Python compilation, five focused deployment-audit tests, APL resource audit (9 documents, 3 resources) and ZIP integrity check passed.
- **Not yet verified:** Docker build, Flask-dependent suites, actual HA-Dev app start, and runtime behavior. Keep the private production v0.0.29 unchanged.

## v0.0.30 DEV5 — strict APL asset serving and VM validation gate (not deployed)

- Private candidate `HYBRID_Studio_v0.0.30_DEV5.zip` stored in owner's `HYBRID Studio` Google Drive folder; its SHA-256 is `94374a6bf106d7d87b8d70a8ded10c3db1bff295cbaac7c08d5212431880052a`, confirmed against Drive metadata. Not a publicly released installer.
- The HTTP image route now uses the exact same allowlist as the APL URL builder and deployment audit. Unknown image selectors produce a **404** rather than returning the default logo as a misleading 200 response.
- **129 of 131 discovered offline unit tests passed.** The same two Flask-dependent navigation tests did not pass in this sandbox; the full `services.selftest` suite and Docker build remain unexecuted because Flask and Docker are unavailable here. Python syntax compilation, focused offline suites and ZIP integrity passed. The separate offline deployment audit examined 9 APL documents and 3 referenced assets and passed.
- **Next gate:** independent Home Assistant OS VM with a new, unrelated test configuration; never restore the real household backup, upload secrets to the repository or redirect the production Alexa Skill. Execute Docker build/dependency tests and negative HTTP checks (valid/invalid image selectors), then separately validate test Skill APL on physical hardware if possible.
- Do **not** update the validated v0.0.29 production installation with this DEV5 candidate.

## v0.0.30 DEV4 — isolated package portability audit (not deployed)

- Private package `HYBRID_Studio_v0.0.30_DEV4.zip` stored in the owner's Google Drive `HYBRID Studio` folder (not a public code release). Google Drive SHA-256 verification matched the local ZIP: `835b5917f80501c9001f5abbf1b9b62088d99a573360436ebeaa6df37bc2ddba`.
- Added read-only `services.deployment_audit` to verify the optional APL manifest setting, preserved technical slug, JSON syntax/placeholder references and locally available image assets, without contacting Home Assistant or exposing household configuration.
- Three new regression tests verify success and intentional failure when a referenced image is absent or the optional setting is improperly defaulted. Nine APL JSON documents and three referenced image resources were inspected.
- **Local unit-test outcome: 126 passed of 128 discovered; one error and one failure in navigation tests** associated with missing Flask (the full security suite `services.selftest` could not initialize). Flask could not be downloaded in the isolated runtime because package-index network access was unavailable. Python compilation and ZIP integrity checks passed.
- The full Docker test layer remains configured to run the new tests once dependencies are available. **Neither Docker build nor real HA/Alexa device tests were completed.** Do not replace the validated private 0.0.29 installation with DEV4.

## v0.0.30 DEV3 — Supervisor options upgrade compatibility (not deployed)

- Private development ZIP `HYBRID_Studio_v0.0.30_DEV3.zip` stored in owner's private **HYBRID Studio** Google Drive folder, SHA-256 `c3ad4b3a59cd16549f91360eca08a151d6cc0c213e849fbad57f56567e62f220` (checked against Drive metadata).
- Corrected an upgrade/startup blocker: the new APL asset origin is a genuinely optional HA app option (`str?`, absent from manifest default options). Missing or inherited empty values keep the historical origin **for existing pilot compatibility only**; configured invalid nonempty HTTPS origins remain rejected.
- The read-only readiness report flags missing/empty asset origin for **new independent installations** so users do not mistake legacy fallback for an isolated configuration.
- **103 focused tests passed**, including migration compatibility and URL validation; Python syntax and ZIP contents were checked. The full Flask-dependent security suite and two navigation tests remain unavailable/failing in this environment and must pass before deployment.
- No HA/RPi5 files, app options, database or live Skill were changed. **DEV3 must not be installed over validated v0.0.29.**

## v0.0.30 DEV2 — APL asset origin isolation

- Private development ZIP: `HYBRID_Studio_v0.0.30_DEV2.zip`, archived in the owner's **private** Google Drive folder `HYBRID Studio` (not published in this repository).
- Package SHA-256: `33c0ed33cb1fafc5225b610b2bfca6d6e717d38afe9f00f3173317c25549a004` (the stored Google Drive checksum matched the local build).
- Implemented configurable HTTPS APL asset origin and template substitution, eliminating embedded pilot URLs from APL documents and navigation rendering. Historic hostname remains only as a compatibility fallback if an existing installation omits the new setting.
- 101 focused offline tests passed; Python syntax checks passed and the ZIP container passed verification.
- **Still blocked:** Docker/security suite and navigation tests in an environment with required dependencies; check Home Assistant option merging on upgrade before in-place installation; verify physical Alexa devices; account-linking and independent multi-home deployment are not implemented.
- **Do not install DEV2 over the validated 0.0.29 pilot.**

## v0.0.30 development candidate (not deployed)

A private development package was locally reconstructed from the archived 0.0.26 source and the 0.0.27–0.0.29 patch chain with SHA-256 validation. Eight offline configuration-readiness tests were added and passed. A complete Docker integration test has not run; Flask is missing in the development runtime, preventing the security suite from starting and causing two navigation tests to fail. **Pilot-specific hardcoded APL asset URLs remain a portability blocker.** This is not a production release or an instruction to replace the running 0.0.29 installation.

## v0.0.28 status

The owner confirmed all four **visual** languages function on HYBRID Studio, Fire TV Stick 4K and Echo Show 8. Screenshots showed Spanish and French previews still displaying English category terms such as `Lighting` and `Switch`; these are tracked as translation-coverage defects rather than failures of screen-language selection. See [validation report](docs/releases/v0.0.28.md). The Amazon Alexa models outside pt-BR are **not activated or certified**.

## v0.0.27 pilot validation and remaining release gates

1. Preserve the working 0.0.26 source + backup and existing SQLite rows.
2. Persist validated `locale` in **each screen profile**; migrate existing rows non-destructively using a default.
3. Localize Studio controls, messages, navigation labels, APL presentation data and dynamic states consistently.
4. Ensure actual TV/Echo output mirrors the selected Studio language, not an unrelated device's locale.
5. Keep locale selection private to the Studio, with no on-screen end-user selector.
6. Confirm themes, wallpaper, opacity, favorites ordering, remote navigation, authorization and controls unchanged.
7. Maintain all Dockerfile test modules; record evidence for concurrent-locale and profile migration regression testing before public release.
8. The owner confirmed the English display on Fire TV 4K and Studio save revision 40. Cross-device pt-BR/en-US isolation still needs separate release-gate evidence.

## Deferred work and scope discipline

**v0.0.27 is validated in a private installation**, but a verified standalone public installer or consolidated exact final-source snapshot has **not** been published here. See [pilot validation](docs/releases/v0.0.27.md). No public pricing tiers or paid service promises are adopted.

Any Alexa publication, international regional availability, licensing, privacy/legal obligations, hosting scaling or support commitment requires its own verification.

## Backlog aprovado pelo proprietário — 2026-12-14 (após validação DEV8)

As duas melhorias abaixo ficam para ciclos DEV futuros, após os gates de comunicação segura Alexa ↔ HA-Dev e validação operacional. Numeração proposta, sujeita à sequência real de correções; não constitui implementação nem release.

| Ciclo proposto | Melhoria | Estado |
|---|---|---|
| DEV10 | Implementações decorrentes do estudo DEV9, condicionadas à viabilidade técnica e segurança | Planejado |
| DEV11 ou posterior | Opacidade inicial de 50% para novos perfis de tela | Planejado |
| DEV12 ou posterior | Fundo personalizado escolhido pelo usuário, além de HYBRID e Sólido | Planejado |

### Opacidade inicial
- Confirmar a origem do padrão de 70% relatado pelo proprietário e a semântica opacidade versus transparência no Studio e APL. Definir 50% como valor inicial de novos perfis, preservar valores já salvos e manter o controle ajustável.
- Testar criação, salvamento, reinício, migração não destrutiva e consistência Studio/APL nos quatro idiomas.

### Fundo personalizado por tela
- Preservar HYBRID e Sólido; estudar opção de imagem escolhida pelo usuário (preferencialmente upload local, sem serviço pago), prévia, ajuste de enquadramento e retorno ao padrão. Persistir escolha por perfil no SQLite, sem traduzir nomes definidos pelo usuário.
- Validar formatos, limites de tamanho, segurança do upload e armazenamento isolado; disponibilizar somente recursos autorizados necessários ao APL via HTTPS, sem expor arquivos privados ou a administração. Confirmar suporte nos perfis APL e legibilidade em telas pequenas e TVs.
- Testar persistência, isolamento entre telas, quatro idiomas, temas, regressões e custo zero. Não confundir personalização de fundo com identidade visual corporativa por cliente, que continua adiada.

Nenhuma alteração no código, pacote DEV8, Skill de produção ou instalação 0.0.29 é autorizada por este registro de planejamento.

### Complemento aprovado pelo proprietário — catálogo de fundos
- DEV12 ou posterior: preservar as duas artes HYBRID originais da versão 0.0.29 (Clara e Escura), sem alterações, e oferecer até 10 paisagens do mundo e até 10 cores sólidas (incluindo a opção sólida existente), totalizando até 22 opções, com seleção e persistência independentes por tela.
- A seleção final de imagens e cores será validada com o proprietário; usar somente recursos com licença comprovadamente adequada à redistribuição comercial, sem custos, com atribuição quando exigida. Otimizar imagens e testar contraste, legibilidade, enquadramento e desempenho em Studio e APL, incluindo telas pequenas e TVs, nos quatro idiomas.
- Manter a opção de upload de imagem pessoal como estudo separado, sem ampliar o escopo automaticamente. A alteração de opacidade para 50% continua planejada para DEV11 ou posterior, somente para novos perfis, preservando configurações existentes.

## DEV9 — Estudo comparativo de integração Amazon (prioridade definida pelo proprietário em 2026-12-14)

Após concluir os gates operacionais da DEV8, priorizar na DEV9 o estudo comparativo de Alexa Media Player (HACS), Alexa Devices (integração nativa do Home Assistant) e Login with Amazon (LWA). Avaliar autenticação multifator, descoberta de Echo/Fire TV, correlação de identificadores com a Custom Skill APL, Account Linking, estabilidade e autorização de APIs, licenças, privacidade, revogação, dependências e custo zero. Preferir mecanismos oficiais e reutilização de integrações sem acesso direto do Studio a senhas ou segredos TOTP. APIs não oficiais devem ser avaliadas explicitamente quanto a riscos e termos aplicáveis. O estudo não implica implementação, instalação de dependências ou alterações na produção. Correções operacionais necessárias identificadas na DEV8 continuam prioritárias como gates de segurança. DEV11 ou posterior mantém opacidade inicial de 50%; DEV12 ou posterior mantém catálogo de até 22 fundos, incluindo as duas artes originais HYBRID.

Referências iniciais: https://github.com/alandtse/alexa_media_player ; https://www.home-assistant.io/integrations/alexa_devices/ ; https://developer.amazon.com/login-with-amazon .

## DEV10 — Implementações decorrentes do estudo DEV9

Prioridade definida pelo proprietário em 2026-12-14: implementar os resultados tecnicamente viáveis e seguros do estudo DEV9 antes das melhorias estéticas. Definir escopo e critérios de aceitação após o estudo; preservar custo zero, isolamento da produção e autenticação segura. Opacidade inicial de 50% passa para DEV11 ou posterior; catálogo de até 22 fundos passa para DEV12 ou posterior. Não constitui implementação concluída.

### Identificação amigável dos dispositivos Alexa — aprovada pelo proprietário em 2026-12-14

- DEV9: estudar recuperação de nomes e modelos Alexa e correlação confiável entre inventário de dispositivos e deviceId da Custom Skill; avaliar permissões, estabilidade, privacidade e custo zero. Não inferir modelo exato somente pela resolução da tela.
- DEV10: implementar nomenclatura amigável conforme viabilidade demonstrada. Prioridade de apresentação: nome personalizado no Studio, nome atribuído no aplicativo Alexa quando recuperável, modelo confirmado, nome provisório localizado (ex.: Dispositivo Alexa 01). Preservar identificadores internos, perfis, revisões e nomes personalizados, com migração não destrutiva e testes de colisões, renomeação, persistência e quatro idiomas. Não alterar produção nem ampliar permissões automaticamente.

## DEV8.1 — Revisão corretiva de segurança e CORS (autorizada em 2026-12-14)

A DEV8 obteve autenticação Amazon real (HTTP 200), registro de tela e renderização no simulador Hub Landscape Medium após a regra CORS exclusiva DEV; 15 verificações externas e quatro de CORS aprovadas. A auditoria do código mostrou que a navegação substituía a lista `ha_control_allowed_entities` por entidades descobertas. Antes de qualquer aprovação operacional: preservar descoberta/visualização, exigir autorização explícita para light/switch, negar lista vazia/inválida e revalidar a autorização em comandos de sessões existentes. Incorporar CORS somente à rota pública de imagens, sem ampliar rotas ou permissões. Preservar o pacote DEV8 original, a base de 19 telas e opções do laboratório, slug, arquitetura e produção 0.0.29. Testar casos negativos e positivos, revogação, regressões e build Docker isolado. A revisão não altera o escopo da DEV9–DEV12. Não constitui liberação para produção.

### DEV8.1 — pacote corretivo gerado, ainda não implantado

Versão técnica do manifesto e aplicativo: `0.0.31` (ciclo DEV8.1). A cópia foi construída a partir do ZIP DEV8 verificado; 60 dos 66 arquivos originais preservados byte a byte, 6 modificados, 1 nota de validação adicionada. CORS incorporado somente à resposta válida da rota de imagens públicas. A política de controle passa a usar a lista persistida no início de cada requisição autenticada, intersectada com entidades elegíveis e redescobertas antes da execução; favoritos sem autorização continuam visíveis sem ação. Revogação salva antes da próxima requisição bloqueia ação previamente emitida. Pacote privado gerado `HYBRID_Studio_v0.0.31_DEV8.1.zip`, SHA-256 `284acb5594965180d932d2a4b29b77d396dfb322f221ced05ec7624dca056a63`, 4193672 bytes; ainda não arquivado no Drive. Compilação Python, ZIP e auditoria de implantação aprovados. 132/134 testes offline ordinários passaram; os dois fluxos dependentes do Flask falharam por ausência dessa dependência e passaram separadamente com a fronteira Studio simulada. Selftest Flask (incluindo novos testes CORS e recarga de permissões) e build Docker pendentes. Não instalar antes de backup verificável e plano de recuperação da VM; nenhuma instalação ou produção foi modificada.


### DEV8.1 — implantação e validação operacional em HA-Dev (2026-12-14)

Este registro sucede o estado histórico "ainda não implantado" acima. Versão 0.0.31 instalada no HA-Dev amd64, Core 2026.12.2, após backups verificados; produção 0.0.29 não alterada. Build e 185/185 testes em 10 módulos aprovados, incluindo Flask e política de controle. CORS nativo confirmado em cinco recursos gráficos HTTPS (HTTP 200, ACAO *) após limpeza exclusiva do hostname DEV; regra externa desativada e logo/fundo renderizados no simulador Amazon APL. Rotas administrativas não expostas. Base original de 19 telas preservada durante a atualização.

Device Lab: oito áreas LAB, 48 entidades funcionais (15 lights, 13 switches, 20 sensors) e 48 helpers, 96/96 disponíveis; áreas e associações externas preservadas. Descoberta, favoritos, navegação principal, estados e controle seletivo de light/switch validados. Lista de controle restaurada vazia. Revogação automatizada aprovada; nova sessão sem controles. Teste manual de comando de sessão antiga inconclusivo por expiração. Histórico: último desligamento 19:22:06, inicialização Gunicorn 19:22:33 (UTC-03); horário exato do salvamento da revogação não confirmado. Não afirmar aprovação manual nem falha de segurança sem evidência.

Matriz lógica executada em container descartável sem rede ou volume operacional: 18 registros simulados x quatro idiomas (pt-BR, en-US, es-ES, fr-FR), 72/72 combinações, 288/288 diretivas APL, zero falhas, 0,64 s. SQLite íntegro, 18 perfis e 72 revisões históricas antes do teste adicional de isolamento, isolamento aprovado. Maior diretiva 18.797 bytes de limite interno 20.000 (margem 1.203 bytes). A matriz usa configurações lógicas de grade/tema, não emula resolução, runtime ou hardware dos modelos; não certifica compatibilidade física, reconhecimento automático de modelos ou renderização de todos os viewports. Arquivo de evidência: Texto colado(20261214-223724).txt, seção final da matriz.

Arquivamento privado do ZIP original 0.0.31 DEV8.1 concluído em 2026-12-14 na pasta HYBRID Studio do proprietário; tamanho 4193672 bytes e SHA-256 `284acb5594965180d932d2a4b29b77d396dfb322f221ced05ec7624dca056a63` confirmados pelos metadados do Drive, arquivo não compartilhado. Ciclo DEV8.1 encerrado no escopo de desenvolvimento lógico e validação operacional documentada; revogação manual de sessão antiga inconclusiva. Validação de hardware/viewport e release público continuam separados; DEV9 pode iniciar como estudo, sem alteração da produção. Não repetir testes aprovados sem mudança ou motivo técnico. Custo adicional informado: zero. Debian hospedeiro temporário, futura migração Windows 11 em projeto separado; preservar backups fora do disco a formatar, não escrever no Primary sem autorização.

### Requisitos obrigatórios de reconhecimento automático (diretriz do proprietário, 2026-12-14)

- Usuário não precisa editar YAML, cadastrar cada tipo de dispositivo ou conhecer IDs técnicos. Descobrir entidades novas e existentes, aproveitar áreas cadastradas, classificar por domínio, device_class, supported_features e demais metadados disponíveis; não inferir capacidades pelo nome.
- Selecionar automaticamente cartões, ícones, unidades e controles compatíveis; tratar tipos desconhecidos/indisponíveis com segurança. Avaliar luzes, interruptores/tomadas, sensores, clima, ventiladores, coberturas, câmeras, fechaduras, mídia e aspiradores, sem prometer suporte antes de validar cada tipo.
- Separar descoberta/visualização de autorização de acionamento; preservar bloqueio por padrão e oferecer administração gráfica simples, sem YAML obrigatório, com revogação verificável. Não autorizar dispositivos sensíveis automaticamente.
- DEV9 mantém estudo de identificação Alexa; DEV10 mantém implementação dos resultados viáveis. Ampliação da classificação HA e permissões gráficas em DEV11 ou posterior, sequência específica a definir sem deslocar prioridades aprovadas de opacidade e fundos. Edição única, custo zero.
- Backlog observado: nomes duplicados em cartões de sensores, concordância singular/plural, destaque da aba ativa, classificação de sensores em Dispositivos, localização da prévia sem perfil registrado e ícone lateral HS. Avaliar desempenho do simulador e margem de tamanho APL sem atribuir lentidão a causa não comprovada.

