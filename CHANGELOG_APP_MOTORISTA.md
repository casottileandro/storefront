# Alterações do projeto de corridas

## Em desenvolvimento — 7 de dezembro de 2026

- O Storefront atual exigia APN 5.5, que mantinha Pushok 0.18 e JWT 3 bloqueados por avisos de segurança. O requisito de APN foi atualizado para 6.5 e o PHP para 8.4 nesta proposta em rascunho.
- O Fleetbase usará temporariamente esta branch durante a resolução e auditoria do `composer.lock`. Actions foram ativadas no fork para executar o CI. Instalação, testes completos e envio real de notificação Apple ainda precisam ser validados antes da publicação.
- O fork `storefront-api` criado antes corresponde a um repositório antigo e não participa dessa dependência; o fork correto é `storefront`.
