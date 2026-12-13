# Alterações do projeto de corridas

## Em desenvolvimento — 7 de dezembro de 2026

- O Storefront atual exigia APN 5.5, que mantinha Pushok 0.18 e JWT 3 bloqueados por avisos de segurança. O requisito de APN foi atualizado para 6.5 e o PHP para 8.4 nesta proposta em rascunho.
- O Fleetbase usará temporariamente esta branch durante a resolução e auditoria do `composer.lock`. Actions foram ativadas no fork para executar o CI. Instalação, testes completos e envio real de notificação Apple ainda precisam ser validados antes da publicação.
- O fork `storefront-api` criado antes corresponde a um repositório antigo e não participa dessa dependência; o fork correto é `storefront`.

## Verificação — 7 de dezembro de 2026

- A instalação no PHP 8.4, `composer audit`, lint e contrato Postman passaram. O CI PHP 47936968141 retornou falha na suíte de comércio: 15 casos de teste falharam, principalmente por tabelas/colunas ausentes nas fixtures SQLite (`delivery_attempts`, `waypoints.order`) e por expectativas do fluxo QPay. A mudança deste PR alterou apenas as dependências e o CI; a suíte completa ainda exige investigação e correção antes de mesclar.

## Correções de fixtures — 8 de dezembro de 2026

- Ajustadas as fixtures SQLite de pedidos com a coluna `waypoints.order` e a relação/tabela `delivery_attempts` usada pelos recursos de pedido e pelo checkout. As suites PHP de revalidação estão em andamento; as três expectativas do QPay serão avaliadas pelos novos resultados.

- Após as correções, a execução PHP 47957206233 ficou com apenas 3 falhas de checkout QPay. A fixture desse checkout foi complementada com `delivery_attempts`; na execução 47957389690, a suíte de testes passou e avançou para a geração da cobertura, ainda em andamento.

## CI confirmado — 8 de dezembro de 2026

- O PHP CI 47957389690 concluiu com sucesso após alinhar as fixtures SQLite às relações atuais; testes e cobertura passaram. O contrato Postman também passou. O PR segue em rascunho até testar APNs com credenciais reais de ambiente de teste e fechar a integração entre aplicações.

## Correção do Countries — 13 de dezembro de 2026

- O Composer agora consulta explicitamente o fork `countries` corrigido; o primeiro CI (49060925294) detectou a ausência do repositório VCS, corrigida na revisão seguinte. A nova suíte PHP 49061122796 está em andamento; Ember e contrato Postman anteriores passaram.
