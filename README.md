# Histórico de trabalho — Projetos RotaMoto

Este diretório mantém memória estruturada, local e fora dos repositórios dos aplicativos RotaMoto. Registra solicitações relevantes, contexto, análise, ações, verificações, decisões, pendências e o estado conhecido ao final de cada interação. Git e o conteúdo atual dos repositórios continuam sendo a fonte de verdade do código.

## Arquivos

- `INDICE.md`: índice cronológico dos registros, com número, data, projeto, tipo, assunto, resultado e caminho.
- `ESTADO_ATUAL.md`: retrato verificável dos dois projetos e da infraestrutura conhecida. Deve ser revisto quando o estado mudar.
- `DECISOES.md`: decisões técnicas e arquiteturais duráveis. Decisões substituídas permanecem no arquivo marcadas como `SUPERADA`.
- `PENDENCIAS.md`: itens ainda por fazer, organizados por prioridade; itens resolvidos são marcados como concluídos e vinculados ao registro que os resolveu.
- `REGISTROS/NNNN.md`: relato imutável de cada interação relevante. Nunca editar um registro anterior para representar uma nova interação; criar sempre o próximo número livre.
- `POLITICA_GIT_CAMPANHAS.md`: inventário, preservação, commits e publicação obrigatória do histórico nas campanhas futuras.

## Trabalho vigente

- Atualização 0318 (2026-11-28): [registro](REGISTROS/0318.md) e [resumo](RESUMOS/0318.md). Correções cross-app publicadas nas `main` oficiais; suítes dos dois apps e três E2E PostgreSQL passaram. SHAs dos aplicativos conferidos no GitHub. Histórico desta campanha em publicação.

- Atualização 0317 (2026-11-28): [registro](REGISTROS/0317.md) e [resumo](RESUMOS/0317.md). PostgreSQL reiniciado após preflight sem sessões/transações externas e confirmado em 18.7. Primeiro E2E de administração passou; cadeia completa parou em fixture integrado fundador desatualizado quanto à identidade e latch. Não houve alteração persistente de dados ou código.

- Diagnóstico 0316 (2026-11-28): [registro](REGISTROS/0316.md) e [resumo](RESUMOS/0316.md). Causa encontrada: PostgreSQL ativo 18.6 após upgrade do pacote e dos módulos para 18.7; `plpgsql.so` 18.7 depende de símbolo ausente no processo 18.6. Não houve alteração/reinício de serviço. Reinício controlado e repetição do E2E permanecem pendentes.

- Campanha 0315 (2026-11-28): [registro](REGISTROS/0315.md) e [resumo](RESUMOS/0315.md). Divergência do checksum 0072 reconciliada restaurando o SQL já aplicado e separando o grant E2E na 0073. Ambas aplicadas em `rotamoto` e `rotamoto_e2e`; status das bases e privilégios conferidos. Suíte Restaurante e contrato cross-app passaram. E2E PostgreSQL permanece PARTIAL por incompatibilidade binária local ao carregar `plpgsql.so`. Restaurante `d2017fe` publicado e SHA remoto confirmado.

- Campanha 0314 (2026-11-27): [registro](REGISTROS/0314.md) e [resumo](RESUMOS/0314.md). Branches auxiliares consolidadas nas `main`; SMTP externo E2E autorizado por decisão DEC-0125, com opt-in privado, allowlist e rótulo E2E. Motoboy `dc72ea0` e Restaurante `abc148b` publicados e confirmados. Estado PARTIAL: migration 0072 não aplicada e browser CDP inconclusivo; nenhum e-mail real enviado.

- Campanha 0313 (2026-11-27): [registro](REGISTROS/0313.md), [resumo](RESUMOS/0313.md) e [inventário PNG](REGISTROS/0313-inventario-imagens.csv). Foram removidas 1.375 imagens da árvore atual; documentos textuais foram preservados. Commit `5f170818` publicado em `main`; os blobs antigos continuam nos commits anteriores.
- Atualização 0312 (2026-11-10), **limitação SMTP E2E superada pela 0314/DEC-0125**: [registro](REGISTROS/0312.md), [resumo](RESUMOS/0312.md), [evidências](EVIDENCIAS/0312/bootstrap-e2e-smtp-2026-11-10.md). A restrição histórica foi substituída por SMTP externo E2E opt-in e allowlist; ver [Registro 0314](REGISTROS/0314.md).
- Atualização 0311 (2026-11-10): [registro](REGISTROS/0311.md), [resumo](RESUMOS/0311.md), [evidências](EVIDENCIAS/0311/bootstrap-wizard-command-2026-11-10.md). Restaurado o assistente E2E de oito etapas; comando local abreviado com `npm --silent`, navegação e cópia confirmadas em CDP.
- Atualização 0310 (2026-11-10): [registro](REGISTROS/0310.md), [resumo](RESUMOS/0310.md), [evidências](EVIDENCIAS/0310/bootstrap-cache-key-2026-11-10.md). Corrigida a referência cacheada do JavaScript do Bootstrap e o manifesto; HTML servido em 8083 e cópia E2E confirmados por Chromium/CDP.
- Atualização 0309 (2026-11-10): [registro](REGISTROS/0309.md), [resumo](RESUMOS/0309.md), [evidências](EVIDENCIAS/0309/bootstrap-e2e-copy-2026-11-10.md). Página 8083 identificou `rotamoto_e2e` e agora copia o comando E2E próprio; CLI, guards, status HTTP e browser CDP passaram. Nenhuma autorização ou dado de bootstrap foi emitido.
- Atualização 0308 (2026-11-10): [registro](REGISTROS/0308.md), [resumo](RESUMOS/0308.md), [evidências](EVIDENCIAS/0308/reset-bancos-bootstrap-2026-11-10.md). Os bancos `rotamoto` e `rotamoto_e2e` foram limpos mantendo estrutura/migrations/RBAC e prontos para bootstrap inicial; APIs e latches verificados `ready`.
- Atualização 0307 (2026-11-09): [registro](REGISTROS/0307.md), [resumo](RESUMOS/0307.md), [evidências](EVIDENCIAS/0307/recuperacao-api-auditoria-2026-11-09.md). As APIs oficial/E2E voltaram e readiness passou nas quatro frentes. Runtime privado e chaves novas foram gerados dentro do repositório Restaurante em `.rotamoto-private/` (ignorado pelo Git); SMTP/marketplace não foram provisionados, QRs E2E antigos foram invalidados pela rotação, e auditoria autenticada/mapas reais permanecem PARTIAL.
- Diagnóstico inicial 0306 (2026-11-09), resolvido em runtime pelo 0307: [registro](REGISTROS/0306.md), [resumo](RESUMOS/0306.md), [evidências](EVIDENCIAS/0306/rotas-e-servicos-2026-11-09.md). Corrigiu upstream do Restaurante E2E 8788→8787 e documentou os arquivos privados ausentes antes da recuperação local.
- Auditoria geral 0305, solicitada em 2026-11-09: [registro](REGISTROS/0305.md), [resumo](RESUMOS/0305.md) e [evidências](EVIDENCIAS/0305/auditoria-2026-11-09.md). Estado PARTIAL; `npm test` completo, contrato compartilhado e paridade read-only oficial/E2E passaram. Sessão/browser autenticado, bootstrap operacional, tiles/GPS/rotas por ruas e Android físico continuam pendentes. Nenhum patch de app foi confirmado como necessário; banco oficial sem escrita.
- Campanha 0304 segue aberta e sem mudança nos gates anteriores: [registro cumulativo](REGISTROS/0304.md), [adendo desktop](REGISTROS/0304-ADENDO-DESKTOP.md), [resumo](RESUMOS/0304.md) e [gates/evidências](EVIDENCIAS/0304/). G14 continua FAIL conforme aprovação visual pendente.
- A auditoria 0305 não altera nem encerra pendências históricas de 0304 e campanhas anteriores.

## Histórico, estado, decisões e pendências

O registro é a narrativa de uma interação específica. O estado atual é uma síntese do que se verificou mais recentemente e pode mudar. Decisões guardam escolhas duráveis e seus motivos, inclusive escolhas depois superadas. Pendências acompanham trabalho futuro e seu ciclo de vida. Nenhum desses documentos substitui o código, os dados ou o histórico Git.

## Quando registrar

Registre interações relacionadas a RotaMoto que possam afetar arquitetura, código, segurança, dados, sincronização, infraestrutura, testes, workflow ou decisões do projeto. Isso inclui análises, investigações, auditorias, planejamento e decisões sem alteração de código. Perguntas extremamente simples e sem impacto podem ficar sem registro. Não registre apenas o resultado: documente o problema, o pedido, a investigação, alternativas pertinentes, decisão, ações, verificações e o que falta.

## Formato dos registros

Cada registro deve usar o modelo completo abaixo (adapte apenas títulos específicos quando a configuração inicial pedir outro formato):

1. Título `# Registro NNNN — Título`.
2. Metadados: data, projeto, tipo, assunto, branch, commit inicial, commit final e status.
3. Solicitação do usuário, preservando o significado e, quando possível, o texto integral.
4. Contexto relevante e análise realizada.
5. Ações realizadas e arquivos consultados.
6. Arquivos alterados, com caminho, mudança e motivo; se nenhum, declarar isso explicitamente.
7. Testes com comando, ambiente, resultado e falhas/correções; não basta dizer “passou”.
8. Commits (hash, mensagem e finalidade) e push; declarar explicitamente quando não houve.
9. Decisões, pendências, riscos, próximo passo e estado após a interação.

Tipos sugeridos: ANÁLISE, IMPLEMENTAÇÃO, CORREÇÃO, AUDITORIA, TESTE, CONFIGURAÇÃO, ARQUITETURA, DECISÃO, INVESTIGAÇÃO, DOCUMENTAÇÃO e OUTRO. O índice pode incluir tipos adicionais necessários.

## Fluxo para recuperar e continuar o trabalho

Antes de uma nova tarefa RotaMoto, consulte este README e o índice; leia os registros relacionados e, quando pertinentes, `ESTADO_ATUAL.md`, `DECISOES.md` e `PENDENCIAS.md`. Confira o repositório atual quando fatos de código ou Git forem necessários: um registro antigo não prevalece sobre o estado real. Determine o próximo número inspecionando os arquivos existentes em `REGISTROS/`; não reutilize números. Ao concluir uma tarefa relevante, crie o registro, atualize o índice e atualize estado, decisões e pendências se aplicável. Faça uma verificação de consistência antes de responder. Mantenha a resposta normal ao usuário e informe brevemente `Histórico atualizado: Registro NNNN.`

Registre branch, estado Git inicial/final, commits e push sempre que a interação envolver Git. Registre comandos e somente saídas relevantes para reproduzir conclusões. Em testes de browser, inclua navegador/mecanismo, URL, fluxo, evidências e erros relevantes, quando aplicável. Em correções, inclua sintoma, causa raiz, correção, arquivos e verificações. Em arquitetura, inclua problema, contexto, alternativas, decisão, justificativa, impactos, consequências e questões pendentes.

## Segurança

Nunca grave senhas, tokens, API keys, secrets, cookies, credenciais, certificados privados ou dados pessoais desnecessários. Substitua qualquer informação sensível por `[REDACTED]`. Mantenha o histórico local e fora dos repositórios dos aplicativos. Não crie commits apenas para atualizar este histórico.

Campanhas também devem seguir `POLITICA_GIT_CAMPANHAS.md`: publicar somente o histórico, integrar sem sobrescrita, verificar o SHA remoto e confirmar os registros na branch padrão antes de declarar publicação concluída.
