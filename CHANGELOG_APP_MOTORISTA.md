# Alterações do projeto de corridas

## Em desenvolvimento — 7 de dezembro de 2026

- O Storefront atual exigia APN 5.5, que mantinha Pushok 0.18 e JWT 3 bloqueados por avisos de segurança. O requisito de APN foi atualizado para 6.5 e o PHP para 8.4 nesta proposta em rascunho.
- O Fleetbase usará temporariamente esta branch durante a resolução e auditoria do `composer.lock`. Actions foram ativadas no fork para executar o CI. Instalação, testes completos e envio real de notificação Apple ainda precisam ser validados antes da publicação.
- O fork `storefront-api` criado antes corresponde a um repositório antigo e não participa dessa dependência; o fork correto é `storefront`.

## Verificação — 7 de dezembro de 2026

- A instalação no PHP 8.4, `composer audit`, lint e contrato Postman passaram. O CI PHP 47936968141 retornou falha na suíte de comércio: 13 testes falharam, principalmente por tabelas/colunas ausentes nas fixtures SQLite (`delivery_attempts`, `waypoints.order`) e por expectativas do fluxo QPay. A mudança deste PR alterou apenas as dependências e o CI; a suíte completa ainda exige investigação e correção antes de mesclar.
