# Qualidade e validação dos repositórios

[Voltar ao catálogo](../README.md) · [Engenharia de software](README.md)

## Diagnóstico de 18/12/2026

Foram consultados 46 repositórios públicos da conta domgaga79, excluindo três repositórios de estudos tutoriais e seis repositórios temporariamente privados. A presença de arquivos de workflow não prova que os testes cobrem todas as funcionalidades ou estão passando no commit atual.

- 46 READMEs encontrados.
- 8 repositórios com workflows versionados, incluindo a automação do perfil.
- 38 sem workflows localizados no diretório padrão.
- 10 arquivos de workflow no conjunto consultado.

### Evidências de execuções

| Projeto / automação | Última execução histórica localizada antes das correções | Evidência |
|---|---|---|
| Order Management API — testes | Sucesso (18/12) | [Run](https://github.com/domgaga79/order-management-api/actions/runs/33450043540) |
| FlowDesk — CI | Sucesso (10/09) | [Run](https://github.com/domgaga79/flowdesk/actions/runs/34429544803) |
| Order Management .NET — CI | Sucesso (21/09) | [Run](https://github.com/domgaga79/order-management-dotnet-angular/actions/runs/35611955655) |
| ChildCareTimeline — testes | Sucesso (23/11) | [Run](https://github.com/domgaga79/ChildCareTimeline/actions/runs/45255064417) |
| DevFlow — CI | Sucesso (16/09) | [Run](https://github.com/domgaga79/devflow-n8n/actions/runs/35146255374) |
| DevFlow — segurança | Sucesso (16/11) | [Run](https://github.com/domgaga79/devflow-n8n/actions/runs/43897110852) |
| DevFlow — CD | Falha (16/09); publicação de imagens a investigar | [Run](https://github.com/domgaga79/devflow-n8n/actions/runs/35146494095) |
| ASC — validação e pacote | Falha (04/12); lock truncado restaurado e diretórios Laravel adicionados em 18/12 | [Actions](https://github.com/domgaga79/asc-gestao-imobiliaria/actions) |
| SAC — validação e pacote | Falha (04/12); diretórios Laravel adicionados em 18/12 | [Actions](https://github.com/domgaga79/sac-gestao-imobiliaria/actions) |
| Perfil — geração de dados | Sucesso (18/12); não é teste da aplicação | [Run](https://github.com/domgaga79/domgaga79/actions/runs/50350399367) |

### Correções executadas em 18/12

- ASC: [restauração do lock e diretórios de execução](https://github.com/domgaga79/asc-gestao-imobiliaria/commit/88029115fb67465fa3efe0ed34c58f82668b0a66). O lock restaurado tem 74 pacotes, hash de dependências e prefixo idênticos ao arquivo parcial anterior.
- SAC: [diretórios de execução preservados](https://github.com/domgaga79/sac-gestao-imobiliaria/commit/9141defcb66c319ad397d6bbe9fbd875abb710e4).
- Novas execuções confirmaram sucesso na instalação de dependências, mas os testes HTTP falharam ao localizar um campo cujo HTML ganhou um atributo `id` antes de `name`: [ASC](https://github.com/domgaga79/asc-gestao-imobiliaria/actions/runs/50425118648) e [SAC](https://github.com/domgaga79/sac-gestao-imobiliaria/actions/runs/50425123677).
- A busca do campo foi corrigida preservando a verificação da seleção e os demais asserts: [ASC](https://github.com/domgaga79/asc-gestao-imobiliaria/commit/e4f1d46d38e782145d277161ab41239ff280dad3) e [SAC](https://github.com/domgaga79/sac-gestao-imobiliaria/commit/f2bce08df69f2c16a4e448d2a32e049d10e5c410). A aprovação completa dos pipelines deve ser confirmada nas novas execuções.
- Na execução seguinte do ASC, os testes avançaram pela verificação de distribuição de leads e encontraram HTTP 500 ao abrir a lista de captações (`/painel/prospects`): [run 50425274811](https://github.com/domgaga79/asc-gestao-imobiliaria/actions/runs/50425274811). Essa regressão de aplicação ainda precisa de diagnóstico. O [novo run do SAC](https://github.com/domgaga79/sac-gestao-imobiliaria/actions/runs/50425277148) encontrou um teste desatualizado no cadastro de membros.

### Continuação das correções
- ASC: [corrigida a expressão Blade dos filtros de situação](https://github.com/domgaga79/asc-gestao-imobiliaria/commit/f40bc2b6c3e8f72a1248345cbaadeb8cefe73681), uma causa identificada para o erro HTTP 500 na listagem.
- SAC: [adaptado o teste ao fluxo de convite e redefinição de senha](https://github.com/domgaga79/sac-gestao-imobiliaria/commit/ff81628fd8f54a45ce4196dc441cab110d8fcb62). Mailer isolado, token gerado apenas no banco de teste e redefinição exercitada via HTTP; envio real de e-mail não faz parte da verificação. As demais verificações de permissões e isolamento foram preservadas.
- ASC: [pipeline completo aprovado](https://github.com/domgaga79/asc-gestao-imobiliaria/actions/runs/50426102839), incluindo testes e pacote cPanel.
- SAC: os testes de convite e redefinição avançaram até o rodízio. [Correção da hidratação do corretor](https://github.com/domgaga79/sac-gestao-imobiliaria/commit/5b96d3120e43e11e0b1449616240f2beb1e73d7b) preserva a chave primária e o escopo do tenant. O [run seguinte](https://github.com/domgaga79/sac-gestao-imobiliaria/actions/runs/50426313890) avançou até o upload de anexos; [correção da variável de tenant na transação](https://github.com/domgaga79/sac-gestao-imobiliaria/commit/e9df901672923b82fbcbe1e46fa9a564abd6448a) enviada, aguardando validação.

- SAC: o [run após a correção de anexos](https://github.com/domgaga79/sac-gestao-imobiliaria/actions/runs/50426438176) avançou até o teste de isolamento entre empresas, onde uma empresa recém-criada sem cursor de rodízio retornava HTTP 500. [Inicialização idempotente por tenant e teste de primeiro lead](https://github.com/domgaga79/sac-gestao-imobiliaria/commit/678ee5ffb041efc185fad363bae469b5f721900a) adicionados, preservando a exigência de rejeitar referências cruzadas. Aprovação integral ainda pendente.

### Validação de sintaxe nos nove sistemas importados

Foram adicionados workflows `php-lint.yml` com PHP 8.4, permissões de leitura e sem deploy ou acesso ao banco, além de badges nos respectivos READMEs.

| Projeto | Acompanhar execução |
|---|---|
| academia-express | [PHP lint](https://github.com/domgaga79/academia-express/actions/workflows/php-lint.yml) |
| salonaria | [PHP lint](https://github.com/domgaga79/salonaria/actions/workflows/php-lint.yml) |
| lavajato-express | [PHP lint](https://github.com/domgaga79/lavajato-express/actions/workflows/php-lint.yml) |
| distribuidora | [PHP lint](https://github.com/domgaga79/distribuidora/actions/workflows/php-lint.yml) |
| veterinaria-express | [PHP lint](https://github.com/domgaga79/veterinaria-express/actions/workflows/php-lint.yml) |
| celularia | [PHP lint](https://github.com/domgaga79/celularia/actions/workflows/php-lint.yml) |
| dry-cleaning | [PHP lint](https://github.com/domgaga79/dry-cleaning/actions/workflows/php-lint.yml) |
| turismo-express | [PHP lint](https://github.com/domgaga79/turismo-express/actions/workflows/php-lint.yml) |
| coletaria | [PHP lint](https://github.com/domgaga79/coletaria/actions/workflows/php-lint.yml) |

Resultado observado: os nove workflows de lint passaram nas primeiras execuções após a publicação. Isso não equivale a um teste de instalação.

Com essa expansão, 17 dos 46 repositórios analisados possuem workflows (19 arquivos no total). As contagens iniciais acima são o retrato anterior às correções. Lint verifica sintaxe, não homologação funcional.


### Segunda expansão do CI

- SAC: [execução](https://github.com/domgaga79/sac-gestao-imobiliaria/actions/runs/50426591947) confirmou o fluxo HTTP e isolamento multi-tenant, mas encontrou HTTP 429 ao iniciar a suíte Legaliza. [Ajuste dos testes](https://github.com/domgaga79/sac-gestao-imobiliaria/commit/a34471a94386ab7a4a6ab52c7f47d476cd577d90) respeita a janela de login e usa o fluxo de convite para o operador Legaliza, sem desativar o limite de tentativas. [Nova execução integralmente aprovada](https://github.com/domgaga79/sac-gestao-imobiliaria/actions/runs/50426965899): instalação Composer, smoke HTTP e Legaliza em MariaDB, empacotamento cPanel e publicação do artefato de CI.
- Seis novos workflows de lint PHP 8.4 foram adicionados com badges e sem deploy. Resultados iniciais:

| Projeto | Execução |
|---|---|
| rango | [Aprovado](https://github.com/domgaga79/rango/actions/runs/50427014615) |
| barra163 | [Aprovado](https://github.com/domgaga79/barra163/actions/runs/50427018046) |
| mecanica | [Aprovado](https://github.com/domgaga79/mecanica/actions/runs/50427019672) |
| comandaria | [Aprovado](https://github.com/domgaga79/comandaria/actions/runs/50427024993) |
| escondidinho-amargosa | [Aprovado](https://github.com/domgaga79/escondidinho-amargosa/actions/runs/50427030510) |
| bacuridigital-site | [Aprovado](https://github.com/domgaga79/bacuridigital-site/actions/runs/50427028704) |

- Rede Express: novo [workflow de qualidade](https://github.com/domgaga79/rede-express/actions/workflows/quality.yml) com lint e cinco testes isolados (cálculo, segurança de sessão/login, validação histórica, listagens e qualidade cadastral). [Primeira execução aprovada](https://github.com/domgaga79/rede-express/actions/runs/50427081987). Não utiliza banco nem credenciais de produção.

- Agenda: [workflow PHPUnit](https://github.com/domgaga79/agenda-app/actions/workflows/tests.yml) com dependências do lock, SQLite em memória e ambiente de teste; [primeira execução](https://github.com/domgaga79/agenda-app/actions/runs/50427187908) iniciada, aprovação pendente.

Com a segunda expansão, **25 de 46 repositórios** possuem workflows versionados (27 arquivos no total). As contagens anteriores são históricas, e não indicam homologação funcional completa.

## Inventário de documentação e automação

| Repositório | README | Workflows localizados |
|---|---|---|
| [academia-express](https://github.com/domgaga79/academia-express) | Sim | [php-lint.yml](https://github.com/domgaga79/academia-express/blob/main/.github/workflows/php-lint.yml) |
| [agenda-app](https://github.com/domgaga79/agenda-app) | Sim | [tests.yml](https://github.com/domgaga79/agenda-app/blob/main/.github/workflows/tests.yml) |
| [agrosonar](https://github.com/domgaga79/agrosonar) | Sim | Não localizado |
| [asc-gestao-imobiliaria](https://github.com/domgaga79/asc-gestao-imobiliaria) | Sim | [ci.yml](https://github.com/domgaga79/asc-gestao-imobiliaria/blob/main/.github/workflows/ci.yml) |
| [bacuri-labs](https://github.com/domgaga79/bacuri-labs) | Sim | Não localizado |
| [bacuri-sistemas](https://github.com/domgaga79/bacuri-sistemas) | Sim | Não localizado |
| [bacuri-sites](https://github.com/domgaga79/bacuri-sites) | Sim | Não localizado |
| [bacuridigital-site](https://github.com/domgaga79/bacuridigital-site) | Sim | [php-lint.yml](https://github.com/domgaga79/bacuridigital-site/blob/main/.github/workflows/php-lint.yml) |
| [barbearia-do-juju](https://github.com/domgaga79/barbearia-do-juju) | Sim | Não localizado |
| [barbearia-do-pinguim](https://github.com/domgaga79/barbearia-do-pinguim) | Sim | Não localizado |
| [barra163](https://github.com/domgaga79/barra163) | Sim | [php-lint.yml](https://github.com/domgaga79/barra163/blob/main/.github/workflows/php-lint.yml) |
| [bellas-dental](https://github.com/domgaga79/bellas-dental) | Sim | Não localizado |
| [bolsogame](https://github.com/domgaga79/bolsogame) | Sim | Não localizado |
| [celularia](https://github.com/domgaga79/celularia) | Sim | [php-lint.yml](https://github.com/domgaga79/celularia/blob/main/.github/workflows/php-lint.yml) |
| [chaves-fight](https://github.com/domgaga79/chaves-fight) | Sim | Não localizado |
| [ChildCareTimeline](https://github.com/domgaga79/ChildCareTimeline) | Sim | [testes.yml](https://github.com/domgaga79/ChildCareTimeline/blob/main/.github/workflows/testes.yml) |
| [clara-trancista](https://github.com/domgaga79/clara-trancista) | Sim | Não localizado |
| [coletaria](https://github.com/domgaga79/coletaria) | Sim | [php-lint.yml](https://github.com/domgaga79/coletaria/blob/main/.github/workflows/php-lint.yml) |
| [comandaria](https://github.com/domgaga79/comandaria) | Sim | [php-lint.yml](https://github.com/domgaga79/comandaria/blob/main/.github/workflows/php-lint.yml) |
| [condominaria](https://github.com/domgaga79/condominaria) | Sim | Não localizado |
| [devflow-n8n](https://github.com/domgaga79/devflow-n8n) | Sim | [cd.yml](https://github.com/domgaga79/devflow-n8n/blob/main/.github/workflows/cd.yml), [ci.yml](https://github.com/domgaga79/devflow-n8n/blob/main/.github/workflows/ci.yml), [security.yml](https://github.com/domgaga79/devflow-n8n/blob/main/.github/workflows/security.yml) |
| [distribuidora](https://github.com/domgaga79/distribuidora) | Sim | [php-lint.yml](https://github.com/domgaga79/distribuidora/blob/main/.github/workflows/php-lint.yml) |
| [domgaga79](https://github.com/domgaga79/domgaga79) | Sim | [cobrinha.yml](https://github.com/domgaga79/domgaga79/blob/main/.github/workflows/cobrinha.yml) |
| [dry-cleaning](https://github.com/domgaga79/dry-cleaning) | Sim | [php-lint.yml](https://github.com/domgaga79/dry-cleaning/blob/main/.github/workflows/php-lint.yml) |
| [escondidinho-amargosa](https://github.com/domgaga79/escondidinho-amargosa) | Sim | [php-lint.yml](https://github.com/domgaga79/escondidinho-amargosa/blob/main/.github/workflows/php-lint.yml) |
| [flowdesk](https://github.com/domgaga79/flowdesk) | Sim | [ci.yml](https://github.com/domgaga79/flowdesk/blob/main/.github/workflows/ci.yml) |
| [infantil](https://github.com/domgaga79/infantil) | Sim | Não localizado |
| [lavajato-express](https://github.com/domgaga79/lavajato-express) | Sim | [php-lint.yml](https://github.com/domgaga79/lavajato-express/blob/main/.github/workflows/php-lint.yml) |
| [mecanica](https://github.com/domgaga79/mecanica) | Sim | [php-lint.yml](https://github.com/domgaga79/mecanica/blob/main/.github/workflows/php-lint.yml) |
| [missflorida](https://github.com/domgaga79/missflorida) | Sim | Não localizado |
| [nestJS-backend](https://github.com/domgaga79/nestJS-backend) | Sim | Não localizado |
| [odonto-vitta](https://github.com/domgaga79/odonto-vitta) | Sim | Não localizado |
| [order-management-api](https://github.com/domgaga79/order-management-api) | Sim | [tests.yml](https://github.com/domgaga79/order-management-api/blob/main/.github/workflows/tests.yml) |
| [order-management-dotnet-angular](https://github.com/domgaga79/order-management-dotnet-angular) | Sim | [ci.yml](https://github.com/domgaga79/order-management-dotnet-angular/blob/main/.github/workflows/ci.yml) |
| [pdv-offline](https://github.com/domgaga79/pdv-offline) | Sim | Não localizado |
| [pextour](https://github.com/domgaga79/pextour) | Sim | Não localizado |
| [python-raspagem-de-dados](https://github.com/domgaga79/python-raspagem-de-dados) | Sim | Não localizado |
| [rango](https://github.com/domgaga79/rango) | Sim | [php-lint.yml](https://github.com/domgaga79/rango/blob/main/.github/workflows/php-lint.yml) |
| [rede-express](https://github.com/domgaga79/rede-express) | Sim | [quality.yml](https://github.com/domgaga79/rede-express/blob/main/.github/workflows/quality.yml) |
| [redeecia-legado](https://github.com/domgaga79/redeecia-legado) | Sim | Não localizado |
| [sac-gestao-imobiliaria](https://github.com/domgaga79/sac-gestao-imobiliaria) | Sim | [ci.yml](https://github.com/domgaga79/sac-gestao-imobiliaria/blob/main/.github/workflows/ci.yml) |
| [salonaria](https://github.com/domgaga79/salonaria) | Sim | [php-lint.yml](https://github.com/domgaga79/salonaria/blob/main/.github/workflows/php-lint.yml) |
| [seu-novo-endereco-no-pontal](https://github.com/domgaga79/seu-novo-endereco-no-pontal) | Sim | Não localizado |
| [turismo-express](https://github.com/domgaga79/turismo-express) | Sim | [php-lint.yml](https://github.com/domgaga79/turismo-express/blob/main/.github/workflows/php-lint.yml) |
| [veterinaria-express](https://github.com/domgaga79/veterinaria-express) | Sim | [php-lint.yml](https://github.com/domgaga79/veterinaria-express/blob/main/.github/workflows/php-lint.yml) |
| [zagaia](https://github.com/domgaga79/zagaia) | Sim | Não localizado |

## Critérios para validar uma importação

- [ ] Clonar uma cópia limpa da revisão a validar, fora da produção.
- [ ] Verificar requisitos do runtime, dependências e arquivos obrigatórios.
- [ ] Revisar credenciais, arquivos de configuração, dados pessoais e logs sem publicar valores reais.
- [ ] Configurar banco isolado, somente com estrutura e dados fictícios.
- [ ] Executar verificações de sintaxe, build e testes existentes; registrar commit e resultados.
- [ ] Testar autenticação, permissões, operações principais e erros esperados.
- [ ] Documentar etapas de instalação, componentes ausentes e limitações.
- [ ] Revisar a licença e os ativos autorizados para publicação.
- [ ] Só depois considerar o sistema homologado; deploy em produção é uma etapa separada.

As importações parciais, páginas comerciais, temas e builds históricos não devem ser tratados como aplicações completas. Nenhuma validação de instalação em produção foi realizada neste diagnóstico.
