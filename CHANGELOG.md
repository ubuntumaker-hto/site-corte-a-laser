# Histórico de alterações

## Não publicado

- Referencia o documento central de monitoramento no README e esclarece a configuração de produção e a pendência da Medição otimizada. Base `36964b9`. Alteração em `README.md` e `CHANGELOG.md`.

## v0.1.0 (preparada para produção)

- Integração do GA4 com Consent Mode básico, escolha persistente e revogação pelo rodapé. O catálogo usa uma preferência e um prefixo de cookies próprios. O modo de produção exige consentimento e uma das duas URLs oficiais do catálogo, sem parâmetros de consulta. Ambientes locais e experimentais continuam bloqueados.
- Primeira versão numerada do catálogo. Preparada a partir de `88b96e2` com a configuração de produção em `index.html` e atualização do `README.md`. O teste visual local foi aprovado.
- Base: `bee3851`, na branch local `ubuntumaker-teste`. O módulo `analytics.js` é adaptado do portal principal, com os controles em `index.html` e `style.css` e instruções no `README.md`.
- O teste básico do UbuntuMaker e a regressão em Playwright com Chromium passaram. Foram verificados sete filtros, 11 cartões, 11 destinos externos simulados, imagens, teclado e cinco larguras. A produção simulada validou as duas URLs oficiais, o bloqueio fora de produção e a revogação entre abas, sem envio de dados ao Google.
