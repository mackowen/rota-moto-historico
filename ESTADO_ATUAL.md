# Estado vigente — Correções cross-app e commits publicados 0318 (2026-11-28)

Motoboy `main` local/remoto está em `b55696ff3341089b5adabe8501ade34844a4cb27`; Restaurante `main` local/remoto está em `85f4bf3db9f2d7ade31473c6b4711ce46862faac`. Os SHAs foram consultados por `git ls-remote` e coincidem exatamente com os HEADs locais. Motoboy e Restaurante passaram `npm test`; também passaram assets check, SMTP bootstrap, E2E PostgreSQL administrativo integrado (três scripts com rollback), testes de identidade e paridade cross-app. O alias `EM ROTA` está canônico em ambos os apps e a documentação compartilhada inclui a configuração empresarial/cobrança. Restaurante usa Nodemailer 10.6.1; `npm audit` indicou zero vulnerabilidades.

Os testes corrigidos de bootstrap exercitam a identidade E2E `rotamoto_e2e_app`/`rotamoto_app`, mantêm o latch pendente até ativação/MFA e passaram sem persistência por rollback. Nenhuma migration ou escrita persistente de banco foi feita nesta publicação. SMTP externo real não foi enviado e Browser CDP continua pendente. O repositório de histórico estava limpo antes da atualização 0318; a confirmação de seu novo SHA remoto será acrescentada após o push. Ver [Registro 0318](REGISTROS/0318.md) e [Resumo 0318](RESUMOS/0318.md).

---

# Estado vigente — PostgreSQL 18.7 e fixture E2E 0317 (2026-11-28)

O serviço PostgreSQL foi reiniciado de forma controlada após confirmar que não havia outras sessões cliente/transações abertas. Runtime ativo é 18.7. Bases `rotamoto` e `rotamoto_e2e` continuam com migrations 0001–0073 sem divergência. Primeiro teste `test-platform-admin-postgres-e2e.js` passou com rollback. A sequência completa `npm run test:e2e-platform-admin` parou no teste integrado fundador porque o fixture usa `rotamoto_app` em `rotamoto_e2e` e define o latch com `completed_at` preenchido, enquanto a guarda exige o par E2E (`rotamoto_e2e_app`/banco E2E) e latch ainda aberto. Nenhum dado persistente ou código do app foi alterado. Ver [Registro 0317](REGISTROS/0317.md) e [Resumo 0317](RESUMOS/0317.md).

---

# Diagnóstico vigente — incompatibilidade PostgreSQL/PL/pgSQL 0316 (2026-11-28)

O PostgreSQL ativo responde como 18.6, iniciado em 27/11 às 17:37. O pacote foi atualizado de 18.6 para 18.7 entre 17:46 e 17:48 do mesmo dia, mas o processo ativo reteve o binário anterior. O `plpgsql.so` atual é 18.7 e requer `DatumGetHeapTupleHeader`, símbolo não disponível no backend 18.6. Consultas simples seguem funcionando, mas funções PL/pgSQL falham ao carregar. Causa confirmada: processo e módulo de versões diferentes após upgrade sem reinício do serviço. Nenhum serviço, pacote, configuração ou banco foi alterado nesta investigação. Reinicialização controlada e repetição do E2E estão pendentes. Ver [Registro 0316](REGISTROS/0316.md) e [Resumo 0316](RESUMOS/0316.md).

---

# Estado vigente — Reconciliação e migrations SMTP 0315 (2026-11-28)

Motoboy `main` local/remoto permanece em `dc72ea0a9ec1af29b1a777a88a560ad43bab4b2e`. Restaurante `main` local/remoto está em `d2017fe080b5977576d35d1b6b54fb0c0600952c`, commit publicado após restaurar o checksum histórico de 0072 e adicionar 0073. As duas bases PostgreSQL receberam somente 0073 nesta campanha; 0072 já estava aplicada com checksum `adbb2719457a9dede3d634d8b13bb6eb3a7e8146a9c9c35561b72514ba528639`. Os status dos dois bancos mostram 0001–0073 aplicadas sem divergência. A função de budget SMTP concede EXECUTE aos papéis runtime oficial e E2E; a função mantém a validação exata do par sessão/base.

`npm test`, `npm run test:smtp-bootstrap`, `node tests/test-postgres-migration-targets.js`, `node tests/test-backup-inventory.js`, `node tests/test-cross-app-contract-parity.js`, sintaxe e `git diff --check` passaram. `npm run test:e2e-platform-admin` não concluiu: PostgreSQL local falhou ao carregar `plpgsql.so` por símbolo binário ausente, antes do fluxo de teste. Não foi alterado ou reiniciado serviço, não houve envio SMTP real, e a validação SMTP com credenciais/recipient real não foi realizada. Status: **PARTIAL**. Ver [Registro 0315](REGISTROS/0315.md), [Resumo 0315](RESUMOS/0315.md) e [DEC-0125](DECISOES.md).

---

# Estado vigente — Consolidação de branches e SMTP E2E 0314 (2026-11-27)

Motoboy `main` local/remoto está em `dc72ea0a9ec1af29b1a777a88a560ad43bab4b2e`; Restaurante `main` local/remoto está em `abc148bcbab3fe77e94c71a45907d9453eb6a561`. Os seis commits exclusivos anteriores do Restaurante permanecem ancestrais da branch oficial. Todos os tips locais/remotos auditados e tags permanecem presentes e alcançáveis por `main`; nenhuma branch/tag foi excluída. O contrato `companySettings.deliveryPricing` foi alinhado nos dois apps.

SMTP externo E2E foi autorizado e integrado ao Restaurante, mas fica desativado por padrão. Sua ativação exige opt-in privado, secret store disponível, alvo/role/campanha exatos, destinatários autorizados e confirmação por envio; mensagens são rotuladas E2E e diagnósticos não armazenam respostas, mensagens ou stacks do servidor SMTP. A configuração oficial de produção permanece inalterada. Migration 0072 foi revisada e publicada, mas não foi aplicada a nenhum banco; uso operacional E2E aguarda aplicação autorizada e teste de integração PostgreSQL. Nenhum e-mail foi enviado. Suítes automatizadas do Motoboy/Restaurante, testes SMTP, guards E2E e paridade passaram; browser CDP não concluiu o avanço do fluxo sintético e permanece pendente. Status da campanha: **PARTIAL**. Ver [Registro 0314](REGISTROS/0314.md), [Resumo 0314](RESUMOS/0314.md) e [DEC-0125](DECISOES.md).

---

# Estado vigente — Campanha de limpeza documental 0313 (2026-11-27)

A árvore atual do repositório oficial de histórico não contém imagens: foram removidos 1.375 PNG (144.090.884 bytes). Inventário completo: [CSV 0313](REGISTROS/0313-inventario-imagens.csv). Os 1.032 arquivos não imagem, incluindo 824 Markdown, foram preservados byte a byte. Há 167 referências Markdown em 38 documentos a capturas removidas; nenhuma foi substituída. Imagens seguem presentes nos commits anteriores, sem reescrita do histórico. O commit `5f17081816274739708f66b6f21d9c36a79aeebc` foi publicado e confirmado igual ao HEAD remoto de `main`. Ver [Registro 0313](REGISTROS/0313.md) e [Resumo 0313](RESUMOS/0313.md).

---

# Snapshot histórico — SMTP E2E na decisão 0312 (superado em 2026-11-27)

A API E2E em 8083 não publica configuração/teste SMTP externo por isolamento. A interface de bootstrap agora informa isso na etapa E-mail 6/8, oferece a continuação local sem e-mail e não apresenta controles nem chama endpoints ausentes. A rota SMTP oficial em 8081 permanece inalterada e protegida por autorização. Verificações HTTP, teste de contrato e CDP móvel passaram; nenhum e-mail ou dado foi enviado/salvo. Restaurante commit local `20a144c`, sem push. Ver [Registro 0312](REGISTROS/0312.md), [resumo](RESUMOS/0312.md) e [evidências](EVIDENCIAS/0312/bootstrap-e2e-smtp-2026-11-10.md).

---

# Estado vigente — Fluxo E2E restaurado e comando compacto 0311 (2026-11-10)

A página 8083 voltou ao assistente completo de oito etapas; em Chromium/CDP móvel foi validada a navegação de Diagnóstico 1/8 para Administrador 2/8. O guia da etapa Administrador mostra `npm run --silent bootstrap:prepare-browser:e2e`, que fixa internamente ambiente/caminhos E2E e não expõe a lista de variáveis do npm. CLI, asset manifest e guards passaram. Nenhuma autorização ou dado foi criado. Restaurante commit local `7f564c4`, sem push. Ver [Registro 0311](REGISTROS/0311.md), [resumo](RESUMOS/0311.md) e [evidências](EVIDENCIAS/0311/bootstrap-wizard-command-2026-11-10.md).

---

# Estado vigente — Cache do Bootstrap E2E corrigido 0310 (2026-11-10)

O HTML servido em 8083 referencia agora `bootstrap-wizard.js?v=14dd2ade9d51b7d2`; o manifesto offline/cache também foi regenerado. Chromium/CDP confirmou que a página E2E exibe e copia o comando `npm run bootstrap:prepare-browser:e2e`. Não houve autorização ou escrita de dados. Restaurante commit local `eb578b8`, sem push. Ver [Registro 0310](REGISTROS/0310.md), [resumo](RESUMOS/0310.md) e [evidências](EVIDENCIAS/0310/bootstrap-cache-key-2026-11-10.md).

---

# Estado vigente — Correção do comando de bootstrap E2E 0309 (2026-11-10)

A página em `8083` identifica o alvo real da API como `e2e`, informa que usa `rotamoto_e2e` e oferece/copía `npm run bootstrap:prepare-browser:e2e`. O emissor exige TTY local, confirmação de ambiente/banco, keystore privado E2E, identity/readiness corretas e grava autorização de uso único auditada; o modo local-only requer campanha 0243 e loopback. Verificações em 8081 (oficial) e 8083 (E2E) reportaram ready. Chromium/CDP em 390×844 confirmou cópia correta sem overflow, erros JS ou HTTP 4xx/5xx.

Nenhuma autorização foi emitida e nenhum dado foi gravado; bancos seguem vazios e prontos ao bootstrap inicial conforme 0308. O bootstrap interativo ainda depende de dados do proprietário e de execução local. Restaurante commit local `e74d950`, sem push; Motoboy sem alteração. Ver [Registro 0309](REGISTROS/0309.md), [resumo](RESUMOS/0309.md) e [evidências](EVIDENCIAS/0309/bootstrap-e2e-copy-2026-11-10.md).

---

# Estado vigente — Bancos resetados para bootstrap inicial 0308 (2026-11-10)

**Os dois bancos foram limpos e estão prontos para o bootstrap inicial; APIs saudáveis.** `rotamoto` e `rotamoto_e2e` mantêm a estrutura, 71 migrations, 10 permissões canônicas e latches singleton vazios/reabertos; todas as demais tabelas operacionais ficaram sem registros. Nenhum schema, função, grant, RLS, índice ou constraint foi removido. O procedimento administrativo comparou estrutura antes/depois e passou em ensaio rollback antes do commit em cada DB.

Runit mantém APIs oficial/E2E e Nginx em execução. `/api/identity/bootstrap/status` retorna `ready` no oficial e E2E. No oficial, keystore MFA e bootstrap local-only estão disponíveis; SMTP e entrega de convite não estão configurados. O bootstrap não criou empresa ou owner nesta interação: continua a exigir execução local interativa com dados do proprietário. Rotas continuam oficial `8081/8082 → 8788`, E2E `8083/8084 → 8787`; live/ready HTTP 200 nas quatro entradas.

Os serviços foram parados durante os resets e reiniciados depois. O banco oficial foi alterado conforme autorização explícita; transações E2E do ensaio foram revertidas. O código dos apps não mudou nesta interação. Ver [Registro 0308](REGISTROS/0308.md), [resumo](RESUMOS/0308.md) e [evidências](EVIDENCIAS/0308/reset-bancos-bootstrap-2026-11-10.md). A restauração de APIs em 0307 permanece documentada [aqui](REGISTROS/0307.md); auditoria geral continua PARTIAL.

---
# Estado vigente — Auditoria geral 0305 (checkpoint 2026-11-09)

**PARTIAL; sem PASS global.** Branches locais próprias foram abertas nos apps: Restaurante `codex/audit-full-stack-2026-11-09` em `be1b27a` e Motoboy `codex/audit-full-stack-2026-11-09` em `9da9e6c`. Ambas sem alterações de código. `npm test` completo passou em ambos. Paridade dos contratos compartilhados passou. Auditoria somente leitura confirmou bancos oficial/E2E com checksums e metadados comparáveis na migração `0071_identity_login_company_options`; teste E2E de logística passou com rollback. Bootstrap unitário/CLI/guards passaram.

Chromium/CDP público verificou páginas em 1440, 768 e 390 px sem overflow horizontal de documento ou exceção JS. O harness local era estático e retornou 404 para APIs; não houve Browser autenticado. O Motoboy mostrou contêiner/marcadores, mas tiles não carregaram e GPS ficou pendente; sem dados de parada não foi possível validar uma rota real por ruas. Código obsoleto não recebeu análise semântica dedicada. Nenhum defeito de código foi confirmado, portanto nenhum patch foi aplicado. Sem escrita no banco oficial, deploy ou alteração de sistema Termux.

Próximos gates: sessão sintética autenticada e backend E2E acessível; fluxo integrado Restaurante↔Motoboy e bootstrap real em ambiente descartável; mapa com tiles/GPS/paradas de fixture e validação Chrome Android físico; inspeção semântica de dead code. Nenhuma pendência anterior foi encerrada; campanha 0304/G14 mantida como registrada. Ver [registro](REGISTROS/0305.md), [resumo](RESUMOS/0305.md) e [evidências](EVIDENCIAS/0305/auditoria-2026-11-09.md).

---

# Estado vigente — Campanha 0304 (checkpoint 2026-10-25)

## QR de presença — configuração E2E (2026-10-25)

Foi identificada ausência das variáveis de referência/ID no unit `rotamoto-api-e2e`; o keystore E2E já estava configurado. Uma chave Ed25519 exclusiva do E2E foi cifrada no keystore externo ao Git, referenciada somente no unit E2E e validada com leitura/signature verify. Serviço E2E readiness HTTP 200 após reparo do unit a partir de backup; API oficial saudável e não modificada. `test-logistics-domain.js` e `test-logistics-http.js` passaram.

Emissão autenticada, leitura/check-in Motoboy, persistência e reconciliação estão BLOCKED por falta de credenciais MFA sintéticas recuperáveis e por ausência de cleanup seguro para fixture durável. Nenhuma operação QR ou escrita em PostgreSQL foi feita nesta rodada. Evidência: `EVIDENCIAS/0304/qr-signing-e2e-setup-2026-10-25/`. G14 FAIL; campanha PARTIAL/aberta; 0305 não iniciada.

## Campanha 0304 — QR, paisagem e vazio Rotas (2026-10-25)

No Restaurante, causa raiz do erro QR foi o handler que reclassificava `PRESENCE_QR_UNAVAILABLE` 503 como falha interna da fila. Corrigida a resposta específica, diagnóstico sanitizado e mensagens UI por categoria; teste unitário com chave sintética aprovado. A geração autenticada/check-in segue BLOCKED porque o runtime E2E não tem chave QR configurada. Nenhuma escrita oficial.

Corrigida a largura intrínseca de `.main` em shell de grid/tablet: regra compartilhada preenche a coluna útil. CDP emulado com CSS real de 8083 avaliou 104 combinações; em 720×320, largura principal Rotas foi 314→641 px e Pedidos 333→644 px; sem overflow. Estado vazio de Rotas recebeu ícone SVG e espaçamento semântico. Capturas não são comparação com referência proprietária nem Chrome Android físico.

`npm test` Restaurante completo passou com exit 0; checagem sintática e diff passaram. G14 permanece FAIL, campanha PARTIAL/aberta, nenhuma pendência antiga encerrada; nenhum push de aplicação. Commits Restaurante locais: `5c77d56` e `4e6d341`. Evidências: `EVIDENCIAS/0304/qr-layout-empty-2026-10-25/`.

## Atualização — Pedidos V2 responsivo

Restaurante: branch local `codex/campaign-0304-visual-consolidated`, HEAD `89b3753b1a508e22a5b55ee926af1118d251ab7c` (correção local da rolagem após `ce8a75a`); `main` publicada permanece `65a0239e20dbcc6d2283ec6fc62aa9cfbb0d1025` e o aplicativo não recebeu push. Motoboy: `main` `64d2e13d8e455f48b20b32b396e9c49ba7553e0b`, sem alteração. Browser QA: branch `codex/campaign-0294-admin-settings`, HEAD `57cb7745828e24d50502bec89061d2ceb59e0200`, alterações locais anteriores preservadas. Histórico: correção de rolagem registrada e publicada por fast-forward em `main`, SHA `4e9f091e645ab19705b7ad8c41bfafbea282bdcb`, confirmado igual a `origin/main`. O registro inicial desta correção foi publicado em `549c72a`; a verificação de rolagem até o fim foi acrescentada em `4e9f091`.

Regra de container do Orders corrigida e medida em CDP fixture: em 1024 px úteis após sidebar, lista 372,61 px e central 317,95 px; Filtros 100×44 px. `npm test` Restaurante completo passou. Sessão autenticada/distribuição operacional não foi testada nesta intervenção; nenhuma escrita PostgreSQL oficial. G8–G13 não avançam; G14 **FAIL** até aprovação visual do proprietário; G15 PARTIAL; campanha PARTIAL/aberta, 0305 não iniciada. Ver [registro](REGISTROS/0304.md), [gates](EVIDENCIAS/0304/gates.md) e [evidências](EVIDENCIAS/0304/pedidos-layout-controles-2026-10-25/README.md).

---

Restaurante `main` publicado: `65a0239e20dbcc6d2283ec6fc62aa9cfbb0d1025`. Motoboy `main` publicado: `64d2e13d8e455f48b20b32b396e9c49ba7553e0b`. O histórico foi atualizado e publicado depois dos dois pushes por fast-forward. As branches da campanha e baselines estão preservadas. G14 continua FAIL; campanha aberta.

**PARTIAL; sem PASS global.** G8 PASS somente para persistência local-first; o E2E cross-app posterior comprovou commits duráveis e readback independente de entrega/eventos, mas UI do Restaurante após retirada, reload ainda offline, RETURN, concorrência operacional e matriz adversarial continuam pendentes. G9/G10/G11/G12/G13 PARTIAL; G14 FAIL; G15 regressões PARTIAL; G16 integridade PARTIAL, G17 histórico/evidências PARTIAL, G18 publicação no escopo histórico PASS. O Restaurante tem novo commit local `26d2282` na branch `codex/campaign-0304-visual-consolidated`; sem push de app. Motoboy e Browser QA não foram alterados. O fallback do mapa dark foi corrigido e testado com Leaflet/OSM em Chromium sem GPU. `npm test` Restaurante completo passou; E2E autenticado pós-patch visual e Android físico continuam pendentes. Banco oficial sem escrita. Ver [registro](REGISTROS/0304.md), [gates](EVIDENCIAS/0304/gates.md), [referências/evidências visuais desta rodada](EVIDENCIAS/0304/intervencao-visual-2026-10-24/README.md) e [E2E durável](EVIDENCIAS/0304/e2e-durable-cross-app-2026-10-24.json).

Última intervenção visual: cinco filtros Rotas mobile em linha, resumo sem contagens duplicadas, padding inferior com safe-area, painel Pedidos de 320–380 px e correção Carto→OSM no mapa escuro. Fixtures CDP mediram 26 cenários Rotas e 32 Home/Pedidos; não equivalem à aprovação visual. As quatro capturas recentes não estavam no Download acessível. Campanha aberta; G14 permanece FAIL até decisão explícita do proprietário; 0305 não iniciada.

Adendo do shell: labels duplicados da sidebar, header separado da Início, painel de detalhes de Pedidos desktop escondido e ícone “+” mobile recortado foram corrigidos e medidos no Chromium/CDP controlado. Resultado 72 combinações de layout; sem validação em Chrome Android físico. O relato histórico de `#app` oculto após reload permanece no diagnóstico original; o follow-up posterior não o reproduziu, mas também não concluiu a jornada E2E operacional. G14 continua FAIL, nenhuma pendência antiga fechada e 0304 permanece aberta. Ver [adendo](REGISTROS/0304-ADENDO-DESKTOP.md) e [capturas](EVIDENCIAS/0304/adendo-desktop/README.md).

Histórico `main` atualizado por fast-forward: `953299b3dde6d3a40656b412da78ea844ca8c36c` → `3f29a2b0d26c556347f80ae2f870c024622e37ba`; a verificação pós-push confirmou `HEAD=origin/main`. O registro deste SHA está em [0304](REGISTROS/0304.md). Somente `codex-historico` recebeu push nesta continuação. Crosswalk vigente: G15 regressões; G16 integridade; G17 histórico/evidências; G18 política de publicação.

---

# Estado histórico — Adendo 0303-A (2026-10-23)

**PARTIAL.** A causa da largura reduzida foi medida: em 390×844, o `#main` tinha 12px de padding por lado e `.dashboard-v2` repetia outros 12px, deixando a área interna Home em 342px; Orders/Routes tinham 366px. Corrigido o padding duplicado até 1199px e colocado Home no conjunto de classes compartilhado do cabeçalho operacional. Renderer isolado pós mediu 366px de conteúdo, 386px de header, `position:sticky`, documento 390px sem overflow. `/api/identity/login` respondeu 403; as comparações pós autenticadas, Conta/perfil real, ações/regressão e avaliação Android não foram concluídas. Não se considera o renderer isolado aprovação visual. Nenhuma pendência anterior foi encerrada. Ver [REGISTRO 0303-A](REGISTROS/0303-A.md), [relatório de larguras](EVIDENCIAS/0303-A/larguras.md) e capturas.

---

# Estado histórico — Campanha 0303 (2026-10-23)

**PARTIAL; PASS_SCOPE nos refinamentos comprovados de Home/Pedidos.** Cabeçalho compartilhado sticky corrigido e verificado após rolagem nas duas áreas; busca/limpar/filtros alinhados; borda do painel removida na regra fonte; painel fecha por área externa, acionador, Escape com foco restaurado e navegação. Chromium autenticado/MFA, 10 larguras × claro/escuro sem overflow e sem exceções JS; criação/edição/readback/reload/preview regressivos passaram. QR inelegível é omitido; emissão elegível continua bloqueada por API de assinatura 404 e não é simulada. Fixture `9eaf6445-3244-44ce-816c-b630e73488b6`: COMPLETED, `databaseCommitted=false`, cleanup COMPLETED e resíduos zero. `npm test` Restaurante exit 0; Motoboy e browser-tests sem alterações. Não houve Android físico nem reinício do servidor 8083. Avaliação final no Chrome Android fica com o proprietário. Nenhuma ocorrência global antiga foi encerrada; aliases, pendências 0289, 0258 `BLOCKED_AUTHORIZATION` e ORS `PENDING_EXTERNAL_CREDENTIAL` preservados. Ver [REGISTRO 0303](REGISTROS/0303.md), [matriz](EVIDENCIAS/0303/matriz-funcional.md), [testes](EVIDENCIAS/0303/testes.md) e [capturas](EVIDENCIAS/0303/capturas/).
---

# Estado histórico — Campanha 0302 (2026-10-23)

**PARTIAL; lote Pedidos/entregas V2 entregue na branch local do Restaurante `codex/campaign-0302-orders-v2`, commit `ff49492`, ainda sem push.** Browser autenticado/MFA comprovou criação via UI, ACK/GET canônico e CompanyId da sessão, edição com readback e reload, busca/filtros e prévia de impressão. 20 capturas em 10 viewports × claro/escuro; sem overflow do documento/JS errors. Correção visual após primeira comparação eliminou sobreposição da tabela; a 1280 px ainda existe scroll horizontal interno. QR permanece `BLOCKED_BY_CAPABILITY` (endpoint de assinatura 404, sem workaround); impressão física, estados de mutação, concorrência, cenários negativos, nova sessão, troca de empresa e Android físico não foram executados. `npm test` Restaurante exit 0. Fixture final E2E `330a51d8-c3bb-4745-9abb-aa06f5b5b3d0`: `databaseCommitted=false`, cleanup COMPLETED, resíduos tenant-scoped zero. GET read-only em 127.0.0.1:8083 confirmou hashes de `index.html`, `app.js`, `orders-v2.css`, `sw.js` iguais ao workspace; nenhum serviço reiniciado. Home V2 preservada; Motoboy e browser-tests sem alteração. Gate visual técnico `PENDING_USER_APPROVAL`; sem Android físico. Nenhuma ocorrência global foi encerrada; preservar RM-AUD19-01..19, RM-AUD22-20..22, RM-AUD26-01/02, aliases, pendências de 0289, 0258 `BLOCKED_AUTHORIZATION` e ORS `PENDING_EXTERNAL_CREDENTIAL`. Ver [REGISTRO 0302](REGISTROS/0302.md), [matriz funcional](EVIDENCIAS/0302/matriz-funcional.md), [testes](EVIDENCIAS/0302/testes.md) e [capturas](EVIDENCIAS/0302/capturas/). Aguarda avaliação visual humana; não iniciar 0303.

---

# Estado histórico — Campanha 0301 (2026-10-23)

**PARTIAL; checkpoint do Lote 1.** Busca, filtros rápidos/avançados, ações refeitas após filtrar e cartões mobile da aba Pedidos foram implementados e validados em Browser autenticado/MFA com fixture sintética; fluxo de impressão abriu a prévia do pedido correto. Home V2/regressão visual capturada em 20 pares de viewport/tema. npm test Restaurante passou após alinhar as expectativas dos assets do shell offline. Restantes dos módulos ainda não migrados; APIs conhecidas de fila/logística/analytics retornaram 404 no harness, sem respostas fictícias. databaseCommitted=false, cleanup COMPLETED, resíduos zero. Sem Android físico; leitura HTTP somente leitura em 127.0.0.1:8083 confirmou hashes idênticos do workspace sem reinício. Motoboy e browser-tests não alterados; nenhum problema global encerrado. Preservar RM-AUD19-01..19, RM-AUD22-20..22, RM-AUD26-01/02, aliases, 0258 BLOCKED_AUTHORIZATION e ORS PENDING_EXTERNAL_CREDENTIAL. Ver [REGISTRO 0301](REGISTROS/0301.md), [matriz](EVIDENCIAS/0301/matriz-lote-1.md) e [Browser report](EVIDENCIAS/0301/browser-report.json). Próximos lotes: completar Pedidos; depois Rotas/Motoboys; Gestão avançada; gestão/administração; auditoria final. Não iniciar 0302 automaticamente.

---

# Estado histórico — Campanha 0300 (2026-10-23)

**PARTIAL.** Dashboard V2 passou a Home oficial na branch local `codex/campaign-0300-dashboard-integration`; preview removido da operação normal, referência legada preservada para reversão. Browser autenticado/MFA comprovou criação de Order pela UI, ACK + GET canônico, tenant correto, reload/reapresentação, impressão em preview e QR para Delivery elegível. Antiga/V2 tiveram mesmos IDs em “Entregas para revisar”; KPI “Aguardando” tem semântica nova explícita (CREATED + ASSIGNED + REDELIVERY), distinta do antigo “aguardando entregador”. 20 combinações de viewport/tema, sem overflow da página; `npm test` Restaurante PASS. G1/G3/G4/G6/G7 PASS_SCOPE; G2/G5/G8 PARTIAL. Fixture `rotamoto_e2e`: `databaseCommitted=false`, cleanup COMPLETED, resíduos zero. 8083 serviu o mesmo hash de `app.js` e os assets `0300` sem reinício; nenhuma publicação do app e nenhum Android físico. Test fixture retornou 404 em endpoints de logística/analytics sem handlers; esses módulos não foram comprovados. Motoboy não alterado; falta checagem funcional cross-module, física e visual humana. RM-AUD19-01/02/03/10/13 e demais 22 IDs/aliases preservados, sem PASS_GLOBAL. 0258 BLOCKED_AUTHORIZATION; ORS PENDING_EXTERNAL_CREDENTIAL. Ver [REGISTRO 0300](REGISTROS/0300.md), [Browser](EVIDENCIAS/0300/browser-report.json) e [capturas](EVIDENCIAS/0300/capturas/). Não iniciar 0301.

---

# Estado histórico — Campanha 0299 (2026-10-23)

**PARTIAL; `PENDING_USER_APPROVAL` no Gate D.** Prévia Início v2 implementada em rota de query isolada, com sessão autenticada/MFA, RBAC e Company scope. 14 capturas nos 10 viewports, claro/escuro em celular; zero overflow/erros JS. Página `dashboard()` atual permanece padrão. `npm test` Restaurante e Browser E2E autenticado passaram no escopo descrito; fixture final `databaseCommitted=false`, cleanup COMPLETED e resíduos zero. Referência aprovada encontrada em Downloads. Divergências visuais registradas e aguardam avaliação humana. Nenhuma ocorrência global encerrada; RM-AUD19-13 recebe apenas PASS_SCOPE na POC, continua PARTIAL global. Não houve validação Android físico. Consulte [REGISTRO 0299](REGISTROS/0299.md), [capturas](EVIDENCIAS/0299/capturas/) e [comparação](EVIDENCIAS/0299/comparacao-visual.md).

---

# Estado vigente — Campanha 0298 (2026-10-23)

**PARTIAL; PASS_SCOPE** para Gate 1 estático, tokens de design, shell responsivo e Início no subset Browser autenticado. 20 viewport/tema, navegação em 390/768/1280, 18 categorias Ajustes abertas; zero overflow e zero JS exceptions. `npm test` Restaurante resultado descrito no REGISTRO 0298. Motoboy sem alterações. Settings/formulários, operações, visual de todas as telas, Gestão avançada como rota própria, integração cross-app, mapas reais e Android físico permanecem pendentes. Assets em 127.0.0.1:8083 iguais ao workspace por SHA-256; cache/dispositivo físico não provados. Fixture final `databaseCommitted=false`, cleanup COMPLETED, resíduos zero. RM-AUD19-01/02/10/13 e demais IDs/aliases mantêm estados globais históricos; nenhum PASS_GLOBAL. 0258 BLOCKED_AUTHORIZATION; ORS PENDING_EXTERNAL_CREDENTIAL. Ver [REGISTRO 0298](REGISTROS/0298.md), [matriz](EVIDENCIAS/0298/matriz-cobertura-interface.md), [capturas](EVIDENCIAS/0298/).

---

# Estado vigente — Campanha 0297 (2026-10-22)

**PARTIAL; PASS_SCOPE** para interface de corrida reorganizada, Gestão avançada visível como seção separada, edição pela UI com readback canônico após reload, preview/print Browser, QR assinado em Delivery elegível, dois fluxos de distribuição, e leitura Motoboy pós-reload. Encontrado e corrigido `deviceId` instável que criava uma segunda Order canônica após reload; regressão confirmou a mesma Order/Delivery avançando para revisão 2. Browser visual 360/390/768 claro/escuro sem overflow no escopo exercitado. Incidente real #1234/mismatch Company não reproduzido; concorrência/replay/falhas HTTP, QR expiração/negação, fluxos avançados internos, impressão física Android e versão servida permanecem pendentes. RM-AUD19-02/10, RM-AUD19-13, RM-AUD22-22, RM-AUD26-01/02 permanecem PARTIAL globalmente. Fixtures E2E COMPLETED, `databaseCommitted=false`, resíduos zero. `npm test` Restaurante passou após alteração final; Motoboy sem alteração. 0258 BLOCKED_AUTHORIZATION; ORS PENDING_EXTERNAL_CREDENTIAL. Ver [0297](REGISTROS/0297.md), [matriz](EVIDENCIAS/0297/matriz-funcional.md) e [capturas](EVIDENCIAS/0297/).

---

# Estado histórico — Campanha 0296 (2026-10-22)

**PARTIAL; PASS_SCOPE no subset E2E.** Order manual sintético foi criado pela UI, recebeu ACK/readback, persistiu após reload e abriu prévia correta. QR de Delivery `CREATED` explica a elegibilidade; cancelamento usa modal com motivo; cartões/filtros passaram Browser em 360/390/768 claro/escuro sem overflow. Identidade/cross-ID local e session-scoped foi corrigida; incidente real #1234 não foi reproduzido nem acessado. RM-AUD19-02/10 permanecem PARTIAL globais; RM-AUD19-03 cross-app pendente; RM-AUD22-22 continua PARTIAL em negativos/concorrência/replay; novos RM-AUD26-01/02 PARTIAL. Distribuição bem-sucedida não foi repetida, Motoboy não alterado e impressão física Android pendente. `npm test` Restaurante PASS; fixture final `8b57d073-e38f-48e7-9efc-98e5d7afabc1` em `rotamoto_e2e`: COMPLETED, `databaseCommitted=false`, cleanup COMPLETED, resíduos zero. Conteúdo principal publicado/verificado em `origin/main`, SHA `bf0795c6caee5fbe2ab27353d72e0cc8d18aca3d`; atualização final registra o SHA de fechamento no [REGISTRO 0296](REGISTROS/0296.md). 0258 `BLOCKED_AUTHORIZATION`; ORS `PENDING_EXTERNAL_CREDENTIAL`. Ver [REGISTROS/0296](REGISTROS/0296.md), [matriz](EVIDENCIAS/0296/matriz-funcional.md) e [capturas](EVIDENCIAS/0296/).

---

## Estado histórico — Campanha 0295 (2026-10-22)

0295 PARTIAL; PASS_SCOPE sequencial cross-app depois da correção `SYNC_PACKET_IDENTITY_MISMATCH` no Motoboy. Backup 404 foi atribuído ao harness sem handler; runtime reconhece a rota e retorna 503 `BACKUP_ADMIN_NOT_CONFIGURED`. User/Profile UI e negativos da distribuição permaneceram pendentes. Fixture rollback e resíduos zero. Ver [REGISTROS/0295](REGISTROS/0295.md).

---

## Estado histórico — Campanha 0294 (2026-10-22)

**PARTIAL; PASS_SCOPE**: Browser E2E/MFA confirmou autosave local + reload para Operação (perKm, taxa mínima, arredondamento), dez atalhos de Navegação, nome local de origem e preferências locais de Segurança; perfil sintético orders.read criado/readback na UI. Integrações listadas sem conectar; backup indisponível (GET 404) e sem escrita. RM-AUD19-02/10 PARTIAL global; RM-AUD19-18 PARTIAL com evidência limitada de perfil; RM-AUD19-03 cross-app pendente. npm test Restaurante passou. Fixtures rotamoto_e2e completaram rollback, databaseCommitted=false, resíduos zero. Motoboy não alterado. Ver REGISTRO 0294, matriz consolidada EVIDENCIAS/0294.

---

# Estado histórico — Campanha 0293 (2026-10-22)

**PARTIAL.** Tema Claro/Escuro/Automático, cor e idioma do Restaurante persistiram por navegação/reload; tema confirmado em nova aba autenticada. Correção de `updateSetting` impede render tardio que apagava confirmação de “Salvar aparência”. Relatórios, Eventos, um atalho, Impressão e origem sintética também passaram navegação/reload. Segurança administrativa bloqueada por card/permissão; Integrações, Backup, Equipe e campos restantes sem teste. `npm test` Restaurante passou. Fixture `12e967fd-8984-4131-922b-eb864f169f83`: rollback completo e resíduos zero. RM-AUD19-01 PASS_SCOPE Restaurante apenas; RM-AUD19-02/10 PARTIAL global; RM-AUD19-03 pendências cross-app; RM-AUD19-13 PASS_SCOPE limitado para toast Aparência acima da barra em 360/390/768 claro/escuro, permanecendo PARTIAL global. SHA remoto 0292 verificado: `07e387a1574b4057b1c6a12378c750ae6af326ec`. 0258 BLOCKED_AUTHORIZATION; ORS PENDING_EXTERNAL_CREDENTIAL. Ver [REGISTROS/0293](REGISTROS/0293.md). Não iniciar 0294.

---

## Estado histórico — Campanha 0292

0292 comprovou por Browser os campos Company (nome, telefone, fuso, endereço) e corrigiu feedback Company e projeção Logística com coordenadas null. Resultado parcial; demais formulários pendentes. Publicação confirmada em `origin/main`, SHA `07e387a1574b4057b1c6a12378c750ae6af326ec`. Ver [REGISTROS/0292](REGISTROS/0292.md) e [evidências](EVIDENCIAS/0292/).

---

# Estado histórico — Campanha 0291 (2026-10-22)

**PARTIAL.** Browser/CDP autenticado comprovou no subset de Configurações de Logística e Frota: salvamento UI, ACK/readback, persistência após reload, draft preservado em falha 503 e retry; negativos 400/401/403/409 e visual 360/390/768 claro/escuro sem overflow. Company foi gravada pelo helper API do fixture (não pelo formulário), e a projeção foi lida na UI logística; isso não comprova o botão Salvar Company. Nenhum defeito nos fluxos UI testados foi reproduzido; não houve alteração de código de app. Ainda não foram percorridos os demais formulários, fuso horário pela UI, nova sessão ou readback Motoboy. RM-AUD19-02/03/10 e aliases permanecem PARTIAL, sem PASS_GLOBAL. Fixture `7b51c964-7517-40fa-900c-22175dffaa3a` em `rotamoto_e2e`: `databaseCommitted=false`, cleanup COMPLETED, resíduos zero; readiness E2E restaurada. Pendências de distribuição 0289 preservadas; 0258 BLOCKED_AUTHORIZATION; ORS PENDING_EXTERNAL_CREDENTIAL. Ver [REGISTRO 0291](REGISTROS/0291.md) e [evidências](EVIDENCIAS/0291/). 0292 foi posteriormente executada; consultar REGISTROS/0292.md.

---

# Estado histórico — Campanha 0290 (2026-10-22)

**PARTIAL.** Corrigido o salvamento corporativo do fuso horário no Restaurante para usar `settingsVersion`/`expectedVersion`, rejeitar revisão obsoleta, validar ACK revisionado e exigir GET/readback do valor antes de limpar o rascunho e informar sucesso. Contrato compartilhado foi sincronizado nos dois apps; testes integrais Restaurante e Motoboy passaram. Foi criada matriz estática das seções de Configurações. A fixture PostgreSQL E2E confirmou PUT/ACK, GET/readback, stale 409, sync/pull e rollback em `rotamoto_e2e` (`databaseCommitted=false`, cleanup COMPLETED, resíduos zero). Não houve Browser autenticado, screenshots, teste de reload/segunda sessão, matriz negativa, matriz visual ou verificação cross-app nesta execução. Logo os gates globais continuam abertos: RM-AUD19-02/03/10 e aliases/pendências não foram encerrados. Baselines protegidas. 0258 `BLOCKED_AUTHORIZATION`; ORS `PENDING_EXTERNAL_CREDENTIAL`; Android físico pendente. Ver [REGISTRO 0290](REGISTROS/0290.md) e [evidências](EVIDENCIAS/0290/). Não iniciar 0291.

---

# Estado vigente — Campanha 0289 (2026-10-22)

**PARTIAL.** RM-AUD22-21: modal de corridas Restaurante corrigido e validado em Browser autenticado nos viewports 360/390/768, temas claro/escuro; status completo e footer visíveis sem overflow. RM-AUD22-22: os dois botões produziram Delivery `ASSIGNED` canônico, revisão 2, ACK/readback, toast de sucesso e IDs distintos; entrega atribuída deixou de ser elegível e o estado sem entregas/motoboys teve feedback explícito. Corrigida a projeção em memória do `syncState` após pull, filtragem de Orders elegíveis e leitura tenant-scoped de permissões do roster. `npm test` Restaurante passou. Sessão backend-issued com MFA verificada; fixture `a6619894-ff01-471f-9cb8-51d076800937`, Company `01a161e3-0f3c-7628-a91d-ec9072994a15`, `rotamoto_e2e`, `databaseCommitted=false`, cleanup COMPLETED, resíduos tenant-scoped zero. Falhas HTTP/sem permissão, clique duplo, concorrência simultânea, replay adicional e leitura Browser no Motoboy seguem pendentes. Não houve escrita oficial. Android físico não executado. RM-AUD19-01..19, aliases, RM-UI-ACCOUNT-TOPBAR, RM-D1-AUTH-RESUME e demais problemas cumulativos preservados; não houve fechamento global. 0258 BLOCKED_AUTHORIZATION; ORS PENDING_EXTERNAL_CREDENTIAL. Ver [REGISTRO 0289](REGISTROS/0289.md) e [evidências](EVIDENCIAS/0289/).

---

# Estado histórico — Campanha 0287 (2026-10-22)

**PARTIAL.** Motoboy autenticado por sessão backend-issued com MFA; sync/pull trouxe Company revisões 1→2, IndexedDB preservou a revisão válida após abort transacional e recuperou por retry/reload. Ajustes renderizou endereço com latitude/longitude `null`; snapshots foreign, stale e inválido não substituíram dados válidos. Browser visual passou 360/390/768 em claro/escuro, sem overflow; `npm test` Motoboy passou. Fixture `37575245-2242-44f4-bbae-e014d87dd014`, `rotamoto_e2e`, `databaseCommitted=false`, cleanup COMPLETED, resíduos tenant-scoped zero. Segunda sessão independente, demais falhas de IndexedDB/sync, duplicação e cross-tenant backend explícito permanecem pendentes; nenhum problema cumulativo global foi encerrado. Motoboy sem alteração de código. Android físico pendente; 0258 BLOCKED_AUTHORIZATION; ORS PENDING_EXTERNAL_CREDENTIAL. Ver [REGISTRO 0287](REGISTROS/0287.md) e [evidências](EVIDENCIAS/0287/).

---

# Estado vigente — Campanha 0286 (2026-10-22)

**PARTIAL.** Corrigida no Restaurante a corrida entre `saveSettings` e a persistência de estado de sincronização que podia impedir o PUT Company. Browser/CDP autenticado comprovou sessão sintética backend-issued com MFA, PUT de localização cujo ACK foi perdido, readback/reload que reconciliou endereço canônico na revisão 1, sem coordenadas inferidas; retry não duplicou PUT. Controle de clique duplo produziu um PUT e revisão 1→2. Regressões direcionadas e `npm test` integral Restaurante passaram. Motoboy/IndexedDB fault-injection, sync recovery, matriz de falhas restantes, concorrência simultânea, cross-tenant adicional e matriz visual não foram concluídos; não alterar estados cumulativos. Fixture `7ccbe576-2bf0-4129-bef0-4b3613e80300`, `databaseCommitted=false`, cleanup COMPLETED, resíduos zero. Causa exata do 401 de 0284 permanece aberta. RM-AUD19-02/03/10, RM-D1-SETTINGS-SAVE, RM-D1-LOCATION-CONSISTENCY e RM-D1-AUTH-RESUME continuam PARTIAL. 0258 BLOCKED_AUTHORIZATION; ORS PENDING_EXTERNAL_CREDENTIAL; Android físico pendente. Ver [REGISTRO 0286](REGISTROS/0286.md) e [evidência](EVIDENCIAS/0286/browser-readback-reload.json).

---

# Estado vigente — Campanha 0285 (2026-10-22)

**PARTIAL.** Browser/CDP autenticado com sessão HttpOnly emitida pelo backend E2E (endpoint de sessão 200, MFA verificada) reproduziu reload durante `PUT /api/admin/company/location` pendente. Antes, o rascunho em memória era substituído pela Company canônica; Restaurante agora persiste o estado pendente e reconcilia no GET: após reload o rascunho ficou no DOM e IndexedDB, Company backend continuou no valor anterior e nenhum sucesso foi mostrado. Regressões específicas e `npm test` Restaurante passaram; testes CDP de interação/lifecycle passaram. O 401 da 0284 não foi reproduzido pelo caminho autenticado desta execução; a hipótese de campos de credencial incompatíveis foi retificada (fixture os fornece), mas a etapa exata da falha original e login/MFA pela UI permanecem sem prova. Timeout/readback/ACK divergente, IndexedDB fault injection, concorrência, isolamento cross-tenant, matriz visual autenticada integral e Motoboy seguem pendentes. Fixture `01a16138-4138-7b5b-86d7-dd2bc6051f4a`, `rotamoto_e2e`, `databaseCommitted=false`, cleanup COMPLETED, zero resíduos tenant-scoped. Nenhuma escrita oficial. RM-AUD19-02/03/10, RM-D1-SETTINGS-SAVE, RM-D1-LOCATION-CONSISTENCY e RM-D1-AUTH-RESUME permanecem PARTIAL; IDs/aliases anteriores preservados. 0258 BLOCKED_AUTHORIZATION; ORS PENDING_EXTERNAL_CREDENTIAL; Android físico pendente. Ver [REGISTRO 0285](REGISTROS/0285.md) e [evidência](EVIDENCIAS/0285/browser-reload-pending.json).

---

# Estado histórico — Campanha 0284 (2026-10-22)

**PARTIAL.** Estabilizado o helper CDP no commit local Browser Tests `65e9f27256b9ad4b689c73a38b0da929050dee58`: avaliações assíncronas agora têm limite, diagnóstico de navegação acompanha `load` do frame principal e a sessão é distinguida por predicados observáveis. Testes unitários e Chromium headless real passaram, incluindo cleanup do perfil temporário. O cenário funcional 0284 não chegou à UI autenticada: a sessão retornou HTTP 401 durante a tentativa Browser, então reload pendente, falhas persistentes, IndexedDB/sync, concorrência simultânea, isolamento e regressão visual autenticada continuam não testados. Fixture `3d33e3c0-b8b3-4742-a723-a82076f54179` reconciliada, `databaseCommitted=false`, cleanup `COMPLETED`, zero resíduos tenant-scoped em `rotamoto_e2e`; nenhuma escrita oficial. Nenhuma alteração nos apps, `npm test` deles não foi executado. RM-AUD19-02/03/10, RM-D1-SETTINGS-SAVE e RM-D1-LOCATION-CONSISTENCY permanecem PARTIAL; demais IDs e aliases preservados. 0258 BLOCKED_AUTHORIZATION; ORS PENDING_EXTERNAL_CREDENTIAL; Android físico pendente. Ver [REGISTRO 0284](REGISTROS/0284.md) e [evidência](EVIDENCIAS/0284/cdp-runner-and-fixture.json).

---

# Estado histórico — Campanha 0283 (2026-10-21)

**PARTIAL.** `npm test` integral de Restaurante e Motoboy passou. E2E sintético autenticado em `rotamoto_e2e` comprovou stale revision (200/409 sem lost update), RBAC 401/403, rejeição de payload cross-tenant e rollback, `databaseCommitted=false`, resíduos tenant-scoped zero. Browser autenticado injetou 400/401/403/409/500/503 no PUT canônico de endereço; rascunhos e Company canônica permaneceram; conexão derrubada foi recuperada por nova tentativa com PUT 200 e GET/readback. Reload pendente, timeout/readback/ACK divergente, concorrência simultânea, falhas IndexedDB e matriz visual autenticada seguem sem prova. Nenhum defeito de aplicação foi confirmado sob execução concluída; sem alterações/commits de código. RM-AUD19-02/03/10, RM-D1-SETTINGS-SAVE e RM-D1-LOCATION-CONSISTENCY permanecem PARTIAL; demais IDs/aliases preservados. 0258 BLOCKED_AUTHORIZATION; ORS PENDING_EXTERNAL_CREDENTIAL; Android físico pendente. Ver [REGISTRO 0283](REGISTROS/0283.md) e [evidência sanitizada](EVIDENCIAS/0283/api-security-concurrency.json). Artefatos 0283 confirmados em `origin/main` no SHA `167ea5d85ac8963e4a648856ff3d5ff1a52247c8`; atualização desta confirmação segue sem reescrita de histórico.

---

# Estado histórico — Campanha 0282 (2026-10-21)

**PARTIAL.** Restaurante e Motoboy passaram `npm test`; regressões direcionadas confirmaram snapshot Company address-only, persistência/readback e apresentação em Ajustes Motoboy. Browser/CDP autenticado percorreu o formulário Empresa real: PUT canônico/ACK/GET e pull 200; o endereço foi renderizado antes/depois do reload e em segunda sessão MFA, com coordenadas desconhecidas. A matriz visual autenticada 360/390/768, claro/escuro foi capturada nos dois apps. A matriz HTTP/falhas/concorrência/tenant não foi executada. O runner CDP agora confirma clique confiável e aguarda `Page.loadEventFired` no reload. 18 manifests E2E: dois COMPLETED e 16 runner FAILED em tentativas anteriores; todos `databaseCommitted=false`, resíduos tenant-scoped zero. Correções no snapshot de sync Restaurante e no validador/render Motoboy; nenhum ownership alterado. IDs RM-AUD19-01..19, RM-UI-ACCOUNT-TOPBAR, RM-D1-AUTH-RESUME e aliases preservados; RM-AUD19-02/03/10, RM-D1-SETTINGS-SAVE e RM-D1-LOCATION-CONSISTENCY continuam PARTIAL. 0258 BLOCKED_AUTHORIZATION; ORS PENDING_EXTERNAL_CREDENTIAL; sem Android físico, banco oficial ou serviço externo. Evidências: [REGISTRO 0282](REGISTROS/0282.md), [EVIDÊNCIAS 0282](EVIDENCIAS/0282/). Histórico remoto confirmado em `origin/main`; SHA após publicação consta ao final do registro.

---

# Estado histórico — Campanha 0279 (2026-10-21)

**PARTIAL.** Corrigido no Restaurante o fluxo de gravação Company que podia reportar sucesso após PUT sem readback e podia reutilizar coordenadas antigas ao publicar novo endereço. Agora perfil/endereço com revisão exigem ACK e GET canônico antes de limpar rascunho/confirmar; a interface atualiza coordenadas apenas do readback e deixa valores ausentes como `null`. PostgreSQL E2E sintético confirmou gravação, GET e snapshot `/sync/pull` read-only ao Motoboy; rollback e resíduos tenant-scoped zero. `npm test` Restaurante passou. Chromium/CDP anônimo carregou os assets em 360/390/768 claro/escuro sem overflow, exceções ou erros; não havia identidade sintética autorizada para o Browser autenticado dos formulários. Nenhum código Motoboy foi alterado; não houve teste físico Android, escrita no banco oficial ou chamada ORS. RM-AUD19-02/03/10, RM-D1-SETTINGS-SAVE e RM-D1-LOCATION-CONSISTENCY seguem PARTIAL; os demais 16 RM-AUD19 e RM-UI-ACCOUNT-TOPBAR permanecem sem reclassificação. 0258 BLOCKED_AUTHORIZATION; ORS PENDING_EXTERNAL_CREDENTIAL; 0280 não iniciada. Ver [REGISTROS/0279.md](REGISTROS/0279.md) e [evidência Browser](EVIDENCIAS/0279/browser-anonymous-smoke.json).

Commit local Restaurante `2d4ee95e977fb255a003045643bad74bccb035de`; Motoboy sem alteração/commit; Browser Tests permanece intocado. O histórico e as evidências foram publicados inicialmente em `origin/main` no commit `fc6dac7e19ee330ee4e161b13c6376a50fdac8d7`; a atualização documental final segue neste commit.

---

## Estado histórico — Campanha 0278 (2026-10-21)

**PARTIAL.** Restaurante recebeu abstração de provider de roteamento compatível com OSRM e adaptador ORS Directions v2 GeoJSON, com segredo apenas em configuração backend, timeout, validação, deduplicação/cache e limite local. Testes determinísticos do contrato, falhas, segurança da chave e compatibilidade OSRM, configuração e `npm test` Restaurante passaram. Não havia chave ORS; nenhuma chamada externa, fixture DB ou teste Browser dos mapas ocorreu. Portanto geometria real, endpoint canônico com ORS, mapas Restaurante/Motoboy e atualizações operacionais continuam BLOCKED_CREDENTIAL. ORS não lista perfil de motocicleta; driving-car não é declarado equivalente. Duração viária continua separada de ETA e fora do payload. Motoboy e Browser Tests não foram alterados; nenhum banco ou serviço foi tocado. 0258 continua BLOCKED_AUTHORIZATION; RM-AUD19-01..19 e RM-UI-ACCOUNT-TOPBAR preservados; Chrome Android físico PENDING_OWNER. Ver [REGISTROS/0278.md](REGISTROS/0278.md).

## Estado vigente — Campanha 0277 (2026-10-21)

**BLOCKED.** Diagnóstico sem alterações: Termux 0.118.3 em Android 13 ARM64 (aarch64), 7,61 GB RAM total / 2,74 GB disponível no instante da leitura, 8 CPUs visíveis e ~114,4 GiB livres. Não há binários ou pacote OSRM no catálogo Termux. Toolchain C++20/CMake/Ninja está presente; Boost/TBB não estão instalados, e a documentação upstream usa vcpkg/build de dependências sem confirmar suporte Termux/Bionic. Nenhum pacote/dado foi baixado, nada foi compilado e nenhum serviço foi tocado. O adaptador e a injeção E2E já existem, mas geometria real e renderização nos dois apps permanecem sem validação. A compilação nativa requer autorização e ensaio isolado limitado, ou um host Linux ARM64 compatível; o extrato OSM custom central de São Paulo precisa de estimativa/checksum antes do download. Duração não é parte do resultado atual do adaptador e os testes proíbem confundi-la com ETA; é necessária definição contratual de métrica separada. 0258 continua BLOCKED_AUTHORIZATION; RM-AUD19-01..19 e RM-UI-ACCOUNT-TOPBAR preservados. Nenhuma campanha posterior iniciada. Ver [REGISTROS/0277.md](REGISTROS/0277.md).

Commits de aplicação/teste inalterados: Restaurante `4a171c293b9957842f5b48c51cf8a03e425e219e1`, Motoboy `e17ac0c48cf3b4e0cecb2c3773d26dc92d38f8972`, Browser Tests `37edafd6f0b249b1ed72f30769b152a6d34c7b6c`. Somente documentação do histórico foi alterada nesta campanha.

---

## Estado histórico — Campanha 0276 (2026-10-21)

**PARTIAL.** Corrigida a corrida de sessão no carregamento da geometria Restaurante e a apresentação potencial de geometria canônica antiga no Motoboy quando a sequência ativa diverge. Nos dois mapas, Browser/CDP autenticado com seis stops canônicos confirmou estado indisponível/retry e zero polylines sem resposta de rota conhecida. O endpoint real da fixture respondeu `ROUTE_GEOMETRY_PROVIDER_NOT_CONFIGURED`; Company não tinha coordenadas e respondeu `ROUTE_ORIGIN_UNKNOWN`; origem custom e retorno ligado/desligado tiveram ACK/readback. Edição/ativação de provider passou reload e revisão obsoleta 409; limpeza do perfil econômico passou confirmação/readback/reload, política preservada e histórico inalterado. `npm test` dos dois apps, logística/cartografia e Browser/CDP (360/390/768, claro/escuro) passaram; sem overflow, exceções JS ou HTTP 5xx inesperados. Fixture `rotamoto_e2e` `45bb1655-181c-4c3f-af10-8012748ec291`, `databaseCommitted=false`, cleanup COMPLETED, resíduos zero; runit API E2E restaurado e readiness 200. OSRM ausente impede geometria real; atualizar polyline após evento/reordenação não foi comprovado e exige Route canônica atualizada sob ownership do Restaurante. RM-AUD19-02/03/10, RM-D1-SETTINGS-SAVE e RM-D1-LOCATION-CONSISTENCY permanecem PARTIAL; outros 16 itens preservados. Android físico PENDING_OWNER; 0258 BLOCKED_AUTHORIZATION; 0277 não iniciada. Evidências: [REGISTROS/0276.md](REGISTROS/0276.md), [EVIDENCIAS/0276](EVIDENCIAS/0276/).

Commits locais: Restaurante `4a171c293b9957842f5b48c51cf8a03e425e219e1`; Motoboy `e17ac0c48cf3b4e0cecb2c3773d26dc92d38f8972`; Browser Tests `37edafd6f0b249b1ed72f30769b152a6d34c7b6c`. Push previsto exclusivamente do repositório histórico; os três aplicativos/testes não serão publicados.

---

## Estado histórico — Campanha 0275 (2026-10-21)

**PARTIAL.** Reproduzido e corrigido no Restaurante o falso sucesso/perda de rascunho quando o PUT de Logística/Frota era aceito mas o GET de readback falhava. Route e perfil econômico passaram Browser/CDP autenticado com handlers reais, ACK/readback, retry, persistência após reload, 400/401/403/409 e ausência de overflow em 360/390/768 px e claro/escuro. O comparador operacional usou a política/custo canônicos. A geometria de Route não pôde ser calculada porque a fixture não tinha snapshots elegíveis de coordenadas; providers e outras configurações não foram editados. `npm test` Restaurante passou; fixture `rotamoto_e2e` `databaseCommitted=false`, cleanup COMPLETED e resíduos tenant-scoped zero; API E2E/readiness restaurados. Evidências em [REGISTROS/0275.md](REGISTROS/0275.md) e [EVIDENCIAS/0275](EVIDENCIAS/0275/). RM-AUD19-02/03/10, RM-D1-SETTINGS-SAVE e RM-D1-LOCATION-CONSISTENCY continuam PARTIAL; demais 16 RM-AUD19 preservados. `RM-UI-ACCOUNT-TOPBAR` PASS_SCOPE e conclusão autoNext 0274 preservadas. Chrome Android físico PENDING_OWNER; 0258 BLOCKED_AUTHORIZATION; 0276 não iniciada.

Commits locais: Restaurante `a0acaee16618de6df0b1b7f5810c4d9a538e1948`; Browser Tests `c74835db03cb6fac3e4273a3a6d5d34b9463fe4d`. O registro e as evidências foram publicados em `origin/main` no commit `9cc1e09a8ce8728ec36dbb5c5c35292ffd85af40`; a confirmação final consta no histórico.

---

## Registro da campanha 0274 (2026-10-21)

**PASS_SCOPE.** Corrigido o lifecycle do runner E2E que encerrava a API de fixture antes de o Chromium parar; o nginx havia mostrado conexão recusada ao upstream 8787. O JSON da 0272 registra 502 em `/api/sync/pull` (a narrativa citava installations). O endpoint real de instalação respondeu 200; o runner agora aguarda bootstrap/readback e fecha Browser antes do rollback. Browser/CDP autenticado comprovou autoNext ligado (foco avança após ACK), desligado (foco aguarda “Ver próxima entrega”), fim da rota e falha de armazenamento sem avanço/perda, com retry/readback. `npm test` Motoboy passou; seis combinações 360/390/768 × claro/escuro, zero overflow/JS/5xx. Fixture `rotamoto_e2e` `databaseCommitted=false`, cleanup COMPLETED, resíduos zero; API E2E/PostgreSQL prontos ao final. Nenhum código de aplicação foi alterado. Evidências em [REGISTROS/0274.md](REGISTROS/0274.md) e [EVIDENCIAS/0274](EVIDENCIAS/0274/). RM-AUD19-01..19 preservados; 02/10 e RM-D1-SETTINGS-SAVE seguem PARTIAL; RM-UI-ACCOUNT-TOPBAR segue PASS_SCOPE. Chrome Android físico PENDING_OWNER; 0258 BLOCKED_AUTHORIZATION; 0275 não iniciada.

---

## Estado vigente — Campanha 0273 (2026-10-21)

**PASS_SCOPE.** Corrigido o botão Conta do Restaurante: o trigger não carregava o marcador exigido pelo listener delegado e, autenticado, abria um painel cujo resumo já pertence à página dedicada. Agora abre Ajustes → Conta e segurança, preserva retorno aos cards e foca o título. Browser/CDP autenticado reproduziu o defeito sem marcador e passou com o patch: toque em 360/390, clique em 768/1024/1440, claro/escuro, retorno, reload, teclado e foco; zero exceções JS/HTTP 5xx. `node tests/test-identity-ui.js`, verificações de sintaxe e `npm test` Restaurante passaram. Fixture transacional revertida; API E2E e PostgreSQL `ready`; perfil Chromium removido. Commit Restaurante `0eae7372c372737ee9e0d27f8d5af2041edcc895`, local e sem push. Chrome Android físico permanece PENDING_OWNER. RM-AUD19-01..19 preservados; RM-AUD19-02/10 e RM-D1-SETTINGS-SAVE continuam PARTIAL. A limitação operacional `autoNext`/502 de 0272 foi resolvida no escopo E2E pela 0274; estados gerais do inventário não foram ampliados. 0258 BLOCKED_AUTHORIZATION; à época da publicação de 0273, 0274 ainda não iniciada. Registro e capturas: [REGISTROS/0273.md](REGISTROS/0273.md), [EVIDENCIAS/0273](EVIDENCIAS/0273/).

---

## Registro histórico — Campanha 0272 (2026-10-21)

**PARTIAL.** Motoboy: corrigidos o provedor da preferência de navegação no foco da rota, a aplicação de `autoNext` e reavaliação de alertas após foreground. Teste focado e `npm test` passaram. Browser/CDP autenticado comprovou provedor salvo/readback/aplicado, alerta, mapa sem GPS e 360/390/768 claro/escuro, sem overflow/JS/5xx no lote aprovado. Um Browser de operação com entregas sintéticas recebeu 502 de `/api/sync/installations/motoboy`; não foi usado mock para declarar auto-next validado em operação. `RM-AUD19-02/10` e `RM-D1-SETTINGS-SAVE` continuam PARTIAL. `RM-UI-ACCOUNT-TOPBAR` está P1 OPEN para 0273 e não foi tocado. API E2E `/health/ready` e PostgreSQL prontos após restauração; Chrome Android físico PENDING_OWNER; 0258 BLOCKED_AUTHORIZATION. Commits locais Motoboy `ef91ceeb32f9d8361445b03c176d87987f2602da` e `e0386b1b502fe9b23d86b6516f9ff4e57590c858`. Ver [REGISTRO 0272](REGISTROS/0272.md) e [evidência](EVIDENCIAS/0272/motoboy-navigation-map-alerts.json). 0273 não iniciada.

---

## Estado vigente — Campanha 0271 (2026-10-21)

**PARTIAL.** No Motoboy foram corrigidos três caminhos de persistência: tema/aparência, autosave de taxa e meta diária do Driver. Browser/CDP autenticado injetou falhas de IndexedDB, confirmou preservação do rascunho inclusive após rerender, não gravação durante a falha, retry/readback local, aviso de saída pendente e liberação após salvar; seis combinações 360/390/768 × claro/escuro, sem overflow, exceção JS ou HTTP 5xx. `npm test` integral e testes focados do Motoboy passaram. Commit local Motoboy `94b709e5d5157307b3f7615538ff3ff63de08059`; nenhum push do aplicativo. A matriz de todas as configurações não foi concluída: RM-AUD19-02/10 e `RM-D1-SETTINGS-SAVE` permanecem PARTIAL; demais 19 IDs e pendências preservados. API E2E voltou a run e `/health/ready` ready. Browser/CDP não é Chrome Android físico; validação física permanece PENDING_OWNER. 0258 segue BLOCKED_AUTHORIZATION; 0272 não iniciada. Ver [REGISTROS/0271.md](REGISTROS/0271.md) e [evidência](EVIDENCIAS/0271/motoboy-settings-recovery.json).

---

## Estado vigente — Campanha 0270 (2026-10-21)

**PARTIAL.** Uma falha reproduzível foi corrigida em `app.js` do Restaurante: conflito de revisão não descarta mais a escolha pendente de agrupamento de rotas; sucesso só aparece após ACK, GET readback canônico e gravação local. Browser/CDP autenticado em 390px provou 33 caminhos (31 settings locais, Company location e routeGrouping), com erros Company 401/403/400/409 e falha offline sem falso sucesso. Nove fixtures `rotamoto_e2e` concluíram com `databaseCommitted=false` e contagens residuais zero; serviço E2E e readiness restaurados. Logística recebeu somente GETs; Motoboy teve `npm test`, mas não Browser de escrita/reload. Matriz integral, cinco viewports/dois temas e Chrome Android físico permanecem pendentes. `npm test` de ambos passou, incluindo o teste de backup OpenSSL/ASN1 (a causa histórica ainda não é conhecida). RM-AUD19-02/10 e `RM-D1-SETTINGS-SAVE` permanecem PARTIAL; demais 17 problemas preservados. 0258 continua BLOCKED_AUTHORIZATION; 0271 não iniciada. Detalhes e matriz em [REGISTROS/0270.md](REGISTROS/0270.md) e [evidências](EVIDENCIAS/0270/).

## Atualização da campanha 0269 (2026-10-21)

**PARTIAL.** Revalidação prioritária sem alterações de aplicação: `npm test` passou no Restaurante e Motoboy. Browser/CDP autenticado transacional passou Company save com ACK/readback, DOM Empresa/Logística, separação da origem customizada, reload/segunda sessão e negação de acesso (400/403), em 360/390/768/1024/1440 e claro/escuro, sem overflow, exceção JS ou 5xx inesperado. Nenhum defeito novo reproduzível justificou patch; suíte e subset não fecham a matriz completa. Os 19 `RM-AUD19` permanecem com estado vigente anterior; RM-AUD19-02/03/10 seguem PARTIAL, 11 BLOCKED_PERMISSION_MODEL, 18 BLOCKED_BY_CAPABILITY e validação física segue PENDING_OWNER. Fixture transacional COMPLETED com `databaseCommitted=false`, contagens tenant-scoped zero; runit API E2E/PostgreSQL readied. Histórico de fixtures RETAINED da 0266 e ASN1/OpenSSL da 0264 preservado. 0258 permanece BLOCKED_AUTHORIZATION. Não iniciar 0270. Detalhes: [REGISTROS/0269.md](REGISTROS/0269.md), [evidência Browser](EVIDENCIAS/0269/company-browser.json).

---

## Estado vigente — Campanha 0268 (2026-10-21)

**PARTIAL.** Checklists sanitizados publicados: [Android físico](CHECKLISTS/CHECKLIST_ANDROID_0268.md) (24 cenários) e [DR](CHECKLISTS/CHECKLIST_DR_0268.md). `adb devices` não listou aparelho; nenhum teste físico foi executado ou marcado PASS_PHYSICAL. `npm test`: Motoboy **PASS**, Restaurante **PASS** (exit 0; detalhes em [REGISTRO 0268](REGISTROS/0268.md)). GET readiness observou E2E 8787/PostgreSQL prontos e API 8788 HTTP 200; nenhum serviço foi reiniciado. Evidência 0256-E de restore é apenas sintética/descartável; offsite, custódia, host independente e RPO/RTO seguem sem prova. `BACKUP_ADMIN_NOT_CONFIGURED` não foi alterado. RM-AUD19-01..19 mantêm seus estados prévios; 0258 segue BLOCKED_AUTHORIZATION. Nenhuma campanha posterior foi iniciada.

---

## Registro histórico vigente — Campanha 0267 (2026-10-21)

**PARTIAL.** Corrigida a regressão em que o relatório reduzia uma Order a uma Delivery e podia omitir devoluções/reentregas ou duplicar snapshot com aliases local/canônico. A camada de analytics agora separa pedidos/valores comerciais de operações Delivery, preserva a Order única em filtros/CSV, deduplica IDs aliases e não infere taxa ou Earning a partir de RETURN. `npm test` completo passou no Restaurante e no Motoboy; analytics e testes PostgreSQL territorial/logística com rollback passaram. Browser/CDP autenticado usou fixture sintética em `rotamoto_e2e`, cobriu dados/vazio, filtros, CSV, 360/390/768/1024/1440 em claro/escuro (36 capturas), zero overflow horizontal do documento e zero exceção JS; endpoints respondem 200, métrica inválida 400 e requisição sem sessão 401. Serviço E2E restaurado e `/health/ready` respondeu ready. O dataset Orders/Earnings do relatório foi semeado somente no IndexedDB de teste: relatório sinaliza snapshot local com sync não confirmado; não houve prova de readback canônico para dados de Orders/finanças, 403/409 ou tenant cruzado específico de relatórios. A ocorrência OpenSSL/ASN1 reportada em 0264 não reproduziu e o teste permaneceu habilitado. 19 RM-AUD19 e demais pendências permanecem; validação Chrome Android física continua PENDING_OWNER. 0258 segue BLOCKED_AUTHORIZATION; 0268 não iniciada. Evidências: [REGISTRO 0267](REGISTROS/0267.md), [sumário e capturas](EVIDENCIAS/0267-reports/).

---

## Estado vigente — Campanha 0266 (2026-10-21)

**PARTIAL.** Os adapters, workers, protocolos, controles de tenant e processamento local de iFood, 99Food e Keeta foram auditados; `npm test` integral dos dois apps, suites unitárias/PostgreSQL focadas e Browser/CDP autenticado sintético passaram no escopo descrito em [REGISTROS/0266.md](REGISTROS/0266.md). Os três provedores continuam sem conexão confirmada, `SANDBOX_TESTED=false` e sem autorização de produção. Os checklists apontam dependências individuais de onboarding, app/loja de teste, credenciais e confirmação de protocolo. Browser cobriu 20 combinações de viewport/tema, sem segredo no DOM, overflow, exceção JS ou 5xx inesperado; fixture transacional revertida e readiness local restaurada. Quatro testes PostgreSQL deixaram manifestos históricos `RETAINED`; apenas as linhas exatas desta execução foram limpas depois e lidas como zero — não houve rollback automático desses runners. O conflito histórico 0152/99Food foi preservado e reconciliado no registro: runtime atual possui suporte local, enquanto as afirmações 0152 permanecem fotografia daquele estado. Sem APIs comerciais, Chrome Android físico ou escrita no banco oficial. `RM-AUD19-01..19`, persistência, jornada comercial e ASN1 histórico permanecem abertos. 0258 continua `BLOCKED_AUTHORIZATION`; 0267 não iniciada. Evidência Browser: [manifesto sanitizado](EVIDENCIAS/0266-browser.json).

---

## Estado vigente — Campanha 0265 (2026-10-20)

**PARTIAL.** O catálogo de integrações mantém separados adaptador, autorização, conexão confirmada, sandbox e produção. E2E autenticado em fixture transacional `rotamoto_e2e` confirmou iFood/99Food/Keeta sem conexão confirmada, isolamento das páginas, clareza de origem versus executor, Laboratório 99Food sem `}` isolado e simulação sem escrita no IndexedDB. Integrações e Laboratório passaram 20 combinações (cinco larguras × dois temas × duas telas), sem overflow, exceções JS, console errors ou HTTP 5xx; nenhum POST comercial foi enviado. Corrigimos na origem a apresentação de operação/código técnico de erro de pedido marketplace, com rótulos em português, mensagem compreensível e código recolhido. `npm test` dos dois apps passou; o erro OpenSSL/ASN1 reportado em 0264 não se reproduziu, sem causa raiz histórica comprovada.

`RM-0265-PROVIDER-UI` permanece PARTIAL por ausência de conta/sandbox comercial, cenários de erro de pedidos no Browser e confirmação real dos lifecycles externos. RM-AUD19-06 e 09 têm `PASS_SCOPE` nas superfícies específicas testadas; RM-AUD19-17 continua `PARTIAL_EXTERNAL`. RM-AUD19-02/10/15 e os demais estados não foram encerrados; todos os 19 IDs e pendências históricas permanecem. 0258 segue `BLOCKED_AUTHORIZATION`; 0266 foi executada parcialmente e depende de onboarding/credenciais/autorização externos. Fixture revertida e resíduos verificados pelo lifecycle; Chromium/listener encerrados. Readiness final: APIs 8787/8788 `ready` com PostgreSQL `ready`; frontends E2E 8083/8084 responderam HTTP 200. Nenhum Chrome Android físico. Ver [REGISTRO 0265](REGISTROS/0265.md), [inventário](INVENTARIO_UNICO_PROBLEMAS.md), [backlog](BACKLOG_MESTRE.md) e [ordem](ORDEM_EXECUCAO_CAMPANHAS.md).

---

## Estado vigente — Campanha 0264 (2026-10-20)

**PARTIAL.** A implementação de domínio já representa devolução após coleta como nova Delivery RETURN ligada à original, sem nova Order/Earning; Route conserva a sequência canônica e remove só a parada de devolução após receipt. Não foi necessário alterar código de produção. Um runner E2E atual foi adicionado para corrigir a expectativa legada de Driver `OFFLINE` (estado administrativo) versus OperationalAvailability `online/offline`, e aguardar sync `ready` antes de operar.

Browser/CDP autenticado em `rotamoto_e2e` passou cadastro/elegibilidade, confirmação do restaurante, auto-dispatch opt-in, ACK/replay, tenant isolation e 20 combinações (360/390/768/1024/1440 × claro/escuro × Restaurante/Motoboy). Browser também passou origem iFood com executor de frota própria, cancelamento pós-coleta, retry após 503, RETURN no fim de uma rota com duas paradas e handover. PostgreSQL transacional confirmou receipt autorizado/idempotente, conflito, preservação das outras paradas, 401/403/404 e ausência de duplicação. `npm run test:logistics`, `npm run test:sync`, PostgreSQL Logística e domínio/sync passaram; Motoboy `npm test` passou.

`npm test` Restaurante **falhou** no `tests/test-backup-storage-providers.js`: OpenSSL rejeitou o certificado sintético (`asn1 encoding routines::illegal padding`); após a exceção o processo permaneceu aberto e foi interrompido. É regressão de teste backup fora do escopo 0264, deve ser revalidada em 0256-E/F. A jornada Browser integral de aceite/coleta/entrega/proof/receipt e concorrência simultânea real ainda não estão comprovadas; receipt passou somente no PostgreSQL transacional. Fixtures foram revertidas. Runit manteve API E2E 8787, oficial 8788, nginx e PostgreSQL; frontends 8083/8084 e as duas readiness APIs retornaram 200. Nenhuma escrita em banco oficial, alteração de MFA/privilégios ou integração externa. 0258 permanece `BLOCKED_AUTHORIZATION`; RM-0264-OPS-FLOW continua PARTIAL; RM-AUD19-01..19 preservados. Nenhum Chrome Android físico; 0265 não iniciada. Ver [REGISTROS/0264.md](REGISTROS/0264.md), [inventário](INVENTARIO_UNICO_PROBLEMAS.md), [backlog](BACKLOG_MESTRE.md) e [ordem](ORDEM_EXECUCAO_CAMPANHAS.md).

---

## Estado vigente — Campanha 0263 (2026-10-20)

**PARTIAL.** O runit mantém nginx, PostgreSQL, API oficial (8788) e API E2E (8787) separados; frontends oficiais 8081/8082 e E2E 8083/8084 roteiam para as APIs correspondentes. As duas APIs e proxies dos frontends responderam readiness com PostgreSQL pronto. Browser/CDP anônimo contra os frontends E2E cobriu 20 combinações de viewport/tema: raiz operacional oculta/inert, login exibido, sem overflow, exceções JS ou HTTP 5xx. A emulação de rede offline no browser falhou sem falso sucesso e recuperou HTTP 200/ready. Reinício controlado afetou somente `rotamoto-api-e2e`; PID 17084 foi substituído por 10999 e readiness voltou, sem intervenção em API oficial/nginx/PostgreSQL.

`npm test` dos dois aplicativos, `npm run test:sync` do Restaurante, `test-identity-http-postgres.js` e `test-domain-sync-postgres.js` passaram. Os testes PostgreSQL de identidade e domínio usaram `rotamoto_e2e`, dados sintéticos e rollback. A tentativa agregada `test:postgres` sem `NODE_ENV=test` foi recusada antes de conexão; o guard também exige banco descartável para os casos DOWN/cleanup, indisponível nesta execução, e não foi contornado. A validação Browser autenticada contra o processo E2E permanente ficou BLOCKED: não há identidade sintética autorizada para esse processo sem fixture persistente. Autenticação positiva, revogação e expiração foram cobertas pelos testes transacionais de API, não por Browser no runtime permanente. Não foi identificada causa de aplicação/runtime que justificasse patch; nenhuma configuração operacional foi alterada.

RM-0263-RUNTIME-RELEASE e os aliases RUNIT permanecem PARTIAL. RM-AUD19-07/12, todos RM-AUD19-01..19, lacunas 0261/0262 e histórico anterior seguem preservados. CDP não comprova Chrome Android físico; esse gate permanece PENDING_OWNER. 0258 segue BLOCKED_AUTHORIZATION e 0264 não foi iniciada. Ver [REGISTRO 0263](REGISTROS/0263.md), [inventário](INVENTARIO_UNICO_PROBLEMAS.md), [backlog](BACKLOG_MESTRE.md) e [ordem](ORDEM_EXECUCAO_CAMPANHAS.md).

---

## Estado vigente — Campanha 0262 (2026-10-20)

**PARTIAL.** Corrigida a ausência de reconciliação ao retomar o app: Restaurante e Motoboy revalidam sessão e agendam sync após visibilitychange visível, pageshow e online, com limite contra eventos repetidos. Browser/CDP autenticado comprovou Company do Restaurante em /sync/pull, cache IndexedDB por tenant, revisão 3→4 após atualização canônica, atualização do DOM do Motoboy em pageshow e edição Company desabilitada. 20 verificações em cinco larguras e dois temas, três fluxos, três negações, sem erros JS/HTTP 5xx. npm test dos dois apps e teste PostgreSQL de domínio/sync passaram. Manifesto da fixture COMPLETED, databaseCommitted=false e tenant com resíduos zero; runit restaurado e readiness 200.

Offline durante envio, ACK perdido no Browser, conflito concorrente em conexões independentes, tombstone concorrente e reprise autenticada completa continuam PARTIAL. A suíte integral de migrations/rollback ficou BLOCKED pelo guard que requer banco descartável; não foi contornado. RM-0253-CROSS-TAB-SYNC, RM-0252-CROSS-TAB-SYNC, RM-0251-SYNC-STATUS, RM-0250/0247-SYNC-ACK e RM-AUD19-02/03/10 permanecem PARTIAL; todos os 19 IDs Android e pendências históricas permanecem. CDP não valida Chrome Android físico; 0258 segue BLOCKED_AUTHORIZATION. 0263 não foi iniciada. Ver [REGISTRO 0262](REGISTROS/0262.md), [inventário](INVENTARIO_UNICO_PROBLEMAS.md), [backlog](BACKLOG_MESTRE.md) e [ordem](ORDEM_EXECUCAO_CAMPANHAS.md).

---

## Estado vigente — Campanha 0261 (2026-10-20)

**PARTIAL.** A auditoria encontrou que a hidratação Company atualizava o endereço e estado, mas não atualizava coordenadas exibidas e o mapa já montado. Corrigido em `app.js`: os readouts da página Empresa e o marcador/mapa agora seguem a leitura canônica sem substituir rascunho de endereço; publicação de coordenadas exige ACK e GET readback com mesmos endereço, latitude, longitude, provenance `operator_confirmed` e versão.

Browser E2E autenticado em Chromium/CDP: Company Profile salvo via UI e confirmado por API; localização sintética Company, igualdade dos valores DOM Empresa/Logística, origem personalizada independente, reload e segunda sessão; 400 por latitude inválida e seleção de tenant pelo cliente, 409 por versão obsoleta e 403 por perfil limitado. 10 checagens de viewport/tema sem overflow, zero erros JS/HTTP 5xx. `npm test` passou nos dois apps. Manifesto `f8621e7b-cfc6-40d2-8945-581f03f4d54a` COMPLETED, `databaseCommitted=false`, tenant residual zero; runit restaurado e `/health/ready` HTTP 200.

**Limites:** o clique/confirmar do mapa passou com coordenadas sintéticas e readback canônico; a gravação Company foi exercitada sob sessão autenticada na fixture. A suíte não repetiu todos os campos D3–D6, falhas de rede/retry/drafts, nem leitura `/sync/pull` no Motoboy. Portanto `RM-D1-LOCATION-CONSISTENCY`, `RM-0252-COMPANY-PERSIST`, aliases 0250/0247 e RM-AUD19-02/03/10 permanecem PARTIAL. Os outros RM-AUD19-01..19 e pendências históricas seguem preservados. Não houve alteração oficial, identidade real, MFA, role, GRANT, RLS, credencial ou integração comercial. Chrome Android físico permanece PENDING_OWNER; CDP não é validação física. 0258 continua BLOCKED_AUTHORIZATION. 0262 não foi iniciada. Ver [REGISTRO 0261](REGISTROS/0261.md), [inventário](INVENTARIO_UNICO_PROBLEMAS.md), [backlog](BACKLOG_MESTRE.md) e [ordem](ORDEM_EXECUCAO_CAMPANHAS.md).

---

## Estado vigente — Campanha 0260 (2026-10-20)

**PARTIAL.** `npm test` passou nos dois aplicativos; `test:identity-http` e `test-domain-sync-postgres.js` passaram com fixtures sintéticas em `rotamoto_e2e`, e Browser/CDP autenticado completou 12 fluxos, 36 verificações de viewport e quatro negações esperadas, sem erros JS/HTTP 5xx. O Browser verificou edição de nome/telefone/email de contato do Driver, ACK/readback canônico, distinção de situação administrativa e disponibilidade, reload local, criação/edição de perfil, convite/aceite, vínculo explícito same-tenant, unlink e restrição de funcionário. PostgreSQL comprovou edição de role/situação da membership, sessão revogada, login bloqueado durante suspensão, reativação, conflito por revisão antiga e negação de vínculo cross-tenant/edição sem `sync.push`. Runtime E2E foi restaurado e readiness respondeu 200.

Não há endpoint para alterar nome/email canônicos de User; operação não foi inventada. `accept-authenticated` para identidade existente em empresa adicional passou de forma sequencial e reutilizou o mesmo User. Disputas concorrentes verdadeiras e reenvio/revogação pela UI não foram cobertos. Portanto RM-AUD19-18/19 e `RM-0256C-TEAM-RBAC`, `RM-0256C-DRIVER-LINK-UI`, `RM-0259-IDENTITY-INVITE-LIFECYCLE` ficam PARTIAL. 0258 permanece `BLOCKED_AUTHORIZATION`; 0261–0268 mantidas; nenhuma próxima campanha iniciada. Nenhum banco oficial, identidade real, MFA, credencial ou privilégio persistente foi alterado. Chrome Android físico permanece `PENDING_OWNER`. Ver [REGISTRO 0260](REGISTROS/0260.md), [inventário](INVENTARIO_UNICO_PROBLEMAS.md) e [ordem](ORDEM_EXECUCAO_CAMPANHAS.md).

---

## Estado vigente — Campanha 0259 (2026-10-20)

**PARTIAL.** A suíte HTTP/PostgreSQL cobriu login/sessão sintéticos, MFA/CSRF/RBAC, recuperação genérica, convite, reenvio com rotação, token vencido/revogado, aceite, conflito para membership ativa e negação de funcionário limitado. Browser/CDP passou 11 fluxos em 36 verificações de viewport nos dois apps, cinco larguras e temas claro/escuro: convite via sink local, aceite e login, 403 sem Driver, vínculo explícito same-tenant, acesso autorizado, unlink com 403 imediato e regressão de páginas de equipe. Zero exceções JS/5xx inesperadas.

Manifesto `f02caef8-4df0-4175-af7d-9d28fc5776bc`: `COMPLETED`, `databaseCommitted=false`, resíduos tenant zero; runit restaurado e readiness HTTP 200. Limites: concorrência, identidade existente em outra empresa, link cross-tenant/Driver inativo, ações de reenvio/revogação pelo Browser e SMTP real seguem sem prova completa; esses critérios continuam na 0260. RM-AUD19-18/19 permanecem abertos e não foram confundidos com convite/vínculo. RM-AUD19-01…19 e pendências históricas permanecem. **0258 segue BLOCKED_AUTHORIZATION**. Chrome Android físico permanece PENDING_OWNER. Ver [REGISTRO 0259](REGISTROS/0259.md), [inventário](INVENTARIO_UNICO_PROBLEMAS.md), [backlog](BACKLOG_MESTRE.md) e [ordem](ORDEM_EXECUCAO_CAMPANHAS.md).

---

## Registro histórico — Campanha 0257 (2026-10-20)

**PARTIAL — administração global separada e negativa tenant comprovadas; painel global positivo e auditoria runtime seguem incompletos.** `npm test` Restaurante e Motoboy passaram; testes `test:platform-admin`, `test:e2e-platform-admin` e `test:e2e-tenant-isolation` passaram. O teste PostgreSQL verificou, em transação revertida, bootstrap sintético, leitura global, disable/enable de outro usuário, negação de auto-suspensão e limites do role runtime. Browser/CDP autenticado confirmou tenant admin negado em `/api/platform-admin/companies`, sem card/página global, em 360/390/768/1024/1440 nos dois temas; zero JS exceptions/overflow. 401/403 foram observados, sem falso sucesso comercial.

UI positiva de administrador global não foi exercitada; não existe caminho de fixture que conceda temporariamente o grant migrator no mesmo contexto transacional app com rollback. Não se criou grant persistente. `rotamoto_app` permanece sem SELECT em `rotamoto.audit_log`; não foi alterado grant/RLS. `platform_admin_audit_log` registra operações, mas não existe endpoint/UI de consulta. Detalhe/filtros/paginação, gestão global de grants, serviços/configurações e revisão 409 não estão implementados; endpoints de ação não aceitam revisão e rejeitam `expectedRevision` com 400. `RM-0255-GLOBAL-UI` e `RM-0257-GLOBAL-ADMIN-E2E` seguem PARTIAL; RM-D1-ADMIN-AUDIT e RM-AUD19-11 seguem BLOCKED_PERMISSION_MODEL. Ver [REGISTRO 0257](REGISTROS/0257.md).

Manifesto da fixture: `COMPLETED`, `databaseCommitted=false`, resíduos tenant zero. Runtime E2E foi restaurado e health respondeu 200. Nenhum banco oficial, usuário real, MFA ou privilégio persistente foi alterado. RM-AUD19-01…19 e pendências 0256 permanecem. **0258 segue BLOCKED_AUTHORIZATION**; não iniciar sem evidência independente de fundador e aprovação explícita. Chrome Android físico permanece PENDING_OWNER.

---

## Estado vigente — Campanha 0256-F (2026-10-20)

**PARTIAL.** `npm test` passou nos dois aplicativos. Browser/CDP autenticado completou 250 renderizações: 70 visitas operacionais e 180 páginas de Ajustes, em cinco larguras e dois temas; zero exceções JavaScript/overflow. A fixture transacional confirmou rollback. Correção F: `identity-ui.js` mantinha consulta DOM a controles MFA depois que Conta e segurança era desmontada, causando TypeError e impedindo fechar o painel; referências estáveis corrigem a desmontagem. Nenhum MFA real foi alterado.

Os 19 problemas Android mantêm seus estados individuais em [REGISTROS/0256-F.md](REGISTROS/0256-F.md) e [INVENTARIO_UNICO_PROBLEMAS.md](INVENTARIO_UNICO_PROBLEMAS.md). Persistência por campo, reload/expiração, auditoria, edição administrativa, QR de enrollment, 404 de endpoints ausentes da fixture, backup operacional e Chrome Android físico seguem pendentes. Backup permaneceu 503 `BACKUP_ADMIN_NOT_CONFIGURED`; sem job ou restore real.

**0257 não iniciada.** A ordem vigente mantém 0256-F antes de 0257; carregar todos os itens restantes e gates 0258–0268 sem removê-los.

---

## Estado vigente — Campanha 0256-E (2026-10-20)

**PARTIAL.** Backup PostgreSQL cifrado, manifesto/integridade e restauração foram comprovados somente em cluster PostgreSQL efêmero criado para o teste; 51 migrações, 40 tabelas RLS, 43 policies e uma linha sintética foram verificadas. `npm run test:backup-center`, inventário, storage e recuperação passaram; cinco execuções isoladas da concorrência de 32 jobs também passaram sem reproduzir a corrida histórica. O helper parou/removou o cluster descartável em `finally`.

Prontidão operacional permanece bloqueada: o GET real `127.0.0.1:8787/api/admin/backup` responde 503 `BACKUP_ADMIN_NOT_CONFIGURED` e o operador informa backup `not_configured`. Nada foi habilitado. O `npm test` do Restaurante para antes dos testes de backup em `tests/test-help-center.js`, que espera asset `app.js?v=0256d3.1` enquanto o shell atual referencia `0256d6.1`; suíte específica de backup passou. `npm test` Motoboy passou. Browser E2E autenticado não executado porque o runner disponível mantém escritas sintéticas no `rotamoto_e2e` sem rollback integral. Não houve teste Android físico, destino externo ou recuperação fora do equipamento.

`RM-0256C-BACKUP-CONTENTION` fica PARTIAL_NOT_REPRODUCED; `RM-0256E-BACKUP-RECOVERY` fica PARTIAL técnico / BLOCKED operacional. Os 19 problemas Android (inclusive 002/003/010) e demais pendências mantêm seus estados. RPO/RTO, custodiante, cópia offsite, `BACKUP_ADMIN_NOT_CONFIGURED`, Browser autenticado reversível e regressão da suíte integral permanecem pendentes. Sem alterações de app, banco oficial, credenciais, identidades, MFA ou privilégios persistentes; nenhum commit de código. A campanha 0256-F e o roadmap 0257–0268 permanecem, sem iniciar outra campanha. Ver [REGISTRO 0256-E](REGISTROS/0256-E.md).

---

## Estado vigente — Campanha 0256-D6 (2026-10-20)

**PARTIAL; RM-AUD19-02/10 continuam abertos.** Corrigido o carregamento tardio do snapshot Company na primeira abertura de Ajustes → Operação e habilitação do seletor de agrupamento. Browser/CDP autenticado confirmou PUT 200, política e revisão canônicas, além de status de sucesso. Handlers reais de Logística gravaram e releram configuração de rota/custos, conflito 409 e dados inválidos 400. Company sintética e origem empresarial Logística retornaram coordenadas coincidentes com `operator_confirmed`; nenhuma localização real foi modificada. Ver [registro 0256-D6](REGISTROS/0256-D6.md) e relatório `browser-tests/evidencias/campanhas/0256-D6/batch-core-report.json`.

A matriz de todos os formulários, reload/nova sessão, erro/rede visível, draft/retry e DOM das coordenadas ainda não está comprovada; por isso RM-AUD19-02/10 e RM-AUD19-03 permanecem PARTIAL. Os demais 16 problemas conservam seus estados. Testes de Company, origem de rota, HTTP e domínio Logística passaram. Fixture transacional sintética revertida; serviço restaurado e health 200. Chrome físico não testado, `PENDING_OWNER`. 0256-E/F e 0257–0268 preservadas; campanha posterior não iniciada.

---

## Estado vigente — Campanha 0256-D3 (2026-10-19)

**PARTIAL até a cobertura por origem terminar.** O código de preferências locais agora serializa snapshots, relê `meta.settings` antes da confirmação, sinaliza autosave, retém rascunhos em falha e impede perder alterações da empresa sem aviso. `npm test` Restaurante e Motoboy passou; Browser E2E autenticado foi interrompido após reload e não valida viewports. Matriz, campos alterados, resultados por ocorrência e dependências estão em [REGISTRO 0256-D3](REGISTROS/0256-D3.md).

Escopo restrito a `RM-AUD19-02`, `RM-AUD19-10` e `RM-D1-SETTINGS-SAVE`. Os outros 17 IDs e pendências históricas não foram encerrados nem removidos. 0256-E, 0256-F e 0257–0268 permanecem na ordem; gates 0258 continuam obrigatórios para privilégios/schema oficial. Chrome Android físico permanece PENDING_OWNER. Commits locais: Restaurante `9a935130ee92bb89a127dfd044f47796eddc1b3d`; Browser Tests `9b543c0e01229c5a26698808a3f15f09848a768e`. Histórico publicado em `origin/main` no commit `03661dbc0bf432f38b00d5200563d5bbd26fe879`.

Ver também [Inventário Único](INVENTARIO_UNICO_PROBLEMAS.md), [Ordem de execução](ORDEM_EXECUCAO_CAMPANHAS.md) e [Backlog Mestre](BACKLOG_MESTRE.md).

---

## Registro histórico — Reconciliação documental 0256-D2 (2026-10-19)

Naquele planejamento, os slots da auditoria Android ainda aguardavam a fonte numerada. O pedido subsequente do proprietário em 0256-D2 forneceu os 19 enunciados originais e os vinculou individualmente a RM-AUD19-01..19 no inventário. O estado histórico da 0256-D2 é mantido em [REGISTRO 0256-D2-PLANEJAMENTO](REGISTROS/0256-D2-PLANEJAMENTO.md); a reconciliação atual é a matriz cumulativa, não os slots então desconhecidos.

---

## Estado vigente — Campanha 0256-D1 (2026-10-19)

**PARTIAL.** A auditoria física Android resultou em mudanças reais no estado inicial de autenticação, revalidação em foreground, estado de enrollment MFA, QR sintético de impressão, botão de salvar Aparência e ajustes visuais/CSS/cache. `npm test` passou integralmente; Browser/CDP autenticado em cinco viewports e dois temas comprovou salvamento do tema após reload e isolamento das simulações. O runtime E2E comprovou que `rotamoto_app` não pode ler `audit_log`; a consulta administrativa ficou BLOCKED e não houve grant/migration. O relato de sessão de seis minutos não foi reproduzido em Android físico: política backend permanece 30 minutos idle deslizante e 12 horas absolutas. Vários dos 17 itens ainda não têm prova completa.

Referências antigas de cache encontradas na suíte foram atualizadas para shell v73. A validação não é Chrome Android físico; fica PENDING_OWNER. Nenhum banco oficial, MFA real, identidade, segredo, vínculo empresarial ou privilégio persistente foi tocado.

Ver [REGISTRO 0256-D1](REGISTROS/0256-D1.md) e [BACKLOG_MESTRE](BACKLOG_MESTRE.md). Permanecem planejadas 0256-C/D/E/F, 0260, 0263 e 0257; nenhuma pendência anterior foi encerrada por inferência.

---

## Estado vigente — Campanha 0256-D (2026-10-19)

**PARTIAL.** Origem dos pedidos foi separada da administração de marketplaces, e a cópia do Laboratório avançado removida. Simuladores 99Food/Keeta agora mantêm pedidos/eventos/fila somente em memória; processamento e transição não alteram IndexedDB `orders/events/outbox`. A página autenticada de Integrações apresentou os três marketplaces sem alegar conexão. Catálogo e ações de conta continuam tenant-scoped; não houve chamada externa nem credencial real.

`npm test` integral passou. Browser/CDP autenticado com MFA sintético e fixture transacional verificou estados dos provedores, três simuladores, pedido/transição 99Food, isolamento de stores e zero erros JS; 360/390/768/1024/1440 em claro/escuro para os cards do Laboratório, com capturas. Runit foi restaurado/readiness 200. Integrações reais/sandbox/homologação não foram exercitadas; Chromium não equivale ao Chrome Android físico, pendente do proprietário. Restaurante commit local `b5cf93f`; Motoboy sem alterações; Browser Tests commit local `c4fe337`; sem push. Histórico `3f513fb477b195e1072dd20a2e73bfa1a8654bd9` publicado e confirmado em `origin/main`; somente histórico recebeu push.

Nenhum banco oficial, credencial, identidade, MFA, privilégio, vínculo persistente ou sistema de backup foi alterado. Ver [REGISTRO 0256-D](REGISTROS/0256-D.md). 0256-E, 0256-F e 0257 permanecem no planejamento.

---

# Estado vigente — Campanha 0256-C (2026-10-19)

**PARTIAL — Equipe/RBAC e Sistema local reorganizados; vínculo operacional de motoboy pela UI e suíte completa ainda pendentes.** Ajustes → Equipe agora lista usuários/convites/perfis, usa formulários progressivos, descrição em português e chave técnica gerada no backend com resolução de colisões. A causa da tela administrativa vazia era uma escrita em elemento exclusivo da página Conta e segurança fora da árvore ativa. Perfil de sistema e permissões seguem protegidos. Sistema local foi confirmado como usuários/perfis no IndexedDB do aparelho, sem autoridade em endpoints ou RBAC do servidor.

Browser/CDP sintético autenticado com MFA: 43 verificações, cinco larguras, claro/escuro; criação/edição de perfil, colisão, proteção, convite sintético, cards, Conta e segurança e isolamento B1 pós-rolagem passaram. Teste HTTP PostgreSQL de identidade passou para sessão, CSRF, tenant/RLS, MFA, recuperação, permissões e convites. Duas repetições da suíte integral pararam na corrida das 32 operações de `test-backup-control.js` (`BACKUP_CONTROL_LOCK_UNSAFE`/`BACKUP_CONTROL_BUSY`); o teste isolado passou. A prova UI de vínculo do convidado a Driver não foi executada.

Migrations 0050/0051 foram aplicadas apenas em `rotamoto_e2e`. Fixture transacional teve rollback; após ela, `/health` 8787 e os apps 8083/8084 responderam 200. PostgreSQL oficial, fatores MFA, contas e vínculos reais permaneceram intocados. Chrome Android físico PENDING_OWNER; processo runit permanente não foi usado durante o Browser. Ver [registro 0256-C](REGISTROS/0256-C.md). Campanhas 0256-D, 0256-E, 0256-F e 0257 mantidas no roadmap.

---

# Estado anterior — Campanha 0256-B (2026-10-19)

## Estado vigente — Correção emergencial 0256-B1 (2026-10-19)

**PASS técnico após correção estrutural do vazamento de Conta e segurança.** A página era preservada no host global depois de sair de Ajustes; agora só monta dentro de `#main` na rota autorizada e é desmontada em qualquer outra rota. O teste CDP autenticado inspeciona o documento após rolagem completa em Início, Entregas, Motoboys, Rotas, Relatórios, Eventos e Ajuda, e alterna repetidamente Rotas para verificar o teardown do mapa. O espaço inferior em 1024 px também foi corrigido. `npm test`, MFA, expiração/relogin, logout, cards, retorno/histórico, autorização 200/403, cinco larguras e temas claro/escuro passaram. Não houve exceções JS, erros inesperados de console ou 5xx. Com GPU desativada no Chromium, três inicializações vetoriais foram capturadas pelo runtime e mudaram para mapa raster; 404 vieram dos endpoints ausentes no fixture reduzido. Fixture revertida e runtime E2E restaurado com health 200. Ver [registro 0256-B1](REGISTROS/0256-B1.md).

Chrome Android físico e teclado virtual permanecem PENDING_OWNER; Browser autenticado pelo processo runit permanente permanece para 0263. Sem alteração no PostgreSQL oficial, MFA ou dados persistentes reais.

**Nota de status da 0256-B:** o PASS anterior da campanha não cobria o vazamento observado posteriormente pelo proprietário; a aprovação funcional só é considerada restabelecida após as provas da 0256-B1. Ver [registro 0256-B](REGISTROS/0256-B.md).

---

# Estado anterior — Campanha 0256-B (2026-10-19)

**PASS técnico na Campanha 0256-B, posteriormente corrigido pela 0256-B1.** Login passou a bloquear a montagem do painel até sessão válida e MFA; login válido direciona para Início; logout/expiração limpam a árvore operacional. Ajustes usa 18 cards responsivos e páginas próprias; Conta e segurança está dentro de Ajustes. `npm test`, CDP anônimo e autenticado sintético passaram em cinco larguras e dois temas. Troca não autorizada foi negada (403); acesso anônimo retorna 401. Fixture E2E revertida e runit restaurado com health 200. Ver [registro 0256-B](REGISTROS/0256-B.md) e [resumo](RESUMOS/0256-B.md).

**PENDING_OWNER:** confirmação física no Chrome Android não foi realizada. Browser autenticado usou listener transacional temporário; execução via runtime permanente continua pendente. Nenhum banco oficial, credencial real, IndexedDB ou fator MFA do proprietário foi alterado. Motoboy sem mudanças. Registro publicado/verificado em `origin/main`, criação `f3899d9`; apps e Browser Tests não foram enviados.

As pendências de Equipe/perfis, sistema local e administradores locais, iFood/99Food/Keeta, laboratório duplicado, backup/recuperação e formulários continuam abertas. 0256-C, 0256-D, 0256-E, 0256-F e 0257 permanecem planejadas.

---

# Estado anterior — Campanha 0256-A (2026-10-19)

**PARTIAL geral.** Navegação de Ajustes foi unificada e o formulário Empresa agora carrega nome, telefone, fuso e endereço da mesma leitura canônica em todos os viewports. Uma fixture sintética gravou via API PostgreSQL E2E, recebeu ACK e confirmou valores após reload; transação revertida com segurança. Resposta lenta mantém salvamentos bloqueados; erros 401, 403 e rede são diferenciados e recuperáveis. CDP autenticado em 360, 390 móvel, 390 modo computador, 768, 1024 e 1440 px, tema claro/escuro; 34 capturas e zero exceções JavaScript. `npm test` do Restaurante passou. Guards Leaflet/MapLibre e cache PWA corrigidos.

API de teste usou listener transacional temporário, não processo runit permanente; após rollback o serviço `rotamoto-api-e2e` voltou a `run`, readiness 200. Não houve escrita no banco oficial nem alteração de conta/dados persistentes do proprietário. Commits locais Restaurante `c43d445`, `ce3c491`; Browser Tests `c97acfe`, `f96e291`; sem push dos aplicativos. Histórico será confirmado após publicação remota.

**PENDING_OWNER:** validar no Chrome Android físico `http://127.0.0.1:8083`, mobile nativo e modo computador; não compartilhar senha, MFA ou cookies. As integrações comerciais continuam sem autorização/onboarding. A Campanha 0257 permanece no roadmap aprovado.

Ver [REGISTRO 0256-A](REGISTROS/0256-A.md) e [resumo](RESUMOS/0256-A.md).

---

## Estado vigente — Campanha 0256 (2026-10-19)

**PARTIAL — navegação e páginas administrativas centralizadas em Ajustes; conexões comerciais, CRUD autenticado e Browser pelo runit pendentes.** Login autenticado sintético abre Início; administração antiga não abre automaticamente e o atalho administrativo superior foi removido. Empresa, Equipe, Motoboys, Integrações e páginas individuais iFood/99Food/Keeta foram navegadas pelo Browser/CDP. A seleção mobile até 800 px usa controle compacto; desktop mantém navegação por categorias. Atualização de plataforma consulta o endpoint, preserva seleção e mostra feedback.

`npm test` completo final passou. Browser/CDP sintético autenticado/MFA em 360/390/768/1024/1440 px e claro/escuro, zero exceções JS; endpoint autorizado 200 e restrito 403. Fixture transacional foi revertida. Runit E2E e interfaces 8083/8084 retornaram HTTP 200 depois da restauração. A prova Browser não usou o processo runit durante a sessão. Nenhuma escrita no banco oficial ou alteração nos dados/identidade persistentes do proprietário.

Commits locais: Restaurante `83a7251`; Browser Tests `ae4458b`; Motoboy sem alterações. Histórico publicado somente em `origin/main`; commit inicial `bf93e967722a93cfe0572b7138c8dae9301708f3` fetch-verificado e registro presente. Ver [REGISTRO 0256](REGISTROS/0256.md), [resumo](RESUMOS/0256.md) e [Backlog Mestre](BACKLOG_MESTRE.md).

## Estado vigente — Campanha 0255 (2026-10-18)

**PARTIAL — separação global implementada e endpoints diagnosticados; prova positiva do painel global e operações globais completas pendentes.** Migrations 0048–0049 estão aplicadas somente em `rotamoto_e2e`, checksums conferidos, latch fundador vazio e nenhum grant global persistente. Marketplace 404 foi corrigido para carregamento por ação e 503 explícito quando runtime ausente; 403 de sync é legítimo sem `sync.push` e a chamada cliente agora é evitada.

`npm test` completo passou na repetição; testes PostgreSQL de bootstrap sintético e isolamento RLS passaram. Browser/CDP autenticado sintético em 390×844/1280×900 comprovou marketplace 503/403/401, negação do endpoint global para tenant, sync 403 e zero erros JS. Limite: sem sessão global positiva Browser e sem painel de serviços/configurações. Runit E2E readiness 200; Restaurante/Motoboy 8083/8084 200. Banco oficial, conta/MFA/keystore/IndexedDB do proprietário intocados.

Commits locais: Restaurante `ebd0cf7`, Browser Tests `c1a0604`; Motoboy sem alterações. Histórico publicado exclusivamente em `origin/main`; SHA confirmado `6d11a616fecc72fb3a07cf630e3652d7c7902a80`. Ver [REGISTRO 0255](REGISTROS/0255.md), [resumo](RESUMOS/0255.md) e [matriz](MATRIZ_ADMIN_GLOBAL_0255.md).

## Estado vigente — Campanha 0254 (2026-10-18)

**PASS no escopo dos relatórios.** Restaurante reconstruído em oito seções mobile-first, com filtros, estados vazios, dados canônicos de logística/território e exportação CSV. `analytics.js` e os cálculos canônicos permaneceram inalterados; Service Worker avançou para v55 e assets para 0254.1, sem limpar IndexedDB.

`npm test` completo do Restaurante passou. Chromium/CDP autenticado sintético no site realmente servido em 8083 cobriu amostra e estado vazio em 360/390/768/1024/1440 px, tema claro/escuro, filtros, CSV e oito seções; 72 capturas antes/depois. Os cinco endpoints canônicos de relatórios responderam 200 e houve zero exceções JS. A fixture transacional usou handlers reais com PostgreSQL E2E e rollback; runit foi restaurado e readiness 200. Essa prova não afirma request Browser pelo processo runit/role runtime durante a captura.

Nenhuma escrita no banco oficial nem alteração em dados do proprietário, identidade, MFA, keystore ou IndexedDB. Relatórios logísticos do banco continuam vazios quando não há registros; gráficos não foram fabricados. Restaurante commit local `ce69d2c`; Browser Tests `0f5134e`; sem push. Histórico publicado exclusivamente em `origin/main`, SHA confirmado `ae0f5078cc540ded4467ca015d39f9a340162f5f`; registro, resumo e matriz foram encontrados após fetch. Ver [REGISTRO 0254](REGISTROS/0254.md), [resumo](RESUMOS/0254.md) e [matriz](MATRIZ_RELATORIOS_0254.md).

## Estado vigente — Campanha 0252 (2026-10-18)

**PARTIAL — endereço empresarial sem coordenadas corrigido e comprovado por browser autenticado sintético; interface de contato de motorista e feedback de integração melhorados.** O PostgreSQL E2E retorna endereço salvo mesmo quando latitude/longitude ainda não existem. O formulário hidrata do servidor sem sobrescrever edição em curso e só confirma salvamento após respostas verificadas. Cadastro de motorista aceita email opcional sem criar conta/convite automaticamente. Ações de provedor usam área única substituível; shell Restaurante v53/assets 0252.1.

`npm test` completo de Restaurante e Motoboy passou. Browser/CDP sintético autenticado: 12 fluxos, 17 viewports, quatro negações esperadas, zero JS/5xx; fixture transacional `rotamoto_e2e` validou endereço após reload, convite/ativação/vínculo/revogação, permissões e ACK canônico. O harness suspendeu o serviço runit durante a fixture; não comprova API sob role `rotamoto_e2e_app`. Após fixture, runit E2E ativo/readiness 200; frontends 8083/8084 HTTP 200.

Nenhuma escrita em `rotamoto`; owner persistente/MFA, dados E2E, IndexedDB e keystore não foram modificados. Restaurante local `1ff65abc`; Browser Tests local `87616f2`; Motoboy sem alteração. Commits documentais `3c97a06` e `10603dd` foram enviados e fetch-confirmados em `origin/main`; os três arquivos 0252 existem no remoto. Administração global/fundador permanece com gate: histórico 0234 descreve primeiro proprietário e afirma que o CLI real não foi executado; não há evidência para promoção nem endpoints globais completos. Contas comerciais e homologação externas não existem. Atualização de sync entre abas/rede/ACK visual, nova jornada Browser do campo email, clique repetido provider e revisão visual autenticada de relatórios permanecem pendentes. Ver [REGISTRO 0252](REGISTROS/0252.md), [resumo](RESUMOS/0252.md) e [matriz 0252](MATRIZ_BACKEND_FRONTEND_0252.md).

## Estado vigente — Campanha 0251 (2026-10-18)

**PARTIAL — experiência administrativa sintética autenticada e persistência E2E comprovadas; validação do runit operacional e dependências externas permanecem.** No Restaurante, a atualização de usuários/perfis está em Equipe, estados de erro vazios não ocupam cartão e ações administrativas/abas provider têm hierarquia visual. Service Worker avançado para v52 e assets de identidade `0251.1`, sem remover IndexedDB.

Chromium/CDP autenticado com fixture sintética transacional: 11 fluxos, 17 verificações visuais, quatro negações esperadas (sem vínculo, usuário limitado e revogação), zero erros JS e zero HTTP 5xx. Convite/ativação/login, vínculo Driver, bloqueio/revogação, salvar/recarregar empresa e ACK `accepted` com registro canônico no PostgreSQL E2E passaram. As screenshots/report mode 0600 estão em `~/projetos/browser-tests/evidencias/campanhas/0251/`, fora do Git.

Limite relevante: para garantir rollback, o teste suspendeu temporariamente `rotamoto-api-e2e` e ligou handlers reais na 8787 usando o harness com `rotamoto_app`/`rotamoto_migrator`; o processo foi restaurado e readiness 200. Isto não prova o processo runit com `rotamoto_e2e_app`. Banco oficial, identidade/MFA do proprietário, keystore e dados persistentes permaneceram intocados. Owner segue `PENDING_OWNER`; conectividade comercial aguarda credenciais/homologação; administração global aguarda desenho e autorização. Motoboy não precisou de alterações de código.

Commits locais: Restaurante `15d061cc2c877371cf036997e815a7de6023ce13`; Browser Tests `7cfefd8d63f1922ecaf0b62ab92013075665e056`; Motoboy sem alteração. O primeiro commit de histórico `3ace996100616dfab986849a3a689d4535bb28a5` foi publicado em `origin/main` e confirmado por fetch; hash da atualização documental final será informado na entrega. Ver [REGISTRO 0251](REGISTROS/0251.md), [resumo](RESUMOS/0251.md) e [matriz funcional](MATRIZ_BACKEND_FRONTEND_0250.md).

## Estado vigente — Campanha 0250 (2026-10-18)

**PARTIAL — correções fail-closed e clareza de estados concluídas; experiência autenticada e conexão comercial ainda sem comprovação.** Restaurante e Motoboy começam com a raiz operacional `inert` até resolver identidade/sessão; caches PWA avançados para 51 e 43.49 sem limpar IndexedDB. Editor de permissões do Restaurante usa descrições em português agrupadas por finalidade. A mensagem iFood agora separa atualização de estado interno de conectividade externa.

`npm test` completo passou nos dois apps. Testes PostgreSQL E2E de identidade e domínio/sincronização passaram com fixtures revertidas; o harness usa `rotamoto_app`/`rotamoto_migrator`, não a role do processo `rotamoto_e2e_app`. Chromium/CDP real, anônimo e perfil isolado: 10 combinações entre 8083/8084 em 360/390/768/1024/1440 px, sem overflow ou exceções, gate inicial ativo. 8787 readiness 200, sessão anônima 401, interfaces 200, proxies de identidade 401 e `nginx -t` válido; postgres/nginx/rotamoto-api-e2e ativos.

Banco oficial, proprietário, MFA, keystore, IndexedDB e dados E2E persistentes não foram alterados. Admin browser autenticado, persistência visual/ACK, conexão externa e administração global permanecem parciais. Restaurante commit local `9b2e7562`; Motoboy `da373176`; sem push. Histórico 0250 publicado e verificado em `origin/main`; SHA final na entrega. Ver [REGISTRO 0250](REGISTROS/0250.md) e [matriz 0250](MATRIZ_BACKEND_FRONTEND_0250.md).

## Estado anterior — Campanha 0247 (2026-10-17)

**PARTIAL — retomada corretiva.** O backend continua exigindo membership ativa e vínculo explícito a Driver ativo por empresa. Nesta retomada, o modal Conta deixou de conter o controle de sincronização; a administração foi dividida em Empresa, Equipe, Motoboys e Integrações, com páginas próprias para iFood, 99Food e Keeta. A tela Motoboy sem vínculo oculta os módulos operacionais e explica que autenticação não habilita operação. “Sincronizado” é escopado por usuário/empresa/Driver e depende de sucesso remoto e fila sem pendências.

`npm test` completo nos dois apps passou; testes focados de identidade, navegação, sincronização, cache e Service Worker passaram. Chromium/CDP real visitou 8083/8084 em cinco larguras e desktop forçado em Android: 12 cenários anônimos, 0 exceções JS e 0 overflow. As páginas administrativas e a sessão pessoal não foram testadas com login. Permanecem PARTIAL teste externo de conexão (sem endpoint seguro), administração global, persistência de perfil autenticada e ACK PostgreSQL de sincronização.

Banco oficial, conta persistente, MFA, keystore e dados foram preservados. Serviços ativos; sem reinício nesta retomada. Commits locais dos apps: Restaurante `9cf9f300b8094a50a7b0016ece2c8054470b677e`, `3c17c97`; Motoboy `0f01db04dcab93d7c725e0e7d6e9e1fcda470506`; sem push. Publicação final verificada em `origin/main`, SHA `30d59a5905fbc52089fe5c55e596160422679d29`; registro, resumo e matriz presentes. Ver [REGISTRO 0247](REGISTROS/0247.md) e [matriz backend/frontend](MATRIZ_BACKEND_FRONTEND_0247.md).

## Estado vigente — Campanha 0246 (2026-10-17)

**Causa de `MFA_PROVIDER_UNAVAILABLE` corrigida; prova autenticada pelo browser permanece pendente.** `loadLocalSecretProvider()` resolve assincronamente e a identidade recebia a Promise como provider; agora o serviço resolve/valida `.put/.get/.remove` com falhas sanitizadas. `npm test` Restaurante, integração HTTP/PostgreSQL E2E com rollback e validação não invasiva do keystore passaram. Somente `rotamoto-api-e2e` foi reiniciado; readiness 200, apps locais 8081–8084 HTTP 200. O banco oficial não foi acessado; owner/keystore/dados E2E permaneceram sem alteração. Restaurante `2e32181` local, sem push; Motoboy intacto. Histórico publicado/verificado em `origin/main` SHA `90c8148`; ver [REGISTRO 0246](REGISTROS/0246.md).

**Gates G1–G5, G7–G9 PASS; G6 BLOCKED.** Histórico publicado/verificado em `origin/main`, SHA `90c8148badee0740ec446b5c09809a1a60de64cd` (registro e resumo presentes). Não foi criada sessão sintética persistente para browser nem usada a sessão/credencial do proprietário. Próxima ação: teste autenticado de enrollment no processo runit por fixture E2E isolada e confirmação pessoal do proprietário em `http://127.0.0.1:8083`; preservar `PENDING_OWNER` até confirmação.

## Estado vigente — Campanha 0245 (2026-10-17)

**Correção de enrollment MFA local PASS; confirmação do proprietário PENDING_OWNER.** A interface corrigida do Restaurante/Motoboy está servida em 8083/8084; JavaScript `identity-ui.js?v=0245.1`, caches PWA `v47`/`v43.46`. Erros de enrollment agora são visíveis fora do formulário oculto; QR local, chave manual e retry CSRF limitado foram testados. O Motoboy deixou de expor a URI `otpauth` no status.

`npm test` completo dos dois apps e integração HTTP no PostgreSQL E2E com fixtures rollback passaram. Chromium/CDP 1280×900 e 390×844 nos dois apps passou, inclusive upgrade de cache preservando IndexedDB. Serviços PostgreSQL/Nginx/API E2E e APIs/portais 8081–8084/8787–8788 responderam; `nginx -t` passou. Não foi usada a sessão real do proprietário; banco oficial, dados persistentes E2E, keystore e serviços/configuração não foram modificados. Commits locais sem push: Restaurante `5d83fbd`, Motoboy `7d2cd5e`. Histórico publicado em `origin/main`, SHA verificado `66d5b5cd2b2b254ba553fd43e76635aee8993562`.

Próxima ação: no Chrome Android recarregar `http://127.0.0.1:8083` (se necessário fechar/reabrir a aba/PWA), autenticar e concluir o enrollment no próprio autenticador; guardar recovery codes privadamente. Não resetar nem regenerar MFA. Ver [REGISTRO 0245](REGISTROS/0245.md).

## Estado vigente — Campanha 0243 (2026-10-17)

**PARTIAL — implantação autenticada aguarda entrada privada do proprietário no TTY do Termux.** API E2E 8787, Nginx e frontends 8083/8084 estão ativos; API oficial 8788 e oficiais 8081/8082 continuam no encaminhamento existente. E2E estava vazio com latch disponível e migrations 0001–0047. Nenhuma escrita foi feita em `rotamoto` ou `rotamoto_e2e`. Não foi criado keystore nem executado Bootstrap, pois a confirmação do initializer e a senha só podem ser digitadas diretamente no Termux. CLI E2E restrito, guards, testes completos e smoke Chromium/CDP anônimo nos dois apps/viewports passaram. Login/MFA, onboarding, entrega real entre apps permanecem BLOCKED. Manual: [GUIA_BOOTSTRAP_MANUAL.md](GUIA_BOOTSTRAP_MANUAL.md); evidências em [REGISTRO 0243](REGISTROS/0243.md). Restaurante commit local `953d122`; nenhum push de app. Histórico em `origin/main`, publicação verificada até `c490569`.

Próxima ação exata: no Termux, executar o initializer do guia e confirmar a frase local; habilitar os paths somente no runit E2E e reiniciar/readiness; então executar `scripts/bootstrap-owner-e2e.js` e digitar empresa/email/senha apenas no TTY. Retomar depois para ativação/MFA/login, configuração Restaurante e ciclo Motoboy. Não enviar a senha ao ChatGPT. O schema atual não persiste nome pessoal do proprietário.

## Estado vigente — Campanha 0242-A (2026-10-17)

**PASS para limpeza segura dos caches verificados.** Removidos 79 arquivos regulares dos diretórios `Cache`, `Code Cache` e `GPUCache` de quatro perfis Chromium inativos; 48.541.696 bytes de blocos (46,3 MiB) recuperados, 49.320.117 bytes de payload. Manifesto privado mode 0600 em `~/projetos/.cleanup-manifests/0242-A.jsonl`. Perfis, cookies, evidências 0234–0242, scripts, backups, dependências, histórico Git, CondoOS e código preservados. `df -h` após informa 53G livres, mesmo valor arredondado reportado na Campanha 0242 antes; não há delta exato em KiB da medição inicial. Histórico publicado em `origin/main` (registro confirmado no commit `02d710a`).

Guards E2E passaram; quatro serviços ativos, readiness 200 em APIs/frontends 8787/8788/8081–8084 e `nginx -t` passou. Nenhum banco foi acessado ou alterado; a última comprovação de E2E vazio continua sendo a Campanha 0241. Nenhum Bootstrap executado. Histórico desta campanha será publicado somente em `origin/main`. Ver [REGISTROS/0242-A.md](REGISTROS/0242-A.md).

Próxima ação: manter itens de revisão preservados; limpeza adicional requer prova individual de regenerabilidade e ausência de uso/referências.

## Estado vigente — Campanha 0242 (2026-10-17)

**PARTIAL — auditoria limitada pelo tempo de varredura no armazenamento Android; nenhuma limpeza executada.** Volume: 221G total, 167G usados e 53G disponíveis; valor não exclusivo de `~/projetos`. Diretórios medidos: Restaurante 100M, Motoboy 88M, Histórico 45M, CondoOS Manager 513M (alteração preexistente em `.replit` preservada), CondoOS Histórico 1.2M, backups 136M e checkpoints 176K. `du` recursivo e busca dos 30 maiores não terminaram em até dois minutos. Nenhum candidato foi confirmado como descartável; 0 arquivos removidos / 0 bytes liberados. Evidências, backups, scripts, perfis Chromium com locks e `node_modules` permanecem preservados. Histórico publicado em `origin/main`, SHA `306f141803e4df914338fa33a923c772ed5e2a22`; [registro 0242](https://github.com/mackowen/rota-moto-historico/blob/main/REGISTROS/0242.md).

Guards E2E passaram; `nginx -t`, serviços e readiness 8787/8788/8081–8084 passaram. `git fsck` sem erro fatal reportou objetos dangling em repositórios RotaMoto, CondoOS e Browser Tests; nenhum GC executado. A role E2E confirmou `rotamoto_e2e`, mas não permite contar tabelas operacionais; última confirmação de E2E vazio permanece no Registro 0241. Nenhum Bootstrap, teste Browser ou escrita de banco nesta campanha. Ver [REGISTROS/0242.md](REGISTROS/0242.md).

Próxima ação: refazer a medição em lotes de diretórios, identificar somente caches/temporários comprovadamente descartáveis, produzir manifesto antes de remoção e obter uma leitura de contagens E2E autorizada. Não apagar candidatos da lista B sem autorização.

## Estado vigente — Campanha 0241 (2026-10-17)

**PASS para reset isolado e preparação do Bootstrap E2E.** `rotamoto_e2e_app` conecta somente a `rotamoto_e2e`; sessão HTTP efetiva usa `rotamoto_app` sem herança e sem CONNECT oficial. API valida banco e identidades no startup. Backup PostgreSQL anterior autenticado e restaurado em alvo descartável; as 135 referências de mídia sem arquivos foram classificadas como fixtures sintéticas e descartadas sob autorização.

Reset transacional concluiu: 47 migrations/checksums preservados; 48 tabelas operacionais sem linhas; 17 schemas de fixture removidos; zero empresas, usuários e provas de mídia; latch disponível; `permissions` mantém 8 registros; 39 tabelas continuam FORCE RLS. Serviços PostgreSQL/Nginx/APIs ativos, entradas oficiais 8081/8082→8788 e E2E 8083/8084→8787, todas locais; readiness 200. Browser/CDP desktop/mobile e `npm test` nos dois aplicativos passaram. Nenhum Bootstrap foi executado e o banco oficial não recebeu escritas/grants/migrations. Restaurante `3ed476a` local sem push; Motoboy sem alterações. Ver [REGISTROS/0241.md](REGISTROS/0241.md).

Próxima ação: executar em 0242 a prova persistente de Bootstrap fictício e jornada autenticada no E2E vazio; proprietário real exige autorização explícita e HTTPS definitivo.

## Estado vigente — Campanha 0240 (2026-10-17)

**PARTIAL; reset E2E e Bootstrap bloqueados.** Backend E2E em 8787, oficial em 8788; Nginx agora tem Restaurante/Motoboy E2E em 8083/8084→8787, mantendo 8081/8082→8788. Browser/CDP em desktop e mobile, readiness e regressões focadas passaram. Foi produzido backup PostgreSQL cifrado e autenticado, restaurado em `rotamoto_disposable_0240_restore` (47 migrations/51 tabelas), mas 135 referências de mídia não têm arquivos recuperáveis; não há backup integral. `rotamoto_app` continua com CONNECT nos dois bancos. Reset não executado; `rotamoto_e2e` não está vazio e latch permanece como antes. O readiness oficial consultou `rotamoto` somente em leitura; nenhuma alteração foi feita. G1 FAIL; G2 PARTIAL; G3 BLOCKED; G4 PASS; G5 BLOCKED; G6 PARTIAL; G7 PASS. Próxima ação: localizar mídia íntegra e provisionar papel runtime E2E sem acesso oficial, repetir recovery completo, depois reset guardado. Ver [REGISTROS/0240.md](REGISTROS/0240.md).

## Estado vigente — Campanha 0239 (2026-10-17)

**BLOCKED antes de qualquer reset.** E2E em `rotamoto_e2e`, 47 migrations até 0047. O papel `rotamoto_app` conecta em ambos os bancos e Nginx encaminha 8081/8082 para API oficial 8788. Encontrados 17 schemas de fixture com 777 tabelas. `pg_dump` como migrator falha em FORCE RLS e `rotamoto_backup` não tem CONNECT no E2E. Latch está inicializado e não há procedimento suportado para reset persistente. Nenhum dado, grant, latch, serviço ou banco foi alterado; `rotamoto` não foi conectado. G1/G2 FAIL, G3–G8 BLOCKED, G9 PASS. Ver [REGISTROS/0239.md](REGISTROS/0239.md).

## Estado vigente — Campanha 0238 (2026-10-17)

**Correção do helper de recovery PASS; atualização operacional real pendente por decisão da campanha.** Causa funcional: publicação por `fs.linkSync` dependia de hardlink negado pelo filesystem Termux; reprodução sintética local retornou `EACCES`, e o erro original não reteve errno por causa do catch genérico. Implementado staging privado, validação legacy antes de publicação via GNU `mv --no-clobber`, proteção de destino, diagnóstico por estágio/errno e limpeza defensiva.

Fixtures sintéticas cobriram sucesso CBC/PBKDF2, stale SMTP, confirmação, corrupção, auditoria, colisão, concorrência, paths e TTY. `npm test` completo passou. Restaurante commit local `ae3000b85e6bf19681d5da844548fc900c45a55b` em `codex/campaign-0238-keystore-refresh`, sem push. Motoboy permanece `08801ed`; baselines preservadas. Nenhum banco, serviço, passphrase ou envelope real foi acessado/modificado. Operador deve executar o comando TTY privado descrito em [REGISTRO 0238](REGISTROS/0238.md) para atualizar `keystore-recovery-0238.enc` caso ainda stale.

## Estado vigente — Campanha 0236 (2026-10-17)

**Resultado PARTIAL.** Oficial e E2E em migration 0047; zero users no oficial; nenhum database alterado nesta campanha. Serviços postgres/Nginx/APIs ativos, apps 8081/8082 e API 8787/8788 com readiness 200. Recovery set pós-0047 verificado, 47 migrations e zero mídia; restore isolado foi comprovado em 0235 e não repetido. Pacote local cifrado preparado, sem upload.

Envelopes master/keystore têm metadados, permissões e formato CBC estruturalmente válidos. Descriptografia/autenticidade depende de entrada privada no Termux; helper sem eco preparado e TTY testado sinteticamente. HTTPS/dominio e owner real pendentes. G1, G5, G7, G10 PASS; G2–G4 BLOCKED; G6, G8, G9 PARTIAL. Restaurante commit `f81fa99` local, sem push; Motoboy intacto; histórico será publicado apenas lá. Ver [REGISTROS/0236.md](REGISTROS/0236.md).

## Estado vigente — Campanha 0235 (2026-10-17)

**Resultado PARTIAL.** Serviços Termux `postgres`, `nginx`, `rotamoto-api-e2e` e `rotamoto-api-official` ativos; API oficial em 8788/`rotamoto`, E2E em 8787/`rotamoto_e2e`, apps em 8081/8082 e loopback apenas. SMTP Gmail TLS 465 autenticou e foi auditado, sem envio. Ledger oficial e E2E em 0047, checksums iguais; somente migration E2E 0047 foi aplicada. Browser/CDP verificou Restaurante/Motoboy em seis combinações de viewport com readiness 200 e sem erros inesperados. `npm test` em ambos passou.

G1, G2, G4, G5, G6 e G12 PASS; G3, G7, G8 e G11 PARTIAL; G9 e G10 BLOCKED. Sem proprietário ou convite real; oficial sem escrita nesta campanha. O recovery set pós-0047 foi restaurado em cluster PostgreSQL 18 descartável, agora parado e privado. Restam validar recovery envelopes com passphrase local, domínio/DNS/HTTPS e VPN/túnel, autorização com empresa/email/operação para bootstrap e validação autenticada pós-bootstrap. Produção/DR não declaradas. Restaurante commit `050ec88`, sem push; Motoboy limpo; histórico publicado somente neste repositório. Ver [REGISTROS/0235.md](REGISTROS/0235.md).

## Estado vigente — Campanha 0234 (2026-10-16)

**Implementação Bootstrap/identidade PASS; consolidação PostgreSQL oficial PASS.** Recuperação MFA administrativa por email e aprovação independente com MFA implementada; owner único exige procedimento CLI local auditável. Bootstrap, concorrência, rollback/retry e recuperação passaram em PostgreSQL descartável. `npm test` no Restaurante passou nesta retomada; Motoboy havia passado no reteste integral 0234. Browser/CDP autenticado com APIs reais passou; evidências desktop 1280×900/mobile 390×844 estão no Browser QA.

O oficial iniciou em PostgreSQL 18.6/migration 0044, checksums íntegros. Reutilizados `.pgpass`, role `rotamoto_backup`, chave já existente, ferramentas e pipeline criptográfico; criado recovery set local privado com 44 migrations, HMAC/hash verificados e restore completo em cópia isolada do cluster, TCP desabilitado. No clone, fault injection confirmou rollback e 0045–0047 foram aplicadas; dados de empresa/usuário permaneceram sem variação agregada. Migrations oficiais aplicadas transacionalmente com `rotamoto_migrator`, lock timeout 5 s e statement timeout 60 s. Pós-validação: ledger 47, checksums íntegros, 0 índices inválidos, 0 constraints não validadas, 0 tabelas com RLS habilitado sem FORCE, 0 grants de tabela a PUBLIC e 0 funções SECURITY DEFINER executáveis por PUBLIC. Sem bootstrap real; requests/challenges de MFA vazios.

Restaurante commits locais `479fe63` (gate oficial 0234) e `a416a8e`; Browser QA local `62bb684`; Motoboy sem alteração. Homologação SMTP/HTTPS externa, storage offsite independente e DR de produção continuam PENDING_EXTERNAL; prontidão de produção/DR não declarada. Nenhuma ação de bootstrap real executada. Ver [REGISTROS/0234.md](REGISTROS/0234.md) e [RESUMOS/0234.md](RESUMOS/0234.md).

## Estado vigente — Campanha 0233-A (2026-10-16)

**0233-A PASS para implementação de software; homologação externa PENDING_EXTERNAL; produção/DR não declarada.** Foram integrados S3 SigV4 e SFTP OpenSSH com listagem, download, integridade, retenção e restore remoto em alvo descartável. Browser/CDP run `a36ea2b5-9190-49a1-ad50-62fc91973b1e` percorreu a jornada autenticada SFTP desde configuração/teste do destino pela UI até backup manual/agendado, inventário remoto, solicitação e aprovação MFA independente, download e restore remoto em PostgreSQL descartável; runit privado passou crash/restart/health/shutdown. O teste S3 HTTP separado transferiu e restaurou PostgreSQL com 44 migrations, 39 tabelas RLS/policies e um registro sintético (run `896ffa6b-d0cd-429c-bd86-365d62e93b91`). Restaurante e Motoboy `npm test`, suites backup e Browser/CDP passaram.

Não há pendência de implementação conhecida. Linux/systemd, Docker/Podman e provedores S3/SFTP externos não existem neste ambiente; nenhum teste externo foi alegado. `rotamoto` não foi acessado; restore usou cluster descartável e dados sintéticos. Termux compartilha UID; serviços globais e Termux:Boot permaneceram intocados. Não há RPO/RTO medido nem prontidão DR/produção.

Restaurante: branch `codex/campaign-0233a-backup-completion`, commits locais `acb9cb5`, `2f144ce`, `154d232`. Motoboy sem alterações. Browser QA branch `codex/auditoria-0140`, commits locais `ac0ba18`, `6d92df1`; nenhum push de app/Browser. Histórico commit `d3b1f507eb9d3b78c6d85c2576532d0fbe69078c` foi publicado e confirmado como HEAD remoto por `git ls-remote` no branch `codex/f9-browser-e2e-0057`.

Evidências: SFTP Browser/CDP `a36ea2b5-9190-49a1-ad50-62fc91973b1e` em `browser-tests/evidencias/campanhas/0233-A/remote-sftp-final-9/` (desktop/mobile, logs, audit, jobs e manifests); S3→PostgreSQL `896ffa6b-d0cd-429c-bd86-365d62e93b91`. Ver [REGISTROS/0233-A.md](REGISTROS/0233-A.md) e [RESUMOS/0233-A.md](RESUMOS/0233-A.md).

0234 Bootstrap pode começar em branch própria usando exclusivamente `rotamoto_e2e`/clusters descartáveis. Isso não autoriza acesso ao banco oficial e não declara prontidão de produção/DR.

## Estado vigente — Campanha 0233 (2026-10-16)

**0231–0233 PARTIAL; prontidão de produção/DR não declarada.** Suítes completas Restaurante/Motoboy, suite focada de backup, restore PostgreSQL descartável, sintaxe e deploy estático passaram. Auditoria confirmou vault privado, redaction, SigV4/TLS, pinagem de host key e guards. Providers seguem sem listagem/download/restore e retenção remota; o runner Browser 0231 é sintético. Linux/Docker/systemd não disponíveis; Termux compartilha UID. Nenhum destino externo ou banco oficial foi acessado.

Commits do histórico: `386c87b` (0231), `a6fc684` (0232), commit atual (0233); push de cada campanha conferido via `git ls-remote`. A Campanha 0234 pode começar em branch própria, usando somente `rotamoto_e2e` e bancos descartáveis. Sem autorização para tocar o banco oficial e sem readiness de produção.

Registro: [REGISTROS/0233.md](REGISTROS/0233.md); resumo: [RESUMOS/0233.md](RESUMOS/0233.md).

## Estado vigente — Campanha 0232 (2026-10-16)

**PARTIAL.** Templates e runbooks de runit/Termux:Boot, systemd dedicado e Docker não-root estão presentes. Suites, checks de configuração/health, scripts shell e documentação passaram. A supervisão Termux real em árvore privada foi demonstrada no run 0230; não foi repetida como novo E2E. `systemctl`, Docker e Podman não estão disponíveis no ambiente atual, e Termux:Boot não foi instalado. O processo HTTP e executor compartilham UID Android, sem isolamento equivalente ao Linux.

Registro: [REGISTROS/0232.md](REGISTROS/0232.md); resumo: [RESUMOS/0232.md](RESUMOS/0232.md). Próxima campanha: auditoria final 0233.

## Estado vigente — Campanha 0231 (2026-10-16)

**PARTIAL.** `npm test`, `test:backup-center`, sintaxe e restore em PostgreSQL descartável passaram. `sshd` local comprovou transferência SFTP sintética; S3 foi exercitado por fixture HTTP e não por provedor externo. O código atual não implementa inventário/download/restore remoto nem retenção remota, e o Browser 0231 intercepta APIs. Não há comprovação de operação offsite ou prontidão de produção.

Registro: [REGISTROS/0231.md](REGISTROS/0231.md); resumo: [RESUMOS/0231.md](RESUMOS/0231.md). Campanhas 0232 e 0233 ainda não auditadas.

## Estado vigente — Campanha 0228 (2026-10-15)

**0228 PARTIAL; produção BLOCKED.** Central administrativa PostgreSQL implementada em Configurações → Sistema → Backup e Recuperação. Browser autenticado comprovou negação de usuário comum, configuração persistida, job manual durável `QUEUED`, replay idempotente, respostas sem segredo e layout mobile sem overflow (run `a2f31638-65fe-4166-b9cc-4fecf06a0667`). Teste real em cluster PostgreSQL temporário local comprovou recovery set criptografado e restore sintético com 44 migrations até 0044, 39 tabelas RLS/FORCE, 39 policies e linha sintética recuperada (run `c202244a-bae1-48be-9ddc-0e14127cfcc3`). `npm run test:backup-center`, `npm test` nos dois apps passaram. Banco oficial, recovery set/chave real e storage externo não foram acessados. Executor independente/agendamento operacional seguem BLOCKED por ausência de UID/grupo dedicado no Termux; offsite real e restore UI ponta a ponta seguem pendentes. Restaurante `1376462` e Browser QA `b4fa927` locais, sem push. Ver [REGISTROS/0228.md](REGISTROS/0228.md). Próxima campanha não iniciada.

## Estado vigente — Campanha 0227 (2026-10-15)

**0227 PASS para auditoria e planejamento; central administrativa de backup PostgreSQL AUSENTE.** Restaurante tem export/import Local-First JSON plaintext sensível no navegador e pipeline criptografado PostgreSQL+mídia por CLI. Não existem endpoints web para backup/restore nem ligação entre o painel e o operador CLI. Inventário/verificação, retenção e restore descartável existem no runtime, mas agendamento é externo, offsite não está integrado e progresso/alertas/aprovação/RBAC específico não existem no painel. Cinco testes locais não destrutivos passaram. Nenhum banco, segredo, backup/restore real, destino externo ou agendamento foi acessado. Recovery PostgreSQL 18 sintético até 0044 é evidência histórica da 0184; estado atual do recovery set permanece não verificado. Ver [REGISTROS/0227.md](REGISTROS/0227.md). Próxima campanha não iniciada.

## Estado vigente — Campanha 0221

**0221 PASS.** Browser autenticado criou três Orders, três Deliveries e Route pela UI; cancelamento pós-coleta produziu um RETURN ao fim da rota; duas entregas pendentes foram concluídas; o Motoboy entregou fisicamente a devolução e o Restaurante confirmou o recebimento. PostgreSQL E2E confirmou `CANCELLED`, duas `DELIVERED`, RETURN `RETURNED`, custódia `RECEIVED`, uma devolução vinculada, um evento de recebimento após ACK perdido e nenhum RETURN no cancelamento antes da coleta. Run `f3478e88-6f98-4d67-9baa-675651d7ba79`; screenshots e manifesto em `browser-tests/evidencias/campanhas/0221/8968dca0-ed29-4cca-a95e-0e136d859048/`. Falhas reproduzidas eram expectativas/seletores do runner, corrigidos sem mudança de produto. Oficial `rotamoto` intocado. Ver [REGISTROS/0221.md](REGISTROS/0221.md). Próxima campanha autorizada pela sequência: 0222.

## Estado vigente — Campanha 0220

**0220 PARTIAL; produção BLOCKED.** `npm test` passou nos dois apps; logistics PostgreSQL/RLS, money/Earning, RETURN unitário, worker metrics e harness CDP passaram. O Browser 0217 confirmou, no mesmo run, dois perfis Motoboy, disputa autenticada e execução da mesma Delivery com cinco eventos únicos. A tentativa de atribuição foi HTTP autenticado, não clique nos controles Restaurante. RETURN integral de três pedidos, dois Earnings novos, outage com worker real e upgrade SW/offline não foram comprovados agora. Oficial intocado. Ver [REGISTROS/0220.md](REGISTROS/0220.md).

## Estado vigente — Campanha 0219

**0219 PARTIAL.** `test-order-money`, `test-earning-lifecycle`, `npm run test:worker-metrics` e `npm run test:logistics-postgres` passaram. Não houve conciliação Browser de duas novas Deliveries com dois Earnings de 725 centavos nem outage com worker PostgreSQL real, fila durável e endpoint de operações no mesmo run. Banco oficial intocado. Ver [REGISTROS/0219.md](REGISTROS/0219.md).

## Estado vigente — Campanha 0218

**0218 PARTIAL.** `npm test`, testes unitários de RETURN e `npm run test:logistics-postgres` passaram. Não foi executado novo Browser E2E com três pedidos criados pela UI, cancelamento após coleta, RETURN no fim de rota e recebimento bilateral. A evidência 0207 permanece histórica e não fecha esse gate. Banco oficial intocado. Ver [REGISTROS/0218.md](REGISTROS/0218.md).

## Estado vigente — Campanha 0217

**0217 PARTIAL na jornada integrada; disputa autenticada e execução canônica passaram.** Um run Chromium com três perfis criou Driver B e Order/Delivery pela UI Restaurante; leases válidos foram conferidos no PostgreSQL E2E antes de duas requisições concorrentes autenticadas. Um Driver venceu, o outro recebeu `REVISION_CONFLICT`, o replay foi `duplicate` sem nova versão e o perdedor recebeu `DRIVER_NOT_ASSIGNED`. O vencedor concluiu a mesma Delivery pela UI; PostgreSQL terminou em `DELIVERED`, versão 7, com cinco eventos únicos; a Order permaneceu visível no Restaurante. Earning positivo não foi configurado e não houve prova de disputa acionada pelos controles visuais do Restaurante ou de estado logístico explícito na projeção. Corridas de atribuição intermediárias falharam devido a bootstrap de handlers, leases expirados e interação do slider; artefatos e fixtures foram retidos. `npm run test:logistics-postgres`, `npm run test:e2e-orchestrator` e as suítes `npm test` passaram; oficial intocado. Ver [REGISTROS/0217.md](REGISTROS/0217.md).

## Estado vigente — Campanha 0215

**0215 PARTIAL; produção BLOCKED.** `npm test` nos dois apps e disputa PostgreSQL com tenant/RLS passaram. Browser atual validou origem, dois stops, markers, polyline/tile local e `secondStopConfirmed=true` em mobile; duas entregas concluíram no mapa run. Outage/outbox/ACK replay também passou em runner separado. Corrida Browser dois perfis, RETURN UI integral, dois Earnings próprios e métricas de worker durante outage permanecem parciais. Oficial `rotamoto` intocado. Ver [REGISTROS/0215.md](REGISTROS/0215.md).

## Estado vigente — Campanha 0214

**0214 PARTIAL.** Proxy isolado provou outage antes do commit, outbox preservada, readiness 200 após restauração, convergência com um evento e replay após ACK perdido sem duplicação. Liveness/503 durante a janela e workers/métricas de fila no mesmo cenário não foram exercitados. Ver [REGISTROS/0214.md](REGISTROS/0214.md).

## Estado vigente — Campanha 0213

**0213 PARTIAL.** O Browser criou duas Orders/Deliveries e Route pela UI; uma concluiu com subtotal 12.345, taxa 725, total 13.070 e Earning 725 centavos com snapshot. ACK perdido/replay não duplicou eventos. A segunda ficou `ARRIVED` offline, logo os dois Earnings e total 1.450 não foram comprovados. Ver [REGISTROS/0213.md](REGISTROS/0213.md).

## Estado vigente — Campanha 0212

**0212 PARTIAL.** Browser repetiu cancelamento, atribuição de RETURN e entrega física, mas o runner 0148 usa Order/Route de fixture e parou antes do recebimento pelo Restaurante; o manifesto ficou retido em `RUNNING`. Não houve criação dos três pedidos pela UI nem validação pré-coleta neste run. Ver [REGISTROS/0212.md](REGISTROS/0212.md).

## Estado vigente — Campanha 0211

**0211 PARTIAL.** Auditoria confirmou sequência documental legítima da 0210: `ab677d7` publicou cinco arquivos e `a621dba` corrigiu quatro; o resumo não precisava de alteração. A disputa de atribuição/aceite no PostgreSQL E2E passou com dois Drivers e replay idempotente. O Browser autenticado criou Orders/Deliveries/Route, mas o runner expirou após `ARRIVED`, antes da corrida integrada/conclusão. Banco oficial intocado. Ver [REGISTROS/0211.md](REGISTROS/0211.md).

## Estado vigente — Campanha 0200

**0200 PARTIAL; prontidão para produção BLOCKED.** Regressões npm, contratos cross-app, PG logística, isolamento tenant, concorrência e métricas por role worker passaram. As UIs criaram Orders/Deliveries/Route com geodados; o Browser não comprovou cartografia visível nem avanço ao segundo stop. Offline com SW upgrade, negócio durante outage, financeiro e RETURN Browser não foram repetidos. Restore 0184 é apenas evidência histórica nesta campanha. Banco oficial intocado. Ver [REGISTROS/0200.md](REGISTROS/0200.md).

## Estado vigente — Campanha 0199

**0199 PARTIAL.** Foi implementada leitura agregada tenant-scoped das outboxes duráveis para os workers de marketplace e logística, em transação READ ONLY e sem IDs como labels. A consulta foi validada com roles PostgreSQL worker; `npm test` nos dois apps passou. Sem endpoint/exporter, alertas e métricas próprias de retry/lease/latência, o gate operacional continua parcial. Restaurante commit local `1f19237`. Ver [REGISTROS/0199.md](REGISTROS/0199.md).

## Estado vigente — Campanha 0198

**0198 PARTIAL.** Proxy isolado confirmou liveness 200 e readiness 200→503→200 sob indisponibilidade/recuperação do PostgreSQL E2E. Não houve Order/Delivery pendente nem replay transacional durante o outage; sincronização e outbox sob falha continuam sem comprovação. Evidência local em `browser-tests/evidencias/campanhas/0198/pg-health-recovery.json`. Ver [REGISTROS/0198.md](REGISTROS/0198.md).

## Estado vigente — Campanha 0197

**0197 PARTIAL.** A disputa real em `rotamoto_e2e` resultou em um único Driver atribuído; perdedor recebeu `REVISION_CONFLICT`, aceite não autorizado foi rejeitado e replay não duplicou o evento. Manifesto/schema ficaram retidos. A criação pela UI, disputa e execução/convergência no mesmo Browser run ainda não foram provadas. Ver [REGISTROS/0197.md](REGISTROS/0197.md).

## Estado vigente — Campanha 0196

**0196 PARTIAL.** A interface autenticada criou duas Orders, Deliveries e Route de duas paradas, com origem/destinos sintéticos e sem escrita direta em coordenadas. Correção expõe stops ordenados para marker hydration; unit, suites npm e logística PG passaram. Browser confirmou markers e request de geometria, mas captura visual enquadrada e avanço ao segundo stop mobile seguem pendentes. Commits locais Restaurante `543b9c1`, Motoboy `20ad846`. Produção permanece BLOCKED por dependências anteriores. Ver [REGISTROS/0196.md](REGISTROS/0196.md).

## Estado vigente — Campanha 0195

**0195 PARTIAL; prontidão para produção BLOCKED.** Duas entregas e Route passaram pela UI autenticada, financeiro reconciliado (13070 centavos Order, 725 Earning), ACK perdido/replay idempotente, suites dos apps e PG/RLS/worker passaram. Foi corrigida cotação worker sem `commandId`. Limites: mapa sem coordenadas, reload ainda online sem sessão, RETURN UI não reexecutado, outbox sob outage não coberto e métricas incompletas. Restore sintético 0184 até 0044 verificado por metadados; DR oficial, offsite, RPO/RTO, homologação externa e hardware pendentes. Ver [REGISTROS/0195.md](REGISTROS/0195.md).

## Estado vigente — Campanha 0194

**0194 PARTIAL.** Proxy loopback no caminho do runtime para `rotamoto_e2e` comprovou liveness 200 e readiness 200→503→200 durante falha/restauração de conexão. Não foram testados outbox pendente, replay ou operação com resultado incerto sob a mesma interrupção. Evidência local `browser-tests/evidencias/campanhas/0194/pg-outage.jsonl`; ver [REGISTROS/0194.md](REGISTROS/0194.md).

## Estado vigente — Campanha 0191

**0191 PARTIAL** no gate UI+concorrência: corrida de atribuição e de aceite passou com dois Drivers/sessões no PostgreSQL E2E; Browser separado criou pedidos, entregas e Route pela UI e convergiu nos dois apps. Os dois runners ainda não compartilharam a mesma Delivery. Restaurante commit local `e67d6dd`; ver [REGISTROS/0191.md](REGISTROS/0191.md).

## Estado vigente — Campanha 0190

**0190 PARTIAL.** Suítes npm dos dois apps, segurança/logística PostgreSQL e workers 99Food passaram nos cenários listados; Browser usa evidências 0186–0189. Sanitização de logs e teste de readiness foram fortalecidos. Métricas agregadas de workers, outage real no runtime e regressão Browser integral permanecem sem prova. Produção BLOCKED por DR, homologação e validações físicas/operacionais. Ver [REGISTROS/0190.md](REGISTROS/0190.md).

## Estado vigente — Campanha 0189

**0189 PASS** para lifecycle Leaflet, sessão/logout/reauth e CSRF em desktop e mobile; **PARTIAL** para tiles/markers, pois o dataset não contém coordenadas válidas. Corrigido timeout/500 no logout reutilizando a transação autenticada. Run `39112770-f6f6-4a36-b63c-8786bff54f22`; ver [REGISTROS/0189.md](REGISTROS/0189.md).

## Estado vigente — Campanha 0188

**0188 PARTIAL.** Duas sessões PostgreSQL passaram atribuição/Offline, FIFO, retries/leases, RETURN receipt, rollback e RLS tenant. Não houve disputa same-Delivery por dois perfis Rider independentes; modelo atribui pelo Restaurante. Fixture E2E retida, sem limpeza. Sem alterações de app. Ver [REGISTROS/0188.md](REGISTROS/0188.md).

## Estado vigente — Campanha 0187

**0187 PASS para o cenário financeiro positivo pela UI.** Order 13.070 centavos, taxa 725, Earning 725 por Delivery e snapshot `payout-snapshot-v1` conciliados entre PostgreSQL E2E, Restaurante e Motoboy. Corrigida a seleção de estado canônico em pedidos. Testes de entrada inválida pela interface não foram exauridos. Restaurante HEAD local `9597087`; sem push. Ver [REGISTROS/0187.md](REGISTROS/0187.md).

## Estado vigente — Campanha 0186

**0186 PASS no upgrade PWA autenticado.** SW v43.44/v43.45 real atravessou `waiting`, fechamento e reabertura; outbox IndexedDB permaneceu e convergiu em PostgreSQL sem duplicação. Sem mudanças de produto. A análise detectou que `navigator.onLine=true` não significou backend acessível; a probe autenticada falhou até reconexão. Ver [REGISTROS/0186.md](REGISTROS/0186.md).

## Estado vigente — Campanha 0185

**0185 PARTIAL; produção BLOCKED.** Suites completas `npm test` dos dois apps, PostgreSQL E2E de tenant/domínio/RETURN/concurrency e Browser autenticado de duas entregas passaram nos cenários executados. Restore real sintético PostgreSQL 18.6 até migration 0044 passou. Permanecem sem prova: update SW com outbox, conciliação financeira completa via UI, corrida de dois aceites pela mesma entrega, mapa/logout-CSRF em ciclos mobile e desktop, outage PostgreSQL, hardware e DR oficial. Ver [REGISTROS/0185.md](REGISTROS/0185.md).

## Estado vigente — Campanha 0184

**0184 PASS somente para restore sintético isolado; DR oficial BLOCKED.** Cluster PostgreSQL 18.6 descartável restaurou backup criptografado real até migration 0044, com ledger/checksums íntegros, linha sintética recuperada, 118 índices, 803 constraints e 38/38 tabelas com RLS/FORCE. Nenhum banco/backup/chave oficial foi acessado. Mídia canônica não compôs o set; offsite, custódia independente e RPO/RTO continuam pendentes. Restaurante commit local `1938f9c`. Ver [REGISTROS/0184.md](REGISTROS/0184.md).

## Estado vigente — Campanha 0183

**0183 PARTIAL.** O lifecycle Leaflet/MapLibre foi corrigido com descarte idempotente no unload e proteção contra callbacks/timers tardios; testes unitários e suite Restaurante passaram. A exceção não apareceu no Browser autenticado posterior, e o 403 CSRF não foi reproduzido nos registros de instalação. A matriz explícita de navegação repetida, sessão e viewports 390×844/desktop não foi executada integralmente. Restaurante commit `e083d52`. Ver [REGISTROS/0183.md](REGISTROS/0183.md).

## Estado vigente — Campanha 0182

**0182 PARTIAL.** PostgreSQL E2E confirmou Earning positivo de 1.250 centavos, regra `fees-v1`, referenciação da Delivery, cancelamento pré/pós-coleta, RETURN ao fim da rota e recebimento autorizado. Concorrência com duas sessões passou para claim/atribuição/receipt, sem duplicações. Falta disputa autenticada de dois motoboys pela mesma entrega e conciliação financeira ponta a ponta pela UI (Order total, fee, repasse e Earning). Ver [REGISTROS/0182.md](REGISTROS/0182.md).

## Estado vigente — Campanha 0181

**0181 PARTIAL.** E2E autenticado criou Orders/Deliveries/Route pela UI, concluiu uma entrega, perdeu conexão na outra, encerrou/reabriu o Chromium com o mesmo perfil e preservou outbox no IndexedDB. O backend ficou inalcançável embora navigator.onLine fosse true; após reconexão/reautenticação o estado convergiu. ACK perdido após commit não duplicou eventos. Upgrade real do Service Worker com outbox pendente ainda não foi testado. Ver [REGISTROS/0181.md](REGISTROS/0181.md).

## Estado atual — Campanha 0176: convergência Restaurante (2026-10-14)

**Resultado PASS para a convergência visual da jornada coberta; produção segue BLOCKED.** Uma Order foi criada na UI Restaurante, executada pelo Motoboy até Delivery `DELIVERED` v6 e, após reload + sync autenticado, apareceu na lista do Restaurante como `Finalizada`. IDs canônicos de Order/Delivery e projeções IndexedDB/PostgreSQL foram coerentes. A falha da 0172 era corrida e condição indevida do runner; nenhuma correção de produto foi necessária. Evidência: [REGISTROS/0176.md](REGISTROS/0176.md), [RESUMOS/0176.md](RESUMOS/0176.md), sumário local de fixture 0176.

A próxima dependência aberta é a 0177: Route canônica e duas paradas ordenadas pela interface. Offline/PWA, reconciliação financeira, concorrência das operações e RETURN ainda não foram aprovados. Backup/DR, validação física e homologação comercial continuam bloqueios independentes para produção.

## Estado anterior — Campanha 0169: observabilidade (2026-10-14)

**Resultado PARTIAL.** A API compartilhada adicionou métricas agregadas em memória para API/sync, sanitização de logs e máscara de IDs em caminhos. Liveness/readiness e correlação permanecem; readiness verifica o pool usado pelo servidor. Suites completas dos apps e testes HTTP/unidade passaram. Falha PostgreSQL real, filas/workers e alertas duráveis não foram exercitados. Ver [REGISTROS/0169.md](REGISTROS/0169.md).

## Estado anterior — Campanha 0168: backup e disaster recovery (2026-10-14)

**Resultado PARTIAL.** O backup versionado passou a incluir IDs/checksums do ledger no manifesto autenticado; inventário identifica cobertura antiga/divergente e ledger alterado durante captura bloqueia a publicação do conjunto. Testes usam fake dump/cliente e chave temporária. O recovery set real conhecido até 0041 não foi aberto; 0044 é a versão atual versionada. Sem chave/artefato autorizado não houve restore real, cópia independente, retenção/agendamento ou prova RPO/RTO. Banco oficial não acessado. Ver [REGISTROS/0168.md](REGISTROS/0168.md).

## Estado anterior — Campanha 0167: offline e recuperação (2026-10-14)

**Resultado PARTIAL.** Suites automatizadas dos dois apps passaram para persistência, replay e reconciliação. A falha PWA CDP ocorreu antes de a versão anterior do Service Worker alcançar `waiting`; nenhuma operação comercial autenticada foi recuperada após 503/ACK perdido. Assim, recuperação end-to-end e convergência bilateral seguem sem comprovação. O teste de sync autenticado depende do ciclo 0166. Ver [REGISTROS/0167.md](REGISTROS/0167.md) e [RESUMOS/0167.md](RESUMOS/0167.md).

## Estado anterior — Campanha 0166: ciclo completo de entrega (2026-10-14)

**Resultado PARTIAL.** `npm test` passou no Restaurante e Motoboy; PostgreSQL E2E de logística passou com rollback em `rotamoto_e2e`. Chromium/CDP em perfil descartável comprovou criação de pedido próprio pela UI apenas em IndexedDB local. A sessão era offline/anônima; não há prova de envio ao PostgreSQL, despacho, aceite, coleta, rota, chegada, conclusão ou convergência bilateral. Nenhum Order/Delivery/status foi pré-semeado. Nenhum acesso ao banco oficial ou alteração no Motoboy/Browser QA ocorreu.

Registro: [REGISTROS/0166.md](REGISTROS/0166.md); resumo: [RESUMOS/0166.md](RESUMOS/0166.md). Próxima campanha sequencial: 0167.

## Estado anterior — Preparatória 0165-P: PostgreSQL oficial e publicação Git (2026-10-14)

**Resultado: PASS para diagnóstico estrutural e publicação das branches; banco sem alterações.** A conexão read-only ao PostgreSQL 18.6 confirmou `rotamoto` com ledger consistente de 0001 a 0044 e checksums iguais às migrations versionadas. Não há migrations pendentes nem divergentes.

- Estrutura consultada: 47 tabelas, 118 índices válidos, zero constraints não validadas; 38 tabelas com RLS e FORCE, 38 policies. As roles verificadas não têm SUPERUSER, CREATEDB, CREATEROLE ou BYPASSRLS. `rotamoto_app` conectou em read-only. Não foram lidos registros de domínio nem alterados grants.
- `npm test` passou nos dois aplicativos; contrato cross-app e sintaxe dos JS alterados passaram. PostgreSQL E2E de logística, tenant/RLS e limiter 99Food passaram somente em `rotamoto_e2e`; fixtures com escrita ficaram manifestadas e retidas.
- Restaurante remoto `codex/setup-workflow`: `dfff2a7c41ec53024463a14dc365b193af807619` → `f3165f1cd113de10a10fb4817e728ae84fbabc1c`. Motoboy remoto `codex/setup-workflow`: `6cce24d71fb7bcfb8777cbc6c89c4a76278eb2e2` → `baf00f788edf08bf7f555fc155068a4c5b24ba4f`. Pushes normais, sem divergência ou force. Browser QA não foi alterado.
- RLS tem nove tabelas sem ativação no baseline, além das 38 com RLS/FORCE; não se alterou a política. A role `rotamoto_auditor` não conseguiu inventariar o schema, então catálogo/ledger foram lidos com `rotamoto_migrator` já configurada, sem ampliar privilégios.
- **Readiness é estrutural, não operacional/produção.** A confirmação de 0044 não atualiza a evidência do recovery set conhecido, que cobre somente até 0041. Backup/restore atual, cópia independente, retenção/agendamento, RPO/RTO, hardware e homologação continuam conforme pendências da Campanha 0165.

Registro: [REGISTROS/0165-P.md](REGISTROS/0165-P.md); resumo: [RESUMOS/0165-P.md](RESUMOS/0165-P.md). Resultado de continuidade da campanha principal 0165 permanece PARTIAL e `PRODUCTION_READINESS=BLOCKED`. Não iniciar 0166 automaticamente.

## Estado atual — Campanha 0165: estabilidade operacional e readiness (2026-10-14)

**Resultado: PARTIAL; `PRODUCTION_READINESS = BLOCKED`.** `npm test` completo passou no Restaurante e Motoboy. Browser/CDP autenticado comprovou cancelamento pós-coleta, RETURN ao fim da rota, handover do Motoboy, recebimento autorizado no Restaurante e retry após resposta 503 perdida. O runner preparou Order/Delivery/paradas antes da UI; ciclo próprio completo começando pela interface sem pré-semeadura não foi executado.

- PostgreSQL E2E exclusivamente em `rotamoto_e2e`: guardas, logística transacional, tenant/RLS, workers, rate limit 99Food e runtimes marketplace passaram. `status --e2e` confirmou 44 migrations, 0001–0044, checksums válidos; PostgreSQL 18.6 e 38 tabelas com RLS+FORCE. `rotamoto` não acessado.
- Browser: `../browser-tests/evidencias/campanhas/0165/return-receipt-01/`; seis screenshots 390×844, `summary.json` e `trace.jsonl`. `RETURNED/RECEIVED`, uma confirmação e nenhum comprovante fictício. Quatro 404 são rotas não registradas no harness, sem defeito do produto confirmado.
- Manifests desta execução ficaram retidos. Dois runners de provider geraram labels fixos antigos (`0160`/`0153`); manifests `e9b18d07-8c71-4954-8301-b2a5b3783958` e `ed52d3d1-26f2-4d15-adc8-5e2e4ec9593a` preservados sem edição.
- Suites financeiras de Order money/Earning passaram, mas reconciliação financeira cross-app integral não foi medida. iFood/Keeta/99Food foram somente sintéticos; sem credenciais, sandbox ou chamadas comerciais.
- Upgrade SW/outbox sintética 0164 é evidência anterior para os mesmos arquivos; em 0165 não se executou sync autenticado após reabertura. `adb devices` vazio; GPS/câmera/QR/impressão físicos sem teste.
- Recovery set 0154 de 317.563 bytes e dump incompleto 0153 de 313.236 bytes continuam presentes. Restore/verificação histórica cobre 0041; E2E atual em 0044. Nenhuma chave acessada, backup atual ou restore realizado. Cópia externa, custódia, retenção/agendamento e RPO/RTO sem prova.
- Processos PostgreSQL/nginx/PHP-FPM visíveis; alertas, health monitorado e suporte não exercitados. Telemetria térmica não respondeu e `/proc/loadavg` estava inacessível; não foi executada carga prolongada acima de 0164.
- Apps sem alterações/commits: Restaurante `f3165f1cd113de10a10fb4817e728ae84fbabc1c`, Motoboy `baf00f788edf08bf7f555fc155068a4c5b24ba4f`. Browser QA só evidências locais; histórico atualiza cinco documentos.

Gates: `RETURN_CANCELLATION`, `ACK_REPLAY_IDEMPOTENCY`, `TENANT_RLS_SECURITY` e `WORKER_RESILIENCE` PASS nos cenários executados; ciclo integral, offline, finanças, concorrência sustentada, PWA operacional, monitoramento e regressão cross-app PARTIAL; hardware Android, homologação provider, DR e produção BLOCKED. Detalhes em [REGISTROS/0165.md](REGISTROS/0165.md) e [PENDENCIAS.md](PENDENCIAS.md). Não iniciar 0166 automaticamente.

## Estado atual — Campanha 0164: performance, concorrência e PostgreSQL (2026-10-14)

**Resultado: PARTIAL.** Benchmarks sintéticos autenticados até dez clientes e regressões PostgreSQL/worker passaram em seus escopos. Não houve ganho de produto atribuível a uma alteração funcional; portanto, nenhuma otimização de aplicação/schema foi aplicada. O PostgreSQL oficial `rotamoto` não foi acessado.

- API E2E em `rotamoto_e2e`: duas fases de 57 requisições, dez sessões independentes em dois tenants e tiers 1/3/5/10; zero erros. No tier 10, p95 179,09 ms e 160,81 ms na repetição aquecida. Perfil, dataset e percentis em [REGISTROS/0164.md](REGISTROS/0164.md) e `../browser-tests/evidencias/campanhas/0164/a092c819-438d-4455-8088-e22d85698205/postgres-api-benchmark.json`. Rodadas curtas não provam carga sustentada.
- Plano PostgreSQL usou `domain_records_tenant_entity_updated_idx`, execução ~1 ms e estimativa 1/125 para tenant recém-criado; possível efeito de estatística pré-fixture permanece hipótese. Sem `ANALYZE`, DDL, migrations ou alteração de parâmetros.
- Worker/limiter concorrentes, tenant/RLS e suites completas dos dois apps passaram. Fixtures sintéticas manifestadas ficaram `RETAINED`, incluindo auditoria append-only; nenhum resíduo ou schema foi removido.
- Chromium/CDP: quatro viewports nos dois apps, sem overflow; sem erros de console ou HTTP inesperados. O bloqueio de Service Worker da 0163 foi reproduzido como falha de cabeçalho do runner (`no-store` em assets) e corrigido no Browser QA. Upgrade de ambos os workers preservou entrada sintética pendente em IndexedDB após reabertura. Não representa reconexão real com backend.
- IndexedDB bruto: 1.000 registros×5 em database novo no perfil Chromium isolado; leituras/escritas mensuradas, sem equivalência à lógica de outbox. UI com lista longa autenticada, estabilidade de memória, locks sob carga sustentada e offline real permanecem sem comprovação.
- Restaurante `codex/setup-workflow`: commit local `f3165f1cd113de10a10fb4817e728ae84fbabc1c` (benchmark/manifestos), sem push. Motoboy sem alteração, HEAD `baf00f788edf08bf7f555fc155068a4c5b24ba4f`. Browser QA sem commit/push. Histórico autorizado será publicado somente com os cinco documentos.
- Gates: `CONCURRENCY_10_CLIENTS`, `TENANT_ISOLATION`, `SYNC_IDEMPOTENCY` (cenários executados), `PWA_WORKER_ACTIVATION` e `PWA_UPGRADE_RECOVERY` (fixture sintética) PASS; API/PostgreSQL performance, reconexão offline, IndexedDB, UI, memória, regressão cross-app e integridade global PARTIAL.

Não declarar capacidade de produção. Próximas medições devem ampliar duração/rodadas e incluir locks, operações de escrita, sync/reconexão e interface autenticada com dados sintéticos. A Campanha 0165 não foi iniciada.

## Snapshot anterior — Campanha 0163: Android, PWA e acessibilidade (2026-10-14)

**Resultado: PARTIAL.** Corrigida a ausência de manifesto PWA no Restaurante; suites completas Restaurante/Motoboy e isolamento PostgreSQL E2E passaram. Chromium/CDP percorreu quatro viewports e navegação local; o pedido foi criado pela UI e ficou apenas no IndexedDB local. A atualização persistente dos Service Workers ficou BLOCKED, o ciclo bilateral completo não foi alcançado e não havia dispositivo Android conectado. Não há declaração WCAG integral nem prontidão de produção.

- Browser/CDP isolado: 360×800, 390×844, 412×915 e 1365×900, sem overflow; 10 destinos do Restaurante e seis abas do Motoboy ativos; nenhum erro de console ou HTTP inesperado. Capturas e runner em `../browser-tests/evidencias/campanhas/0163/9f73bda6-d3d0-4a29-9d9b-61702c3d9c18/` e `../browser-tests/campaign-0163-mobile-pwa.cjs`.
- Pedido local de UI `QA0163-2e1c6e83` salvo como `AGUARDANDO/CREATED`, `sync=local`. Stub de sessão respondeu 401; APIs indisponíveis responderam 503. Nenhuma etapa de atribuição, aceitação ou entrega foi iniciada no Motoboy.
- Restaurante agora declara manifesto PWA com ícones 192×192/512×512 e inclui os recursos no shell cache v43. Chromium leu manifesto/ícones (200); os workers antigos v42/v43.44 ficaram em `installing`, sem controlar a página. Não houve teste de outbox durante upgrade, instalação via prompt ou recuperação offline real.
- `npm test` completo passou nos dois apps; `test:e2e-tenant-isolation` passou em `rotamoto_e2e`, sem acesso a `rotamoto`. Manifesto fixture retida `a724e2f6-baad-40d1-a517-0354b530ff98` permanece intacta e tem metadado legado `campaign=0160`.
- Restaurante `codex/setup-workflow`: commit local `5667fc71cd523d93c9ca651ba709b28ed682d021`; Motoboy sem alteração, HEAD `baf00f788edf08bf7f555fc155068a4c5b24ba4f`; nenhum push nos aplicativos. Browser QA somente local.
- A checagem de controles foi heurística: zero botões sem nome e zero campos visíveis sem label; Tab moveu foco no Restaurante, mas permaneceu no `body` ao final da rota de Ajuda do Motoboy. Sem axe, contraste/leitor de tela, orientação landscape ou teclado virtual.
- `adb devices -l` sem dispositivos; nenhum teste físico GPS, câmera/QR, impressão, suspensão ou PWA Android. Sem alterações no Android.
- Gates: `NAVIGATION_UX` PASS no escopo; `POSTGRES_SECURITY` PASS em E2E; `MOBILE_RESPONSIVENESS`, `ACCESSIBILITY_WCAG`, `PWA_INSTALLATION`, `OFFLINE_RECOVERY`, `FULL_DELIVERY_BROWSER_E2E` e `CROSS_APP_REGRESSION` PARTIAL; `PWA_UPGRADE`, `ANDROID_GPS`, `ANDROID_CAMERA_QR`, `ANDROID_PRINTING`, `PHYSICAL_DEVICE_VALIDATION` BLOCKED.
- Restaurante: correção PWA/testes em commit local; Motoboy sem alterações/commit; Browser QA apenas runner/evidências sem push. Histórico publica somente os cinco documentos permitidos na branch autorizada.

Registro: [REGISTROS/0163.md](REGISTROS/0163.md); resumo: [RESUMOS/0163.md](RESUMOS/0163.md). Próxima campanha indicada: 0164; não iniciada.

## Registro anterior — Campanha 0162: auditoria SAST/SCA e segurança Full Stack (2026-10-14)

**Resultado: PARTIAL; nenhuma vulnerabilidade explorável foi confirmada nos cenários revisados.** `npm audit` reportou zero advisories nos dois lockfiles; as suites completas dos apps, PostgreSQL E2E autenticado e Browser/CDP bilateral passaram no escopo executado. SAST dedicado não estava instalado; o scanner manual foi direcionado e não substitui análise semântica integral. A prontidão de produção não foi aprovada.

- Restaurante `codex/setup-workflow`: SHA `8e944f9011aa91f333da6e0bfdfea0082e29e76d`, sem alterações nesta campanha. Motoboy `codex/setup-workflow`: SHA `baf00f788edf08bf7f555fc155068a4c5b24ba4f`, sem alterações. Histórico será publicado somente com os cinco documentos autorizados.
- Segurança PostgreSQL somente em `rotamoto_e2e`: consulta `BEGIN READ ONLY` mostrou 47 tabelas, 38 com RLS/FORCE e policy única; roles consultadas sem flags privilegiadas. O teste `test-domain-sync-postgres.js` concluiu tenant A/B, CSRF, sessão e RETURN com transação revertida. `rotamoto` não foi acessado.
- Browser/CDP `campaign-0149-tenant-security.cjs`, campanha etiquetada 0162, terminou PASS em viewport 390×844 nos dois apps: negativas de sessão/CSRF, race cross-tenant negada, recebimento autorizado e retry após 503 com um único evento. Manifesto `e472b65c-e906-4506-afed-057329f06f8a` está `RETAINED`; evidências locais em `../browser-tests/evidencias/campanhas/0162/security-fullstack-01/`. O runner não instrumentou erros de console; esse item não foi medido.
- Webhooks: verificações de assinatura/raw body e identificador de replay passaram em testes sintéticos locais. A paridade de runtime completa por provider e homologação externa não foram exercitadas. Nenhum segredo comercial, chave de backup ou dado do banco oficial foi acessado.
- Gates: SAST PARTIAL; SCA PASS; auth/session PASS; RBAC/tenant PASS; PostgreSQL RLS PASS em E2E; webhook provider PARTIAL; sync replay PASS; segredos PASS no conjunto examinado; regressões cross-app PASS; Browser security PASS no cenário; `SECURITY_READINESS` PARTIAL.
- Pendências P1: SAST local suportado/fixado em ARM64; ampliar DAST por endpoint/role; completar runtime de webhooks dos três providers com fixtures e manifestos. Permanecem onboarding/homologação externa, testes físicos Android/GPS/câmera e pendências de continuidade/backup.

Registro detalhado: [REGISTROS/0162.md](REGISTROS/0162.md); resumo: [RESUMOS/0162.md](RESUMOS/0162.md). Não iniciar automaticamente Campanha 0163.

## Estado atual — Campanha 0161: modularização incremental (2026-10-14)

**Resultado: PARTIAL.** O módulo de sync do Restaurante recebeu uma extração pequena e testada: a validação de envelope/protocolo foi separada da coordenação transacional de `sync-service.js`. Exportações, protocolo v1, autoridade de escrita, RLS, transações, eventos e IndexedDB foram mantidos.

- **Antes/depois:** `sync-service.js` 1.021→962 linhas; novo `sync-validation.js` 72 linhas. O total de linhas cresceu 13 e não se afirma benefício por redução de tamanho. Um gráfico estático de 70 arquivos backend encontrou zero ciclos; `sync-validation.js` não tem imports e é usado apenas pelo serviço.
- **Caracterização:** teste isolado passou antes e depois da extração: limite/forma do envelope, IDs, device, coleções permitidas, credenciais, contagem, eventos e erros v1. Exportações públicas (`SyncError`, `validatePacket`, `ENTITY_ARRAYS`) continuam em `sync-service.js`.
- **Regressões:** `npm test` completo dos dois apps, `npm run test:sync`, paridade cross-app, guards, PostgreSQL tenant/RLS, domínio/sync e logística passaram. PostgreSQL somente `rotamoto_e2e`; `test-domain-sync-postgres` e logistics usaram transação revertida; fixtures comprometidas ficaram manifestadas/retidas.
- **Browser:** Chromium/CDP bilateral em 390×844 percorreu sync de eventos, RETURN e recebimento após HTTP 503. OperationResults confirmaram eventos `DeliveryEvent` como aceitos. Evidências locais em `../browser-tests/evidencias/campanhas/0161/sync-validation-browser/`; manifesto `eed0d20e-c4ee-4a0a-821a-4ce6d22a5d3f` retido.
- **Desempenho:** microbenchmark da função pura (3.000 chamadas, mediana de cinco) 95,60 ms antes e 96,26 ms depois. Sem ganho demonstrado; não representa latência da API.
- **Motoboy:** sem alterações. Seus módulos de execução, navegação, armazenamento e reconciliação existentes passaram. Extração do estado global/DOM de `app.js` foi adiada por falta de fronteira segura caracterizada.
- **Commits:** Restaurante local `8e944f9011aa91f333da6e0bfdfea0082e29e76d`, sem push. Motoboy sem commit, HEAD `baf00f788edf08bf7f555fc155068a4c5b24ba4f`. Browser QA sem publicação; preservou runners/evidências anteriores.
- **Gates:** arquitetura PARTIAL, contrato PASS, cross-app sync PASS, PostgreSQL security PASS, Browser PASS no fluxo exercitado, persistência offline PASS no escopo das suites, manutenção PARTIAL.

Riscos arquiteturais remanescentes: `app.js` de ambos os aplicativos continua grande; `sync-service.js` ainda combina autorização, validação de entidades, transações, eventos e projeções. A divisão desses fluxos foi adiada até haver testes de caracterização por responsabilidade. Registro completo em [REGISTROS/0161.md](REGISTROS/0161.md); resumo em [RESUMOS/0161.md](RESUMOS/0161.md). Não iniciar automaticamente Campanha 0162.

## Estado atual — Campanha 0160: revisão final e próximo ciclo (2026-10-14)

**Resultado: PARTIAL; prontidão para produção BLOCKED.** A suíte completa dos dois aplicativos passou. PostgreSQL E2E, runner de concorrência protegido e Browser cobriram segurança tenant, workers, providers sintéticos, RETURN bilateral, IndexedDB crash/restart e mapa local em desktop/mobile. O runner de concorrência que removia seu sandbox foi corrigido para manifestar e reter; o runner legado de rollback de migrations agora é bloqueado antes de conectar ao banco compartilhado.

- **Branches/HEAD iniciais:** Restaurante `codex/setup-workflow` `a3fb1131ce9e1a9c548d16974cb3a509e5d89bd5`; Motoboy `codex/setup-workflow` `baf00f788edf08bf7f555fc155068a4c5b24ba4f`; Histórico autorizado `8ba1ac8905db59aa4432b2d765eb54173cbb85f5`; Browser QA `eb5d082e2f1aa44fe5f56a79a80c82eac1179362`. Nenhum banco oficial foi acessado.
- **Runners:** disponibilidade/concorrência agora usa schema `campaign0160_<UUID>`, manifesto atômico antes da primeira gravação e retenção sem DROP; 65 checks passaram em duas sessões. Manifesto `13875be8-74ac-4573-8b47-5c0b6761d9f4`. `test:postgres-migrations` contém rollback/DELETE e foi bloqueado por guard antes de abrir conexão; requer banco descartável independente.
- **Fixtures e resíduo:** somente catálogos do schema `campaign0112_6017…` foram lidos em `rotamoto_e2e` read-only: 41 tabelas, 108 índices, 741 constraints, 33 tabelas RLS/FORCE, trigger append-only de auditoria habilitada. Origem não provada, conteúdo não consultado, schema preservado.
- **Browser:** retorno bilateral com HTTP 503/replay terminou RETURNED/RECEIVED, um evento de confirmação e zero provas fictícias. Outbox local sobreviveu reload/SIGKILL; mapa usou 9 tiles locais interceptados. O ciclo próprio de pedido completo por Browser e upgrade PWA com cache antigo não foram executados, portanto gates PARTIAL.
- **Cobertura:** matriz 0151–0160 mantém 1 RESOLVED, 9 PARTIAL, 0 OPEN no status de objetivo; riscos específicos continuam abertos. Backlog 0161–0165 está priorizado em [PENDENCIAS.md](PENDENCIAS.md).
- **Backup/continuidade:** conjunto conhecido é antigo (snapshot até 0041, apesar do schema 0044 descrito no registro 0154). Cópia externa, snapshot atual, custódia independente, agenda, retenção e RPO/RTO sem comprovação. A declaração de chave no Google Drive não foi verificada; não se presume que o backup esteja nesse destino.
- **Commits:** Restaurante tem alterações locais nos cinco runners de teste, sem push; Motoboy sem alterações; Browser QA com evidências locais preservadas, sem push. O histórico publica exclusivamente os cinco documentos autorizados desta campanha.

Gates completos, evidências reproduzíveis e limites em [REGISTROS/0160.md](REGISTROS/0160.md) e [RESUMOS/0160.md](RESUMOS/0160.md). Não iniciar automaticamente Campanha 0161.

## Estado atual — Campanha 0159: auditoria consolidada de regressão (2026-10-14)

**Resultado: PARTIAL; prontidão para produção não aprovada.** As suites completas dos dois aplicativos passaram. Os testes de PostgreSQL, Browser e adapters exercitaram isolamento, providers, 99Food e o ciclo bilateral de RETURN. Foram corrigidos um detalhe visual ilegível e um atalho de teste PostgreSQL sem URLs E2E.

- **Restaurante:** detalhe do pedido externo agora separa rótulos e valores; shell atualizou a folha offline (`styles.css?v=0159.1`, cache `v42`). `test:logistics-postgres` agora aponta somente para `rotamoto_e2e`. Commit local `a3fb1131ce9e1a9c548d16974cb3a509e5d89bd5`, sem push.
- **Motoboy:** suite completa passou; branch sem alterações, HEAD `baf00f788edf08bf7f555fc155068a4c5b24ba4f`. Browser confirmou RETURN concluído e mapa Leaflet com tiles locais sintéticos, não GPS físico.
- **PostgreSQL:** `rotamoto_e2e` read-only após testes: ledger 44/checksums 0001–0044 íntegros, latest 0044; 38/38 tabelas com RLS/FORCE; `audit_log` FORCE e trigger append-only ativos; roles consultadas sem atributos administrativos. Nenhum acesso ao `rotamoto`.
- **Browser:** CDP desktop/mobile; tenant A/B, CSRF/anônimo, lista local/externa, 503/retry e recebimento de RETURN; a rota de devolução foi inserida depois das duas entregas existentes e houve um evento de recebimento. Testes de mapa e outbox browser passam com recursos locais sintéticos. GPS, câmera, Android físico, tiles reais e todos os formulários/telas não foram validados.
- **Correção de preservação:** o runner `test:availability-concurrency-e2e` removeu por teardown seu schema sandbox recém-criado e dados sintéticos/audit desse sandbox, contra a restrição da campanha. Não repetimos. Uma consulta posterior encontrou um schema residual `campaign0112_6017…` de propriedade `rotamoto_migrator`, origem/conteúdo não verificados; ficou intacto. Este desvio impede declarar PASS total de preservação.
- **0158:** operador declarou guardar uma cópia da chave no Google Drive; não verificamos, acessamos ou expusemos chave alguma, nem presumimos que o recovery set esteja lá. Backup externo do artefato, snapshot atualizado, custódia, agenda e RPO/RTO continuam pendentes.
- **Matriz:** [PENDENCIAS.md](PENDENCIAS.md) mantém objetivos planejados e execução real separados. Matriz original: 1 RESOLVED, 8 PARTIAL, 1 OPEN. Campanhas complementares 0161–0165 preservadas. 0160 segue OPEN e não foi iniciada.

Evidências, IDs de fixtures, comandos, limites, incidente de teardown e recomendação de 0160 em [REGISTROS/0159.md](REGISTROS/0159.md) e [RESUMOS/0159.md](RESUMOS/0159.md). Histórico 0158 preservado logo abaixo; não declarar prontidão de produção.

## Estado atual — Campanha 0158: backup, restauração e continuidade (2026-10-14)

**Resultado: PARTIAL.** Um recovery set criptografado da Campanha 0154 foi autenticado e restaurado em cluster PostgreSQL 18.6 descartável. O snapshot contém migrations 0001–0041; a documentação 0154 registra avanço do schema até 0044. O banco oficial `rotamoto` não foi acessado nesta campanha e não se afirma sua versão atual. A recuperação isolada do snapshot foi comprovada; a recuperação de desastre atual e independente ainda não.

- **Backup e inventário:** `BACKUP_INTEGRITY PASS`. Um set completo foi inventariado, SHA-256/HMAC/AES-GCM/manifesto/mídia validados. O dump avulso de 0153 continua retido como incompleto. Foi implementado inventário read-only no Restaurante, sem rotina de exclusão ou limpeza.
- **Restore:** `ISOLATED_RESTORE PASS`. Restore em cluster isolado com PostgreSQL 18.6, migrations/checksums 0001–0041 correspondentes, RLS/FORCE e trigger append-only ativos, 0 constraints/índices inválidos. A operação medida durou 3,448 s entre eventos auditados, excluindo startup e retorno de serviço; não é RTO.
- **Segurança e bancos:** `rotamoto_e2e` exclusivamente para consultas e testes; ledger com 44 migrations, 38/38 tabelas RLS/FORCE e `audit_log` protegido. Nenhum DDL, backup/restore, escrita, privilégio, limpeza ou acesso ao oficial `rotamoto`. Roles operacionais e serviços preservados.
- **Continuidade:** runit mostrou PostgreSQL/nginx/PHP-FPM ativos e sshd down; nenhum serviço reiniciado. Não há agendamento de backup instalado. Chromium/CDP 390×844 provou que uma outbox sintética pendente em cada app sobrevive reload e encerramento SIGKILL/restart; Android force-stop, perda elétrica e recuperação de host não foram testados.
- **Gates:** backup, restore isolado, segurança do snapshot e cobertura da matriz PASS; serviço, IndexedDB/sync e automação PARTIAL; `DISASTER_RECOVERY_READINESS BLOCKED` por ausência de cópia off-device, custódia independente, objetivos RPO/RTO e snapshot atualizado.
- **Matriz 0151–0160:** atualizada em [PENDENCIAS.md](PENDENCIAS.md), separando objetivos originais das campanhas realmente executadas. 0159 regressão consolidada e 0160 revisão final permanecem OPEN; não foram classificadas como bloqueadas por falta de documentação. Campanhas complementares 0161–0165 mantidas.
- **Próximas ações prioritárias:** decidir destino/frequência/retenção/custódia; produzir e restaurar cópia atual após schema 0044 em campanha autorizada; definir e medir RPO/RTO; testar recuperação de app/serviços e Android físico.

Evidências, comandos, limites e procedimentos em [REGISTROS/0158.md](REGISTROS/0158.md) e [RESUMOS/0158.md](RESUMOS/0158.md). Restaurante teve alteração local de inventário/runbook; Motoboy não foi alterado; Browser QA contém apenas runner e evidências locais. Histórico autorizado será publicado com somente os cinco documentos da campanha. Não iniciar automaticamente Campanha 0159.

## Estado atual — Campanha 0156: API e mapa Motoboy (2026-10-14)

**Resultado: PARTIAL.** A causa do p95, a divergência do plano e o mapa vazio foram investigados. A API eliminou duas consultas redundantes e mostrou uma redução em uma rodada comparável, mas a latência variou muito entre fases no Termux. O mapa agora renderiza com Leaflet, tiles locais controlados e marcador nos viewports testados.

- **API:** 10 sessões independentes em dois tenants; pool 5. Comparação pré/pós-correção, 125 Orders/tenant: p95 497,31→352,45 ms; p99 504,63→362,03 ms; 24,40→33,50 req/s; 11→9 consultas/solicitação. Outro ensaio chegou a p95 567,68 ms; não há prova de desempenho sustentado. Elevar o pool a 10 removeu a espera pelo pool, mas não melhorou o p95 em relação ao pool 5 depois do aquecimento; limite de produção manteve-se 5.
- **Plano PostgreSQL:** com 250 Orders por tenant, estimativa 1/250 antes de ANALYZE e 209/250 depois. O índice tenant/entity existente executou em ~1,3 ms. Evidência aponta estatísticas atrasadas da fixture; nenhum índice ou schema foi modificado. Operações limitadas a rotamoto_e2e.
- **Mapa:** causa era vendor/leaflet/leaflet.js ausente do HTML, embora app.js exigisse window.L. Leaflet foi incluído e o cache offline avançado para v43.45. Chromium/CDP exibiu 9 tiles SVG locais, atribuição explicitamente marcada como sintética e marcador em 1365×900 e 390×844; sem overflow ou erros JS/HTTP. GPS físico e tiles do provider real não foram testados.
- **Regressões:** npm test Restaurante e Motoboy passaram; identidade HTTP/PG, sync/RETURN, isolamento RLS (47 tabelas, 38 políticas FORCE), Browser E2E de lista/filtro/mapa desktop/mobile passaram. Fixtures rotamoto_e2e foram identificadas e retidas, sem limpeza. Banco oficial não acessado.
- **Gates:** API_PROFILING PASS; API_CONCURRENCY PARTIAL; POSTGRES_QUERY_PLAN PASS; MOTOBOY_MAP_RENDER PASS; BROWSER_E2E PASS; SECURITY_REGRESSION PASS; PERFORMANCE_COMPARISON PARTIAL.

HEAD inicial: Restaurante 4aa0a7c; Motoboy b2d2233. HEAD final local: Restaurante cc0008f6479454aa82992f9ae5587de93262c7a8; Motoboy baf00f788edf08bf7f555fc155068a4c5b24ba4f. Ambos sem push. Histórico publicado por fast-forward em origin/codex/f9-browser-e2e-0057; Browser QA permanece local. Consulte REGISTROS/0156.md, RESUMOS/0156.md e evidências em ../browser-tests/evidencias/campanhas/0156/. Não iniciar Campanha 0157.

## Registro histórico — Campanha 0154: backup e finalização 99Food (2026-10-14)

**Resultado geral: PASS. Schema oficial de desenvolvimento `rotamoto`: 0044. `READY_FOR_EXTERNAL_HOMOLOGATION = YES` para iniciar homologação técnica externa; aceite comercial não executado.** A fotografia da 0153 foi atualizada sem apagar seu diagnóstico original.

- **Backup/restore:** `BACKUP_INTEGRITY PASS`, `ISOLATED_RESTORE PASS`. O dump incompleto da 0153 continua preservado e não foi restaurado. Novo recovery set `bcc5cb76-1c66-46db-911f-5a498967de65`, SHA-256 do payload PostgreSQL `a95b5321405104bef36046c7bfbdef58e032a0d43068c74b7dcddd76f353068a`, verificação HMAC/SHA e restore isolado aprovados. A role `rotamoto_backup` não alterou privilégios operacionais. Cópia offsite/agendamento e RPO/RTO ainda não definidos.
- **Migrations oficiais:** a role migradora confirmou ledger/checksums 0001–0041, incluindo 0041 `c75063f833da16a8efdd2e8d448bf1c7c3aee7e360be8d9e1f12397d15251a9c`; aplicou somente 0042 (`ad036400035b8c03cbb92d9254d07fd8681ced0c06fcf325cb1678c06cdac160`), 0043 (`35a9f9d297d6010c0704b487d85fb735ab96db0a0c8517385c4b31936be1b189`) e 0044 (`ac5f82463dd933657f4c4d921dc4dab2684437fe5e9163bf90c8750e55c28a95`). Resultado pós-migração: 0044, sem pendências; constraints/indexes validados; RLS/FORCE e grants mínimos conferidos; `audit_log` FORCE RLS e append-only preservados.
- **99Food:** rate limiter PostgreSQL app/loja/operação validado com dois workers/sessões, concorrência entre tenants, Retry-After e recuperação pelo estado persistido. Runtime, tokens protegidos/lease, webhook, inbox/outbox, lista unificada e comandos passaram nos testes sintéticos locais. Nenhum pedido comercial ou requisição externa foi executado.
- **Evidência:** `npm test` completo Restaurante e Motoboy; `npm run test:postgres` exclusivamente em `rotamoto_e2e`; testes 99Food protocol/runtime/rate-limit; Browser Chromium/CDP desktop e 390×844 mobile. `pg_amcheck` suplementar foi bloqueado por autenticação do CLI, mas backup autenticado e restauração real passaram.
- **Pendências:** onboarding 99Food (credencial, sandbox, whitelist, certificação e aceite comercial), homologação comercial iFood/Keeta, cópia offsite/custódia separada da chave e agendamento/RPO/RTO. Nenhuma delas invalida a recuperação isolada comprovada ou prontidão técnica interna.
- **Versionamento:** Restaurante local `df82a4f724ce5566a21203464f525ad61242a5ec`; Motoboy inalterado em `ded20e37dfc9c96b472bd4e1e5d5bd2ba5b037f0`; Browser QA sem commit/push em `eb5d082e2f1aa44fe5f56a79a80c82eac1179362`. Histórico publicado em `475e49037fd053bec16588ffaf51d112651b6596` na branch autorizada.

Evidências, IDs de fixtures, comandos, checksums, limitations e classificação por gate: [REGISTROS/0154.md](REGISTROS/0154.md). Matriz atualizada: [PENDENCIAS.md](PENDENCIAS.md), seção 0154. Não iniciar Campanha 0155.

## Registro histórico — Campanha 0152: contrato e integração 99Food (2026-10-14)

**Resultado: PARTIAL.** O portal oficial foi pesquisado; um adapter local do 99Food Protocol (Recommended) valida assinatura webhook, IDs Long, envelope, subconjunto dos estados/fulfillment e operações de pedido com transporte fake. A UI descreve precisamente o estado. Runtime/persistência 99Food permanece desabilitado; não declarar homologação nem prontidão externa.

- **Fontes oficiais:** páginas próprias do portal 99Food (webhook 1981, order detail 1983, assinatura 1925, token 1929/1931, limits 1923, requirements 1889/1891), perfil 99Food no Open Delivery e docs Open Delivery V1.7.0 estável/V2.0.0-rc; URLs e diferenças em [REGISTROS/0152.md](REGISTROS/0152.md) e `repos/rota-moto-restaurante/docs/integrations/99FOOD.md`.
- **Implementado local:** parser lossless Long, assinatura de requests/webhooks, normalização inicial de Order/status/fulfillment, detalhe, confirm/ready/delivered self-delivery/cancelamento/cancel-request/refund-request. `canonicalOrder` só recebeu branch 99Food. Nenhuma Delivery/QR/motoboy é gerada.
- **Runtime bloqueado internamente:** migration 0035, runtime e worker limitam provider a iFood/Keeta; handler 99Food permanece 503. 99Food não tem config de secret/app store, route, inbox/outbox, processamento, projeção ou comandos persistentes. Não fizemos migration/DDL.
- **Protocolos:** 99Food Protocol é escolhido para o adapter. Open Delivery é outra família, com OAuth e polling/ack; não foi misturada ou ativada sem confirmar qual foi provisionada à aplicação. Perfil de aderente lista Logistics “in development”; sem quote/dispatch/tracking público comprovado.
- **Testes:** `npm test` completo Restaurante e Motoboy PASS; teste novo de protocolo, integração/adapters existentes PASS. PostgreSQL runtime e worker E2E PASS em `rotamoto_e2e` para regressões atuais; não exercitam provider 99Food. Browser Chromium/CDP PASS para lista unificada + configurações mobile 390 px, Pedido externo sem Delivery/QR.
- **Fixtures:** manifests do runtime `12e9cbc0-4c5b-414d-aedb-0087fda9a25b` e worker `77bb502c-1df0-4499-a9e5-e73e0f837c32` são `RETAINED`: há fixtures sintéticas ainda no E2E, com inventário scoped e `audit_log=0`; IDs/contagens registrados. Não houve limpeza adicional. Manifest `57cc3737-8de4-4c88-8854-0cd293d5dd51` ficou `FAILED` sem conectar/escrever após guard por falta de `NODE_ENV=test`. Browser final rollback manifest `ae7331ef-22c2-4b57-b1dc-23b234720160` `COMPLETED`; falhas intermediárias preservadas.
- **Gates externos:** app credentials, store binding, seleção de protocolo, sandbox, whitelist/certificação e homologação 99Food permanecem **BLOCKED_EXTERNAL**. Nenhuma chamada real foi feita. iFood/Keeta também não foram homologados nesta campanha.
- **Publicação:** Restaurante `3be7e4940a79374fe19166216ec747626cbe1dbc` local, sem push; Motoboy sem commit; Browser QA HEAD `eb5d082e2f1aa44fe5f56a79a80c82eac1179362`, sem commit/push. Histórico publicado somente em `codex/f9-browser-e2e-0057`; SHA final registrado no resumo/índice.

`rotamoto` não foi acessado; nenhuma migration, DDL, deploy ou chamada comercial foi realizada. **READY_FOR_EXTERNAL_HOMOLOGATION: NO.** Pendências da trilha estão em [PENDENCIAS.md](PENDENCIAS.md), seção 0152; não iniciar Campanha 0153.

## Registro histórico — Campanha 0151: auditoria de segurança Full Stack (2026-10-14)

**Resultado: PARTIAL.** Nenhuma vulnerabilidade atual foi confirmada nos cenários exercitados. Testes unitários completos, SCA, PostgreSQL E2E e Browser E2E passaram nos escopos declarados; SAST dedicado não está instalado e inventário global de fixtures antigas permanece bloqueado por ACL.

- **PASS — unitários/regressões:** `npm test` completo em Restaurante e Motoboy; ambos exit code 0.
- **PASS — SCA:** `npm audit` Restaurante e Motoboy reportaram zero advisories conhecidos para os lockfiles consultados.
- **PASS — PostgreSQL E2E:** somente `rotamoto_e2e`: tenant isolation 46 tabelas/37 FORCE policies; isolamento de mídia; lifecycle rollback; guards e fixture manifest; least privilege de `secret_ref` e ACL do worker.
- **PASS — Browser/CDP:** E2E bilateral autenticado em 390×844; sessão inválida/anônima 401, CSRF 403, tentativa de B em RETURN conhecida de A 404 sem dados/mutação, confirmação concorrente/replay com evento único e recuperação após 503. Manifesto final `c5bffbe9-e749-45d3-969b-6ebb273e6436` (`campaign=0151`, `RETAINED`); evidência `browser-tests/evidencias/campanhas/0151/security-fullstack-04/`. Uma execução aprovada anterior ficou `unassigned` e também foi retida.
- **RESOLVED histórico — privilégio de segredo:** o alerta antigo `logistics_providers.secret_ref` foi mitigado pela migration 0019; o teste atual no E2E confirmou que runtime não lê nem altera `secret_ref`. Banco oficial não consultado.
- **PARTIAL — SAST e inventário:** revisão de padrões manual; sem semgrep/trivy/eslint. Inventário global e resíduos antigos sem IDs não verificáveis; nenhuma limpeza ocorreu e fixtures independentes permanecem retidas.
- **PARTIAL/BLOCKED de capacidade:** iFood/Keeta aguardam homologação oficial; 99Food aguarda contrato/onboarding; hardware físico e auditoria WCAG completa não foram exercitados.
- **DEFERRED para prontidão:** mídia/backup operacional, TLS/SMTP/host, RPO/RTO, multi-instância e settlement/analytics dependem de decisões/infraestrutura futuras e não bloqueiam desenvolvimento local.
- **Pendências:** [PENDENCIAS.md](PENDENCIAS.md), seção 0151, 20 itens: RESOLVED 8, PARTIAL 5, BLOCKED 3, DEFERRED 4.
- **Versões:** Restaurante `7c13ba5b2d0de745b486cd274770862bf6962488`; Motoboy `ded20e37dfc9c96b472bd4e1e5d5bd2ba5b037f0`; Browser QA HEAD `eb5d082e2f1aa44fe5f56a79a80c82eac1179362`, sem commit/push. Histórico será publicado somente em `codex/f9-browser-e2e-0057`.

O banco oficial `rotamoto` não foi acessado; migration 0041 continua **APPLIED conforme documentação da Campanha 0140**, sem revalidação nesta campanha. Nenhuma migration, DDL, deploy, chamada comercial ou limpeza de fixture foi executada. Detalhes: [REGISTROS/0151.md](REGISTROS/0151.md). Não iniciar Campanha 0152.

## Registro histórico — Campanha 0150: gerenciamento seguro de fixtures E2E (2026-10-14)

**Resultado: PARTIAL.** O lifecycle PostgreSQL E2E do Restaurante agora cria manifestos atômicos antes da conexão, registra tenants/usuários/sessões e entidades conhecidas sem segredos, separa IDs registrados de snapshots de banco, e inventaria somente tenants conhecidos com consultas `READ ONLY` sob RLS. `COMPLETED` só ocorre depois da verificação de rollback; commits de sessões independentes ficam `RETAINED`. O helper não apaga fixture commitada nem `audit_log`.

- **PASS — rollback/atomicidade:** suíte unitária e E2E de sessão única comprovaram fechamento normal e zero resíduo no tenant exclusivo. Guard de banco/role/host permaneceu ativo.
- **PASS — falha e recuperação:** falha pré-commit confirmou contagens zero. Processo filho encerrado abruptamente pós-commit foi marcado `INTERRUPTED`; uma retomada `inventory-only` consultou o tenant explicitamente e terminou `RETAINED`, com audit rows preservadas. Replay de recuperação não reaplica operações.
- **PASS — execução Browser multiempresa:** manifestou dois tenants antes do commit independente. A consulta scoped encontrou no tenant A 17 domain, 16 inbox, 29 outbox e 38 audit; B tinha zero nesses conjuntos. Evidência: `browser-tests/evidencias/campanhas/0149/tenant-security-f65424d5-f588-4046-8c80-0fd2bba8f0f8/` e run `bb8e0b27-2fe2-48c9-9817-1b17bb014498`.
- **PARTIAL — resíduos 0148–0149:** IDs preservados do Browser 0149 foram consultados; registros 0148 sem company ID e tentativas antigas sem IDs completos seguem não verificáveis. Nenhuma limpeza foi feita.
- **BLOCKED — inventário global:** `rotamoto_auditor` tem pgpass local, mas o catálogo em `rotamoto_e2e` mostra `CONNECT=false` e nenhuma permissão `SELECT`; `rotamoto_migrator` não tem `BYPASSRLS`. Não ampliamos privilégios nem inferimos banco vazio.
- **Versionamento:** Restaurante `7c13ba5b2d0de745b486cd274770862bf6962488` (commits locais `2d01894` e `7c13ba5`), sem push; Motoboy sem alteração; Browser QA sem push, artefatos anteriores preservados; histórico publica somente nesta branch autorizada.

`rotamoto` não foi acessado; não houve migration, DDL, deploy ou cleanup. O detalhe e os IDs de execução estão em [REGISTROS/0150.md](REGISTROS/0150.md) e [RESUMOS/0150.md](RESUMOS/0150.md). Próximo foco sugerido: obter processo de leitura tenant-aware aprovado e avaliar resíduos antigos por dry-run. Não iniciar Campanha 0151.

## Registro histórico — Campanha 0149: segurança multiempresa e fixtures E2E (2026-10-14)

**Resultado: PARTIAL.** Nos caminhos exercitados, não foi encontrada falha de isolamento. Testes HTTP com A/B e Browser/CDP negaram leitura, confirmação e replay de RETURN por tenant B com UUID conhecido de A; retorno 404 sem dados, e estado/rota/eventos de A não mudaram. Uma corrida com sessões PostgreSQL independentes confirmou o 404 de B enquanto A executava recebimento autorizado. CSRF ausente/inválido: 403; sessão inválida/anônima: 401; ausência de `orders.manage`: 403. RLS/FORCE (46 tabelas/37 políticas) passou.

- **PASS — Browser bilateral:** Restaurante e Motoboy autenticados convergiram após recebimento; duplicação/retry pós-503 gerou um único evento, sem DeliveryProof fictício e sem overflow em 390 px.
- **PASS — fixtures rollback:** lifecycle de transação/savepoint passou e não deixou os registros da execução.
- **PARTIAL — inventário global:** Browser com sessões independentes requer commit e retenção para concorrência. Fixture identificada A: 17 registros, 29 outbox, 37 auditorias; B: 0 registros/outbox/audit. `audit_log` permanece append-only. Uma primeira tentativa interrompida pode ter deixado fixture adicional não enumerável; runtime/migrator aplicam RLS e não há credencial do role auditor. Nenhuma limpeza foi feita.
- **Versionamento:** Restaurante `5836cce5a109aec6b4329ddab2bf6fb0ad531962` (teste, local sem push); Motoboy sem alteração; Browser QA só acrescentou runner/evidências locais. Histórico publica somente na branch autorizada.
- `rotamoto` não foi consultado; 0041 permanece **APPLIED conforme documentação da 0140**. Nenhuma migration, DDL, deploy ou operação comercial.

Ver [REGISTROS/0149.md](REGISTROS/0149.md) e [RESUMOS/0149.md](RESUMOS/0149.md). Próximo passo: auditoria global somente após credencial/consulta de leitura tenant-aware autorizada e identificação da tentativa parcial. Não iniciar Campanha 0150.

## Registro histórico — Campanha 0148: recebimento de devoluções (2026-10-14)

**Resultado: PARTIAL.** O Motoboy registra entrega física sem encerrar custódia; a RETURN permanece `ARRIVED/AWAITING_RESTAURANT_RECEIPT`. O Restaurante agora identifica devoluções externas pendentes e mostra a ação autorizada de recebimento. Após confirmação, RETURN fica `RETURNED/RECEIVED`, custódia da entrega original fecha, a rota remove somente a RETURN e o Motoboy sincroniza “Devolução confirmada”.

- **PASS — ciclo e rota:** Browser/CDP e PostgreSQL E2E preservaram as duas paradas existentes, colocaram RETURN por último e encerraram apenas essa tarefa após confirmação Restaurante.
- **PASS — concorrência e resposta incerta:** duas sessões PostgreSQL concorrentes produziram uma mutação + um ACK idempotente. O proxy devolveu HTTP 503 após upstream commit; retry do Restaurante respondeu 200 sem novo `DELIVERY_RETURN_RECEIPT_CONFIRMED`.
- **PASS — autorização e regressões:** usuário sem `orders.manage` foi negado com 403; suites de tenant RLS geral e regressões dos dois aplicativos passaram. Não foi executado teste HTTP de confirmação por tenant diferente.
- **PASS — UI mobile:** Browser validou os dois aplicativos em 390×844, botão pendente do Restaurante, estado pendente do Motoboy e confirmação sincronizada; sem overflow horizontal. Não há assinatura/DeliveryProof inventada.
- **PARTIAL — retenção E2E:** o modo de sessões independentes commita fixture sintética no isolado `rotamoto_e2e`; seus audit entries são append-only e não são apagados. Uma tentativa anterior à correção da UI terminou sem confirmação e o teardown foi bloqueado pelo mesmo guard append-only; as evidências foram preservadas.
- **NOT RUN — físico/produção:** entrega real, rádio/suspensão Android e provider comercial não foram testados. `rotamoto` não foi acessado, migration/deploy não ocorreram; 0041 continua **APPLIED conforme documentação da 0140**, sem reconferência do ledger.
- **Versionamento:** Restaurante `d7f5609eb53521b24b565dd2143a15b95d34e91d`, local sem push; Motoboy sem alteração (`ded20e37dfc9c96b472bd4e1e5d5bd2ba5b037f0`); Browser QA branch/HEAD preservados com runner/evidência local; histórico publicará somente a branch autorizada.

Evidência final: `browser-tests/evidencias/campanhas/0148/return-receipt-ddb0af0d-98ad-447e-821e-f74da10b46c0/`. Ver [REGISTROS/0148.md](REGISTROS/0148.md). Próximo item: teste HTTP explícito de tenant incorreto; validação física fica condicionada a aparelho/processo assistido. Não iniciar Campanha 0149.

## Registro histórico — Campanha 0147: cancelamentos e devoluções (2026-10-13)

**Resultado: PARTIAL.** Os cenários locais de cancelamento, custódia, rota e sincronização passaram em testes unitários, PostgreSQL E2E e Chromium/CDP. Cancelar Delivery própria após coleta cria um único RETURN na mesma transação, mantém o motorista custodiante e acrescenta a devolução depois das demais paradas; cancelamentos antes da coleta não criam RETURN. Cancelamento comercial externo sem Delivery própria não fabrica Delivery, QR, atribuição ou devolução. Restaurante e Motoboy apresentam estados distintos; Motoboy executou o ciclo e ficou `ARRIVED`/`AWAITING_RESTAURANT_RECEIPT`, sem comprovante fictício.

Browser injetou um HTTP 503 no sync e observou retry com resposta 200; mobile 390×844 não teve overflow horizontal. Adapters/credenciais de iFood e Keeta reais, offline físico e confirmação física pelo Restaurante não foram exercitados. Não houve acesso ao banco `rotamoto`, migration, DDL ou deploy; 0041 continua documentada como **APPLIED** em [REGISTROS/0140.md](REGISTROS/0140.md). Ver [REGISTROS/0147.md](REGISTROS/0147.md). Não iniciar Campanha 0148.

## Registro histórico — Campanha 0146: resiliência e concorrência (2026-10-13)

**Resultado geral: PARTIAL.** Foi corrigido um defeito de sync no restart: a normalização inicial do Restaurante usava `put()` e podia transformar registros canônicos do servidor em alterações locais, reabrindo a publicação de Orders já sincronizadas. O bootstrap agora preserva origem, versão e estado canônico. Browser comprovou zero replay de Orders canônicas após reload.

- **PASS — workers concorrentes:** dois pools/sessões PostgreSQL independentes no E2E disputaram um comando; somente um worker obteve claim e invocou o adapter sintético. Resultado processado uma vez.
- **PASS — queda e resultado incerto:** worker filho foi encerrado com `SIGKILL` durante efeito sintético; após lease expirar, comando continuou `unknown_outcome`, `attempts=1`, sem retry cego. Fencing de worker obsoleto foi exercitado.
- **PASS — eventos concorrentes:** replay concorrente manteve uma linha inbox e uma consulta de detalhe; evento atrasado concorrente não substituiu o estado mais recente protegido por lock por Order.
- **PASS — outbox/restart:** Browser/CDP em `rotamoto_e2e` manteve packet local após offline simulado, dois 503 e reload; ACK removeu a fila e permaneceu uma Order local. Order externa continuou única, sem Delivery/QR indevidos.
- **PASS — regressões e isolamento:** `npm test` Restaurante/Motoboy; testes worker/runtime/logística PostgreSQL, concorrência/RETURN e tenant RLS passaram usando somente `rotamoto_e2e`.
- **PARTIAL — rede física:** offline do Browser, HTTP 503 e `SIGKILL` de processo Node são falhas controladas; rádio Android, suspensão/força-parada do app e reconexão física não foram testados.
- **BLOCKED — homologação externa:** nenhum iFood, Keeta ou 99Food comercial foi chamado. Suítes usam adapter sintético e não demonstram comportamento do provider.
- **Banco:** `rotamoto` não foi acessado nem modificado; nenhuma migration foi executada. 0041 segue **APPLIED** pela evidência de [REGISTROS/0140.md](REGISTROS/0140.md), sem revalidar ledger nesta campanha.
- **Versionamento:** Restaurante `580016e63dea151d8ec52a8e38e12a545c69a48d`, commit local sem push; Motoboy sem alterações (`6cce24d71fb7bcfb8777cbc6c89c4a76278eb2e2`); Browser QA branch/HEAD preservados, runner e evidências locais sem push. Histórico será publicado somente na branch autorizada.

Evidência Browser: `browser-tests/evidencias/campanhas/0146/worker-outbox-recovery-6c2871cc-98f0-4a97-8597-5326390e73d7/`. Ver [REGISTROS/0146.md](REGISTROS/0146.md). Próximas prioridades: Android com rede/suspensão reais; matriz documentada de cancelamento antes/depois da coleta; homologação provider quando autorizada. Não iniciar Campanha 0147.

## Registro histórico — Campanha 0145: robustez dos pedidos externos (2026-10-13)

**Resultado: PARTIAL.** Corrigidos dois defeitos comprovados: eventos externos empatados no timestamp não substituem arbitrariamente a projeção; Orders externos com fulfillment desconhecido não geram Delivery/QR local. A auditoria corrige uma lacuna na evidência da 0144: seu runner consultava QR sem escopar a linha e não detectou o botão de QR indevido.

- **PASS — ordenação testada:** evento sintético mais antigo ou empatado não reverte `PLACED`; cancelamento iFood estritamente mais novo é projetado e publicado uma vez na outbox. Não existe sequência monotônica provider-neutral comprovada para desempate; empate permanece sem promoção automática.
- **PASS — separação comercial/operacional:** canonicalização e sync deixam Order externo separado de Delivery enquanto o fulfillment for desconhecido; QR exige Delivery local e `fulfillment: merchant`. Orders próprios continuam com a projeção habitual. Browser confirmou zero Delivery associada no IndexedDB, nenhuma ação de QR no Order externo e duas Orders (própria + iFood) na lista.
- **PASS — recuperação sintética:** Browser/CDP manteve a lista offline; reconexão/replay preservou duas linhas; 503 único injetado em `/api/sync/pull` foi recuperado sem duplicação. Mobile 390 px: overflow 0. Isso não representa rádio/suspensão Android nem reenvio Browser de uma nova mutação local pendente.
- **PASS — suites:** `npm test` nos dois apps; Marketplace runtime PostgreSQL em `rotamoto_e2e`; logística PostgreSQL rollback; tenant RLS; Browser E2E final. RETURN/custódia permaneceu coberto pelas regressões unitárias existentes, sem repetir o fluxo bilateral completo nesta campanha.
- **BLOCKED — worker PostgreSQL:** `test:marketplace-worker-postgres` recusado antes da conexão por falta de `E2E_PROVIDER_WORKER_DATABASE_URL` dedicada. Nenhum fallback foi usado.
- **OPEN / P1 — concorrência:** dois workers/sessões com eventos fora de ordem e crash/restart durante processamento precisam de E2E concorrente; o teste de ordenação 0145 foi sequencial. A projeção segue protegida por `FOR UPDATE`.
- **OPEN / P1 — cancelamento externo:** testar cancelamentos iFood/Keeta antes e depois da coleta com estados e transições documentados, distinguindo fulfillment da plataforma e entrega própria; não houve homologação comercial.
- **PARTIAL / P1 — sync offline:** retry e retenção da lista remota passaram; retransmissão Browser de uma alteração local pendente após offline/503 e reinício continua sem prova nesta campanha.
- **Limite externo:** iFood/Keeta não foram chamados em sandbox comercial; 99Food permanece bloqueada por contrato/onboarding/credenciais, conforme 0144.
- **Banco:** `rotamoto` não foi acessado/modificado; nenhuma migration foi executada. Migration 0041 continua **APPLIED** segundo evidência documentada em [REGISTROS/0140.md](REGISTROS/0140.md), não reconferida em 0145. Escritas E2E foram restritas a fixtures transacionais em `rotamoto_e2e`.
- **Versionamento:** Restaurante branch `codex/setup-workflow`, commit local `7cb1d8a94ee2258185060b75479d2da109ab620b`, sem push; Motoboy sem alteração; Browser QA somente runner/evidência local, sem commit/push. Histórico publica esta consolidação somente na `codex/f9-browser-e2e-0057`.

Evidência Browser: `browser-tests/evidencias/campanhas/0145/external-order-resilience-3267787e-e63a-4dee-9e76-b775476a127e/`. Detalhes, limitações e sequência em [REGISTROS/0145.md](REGISTROS/0145.md) e [RESUMOS/0145.md](RESUMOS/0145.md). Não iniciar Campanha 0146.

## Registro histórico — Campanha 0144: pedidos unificados e integrações (2026-10-13)

**Resultado geral: PARTIAL.** A lacuna funcional da Campanha 0143 foi corrigida: Orders externos iFood/Keeta são publicados na outbox canônica e sincronizados à lista principal do Restaurante. Browser E2E autenticado em `rotamoto_e2e` confirmou um pedido próprio e um externo na mesma lista, origem/status visíveis e replay sem duplicação. Fulfillment desconhecido não cria Delivery/QR nem atribui motoboy. Ajustes passaram em 390 px sem overflow.

- **RESOLVED no escopo:** publicação transacional/idempotente da Order; reconciliação local por ID canônico ou identidade provider + externalId; proteção tenant/PII; estado externo e interno exibidos separadamente.
- **RESOLVED no escopo:** interface distingue origem local, conexões/diagnóstico, parceiros logísticos/entrega própria e simulações do Laboratório.
- **BLOCKED / P1 — 99Food real:** o portal público documenta capacidades gerais de pedidos, webhooks e sandbox, mas contrato técnico e credenciais dependem de onboarding/certificação; nenhum endpoint ou payload foi presumido.
- **OPEN / P2 — homologação iFood/Keeta:** validar cancelamentos, eventos fora de ordem e fulfillment real em sandboxes autorizados.
- **Testes:** `npm test` Restaurante; runtime/worker PostgreSQL Marketplace com roles configuradas; tenant RLS E2E; Browser Chromium/CDP; `git diff --check`: PASS. Motoboy permaneceu limpo.
- **Ambiente:** somente `rotamoto_e2e` recebeu fixtures transacionais. PostgreSQL oficial `rotamoto`, migrations e deploy não foram usados.
- **Versionamento:** Restaurante commit local `fe67448f5f92ac5bffaed2158a30c5e966b3cb67`, sem push; Motoboy sem alterações; Browser QA com runner/evidências locais sem commit; histórico limitado aos documentos desta campanha e push autorizado.

Ver [REGISTROS/0144.md](REGISTROS/0144.md) e [RESUMOS/0144.md](RESUMOS/0144.md). Próximo trabalho sugerido: onboarding/homologação 99Food quando houver acesso oficial, sem iniciar 0145.

## Histórico — Gestão unificada de pedidos — Campanha 0143 (2026-10-13)

- **Resultado PARTIAL.** RotaMoto não é um marketplace comercial: Order próprio é local-first; iFood/Keeta usam adapters, inbox/outbox de comandos, canonical Order e a área Integrações; 99Food segue bloqueada sem contrato/API e onboarding oficial.
- **Lacuna aberta P1:** `marketplace-runtime` grava e projeta Orders externos e a UI admin os mostra em “Pedidos de marketplace”, mas o runtime não publica evento na `sync_outbox`; a lista local principal depende de sync e não foi integrada. Não há criação de Delivery na ingestão. A próxima correção precisa preservar decisão/estado da plataforma e separar fulfillment próprio de fulfillment da plataforma, evitando persistir PII desnecessária ou atribuir motorista automaticamente.
- **Cobertura:** testes unitários do handler administrativo, Marketplace e worker sintético passaram; runtime PostgreSQL E2E confirmou projeção/idempotência/tenant e listOrders; Browser autenticado com handler real e iFood/Keeta fake renderizou ambos e enviou CONFIRM. Worker PostgreSQL não executou por ausência das URLs autenticadas dedicadas do resolver/worker; bloqueado antes de conexão.
- `npm test` Restaurante e Motoboy, `npm run check`, E2E guards e `git diff --check` passaram. E2E escreveu somente em `rotamoto_e2e` com fixture sintética; official `rotamoto` não foi acessado ou alterado. Migration 0041 permanece APPLIED conforme REGISTROS/0140; esta execução não revalidou o ledger oficial.
- **Versionamento:** Restaurante commit local `84491a67a0795678df68a3121368ddfb7eb1b6eb`, branch `codex/setup-workflow`, sem push; Motoboy inalterado; Browser QA recebeu runner/evidências locais sem commit; histórico publicou a presente consolidação somente na `codex/f9-browser-e2e-0057` (SHA confirmado na entrega).
- Próxima campanha recomendada: publicar Orders externos pela outbox/sync e exibi-los sem duplicação na lista principal, decidir compatibilidade de entrega própria por provider e manter plataforma delivery independente; depois homologar integrações com sandbox autorizado. Requisitos TLS/SMTP/RPO/RTO/infra de produção seguem fora do bloqueio de desenvolvimento. Não iniciar campanha seguinte.

## Auditoria funcional integrada — Campanha 0142 (2026-10-13)

- **Resultado PARTIAL; defeitos funcionais confirmados: 0.** Suites completas dos dois aplicativos, paridade contratual, tenant/RLS, autenticação/MFA, logística, mídia e concorrência E2E passaram. Browser autenticado percorreu pedido/entrega, despacho, rota, aceite/coleta/saída, cancelamento após coleta, RETURN, transporte 503, retry, handover e recebimento bilateral.
- A entrega original terminou `CANCELLED` com custódia `RECEIVED`; o RETURN terminou `RETURNED`/`RECEIVED`, com dez fatos, uma única devolução e outbox sem pendências após retry. Tenant distinto recebeu 404 para as consultas de custódia/receipt. Evidência: `browser-tests/evidencias/campanhas/0142/return-browser-attempt-01/return-flow-report.json` e `trace.jsonl`.
- 503 foi injetado deliberadamente; o runner terminou exit 0/Chromium exit 0. `npm test` dos dois apps, `test:e2e-tenant-isolation`, `test:e2e-lifecycle`, `test:e2e-proof-media-tenant`, `test:availability-concurrency-e2e` e `test-logistics-e2e-postgres.js` passaram. Uma primeira chamada logística sem URL E2E foi recusada pelo guard antes de conexão; a chamada corrigida usou somente `rotamoto_e2e` e rollback.
- `rotamoto` não foi conectado nem alterado. O alvo E2E foi verificado read-only antes/depois: `rotamoto_e2e`, role `rotamoto_migrator`, ledger até 0041 e checksum esperado. Os testes de concorrência criaram schema sandbox temporário e reportaram sua remoção. Um schema histórico `campaign0112_...` estava presente no snapshot final; sem snapshot inicial não se pode atribuir origem, então foi preservado sem inspeção de conteúdo nem alteração.
- O Browser mostrou 404 para `/api/admin/marketplace/orders` porque o fixture da campanha não registrou o handler Marketplace; o `server.js` real registra `createMarketplaceAdminHandler`. Houve também 403 de disponibilidade na sessão do proprietário sem vínculo Driver. Não são defeitos confirmados; são contexto/limite do harness. Não houve exceções de runtime, erros de console ou falha de screenshot no relatório.
- **Pendências de desenvolvimento:** fechar cobertura Browser do painel Marketplace com handler/adapter fake; validar sincronização sob perda real de conectividade em Android; validar GPS/câmera/QR fisicamente; settlement depende de decisão de produto. Não bloqueiam desenvolvimento local: TLS público, SMTP comercial, RPO/RTO e deployment/backup definitivos, que são exigências futuras de produção.
- Apps sem mudanças: Restaurante HEAD `968673e6a90a98591eef7cd735a35bdb52479819` (já estava um commit local à frente do origin); Motoboy HEAD `6cce24d71fb7bcfb8777cbc6c89c4a76278eb2e2`. Browser QA HEAD `eb5d082e2f1aa44fe5f56a79a80c82eac1179362`; evidências anteriores preservadas e novo diretório 0142 criado sem commit. PostgreSQL oficial, contratos, tags, baselines e `main` não foram alterados.
- Próxima proposta: **0143 — completar cobertura Browser das integrações Marketplace com handler real e adapter fake; cobrir estados do painel e falhas/retry sem credenciais externas.** Não iniciada.

## Estado consolidado — Campanha 0141 (2026-10-13)

- **Banco oficial `rotamoto`:** migration `0041_delivery_custody_return` está **APPLIED**, ledger 0001–0041, checksum `c75063f833da16a8efdd2e8d448bf1c7c3aee7e360be8d9e1f12397d15251a9c`. Esta campanha apenas conferiu os registros existentes; não conectou nem alterou PostgreSQL.
- **Aplicativos:** fluxos RETURN/sync/dispatch e isolamento tenant têm evidências E2E posteriores válidas. A exposição histórica de `secret_ref` foi corrigida na 0019 e checada em 0079. Não foi comprovado defeito crítico atual, mas esta auditoria documental não é pentest.
- **Prontidão operacional:** produção permanece NÃO APROVADA. Integrações reais (iFood/99Food/Keeta), deployment smoke, backup+restore recorrente de banco e mídia, política/custódia de chave e RPO/RTO aguardam ambiente e responsáveis. Bootstrap de operador/email/MFA também carece de prova operacional.
- **UI e hardware:** componentes corrigidos em 0140 passaram nos escopos capturados; revisão global de UI/WCAG continua parcial. GPS/mapa básico foi confirmado, mas localização real ligada a sessão/rota/pins não foi completamente validada. QR por câmera física continua sem prova em Android.
- **Funcionalidade:** settlement/liquidação financeira segue fora da capacidade implementada e exige decisão de produto; Earning não significa pagamento.
- Matriz vigente e classificação com evidências/dependências: [PENDENCIAS.md](PENDENCIAS.md). Resultado: 4 RESOLVED, 4 PARTIAL, 1 OPEN, 5 BLOCKED (14 itens consolidados).
- Nenhum teste foi executado nesta campanha; somente documentos, código/testes existentes e evidências registradas foram examinados. Apps, contratos, Browser QA, PostgreSQL, `main`, tags e baselines permaneceram intocados.
- Próxima sequência recomendada: 0142 deployment/backup/identidade operacional (gates de ambiente), 0143 homologação das integrações externas, 0144 validação física Android (GPS/QR) e acessibilidade/UI completa, 0145 decisão de settlement se priorizada. A ordem é proposta, não campanha iniciada.

## Atualização — reconciliação da Campanha 0140 / migration oficial 0041 (2026-10-13)

- O estado BLOCKED descrito no preflight de 0140 era válido naquele instante e permanece no registro como evidência histórica. Depois, os gates foram satisfeitos e a migration `0041_delivery_custody_return` foi aplicada ao oficial `rotamoto` via runner transacional; checksum `c75063f833da16a8efdd2e8d448bf1c7c3aee7e360be8d9e1f12397d15251a9c`, ledger final 0001–0041.
- `dfff2a7c41ec53024463a14dc365b193af807619` foi criado e publicado em `rota-moto-restaurante`/`codex/setup-workflow`, onde adicionou dois arquivos homônimos. O histórico já possuía ambos; a correção integrou os fatos à branch autorizada `codex/f9-browser-e2e-0057` sem substituir o conteúdo anterior nem alterar o commit do aplicativo.
- Contagens pré-migração foram feitas por role com `BYPASSRLS`; zero dados operacionais, proofs, upload intents e mídia. Recovery set atual verificado; validação de constraints, índice, RLS/FORCE e grants passou. Testes pertinentes passaram com E2E em `rotamoto_e2e`.
- Nesta atualização documental não houve operação PostgreSQL, alteração em apps, `main`, tags, baselines, Browser QA ou Campanha 0141. O parecer geral 0140 continua PARCIAL pelas pendências visuais/funcionais.
- Fonte de detalhe: [REGISTROS/0140.md](REGISTROS/0140.md) e [RESUMOS/0140.md](RESUMOS/0140.md).

## Atualização — Campanha 0135 — despacho e convergência (2026-10-10)

- Browser autenticado comprovou cadastro/edição/vínculo de Driver, presença com confirmação, modo manual padrão e opt-in automático. Repetição idempotente criou uma só Delivery; Tenant B recebeu 404 ao buscar Driver de A.
- Achado corrigido: evento de Delivery `ASSIGNED` na revisão 1 era descartado pela IndexedDB Restaurante como mesma revisão, embora o ACK atual confirmasse essa entidade. Reconciliador aplica tal evento apenas com ACK canônico correspondente; browser agora converge Restaurante, PostgreSQL e Motoboy.
- PostgreSQL E2E comprovou FIFO, elegibilidade, lease, interleavings offline, alocação concorrente distinta, retry e isolamento. RETURN offline com receipt bilateral encerrou Chromium exit 0. DeliveryProof/restart/retry passou.
- `npm test` dos dois apps e logistics/tenant-RLS/lifecycle passaram. Oficial `rotamoto` não foi conectado; migration oficial 0040 preservada. E2E 0040/0041, nenhuma migration nova. Security parity contra oficial BLOCKED sem URL read-only autorizada.
- Commits locais Restaurante `fbbb392`, Browser QA `d83d117`, Motoboy sem alteração. Nenhum app foi enviado. Ver [Registro 0135](REGISTROS/0135.md).

## Atualização — Registro 0134 — divergência RLS resolvida (2026-10-10)

- Causa da divergência: a asserção de 0133 filtrava somente `record_id`, embora a chave canônica de `domain_records` seja `(company_id, record_id)`, e interpretava qualquer `rowCount=1` como vazamento. O E2E reproduziu ID compartilhado tenant-scoped: B viu seu próprio `Driver`, não o `DeliveryProof` de A; a query exata de A sob B retornou zero.
- Três execuções independentes com `rotamoto_app` e `rotamoto_provider_worker` passaram; B não lê, altera, insere nem apaga dados de A. `rotamoto_provider_resolver` não tem grants de leitura dessas tabelas. Troca A→B, pool, Browser HTTP e `proof_media_upload_intents` passaram.
- RLS/ FORCE ativos em `domain_records` e `proof_media_upload_intents`; role operacional sem superuser/BYPASSRLS. Sem alteração de política ou código de produção.
- `npm test` ambos, tenant isolation, lifecycle, domain sync e contract parity: PASS. Oficial não conectado; paridade bloqueada sem URL read-only. E2E permanece em 0040/0041, sem migrations.
- Commits: Browser `0e0a164`, `1ce5657`; apps sem alteração. Ver [REGISTROS/0134.md](REGISTROS/0134.md).

## Atualização — Registro 0133 — segurança de mídia e regressões (2026-10-10)

- Browser/CDP comprovou mídia autenticada em `rotamoto_e2e`: hash idêntico, retry após falhas, reinício persistente, leitura do Restaurante e reenvio idempotente. Tenant A teve HTTP 200; visitante anônimo, Tenant B, IDs manipulados e usuário sem permissão tiveram 401/404/403 sem bytes.
- RETURN offline, handover e recebimento bilateral convergiram; `attempt-clean-02` registrou Chromium exit 0. O runner agora fecha página/targets via CDP e aguarda o processo.
- Uma nova asserção direta de RLS do registro de mídia divergiu e viu uma linha em contexto B; a tentativa anterior e a suite independente geral RLS passaram. Gate específico PARTIAL/ALTO até reprodução diagnóstica.
- `npm test` ambos, Browser 0120/0121/0122, tenant RLS, lifecycle, domain sync e guards passaram. Oficial `rotamoto` não conectado por falta de URL read-only; E2E 0040/0041 sem migrations.
- Commits locais Restaurante `18f4511`, Browser `f5700d0`, Motoboy sem mudança. Sem código de produção, deploy ou alteração de baseline. Ver [REGISTROS/0133.md](REGISTROS/0133.md).

## Atualização — Registro 0132 — comprovantes e media storage (2026-10-10)

- Corrigida persistência de `DeliveryProof` no comando do Motoboy e dependência entre ACK dos metadados e persistência do binário; mídia só vira canônica após `storageRef` confirmado.
- Browser Chromium/IndexedDB real comprovou 429, restart no mesmo perfil, retomada HTTP 201, GET autenticado no Restaurante, hash idêntico e reenvio idempotente; 503, malformado, desconexão, timeout, offline e limites de mídia preservaram a cópia local.
- RETURN Browser E2E registrou reorganização, handover offline e confirmação bilateral em PostgreSQL/IndexedDB; o relatório final foi criado sem falhas de browser, mas o runner ficou preso no teardown e foi interrompido, portanto este subgate permanece PARTIAL.
- `npm test` ambos, lifecycle/media PostgreSQL E2E, domain sync, tenant RLS, Browser offline/cancelamento e verificações de sintaxe passaram.
- Oficial `rotamoto` não acessado; migration 0040 preservada. E2E `rotamoto_e2e` usa 0041. Nenhuma migration/deploy/publicação.
- Paridade que exige URL read-only oficial BLOCKED; cross-login Browser tenant e storage no ambiente de produção continuam pendentes. Estado geral PARTIAL; ver [Registro 0132](REGISTROS/0132.md).

## Atualização — Registro 0131 — painel de presença responsivo (2026-10-10)

- Corrigida a causa do texto comprimido no Motoboy: painel passou a separar status/ajuda das ações e a ocupar a largura do dashboard desktop.
- Browser autenticado verificou 360/390/768/1366 px em quatro estados, check-in → confirmação Restaurante/PG → saída, QR scanner e foco por teclado; sem overflow, overlap ou erro JS.
- `npm test`, guards de apresentação, cross-app parity e concorrência/presença PostgreSQL E2E passaram. Scanner abriu; câmera/leitura física não testada.
- Motoboy `53eb436`; sem alteração Restaurante, `main`, tag ou baseline. Oficial read-only 0040; E2E 0041; sem migration ou deploy.
- Ver matriz, imagens e limitações em [REGISTROS/0131.md](REGISTROS/0131.md).

## Atualização — Registro 0130 — auditoria funcional e integração (2026-10-10)

- Resultado global PARTIAL. Fluxos Order/Delivery/Route/RETURN, sync, identidade/tenant e RLS passaram na cobertura nova; apps tecnicamente consistentes nos fluxos testados.
- Achado visual MÉDIO reproduzido no Motoboy: painel de presença comprime texto de status/ajuda em 768 px e desktop. Sem alteração automática de código; causa e screenshots em [REGISTROS/0130.md](REGISTROS/0130.md).
- Evidências Browser 0130: outbox/viewport, RETURN bilateral e regressões 0120/0121/0122. `npm test` nos dois apps e PostgreSQL E2E/RLS/security passaram.
- Oficial `rotamoto` somente leitura em 0040; `rotamoto_e2e` em 0041. Sem migration, deploy ou publicação de app; não declarado production-ready.
- Commits: Browser QA `eb12fea`; Restaurante `95b85ae` e Motoboy `1f66ae0` sem alteração. Histórico será publicado apenas por fast-forward na branch autorizada.

## Atualização — Registro 0129 — outbox durável validada (2026-10-10)

- ACKs inválidos via HTTP real mantiveram operações e pacote na IndexedDB dos dois apps; Chromium foi encerrado/reaberto com o mesmo perfil e pacote reenvia com o mesmo packetId.
- ACK completo permitiu recuperação idempotente sem inbox/eventos duplicados. Route reordenada e edição concorrente convergiram; Motoboy passou a serializar eventos offline com expectedVersion.
- Browser RETURN bilateral, regressões 0120/0121/0122, npm test dos dois apps, contracts/domain sync, logistics/lifecycle/identity, concorrência (3 repetições), RLS e parity passaram. Ver matriz e limites em [REGISTROS/0129.md](REGISTROS/0129.md).
- Migration oficial permanece 0040 e foi consultada somente em read-only; E2E permanece 0041. Nenhuma migration, deploy ou publicação de app.
- Commits locais: Motoboy `1f66ae0`, Browser QA `a2862f8`; Restaurante sem mudança em `95b85ae`. Histórico publicado apenas na branch autorizada por fast-forward.

## Atualização — Registro 0124 (2026-10-10)

- Campanha 0124 PARTIAL: correção de revisão obsoleta no cancelamento do Restaurante; Browser 0120/0121/0122 passou em evidências exclusivas.
- Browser RETURN comprovou criação vinculada e append PostgreSQL, mas travou na UI de reordenação; receipt bilateral Browser e concorrência RETURN independente não comprovados.
- PostgreSQL oficial preservado read-only em 0040; `rotamoto_e2e` em 0041; nenhuma 0042.
- Restaurante `0f2710f`, Browser QA `10dd943`, Motoboy sem alteração; apps não publicados. Histórico 0124 requer publicação fast-forward na branch autorizada.

## Atualização — Registro 0123 / estabilização do fluxo RETURN (2026-10-10)

- Contratos de Restaurante/Motoboy agora definem os fatos da RETURN e o estado `AWAITING_RESTAURANT_RECEIPT`; receipt só é final com confirmação autorizada do Restaurante.
- API/PG E2E cobre criação única e idempotente, apêndice de rota, reordenação sem mover parada em execução, revisão antiga, eventos próprios e receipt final. Corrigido INSERT de `delivery_fulfillments` incompatível com grants por coluna, sem alterar grants.
- Divergência offline preserva evento não confirmado e aceita resolução operacional explícita. Apps têm ações RETURN dedicadas; retorno normal de cliente segue bloqueado.
- `npm test` dos dois apps, domain/logistics/lifecycle/tenant/availability/identity E2E e security parity version-aware passaram. Oficial `rotamoto` somente leitura em 0040; E2E `rotamoto_e2e` em 0041; nenhuma 0042 criada.
- Browser 0120 e 0122 passaram em evidência isolada. Regressão 0121 parou antes da criação da Delivery; Browser do ciclo completo de RETURN não foi concluído. Ver gates/causa em [REGISTROS/0123.md](REGISTROS/0123.md).
- Commits locais: Restaurante `cb89c9f`, Motoboy `891e7ef`, Browser QA `b6551b6`; apps não publicados. Preservação das evidências prévias passou.

## Atualização — Registro 0080 / impressão de comandas (2026-10-06)

- Impressão browser-native no Restaurante: configurações locais por dispositivo, manual e modo automático com fila deduplicada e confirmação humana, preview, layout térmico/normal e QR `rm-delivery.v1` opcional autenticado. Sem print silencioso, cópia configurável ou adapter físico.
- Shell offline same-origin versionado inclui os módulos de impressão e nunca cacheia `/api/*`. Testes automatizados offline do service worker passaram; CDP não conseguiu atestar `navigator.onLine=false`, então browser offline e impressão física permanecem NOT_TESTABLE.
- Restaurante @ `851ef485287db5b912a561aa5563a9a1ed95ce88`; Motoboy inalterado @ `2709d6e0bde3f28056eaf0c7781fd081fd52c3f`. `npm test` ambos, guards, cross-app, audits zero, node checks e diff-check passaram. PostgreSQL oficial confirmado read-only em 0019/19, sem migration ou escrita.
- Nenhum bloqueio interno da campanha. `ON_PREM_PRODUCTION_READY` permanece fora do escopo e NÃO declarado: deployment e smoke do Registro 0069 ainda precisam de configuração/prova no host alvo.

## Atualização — Registro 0079 / 0019 aplicada e validada (2026-10-06)

- O operador corrigiu autenticação local via pgpass. Prova SQL real como `rotamoto_app` no E2E e no oficial retorna negação PostgreSQL `42501` para `logistics_providers.secret_ref`; stdout foi descartado, nenhum valor foi consultado/exposto.
- Recovery set novo pré-0019 `85ffe940-9be1-42cd-8fc9-6bcff9090b10`, 155.810 bytes, SHA-256 `e7099c11aa1d2809849a3740fc1e57f4a9c0885315f9728d31676d12ff03fdc1`, verify PASS; backup 0078 anterior preservado.
- Migration 0019 aplicada ao oficial pelo runner. Ledger final 19; 25 tabelas, 17 RLS/FORCE, 17 policies. Runtime sem SELECT de tabela nem SELECT/UPDATE de `secret_ref`; colunas operacionais autorizadas continuam acessíveis. Nenhuma contagem preexistente mudou; quatro tabelas recentes vazias.
- Security parity oficial↔E2E, 19 checksums, `npm test` dos dois apps, testes PostgreSQL logistics/territorial/guards, regressão cross-app e secret privilege, audit (zero), readiness real, node checks e diff-check: PASS. Detalhes e diferenças operacionais explicadas em [Registro 0079](REGISTROS/0079.md).
- Restaurante `codex/setup-workflow` @ `63476a759cb47cb82673d4632313264a83fb407a`; Motoboy @ `2709d6e0bde3f28056eaf0cd7781fd081fd52c3f`. Sem push. `ON_PREM_PRODUCTION_READY = NO`; restam somente configuração/provisionamento e smoke operacional do Registro 0069. Nenhum CRITICAL de `secret_ref` permanece.

## Atualização — Registro 0078 / migration oficial bloqueada por grant de secret_ref (2026-10-06)

- PostgreSQL oficial `rotamoto` em 127.0.0.1:5432/18.6, ledger 15→18. `0016_company_timezone`, `0017_logistics_fulfillment` e `0018_delivery_geo_snapshots` aplicadas pelo runner oficial, após backup pré-migration cifrado/verificado. 0016 checkpoint passou; contagens preexistentes não mudaram; novas tabelas vazias.
- Pós-condição encontrou `rotamoto_app` com SELECT efetivo em `logistics_providers.secret_ref` devido ao grant table-level da 0017. Contraria o least privilege do Registro 0076. Não foi feito REVOKE, migration corretiva, rollback nem readiness/teste final. Não implantar/liberar antes de correção aditiva aprovada e validação.
- Backup ID `85c11e6c-8aaf-4e5b-b91c-8925a064359b`, 99.977 bytes, SHA-256 `5afe2e7e904fdcf914f7eb50d9cdecdfdd12d90866f5c95b230bf85e3a7aed84`; zero blobs, conforme zero referências canônicas. Chave protegida não foi lida/exibida.
- Restaurante @ `14cad0d55508c5f197a87ef3a00fb85177ac7064` (runner checkpoint local); Motoboy inalterado @ `2709d6e0bde3f28056eaf0cd7781fd081fd52c3f`. Sem push. Ver [Registro 0078](REGISTROS/0078.md).

## Atualização — Registro 0077 / analytics territorial (2026-10-06)

- Restaurante `codex/setup-workflow` @ `17014f60fed7f4912c55de0ac3a95a8eb2de5443`; Motoboy inalterado @ `2709d6e0bde3f28056eaf0cd7781fd081fd52c3f`. Sem push; `main`, tags e baselines preservadas.
- Migration aditiva 0018 cria snapshot canônico tenant-scoped de destino; apenas coordenadas confirmadas manualmente têm fluxo ativo. GPS individual, endereço textual e coordenadas locais sem proveniência não viram destino nem alimentam geocoding implícito.
- Relatório territorial usa geohash5 (~5 km), supressão mínima k=5, bandas/subgrupos limitados, agregação server-side e ausência de PII/pontos individuais no payload ao browser. Inclui cobertura, status, fonte comercial, tipo, Driver e dimensões internal/external/provider.
- `npm test`, `test:territorial-postgres` e `test:logistics-postgres` em `rotamoto_e2e` com rollback, guards E2E, `npm audit --omit=dev` (zero), sintaxe e diff-check: PASS. Browser autenticado NOT_TESTABLE sem sessão/CDP disponível.
- `rotamoto` não recebeu escrita; a 0018 permanece pendente de deployment autorizado e readiness continua fail-closed. `ON_PREM_PRODUCTION_READY = NO`; gates de deployment 0068/0069 seguem separados. Rentabilidade/SLA/geocoding completo e comparação automática provider seguem abertos por falta de dados/modelos.

Ver [Registro 0077](REGISTROS/0077.md).

## Atualização — Registro 0076 / fundação de fulfillment híbrido (2026-10-06)

- Restaurante `codex/setup-workflow` @ `4b943b1160d68b2fcab127efb37608aa09268519` (commits `672ba8f`, `4b943b1`); Motoboy inalterado @ `2709d6e0bde3f28056eaf0cd7781fd081fd52c3f`. Sem push; branches protegidas, tags e baselines preservadas.
- Migration aditiva 0017 adiciona providers, allocations e dispatch attempts tenant-scoped com RLS/FORCE, FKs, constraints e grants de coluna mínimos. Aplicada/testada somente em `rotamoto_e2e`; banco oficial permanece sem escrita e ainda requer migrations 0016/0017 antes de readiness.
- Operação manual híbrida disponível no Restaurante: frota própria com Driver canônico, partner/marketplace externo sem Driver, solicitação manual idempotente, referência/status/custos conhecidos e fallback versionado/auditado. `Order.source` e `Route` mantêm semântica atual. Motoboy e contrato v1 não mudaram; Delivery externa conserva `driverId=null`.
- `npm test` ambos apps, PostgreSQL E2E service/tenant transaction com rollback, guards, `npm audit --omit=dev` (zero), `node --check` e `git diff --check`: PASS. Browser E2E UI NOT_TESTABLE sem sessão/CDP autenticado. APIs logísticas reais de marketplace seguem fora de escopo.
- Ver [Registro 0076](REGISTROS/0076.md). ON_PREM_PRODUCTION_READY não foi fechado: ainda depende do rollout de migrations e dos gates de deployment dos Registros 0068/0069.

## Atualização — Registro 0075 / timezone e dinheiro do Order (2026-10-06)

- Restaurante `codex/setup-workflow` @ `90f7a03c3ab42674dbe663d6ff87b205428b703e`; Motoboy @ `2709d6e0bde3f28056eaf0cd7781fd081fd52c3f`. Commits locais separados; main, tags e baselines preservadas; sem push.
- Contrato v1 agora define `Company.timeZone` IANA opcional/anulável e `Order.money` aditivo em minor units, moeda, proveniência e completude. Migration 0016 cria a coluna `companies.time_zone`, mas não foi aplicada; nenhum banco/dado/ACL foi alterado.
- Configuração Company protegida por sessão, MFA/RBAC/CSRF/auditoria; analytics usa datas civis do timezone e trata DST, ou oculta hora/dia se não configurado. Dados legados permanecem sem reinterpretação; total ambíguo não entra em ticket/faturamento e moeda ausente não vira BRL fora de canais locais comprovados.
- `npm test` de ambos apps, testes dirigidos, node check e diff check passaram. Browser E2E visual NOT_TESTABLE: servidor/CDP e sessão autorizada ausentes. ON_PREM_PRODUCTION_READY não reavaliado. Ver [Registro 0075](REGISTROS/0075.md).

## Atualização — Registro 0074 / analytics baseline Restaurante (2026-10-06)

- Restaurante `codex/setup-workflow` @ `8a2b5907260cd9501f91fc79694016fd2ecb1b02`; Motoboy @ `bc3d9ced58694606d1252ca97e4dcf54562505ec` sem alteração. Main/tags/baselines preservadas; sem push.
- Semântica de relatórios centralizada e coberta por testes. Taxa de entrega não é ticket/faturamento de produtos; Earning é repasse; distâncias estimada/real e duração por etapa distinguíveis; denominadores/coberturas indicados; CSV protegido contra formula injection.
- Timezone de Company ausente, portanto volume horário/diário não é exibido; ticket comercial genérico só pode usar `amountMinor` por moeda e não é chamado de faturamento de produtos. Heatmap, SLA e rentabilidade seguem sem dados/modelos suficientes. Nenhuma migration/DB/API ou Motoboy alterados.
- `npm test`, analytics específico, `node --check` e `git diff --check` passaram. Browser/CDP carregou app/módulos sem exceções, porém E2E interativo ficou NOT_TESTABLE porque o perfil temporário não tem sessão autenticada e o painel permanece inert; auth/RBAC não foram contornados.
- ON_PREM_PRODUCTION_READY não reavaliado nesta campanha; estado anterior de deployment dos Registros 0068/0069 não foi reaberto. Ver [Registro 0074](REGISTROS/0074.md).

## Atualização — Registro 0073 / OCR Motoboy local e offline (2026-10-05)

- Motoboy `codex/setup-workflow` @ `bc3d9ced58694606d1252ca97e4dcf54562505ec`; Restaurante `codex/setup-workflow` @ `a48ab2532ca3bc9a31ccaaffdc482be0c84906b6` sem alteração. Baselines e `main` preservadas; sem push.
- OCR agora usa pipeline modular Tesseract.js/modelo português self-hosted, cache PWA, normalização PT-BR, candidatos e confidence por campo, limites de imagem e revisão obrigatória antes de salvar. Corpus sintético 14 layouts e Browser E2E Chromium offline passaram; 72 valores anotados corretos e nenhum falso preenchimento nos campos avaliados.
- Fotos, texto OCR e evidências permanecem locais e voláteis; câmera física/qualidade com fotos reais Android não testadas. Não houve alteração do contrato/sync/DB/migrations nem do Restaurante. Ver [Registro 0073](REGISTROS/0073.md).

## Atualização — Registro 0068 / recovery PostgreSQL + mídia não vazio encerrado (2026-10-05)

- Rehearsal real em databases exclusivos `rotamoto_disposable_0068_source` e `rotamoto_disposable_0068_restore`: lifecycle HTTP criou DeliveryProof filesystem canônica e blob real; recovery set cifrado/autenticado foi verificado e restaurado. ID `7f45a0c3-fe9a-40b2-b776-4b514bfe70cf`; SHA-256 dump cifrado `c7678cf206695e64bc3cb118569e9918017c838f6e00523b3b598c438d3d7d59`; 1 blob `image/png`, 9 bytes, hash `843ac23b1736b4487ec81cf7c07ddd9bb46ae5b7818c2c3843d99d62fa75f3c9`.
- Estrutura origem↔restore aprovada: migrations 15/15, 21 relações/contagens, 284 constraints, 58 indexes, 13 policies, 13 RLS e FORCE RLS. Tenant/Delivery/storageRef/MIME/tamanho/hash e conteúdo por SHA-256 coincidiram. Testes adversariais reais falharam fechados. Teardown dos DBs pelo operador e limpeza filesystem completos; grants temporários revogados; zero resíduos.
- Restaurante `codex/setup-workflow` @ `52829738bc7acaf7cc6e75eb12d4973921a4e3dc`; sem push. Motoboy sem alteração. `npm test`, guards E2E, security parity READ ONLY, audit, sintaxe e diff-check passaram.
- Gate **“recovery PostgreSQL + mídia não vazio”: ENCERRADO**. `ON_PREM_PRODUCTION_READY = NO`: ainda faltam volumes/chaves duráveis e cópia offline, scheduler/monitoramento, smoke real de PostgreSQL TLS/CA/proxy + SMTP/PUBLIC_BASE_URL + keystore/filesystem/readiness e RPO/RTO/decisões operacionais. `CLOUD_READY = NO`; validar providers e restore cloud no deployment escolhido. Hardlink físico NOT_TESTABLE em Android/Termux.

Ver [Registro 0068](REGISTROS/0068.md).

## Atualização — Registro 0067 / teardown E2E retido por auditoria imutável (2026-10-05)

Grant temporário de backup em `rotamoto_e2e` foi validado e integralmente revogado. Lifecycle autenticado criou DeliveryProof/blob; os dados funcionais e o diretório do blob foram removidos. O trigger append-only reteve 15 eventos de auditoria e FK mantém Company/User âncora. Não foi comprovado recovery set/restore não vazio; nenhuma auditoria foi alterada. Gate **ABERTO**, `ON_PREM_PRODUCTION_READY = NO`. Ver [Registro 0067](REGISTROS/0067.md).

## Atualização — Registro 0066 / grants removidos; autenticação impede recovery (2026-10-05)

O escopo temporário DBA em `rotamoto_e2e` foi confirmado por catálogo (CONNECT, USAGE, SELECT nas 21 relações; sem escrita/CREATE/TEMP) e depois integralmente revogado por `rotamoto_migrator`; pós-validação encontrou zero grants residuais. `rotamoto_backup` não autenticou via pgpass para `rotamoto_e2e` (`no password supplied`), então nenhuma fixture, backup ou restore foi iniciado. Restaurante permanece limpo em `40c9702feca4ab066bcaf73b9429dac60f341538`. Gate não vazio **ABERTO**; `ON_PREM_PRODUCTION_READY = NO`. Ver [Registro 0066](REGISTROS/0066.md).

## Atualização — Registro 0065 / recovery não vazio bloqueado (2026-10-05)

Preflight somente leitura confirmou `rotamoto_backup` sem CONNECT/USAGE em `rotamoto_e2e`. O lifecycle E2E aprovado sempre reverte a transação externa e remove o filesystem temporário, portanto `pg_dump` independente não enxerga a DeliveryProof. Nenhuma fixture, ACL, migration ou dado foi alterado. Gate “recovery PostgreSQL + mídia não vazio” **ABERTO**; `ON_PREM_PRODUCTION_READY = NO`. Ver [Registro 0065](REGISTROS/0065.md).

## Atualização — Registro 0060 / núcleo self-hosted (2026-10-05)

- Restaurante `codex/setup-workflow` @ `9b5fe50f3df976d2913e9408948d96ec840392e3`; Motoboy @ `9a1adfc445a0eb3d4bea83f1a15b701d804a8848`; histórico `codex/f9-browser-e2e-0057` @ `21437fa95b8def9c7452c531fba70f7f26823611`. Sem push; main/tags/baselines intactas. Registro 0060 é a única nova peça canônica desta rodada.
- Migration aditiva `0015_proof_media_upload_intents` aplicada em `rotamoto` e `rotamoto_e2e`; security parity passou em 15 checksums. Nenhuma fixture em `rotamoto`. Divergência material ao 0059: ledger estava ausente no banco operacional local; runner aplicou 0001–0015, e consultas read-only confirmam `companies=0`, `domain_records=0`.
- DeliveryProof upload/sync agora usa intent tenant-scoped e advisory lock compartilhado; GC dry-run por padrão, mínimo 45 dias, checagem de referência canônica e intent. Motoboy vincula upload ao ID local, mantendo assinatura/retry/offline.
- CLI separado de operador: status de storage/SMTP/secrets/backup/URL; secret stdin write-only; auditoria local. Keystore tem rotação staged, cópia segura e rollback. Backup PostgreSQL custom é stream AES-256-GCM, manifesto HMAC/checksum, retenção e restore limitado a `rotamoto_disposable_*`.
- PASS: `npm test` ambos, E2E lifecycle/guards/security, 15 checksums, node checks, diff check; `npm audit --omit=dev` ambos com zero vulnerabilidades. Browser/CDP não disponível nesta sessão; Chromium Android/Termux tinha falhado com exit 134 no Registro 0059. Backup+restore real não executado: `rotamoto_backup`/`rotamoto_restore`/target descartável inexistentes e precisam DBA. Não executar `npm run test:postgres`, pois grava em `rotamoto`.
- OPEN: snapshot/restore de mídia no backup, retenção de intents abandonadas, decisão/medição RPO/RTO, deployment real TLS/CA/SMTP/keys. BLOCKED: DBA role/alvo e restore rehearsal real. SELF-HOSTED: PG/API/email/MFA FUNCTIONAL; Restaurante/Motoboy PARTIAL sem browser; storage FUNCTIONAL no fluxo de prova/GC mas mídia ausente do backup; secrets PARTIAL; backup/restore BLOCKED. ON_PREM_PRODUCTION_READY=NO; CLOUD_READY=NO.
- Ver [Registro 0060](REGISTROS/0060.md) e [Registro 0059](REGISTROS/0059.md).

## Atualização — Registro 0059 / Integração self-hosted (2026-10-05)

- Restaurante `codex/setup-workflow` @ `a7762124197d3b1668e2be701c1dc3697a5a46cd`; Motoboy `codex/setup-workflow` @ `7d02b44b139bb8170b8909f6513c0ac280588ef4`; histórico em `codex/f9-browser-e2e-0057`, Registro 0059 salvo em `8ff99a12b9fbc9de07934aad0cdf93c04386a587`. Nenhum push; branches principais, tags e baselines intactas.
- Migration `0014_native_totp_lifecycle` aditiva aplicada em `rotamoto` e `rotamoto_e2e`; ledger 14/14. 0001–0013 intactas. Nenhuma fixture/teste escreveu em `rotamoto`.
- DeliveryProof filesystem autenticado integrado a Motoboy/sync, metadata canônica, hash, leitura protegida e UI de status; MFA TOTP nativo, recovery codes por digest, replay/rate limit/auditoria e UI nos dois apps; SMTP integrado a convite/recovery, links corretos e harness local SMTP test-only.
- `npm test` ambos; E2E lifecycle rollback, guards, security parity (14 checksums), migration status, `node --check`, `git diff --check` e `npm audit --omit=dev` ambos passaram. Auditorias: 0 vulnerabilidades.
- Browser E2E novo não concluiu: servidor temporário respondeu 404 na raiz e Chromium Termux encerrou com 134/inotify antes de segunda execução. Não houve correção no produto por causa desse runtime. Legacy `npm run test:postgres` omitido porque writes fixture em `rotamoto`; lifecycle seguro usou `rotamoto_e2e`.
- SELF-HOSTED CORE: PostgreSQL/API/Restaurante/Motoboy/email/MFA FUNCTIONAL; storage/secrets PARTIAL; backup/restore BLOCKED. Falta cleanup de blobs órfãos, superfície de configuração administrativa instalação/tenant, rotação do keystore e backup/restore PG criptografado com papel autorizado compatível com RLS forced.
- On-prem production-ready: NÃO. Cloud-ready: NÃO. iFood/99Food/Keeta, GPS/câmera físicos e providers remotos seguem externos/inerentes ou opcionais conforme Registro 0059. Ver [Registro 0059](REGISTROS/0059.md).

## Atualização — Registro 0057 / Browser E2E autenticado F9 (2026-10-05)

- Restaurante `codex/setup-workflow` @ `f6f99a41c5edbab04ef2994c6bbe3889f355ddba`; Motoboy `codex/setup-workflow` @ `268c716144a7b740b38ae732e3ebd6a4a438a28e`; histórico na branch `codex/f9-browser-e2e-0057`. Nenhum push; `main`, tags e baselines preservadas.
- Campanha CDP autenticada usou somente lifecycle test-only e `rotamoto_e2e`, com rollback/consulta tenant-scoped sem resíduo. `rotamoto` somente READ ONLY; fingerprint catálogo/ledger antes/depois idêntico: `0ce3aa0ae64db6398f54840d0894917c249cd76a0581b2f7f8e64aecd46303c9`.
- PASS: MFA/sessão/CSRF, CRUD Order/Delivery, vínculo de Driver, Route multi-stop, relatórios/eventos, ciclo Restaurante→PostgreSQL→Motoboy→PostgreSQL→Restaurante até DELIVERED, FAILED/RETURNED, retry offline, escopo tenant/Driver, API sem cache e sem secrets em browser storage, ledger negado e 8 viewports sem overflow. Nenhum finding ou erro JS/console na rodada final.
- FIXED: push duplicado de registros canônicos importados entre instalações, preservando UUID canônico por resolução tenant/type e `baseVersion`; além de regressões concretas de CSRF/sessão, transação multi-store, submit Route e lock assíncrono de ação Motoboy. Contratos e regressões atualizados nos apps.
- Sem bug interno aberto. O browser de reatribuição/fato atrasado com segunda identidade não cabe na fixture atual de um Driver e permanece NOT_TESTABLE_WITH_CURRENT_CAPABILITY; as suítes de API/sync cobrem as proteções. BLOCKED_EXTERNAL: email/recovery real, armazenamento operacional de segredo MFA, hardware câmera/GPS, blob remoto e iFood/99Food/Keeta. Sem teste ou aprovação desses serviços.
- `npm test` dos dois apps, guards/lifecycle E2E, checks de sintaxe e diff passaram. F9 local autenticada pode ser encerrada para capacidades disponíveis; F9 global fica condicionada ao critério de aceite externo. Ver [Registro 0057](REGISTROS/0057.md).

## Atualização — Registro 0056 / gate e lifecycle E2E (2026-10-05)

- Restaurante `codex/setup-workflow` @ `9d5b8ecca988eec18f4fcee3b2a2779270475547` (27 commits à frente do upstream antes desta atualização); Motoboy `codex/setup-workflow` @ `422c3edd7f5b05f13943733ec184dfc4edcf22d4`; histórico `main` @ `e0aa51b36ce1522619a3688bb2d65683fbff798d`. Commit local de implementação no Restaurante; sem push.
- Gate read-only 0055 repetido e aprovado: grants efetivos de runtime, PUBLIC, ownership de objetos, RLS/FORCE, policies, ledger e checksums 0001–0013 equivalentes. Owner de database difere com runtime sem ownership/CREATE/membership/SET ROLE e lifecycle funcional comprovando o modelo.
- Fixture test-only usa somente `rotamoto_e2e`; guards rejeitam alvo inseguro pré-conexão e identificam endereço/role após conectar. Owner provisionado por serviço, MFA/CSRF exigidos, Driver/Order/Delivery por serviços e sync, vínculo existente via endpoint. Rollback externo + consulta read-only tenant-scoped confirmaram zero resíduo. `rotamoto` ficou restrito à auditoria read-only.
- Passaram `npm run test:e2e-guards`, `npm run test:e2e-security`, `npm run test:e2e-lifecycle`, `npm test` e `git diff --check`. Fingerprint oficial de catálogo/ledger antes/depois do lifecycle idêntico: `c50f8de9bf4d6d4a88d0f56f56640b7793c51bfc6d9bf43d507306949b62e6e6`. Sem campaign Browser F9, providers reais ou alteração de migrations; F9 permanece aberta. A pré-condição de privilégios do E2E está liberada. Próximo passo: usar o lifecycle nas fixtures da campanha Browser F9 em `rotamoto_e2e`. Ver [Registro 0056](REGISTROS/0056.md) e [DEC-0007](DECISOES.md).

## Atualização — Registro 0055 / auditoria de privilégios E2E (2026-10-04)

- Restaurante `codex/setup-workflow` @ `df5e980c8072912281f47499fa1071acb9d14918`; Motoboy `codex/setup-workflow` @ `422c3edd7f5b05f13943733ec184dfc4edcf22d4`; histórico `main` @ `e0aa51b36ce1522619a3688bb2d65683fbff798d`. Os registros 0054/0055 agora estão apenas no repositório canônico; cópias não rastreadas removidas de Restaurante `docs/`. Nenhum commit corretivo foi necessário, sem push.
- Migrations 0001–0013 aplicadas no `rotamoto_e2e` e ledger confirmado. Após `REVOKE TEMPORARY ... FROM PUBLIC`, CONNECT/CREATE/TEMP de runtime/migrator estão conforme a matriz fornecida.
- Comparação dos catálogos em transações `READ ONLY`: equivalência reprovada. Divergem owner da database (oficial `u0_a436`, E2E `rotamoto_migrator`), `rotamoto_app` sem USAGE no schema E2E e grants ausentes em `audit_log`, `companies`, `credentials`, `identity_tokens`, `memberships`, `permissions`, `provisioning_requests`, `recovery_tokens`, `roles`, `sessions` e `users`. `PUBLIC` ainda tem CONNECT na database E2E e EXECUTE nas quatro funções do schema; tais ACLs não existem no oficial. Detalhes no [Registro 0055](REGISTROS/0055.md).
- RLS/FORCE, 12 policies, owners de schema/objetos e acesso negado de `rotamoto_app` ao ledger coincidem. Nenhum dado/schema/grant foi alterado nesta comparação. **Não iniciar fixtures/runtime/browser E2E** até avaliação administrativa e nova validação read-only. F9 aberta; não continuar além deste gate.

## Atualização — Registro 0054 / migrations na database E2E (2026-10-04)

- O modo de migration `--e2e` exige `NODE_ENV=test`, alvo exato separado, `up/status` somente e validação pré-conexão; os guardas passaram. `rotamoto_e2e` foi criada administrativamente e recebeu 0001–0013 sem modificar migrations nem tocar dados/schema de `rotamoto`.
- `status --e2e` confirmou as 13 migrations; o schema tem 12 policies e RLS/FORCE esperado. A divergência TEMP inicial foi corrigida administrativamente depois, conforme Registro 0055. Sem fixtures/browser ou bypass. Ver [Registro 0054](REGISTROS/0054.md).

## Atualização — Registro 0053 / viabilidade do E2E autenticado (2026-10-04)

- Restaurante `codex/setup-workflow` @ `63f50026cfddfc6139771a3040a9f9f00107586c`; Motoboy `codex/setup-workflow` @ `422c3edd7f5b05f13943733ec184dfc4edcf22d4`. Árvores limpas, main/tags/baselines preservadas; nenhum push ou commit de app.
- PostgreSQL oficial `127.0.0.1:5432/rotamoto` 18.6 consultado apenas por pgpass e transações read-only: runtime/migrator sem `CREATEDB`, superuser, `CREATEROLE` ou `BYPASSRLS`; database QA inexistente. Runner de migrations restringe `/rotamoto`. Sem database descartável criada ou privilégios administrativos novos, não foi possível construir o harness seguro nem executar smoke autenticado.
- Fingerprint antes/depois do banco oficial igual: OID 16389, 13 migrations, digest do ledger `5d41e67f362c2cbf87c1ec8ce204b1cd`, 12 tabelas com RLS forçada, 0 databases `rotamoto_e2e%`. Nenhum dado/role/grant/schema/configuração alterado. Portas QA temporárias fechadas.
- F9 aberta: P0/P1/P2/P3 = 0; sete grupos externos de 0052 inalterados. O impedimento do E2E autenticado é local e administrativo. Ver [Registro 0053](REGISTROS/0053.md).

## Atualização — Registro 0052 / F9 sessão e pré-condições E2E (2026-10-04)

- Motoboy: `codex/setup-workflow` @ `422c3edd7f5b05f13943733ec184dfc4edcf22d4`, árvore limpa; `main` `aad1c6c07499e4fdf5c931ce5ce9e92cde3f7478`; baseline peel `79c527b59d32d8b55236c62042acb868166ed4ad` intacta. Primeiro 401 anônimo não mostra mensagem de expiração; 401 com sessão anterior ainda informa expiração. Service worker v40.8 contém o helper.
- Restaurante: sem alteração, `codex/setup-workflow` @ `63f50026cfddfc6139771a3040a9f9f00107586c`, árvore limpa; main e baseline peel `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc` intactas.
- `npm test` Motoboy, `node --check` nos JS alterados e `git diff --check` passaram. CDP 360×800/393×873/1366×768 corrigiu P3 e revalidou P1/P2 + P3 anteriores; sem exceções/rejeições/falhas de request inesperadas.
- Auditoria read-only: status migrations 0001–0013 aplicado. Provisionamento de primeiro owner não é operacional (adapter `authorizeProvisioner` ausente); email/MFA fail-closed. Não há mecanismo de remoção integral de fixture mantendo audit/fatos. E2E autenticado requer desenho de fixture QA isolada, não usar o tenant/banco oficial sob a configuração atual.
- Contagem: P0/P1/P2/P3 abertos = 0. `BLOCKED_EXTERNAL` reavaliado de 8 para 7 grupos reais (email, MFA/secret storage, hardware GPS/câmera, blob e 3 providers); fixture de identidade/Driver é categoria B, não externa. F9 continua aberta. Sem push/fixture/alteração PostgreSQL. Ver [Registro 0052](REGISTROS/0052.md). Histórico terá commit separado.

## Atualização — Registro 0051 / QA ampliado F9 (2026-10-04)

- Restaurante: `codex/setup-workflow` @ `63f50026cfddfc6139771a3040a9f9f00107586c`, árvore limpa; `main` `8fcd9f0ffffe37047a79834161cc1f791f20d76f`; baseline peel `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc` intacta.
- Motoboy: `codex/setup-workflow` @ `69b1e76595ae4a4f6aee8021685761d03f034d91`, árvore limpa; `main` `aad1c6c07499e4fdf5c931ce5ce9e92cde3f7478`; baseline peel `79c527b59d32d8b55236c62042acb868166ed4ad` intacta. Sem push.
- Os dois P3 originais do Registro 0049 estão corrigidos. QA ampliado em 360×800, 393×873, 412×915, 768×1024, 1366×768 e 1920×1080; sem overflow horizontal, exceções JS ou unhandled rejections. P0/P1/P2 abertos = 0; novo P3 Motoboy: texto “Sua sessão expirou” em 401 anônimo embora o status seja “Sem sessão autenticada”.
- Browser usou somente perfis Chromium temporários, sem criação de usuário/tenant/Driver/Delivery ou credencial. IndexedDB observado: Restaurante `rota-moto-restaurante-local-v30` v6 e Motoboy `RotaMotoDB` v7; nenhum store foi limpo ou substituído. Formulários/modais foram abertos, sem salvar dados.
- API local iniciada em loopback com runtime para health/readiness e GET de sessão anônimo: live/ready 200, sessão 401 esperado. Nenhuma operação de escrita/administração/schema; API, servidores 8788/8789 e Chromium/CDP encerrados, portas fechadas. PostgreSQL oficial não foi alterado.
- Testes: `npm test` nos dois apps; `node --check` JS alterados; `git diff --check`; matriz e foco teclado CDP. iFood/99Food/Keeta, login real, email/MFA, GPS/câmera física e storage permanecem BLOCKED_EXTERNAL conforme capacidades já documentadas; F9 segue aberta.
- Commits: Motoboy `69b1e76595ae4a4f6aee8021685761d03f034d91`; Restaurante `63f50026cfddfc6139771a3040a9f9f00107586c`. Relatório/screenshot brutos fora do Git em `~/projetos/browser-tests/f9-round-2-2026-10-04/`.

## Atualização — Registro 0050 / F9 correção dirigida P1/P2 (2026-10-04)

- Motoboy: `codex/setup-workflow` @ `09bcf745965486e545649d875a03e77df01825d3`, árvore limpa; main `aad1c6c07499e4fdf5c931ce5ce9e92cde3f7478` e baseline `79c527b59d32d8b55236c62042acb868166ed4ad` intactas.
- Restaurante: `codex/setup-workflow` @ `996144b51cb36d0d19fbbc13a352c430b8915aef`, árvore limpa; main `8fcd9f0ffffe37047a79834161cc1f791f20d76f` e baseline `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc` intactas.
- Corrigidos os quatro achados P1/P2 do Registro 0049; um follow-up também impede que 401 obsoleto de `/identity/session` expire identidade posterior. `npm test` e CDP dirigido passaram. Sem push, PostgreSQL/schema/administração ou dados de QA persistidos.
- P3 não alterados. F9 continua aberta. Evidências, contagens e detalhes em [Registro 0050](REGISTROS/0050.md).

## Atualização — Registro 0047 / F8 preparação operacional (2026-10-04)

- Restaurante: `codex/setup-workflow` @ `22a06c248b3e9baa9c2ad047f9155d18921151f7`, árvore limpa; `main` `8fcd9f0ffffe37047a79834161cc1f791f20d76f`; baseline `v5.50-ui-mobile-fix5^{}` `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc` intactos.
- Motoboy: `codex/setup-workflow` @ `3e0f42b1129930a8d69d5a979b5da14149089fa7`, árvore limpa; `main` `aad1c6c07499e4fdf5c931ce5ce9e92cde3f7478`; baseline `v39.6-ui-mobile-fix2^{}` `79c527b59d32d8b55236c62042acb868166ed4ad` intactos. Nenhum push.
- F8: config production fail-closed, proxy/Host/origin/IP trust delimitados, security headers, timeouts/pool, readiness de schema, shutdown drenado e documentação de deploy/backup/restore/retention. Não houve migration nem alteração no PostgreSQL oficial.
- Motoboy: SW v40.5 limita cache a URLs exatas same-origin de shell, exclui API, espera abas existentes antes de ativar novo shell e não altera IndexedDB. Restaurante não possui SW próprio.
- `npm test` nos dois apps passou; testes focados runtime/security/readiness (PG oficial via rotamoto_app), migration status (0001–0013 via rotamoto_migrator), lifecycle, runbooks, PWA, checks JS e `git diff --check` passaram. Nenhum backup/restore/deploy/nginx foi executado.
- Classificação F8 **B — preparação operacional local concluída com bloqueios externos isolados**. Termux/nginx/PostgreSQL local não é produção. Registro detalha pendências de TLS/domínio, provider de secrets/KMS, DB/host de produção, RPO/RTO, retention, restore isolado e operadores.
- Commits: Restaurante `22a06c248b3e9baa9c2ad047f9155d18921151f7`; Motoboy `3e0f42b1129930a8d69d5a979b5da14149089fa7`. Próxima macrofase é F9, não iniciada.

## Atualização — Registro 0046 / F4 integrações externas (2026-10-04)

- Restaurante `codex/setup-workflow` HEAD `0ace64884a9f546368909073e60dbe5a8b363647`, árvore limpa; commit anterior `3e84fad04eb877b466a6757a4fedf2db8e0f66c8`. `main` preservada em `8fcd9f0ffffe37047a79834161cc1f791f20d76f`; baseline `v5.50-ui-mobile-fix5` preservada em `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`.
- iFood, 99Food e Keeta não têm integração externa real comprovada. Adapters/handlers antigos continham protocolo não verificado; labs eram sintéticos. Fronteiras agora falham fechado, API admin mostra estado tenant-scoped sem secrets, rotas provider respondem 503 e laboratório iFood fica só em memória sem criar Orders.
- Nenhuma migration ou mudança no PostgreSQL oficial/grants/RLS. Testes focados de integração/segurança/readiness, identidade UI/auditoria, `node --check` e `git diff --check` passaram; sem Browser QA, npm test amplo, test:postgres ou push.
- F4 classificada **B — infraestrutura local concluída; dependências externas isoladas**. Detalhes e classificação individual em [Registro 0046](REGISTROS/0046.md) e [PLANO_FINALIZACAO.md](PLANO_FINALIZACAO.md).
- Motoboy não alterado: `codex/setup-workflow` HEAD `2c82d094ef8a2f04aa436507a36682b4f36e95fc`, árvore limpa; main/baseline intactas. Próxima macrofase indicada pelo plano é F8, não iniciada; F9 pendente.

## Atualização — Registro 0045 / F7 UI/UX (2026-10-04)

- Restaurante: `codex/setup-workflow` @ `3e84fad04eb877b466a6757a4fedf2db8e0f66c8`, árvore limpa. Motoboy: `codex/setup-workflow` @ `2c82d094ef8a2f04aa436507a36682b4f36e95fc`, árvore limpa. Cada app tem commits separados de consolidação da UI e escopo das configurações; nenhum push.
- Conta autenticada/offline agora fica no header e usa diálogo modal acessível com foco controlado e fundo inerte. Restaurante ganhou UI administrativa para Membership↔Driver via endpoints existentes; Motoboy recebeu semântica correta de navegação/filtros, feedback anunciável e modais acessíveis.
- Safe areas/teclado virtual foram tratados; tokens/estilos de identidade consolidados, regras CSS mortas removidas e contraste do acento verde Motoboy ajustado. As telas de configuração informam que as preferências são locais e separam estimativas locais de Earning canônico. Nenhum domínio, sync, IndexedDB, contrato, PostgreSQL ou regra de negócio foi alterado.
- `npm test` passou nos dois apps; testes focados de identidade/sync, `node --check` e `git diff --check` passaram. A primeira execução detectou uma expectativa antiga de versão de assets no teste Motoboy; a expectativa foi alinhada aos arquivos já existentes (`sync-reconciliation`/`execution-workflow` v2 e app v40.2) e a suíte passou.
- F7 classificada **B — implementação concluída / Browser QA pendente para F9**. Sem Browser QA, screenshots, CDP ou dispositivos físicos nesta execução. Nenhuma alteração em `main` ou baseline: Restaurante `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`, Motoboy `79c527b59d32d8b55236c62042acb868166ed4ad`.
- Ver [Registro 0045](REGISTROS/0045.md), [PLANO_FINALIZACAO.md](PLANO_FINALIZACAO.md) e [PENDENCIAS.md](PENDENCIAS.md).

## Atualização — Registro 0043 / F6 Motoboy (2026-10-04)

- Motoboy: branch `codex/setup-workflow`, HEAD `d92e5915ca94dba80c37d234cac14634deadcd4f`, árvore limpa. Implementados ciclo de execução de DeliveryEvent, fluxo offline/outbox, GPS/assinatura local fail-closed, arquivo de tentativas na reentrega, reconciliação de Route/Earning, estado de sync, atualização das projeções e exclusão de `/api/` do cache PWA.
- Restaurante: branch `codex/setup-workflow`, HEAD `86e0185f66aa8e9342b6582ad8a38bd91dc9957d`, árvore limpa. Backend agora projeta `DELIVERY_ACCEPTED` e `DELIVERY_PICKED_UP`, preservando timestamps canônicos. Shared contract docs/scripts estão idênticos.
- F6 classificada **C — parcial** por lacuna de segurança: não existe vínculo canônico server-side User/Membership↔Driver, então o backend não prova atribuição individual nas operações/pull Motoboy. Não inferido por email/cliente. Provas remotas também dependem de storage provider; Browser QA permanece para F9.
- Testes: `npm test` Motoboy passou; `tests/test-domain-sync-postgres.js` passou contra PostgreSQL oficial via pgpass; node --check e git diff --check nos arquivos alterados passaram. Nenhuma migration/administração PostgreSQL, Browser QA, push ou mudança em main/tags/baselines.
- Baselines: Motoboy `79c527b59d32d8b55236c62042acb868166ed4ad`; Restaurante `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`. `main` preservada nos dois repositórios.
- Ver [Registro 0043](REGISTROS/0043.md), [PLANO_FINALIZACAO.md](PLANO_FINALIZACAO.md) e [PENDENCIAS.md](PENDENCIAS.md).

## Atualização — Registro 0042 / F5 Restaurante (2026-10-04)

- F5 está **implementada** (classificação B: Browser QA integrado fica para F9). Restaurante permanece em `codex/setup-workflow`, HEAD `104b552273059c1848dc2ca3f7b5df2d45b1c016`; a árvore está limpa após os commits `b85b57a5c661324f705022055e323c1c310a212c` e `104b552273059c1848dc2ca3f7b5df2d45b1c016`. `main` continua `8fcd9f0ffffe37047a79834161cc1f791f20d76f`; baseline `v5.50-ui-mobile-fix5` continua em `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`.
- Fluxos cobertos: criação/edição de pedidos; Delivery, atribuição/troca/cancelamento/reentrega; eventos/provas; Route com `deliveryIds` ordenáveis e sem relação inversa; cadastro Driver separado de GPS; ganhos/relatórios em unidades monetárias inteiras; indicadores de conclusão por `completedAt`; backup com aviso plaintext e merge sem sobrescrever; projeções sync canônicas e estado/rejeição visível.
- Corrigidos status executivos rebaixados por sync, exclusão física que quebrava Order/histórico, GPS editável no cadastro Driver, `driverId`/Earning ausentes na atribuição, falta de ID estável em pedidos legados e redelivery impossível no enforcement do servidor. A reentrega só é aceita depois de `DELIVERED`, `FAILED` ou `RETURNED` e gera audit_log via actor da sessão; `DELIVERY_RETURNED` agora atualiza a projeção canônica.
- Aplicativo: commit `b85b57a5c661324f705022055e323c1c310a212c` (`feat(restaurante): complete local-first operating flows`). Arquivos: `app.js`, `restaurant-operations.js`, `backend/domain/sync-service.js`, `index.html`, `styles.css`, `package.json`, `tests/test-restaurant-operations.js`, `tests/test-domain-sync-postgres.js`, `tests/test-sync-flows.js`. Nenhuma migration foi necessária; PostgreSQL oficial não teve alteração administrativa.
- Testes finais: Restaurante `npm test` e `npm run test:sync` passaram; teste PostgreSQL dirigido passou com `DATABASE_URL` runtime `rotamoto_app` e `MIGRATOR_DATABASE_URL` `rotamoto_migrator` via pgpass, sem senha na URL. Fixture transacional foi revertida; sem dados sintéticos residuais. `node --check` dos JS alterados e `git diff --check` passaram. Sem Browser QA.
- Motoboy permaneceu sem alteração: `codex/setup-workflow`, HEAD `3634b3da045500a1dbb84cb82bd967f03b332167`. Baseline do Motoboy `79c527b59d32d8b55236c62042acb868166ed4ad` intacta. Nenhum push, F4/F6/F7/F8/F9 ou mudança em `main` iniciada.
- Próxima fase recomendada no plano: F6 Motoboy. Bloqueios F3 externos continuam conforme Registro 0041; importação de pedidos reais depende de F4; browser integrado de F5 fica para F9.
- Ver [Registro 0042](REGISTROS/0042.md), [PLANO_FINALIZACAO.md](PLANO_FINALIZACAO.md) e [PENDENCIAS.md](PENDENCIAS.md).

# Estado Atual dos Projetos

Estado inspecionado em 2026-10-04, com atualizações registradas cronologicamente abaixo. Este documento resume somente fatos verificáveis nos checkouts locais; não presume estado de produção ou de serviços remotos. Atualização mais recente: Registro 0072.

## Atualização — Registro 0072 / QR seguro de Delivery (2026-10-05)

Restaurante `codex/setup-workflow` @ `a48ab2532ca3bc9a31ccaaffdc482be0c84906b6`; Motoboy `codex/setup-workflow` @ `2a1ec2a7cf4d90476cd38bcd1d6f3801c0503d6a`. O QR antigo com PII deixou de ser emitido; emissão autenticada no backend usa token Ed25519 versionado, tenant-bound, com revisão/expiração e chave privada no keystore. Motoboy valida assinatura/tenant/Delivery/Driver/revisão/estado, revalida online, suporta snapshot offline com aviso e exige confirmação antes de abrir. Decoder jsQR é local e incluído no shell offline. Não houve migration nem mudança do contrato/sync v1. `npm test` passou nos dois, assim como testes QR, `node --check` e `git diff --check`. Browser E2E e câmera física não foram testados: sem harness/browser host-managed aprovado disponível. A chave do deployment precisa ser provisionada/configurada pelo operador antes da emissão real. Baselines, main e tags preservadas; sem push. Ver [Registro 0072](REGISTROS/0072.md).

## Atualização — Registro 0071 / paridade do contrato v1 (2026-10-05)

Restaurante `codex/setup-workflow` @ `6fb45c0aee3d2d21c029d349f6fddc16dd4aff25`; Motoboy `codex/setup-workflow` @ `ffe2d66081a1845eebd61def4608fd7bf0d92816`. Regressão semântica cross-app adicionada aos `npm test` dos dois apps. Motoboy agora permite `baseVersion` opcional e positivo nas mesmas entidades que Restaurante; servidor continua removendo esse metadado antes de persistir canonical payload. Protocol/schema v1, IndexedDB e contrato documental não mudaram. `npm test`, node checks e diff check passaram. Sem PostgreSQL/migrations/fixtures/Browser E2E ou push; baselines preservadas. QR/OCR/analytics/frota híbrida/impressão não foram implementados. Ver [Registro 0071](REGISTROS/0071.md).

## Atualização — Registro 0070 / auditoria funcional cross-app (2026-10-05)

Auditoria e desenho somente leitura para frota híbrida, analytics, QR/scanner,
OCR e impressão. Os apps permanecem sem alterações. O contrato narrativo é igual,
mas há drift em `contract.js` nos campos `baseVersion`. O QR atual inclui PII e
deve ser substituído por payload opaco assinado antes de uso operacional mais
amplo. Frota logística externa, heatmap histórico, scanner, OCR independente de
layout e impressão estão ausentes ou parciais; migrations aditivas provavelmente
são necessárias para frota híbrida, SLA/custos/região e impressão centralizada.
Plano incremental e impactos completos em [Registro 0070](REGISTROS/0070.md).
O gate de recovery não vazio do 0068 permanece encerrado; o deployment 0069 não
foi reaberto. `ON_PREM_PRODUCTION_READY = NO`. Próxima ordem recomendada:
paridade contratual, QR seguro/scanner, OCR offline extensível, baseline de
analytics, fundação de provider manual, analytics geo/provider e impressão.

## Atualização — Registro 0049 / QA visual inicial F9 (2026-10-04)

- F9 começou com QA visual/renderizado e exploratório nos dois apps via Chromium 149/CDP, servidores loopback 8788/8789 e API local 8787. Matriz de 360×800, 393×873, 412×915, 768×1024, 1366×768 e 1920×1080; navegação, estados vazios, identidade anônima, modal Restaurante, modo offline/PWA e console/rede foram inspecionados.
- Resultado `F9_INITIAL_QA = PASS_WITH_FINDINGS`: P0 0, P1 2, P2 2, P3 2, BLOCKED_EXTERNAL 8. P1: Motoboy tem exceção durante setup e a captura “Nova corrida” falha; Restaurante pode ficar `#app.inert` após escolher modo local antes da resposta assíncrona de sessão. P2: boot de identity-ui Motoboy falha ao acessar controles removidos e bottom navigation Motoboy sobrepõe conteúdo no desktop. P3: estado sync quebra a hierarquia do card de ganhos Motoboy; Restaurante mostra mensagem de sessão expirada na primeira sessão anônima.
- Histórico visual: topbar/alinhamento, navegação horizontal mobile Restaurante, empty state do mapa, overflow horizontal de documento e modal/foco do Restaurante não apresentaram os defeitos históricos; bottom nav desktop do Motoboy foi reproduzida. Sem tabelas preenchidas/dados reais para validar conteúdo largo.
- Sem credenciais/tenant/conta real, sessão/Driver/Delivery de teste, envio de recovery/invite, MFA, hardware de câmera/GPS ou storage provider; capacidades de integração iFood/99Food/Keeta continuam BLOCKED_EXTERNAL. Sem contorno. Sem alteração de apps, PostgreSQL, config de Termux/nginx, main, tags ou baselines; nenhum push.
- Ambiente, passos, arquivos prováveis, evidências/screenshot, console/rede e classificação de cada achado: [F9_QA_INICIAL.md](F9_QA_INICIAL.md). Capturas/relatório brutos permanecem fora dos repos em `~/projetos/browser-tests/f9-initial-qa-2026-10-04/`.
- HEADs permanecem Restaurante `22a06c248b3e9baa9c2ad047f9155d18921151f7` e Motoboy `3e0f42b1129930a8d69d5a979b5da14149089fa7`; branches `codex/setup-workflow`; main e baselines mantidas. Só o repositório de histórico será commitado nesta execução.

## Atualização — Registro 0048 / reconciliação pré-F9 (2026-10-04)

- Restaurante: `codex/setup-workflow` @ `22a06c248b3e9baa9c2ad047f9155d18921151f7`; árvore limpa após auditoria. `main` `8fcd9f0ffffe37047a79834161cc1f791f20d76f`; baseline `v5.50-ui-mobile-fix5^{}` `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`.
- Motoboy: `codex/setup-workflow` @ `3e0f42b1129930a8d69d5a979b5da14149089fa7`; árvore limpa após auditoria. `main` `aad1c6c07499e4fdf5c931ce5ce9e92cde3f7478`; baseline `v39.6-ui-mobile-fix2^{}` `79c527b59d32d8b55236c62042acb868166ed4ad`.
- Contratos compartilhados `CONTRACT.md`, `contract.js` e `backup-format.js` são byte a byte idênticos. PostgreSQL oficial consultado sem DDL: migration status 0001–0013 aplicadas; suíte PostgreSQL passou com runtime/migrator por URLs sem senha e pgpass.
- `npm test` passou nos dois aplicativos; `node --check` passou para os arquivos JavaScript dos dois apps; `git diff --check` passou. iFood/99Food/Keeta permanecem fail-closed; nenhuma conectividade real inferida.
- Foram corrigidas descrições contraditórias antigas no plano/matriz: login/admin ainda listados como ausentes, Route→Delivery descrito como aberto, versões IndexedDB/migrations e backups apontados como anteriores, e providers antigos descritos como adapters ativos. Nenhum defeito de código concreto foi reproduzido; nenhuma alteração de app ou banco foi necessária.
- Classificação pré-F9: F1 B; F2 A; F3 B; F4 B; F5 B; F6 B; F7 B; F8 B. Pendências externas não impedem QA integrado local.
- **READY_FOR_F9 = YES.** Não existe pendência interna estrutural identificada que deva ser corrigida antes do Browser QA. F9 não foi iniciada nesta execução; sem browser/CDP/screenshots, sem push, sem alteração de main/tag/baseline ou configuração administrativa.

## Atualização — Registro 0044 / vínculo canônico User↔Driver (2026-10-04)

- Restaurante: `codex/setup-workflow` @ `ec0fc333ea2373c5ac6207fee7b3727a6da1c5ad`. Motoboy: `codex/setup-workflow` @ `f8f3e2e251bc54111e0f445c40cf18780dc9ccbb`. Histórico será commitado ao final; sem push.
- Migration `0013_membership_driver_binding` aplicada no PostgreSQL oficial `18.6`, `127.0.0.1:5432/rotamoto`, via `rotamoto_migrator`; conexão runtime permaneceu em `rotamoto_app`/pgpass. Não houve alteração de role/configuração administrativa.
- Membership guarda vínculo opcional único ao Driver canônico do mesmo tenant. API administrativa protegida por RBAC, CSRF, MFA e auditoria. Sessão retorna o Driver resolvido no servidor; não há inferência por dados do cliente.
- Sync Motoboy exige vínculo server-side; pull/domínio respeitam o Driver e push valida sob lock atribuição corrente de DeliveryEvent/LocationPoint/DeliveryProof. Reatribuição preserva fatos e notifica minimamente o Driver anterior; fatos atrasados ficam rejeitados/conflict no cliente, sem perder modo offline.
- Testes focados de migration/status, constraints/FKs/grants/RLS e API/sync PostgreSQL passaram; testes Motoboy de workflow/reconciliação, syntax checks e `git diff --check` passaram. Sem Browser QA, suites amplas ou fixtures persistidas.
- F6 classificada **B — implementação concluída / Browser QA pendente em F9**. Restam provider de blob e permissões/hardware físicos como capacidades externas, sem bloquear implementação. Não iniciadas F4/F7/F8/F9. Baselines e main intactas; sem push.

## Atualização — Registro 0041 / F3 (2026-10-04)

- F3 implementada localmente até o limite seguro, classificada **PARCIAL** somente por dependências operacionais externas: primeiro owner/operator auditável, MFA enrollment/verificação com armazenamento seguro de chave e entrega real de convite/recuperação por email. Não existe signup público nem bypass MFA. Browser QA foi deliberadamente adiado para F9 e não mantém a implementação F3 aberta.
- Restaurante adicionou lifecycle administrativo de roles/memberships/convites, subset permission grants, proteção transacional do último owner e prevenção de autoelevação; alterações auditadas. Migration aditiva `0012_identity_rbac_lifecycle` aplicada pelo migrator oficial. APIs de criação/atualização de role, mudança de membership e convite usam sessão, CSRF, tenant da sessão, MFA exigida e erros sanitizados.
- Ambos os clientes agora têm login/logout, restauração e expiração de sessão, troca de tenant validada, recuperação/aceitação de convite, challenge MFA fail-closed, estados de loading/erro e sincronização best-effort após autenticação. Senha, session token, CSRF e tokens de recuperação/convite não são persistidos em IndexedDB/localStorage. O Motoboy diferencia modo local/offline de sessão autenticada; a UI do Restaurante expõe administração conforme permission keys e mantém profiles locais explicitamente separados.
- Corrigidos: POST de roles sombreado por GET; MFA ausente no fluxo de convite; último owner podia ser rebaixado em corrida; ausência das telas/clientes de identidade; assets/scripts duplicados/quebrados no Motoboy; campo oculto visível por CSS. Implementados testes de UI/API e sincronizados `identity-ui.js`/`.css`.
- PostgreSQL oficial `18.6`, `127.0.0.1:5432/rotamoto`, migrations 0001–0012 aplicadas; runtime continua `rotamoto_app`, DDL via `rotamoto_migrator`, RLS/FORCE preservada. Nenhuma role/configuração administrativa foi alterada nesta execução.
- Testes de fechamento: `npm test` nos dois apps e `npm run test:postgres` no Restaurante passaram; `node --check` nos JS modificados e `git diff --check` passaram. Sem Browser QA, sem push, sem dados sintéticos persistentes.
- Restaurante: branch `codex/setup-workflow`, HEAD `03634a6199cdc6b94440c55367f652f66df6e68f`; commits F3 `5a814d8` e `03634a6`. Motoboy: branch `codex/setup-workflow`, HEAD `3634b3da045500a1dbb84cb82bd967f03b332167`; commit F3 `3634b3d`. `main` preservada; tags/baselines permanecem Restaurante `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc` e Motoboy `79c527b59d32d8b55236c62042acb868166ed4ad`.
- Ver [Registro 0041](REGISTROS/0041.md) e [PLANO_FINALIZACAO.md](PLANO_FINALIZACAO.md). Próxima fase recomendada: F5. F4 não foi iniciada.

## Atualização — Registro 0040 (2026-10-04)

- F2 concluída para as operações internas v1 definidas: Restaurante adicionou consulta tenant-scoped para Order, Delivery, Route, Driver, DeliveryEvent, LocationPoint, DeliveryProof e Earning; leitura administrativa de Company, memberships, roles/permissões e metadados de integrações; health/readiness PostgreSQL; erros/request IDs/logs estruturados e documentação `rota-moto-restaurante/docs/API-v1.md` no app.
- Todas as leituras derivam tenant da sessão e verificam permission key; RLS/FORCE permanece defesa adicional. Não foi criado CRUD de domínio paralelo ao sync. As mutações de domínio seguem nos serviços/use cases de sync com ACK por operação. A API administrativa não revela `secret_ref` ou credenciais.
- Migration `0011_runtime_integration_read` concedeu somente SELECT em `integrations` e `external_accounts` a `rotamoto_app`; sem grants de escrita ou alteração de 0001–0010. Aplicada com `rotamoto_migrator`; status confirmou 0001–0011. PostgreSQL oficial continua 18.6 em `127.0.0.1:5432/rotamoto`.
- Testes: `npm test` e `npm run test:postgres` Restaurante passaram contra a instância oficial; cobrem migração/rollback/reapply, RLS, privilégios, endpoints, tenant, RBAC, sessão, sync e readiness. `node --check` em todos os JS alterados e `git diff --check` passaram. Sem Browser QA; sem dados sintéticos persistidos.
- Restaurante: `codex/setup-workflow`, HEAD `3cd0476e24feec8834028165da23a42d7b94db0e`, commits `3c5cd4b` e `3cd0476`, árvore limpa. CORS atende somente `ALLOWED_ORIGIN`, com preflight e CSRF; testes específicos de origem aceita/negada passaram. Motoboy sem alteração, branch `codex/setup-workflow`, HEAD permanece `f1ac938ca2fde6150e5f24b94b8125d466e19e24`, árvore limpa.
- Baselines intactas: Restaurante tag peel `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`; Motoboy tag peel `79c527b59d32d8b55236c62042acb868166ed4ad`. `main` dos dois apps não alterada; nenhum push.
- Mutação de memberships/roles e convites genéricos requer política de lifecycle/RBAC da F3; primeiro operador/email/MFA continuam fail-closed. Integrações reais/deploy permanecem F4/F8. F2 não fica aberta por essas fases. Ver [Registro 0040](REGISTROS/0040.md) e [PLANO_FINALIZACAO.md](PLANO_FINALIZACAO.md).

## Atualização — Registro 0039 (2026-10-04)

- F1 implementada e encerrada na classificação **B: implementação concluída / Browser QA pendente para F9**. O plano não mantém F1 aberta por QA real posterior; F2 não foi iniciada.
- Restaurante: `codex/setup-workflow`, HEAD `f837268222b351145116690c6cee7649b9a09c78`, árvore limpa; commits F1 `40f712f` e `f837268`. Motoboy: `codex/setup-workflow`, HEAD `f1ac938ca2fde6150e5f24b94b8125d466e19e24`, árvore limpa; commits F1 `89deced` e `f1ac938`.
- Baselines preservadas: Restaurante `v5.50-ui-mobile-fix5` → `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`; Motoboy `v39.6-ui-mobile-fix2` → `79c527b59d32d8b55236c62042acb868166ed4ad`. `main` dos apps não foi alterada; sem push.
- Contrato `CONTRACT.md`/`contract.js` byte a byte idêntico nos apps. Schemas canônicos v1 atualizados; Route→Delivery representa 0..N por `Route.deliveryIds`, sem campo inverso; o backend valida tenant/existência/tombstone, exclusividade de Route ativa, serializa concorrência e audita alterações.
- Earning usa `amountMinor` inteiro seguro, moeda explícita, componentes tipados e `rule`/`ruleVersion` opcionais; Restaurante calcula/escreve e Motoboy apenas consome. Provas usam metadata + storageRef/SHA-256, PNG/JPEG até 8 MiB; adapter de blob falha fechado enquanto não configurado e Data URL permanece somente local/legado.
- Backup Local-First v1 exporta todas as stores, remove campos de credenciais/sessão/CSRF/MFA/tokens/secrets e limita Data URL legado a PNG/JPEG de 8 MiB. Restore pede confirmação e faz merge atômico apenas de chaves ausentes, preservando colisões, outbox, conflitos e tombstones. Corrigido no Motoboy o export não implementado e o restore antigo que substituía os dados correntes.
- IndexedDB não precisou de novo store/índice ou bump: registry do Registro 0038 permanece nas versões Restaurante 6 e Motoboy 7. PostgreSQL oficial 18.6 (`127.0.0.1:5432/rotamoto`) aplicou migrations 0009–0010 via `rotamoto_migrator`; `migrate.js status` confirmou 0001–0010. Não houve alteração de role/configuração PostgreSQL.
- Testes: `npm test` passou em ambos; `npm run test:postgres` passou (migrations/RLS, identidade/HTTP e domínio/sync). Após adicionar `ruleVersion`, testes de schema nos dois apps e teste PostgreSQL de domínio/sync passaram novamente; `node --check` e `git diff --check` passaram. Sem Browser QA e sem dados sintéticos persistidos.
- Registro detalhado: [Registro 0039](REGISTROS/0039.md). Plano e pendências atualizados; sem nova decisão arquitetural além das decisões de domínio aprovadas nesta tarefa.

## Atualização — Registro 0038 (2026-10-04)

- F1.1 concluída: [MODELO_DADOS.md](MODELO_DADOS.md) mapeia entidades, campos conhecidos/desconhecidos, authority CRUD/tombstone, IndexedDB, PostgreSQL/API/sync, IDs/revisões/relations/constraints/indexes, offline/conflict/legacy, sensibilidade e retenção.
- Restaurante: `codex/setup-workflow`, HEAD `3efe7c3c8bb866d8c028a91ada00d03efa346914` (base `09f0c8c` + correção `3efe7c3`); DB_VERSION 4→6 com registry explícito e índices secundários não únicos.
- Motoboy: `codex/setup-workflow`, HEAD `a99356e1472e94b958c63bbebe985d3505bc4fa7` (base `f852b6d` + correção `a99356e`); DB_VERSION 5→7 com registry, índices e atualização do cache/service worker. Os upgrades não regravam/apagam registros; marker fica em meta e erro aborta versionchange transaction.
- PostgreSQL oficial 18.6 verificado read-only/status via `rotamoto_migrator`; migrations 0001–0008 aplicadas. Nenhum dado/schema/role foi alterado. Nenhuma migration PostgreSQL nova; domínio permanece JSONB enquanto campos/consultas não justificarem normalização. CONTRACT/contract.js permaneceram idênticos nos dois repos.
- Testes dirigidos: migration registry em ambos; lifecycle storage Motoboy; `node --check` dos JS/testes/service worker alterados; validação package JSON e `git diff --check` passaram. Sem `npm test` amplo, `test:postgres` amplo ou Browser QA. Banco local real/browser não foi aberto.
- F1 está **parcial**, não concluída: além de Route→Delivery, schema de algumas entidades e retenção, exports atuais são parciais e restore seguro de estado sync precisa semântica/testes. Próximo bloco permanece F1.2, sem iniciar F2. Ver [Registro 0038](REGISTROS/0038.md) e [PLANO_FINALIZACAO.md](PLANO_FINALIZACAO.md).

## Atualização — Registro 0037 (2026-10-04)

- Foi criado [PLANO_FINALIZACAO.md](PLANO_FINALIZACAO.md) como fonte de verdade para concluir os dois aplicativos. Reconcilia DEC-0002–0006, Registros 0001–0036, contrato, código, IndexedDB estático, migrations 0001–0008, catálogo PostgreSQL read-only, API, integrações e UI.
- Restaurante: `codex/setup-workflow` @ `df562f7fd26fb93a2f3c857234987fa1d34800c9`, árvore limpa; baseline `v5.50-ui-mobile-fix5` peel `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`. Motoboy: `codex/setup-workflow` @ `6a1574f6a72e5ed87b0b8cbf16a3c90533d68b22`, árvore limpa; baseline `v39.6-ui-mobile-fix2` peel `79c527b59d32d8b55236c62042acb868166ed4ad`.
- PostgreSQL oficial 18.6 em `127.0.0.1:5432/rotamoto`; migrations 0001–0008 aplicadas. Catálogo read-only: 20 tabelas, 12 tenant-scoped com RLS ENABLE/FORCE, 50 índices, 258 constraints catalogadas. Nenhuma alteração no banco.
- Nenhuma alteração nos aplicativos, `main`, tags ou baselines. Sem Browser QA, QA end-to-end ou suites amplas. Sync/reconciliação 0034–0036 foi aceito como concluído, sem reimplementação.
- Ordem planejada: F1 modelo de dados; F2 backend/API; F3 identidade; F5/F6 fluxos dos apps; F4 integrações em paralelo; F7 UX; F8 produção; F9 QA final. Primeiro bloco recomendado: matriz por entidade/campo entre CONTRACT, IndexedDB dos dois apps, PostgreSQL/API e fixtures legadas, antes de migrations.
- Ver [Registro 0037](REGISTROS/0037.md). Commit somente no histórico; sem push.

## Atualização — Registro 0036 (2026-10-04)

- Restaurante: `codex/setup-workflow`, commit `df562f7fd26fb93a2f3c857234987fa1d34800c9` após `de53138cf68a4abba42530158fb793064e85069f`; sync agora reconcilia pull canônico em Inbox e projeções IndexedDB, preservando conflitos/edições locais.
- Motoboy: `codex/setup-workflow`, commit `6a1574f6a72e5ed87b0b8cbf16a3c90533d68b22` após `1eb7e6ae2a1fea31dd7e10e72c52892cd1ce5fae`; Delivery atribuída, Order, eventos, provas, pontos e earnings recebidos são associados às projeções/cache sem duplicar eventos ou substituir execução pendente.
- ACK por operação diferencia accepted/duplicate/rejected/conflict; IDs/revisões canônicos e estado são persistidos. Outbox mantém retry de rede e não repete automaticamente a mesma rejeição/conflito. Sync calcula status, restaura sessão existente, renova CSRF em caso de concorrência entre abas, serializa e continua paginação limitada.
- `npm test` passou nos dois apps; `npm run test:postgres` passou no Restaurante contra PostgreSQL oficial (migrations/RLS, identidade/CSRF/tenant e sync canônico). Syntax checks e `git diff --check` passaram também após correção de paginação. Sem Browser QA, conforme solicitado.
- Sem login visual/owner operacional enquanto MFA e identidade operacional não existirem; contrato ainda não define vínculo Route→Delivery; QA end-to-end via CDP fica para etapa posterior. Email, domínio/TLS e integrações externas permanecem dependências externas.
- `main` e baselines permanecem inalteradas; sem push. Detalhes no [Registro 0036](REGISTROS/0036.md).

## Atualização — Registro 0035 (2026-10-04)

- Restaurante: branch `codex/setup-workflow`, commit `78e10f2217edc053e2d0193b1b297d7e7fc16bd3`; árvore limpa. Migration 0008 associa instalação sync à identidade que a registrou. Serviço impõe ownership por entidade/campo, revisão canônica e ACK por operação; `source.app` não seleciona autoridade.
- Motoboy: branch `codex/setup-workflow`, commit `d88aeea9cbfedfa2e7e0e46e2437fec39155e5f2`; árvore limpa. Transporte Local-First envia fatos de execução/localização/provas, sem publicar Delivery, Earning ou dados administrativos como canônicos.
- `CONTRACT.md` e `contract.js` estão sincronizados. Restaurante escreve Order/Earning/Route/Driver e planejamento/cancelamento de Delivery; Motoboy escreve eventos de execução, LocationPoint e DeliveryProof. `DeliveryEvent` é imutável/idempotente. ACK individual distingue accepted/duplicate/rejected/conflict; retry usa IDs/revisões, sem LWW.
- Ambos preservam IndexedDB/outbox/inbox/syncState e operação offline. ACK só é aplicado após resposta; pull é keyset e cacheado sem sobrescrever projeções locais. Login/CSRF existem como helpers de sync, mas não há fluxo visual de login; merge de snapshots ao modelo da UI ainda requer reconciliação que preserve alterações pendentes. Sem Browser QA.
- `npm test` passou em ambos; `npm run test:postgres` passou no Restaurante contra PostgreSQL oficial; migration status confirma 0001–0008. Sintaxe JS e `git diff --check` passaram. Nenhum dado sintético persistiu.
- `main` permanece Restaurante `8fcd9f0ffffe37047a79834161cc1f791f20d76f` e Motoboy `aad1c6c07499e4fdf5c931ce5ce9e92cde3f7478`; baselines preservadas em `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc` e `79c527b59d32d8b55236c62042acb868166ed4ad`. Sem push. Detalhes em [Registro 0035](REGISTROS/0035.md).

## Atualização — Registro 0034 (2026-10-03)

- Restaurante: `codex/setup-workflow`, commit `e3e0656` (`feat(sync): add canonical tenant domain API`), árvore limpa após commit. Migrations `0005`–`0007` aplicadas pelo migrator no PostgreSQL oficial; `migrate.js status` confirma 0001–0007 aplicadas.
- Schema inclui `sync_installations` e `domain_records` canônicos, relações/aliases tenant-scoped, idempotência por pacote/evento, FK/checks/índices, RLS ENABLE/FORCE e grants runtime mínimos. API loopback `POST /api/sync/push` e `GET /api/sync/pull` usa sessão/RBAC `sync.push`/`sync.pull`, CSRF e tenant derivado server-side.
- `npm run test:postgres` e `npm test` Restaurante passaram; `npm test` Motoboy passou; checks de sintaxe e `git diff --check` passaram. Fixtures do novo teste PostgreSQL foram revertidas; nenhum dado sintético permaneceu. Sem Browser QA.
- Motoboy não foi alterado: branch `codex/setup-workflow`, HEAD `c0e019d607a0e713f308447e4581ef60e09ddf6e`, árvore limpa.
- PostgreSQL confirmado: 18.6, `rotamoto_app` em database `rotamoto`; `rotamoto_migrator` executou migrations. Nenhuma alteração administrativa de roles/ownership/grants foi feita nesta execução.
- Restaurante `main` preservada em `8fcd9f0ffffe37047a79834161cc1f791f20d76f`; baseline `v5.50-ui-mobile-fix5` em `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`. Motoboy `main` preservada em `aad1c6c07499e4fdf5c931ce5ce9e92cde3f7478`; baseline `v39.6-ui-mobile-fix2` em `79c527b59d32d8b55236c62042acb868166ed4ad`. Nenhuma tag/branch protegida ou contrato foi alterado; sem push.
- Limites: os apps ainda não chamam a API; ownership por campo de Delivery e ack/retention não estão definidos; `Earning` diverge entre o dono financeiro no contrato e o pacote Motoboy; source.app é metadado cliente. Detalhes e próximos passos em [Registro 0034](REGISTROS/0034.md).

## Atualização — Registro 0033 (2026-10-03)

- Restaurante: `codex/setup-workflow`, HEAD `c96907bc46165ec8ff2f7dda721bdc6b8160b0a2`, árvore limpa; commit `fix(db): enforce dedicated migration role`. `main` permanece `8fcd9f0ffffe37047a79834161cc1f791f20d76f`; baseline `v5.50-ui-mobile-fix5` continua no SHA `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`.
- O checkpoint completo foi validado e o script administrativo do Registro 0032 foi executado manualmente com sucesso pelo operador DBA. Não foram usados `u0_a436`, sua senha ou `.pgpass` por esta execução; conexões foram somente como `rotamoto_app`/`rotamoto_migrator` via mecanismo existente.
- Catálogo PostgreSQL 18.6 confirma: database `rotamoto` owned pela role DBA de emergência; schema, 18 tabelas e duas funções owned por `rotamoto_migrator`; ambas roles LOGIN sem SUPERUSER/CREATEDB/CREATEROLE/BYPASSRLS. Runtime tem CONNECT/USAGE e DML explícito, sem CREATE/TEMP/DDL, sem `schema_migrations`, sem DELETE/TRUNCATE e sem UPDATE/DELETE de auditoria. Migrator pode criar objetos e ler o ledger.
- Dez policies tenant permanecem com RLS ENABLE/FORCE. Trigger append-only de `audit_log` rejeitou UPDATE e DELETE; runtime default-deny e cross-tenant também passaram. ACL padrão global foi ajustada para que funções futuras do migrator não recebam EXECUTE de PUBLIC.
- Runner usa `MIGRATOR_DATABASE_URL` e confere role/destino/conexão; servidor usa `DATABASE_URL` como `rotamoto_app`, valida loopback e faz preflight de `current_user`. `npm run test:postgres`, `node tests/test-server-security.js`, `migrate.js status`, smoke HTTP (health 200 e login sintético 401 esperado), `node --check` dos JS alterados e `git diff --check` passaram. Suites reverteram fixtures; nenhuma conta/tenant de teste foi mantida. Não foi executada bateria ampla nem Browser QA.
- Motoboy permaneceu sem alteração em `codex/setup-workflow`, HEAD `c0e019d607a0e713f308447e4581ef60e09ddf6e`, árvore limpa; baseline permanece `79c527b59d32d8b55236c62042acb868166ed4ad`. Sem push.
- Após revisar DEC-0002 e pendências, nenhum bloco subsequente foi implementado: owner real depende de adapter/prova de titularidade, email e MFA/KMS; integrações e sync/import dependem dessas capacidades e do contrato/rollout Local-First. Serviço permanece loopback. Ver [Registro 0033](REGISTROS/0033.md).

## Atualização — Registro 0032 (2026-10-03)

- Restaurante: preparação versionada para split DBA/migrator/runtime commitada como `70e42e0` em `codex/setup-workflow`. Inclui script SQL administrativo ainda não executado, runbook de backup/execução manual/validação/rollback e ajuste documental; nenhuma migration foi alterada.
- Auditoria PostgreSQL foi somente leitura via `rotamoto_app`: database/schema/18 tabelas ainda pertencem ao runtime; duas funções e trigger; nenhuma sequence/default ACL customizado; dez tabelas continuam RLS `FORCE`. `u0_a436` aparece como superuser nos catálogos, mas não foi autenticado nem teve senha solicitada/lida.
- Script atribui database ao DBA, objetos de `rotamoto` ao futuro `rotamoto_migrator`, e grants DML específicos ao HTTP `rotamoto_app`. Script não executado: checkpoint completo, configuração segura da senha do migrator e verificações pós-split continuam pendentes.
- `node --check backend/postgres/migrate.js` e `git diff --check` passaram; sem testes amplos/browser. O harness `test:postgres` ainda mistura conexão migration e runtime. Motoboy não mudou; baselines e `main` intactas. Ver [Registro 0032](REGISTROS/0032.md).

## Atualização — Registro 0031 (2026-10-03)

- Restaurante e Motoboy permanecem limpos em `codex/setup-workflow`, nos HEADs `7403ab9736775f078c7ec40c7a9312d1c03d94c9` e `c0e019d607a0e713f308447e4581ef60e09ddf6e`. Nenhum commit de aplicativo foi criado.
- PostgreSQL oficial 18.6 em `127.0.0.1:5432/rotamoto` aceita conexão por `.pgpass` somente como `rotamoto_app`. Essa role não é superuser, não cria roles, não faz bypass de RLS, mas é owner do database/schema/tabelas e tem `CREATE` no database/schema.
- Não há credencial DBA disponível no `.pgpass`. O dump completo foi bloqueado por RLS forced em `audit_log`; o artefato parcial foi marcado `.incomplete`. Dump somente de schema foi validado, mas não constitui checkpoint de dados.
- Nenhuma role/grant/ownership, migration, configuração PostgreSQL, código, main ou baseline foi alterada. `migrate.js status` e conexão Node da aplicação passaram; separação de privilégios permanece bloqueada até acesso DBA seguro e checkpoint completo. Detalhes no [Registro 0031](REGISTROS/0031.md).

## Atualização — Registro 0030 (2026-10-03)

- Restaurante: `codex/setup-workflow`, HEAD `7403ab9736775f078c7ec40c7a9312d1c03d94c9`, árvore limpa após commit. Migration `0004_foundation_integrity_constraints` aplicada ao PostgreSQL oficial; nenhuma migration anterior foi editada.
- Validação cobriu 17 tabelas de domínio, 25 FKs, 10 tabelas RLS forçadas, checksums, migrations ausentes, lock concorrente, reexecução idempotente, rollback de DDL e clean install em schema temporário revertido. `npm run test:postgres`, `npm test`, syntax checks e `git diff --check` passaram.
- PostgreSQL 18.6 continuou em `127.0.0.1:5432`/`rotamoto`, conexão `rotamoto_app` via `.pgpass`; nenhuma role, privilégio, ownership ou configuração foi alterada. Nenhum dado sintético permaneceu.
- Lacuna crítica: `rotamoto_app` é proprietário do database, schema e das tabelas; owner pode mudar policies/triggers e RLS. Separação entre runtime e migration/owner requer operação administrativa de ownership/grants, não permitida nesta etapa. Portanto a fundação não está pronta para exposição nem para fases operacionais que dependam dessa fronteira.
- Motoboy permaneceu limpo em `codex/setup-workflow`, HEAD `c0e019d607a0e713f308447e4581ef60e09ddf6e`. Baselines e `main` dos aplicativos permaneceram intactas; sem push.

## Atualização — Registro 0029 (2026-10-03)

- Restaurante: branch `codex/setup-workflow`, HEAD `014c286c1957c77a687d4bcfb0d0f1a666b408ad`, árvore limpa após commit. API HTTP de identidade montada no servidor loopback; endpoints e controles estão detalhados no [Registro 0029](REGISTROS/0029.md).
- A camada HTTP conecta-se ao PostgreSQL oficial 18.6 em `127.0.0.1:5432`, banco `rotamoto`, usuário `rotamoto_app`, usando `.pgpass`. Fixtures sintéticas foram revertidas; queries posteriores confirmaram zero tenants/usuários de teste persistidos.
- Argon2id usa `argon2` 0.45.1 compatível com Node >=18; addon compilado no Termux. `npm test`, `npm run test:postgres`, HTTP direcionado, `npm audit --omit=dev`, sintaxe JS e `git diff --check` passaram. Smoke do servidor: health 200 e sessão anônima 401.
- Motoboy permaneceu sem alteração em `codex/setup-workflow`, HEAD `c0e019d607a0e713f308447e4581ef60e09ddf6e`. Baseline Restaurante `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc` e `main` `8fcd9f0ffffe37047a79834161cc1f791f20d76f` intactos; sem push.
- Provisionamento real continua fechado sem adapter de operador, prova de titularidade, email, HTTPS e MFA/KMS. Não há UI/browser flow integrado; sessão de owner permanece bloqueada por MFA obrigatória. O rate limit é local por processo/socket; proxy/múltiplas instâncias exigem configuração explícita antes do deploy.

## Atualização — Registro 0028 (2026-10-03)

- Restaurante: branch `codex/setup-workflow`, HEAD final `5c6e9b4fc64bfad62d7011c14135fa273ae80788`; commits `f521431310a0bc29c4a21f6b9f1d354ff3c7e875` (serviços de identidade) e `5c6e9b4fc64bfad62d7011c14135fa273ae80788` (cobertura de expiração de sessão); árvore limpa.
- PostgreSQL oficial 18.6/`rotamoto` em `127.0.0.1:5432`, usuário `rotamoto_app` por `.pgpass` modo 600; migrations 0001–0003 aplicadas. Testes transacionais foram revertidos; tabelas de tenant, conta, token, sessão e auditoria sem registros sintéticos persistidos.
- Provisionamento, Argon2id, convite/verificação, recovery, sessão/CSRF, RBAC e contexto RLS estão implementados como serviços internos e passaram testes. Não existe endpoint/API conectado; autorização real de provisionador, email/HTTPS e MFA/KMS faltam. Identidade requer Node >=24.7 por `crypto.argon2` release-candidate; o serviço existente declara Node >=18.
- `npm test`, `npm run test:postgres`, syntax checks, `git diff --check` passaram nos apps. Motoboy permaneceu sem mudança. Audit: Restaurante offline zero vulnerabilidades (online sem DNS); Motoboy online zero.
- Baselines e `main` não mudaram; sem push. Detalhes em [Registro 0028](REGISTROS/0028.md).

## Atualização — Registro 0027 (2026-10-03)

- Restaurante: commit `a82160037e4538525e398db70d25aef4165e1c38` em `codex/setup-workflow`; schema/migration DEC-0002 Fase 1 aplicado no PostgreSQL oficial 18.6 em `127.0.0.1:5432`, banco `rotamoto`, usuário `rotamoto_app` via `.pgpass`. Não foram criadas contas/tenants ou endpoints de login/API.
- Motoboy permaneceu sem alterações nesta execução em `codex/setup-workflow`, HEAD `c0e019d607a0e713f308447e4581ef60e09ddf6e`. O Restaurante está em `codex/setup-workflow`, HEAD final `a82160037e4538525e398db70d25aef4165e1c38`.
- `npm test` passou nos dois; PostgreSQL migration/RLS, sintaxe JS, `git diff --check`, `npm audit` e Browser QA desktop/tablet/mobile passaram. Captura sintética de câmera e finalização Motoboy com assinatura sobreviveram ao reload. Varredura não encontrou novo bug de aplicação.
- Baselines continuam Restaurante `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc` e Motoboy `79c527b59d32d8b55236c62042acb868166ed4ad`; `main` inalterada; sem push. Fase 2 depende de prova operacional de titularidade e serviço de email; KMS/secret manager e demais fases também permanecem pendentes. Veja [Registro 0027](REGISTROS/0027.md).

## Atualização — Registro 0026 (2026-10-03)

- Motoboy: correção da concorrência entre abas commitada como `c0e019d607a0e713f308447e4581ef60e09ddf6e` em `codex/setup-workflow`; HEAD final `c0e019d607a0e713f308447e4581ef60e09ddf6e`, árvore limpa. Web Lock exclusivo protege snapshot persistido/rebase dos comandos; dois ajustes concorrentes sobreviveram ao reload em Chromium/CDP.
- `npm test`, `node --check app.js` e `git diff --check` passaram no Motoboy. `npm test` e `git diff --check` passaram no Restaurante, que permaneceu sem alteração em `3b12dec0923c779a4745d1a834c2bbf6b40b1f2f`.
- Baselines Motoboy `79c527b59d32d8b55236c62042acb868166ed4ad` e Restaurante `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc` e os respectivos `main` não foram alterados. Sem push. Suporte Web Locks nos browsers-alvo e pendências DEC-0002/câmera/GPS continuam abertas. [Registro 0026](REGISTROS/0026.md).

## Atualização — Registro 0025 (2026-10-03)

- Branches locais `codex/qa-functional-2026-10-03` removidas dos dois aplicativos após confirmar que todo o conteúdo estava preservado em `codex/setup-workflow`. No Restaurante, o commit QA `36b05e8` tem patch/tree idênticos ao cherry-pick `3b12dec`; no Motoboy, ambas as branches apontavam para `b57afc2`.
- Branches remotas QA não existiam. Estado final limpo em `codex/setup-workflow`: Motoboy HEAD `b57afc2ae5c82ad0ae65a4857c59e95581ed809d`; Restaurante HEAD `3b12dec0923c779a4745d1a834c2bbf6b40b1f2f`.
- Baselines Motoboy `79c527b59d32d8b55236c62042acb868166ed4ad` e Restaurante `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc` e os respectivos `main` não foram alterados. Sem push. Detalhes: [Registro 0025](REGISTROS/0025.md).

## Atualização — Registro 0024 (2026-10-03)

- A tag anotada Motoboy `v39.6-ui-mobile-fix2` tem ref/tag object `d5b8f463f9daec615fecf1b01ff7f61533fd1827`; seu commit após peel, que é o SHA real da baseline, é `79c527b59d32d8b55236c62042acb868166ed4ad`.
- O checkout estava limpo na branch `codex/qa-functional-2026-10-03`. A verificação foi somente leitura; nenhum arquivo, branch ou tag do aplicativo foi alterado. Ver [Registro 0024](REGISTROS/0024.md).

## Atualização — Registro 0023 (2026-10-03)

- Correção de QA Restaurante `36b05e830ceb9c36e964207ecc83ac4731f4a572` consolidada por cherry-pick em `codex/setup-workflow`; HEAD final `3b12dec0923c779a4745d1a834c2bbf6b40b1f2f`. Cherry-pick sem conflito; `npm test`, `node --check app.js` e `git diff --check` passaram.
- Baseline `v5.50-ui-mobile-fix5` continua no commit `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc` (ref anotada `9ebb7098725200bdec82e79be1e9ea622fe20120`). `main` e tags não foram alteradas; sem push. Detalhes: [Registro 0023](REGISTROS/0023.md).

## Atualização — Registro 0022 (2026-10-03)

- QA Chromium/CDP nos dois apps em desktop, tablet e mobile. Restaurante corrigido para exibir integralmente ações/QR da tabela completa e manter o título do modal acima do cabeçalho fixo. Motoboy não exigiu mudança.
- Commit Restaurante `36b05e830ceb9c36e964207ecc83ac4731f4a572`, branch `codex/qa-functional-2026-10-03`; sem push. Motoboy permaneceu limpo em `b57afc2ae5c82ad0ae65a4857c59e95581ed809d` na branch `codex/qa-functional-2026-10-03`.
- `npm test`, `node --check app.js` e `git diff --check` passaram nos dois repositórios. Regressão de fluxos corrigidos repetida via CDP.
- Baselines `v5.50-ui-mobile-fix5` e `v39.6-ui-mobile-fix2` permanecem inalteradas e ancestrais dos respectivos HEADs. Câmera não existe no runtime Chromium; validação de finalização/assinatura Motoboy dependente de GPS não pôde ser concluída de modo confiável. Ver [Registro 0022](REGISTROS/0022.md).

## Atualização — Registro 0021 (2026-10-03)

- A infraestrutura compartilhada `~/projetos/browser-tests/run-qa-infra.sh` foi criada e commitada no workspace de browser testing como `8a2d463`.
- Diagnóstico inicial identificou Chromium/CDP e servidores locais ausentes. A execução validada usa Chromium `149.0.7827.155`, CDP em `127.0.0.1:9222`, Restaurante em `8788` e Motoboy em `8789`, com `--disable-gpu` para contornar instabilidade de GPU no Termux/Android.
- Navegação real via CDP confirmou acesso aos dois aplicativos. Chromium/CDP e servidores temporários foram encerrados corretamente após o uso.
- Nenhum aplicativo ou baseline foi alterado. A limitação de Chromium/GPU no Termux/Android permanece; consulte o [Registro 0021](REGISTROS/0021.md).

## Atualização — Registro 0020 (2026-10-03)

- Histórico mais recente: Registro 0020. Validação somente leitura dos aplicativos; nenhum arquivo de aplicação foi alterado.
- Restaurante: branch `codex/setup-workflow`, HEAD `b1ef1bcc47e8294cc15dbc83e4f5f63add14d231`, worktree limpo. Baseline `v5.50-ui-mobile-fix5` → `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`, ancestral do HEAD.
- Motoboy: branch `codex/setup-workflow`, HEAD `b57afc2ae5c82ad0ae65a4857c59e95581ed809d`, worktree limpo. Baseline `v39.6-ui-mobile-fix2` → `79c527b59d32d8b55236c62042acb868166ed4ad`, ancestral do HEAD.
- `npm test` passou nos dois aplicativos. Browser QA bloqueado: CDP em `127.0.0.1:9222` retornou `ECONNREFUSED`.
- Nenhuma implementação da Fase 1 foi realizada. Segundo DEC-0002, ela cobre schema/migrations PostgreSQL para identidade, tenant, sessão, roles/permissões, integrações e mapeamento de IDs. O roadmap posterior de persistência do Restaurante é complementar e não substitui essa definição.

## Identidade e autorização do backend futuro

- O Restaurante ainda não tem autenticação real, credenciais de usuário, sessões ou membership no backend. `users`, `profiles`, `companies`, permissões e `currentUserId` são estado local no IndexedDB e não são autoridade de segurança.
- O contrato compartilhado atual é Local-First e orientado a dados de domínio; esta análise não o alterou. Recomendações ainda não foram aprovadas como decisões de implementação.
- Registro 0004 contém análise e fontes consultadas; decisões pendentes sobre onboarding, credenciais, permissões, integração, IDs e offline estão em `PENDENCIAS.md`.

## RotaMoto Motoboy

- **Baseline:** tag `v39.6-ui-mobile-fix2`, commit `79c527b59d32d8b55236c62042acb868166ed4ad`; tag preservada.
- **Branch atual:** `codex/setup-workflow`.
- **Último commit:** `4b4fd6acf137134b38ed6d37c992c7aee2199c6a` — `fix(settings): serialize transactional settings updates` (Registro 0018).
- **Situação do worktree:** limpo após Registro 0018.
- **Funcionalidades relevantes:** README descreve finalização de corrida protegida por assinatura do cliente, slider de confirmação, persistência da assinatura/horário e validação de distância/GPS. `AGENTS.md` descreve aplicativo web do entregador e estratégia local-first com IndexedDB.
- **Pendências conhecidas:** nenhuma listada em `PENDENCIAS.md` nem encontrada nas seções consultadas dos documentos do projeto; não é afirmação de ausência absoluta de trabalho futuro.
- **Testes disponíveis:** `npm test` executa contratos/fluxos de sync, ciclo de vida de storage, persistência de pacotes, comandos e exclusão; passou no Registro 0018. `tests/test-command-persistence.js` verifica estruturalmente commit/erro/fila dos comandos locais.
- **Infraestrutura de browser testing:** instruções documentam Chromium/CDP e workspace compartilhado. Situação corrente detalhada em “Infraestrutura”.

## RotaMoto Restaurante

- **Baseline:** tag `v5.50-ui-mobile-fix5`, commit `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`; HEAD está seis commits à frente. Tag não alterada. (O Registro 0001 tinha referência abreviada incorreta; este hash foi conferido diretamente na tag.)
- **Branch atual:** `codex/setup-workflow`.
- **Último commit conhecido:** `133da3d0bc9ec953e4175e5bbb40a89abb5cd2ba` — `fix(server): return 413 for oversized request bodies` (2026-10-01).
- **Situação do worktree:** limpo após Registro 0006; nenhum arquivo staged, unstaged ou não rastreado.
- **Funcionalidades relevantes:** README descreve painel de restaurante, origens de pedidos e laboratório local-first para integrações incluindo iFood, 99Food e Keeta; `AGENTS.md` documenta contrato de dados e integrações desacopladas.
- **Pendências conhecidas:** nenhuma listada em `PENDENCIAS.md` nem encontrada nas seções consultadas dos documentos do projeto; não é afirmação de ausência absoluta de trabalho futuro.
- **Testes disponíveis:** scripts `npm test` (auditoria, integrações, segurança do servidor, sync, billing e iFood), `npm run test:sync` (contrato e fluxos de sync) e `npm run check` (sintaxe do `server.js`). Arquivos listados em `tests/`: audit, integrations, server-security, sync-adversarial, sync-contract e sync-flows. Também existem `test-billing.js` e `test-ifood.js` referenciados pelo script. Nada foi executado nesta leitura.
- **Infraestrutura de browser testing:** instruções documentam Chromium/CDP e workspace compartilhado. Situação corrente detalhada em “Infraestrutura”.

## Infraestrutura

- **Termux:** caminhos observados estão sob `/data/data/com.termux/files/home`; versão não verificada.
- **Node/npm:** Node `v26.4.0`, npm `11.20.0` no ambiente desta leitura. Restaurante declara requisito Node `>=18`.
- **Browser testing compartilhado:** `~/projetos/browser-tests` existe; pacote declara `chrome-remote-interface ^0.34.0`, resolvível em `node_modules`. `scripts/` existe, sem arquivos. O `package.json` do workspace tem somente script `test` sem testes configurados.
- **Chromium:** `$PREFIX/lib/chromium/chrome` existe e é executável; `--version` informou `Chromium 149.0.7827.155`.
- **CDP em localhost:9222:** nenhum processo Chromium com porta de depuração foi encontrado; consulta a `http://127.0.0.1:9222/json/version` falhou com conexão recusada (HTTP 000). Portanto, binário e cliente estão instalados, mas não havia sessão CDP ativa. Nenhum browser testing foi executado.
- **PHP / PostgreSQL / Nginx / SSH:** situação não verificada.
- **Codex:** utilizado nesta interação; versão/runtime não inspecionado.
- **Demais componentes:** não verificados; não presumir instalação, execução ou configuração ativa.

## Auditoria Git — Registro 0005

- Restaurante: `codex/setup-workflow`, HEAD `133da3d0bc9ec953e4175e5bbb40a89abb5cd2ba`, sete commits após `v5.50-ui-mobile-fix5`; worktree limpo.
- Motoboy: `codex/setup-workflow`, HEAD `6ccd8b9059c6fa5bc4ac7165c762a5f094ee750e`, quatro commits após `v39.6-ui-mobile-fix2`; worktree limpo.
- Registro 0006: auditoria funcional/de sync/segurança encontrou defeito médio no limite de 1 MiB do corpo HTTP do Restaurante; fix commitado e coberto por teste. Suíte completa e `node --check server.js` passaram. Testes do Motoboy e `node --check app.js` passaram. Nenhum browser test foi necessário para a mudança backend.
- As tags baselines continuam apontando para os commits `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc` e `79c527b59d32d8b55236c62042acb868166ed4ad`; worktrees limpos e nenhum push realizado.

## Atualização — Registro 0007

- Motoboy: branch `codex/setup-workflow`, HEAD `ec668b19265e70c9f039956668a36355f040a472` (`fix(storage): persist rider state atomically`), worktree limpo. Persistência de `races`, `deliveries` e `meta.settings` agora é atômica numa transação multi-store; falhas do IndexedDB propagam ao chamador.
- Restaurante: sem alterações; branch `codex/setup-workflow`, HEAD `133da3d0bc9ec953e4175e5bbb40a89abb5cd2ba`, worktree limpo.
- Baselines verificadas sem alteração: Restaurante `v5.50-ui-mobile-fix5` → `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`; Motoboy `v39.6-ui-mobile-fix2` → `79c527b59d32d8b55236c62042acb868166ed4ad`.
- Registro 0007 executou testes de sync e sintaxe no Motoboy e a suíte completa/check no Restaurante; nenhum browser QA. Nenhum push.

## Atualização — Registro 0008

- Histórico mais recente: Registro 0008.
- Motoboy: branch `codex/setup-workflow`, HEAD `b150b73f4f97fc8dd4ca88be9a750be2a5e453b8` (`fix(sync): persist rider events with state atomically`), worktree limpo. A transação que salva corrida e projeção agora também salva `deliveryEvents` e `outbox` nas transições operacionais; falhas do IndexedDB propagam e restauram o estado em memória. `npm test` executa os três testes de sync existentes.
- Restaurante: sem alterações; branch `codex/setup-workflow`, HEAD `133da3d0bc9ec953e4175e5bbb40a89abb5cd2ba`, worktree limpo. Suíte e check passaram.
- Baselines preservadas: Motoboy `v39.6-ui-mobile-fix2` → `79c527b59d32d8b55236c62042acb868166ed4ad`; Restaurante `v5.50-ui-mobile-fix5` → `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`.
- Nenhum push; browser QA e chamadas reais a provedores externos não foram realizados.

## Atualização — Registro 0009

- Histórico mais recente: Registro 0009. DEC-0002 adota a arquitetura de identidade/tenant e o plano faseado. As pendências agora são implementação dependente de PostgreSQL, secret manager/KMS e entrega de email.
- Restaurante: branch `codex/setup-workflow`, HEAD `3a0ed99c0a1db9b50d19711f0fed2502be4360a2` (`fix(security): restrict unauthenticated service to loopback`), worktree limpo. O servidor recusa inicialização com HOST não-loopback enquanto não existe autenticação humana/tenant.
- Motoboy: sem alteração nesta etapa; branch `codex/setup-workflow`, HEAD `b150b73f4f97fc8dd4ca88be9a750be2a5e453b8`, worktree limpo.
- Baselines permanecem inalteradas: Restaurante `v5.50-ui-mobile-fix5` → `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`; Motoboy `v39.6-ui-mobile-fix2` → `79c527b59d32d8b55236c62042acb868166ed4ad`.
- Testes dos dois projetos e `git diff --check` passaram. Nenhum push, browser QA ou chamada real a provedor externo.

## Atualização — Registro 0010

- Motoboy: branch `codex/setup-workflow`, HEAD `b150b73f4f97fc8dd4ca88be9a750be2a5e453b8`; sem alterações nesta etapa.
- Restaurante: branch `codex/setup-workflow`, HEAD `af711d39064c0e487e07f187720408434104ff80` (`fix(security): reject untrusted delivery status markup`), worktree limpo.
- Corrigido XSS armazenado: status desconhecido vindo de backup/import ou dados de integração não é mais devolvido como HTML; recebe rótulo fixo. Incluído teste de segurança com payload de markup.
- Baselines confirmadas sem alteração: Motoboy `v39.6-ui-mobile-fix2` → `79c527b59d32d8b55236c62042acb868166ed4ad`; Restaurante `v5.50-ui-mobile-fix5` → `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`.
- `npm test` nos dois apps, `npm run check` do Restaurante, verificações `node --check` e `git diff --check` passaram. Browser QA não executado conforme solicitado. Nenhum push.


## Atualização — Registro 0011

- Restaurante: branch `codex/setup-workflow`, HEAD `92ddb8df9a060446c098fb0edc0c0d121c5d6369` (`fix(sync): compare tombstones against staged deliveries`), worktree limpo. O recebimento agora compara tombstones também com gravações já preparadas no pacote, evitando que exclusão mais antiga vença entrega mais recente.
- Motoboy: branch `codex/setup-workflow`, HEAD `b150b73f4f97fc8dd4ca88be9a750be2a5e453b8`, worktree limpo; sem alteração nesta etapa.
- Baselines continuam preservadas: Restaurante `v5.50-ui-mobile-fix5` → `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`; Motoboy `v39.6-ui-mobile-fix2` → `79c527b59d32d8b55236c62042acb868166ed4ad`.
- Testes completos dos dois apps, `npm run check` do Restaurante e verificações de sintaxe/diff passaram. Nenhum browser QA ou chamada externa. Push: NÃO.

## Atualização — Registro 0012

- Restaurante: branch `codex/setup-workflow`, HEAD `381ab17a8b9e430fb0bd485037eaf53213c0cbb7` (`fix(sync): make packet receipt idempotent in transaction`), worktree limpo. A checagem final de `syncReceipts` agora ocorre dentro da mesma transação readwrite que grava o conteúdo do pacote; chamadas concorrentes com o mesmo `packetId` não reaplicam o pacote.
- Motoboy: sem alteração nesta etapa; branch `codex/setup-workflow`, HEAD `b150b73f4f97fc8dd4ca88be9a750be2a5e453b8`, worktree limpo.
- Baselines preservadas e ancestrais dos HEADs: Restaurante `v5.50-ui-mobile-fix5` → `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`; Motoboy `v39.6-ui-mobile-fix2` → `79c527b59d32d8b55236c62042acb868166ed4ad`.
- `npm test` nos dois aplicativos, `npm run check` do Restaurante, verificações de sintaxe e `git diff --check` passaram. Browser QA não executado conforme solicitado. Push: NÃO.

## Atualização — Registro 0013

- Motoboy: branch `codex/setup-workflow`, HEAD `50b9dff` (`fix(storage): recover IndexedDB connection lifecycle`), worktree limpo. `openDB()` agora limpa a Promise cacheada ao falhar, trata abertura bloqueada, fecha a conexão em `versionchange` e fecha uma conexão que abra após a falha por bloqueio. Suite dedicada cobre retry, troca de versão, bloqueio e sucesso tardio.
- Restaurante: sem alteração; branch `codex/setup-workflow`, HEAD `381ab17a8b9e430fb0bd485037eaf53213c0cbb7`, worktree limpo.
- Baselines inalteradas: Motoboy `v39.6-ui-mobile-fix2` → `79c527b59d32d8b55236c62042acb868166ed4ad`; Restaurante `v5.50-ui-mobile-fix5` → `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`.
- Testes completos dos dois aplicativos, `npm run check` do Restaurante, verificações de sintaxe, `git diff --check` e estados Git finais passaram. Nenhum browser QA ou push.

## Atualização — Registro 0014

- Motoboy: branch `codex/setup-workflow`, HEAD `c81d18b8614976b4b4353f4c7ee08174e8dd18a2` (`fix(storage): clear rider history atomically`), worktree limpo. Exclusão do histórico grava tombstones e limpa corridas, projeções e stores relacionados na mesma transação; memória/UI muda após o commit.
- Restaurante: branch `codex/setup-workflow`, HEAD `381ab17a8b9e430fb0bd485037eaf53213c0cbb7`, sem alteração e worktree limpo.
- Baselines preservadas: Motoboy `v39.6-ui-mobile-fix2` → `79c527b59d32d8b55236c62042acb868166ed4ad`; Restaurante `v5.50-ui-mobile-fix5` → `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`.
- Testes completos dos dois aplicativos, verificações de sintaxe relevantes e `git diff --check` passaram. Cobertura da garantia nova é estrutural, pois o ambiente Node não oferece IndexedDB nem simulador instalado. Nenhum browser QA ou push.

## Atualização — Registro 0015

- Histórico mais recente: Registro 0015. Branch `codex/setup-workflow` nos dois projetos; worktrees limpos após commits.
- Motoboy: HEAD `9b0a5acd5e9cad0055a946c92587ac12041ebcc9` (`fix(sync): apply rider packets atomically`). Recebimento de pacotes do Restaurante prepara `nextRaces`, grava projeções alteradas e recibo na mesma transação `races`/`deliveries`/`inbox`, e só atualiza memória/UI após `oncomplete`. Repetição consulta o recibo dentro da transação. `persistOnly` segue gravando `races`, projeções, settings e opcionalmente evento/outbox numa transação, mas chamadores gerais ainda mutam estado global antes de persistir.
- Restaurante: HEAD `b1ef1bcc47e8294cc15dbc83e4f5f63add14d231` (`test(sync): cover tombstone rollback on receipt`), após também `b721257e36af7c09038278c25b58562ca197c288` (`test(sync): exercise transactional packet recovery`). Recebimento existente já prepara staged writes e confirma domínio, tombstones, recibo e settings numa transação; memória e eventos de sucesso são publicados depois do commit. A cobertura executável inclui tombstone no rollback/retry/replay.
- Baselines verificadas como ancestrais dos HEADs e inalteradas: Motoboy `v39.6-ui-mobile-fix2` → `79c527b59d32d8b55236c62042acb868166ed4ad`; Restaurante `v5.50-ui-mobile-fix5` → `a5b81fed1b9eccfa18fa7f454e9e71813f52ffcc`.
- Suítes `npm test` de ambos, `npm run check` do Restaurante, `node --check` dos JS relevantes e `git diff --check` passaram. Os novos testes usam transação fake isolada nos testes e exercitam erro/abort depois de enfileirar gravações, rollback, retry e pacote repetido.
- Limitação: Node neste ambiente não oferece IndexedDB; os testes não provam escalonamento/browser, quota, upgrade bloqueado nem detalhes de abort nativos. Nenhum browser QA, chamada externa ou push foi realizado.


## Atualização — Registro 0016

- Motoboy: fronteira `commitRiderCommand` serializa comandos migrados e persiste snapshot antes de publicar estado/render. Cadastro/edição, iniciar, chegada, finalizar, problema, cancelamento e recálculo de taxas migrados. Teste estrutural cobre sucesso, falha e concorrência.
- Pendências remanescentes desta frente: ajustes gerais ainda mutam `state.settings` antes de persistir; exclusão de corrida grava tombstone separadamente; outros mutadores de rota/GPS seguem usando persistência sobre estado global já alterado.
- `node --check app.js`, `npm test` e `git diff --check` passaram. Runtime sem IndexedDB nativo; sem browser QA e sem push. HEAD `46844e1a6d4ee00b4fe86b939d08123d574a72e9` (`fix(race): serialize transactional race commands`); worktree limpo.


## Atualização — Registro 0017

- Motoboy: HEAD `9faa45fcb6f5ece8810f45ce8749dd679d873af1` (`fix(race): make deletion and tombstone atomic`), branch `codex/setup-workflow`, worktree limpo. Exclusão serializada agora confirma races/deliveries/settings e tombstone em transação única; backup/estado/UI só avançam após commit. A edição enfileirada após delete não recria a corrida.
- QA Chromium 149.0.7827.155 via CDP, viewport mobile 412×915: criação, edição, início, exclusão, leitura IndexedDB e reload controlado pelo service worker passaram; sem erro JS/IndexedDB ou HTTP local 4xx/5xx. QA browser concluído sem SIGKILL durante este registro. Mensagens de GPU fatal ocorreram no stderr somente ao encerrar Chromium voluntariamente após QA.
- `node --check app.js`, `node --check service-worker.js`, testes direcionados, `npm test` e `git diff --check` passaram. Sem push. Ajustes/autosave e outros mutadores continuam pendentes.


## Atualização — Registro 0018

- Motoboy: HEAD `4b4fd6acf137134b38ed6d37c992c7aee2199c6a` na branch `codex/setup-workflow`; worktree limpo. Baseline `v39.6-ui-mobile-fix2` (`79c527b59d32d8b55236c62042acb868166ed4ad`) preservada.
- Autosave e salvamento manual de ajustes, tema/idioma e fechamento diário usam `commitRiderCommand` através de `commitSettingsCommand`; os valores são aplicados ao snapshot enfileirado e a memória/UI só são publicadas após `persistOnly` confirmar. Recalculo de taxas usa as configurações candidatas. Falha mantém configuração anterior e restaura os controles; tiers permanecem rascunho até salvamento/autosave.
- `node --check app.js`, `node tests/test-command-persistence.js`, `npm test` e `git diff --check` passaram. Teste de persistência é estrutural; IndexedDB nativo não foi exercitado. Browser QA não executado conforme escopo. Nenhum push.


## Atualização — Registro 0019

- Varredura consolidada no Motoboy encontrou falhas de persistência em normalização inicial, distâncias/ordem de rota, GPS, importação e limpeza; também tombstones recebidos que não eram retidos e HTML que não escapava IDs/assinaturas importados. Correções usam a fila/snapshot e transações existentes.
- HEAD final `b57afc2ae5c82ad0ae65a4857c59e95581ed809d` (`fix(motoboy): consolidate remaining technical issues`); baseline `v39.6-ui-mobile-fix2` preservada; Restaurante sem alteração.
- `node --check app.js`, `npm test` e `git diff --check` passaram. Browser QA não executado. Uma limitação de concorrência entre abas independentes permanece documentada no Registro 0019.
## Atualização — Registro 0058 / fundação self-hosted (2026-10-05)

- Restaurante `codex/setup-workflow` @ `9a3c3a5`; Motoboy `codex/setup-workflow` @ `268c716144a7b740b38ae732e3ebd6a4a438a28e`. Sem push/main/tag/baseline.
- PASS: keystore local AES-GCM com scopes, primitives storage local/hash/limits, SMTP TLS adapter, primitives TOTP/recovery, backup writer filesystem e guia on-prem/VPS. Node >=24.7.
- OPEN interno: ligar upload/reading de mídia com auth/CSRF/RBAC/RLS e metadata PG; enrollment MFA com persistência/anti-replay/rate limit/auditoria/recovery; templates/URLs SMTP; UI de status/separação de configuração; backup criptografado/agenda/restore/retention/remote; rotação de master key. Recursos não integrados permanecem fail-closed.
- Sem migration ou mudança em PostgreSQL; nenhum write em `rotamoto`; lifecycle E2E com rollback passou. Browser não reaberto por ausência de mudança visual/regressão.
- `npm test` nos dois apps, guards/lifecycle, node checks, diff-check e audit passaram. Paridade PostgreSQL read-only e integration PG geral não conectaram devido URLs de auditoria ausentes.
- SMTP: self-host adapter disponível, integração final pendente. MFA: primitives nativas, enrollment pendente. DeliveryProof: store filesystem primitivo, API pendente. Backup: writer local, política/restore pendentes. Hardware câmera/GPS; iFood/99Food/Keeta externos.
- Não considerar production-ready on-prem ou cloud-ready até fechar os itens OPEN. Ver [Registro 0058](REGISTROS/0058.md).

## Atualização — Registro 0063 (2026-10-05)

Rehearsal real do backup PostgreSQL encerrado com PASS: backup `d5cf784a-027a-482f-a062-5d7d99506e7e` (SHA-256 `156bc40f195f3ebbdcff3d7b403e421f2ce11d85cbbcb563a52c61c012546470`) verificado e restaurado em `rotamoto_disposable_rehearsal`. Comparação read-only confirmou 21 relações, ledger 0001–0015, 13/13 RLS/FORCE, 13 policies e completude estrutural/contagens. `rotamoto` e `rotamoto_e2e` permaneceram intocados. Rehearsal de banco encerrado; instalação on-prem ainda **não** production-ready por falta de backup coordenado de mídia e smoke/provisioning operacional. Ver [Registro 0063](REGISTROS/0063.md).

## Atualização — Registro 0064 (2026-10-05)

Recovery coordenado PostgreSQL+DeliveryProof/filesystem implementado. Rehearsal real PASS em `rotamoto_disposable_rehearsal` com conjunto `2d72d436-9eee-4bed-b03c-61c653e2f54c`; 21 relações, migrations 0001–0015, 13/13 RLS/FORCE e 13 policies coincidiram. A origem tinha zero referências de mídia, portanto o componente de mídia real restaurou zero blobs; fixture de arquivo não foi gravada em `rotamoto`. `npm test`, E2E guards, audit e checks finais passaram. ON_PREM_PRODUCTION_READY permanece **NO**: falta ensaio não vazio em DB test-only autorizado, instalar paths/chave persistentes e cron/monitoramento, e passar smoke TLS/CA/proxy/SMTP/URL/readiness no host de deployment. Ver [Registro 0064](REGISTROS/0064.md).
## Atualização — Registro 0069 / inventário operacional Termux (2026-10-05)

- Inspeção read-only: PostgreSQL está ativo em loopback com data dir privado `0700`; TLS local está desligado. nginx ativo é default HTTP `localhost:8080` para conteúdo estático, sem proxy TLS para API; PHP-FPM é independente do Node e não aplicável. Serviço Node RotaMoto não estava ativo e readiness em 8787 indisponível.
- `npm run operator` reporta storage, SMTP, secrets/keystore, backup, chave e URL pública `not_configured`. Não há volumes convencionais de mídia/backup/keystore nem job recorrente comprovado. Configuração pgpass foi identificada somente por metadata `0600`; conteúdo nunca lido. Autenticação SQL `u0_a436` não estava disponível via mecanismo não interativo desta sessão e não foi contornada.
- FIXED: runbooks reconciliados com Registro 0068 e rotação atual do keystore; exemplo nginx passou a permitir upload de prova de 8 MiB com margem multipart. `npm test`, `npm audit --omit=dev` (0), node check e diff-check PASS.
- Restaurante `codex/setup-workflow` @ `c04bcdb3757a27ecd853c23ce7003431caad2ad4`; Motoboy `codex/setup-workflow` @ `9a1adfc445a0eb3d4bea83f1a15b701d804a8848`. Sem alteração de banco/ACL/migration/fixture; sem push.
- **ON_PREM_PRODUCTION_READY = NO.** Gates e ações do operador estão detalhados em [Registro 0069](REGISTROS/0069.md); recuperação 0068 continua encerrada e não foi repetida.

## Atualização — Registro 0068 / recovery PostgreSQL + mídia não vazio encerrado (2026-10-05)


## Atualização — Campanha 0121 (2026-10-09)

Cancelamento offline validado em Browser E2E com PostgreSQL E2E: estado canônico CANCELLED prevaleceu sobre três eventos atrasados, rejeitados como INVALID_TRANSITION e retidos para auditoria; sem pendências de retry, mas três conflitos seguem para revisão. Regressão 0120 Browser e `npm test` de ambos os apps passaram. Gates FIFO Browser multi-motoboy, concorrência completa de cancelamento, prova Browser e consumo pré-tenant simultâneo permanecem parciais; ver [Registro 0121](REGISTROS/0121.md). Oficial `rotamoto` permaneceu read-only. Política pós-coleta requer decisão operacional explícita.

## Atualização — Campanha 0122 (2026-10-09)

Implementação parcial de custódia/cancelamento/RETURN. Browser E2E autenticado comprovou cancelamento pelo Restaurante enquanto Motoboy estava offline após aceite/coleta/saída locais: PostgreSQL CANCELLED; três eventos locais preservados como conflitos, duas divergências auditadas; pending=0, conflicts=3; ambos os apps convergiram e refresh manteve CANCELLED. Migration 0041 foi aplicada somente no `rotamoto_e2e`; `rotamoto` permaneceu somente leitura na 0040. Serviço/UI de retorno foram preparados, mas a confirmação de entrega física pelo Motoboy ainda não existe; criação/posicionamento/recebimento não têm E2E. npm test dos dois apps, logistics/domain-sync PostgreSQL, tenant RLS, availability concurrency, lifecycle, identity HTTP e Browser do cenário acima passaram. Security parity read-only identificou diferença esperada 0040 oficial vs 0041 E2E. Incidente de preservação envolvendo dois PNG e WAL de perfil 0121 está documentado em [Registro 0122](REGISTROS/0122.md); execução final usou isolamento 0122.
## Atualização — Registro 0125 (2026-10-10)

- Campanha 0125 PARTIAL: corrigidos vínculo canônico Order↔Delivery no editor RETURN, contexto tenant da sessão e falsa asserção do runner sobre rejeições acumuladas.
- Browser autenticado comprovou coleta, cancelamento, decisão/criação RETURN e submissão da nova ordem; sync após reorganização ficou pendente e recebeu pull HTTP 429 sem ACK Route. Não comprovados append canônico final da rota, execução/receipt e convergência final.
- Route dirty e `buildPacket()` continham a edição, mas os POSTs `/sync/push` observados após submit tinham `routes: []`; pendência permaneceu e pull recebeu 429. Próxima ação: rastrear a seleção/reutilização de `queued.packet` no `performServerSync`, correlacionar packetId/snapshot/ACK e corrigir a divergência antes de repetir Browser.
- `npm test` dos dois apps, domain/logistics/lifecycle/tenant/availability/identity E2E e security parity READ ONLY passaram. Regressões Browser 0120/0121/0122 e concorrência RETURN específica não foram reexecutadas.
- Oficial `rotamoto` read-only em 0040; E2E `rotamoto_e2e` em 0041. Restaurante `c01b056`, Browser QA `435d615`/`96086de`, Motoboy sem alteração; apps não publicados.

## Atualização — Registro 0126 (2026-10-10)

- Campanha retomada dos diffs locais e evidências existentes, sem reiniciar do zero. A divergência Route dirty→pacote→payload foi corrigida; attempt-38 comprovou payload com ordem RETURN, ACKs aceitos nas revisões canônicas 4–6 e convergência PostgreSQL/Motoboy.
- Browser RETURN chegou à confirmação bilateral após execução offline; custódia original/RETURN terminou `RECEIVED`, uma RETURN vinculada, Motoboy sem pendências/conflitos. Regressões Browser 0120/0121/0122 passaram em tentativas isoladas.
- `npm test` em ambos apps, PostgreSQL sync/RETURN (incluindo HTTP 429), concorrência E2E independente, security parity read-only e checks JavaScript passaram. Na retomada, duas sessões HTTP/PostgreSQL confirmaram RETURN em corrida com chave igual e distinta; persistiu um único fato e o perdedor recebeu 409 por revisão antiga ou convergiu como duplicata.
- Banco oficial ficou read-only em migration 0040; `rotamoto_e2e` em 0041. Sem migration nova, deploy ou publicação de app. Todos os gates 0126 PASS; histórico publicado por fast-forward após inspeção.
- Ver [Registro 0126](REGISTROS/0126.md) e [Resumo 0126](RESUMOS/0126.md).

## Atualização — Auditoria 0127 (2026-10-10)

- Auditoria independente concluiu PARTIAL. Os apps seguem nos HEADs Restaurante `823b6d5` e Motoboy `290b044`; nenhum código de app foi alterado.
- RETURN bilateral, Route com ACK canônico, regressão 0120, npm test dos dois apps, segurança/RLS e paridade PostgreSQL 0040/0041 foram confirmados com evidências novas/execuções independentes.
- Não atribuir PASS irrestrito à concorrência: primeira execução falhou numa asserção dependente da ordem, segunda passou. Relatórios novos 0121/0122 carregam campanha 0124; teste de inventário de migrations tem baseline obsoleta (40 vs 46 tabelas).
- Revisão encontrou risco MÉDIO: ACK parcial/incompleto pode ser aceito e a outbox removida. Código permanece intacto; ver propostas e matriz em [Registro 0127](REGISTROS/0127.md).
- Banco oficial `rotamoto` verificado somente leitura em migration 0040; `rotamoto_e2e` em 0041. Não houve deploy nem publicação de aplicativos.

## Atualização — Campanha 0128 (2026-10-10)

- Correções dos achados 0127 registradas em [Registro 0128](REGISTROS/0128.md): ACK completo/identidade nos dois apps, versionamento local, Retry-After, concorrência determinística, inventário/RLS de migrations, proveniência dos runners e texto de ganho RETURN.
- `npm test` nos dois apps e suites PostgreSQL domain/identity/migrations, logistics, lifecycle, tenant RLS, security parity e privilégios passaram. Concurrency E2E passou em três execuções independentes.
- Browser RETURN attempt-03: 16 etapas, offline/reconexão, reorganização e receipt bilateral; 0120/0121/0122 passaram em novas execuções. Uma tentativa intermediária detectou `syncRetryAttempt` sem declaração; correção Motoboy `fc145d6` e repetição Browser passaram.
- Gate global: PARTIAL; ACK parcial coberto em helper/contrato e modelo de retomada, mas falta fault injection HTTP com IndexedDB real e reinício durante a resposta.
- Restaurante `95b85ae`; Motoboy `f12886a`/`fc145d6`; runners Browser `11c5b49`. Banco oficial read-only 0040; E2E 0041; nenhum deploy/publicação de app.
- Branch autorizada `codex/f9-browser-e2e-0057`; baselines/main/tags preservadas. Não iniciar 0129.
- Ver [Registro 0128](REGISTROS/0128.md) e [Resumo 0128](RESUMOS/0128.md).

## Atualização — Campanha 0136 — continuação multimotoboy (2026-10-10)

- Resultado **PASS para o critério da continuação**: três sessões Motoboy autenticadas em perfis independentes; três atribuições distintas FIFO via packet de pedidos da UI; aceite, coleta, saída, chegada, conclusão e retorno à fila comprovados em IndexedDB/PostgreSQL.
- Dispatch 429/503/timeout/desconexão manteve o mesmo packetId durável e convergiu após recuperação sem perda/duplicação. Reenvio foi idempotente; Tenant B recebeu 404 para Driver de Tenant A.
- RETURN bilateral concluiu e teardown autônomo encerrou Chromium por CDP com exit 0. DeliveryProof local preservado em falhas e retry confirmou prova única.
- `npm test` dos dois apps, PostgreSQL concurrency 3/3, tenant RLS E2E, `node --check` e `git diff --check`: PASS.
- Limite declarado: pedidos foram enviados juntos em um packet; criação e progressão das ações foram sequenciadas na UI. Não foi feito restart real do Chromium com packet pendente. Concurrency de alocação tem provas PG independentes.
- Apps sem mudanças; nenhum acesso ao oficial, migration nova ou deploy. Oficial 0040; E2E 0041. Comparação read-only oficial permanece BLOCKED sem URL autorizada.
- Evidências novas em `browser-tests/evidencias/campanhas/0136/continuacao/`. Ver [REGISTROS/0136.md](REGISTROS/0136.md) e [RESUMOS/0136.md](RESUMOS/0136.md); não iniciar 0137.


## Atualização — Campanha 0137 (2026-10-11)

- [x] Browser Chromium comprovou três Drivers, FIFO, atribuições distintas, falhas HTTP e recuperação do mesmo packet após fechamento/reabertura real do perfil.
- [x] RETURN bilateral/teardown, DeliveryProof E2E, npm apps, PostgreSQL domain/lifecycle/RLS e concorrência independente 3/3 passaram em `rotamoto_e2e`.
- [x] **PASS — concorrência PostgreSQL independente:** requests de attempts Browser 10–13 correlacionados a PIDs/XIDs distintos; suite E2E independente 65 checkpoints, cinco transações bloqueadas, FIFO/idempotência/RLS, exit 0 e sem lock residual.
- [x] **PASS — Browser transacional completo:** attempt 17 comprovou duas sessões Restaurante, PIDs/XIDs independentes com waits de lock, ACK 200, FIFO por ordem canônica, replay/inbox idempotente, outbox após falhas/reinício real e convergência; cinco Chromiums encerraram com exit 0. Attempts 10–16 preservadas e classificadas no registro.
- [x] **PASS — paridade oficial:** nova comparação sob `BEGIN READ ONLY`; auditor confirmou `0040_restaurant_driver_queue`, catálogos/RLS base equivalentes e estrutura aditiva E2E 0041. Sem DDL/DML/migration ou alteração administrativa no oficial.

Ver [Registro 0137](REGISTROS/0137.md). Não iniciar Campanha 0138.

## Atualização — Campanha 0139 (2026-10-11)

- [x] **PASS — auditoria visual controlada:** baseline dos HEADs `bc5b380`/`1c9463a`; depois 16 estados (360/390/768/1366, claro/escuro), sem overflow, com alternância dinâmica, zoom e atribuição cartográfica.
- [x] **PASS — navegação:** destinos testados por touch/click Browser em mobile e desktop; “Mais” abriu/fechou no mobile e selecionou seus destinos.
- [x] **PASS — GPS sem vínculo:** permissão negada, permissão permitida sem posição física, ausência de conta e rede offline testadas; nenhuma localização simulada e ações oficiais bloqueadas.
- [ ] **PARTIAL — cartografia escura:** Chromium não suportou WebGL2; o fallback OpenStreetMap raster permaneceu claro. Revalidar em runtime de teste WebGL2 compatível.
- [ ] **BLOCKED — sessão/vínculo positivo, GPS físico e rota/pins canônicos:** API autenticada e dados operacionais não foram fornecidos; não houve simulação.
- Resultado global **PARTIAL**; aceite estético final depende do operador. Commits: Restaurante `3dac86b`, Motoboy `122208d`, Browser QA `2828555`/`0acb957`.
- PostgreSQL, migrations, Nginx, deploy, baselines, tags e `main` não foram alterados.

Ver [REGISTROS/0139.md](REGISTROS/0139.md) e [RESUMOS/0139.md](RESUMOS/0139.md). Não iniciar Campanha 0140.

## Campanha 0140 — estado final

- Aplicações e Browser QA receberam commits locais na branch de trabalho; sem push desses três repositórios.
- Suítes completas dos dois apps e Browser QA aprovadas. Matriz visual controlada e RETURN E2E registrados; operação autenticada só foi afirmada no runner RETURN usando `rotamoto_e2e`.
- Gates globais técnicos PARTIAL por WebGL2 indisponível no Chromium, ausência de GPS/câmera físicos e link Ajuda avaliado por clique DOM, não toque físico. Revisão estética ainda depende do operador.
- PostgreSQL oficial não conectado; E2E não modificado; nenhuma migration/deploy.
- Ver [REGISTROS/0140.md](REGISTROS/0140.md) e [RESUMOS/0140.md](RESUMOS/0140.md). Não iniciar 0141.
## Registro histórico — Campanha 0153: runtime 99Food e migration oficial (2026-10-14)

**Resultado geral: PARTIAL. `OFFICIAL_DEV_DB_MIGRATION = BLOCKED`; `READY_FOR_EXTERNAL_HOMOLOGATION = NO`.** A integração técnica foi ligada e aprovada em `rotamoto_e2e` com migrations 0042–0043. O banco oficial não foi consultado nem alterado: o backup prévio falhou em `audit_log` sob FORCE RLS com a role migradora. O estado/versão oficial é desconhecido nesta execução.

- **E2E:** ledger 0001–0043 íntegro; 0041 checksum preservado; 0042 checksum `ad036400035b8c03cbb92d9254d07fd8681ced0c06fcf325cb1678c06cdac160`; 0043 checksum `35a9f9d297d6010c0704b487d85fb735ab96db0a0c8517385c4b31936be1b189`. RLS/FORCE e grants mínimos validados.
- **Aplicativos:** runtime 99Food server-side com assinatura/raw-body, inbox/outbox, Order canônico, worker/comandos e UX unificada. Pedidos da plataforma não criam Delivery/QR/atribuição local.
- **Testes:** suites completas Restaurante/Motoboy, PostgreSQL migrations/identity/sync/RETURN, runtime/worker e 99Food PG E2E passaram; Chromium/CDP confirmou pedido local + 99Food, ação CONFIRM enfileirada, configurações e mobile 390 px sem overflow.
- **Pendência interna:** rate limit oficial de chamadas comuns ainda não é distribuído por conta/app entre processos; manter o tráfego externo desabilitado até implementação/teste.
- **Backup falho:** `/data/data/com.termux/files/home/projetos/backups/campanha-0153/rotamoto-20261014.dump`, 313236 bytes, modo 0600; cópia interrompida ao ler `audit_log`, não verificada e imprópria para restore. Nenhuma policy, trigger ou role foi alterada. Requer backup consistente autorizado com leitura de todas as tabelas auditáveis sob os controles existentes.
- **Oficial:** nenhuma consulta de ledger, migration ou smoke test após a falha do backup. Aplicativos sem push; Restaurante apenas commit local; histórico publicado somente na branch autorizada.

Ver [REGISTROS/0153.md](REGISTROS/0153.md) e [RESUMOS/0153.md](RESUMOS/0153.md). Não iniciar Campanha 0154.

## Registro histórico — Campanha 0155: performance e concorrência (2026-10-14)

Esta atualização registra as medições atuais sem remover fotografias históricas. Estado geral **PARTIAL**: ganho local no cálculo de sync comprovado; API curta até dez clientes concluiu sem erros, mas p95/p99 requerem perfilamento; mapa não renderizou no browser offline.

- **RESOLVED — busca de status de sync Motoboy:** substituída busca linear repetida por índice Map e leituras IndexedDB paralelas. Em dez conjuntos virtuais × 500 fatos/statuses, p50 foi 36,058→15,448 ms (2,33×), cinco rodadas; teste unitário e suites passaram.
- **PARTIAL — API/PostgreSQL:** somente `rotamoto_e2e`, 250 Orders sintéticos retidos por manifesto, 48/48 respostas sem erro e 22,13 req/s agregadas a 10 clientes. p95 510,43 ms/p99 541,69 ms. Plano usou o índice tenant existente, 250 linhas e 1,446 ms; sem justificativa para novo índice ou schema.
- **PARTIAL — Browser listas/mobile:** Restaurante com 250 Orders: lista 240 ms, filtro 59 ms; sem overflow desktop/mobile ou erros inesperados. Motoboy sem overflow, mas sem Leaflet container/canvas no painel do mapa. Capturas/traces/manifests em `browser-tests/evidencias/campanhas/0155/performance-run-05/`.
- **PASS no escopo executado — regressões:** `npm test` dos dois apps e suites PostgreSQL runtime/worker/99Food, tenant isolation (47 tabelas/38 policies), disponibilidade concorrente e logística passaram exclusivamente no E2E.
- **OPEN / P2 — API p95:** perfilar autenticação, pool, consulta e serialização com execuções repetidas e sessões/tenants distintos. Ensaio curto local não define SLO/capacidade de produção.
- **OPEN / P2 — mapa Browser:** investigar a ausência de container/canvas sem correção especulativa e repetir CDP.
- **OPEN / P2 — estimativa do plano:** a estimativa foi 1 linha contra 250 reais; apurar se estatísticas da fixture nova explicam a diferença, sem `ANALYZE`/DDL nesta campanha.
- **PARTIAL — escala física:** hardware/rede móvel sustentados, suspensão Android, GPS/câmera e integrações comerciais não foram testados.

Commits locais: Motoboy `b2d2233`, Restaurante `4aa0a7c`; sem push. Browser QA recebeu runner/evidências locais. O oficial `rotamoto` não foi acessado. Detalhes em [REGISTROS/0155.md](REGISTROS/0155.md) e [RESUMOS/0155.md](RESUMOS/0155.md). Nenhuma Campanha 0156 iniciada.


## Campanha 0171 — infraestrutura Browser autenticada

Estado atual: **PASS no gate de infraestrutura autenticada**. O runtime real, login UI, chamadas autorizadas e leitura cross-app do mesmo Driver foram comprovados com sessões persistidas exclusivamente em `rotamoto_e2e`. O harness anterior foi ajustado após 404 de handler de fixture. A jornada de entrega continua por executar e não foi declarada PASS. Ver [REGISTROS/0171.md](REGISTROS/0171.md).


## Campanha 0172 — jornada autenticada

Estado **PARTIAL**. A jornada UI criou Order e Delivery no E2E, percorreu aceitação, coleta, saída, chegada e confirmação. A entrega e os cinco eventos estão canônicos; a finalização não foi localizada na lista do Restaurante e não há Route canônica. Detalhes: [REGISTROS/0172.md](REGISTROS/0172.md).

## Estado vigente — Campanha 0206

**PARTIAL.** A disputa de atribuição/aceite passou com duas sessões PostgreSQL e o Browser autenticado confirmou a segunda parada e execução de duas entregas em Route. O problema anterior da segunda parada era uma corrida de layout no helper de clique e foi corrigido no runner. A disputa e a execução pelo vencedor ainda não estão no mesmo Browser run com dois perfis independentes. Banco oficial não acessado. Detalhes: [REGISTROS/0206.md](REGISTROS/0206.md).

## Estado vigente — Campanha 0207

**PARTIAL no escopo integral.** RETURN bilateral real passou: cancelamento após coleta, tarefa ao final de rota com as duas entregas preservadas, entrega física, confirmação autorizada concorrente, estado `RETURNED/RECEIVED`, evento único e retry idempotente após 503. O runner reutilizado prepara a Order/Route por fixture; ainda falta fazê-las nascer pela UI no mesmo fluxo. Nenhuma alteração de produto foi necessária. Detalhes: [REGISTROS/0207.md](REGISTROS/0207.md).

## Estado vigente — Campanha 0208

**PASS no cenário PWA exercitado.** Upgrade real do arquivo Service Worker em Chromium, waiting/activate, encerramento e reabertura do mesmo perfil com backend indisponível, IndexedDB/outbox preservada e reconvergência posterior passaram. `navigator.onLine` foi verdadeiro apesar da API offline; sessão foi reautenticada via UI. Compatibilidade física Android segue bloqueada por falta de teste em dispositivo. Detalhes: [REGISTROS/0208.md](REGISTROS/0208.md).

## Estado vigente — Campanha 0209

**PARTIAL.** Conciliação de uma Order própria positiva passou em Browser/PostgreSQL: BRL 123,45 subtotal, BRL 7,25 taxa, BRL 130,70 total, Earning BRL 7,25 e snapshot versionado. Restaurante e Motoboy refletiram os dados. A segunda entrega do run permaneceu pendente, então o cenário de duas novas conclusões e conciliação completa ainda está aberto. Detalhes: [REGISTROS/0209.md](REGISTROS/0209.md).

## Estado vigente — Campanha 0210

**PARTIAL.** As suítes `npm test` completas e os E2E de isolamento e concorrência PostgreSQL passaram. Em Browser, segunda parada/two deliveries, RETURN bilateral, upgrade SW com outbox e uma conciliação positiva passaram em runs separados. A captura mobile da tela Localização está vazia por falta de coordenadas confirmadas; cartografia visual não foi comprovada. Permanecem sem prova integrada no mesmo run: corrida com dois perfis Chromium e execução do vencedor; duas novas entregas financeiras concluídas; outage PostgreSQL com workers/métricas. Produção segue BLOCKED por dependências de DR, comerciais e físicas. Detalhes: [REGISTROS/0210.md](REGISTROS/0210.md).


## Campanha 0173 — offline e recuperação

Estado **BLOCKED** para fault injection Browser sobre a jornada autenticada, devido à confirmação cross-app pendente da 0172. Testes locais de outbox, storage, sync e Service Worker passaram como parte de `npm test`, sem equivaler aos cenários de falha solicitados. Nenhum perfil PWA persistente ou fixture foi limpo. Ver [REGISTROS/0173.md](REGISTROS/0173.md).


## Campanha 0174 — concorrência E2E

Estado **PARTIAL**. Duas sessões e dois tenants foram usados no teste PostgreSQL; locks, leases, RLS/FORCE, idempotência, RETURN e isolamento passaram no escopo do suite. Manifesto/schema sandbox 0174 retido. Testes concorrentes de Orders/Routes e reconciliação financeira permanecem pendentes. Ver [REGISTROS/0174.md](REGISTROS/0174.md).


## Campanha 0175 — estado vigente do lote 0171–0175

Resultado **PARTIAL**. Infraestrutura autenticada 0171 PASS; 0172 chegou a `DELIVERED` no E2E mas a verificação de tela final Restaurante e Route ficaram pendentes; fault injection Browser 0173 ficou bloqueada; 0174 aprovou concorrência/RLS em disponibilidade e RETURN, com limites. `npm test` de ambos e testes PG logística/territorial/concorrência passaram. Banco oficial intocado. Ver [REGISTROS/0175.md](REGISTROS/0175.md).
## Estado vigente — Campanha 0177

**0177 PASS no planejamento e execução de duas entregas próprias.** A Route foi criada pela UI do Restaurante com duas paradas ordenadas; Motoboy concluiu ambas; PostgreSQL E2E confirmou eventos, comprovantes e Earnings relacionados; lista do Restaurante mostrou estado final sincronizado.

Pendências que seguem vigentes: 0178 fault injection/offline e outbox após reabertura; 0179 valores financeiros não nulos, concorrência e RETURN; 0180 restauração isolada somente com artefato sintético autorizado. Earnings do 0177 tinham valor zero. A exceção de mapa MapLibre/Leaflet observada no Browser precisa ser diagnosticada. Nenhum acesso ao banco oficial.

Detalhes em [REGISTROS/0177.md](REGISTROS/0177.md).
## Estado vigente — Campanha 0178

**0178 PARTIAL.** ACK perdido depois de commit foi idempotente; operação `ARRIVED` permaneceu no IndexedDB/outbox durante offline e recarga; após reconectar/reautenticar, os dois apps convergiram. Chromium reportou online após reload, portanto reabertura ainda offline não passou; timeout, encerramento do processo e atualização do SW não foram exercitados. Um erro transitório `CSRF_INVALID` foi rejeitado, seguido por sync bem-sucedido. Mapa do Restaurante continua com exceção Browser sem correção nesta execução.

Ver [REGISTROS/0178.md](REGISTROS/0178.md). Próximo bloco: valores financeiros não nulos, concorrência e RETURN; recuperação e observabilidade para 0180.
## Estado vigente — Campanha 0179

**0179 PARTIAL.** RETURN bilateral pós-coleta passou no Browser autenticado: cancelamento comercial, retorno operacional ao final da rota, handover físico, confirmação pelo Restaurante, retry após 503 e custódia `RECEIVED`, com evento único e sem proof fictício. O teste utilizou fixture logística preparada. Ganho positivo foi validado apenas por unidade (840 centavos a partir de 8,40 BRL); disputa concorrente de aceite e reconciliação monetária Browser/PostgreSQL não foram demonstradas.

Ver [REGISTROS/0179.md](REGISTROS/0179.md). A consolidação 0180 permanece limitada a testes sintéticos de backup e aos mecanismos de observabilidade exercitados no runtime E2E; sem acesso ao recovery set real ou banco oficial.
## Estado vigente — Campanha 0180

**0180 PARTIAL; prontidão de produção BLOCKED.** Aplicativos, suites PG de logística/tenant, testes sanitizados de métricas/lifecycle e Browser de jornada/RETURN passaram no escopo documentado. O teste de recovery set foi sintético e mockado. A última restauração real registrada é da 0158 e cobre ledger até 0041, enquanto a 0154 documenta schema 0044. Nenhum artefato/chave de backup ou banco oficial foi acessado nesta campanha. Backup atual/offsite, agendamento, retenção operacional, RPO/RTO, alertas e restore vigente seguem sem validação.

Riscos atuais: mapa Restaurante ainda gera exceção MapLibre/Leaflet; uma chamada de instalação de sync recebeu 403 `CSRF_INVALID` transitório durante reautenticação; a reabertura do PWA não manteve rede offline. Ver [REGISTROS/0180.md](REGISTROS/0180.md).
## Estado vigente — Campanha 0192

**0192 PARTIAL.** Browser autenticado confirmou Route de duas paradas criada pela UI e lifecycle Leaflet em 1280×900 e 390×844, sem erros JS/CSRF. Os dois mapas tinham zero marcadores porque a jornada não confirmou coordenadas de destino; geometria viária e tiles externos não foram comprovados. Sem alterações de app. Run `6895ee89-5a62-4804-8cc8-d31f95d41ad8`; ver [REGISTROS/0192.md](REGISTROS/0192.md).
## Estado vigente — Campanha 0193

**0193 PARTIAL.** Workers agora agregam ciclos work/idle/error e duração com dimensões fixas e sem IDs de negócio; testes unitários e E2E Marketplace/99Food passaram. O log do worker publica snapshot periódico local. Métricas de profundidade/estado/retries/lease, coleta entre processos e alertas seguem pendentes. Commits Restaurante locais `3ae8918`, `21fba39`; ver [REGISTROS/0193.md](REGISTROS/0193.md).
## Estado vigente — Campanha 0201

**0201 PASS para renderização cartográfica desktop/mobile; PARTIAL para interação explicitamente verificada com a segunda parada.** Corrigido SVG Leaflet reduzido por CSS global e estabilizado o enquadramento após carregar geometria. Browser autenticado criou duas Orders/Deliveries e Route pela UI, concluiu as entregas e confirmou estado no Restaurante. Fixtures raster/rota eram loopback sintéticas; sem validação de provedor externo. Evidência e SHAs em [REGISTROS/0201.md](REGISTROS/0201.md). Banco oficial não acessado.
## Estado vigente — Campanha 0202

**0202 PARTIAL.** PostgreSQL E2E comprovou disputa concorrente, um único Driver atribuído, conflito no perdedor, aceite restrito, um evento canônico e replay idempotente. A disputa de duas sessões e a execução do vencedor não foram integradas a um mesmo Browser run autenticado. Ver [REGISTROS/0202.md](REGISTROS/0202.md). Banco oficial não acessado.
## Estado vigente — Campanha 0203

**0203 PASS no outage integrado executado; PARTIAL para ACK perdido exatamente após commit.** Proxy isolado deixou o browser online e runtime sem PostgreSQL; outbox persistiu, estado não avançou durante a falha e convergiu a `ARRIVED` com um evento após recuperar. Corrigido encerramento Node ao perder socket PostgreSQL emprestado e callback MapLibre em mapa removido. Ver [REGISTROS/0203.md](REGISTROS/0203.md). Banco oficial intocado.
## Estado vigente — Campanha 0204

**0204 PARTIAL.** Endpoint de filas tenant-scoped autenticado mede status, idade, retries, lease expirada e p95; Browser comprovou 401/200/403 e payload sem IDs. Worker E2E e testes completos passaram. Snapshot PostgreSQL Browser mostrou filas vazias. Sem heartbeat durável, disponibilidade é `unknown`; recovery counters e alertas sustentados permanecem pendentes. Ver [REGISTROS/0204.md](REGISTROS/0204.md).
## Estado vigente — Campanha 0205

**0205 PARTIAL; prontidão para produção BLOCKED.** `npm test` dos dois apps, contratos, logística PostgreSQL, tenant RLS, workers e Browser de duas entregas/outage/metrics passaram nos cenários executados. Mapa raster sintético visível em desktop/mobile e runtime sem erros JS no run final. Disputa integrada no Browser, RETURN bilateral UI, upgrade SW real e financeiro positivo via UI continuam sem prova atual; heartbeat, DR, hardware e homologação também pendentes. Ver [REGISTROS/0205.md](REGISTROS/0205.md). Banco oficial não acessado.
## Estado vigente — Campanha 0216

**0216 PARTIAL.** O Browser QA agora tem orquestrador reutilizável: manifest atômico, checkpoints, timeout global/por etapa, dois perfis Chromium, esperas por estado, clique estável, captura de falhas sanitizada e recuperação de crash com `UNKNOWN_OUTCOME`. `npm run test:e2e-orchestrator` passou em Chromium/CDP; run `b0ca97ef-30a2-4dde-bdf1-bd762fcbc586`. Browser QA commit local `2502dd7`, sem push. As jornadas autenticadas dos aplicativos e a integração dos runners antigos ainda não foram executadas. `rotamoto` intocado. Ver [REGISTROS/0216.md](REGISTROS/0216.md); campanha seguinte deve usar o harness, sem declarar o gate integrado aprovado.

## Estado vigente — Campanha 0222

**0222 PASS.** Browser autenticado criou pela UI duas Orders de R$ 123,45, duas Deliveries e uma Route de duas paradas; ambas concluíram como `DELIVERED`. Cada Order persistiu subtotal 12.345, taxa 725 e total 13.070 centavos BRL. Dois Earnings novos e vinculados às respectivas Deliveries têm 725 centavos cada, snapshot `payout-snapshot-v1` e total incremental R$ 14,50. Restaurante exibiu taxa/total nas duas linhas e Motoboy exibiu total e duas entregas. Subtotal negativo foi barrado sem persistência; ACK perdido após commit não duplicou eventos nem Earnings. Run `a13826a4-25e6-43d0-b519-5094daf488b7`; capturas Browser QA armazenadas fora deste repositório em `../browser-tests/evidencias/campanhas/0222/a7461a65-8e2c-4a62-81bd-7adca7c8fb38/` (referência histórica não copiada para cá). Sem alterações nos aplicativos. Ver [REGISTROS/0222.md](REGISTROS/0222.md).

Na atualização de 0222, a campanha 0223 foi planejada para validar outage PostgreSQL e workers reais; esses gates não eram implicados pelo PASS financeiro. Prontidão de produção continua bloqueada pelas dependências independentes de DR oficial, infraestrutura e homologação física/comercial.

## Estado vigente — Campanha 0223

**0223 PASS no cenário integrado executado.** Runner autenticado HTTP/PostgreSQL em `rotamoto_e2e` provou worker real, fila durável, outage via proxy isolado, liveness 200, readiness 200→503→200, interrupção durante resultado remoto incerto e recuperação sem replay (`unknown_outcome`, uma tentativa). `/api/ops/queues` demonstrou 401/200/403, 503 durante a falha e 200 após retorno. Um evento permaneceu único; o pedido externo não criou Delivery nem Earning. Causa corrigida: evento `error` de cliente ocioso no pool não era tratado e encerrava o processo Node. `npm test` Restaurante e `test-marketplace-worker-postgres.js` passaram. Run `5d8a2e6c-a506-470d-9ec7-157d358a49ab`; evidências em `browser-tests/evidencias/campanhas/0223/c6c3c199-683a-436a-87e2-d2df17d09813/`. O cenário não foi Browser visual/CDP. `workerAvailability` permanece `unknown` por ausência de heartbeat durável; produção continua bloqueada por DR/homologações/hardware. Ver [REGISTROS/0223.md](REGISTROS/0223.md).
# Estado vigente — Campanha 0224

0224 **PASS** no cenário de atribuição iniciada por controles reais do Restaurante, dois perfis autenticados de Motoboy, conflito do perdedor, aceite pelo Driver atribuído, execução da mesma Delivery e convergência visual/logística. Run `25ffac6c-9e43-4c65-ba5f-13ff8bf25050`; evidências e limites em [REGISTROS/0224.md](REGISTROS/0224.md). Browser QA local `9443f8d`; nenhum push de aplicativos. Financeiro positivo não foi exercitado nesse run e permanece coberto pela evidência própria da 0222. Próxima etapa: regressão 0225; produção continua condicionada a DR, homologações e validações físicas.


## Estado vigente — Campanha 0225

**0225 PASS nos gates técnicos executados; produção BLOCKED.** Regressão atual executou as suites dos dois aplicativos, guards, PostgreSQL logística/RLS/tenant/worker e jornadas Browser de RETURN bilateral, duas conciliações positivas, outage/worker, concorrência UI em perfis separados, upgrade real de Service Worker com outbox durante fechamento/reabertura offline e cartografia com duas paradas. Evidências e limites em [REGISTROS/0225.md](REGISTROS/0225.md). Correções locais no Browser QA estabilizaram a condição offline após reinício e o despacho/enquadramento do mapa; commit `1f03b7b02d2e01fde9f6df7ef580dea8ce9bfce4`, sem push. Aplicativos sem alterações nesta campanha. `rotamoto` não acessado. Produção segue bloqueada por DR/offsite/RPO-RTO, homologações comerciais e validação física Android; tiles/roteamento externo não foram validados.


## Estado vigente — Campanha 0226

**Auditoria read-only PASS: schema oficial e E2E alinhados ao código até 0044.** PostgreSQL 18.6 nos dois, ledger completo com 44/44 checksums exatos e catálogos estruturais sem divergências. ACLs adicionais de backup/auditoria no oficial são específicas e documentadas. Nenhuma migration/DDL/DML, backup ou restore executado; o oficial foi consultado somente em transação read-only para metadados e ledger. Não há migration a aplicar. Recovery para mudanças futuras exige backup/restauração validados; produção permanece dependente de DR, RPO/RTO, homologações e validações físicas. Detalhes: [REGISTROS/0226.md](REGISTROS/0226.md).

## Estado vigente — Campanha 0229

**PASS no Termux sem root para a jornada sintética da central; PARTIAL para portabilidade entre sistemas; prontidão de produção BLOCKED.** Browser autenticado comprovou jobs manuais e automáticos processados por executor Node independente, backup criptografado, verificação de integridade, replay idempotente, aprovação de restore por dois administradores MFA distintos e recuperação em PostgreSQL descartável até migration 0044. Corrigidos deadlock MFA, lock IPC transitório, compartilhamento de keystore E2E, margem do scheduler e `jobId` ausente na projeção de restore. Run `239a5fd9-98ce-4ae8-b0a2-12b35e936f8a`; evidências em [REGISTROS/0229.md](REGISTROS/0229.md).

O Termux usa UID compartilhado e o painel informa essa limitação, exigindo acknowledgement explícito; não equivale a isolamento Linux. Linux com UID/grupo dedicados foi verificado somente por testes de política, sem implantação real; Docker também não foi executado. Destino externo, cópia independente e DR oficial não foram testados. Commits locais: Restaurante `7d267fd`, Browser QA `b0adfe6`; Motoboy sem alteração. `rotamoto` permaneceu intocado.

## Estado vigente — Campanha 0230 (2026-10-16)

**PARTIAL no suporte multiplataforma; PASS no E2E sintético supervisionado Termux.** Runner Browser/CDP `3570bf8a-98af-450a-93bf-5a6c23141204` comprovou painel autenticado, usuário comum negado, jobs manual e automático `SUCCEEDED`, replay idempotente, dois recovery sets criptografados verificados, restore aprovado por segundo administrador MFA em PostgreSQL descartável e recuperação após `SIGKILL` do worker por runit privado. O novo PID recuperou heartbeat e health; IDs de jobs não duplicaram; `sv down`/`sv exit` terminaram com saída limpa. Probe restaurado `synthetic-0230`; ledger do alvo contém 44 migrations até `0044`.

`npm test` Restaurante e Motoboy, `npm run test:backup-center`, verificações JavaScript/shell e `git diff --check` passaram. Evidências e screenshots desktop/mobile: [REGISTROS/0230.md](REGISTROS/0230.md). Commits locais: Restaurante `142d972f180c0d5688190e4d49d85c915108588d`; Browser QA `f25b5b92a3873ccf46c22dd9f4a0c015e9459587`; Motoboy sem alterações. `rotamoto` não foi acessado.

Limites: executor e servidor HTTP compartilham UID Android, sem isolamento equivalente ao Linux; Termux:Boot foi preparado, não instalado. Linux/systemd e Docker/Podman não estavam disponíveis e seguem sem prova operacional. Destino externo, cópia independente, DR oficial e RPO/RTO permanecem bloqueados. Nenhum segredo, backup real, serviço global ou destino externo foi acessado. Ver [RESUMOS/0230.md](RESUMOS/0230.md).

## Estado vigente — Campanha 0234

**0234 PARTIAL; complemento do PostgreSQL oficial BLOCKED.** Bootstrap local first-owner foi implementado com migrations 0045/0046, latch singleton transacional, autorização local expirada/digest-only, CLI interativo e retry idempotente. Enrollment TOTP agora exibe QR offline. Migrations foram aplicadas somente em `rotamoto_e2e`; E2E identity HTTP, bootstrap guards, `npm test` de ambos e estáticos passaram. CDP visual do componente QR passou com URI sintética em desktop/mobile.

Recuperação administrativa de MFA com verificações independentes, Browser/CDP autenticado da primeira instalação e teste concorrente/fault-injection completos ainda faltam. O CDP feito é somente visual e não comprova integração com APIs. Portanto não há PASS integral da campanha, nem prontidão de produção/DR. SMTP/HTTPS externos pendentes. Banco oficial não foi conectado, consultado, respaldado ou alterado. Registro completo em [REGISTROS/0234.md](REGISTROS/0234.md).
## Estado vigente — Campanha 0237 (2026-10-17)

**PASS para normalização e publicação do histórico.** Remotos confirmados: Restaurante `mackowen/rota-moto-restaurante`, Motoboy `mackowen/rota-moto`, Histórico `mackowen/rota-moto-historico`. Repositórios de aplicação estavam limpos, sem untracked; tags protegidas presentes. Commits locais de aplicação permanecem sem push.

O GitHub mantém `main` como branch padrão. Antes desta campanha, os registros 0235/0236 estavam na branch publicada `codex/f9-browser-e2e-0057`; os commits da `main` local eram ancestrais daquela branch, e `origin/main` era ancestral da `main` local. A integração foi feita sem reescrita; após o push, `main` contém os registros 0235–0237. A configuração da branch padrão não foi alterada. O SHA final foi consultado de novo no remoto e corresponde à `main` local; veja o relatório da Campanha 0237.

Nenhum banco ou serviço foi alterado. Inventário, verificações de ancestralidade, conteúdo, segurança do diff e validação remota estão no [Registro 0237](REGISTROS/0237.md). Próximas campanhas devem seguir [Política Git](POLITICA_GIT_CAMPANHAS.md).

## Estado vigente — Campanha 0244 (2026-10-17)

**Correção de segurança MFA aprovada em teste E2E; execução no proprietário persistente ainda pendente.** O backend bloqueia toda operação de tenant antes da confirmação MFA, inclusive chamadas sem chave explícita de permissão. UI Restaurante/Motoboy bloqueia a raiz operacional e apresenta enrollment em tela inteira em desktop e mobile. Suites completas dos dois aplicativos, integração HTTP PostgreSQL com fixture rollback e Chromium/CDP sintético nas duas resoluções passaram. Os serviços oficial e E2E foram reiniciados e estão prontos; o banco oficial não recebeu DDL/DML/migrations e não foi usado pelo teste.

Commits de aplicação locais, sem push: Restaurante `2f597206460b583fa6e55384f58c85d8a7b5cafa`, Motoboy `8ebc9a05a7eba9b338a35695f318b0ba59e3bd02`. O proprietário precisa concluir seu enrollment TOTP pela interface Restaurante E2E e guardar os códigos de recuperação. Evidências e gates: [REGISTRO 0244](REGISTROS/0244.md).
## Estado vigente — Campanha 0253 (2026-10-18)

**PARTIAL — sinais de atualização entre abas após ACK e refresh de telas implementados; as frentes principais de administração global, convite persistente, relatórios e integrações continuam abertas.** Restaurante e Motoboy usam coordenador de eventos limitado a categorias, sem IDs nem conteúdo de registros. O Restaurante anuncia mutações administrativas HTTP bem-sucedidas; ambos anunciam mudanças operacionais somente após ACK de servidor validado. A atualização automática relê o servidor, preservando formulários em edição; caches PWA foram versionados sem tocar IndexedDB.

`npm test` completo passou nos dois aplicativos. Chromium/CDP abriu os sites servidos em 8083/8084 nos viewports 360, 390, 768, 1024 e 1440, em claro/escuro: 20 capturas privadas, seis interações, 23 respostas anônimas HTTP 401, zero exceções JS e zero 5xx. Nginx `-t`, API E2E readiness e HTTP 200 dos dois sites passaram. Isto não comprova sessão autenticada, escrita/ACK PostgreSQL nem autorização por perfil; nenhum dado E2E foi escrito.

O banco oficial `rotamoto`, owner/MFA, keystore, sessões e IndexedDB permaneceram intocados. Commits locais Restaurante `ee4c417`, Motoboy `3ee0efc`, Browser Tests `8195e2a`, sem push. Histórico 0253 `dee61b4c402ad73f135033a8bc1a33aecb4149a8` foi enviado exclusivamente a `origin/main` e fetch-verificado. Administração global continua sujeita a desenho/evidência/autorização; convite completo, relatório visual autenticado, atualização multi-dispositivo, audit de `admin@local`, persistência confirmada no PostgreSQL e homologação comercial seguem pendentes. Ver [registro 0253](REGISTROS/0253.md), [resumo](RESUMOS/0253.md) e [matriz](MATRIZ_BACKEND_FRONTEND_0253.md).
## Estado vigente — Campanha 0256-D2

**PARTIAL.** Corrigida a posição de toasts/avisos, cuja regra mobile era sobrescrita por CSS tardio; CDP autenticado mediu toast acima da barra em 360/390/768 e ausência de overflow em 360/390/768/1024/1440, nos temas claro/escuro. A impressão agora aguarda o decode de imagens/fontes antes de abrir o diálogo; unitário e Browser autenticado sintético confirmaram o QR no documento de impressão antes de `print()`. `npm test` integral passou no Restaurante e no Motoboy; Motoboy sem alterações de código.

Os outros 17 itens não foram declarados resolvidos: persistência por categoria, coordenadas confirmadas, enrollment e estado ativo MFA, retorno/expiração física, conteúdo do laboratório, estilos das demais páginas, auditoria administrativa e edição de identidade/Drivers permanecem PARTIAL/BLOCKED conforme a matriz 19/19. Não houve Chrome Android físico, alteração de banco oficial, credencial, fator MFA real, privilégio ou integração comercial. Fixture de Browser usou identidade sintética com rollback e interrompeu temporariamente o runtime E2E, depois restaurado; commits locais Restaurante `cd5b35f7` e Browser `7cc401b` sem push; ver [REGISTRO 0256-D2](REGISTROS/0256-D2.md), [inventário único](INVENTARIO_UNICO_PROBLEMAS.md) e [ordem das campanhas](ORDEM_EXECUCAO_CAMPANHAS.md).


# Estado vigente — Campanha 0280 (2026-10-21)

**PARTIAL.** A autenticação E2E real passou pela fixture reversível em `rotamoto_e2e`; Restaurante salvou nome/contato com ACK/readback. Foi removida a geocodificação automática e coordenada antiga não é reaproveitada após mudar endereço. O Browser não produziu PUT canônico de localização, portanto endereço→Motoboy, matriz visual e falhas não estão comprovados. `npm test` passou nos dois aplicativos. Cleanup tenant-scoped: resíduos zero; databaseCommitted=false. 0258 segue BLOCKED_AUTHORIZATION e ORS PENDING_EXTERNAL_CREDENTIAL. Ver [REGISTROS/0280.md](REGISTROS/0280.md) e [EVIDENCIAS/0280](EVIDENCIAS/0280/).


# Estado vigente — Campanha 0281 (2026-10-21)

**PARTIAL.** Corrigida a posição do histórico: 0280 foi integrada por fast-forward e lida remotamente em `main` (`ff35fa3f96c42b8c06f8206c013185fb3469108a`). O PUT ausente em 0280 era falta de clique efetivo no helper CDP; com evento correto, formulário real gravou endereço com ACK/readback, coordenadas nulas até confirmação manual, e Company chegou ao sync pull e IndexedDB Motoboy inclusive após reload. A tela renderizada de Ajustes Motoboy, screenshots e matriz visual/falhas não foram confirmadas. `npm test` dos dois apps passou. Sem alterações de produção nesta campanha; 0258 BLOCKED_AUTHORIZATION, ORS PENDING_EXTERNAL_CREDENTIAL. Ver [REGISTROS/0281.md](REGISTROS/0281.md) e [EVIDENCIAS/0281](EVIDENCIAS/0281/).


## Atualização 0292 — formulários Empresa

0292 **PARTIAL**, PASS_SCOPE para nome, telefone, fuso e endereço Company via Browser autenticado. Corrigidos feedback apagado por render e projeção Logística de endereço sem coordenadas. ACK/readback, navegação/reload/aba independente e retry após 503 confirmados. `npm test` Restaurante passou. Outras seções, Motoboy e falhas restantes mantêm pendência; RM-AUD19-02/03/10 sem PASS_GLOBAL. Fixture `3caec691-f414-40e2-92b9-dc7f8c4a2d17`, `databaseCommitted=false`, cleanup COMPLETED, resíduos zero. 0258 BLOCKED_AUTHORIZATION; ORS PENDING_EXTERNAL_CREDENTIAL. Ver [0292](REGISTROS/0292.md). Não iniciar 0293.


## Estado histórico — Campanha 0295

**PARTIAL; PASS_SCOPE cross-app sequencial.** Restaurante executou “Distribuir” e “Distribuir mais corridas” pela UI com ACK/readback Delivery `ASSIGNED`; Motoboy exibiu ambas as corridas para a identidade autenticada e preservou após reload. Corrigido `SYNC_PACKET_IDENTITY_MISMATCH` fazendo `buildSyncPacket()` reutilizar o device ID capturado pelo ciclo; regressão específica passou. RM-AUD22-22 ainda depende de concorrência, replay/clique duplo e matriz negativa antes de fechar globalmente. O 404 de Backup 0294 veio do fallback do harness sem handler; servidor atual reconhece a rota e retorna 503 `BACKUP_ADMIN_NOT_CONFIGURED`, portanto permanece BLOCKED_BY_CAPABILITY. Edição UI de Role/Membership não foi refeita; RM-AUD19-18 PARTIAL, com operações de User/owner sem API autorizada. `npm test` Restaurante e Motoboy passou. Browser E2E final passou no fluxo sequencial e matriz visual; fixture `COMPLETED`, `databaseCommitted=false` e zero resíduos tenant-scoped. Alteração local de código Motoboy; sem publicação/deploy. Os quatro escopos proibidos e serviços oficiais não foram alterados. 0258 BLOCKED_AUTHORIZATION; ORS PENDING_EXTERNAL_CREDENTIAL. Ver [REGISTROS/0295.md](REGISTROS/0295.md), [matriz](EVIDENCIAS/0295/matriz-funcional.md) e evidências. Não iniciar 0296 automaticamente.

## Atualização 0303-A — alinhamento horizontal de ações

Início V2, renderer isolado: grid das ações corrigido para a última track; o componente final usa botões de 44×44 e ícone de notificação visível/alto contraste. Em 320/360/390/430 px, gap 4 px e perfil a 12 px da borda. CDP não observou diferenças geométricas entre os quatro renderers em 32 combinações de tema/largura/aba. Sticky permaneceu top=0 nos oito offsets medidos. Estado PARTIAL para confirmação porque login retorna HTTP 403 e falta validação física no Chrome Android/proprietário. Consulte registro e relatório do adendo.

## Intervenção Campanha 0304 — resultado visual reprovado

O proprietário reprovou a implementação real de Rotas V2. G14 continua **FAIL**; não existe PASS global. A correção estrutural subsequente foi registrada no commit local Restaurante `19f60fc` e medida em renderer isolado vazio: 10 viewports, temas claro/escuro, cinco filtros visíveis, sem overflow documental. As referências originais foram reabertas e verificadas; matriz comparativa em `repos/rota-moto-restaurante/EVIDENCIAS/0304/matriz-fidelidade-visual.md`. Diferenças PC/toolbar e validação com dados/sessão real permanecem pendentes. Browser login 403; proprietário ainda precisa reavaliar no Chrome Android. Sem push do app, escrita oficial ou início da Campanha 0305.


Atualização autenticada em 2026-10-24: defeito demonstrado no runner de reload (aceite do documento anterior sem conferir `performance.timeOrigin` novo). Após correção da sincronização, MFA, navegação repetida até Rotas/Leaflet e salvar/readback local de duas paradas passaram. A suíte E2E operacional completa permanece parcial; sync, conflito, tenant/RBAC adversarial e offline ainda não executados. Evidência: [jornada](EVIDENCIAS/0304/auth-e2e-navigation-2026-10-24.json). G14 permanece FAIL.

## Continuação 0304 — PostgreSQL E2E, sincronização e resiliência (2026-10-24)

`npm test` nos dois apps e testes PostgreSQL de domínio/logística passaram. Um ensaio temporário com commits independentes em schema E2E isolado comprovou cenários concorrentes do backend logístico e isolamento tenant; schema removido com resíduo zero. Não equivale a sync real entre clientes. APIs/sites 8787/8788/8083/8084 responderam; CDP 9222 indisponível nesta checagem. G8 PASS estritamente local-first; G9 PARTIAL; G10 PARTIAL (concorrência backend delimitada); G11 PARTIAL; G12 PARTIAL; G13 PARTIAL; G14 FAIL; G15 PARTIAL. Jornada cross-app autenticada, ACK remoto, outbox offline e reconexão continuam pendentes. Banco oficial sem escrita; nenhum código de app alterado. Ver [registro 0304](REGISTROS/0304.md), [gates](EVIDENCIAS/0304/gates.md) e [evidência E2E sanitizada](EVIDENCIAS/0304/e2e-sync-concurrency-resilience-2026-10-24.json).

## Atualização mais recente — 2026-10-24

E2E cross-app autenticado executado com Chromium isolado CDP 9223 (9222 compartilhado indisponível). Duas UIs completaram MFA real; criação Restaurante→pull/aceite Motoboy→projeção `ACCEPTED` no Restaurante; outbox de retirada offline convergiu para ACK após reconexão. Fixture rollback-only, portanto sem confirmação de commit PostgreSQL durável entre processos. Falta assert de DeliveryEvent/linha Orders, ciclo reabrir ainda offline, RETURN, replay e matriz adversarial cross-app. G8 PASS somente local-first; G9–G13 PARTIAL; G14 FAIL; G15 PARTIAL. Cleanup read-only: zero resíduos em 41 tabelas scoped; banco oficial sem escrita/migrations. Aplicativos e Browser QA sem alteração; commit Browser QA `57cb774` preservado, sem push. [Evidência](EVIDENCIAS/0304/e2e-cross-app-browser-2026-10-24.json) · [gates](EVIDENCIAS/0304/gates.md).

## Checkpoint 0304 — 2026-10-24 (tentativa de persistência durável)

Estado atual permanece PARTIAL. Testes `npm test` Restaurante e Motoboy passaram. A tentativa de repetir E2E com commits independentes em cluster PostgreSQL descartável foi bloqueada pelo HTTP 500 no provisionamento do tenant, antes de abrir sessão Browser. O cluster temporário foi removido; banco oficial e E2E compartilhado não foram escritos. `DeliveryEvent` ausente pode decorrer do verificador antigo usar `deliveryId` no lugar da identidade canônica `entityId`/`canonicalId`, ainda não confirmado em nova leitura. G8 PASS somente local-first; G9–G13 PARTIAL; G14 FAIL; G15 PARTIAL. Cancelamento/devolução, reload ainda offline e segurança operacional adversarial continuam pendentes. Ver [registro](REGISTROS/0304.md), [gates](EVIDENCIAS/0304/gates.md) e [evidência](EVIDENCIAS/0304/e2e-durable-attempt-2026-10-24.json). Campanha aberta, sem início da 0305.

## 0304 — resultado de provisionamento E2E e readback durável (2026-10-24)

O bloqueio de fixture foi diagnosticado: ACL runtime ausente em `provisioning_requests` (SQLSTATE 42501); uma segunda ACL ausente em `recovery_tokens` impedia confirmar MFA. As concessões mínimas foram feitas exclusivamente no cluster descartável. E2E autenticado Restaurante↔Motoboy completou criação, recebimento, aceite, projeção e evento visível no detalhe Pedidos. Após o runner encerrar, consulta PostgreSQL independente confirmou persistência da Delivery `PICKED_UP` e dos fatos de aceite/retirada. O falso negativo de `DeliveryEvent` era a consulta antiga ignorar `Delivery.sync.canonicalId`; o store local e o histórico UI foram confirmados com vínculo canônico correto. Outbox offline passou pendente→acknowledged após reconexão. Ainda pendem reload enquanto offline, sync da retirada à UI Restaurante, cancelamento/devolução, concorrência UI e segurança adversarial no Browser. `npm test` dos dois apps passou; cluster, perfil e CDP removidos; banco oficial e E2E compartilhado sem escrita. G8 PASS apenas local-first, G9–G13 PARTIAL, G14 FAIL, G15 PARTIAL. Ver [registro](REGISTROS/0304.md), [gates](EVIDENCIAS/0304/gates.md) e [evidência](EVIDENCIAS/0304/e2e-durable-cross-app-2026-10-24.json).

## Último checkpoint acumulativo — correção visual consolidada (2026-10-24)

A branch local do Restaurante `codex/campaign-0304-visual-consolidated` contém o commit `2000b1828fbe3a44a0beabc627be0207c383aeba`; nenhum push de aplicativo. Ajustes de Rotas e evidências comparativas em [matriz visual](EVIDENCIAS/0304/intervencao-consolidada-2026-10-24/matriz-fidelidade-visual.md). Testes automatizados Restaurante passaram. E2E MFA pós-patch BLOCKED, pois a execução visual foi fixture isolada sem tenant autenticado novo. G14 permanece FAIL; campanha 0304 PARTIAL, aberta, sem PASS global e sem iniciar 0305. Pendências E2E durável/offline/devolução/RBAC anteriores continuam abertas.

## Campanha 0304 — refinamento visual final/rolagem (2026-10-24)

Restaurante local branch `codex/campaign-0304-visual-consolidated`, base antes desta rodada `26d2282140a515a670f241eae4a99ac3b5f2966e`. Corrigida repetição do endereço na lista de Pedidos sem remover detalhes; painel segue sticky abaixo do header e a composição 700–850 px empilha lista/detalhe com seleção por teclado. Cartões Rotas desktop agora empilham texto e botão compacto. Início revisada com renderer real e dados sintéticos; nenhum ajuste foi necessário por causa de áreas vazias com poucos registros. Rotas mobile não recebeu alteração e manteve os controles compactos.

`npm test` Restaurante terminou exit 0, cinco testes direcionados passaram, `node --check` e `git diff --check` passaram. 102 cenários Chromium/CDP sintéticos nos viewports/themes do escopo; seleção tablet medida após `scrollend`. Isso não constitui jornada autenticada, captura física Android ou aprovação de referência. O fixture operacional autenticado desta rodada estava indisponível (login visível; sem tenant/sessão MFA isolados e cleanup verificável), portanto E2E = BLOCKED. Nenhum dado foi escrito em PostgreSQL oficial. G14 permanece **FAIL**, G15 PARTIAL e 0304 PARTIAL/aberta. Evidências comparativas em [refinamento final](EVIDENCIAS/0304/refinamento-final-2026-10-24/README.md). Sem push de aplicativos; commits locais Restaurante: implementação `bdd072ef08388594e022c3d367796335e7e8703d` e registro `6c5eeb3b2e99f3b66ce46507c1f6d980e6530a8c`. Motoboy/Browser QA intactos; pendências antigas, inclusive backlog da 0257, continuam abertas.


## Checkpoint mais recente — cabeçalho e Pedidos (2026-10-24)

HEAD local Restaurante de entrada `6c5eeb3`; intervenção de correção do header compartilhado e cartão único de Pedidos registrada nesta campanha e commitada localmente, sem push de aplicação. `npm test` passou; 130 medições geométricas CDP e 72 cenários de pedidos; SHA-256 source/HTTP 8083 coincidiu. Motoboy e Browser QA não modificados. E2E autenticado/Android físico pendentes. G14 FAIL; G15 PARTIAL; 0304 PARTIAL/aberta; nenhuma pendência antiga encerrada; 0305 não iniciada. Veja [registro](REGISTROS/0304.md) e [evidências](EVIDENCIAS/0304/cabecalhos-pedidos-2026-10-24/README.md).


## Commits da intervenção visual de 2026-10-24

Implementação Restaurante: `288d62fb38eb78440daf6a8f9e1ce9ce453649a4` (header compartilhado, cartões responsivos, cache e testes). Evidência controlada adicional: `fef04776d70718ea20f3b49d20ac9f218f726156`. Branch `codex/campaign-0304-visual-consolidated`; ambos são commits locais, sem push do app. HEAD final local Restaurante: `193bbb9fb89f67593b1ce1b279f222d843648a6d`; implementação `288d62f`; evidências `fef0477` (header) e `fec751c` (tablet); documentação local `e19d6c9`/`f12a550`; referências e registro de campanha `193bbb9`. Todos locais, sem push do app. Motoboy e Browser QA não alterados.

### Campanha 0304 — Pedidos V2 (2026-10-24)

A central operacional complementar e cartões compactos estão no branch local do Restaurante; “Gerenciamento completo” foi removido por duplicar a ação “Abrir pedido”. Evidência CDP é sintética, sem E2E autenticado. G14 FAIL, G8 somente local-first, G9–G13 sem avanço operacional; campanha PARTIAL/aberta. Ver `REGISTROS/0304.md`, `RESUMOS/0304.md`, `EVIDENCIAS/0304/gates.md` e `EVIDENCIAS/0304/pedidos-central-operacional-2026-10-24/README.md`. Nenhuma escrita no PostgreSQL oficial; não iniciar 0305.

Commit local Restaurante da central operacional: `d23ba9be8b0702c7689313a5efd4c6e01cbb44f8` na branch `codex/campaign-0304-visual-consolidated`; não publicado.

## Atualização 0304 — Motoboys V2 (2026-10-25)

Branch local Restaurante `codex/campaign-0304-visual-consolidated`, commits `9199fc7`, `bef730d` e `2fe4b2b` (HEAD `ba4158363fce37df5e4bd45122fc889cd7233ea6`); sem push de app. Renderer responsivo, sem fotos, dados inventados ou painel vazio duplicado. `npm test` exit 0; CDP 92 combinações sem overflow. Evidência: `EVIDENCIAS/0304/motoboys-v2-2026-10-25/`. E2E autenticado de CRUD/despacho/sync BLOCKED; G14 FAIL; campanha PARTIAL/aberta. Motoboy e Browser QA intactos; nenhuma escrita oficial. Não iniciar 0305.

### Último checkpoint — refinamento Motoboys V2 (2026-10-25)

Restaurante commit local `2efa6af8ee5ace38179b42a30675d1f0a6a29aba`, sem push; Motoboy e Browser QA intocados. Contraste de ícones medido acima de 3:1, lista/detalhes alternam no fixture CDP, `npm test` completo PASS. Scroll não-zero, Chrome Android físico e E2E autenticado seguem pendentes. G14 FAIL; campanha PARTIAL/aberta; backlog preservado, 0305 não iniciada. Ver [registro](REGISTROS/0304.md), [gates](EVIDENCIAS/0304/gates.md), [evidências](EVIDENCIAS/0304/motoboys-v2-refinamento-2026-10-25/README.md) e [pendências](PENDENCIAS.md).
# Checkpoint 2026-10-26 — login e modal QR

Restaurante branch `codex/campaign-0304-visual-consolidated`, commit local `819ea4223a4272421923230cbadb92e45e208251`; não publicado. O breakpoint 980 px que causava stack no Chrome Android desktop-mode foi reduzido a 860 px; composição a 980×720 agora mede 482,11 px + gap 39,19 px + 410,70 px, ambos painéis y=22 px. O scroll secundário do formulário foi removido. O modal QR ganhou hierarquia e dimensões adaptativas; as capturas usam canvas branco sintético, sem payload. `npm test` e browser layout CDP passaram. Emissão/check-in e fluxos de login autenticados permanecem BLOCKED. G14 **FAIL**, campanha **PARTIAL/aberta**, 0305 não iniciada. Detalhes: [registro](REGISTROS/0304.md), [gates](EVIDENCIAS/0304/gates.md), [login](EVIDENCIAS/0304/login-layout-refinement-2026-10-25/README.md), [QR](EVIDENCIAS/0304/qr-modal-refinamento-2026-10-25/README.md).

### Checkpoint 2026-10-26 — navegação de recuperação e convite

Restaurante HEAD local `7006f20` (branch `codex/campaign-0304-visual-consolidated`), sem publicação. Login, recuperação, MFA recovery e convite foram organizados como views exclusivas. `npm test` PASS; CDP registrou 184 estados/40 capturas, sem exceções, sem overflow e sem POST. Sessão anônima produziu apenas os 401 esperados. E2E autenticado permanece BLOCKED; G14 FAIL; campanha 0304 PARTIAL/aberta, sem início de 0305. Veja [registro](REGISTROS/0304.md), [gates](EVIDENCIAS/0304/gates.md) e [evidências](EVIDENCIAS/0304/recuperacao-convite-2026-10-26/README.md).

## 0304 — Parte L.1 (2026-10-27)

Backup oficial cifrado gerado e tecnicamente verificado; **BLOCKED** na custódia externa: envelope Downloads associado à chave 0138, diferente da chave 0154 usada. Restore do set atual pendente, nenhum banco criado/migration executada/E2E acessado. G14 FAIL, 0304 aberta, 0305 não iniciada. Ver [evidência L.1](EVIDENCIAS/0304/financeiro-parte-l1/README.md).

## 0304 — Parte L.2 (2026-10-27)

`rotamoto` atualizado até **0055** pelo runner oficial, exit 0; ledger/checksums/integridade/RLS/permissões/API/serviços e testes pertinentes PASS técnico. Aplicação sem backup autorizada expressamente pelo proprietário; sem ponto de restauração garantido. Nenhum banco/chave/backup criado, E2E intocado. Bloqueios anteriores de recuperação não impediram esta atualização por autorização posterior; custódia L.1 permanece fato histórico. G14 FAIL, 0304 aberta, 0305 não iniciada. Ver [L.2](EVIDENCIAS/0304/financeiro-parte-l2/README.md).

## 0304 — Parte M revisada (2026-10-27)

Relatórios recebeu correções de layout, espaçamento, scroll, disclosures, eixos, textos e estados da consulta financeira. Regressão dinâmica dos componentes passou; jornada autenticada continua BLOCKED por falta de sessão/credencial disponível. Sem aprovação visual inferida. PostgreSQL 0055 preservado por leitura de auditor, sem migrations/fixtures. G14 FAIL, 0304 aberta, 0305 não iniciada. Ver [matriz e evidências M](EVIDENCIAS/0304/relatorios-parte-m/README.md).

## 0304 — Parte O — 2026-10-28

Distinção entre owner empresarial e administrador global esclarecida; provável lacuna do backfill 0052 documentada, sem alegar confirmação da linha real, pois `rotamoto_auditor` não tem SELECT tenant em RBAC. Implementado reparo explícito owner-only, tenant-scoped, MFA/CSRF/auditado para os dois grants financeiros ausentes e descrições/agrupamento na delegação de perfis. Testes backend/UI e E2E sintético com rollback PASS; Chromium/CDP sem resultado observável e conta real BLOCKED. Restaurante commits locais `427be6461cca35d0c092f467af48021083d96628`, `88ce785295d8813c47d193cd6537a5a40c3b473f` e `38ffa32b5836743db43546f0fd9f7f6f8d2c3704` (HEAD final), sem push. G14 FAIL, campanha aberta, backlog desde 0257 preservado, 0305 não iniciada. [Parte O](EVIDENCIAS/0304/rbac-parte-o/README.md).

## Parte P — 2026-10-28

Conta da sessão E2E autenticada como owner empresarial e MFA satisfeito; grants financeiros ausentes no papel/sessão, sem alteração. Conta oficial permanece BLOCKED por falta de SELECT do auditor em RBAC tenant. Fundador global separado do bootstrap owner empresarial. Ajustados rótulos de vínculo Motoboy e avisos financeiros duplicados; testes automatizados pertinentes PASS. QA visual autenticado BLOCKED. Nenhuma escrita/migration no oficial. G14 FAIL; 0304 aberta; backlog 0257 preservado; 0305 não iniciada. [Parte P](EVIDENCIAS/0304/bootstrap-parte-p/README.md).


## Atualização operacional 0304 — 2026-11-02

Reset executado em `rotamoto` e `rotamoto_e2e`, ambos com zero dados de aplicação e schema 0067; detalhes e limites em [registro 0304](REGISTROS/0304.md). Bootstrap publicado em 8083. Readiness oficial/E2E permanece 200. Status E2E `unavailable` por incompatibilidade entre o guard SQL (`rotamoto_app`) e o papel de runtime restrito (`rotamoto_e2e_app`); segurança preservada, sem bypass. Campanha não está em PASS; G14 FAIL; 0305 não iniciada.
