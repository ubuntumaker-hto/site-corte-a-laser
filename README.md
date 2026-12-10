# Modelos Corte a Laser — UbuntuMaker

Catálogo central de geradores, modelos e ferramentas para corte e gravação a laser do laboratório UbuntuMaker.

Versão configurada para produção: **0.1.0**.

## Identidade visual

A página utiliza a identidade visual do UbuntuMaker.

Paleta principal:

- amarelo: `#FCC52D`
- laranja: `#E17D01`
- verde oliva: `#8A880D`
- vinho: `#531C33`

O logotipo é utilizado no cabeçalho e no rodapé.

## Organização

Este repositório funciona como catálogo central.

Os geradores e ferramentas podem permanecer em repositórios ou serviços independentes. O catálogo apenas disponibiliza o acesso aos recursos em uma interface única.

## Geradores

Recursos atualmente disponíveis:

- Chaveiro com nome  
  `https://ubuntumaker-hto.github.io/keychain-generator/`

- Chaveiro e card com emoji  
  `https://ubuntumaker-hto.github.io/keychain-emoji-generator/`

- Chaveiro e card de futebol  
  `https://ubuntumaker-hto.github.io/chaveiros-futebol/`

- Chaveiro e card de personagens  
  `https://ubuntumaker-hto.github.io/keychain-personagens/`

- Caixa paramétrica  
  `https://boxes.hackerspace-bamberg.de/?language=pt_BR`

## Ferramentas

### Agregador de SVGs

Organiza vários arquivos SVG automaticamente em pranchas para corte.

`https://ubuntumaker-hto.github.io/agregador-svgs/`

### Calibrador Laser VS6040

Gera padrões de calibração de potência e velocidade para a cortadora laser VISUTEC VS6040.

`https://ubuntumaker-hto.github.io/calibracao-laser-vs6040/`

### Enviar SVGs para Corte

Formulário utilizado pelos estudantes para enviar um ou vários arquivos SVG.

`https://app.youform.com/forms/28mehdka`

Os arquivos são encaminhados automaticamente para a pasta do Google Drive selecionada pela equipe.

O aluno não precisa possuir ou utilizar uma conta Google.

### Configurar Destino dos SVGs

Ferramenta administrativa utilizada para selecionar a pasta do Google Drive que receberá os próximos arquivos enviados.

O acesso é protegido por autenticação Google e lista de contas autorizadas.

## Modelos externos

- Cuttle — modelos gratuitos  
  `https://cuttle.xyz/templates/free`

- Cuttle — projetos da comunidade  
  `https://cuttle.xyz/templates/projects-from-the-community`

## Fluxo de envio de SVGs

```text
Aluno
  ↓
Youform
  ↓
Webhook
  ↓
Google Apps Script
  ↓
Pasta ativa do Google Drive
```

## Estatísticas de visitas e consentimento

Consulte a [documentação central de monitoramento](https://github.com/ubuntumaker-hto/ubuntumaker-hto.github.io/blob/main/docs/MONITORAMENTO.md) para ver o inventário, o painel Data Studio e as pendências administrativas.

O catálogo usa o mesmo mecanismo de consentimento do portal principal, em `analytics.js`, com Google Consent Mode básico e a propriedade `G-M36REG812P`. O aviso oferece **Aceitar** e **Recusar**. A preferência fica no navegador e pode ser alterada em **Preferências de cookies**, no rodapé. Recusar depois de aceitar bloqueia os eventos futuros e remove apenas os cookies de estatísticas deste catálogo. A escolha e o prefixo de cookies são próprios do catálogo, inclusive quando ele compartilha o domínio com o portal principal.

A versão 0.1.0 usa `environment: "production"` no `index.html`. A tag só é carregada após consentimento e apenas em `https://ubuntumaker-hto.github.io/site-corte-a-laser/` ou no `index.html` dessa mesma pasta, sem parâmetros de consulta. As duas URLs são registradas com o mesmo endereço canônico e com o título do catálogo. Prévias, ambientes locais e outras rotas ficam fora da coleta. O modo `environment: "test"` desativa a coleta inclusive nas URLs oficiais.

O módulo envia manualmente uma visualização por ativação na página. O código desativa os sinais do Google e a personalização de anúncios.

A configuração efetiva da Medição otimizada ainda precisa ser conferida no fluxo web do GA4. A configuração esperada mantém a Medição otimizada, os sinais do Google, a personalização de anúncios, a coleta de dados fornecidos pelo usuário e as integrações publicitárias desativados.

### Testes locais

Na raiz do repositório, execute `python3 -m http.server 3100 --bind 127.0.0.1` e abra <http://127.0.0.1:3100/>. No ambiente UbuntuMaker, também é possível usar `/workspace/UbuntuMaker-setup/serve site-corte-a-laser 3100` e executar `python3 -B /workspace/UbuntuMaker-setup/smoke.py site-corte-a-laser`. O aviso funciona no teste local sem carregar a tag. Para testar a coleta em automação, intercepte a origem oficial e substitua a tag e os endpoints do Google por respostas locais, servindo o HTML da versão candidata apenas na origem interceptada.
