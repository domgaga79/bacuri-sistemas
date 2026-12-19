# Qualidade e validação dos repositórios

[Voltar ao catálogo](../README.md) · [Engenharia de software](README.md)

## Diagnóstico de 18/12/2026

Foram consultados 46 repositórios públicos da conta domgaga79, excluindo três repositórios de estudos tutoriais e seis repositórios temporariamente privados. A presença de arquivos de workflow não prova que os testes cobrem todas as funcionalidades ou estão passando no commit atual.

- 46 READMEs encontrados.
- 8 repositórios com workflows versionados, incluindo a automação do perfil.
- 38 sem workflows localizados no diretório padrão.
- 10 arquivos de workflow no conjunto consultado.

### Evidências de execuções

| Projeto / automação | Última situação verificada (histórico indicado quando aplicável) | Evidência |
|---|---|---|
| Order Management API — testes | Sucesso (18/12) | [Run](https://github.com/domgaga79/order-management-api/actions/runs/33450043540) |
| FlowDesk — CI | Sucesso (10/09) | [Run](https://github.com/domgaga79/flowdesk/actions/runs/34429544803) |
| Order Management .NET — CI | Sucesso (21/09) | [Run](https://github.com/domgaga79/order-management-dotnet-angular/actions/runs/35611955655) |
| ChildCareTimeline — testes | Sucesso (23/11) | [Run](https://github.com/domgaga79/ChildCareTimeline/actions/runs/45255064417) |
| DevFlow — CI | Sucesso (19/12); testes, builds e imagens Docker | [Run](https://github.com/domgaga79/devflow-n8n/actions/runs/50484443623) |
| DevFlow — segurança | Sucesso (16/11) | [Run](https://github.com/domgaga79/devflow-n8n/actions/runs/43897110852) |
| DevFlow — CD | Sucesso (19/12); imagens API e dashboard publicadas e manifestos verificados | [Run](https://github.com/domgaga79/devflow-n8n/actions/runs/50484632805) |
| ASC — validação e pacote | Sucesso (19/12); smoke tests, estrutura Laravel e integridade do ZIP verificados | [Run](https://github.com/domgaga79/asc-gestao-imobiliaria/actions/runs/50484441382) |
| SAC — validação e pacote | Sucesso (19/12); smoke tests, estrutura Laravel e integridade do ZIP verificados | [Run](https://github.com/domgaga79/sac-gestao-imobiliaria/actions/runs/50484445291) |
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

### Terceira expansão do CI

- **Agenda:** a [primeira execução](https://github.com/domgaga79/agenda-app/actions/runs/50427187908) encontrou um único erro: fixture de agendamento externo usava o criador de outra empresa, corretamente bloqueado pelo TenantIntegrity. [Correção da fixture](https://github.com/domgaga79/agenda-app/commit/cfffaa9ad0dfb81c07f41e91cb13626983956ac9), sem alterar o controle de acesso; [CI aprovado: 154 testes, 1.247 assertions](https://github.com/domgaga79/agenda-app/actions/runs/50427362056).
- **Condominaria:** [CI](https://github.com/domgaga79/condominaria/actions/runs/50427428095) aprovou instalação NPM, validação e geração Prisma, build API e build portal. ESLint encontrou 34 erros e 12 avisos; permanece obrigatório, sem ocultar as ocorrências. Não inclui smoke HTTP ou deploy.
- **AgroSonar:** [CI inicial](https://github.com/domgaga79/agrosonar/actions/runs/50427434151) instalou Flutter e dependências, mas testes não aguardavam restauração de sessão e um teste usava o antigo MyApp. [Correção dos testes](https://github.com/domgaga79/agrosonar/commit/7866e5e8950ab22bf98708c516872013913eaf3b) simula SharedPreferences e adiciona regressão da sessão persistente. [Nova execução](https://github.com/domgaga79/agrosonar/actions/runs/50427615887) pendente na consulta; nenhum teste consulta a API real no CI.
- **DevFlow CD:** revisão do workflow e etapas históricas confirma login GHCR aprovado e falha em Build and publish nas duas imagens. Logs expirados; não há causa comprovada. CI anterior compilava imagens sem publicação. Não foi reexecutado o CD nem alterado o repositório para evitar publicação automática.

| Novos workflows de sintaxe PHP | Primeira execução |
|---|---|
| barbearia-do-juju | [Aprovado](https://github.com/domgaga79/barbearia-do-juju/actions/runs/50427499702) |
| clara-trancista | [Aprovado](https://github.com/domgaga79/clara-trancista/actions/runs/50427506413) |
| missflorida | [Aprovado](https://github.com/domgaga79/missflorida/actions/runs/50427503306) |
| pextour | [Aprovado](https://github.com/domgaga79/pextour/actions/runs/50427502833) |
| bellas-dental | [Aprovado](https://github.com/domgaga79/bellas-dental/actions/runs/50427520727) |
| bacuri-labs | [Aprovado](https://github.com/domgaga79/bacuri-labs/actions/runs/50427513920) |
| redeecia-legado | [Aprovado](https://github.com/domgaga79/redeecia-legado/actions/runs/50427518436) |
| barbearia-do-pinguim | [Aprovado](https://github.com/domgaga79/barbearia-do-pinguim/actions/runs/50427515795) |

Com esta expansão, **35 de 46 repositórios** possuem workflows versionados (37 arquivos no total). A presença de CI não significa homologação integral.

### Quarta expansão do CI e conclusão dos ajustes

- **AgroSonar:** após corrigir os testes de interação e restauração da sessão, [CI aprovado](https://github.com/domgaga79/agrosonar/actions/runs/50427962118): 15 testes Flutter, build web release e análise estática sem ocorrências. API fictícia no build, sem deploy.
- **Condominaria:** [CI aprovado](https://github.com/domgaga79/condominaria/actions/runs/50428067979): build API e portal, Prisma validate/generate e ESLint com zero erros e 12 avisos. A tipagem foi ajustada sem desabilitar o lint; os avisos e testes funcionais continuam como próximos passos.
- **NestJS Backend:** [primeira execução](https://github.com/domgaga79/nestJS-backend/actions/runs/50427914205) encontrou testes antigos e dependências não simuladas. [Correção das suítes](https://github.com/domgaga79/nestJS-backend/commit/82afadcffbf5f51f448109bd7deddfe54dffed95) com mocks de serviços e Prisma, testes de estoque e pedidos. [CI aprovado](https://github.com/domgaga79/nestJS-backend/actions/runs/50428142138): 8 suítes, 9 testes, validação Prisma e build.

| Novos projetos automatizados | Escopo da verificação | Execução aprovada |
|---|---|---|
| bacuri-sites | Sintaxe de JavaScript externo e inline | [Run](https://github.com/domgaga79/bacuri-sites/actions/runs/50427878215) |
| bolsogame | Sintaxe de JavaScript externo e inline | [Run](https://github.com/domgaga79/bolsogame/actions/runs/50427879431) |
| chaves-fight | Sintaxe de JavaScript externo e inline | [Run](https://github.com/domgaga79/chaves-fight/actions/runs/50427874173) |
| odonto-vitta | Sintaxe de JavaScript externo e inline | [Run](https://github.com/domgaga79/odonto-vitta/actions/runs/50427888988) |
| pdv-offline | Sintaxe de JavaScript externo e inline | [Run](https://github.com/domgaga79/pdv-offline/actions/runs/50427894507) |
| seu-novo-endereco-no-pontal | Sintaxe de JavaScript externo e inline | [Run](https://github.com/domgaga79/seu-novo-endereco-no-pontal/actions/runs/50427886267) |
| zagaia | Sintaxe de JavaScript externo e inline | [Run](https://github.com/domgaga79/zagaia/actions/runs/50427902426) |
| infantil | Sintaxe PHP/TPL | [Run](https://github.com/domgaga79/infantil/actions/runs/50427906426) |
| python-raspagem-de-dados | Compilação sintática Python | [Run](https://github.com/domgaga79/python-raspagem-de-dados/actions/runs/50427904723) |
| bacuri-sistemas | Links Markdown locais | [Run](https://github.com/domgaga79/bacuri-sistemas/actions/runs/50427912520) |
| nestJS-backend | Build, Prisma e Jest | [Run](https://github.com/domgaga79/nestJS-backend/actions/runs/50428142138) |

**Resultado: 46 de 46 repositórios públicos analisados possuem workflows versionados (48 arquivos).** O conjunto inclui a automação do perfil, que não é teste de aplicação. Os dez novos workflows de verificação passaram na primeira execução, e o NestJS passou após ajustes. As verificações têm escopos distintos e não garantem homologação, segurança ou cobertura funcional integral. Seis repositórios privados e três tutoriais permanecem fora deste levantamento.

### Quinta expansão: instalação e validação SQL de nove sistemas comerciais

Os guias individuais foram revisados a partir da estrutura publicada, sem alterar código de aplicação, credenciais ou bancos em produção. Os manuais antigos de Celularia e Dry Cleaning foram atualizados para apontar ao schema efetivamente versionado e remover a orientação de usar contas padrão inexistentes.

| Sistema | Manual | Tabelas | Schema MariaDB |
|---|---|---:|---|
| Academia Express | [Manual](https://github.com/domgaga79/academia-express/blob/main/docs/INSTALACAO.md) | 20 | [Aprovado](https://github.com/domgaga79/academia-express/actions/runs/50429119231) |
| Salonaria Express | [Manual](https://github.com/domgaga79/salonaria/blob/main/docs/INSTALACAO.md) | 15 | [Aprovado](https://github.com/domgaga79/salonaria/actions/runs/50429112316) |
| Lavajato Express | [Manual](https://github.com/domgaga79/lavajato-express/blob/main/docs/INSTALACAO.md) | 12 | [Aprovado](https://github.com/domgaga79/lavajato-express/actions/runs/50429106183) |
| Distribuidora Express | [Manual](https://github.com/domgaga79/distribuidora/blob/main/docs/INSTALACAO.md) | 19 | [Aprovado](https://github.com/domgaga79/distribuidora/actions/runs/50429099631) |
| Veterinária Express | [Manual](https://github.com/domgaga79/veterinaria-express/blob/main/docs/INSTALACAO.md) | 15 | [Aprovado](https://github.com/domgaga79/veterinaria-express/actions/runs/50429105261) |
| Celularia Express | [Manual](https://github.com/domgaga79/celularia/blob/main/docs/INSTALACAO.md) | 19 | [Aprovado](https://github.com/domgaga79/celularia/actions/runs/50429123257) |
| Dry Cleaning Express | [Manual](https://github.com/domgaga79/dry-cleaning/blob/main/README_INSTALACAO.md) | 8 | [Aprovado](https://github.com/domgaga79/dry-cleaning/actions/runs/50429108661) |
| Turismo Express | [Manual](https://github.com/domgaga79/turismo-express/blob/main/docs/INSTALACAO.md) | 10 | [Aprovado](https://github.com/domgaga79/turismo-express/actions/runs/50429117016) |
| Coletaria Express | [Manual](https://github.com/domgaga79/coletaria/blob/main/docs/INSTALACAO.md) | 11 | [Aprovado](https://github.com/domgaga79/coletaria/actions/runs/50429113183) |

Os nove workflows **MariaDB 10.11** foram aprovados na primeira execução: 129 tabelas criadas no conjunto de bancos isolados, lista esperada conferida e zero contas iniciais. O workflow usa somente credenciais fictícias internas ao container. Não executa o código PHP contra o banco, autenticação real ou testes de negócio; esses passos ainda requerem homologação. Os workflows PHP existentes foram preservados.

**Total atualizado: 57 arquivos de workflow em 46 repositórios analisados.** A cobertura de presença de automação permanece em 100% desse conjunto; não corresponde a cobertura de testes de código.

## Sexta expansão — piloto de autenticação HTTP (19/12/2026)

- Academia Express: [teste funcional automatizado](https://github.com/domgaga79/academia-express/blob/main/tests/auth_smoke.py) em PHP 8.4 e MariaDB 10.11 descartável, com administrador ativo e inativo fictícios, senha aleatória e servidor HTTP restrito a loopback.
- [Primeira execução](https://github.com/domgaga79/academia-express/actions/runs/50481499609) falhou por conflito de nomes no cliente Python; [correção do script](https://github.com/domgaga79/academia-express/commit/82853bf79a4da65d2788cdac85c88e4c16fbe937), seguida de [execução aprovada](https://github.com/domgaga79/academia-express/actions/runs/50481604053).
- Verificados: redirecionamento sem autenticação, rejeição de POST sem CSRF com e sem sessão, senha incorreta, usuário inativo, login correto, renovação da sessão, dashboard e logout com acesso posterior negado.
- Removido o e-mail pré-preenchido no formulário de login. Alteração restrita ao código versionado, sem modificar contas, senhas ou servidores reais.
- Replicação para os outros oito sistemas, testes de autorização por perfil, módulos de negócio, HTTPS/Apache e implantação em produção continuam pendentes.

**Total atualizado: 58 arquivos de workflow em 46 repositórios analisados.** O sucesso do piloto não implica homologação completa.

## Sétima expansão — autenticação dos sistemas comerciais (19/12/2026)

O teste piloto foi replicado para os oito demais sistemas, com bancos descartáveis, administrador ativo/inativo fictício, senha aleatória e HTTP em loopback. As oito execuções de autenticação foram aprovadas.

| Projeto | Execução HTTP |
|---|---|
| salonaria | [Aprovado](https://github.com/domgaga79/salonaria/actions/runs/50482178673) |
| lavajato-express | [Aprovado](https://github.com/domgaga79/lavajato-express/actions/runs/50482181767) |
| distribuidora | [Aprovado](https://github.com/domgaga79/distribuidora/actions/runs/50482190195) |
| veterinaria-express | [Aprovado](https://github.com/domgaga79/veterinaria-express/actions/runs/50482178240) |
| celularia | [Aprovado](https://github.com/domgaga79/celularia/actions/runs/50482183862) |
| dry-cleaning | [Aprovado](https://github.com/domgaga79/dry-cleaning/actions/runs/50482174156) |
| turismo-express | [Aprovado](https://github.com/domgaga79/turismo-express/actions/runs/50482186350) |
| coletaria | [Aprovado](https://github.com/domgaga79/coletaria/actions/runs/50482189117) |

Correções versionadas: remoção de credenciais padrão exibidas ou preenchidas no login; renovação de sessão em Salonaria, Dry Cleaning e Turismo; rejeição de token CSRF vazio em Salonaria e Lavajato; proteção CSRF no login e limpeza da sessão no logout do Turismo. Nenhuma instalação, banco ou senha de produção foi alterada.

**Total atualizado: 66 arquivos de workflow em 46 repositórios analisados.** Autenticação, dashboard e logout foram exercitados; autorização por perfil e fluxos de negócio ainda exigem testes específicos.

## Inventário de documentação e automação

| Repositório | README | Workflows localizados |
|---|---|---|
| [academia-express](https://github.com/domgaga79/academia-express) | Sim | [php-lint.yml](https://github.com/domgaga79/academia-express/blob/main/.github/workflows/php-lint.yml), [schema-check.yml](https://github.com/domgaga79/academia-express/blob/main/.github/workflows/schema-check.yml), [auth-check.yml](https://github.com/domgaga79/academia-express/blob/main/.github/workflows/auth-check.yml) |
| [agenda-app](https://github.com/domgaga79/agenda-app) | Sim | [tests.yml](https://github.com/domgaga79/agenda-app/blob/main/.github/workflows/tests.yml) |
| [agrosonar](https://github.com/domgaga79/agrosonar) | Sim | [ci.yml](https://github.com/domgaga79/agrosonar/blob/main/.github/workflows/ci.yml) |
| [asc-gestao-imobiliaria](https://github.com/domgaga79/asc-gestao-imobiliaria) | Sim | [ci.yml](https://github.com/domgaga79/asc-gestao-imobiliaria/blob/main/.github/workflows/ci.yml) |
| [bacuri-labs](https://github.com/domgaga79/bacuri-labs) | Sim | [php-lint.yml](https://github.com/domgaga79/bacuri-labs/blob/main/.github/workflows/php-lint.yml) |
| [bacuri-sistemas](https://github.com/domgaga79/bacuri-sistemas) | Sim | [docs-check.yml](https://github.com/domgaga79/bacuri-sistemas/blob/main/.github/workflows/docs-check.yml) |
| [bacuri-sites](https://github.com/domgaga79/bacuri-sites) | Sim | [web-check.yml](https://github.com/domgaga79/bacuri-sites/blob/main/.github/workflows/web-check.yml) |
| [bacuridigital-site](https://github.com/domgaga79/bacuridigital-site) | Sim | [php-lint.yml](https://github.com/domgaga79/bacuridigital-site/blob/main/.github/workflows/php-lint.yml) |
| [barbearia-do-juju](https://github.com/domgaga79/barbearia-do-juju) | Sim | [php-lint.yml](https://github.com/domgaga79/barbearia-do-juju/blob/main/.github/workflows/php-lint.yml) |
| [barbearia-do-pinguim](https://github.com/domgaga79/barbearia-do-pinguim) | Sim | [php-lint.yml](https://github.com/domgaga79/barbearia-do-pinguim/blob/main/.github/workflows/php-lint.yml) |
| [barra163](https://github.com/domgaga79/barra163) | Sim | [php-lint.yml](https://github.com/domgaga79/barra163/blob/main/.github/workflows/php-lint.yml) |
| [bellas-dental](https://github.com/domgaga79/bellas-dental) | Sim | [php-lint.yml](https://github.com/domgaga79/bellas-dental/blob/main/.github/workflows/php-lint.yml) |
| [bolsogame](https://github.com/domgaga79/bolsogame) | Sim | [web-check.yml](https://github.com/domgaga79/bolsogame/blob/main/.github/workflows/web-check.yml) |
| [celularia](https://github.com/domgaga79/celularia) | Sim | [php-lint.yml](https://github.com/domgaga79/celularia/blob/main/.github/workflows/php-lint.yml), [schema-check.yml](https://github.com/domgaga79/celularia/blob/main/.github/workflows/schema-check.yml), [auth-check.yml](https://github.com/domgaga79/celularia/blob/main/.github/workflows/auth-check.yml) |
| [chaves-fight](https://github.com/domgaga79/chaves-fight) | Sim | [web-check.yml](https://github.com/domgaga79/chaves-fight/blob/main/.github/workflows/web-check.yml) |
| [ChildCareTimeline](https://github.com/domgaga79/ChildCareTimeline) | Sim | [testes.yml](https://github.com/domgaga79/ChildCareTimeline/blob/main/.github/workflows/testes.yml) |
| [clara-trancista](https://github.com/domgaga79/clara-trancista) | Sim | [php-lint.yml](https://github.com/domgaga79/clara-trancista/blob/main/.github/workflows/php-lint.yml) |
| [coletaria](https://github.com/domgaga79/coletaria) | Sim | [php-lint.yml](https://github.com/domgaga79/coletaria/blob/main/.github/workflows/php-lint.yml), [schema-check.yml](https://github.com/domgaga79/coletaria/blob/main/.github/workflows/schema-check.yml), [auth-check.yml](https://github.com/domgaga79/coletaria/blob/main/.github/workflows/auth-check.yml) |
| [comandaria](https://github.com/domgaga79/comandaria) | Sim | [php-lint.yml](https://github.com/domgaga79/comandaria/blob/main/.github/workflows/php-lint.yml) |
| [condominaria](https://github.com/domgaga79/condominaria) | Sim | [ci.yml](https://github.com/domgaga79/condominaria/blob/main/.github/workflows/ci.yml) |
| [devflow-n8n](https://github.com/domgaga79/devflow-n8n) | Sim | [cd.yml](https://github.com/domgaga79/devflow-n8n/blob/main/.github/workflows/cd.yml), [ci.yml](https://github.com/domgaga79/devflow-n8n/blob/main/.github/workflows/ci.yml), [security.yml](https://github.com/domgaga79/devflow-n8n/blob/main/.github/workflows/security.yml) |
| [distribuidora](https://github.com/domgaga79/distribuidora) | Sim | [php-lint.yml](https://github.com/domgaga79/distribuidora/blob/main/.github/workflows/php-lint.yml), [schema-check.yml](https://github.com/domgaga79/distribuidora/blob/main/.github/workflows/schema-check.yml), [auth-check.yml](https://github.com/domgaga79/distribuidora/blob/main/.github/workflows/auth-check.yml) |
| [domgaga79](https://github.com/domgaga79/domgaga79) | Sim | [cobrinha.yml](https://github.com/domgaga79/domgaga79/blob/main/.github/workflows/cobrinha.yml) |
| [dry-cleaning](https://github.com/domgaga79/dry-cleaning) | Sim | [php-lint.yml](https://github.com/domgaga79/dry-cleaning/blob/main/.github/workflows/php-lint.yml), [schema-check.yml](https://github.com/domgaga79/dry-cleaning/blob/main/.github/workflows/schema-check.yml), [auth-check.yml](https://github.com/domgaga79/dry-cleaning/blob/main/.github/workflows/auth-check.yml) |
| [escondidinho-amargosa](https://github.com/domgaga79/escondidinho-amargosa) | Sim | [php-lint.yml](https://github.com/domgaga79/escondidinho-amargosa/blob/main/.github/workflows/php-lint.yml) |
| [flowdesk](https://github.com/domgaga79/flowdesk) | Sim | [ci.yml](https://github.com/domgaga79/flowdesk/blob/main/.github/workflows/ci.yml) |
| [infantil](https://github.com/domgaga79/infantil) | Sim | [theme-lint.yml](https://github.com/domgaga79/infantil/blob/main/.github/workflows/theme-lint.yml) |
| [lavajato-express](https://github.com/domgaga79/lavajato-express) | Sim | [php-lint.yml](https://github.com/domgaga79/lavajato-express/blob/main/.github/workflows/php-lint.yml), [schema-check.yml](https://github.com/domgaga79/lavajato-express/blob/main/.github/workflows/schema-check.yml), [auth-check.yml](https://github.com/domgaga79/lavajato-express/blob/main/.github/workflows/auth-check.yml) |
| [mecanica](https://github.com/domgaga79/mecanica) | Sim | [php-lint.yml](https://github.com/domgaga79/mecanica/blob/main/.github/workflows/php-lint.yml) |
| [missflorida](https://github.com/domgaga79/missflorida) | Sim | [php-lint.yml](https://github.com/domgaga79/missflorida/blob/main/.github/workflows/php-lint.yml) |
| [nestJS-backend](https://github.com/domgaga79/nestJS-backend) | Sim | [ci.yml](https://github.com/domgaga79/nestJS-backend/blob/master/.github/workflows/ci.yml) |
| [odonto-vitta](https://github.com/domgaga79/odonto-vitta) | Sim | [web-check.yml](https://github.com/domgaga79/odonto-vitta/blob/main/.github/workflows/web-check.yml) |
| [order-management-api](https://github.com/domgaga79/order-management-api) | Sim | [tests.yml](https://github.com/domgaga79/order-management-api/blob/main/.github/workflows/tests.yml) |
| [order-management-dotnet-angular](https://github.com/domgaga79/order-management-dotnet-angular) | Sim | [ci.yml](https://github.com/domgaga79/order-management-dotnet-angular/blob/main/.github/workflows/ci.yml) |
| [pdv-offline](https://github.com/domgaga79/pdv-offline) | Sim | [web-check.yml](https://github.com/domgaga79/pdv-offline/blob/main/.github/workflows/web-check.yml) |
| [pextour](https://github.com/domgaga79/pextour) | Sim | [php-lint.yml](https://github.com/domgaga79/pextour/blob/main/.github/workflows/php-lint.yml) |
| [python-raspagem-de-dados](https://github.com/domgaga79/python-raspagem-de-dados) | Sim | [python-check.yml](https://github.com/domgaga79/python-raspagem-de-dados/blob/main/.github/workflows/python-check.yml) |
| [rango](https://github.com/domgaga79/rango) | Sim | [php-lint.yml](https://github.com/domgaga79/rango/blob/main/.github/workflows/php-lint.yml) |
| [rede-express](https://github.com/domgaga79/rede-express) | Sim | [quality.yml](https://github.com/domgaga79/rede-express/blob/main/.github/workflows/quality.yml) |
| [redeecia-legado](https://github.com/domgaga79/redeecia-legado) | Sim | [php-lint.yml](https://github.com/domgaga79/redeecia-legado/blob/main/.github/workflows/php-lint.yml) |
| [sac-gestao-imobiliaria](https://github.com/domgaga79/sac-gestao-imobiliaria) | Sim | [ci.yml](https://github.com/domgaga79/sac-gestao-imobiliaria/blob/main/.github/workflows/ci.yml) |
| [salonaria](https://github.com/domgaga79/salonaria) | Sim | [php-lint.yml](https://github.com/domgaga79/salonaria/blob/main/.github/workflows/php-lint.yml), [schema-check.yml](https://github.com/domgaga79/salonaria/blob/main/.github/workflows/schema-check.yml), [auth-check.yml](https://github.com/domgaga79/salonaria/blob/main/.github/workflows/auth-check.yml) |
| [seu-novo-endereco-no-pontal](https://github.com/domgaga79/seu-novo-endereco-no-pontal) | Sim | [web-check.yml](https://github.com/domgaga79/seu-novo-endereco-no-pontal/blob/main/.github/workflows/web-check.yml) |
| [turismo-express](https://github.com/domgaga79/turismo-express) | Sim | [php-lint.yml](https://github.com/domgaga79/turismo-express/blob/main/.github/workflows/php-lint.yml), [schema-check.yml](https://github.com/domgaga79/turismo-express/blob/main/.github/workflows/schema-check.yml), [auth-check.yml](https://github.com/domgaga79/turismo-express/blob/main/.github/workflows/auth-check.yml) |
| [veterinaria-express](https://github.com/domgaga79/veterinaria-express) | Sim | [php-lint.yml](https://github.com/domgaga79/veterinaria-express/blob/main/.github/workflows/php-lint.yml), [schema-check.yml](https://github.com/domgaga79/veterinaria-express/blob/main/.github/workflows/schema-check.yml), [auth-check.yml](https://github.com/domgaga79/veterinaria-express/blob/main/.github/workflows/auth-check.yml) |
| [zagaia](https://github.com/domgaga79/zagaia) | Sim | [web-check.yml](https://github.com/domgaga79/zagaia/blob/main/.github/workflows/web-check.yml) |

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

## Galerias de homologação e acesso de demonstração

55 capturas reais publicadas em nove sistemas, com banco de dados descartável, usuários e registros fictícios. O layout do Academia Express foi recuperado com CSS, JavaScript e ícone originais. O modo de exemplo (`BACURI_DEMO=1`) preenche e mostra as credenciais demonstrativas quando a conta correspondente existe no banco isolado; não cria contas nem altera senhas automaticamente. As proteções de autenticação permanecem ativas. As capturas são reproduzíveis via Run workflow. As galerias incluem 18 telas operacionais adicionais: ordens de serviço, relatórios, agendamentos, prontuários, pedidos, entregas, produção, reservas, pagamentos e coletas. A execução de captura de cada sistema foi concluída com sucesso.

| Sistema | Telas | Galeria | Execução validada |
|---|---:|---|---|
| academia-express | 7 | [README](https://github.com/domgaga79/academia-express#telas-do-sistema) | [Execução](https://github.com/domgaga79/academia-express/actions/runs/50483930768) |
| salonaria | 6 | [README](https://github.com/domgaga79/salonaria#telas-do-sistema) | [Execução](https://github.com/domgaga79/salonaria/actions/runs/50483927648) |
| lavajato-express | 6 | [README](https://github.com/domgaga79/lavajato-express#telas-do-sistema) | [Execução](https://github.com/domgaga79/lavajato-express/actions/runs/50483937114) |
| distribuidora | 6 | [README](https://github.com/domgaga79/distribuidora#telas-do-sistema) | [Execução](https://github.com/domgaga79/distribuidora/actions/runs/50484017177) |
| veterinaria-express | 6 | [README](https://github.com/domgaga79/veterinaria-express#telas-do-sistema) | [Execução](https://github.com/domgaga79/veterinaria-express/actions/runs/50483929046) |
| celularia | 6 | [README](https://github.com/domgaga79/celularia#telas-do-sistema) | [Execução](https://github.com/domgaga79/celularia/actions/runs/50483924268) |
| dry-cleaning | 6 | [README](https://github.com/domgaga79/dry-cleaning#telas-do-sistema) | [Execução](https://github.com/domgaga79/dry-cleaning/actions/runs/50483934382) |
| turismo-express | 6 | [README](https://github.com/domgaga79/turismo-express#telas-do-sistema) | [Execução](https://github.com/domgaga79/turismo-express/actions/runs/50483935325) |
| coletaria | 6 | [README](https://github.com/domgaga79/coletaria#telas-do-sistema) | [Execução](https://github.com/domgaga79/coletaria/actions/runs/50483933828) |

## Revalidação dos pacotes e publicação Docker — 19/12/2026

- ASC e SAC: `package.sh` agora testa a integridade do ZIP, exige os diretórios `bootstrap/cache` e `storage` necessários ao Laravel (mesmo vazios) e rejeita `.env` real e arquivos de execução nesses diretórios. [ASC aprovado](https://github.com/domgaga79/asc-gestao-imobiliaria/actions/runs/50484441382) e [SAC aprovado](https://github.com/domgaga79/sac-gestao-imobiliaria/actions/runs/50484445291), ambos com artefatos cPanel. Não valida permissões do servidor real.
- DevFlow: mantida publicação condicionada ao sucesso do CI. Adicionadas etiquetas OCI de origem/revisão, verificação do manifesto publicado e controle de concorrência; checkout sem persistência de credenciais. [CI aprovado](https://github.com/domgaga79/devflow-n8n/actions/runs/50484443623); [CD falhou](https://github.com/domgaga79/devflow-n8n/actions/runs/50484632805): o login GHCR e o build passaram até a etapa de push, mas as duas imagens receberam `denied: permission_denied: write_package`. O log confirma `Packages: write` no token do workflow. É necessário revisar a associação e a permissão de escrita do repositório nos dois pacotes GHCR (`devflow-api`, `devflow-dashboard`), em Manage Actions access, e reexecutar os jobs. Logs de setembro expiraram; a causa original não está comprovada. Nenhum deploy em servidor de produção realizado nesta etapa.
- Galerias: imagens já existentes de Barra 163 (homologação de outubro) e Rede Express (prévias históricas renderizadas) organizadas nos respectivos READMEs, com distinção da captura real atual do CRM. As 55 capturas da homologação dos nove sistemas permanecem publicadas; exemplos adicionados ao perfil e catálogo.

### DevFlow CD — resolução confirmada

Após o proprietário conceder permissão ao repositório nos dois pacotes GHCR, a reexecução de [DevFlow CD](https://github.com/domgaga79/devflow-n8n/actions/runs/50484632805) aprovou ambos os jobs. Foram publicadas as etiquetas `latest` e `sha-8a0bf3d` nos pacotes `ghcr.io/domgaga79/devflow-api` e `ghcr.io/domgaga79/devflow-dashboard`. A inspeção dos manifestos publicados também passou, confirmando a resolução do bloqueio `write_package`. A publicação no registro não constitui deploy nem verificação do ambiente de produção.

### Galerias de homologação ASC e SAC — 19/12/2026

- [ASC: captura aprovada](https://github.com/domgaga79/asc-gestao-imobiliaria/actions/runs/50489377639) — [sete telas publicadas](https://github.com/domgaga79/asc-gestao-imobiliaria#capturas-de-tela).
- [SAC: captura aprovada](https://github.com/domgaga79/sac-gestao-imobiliaria/actions/runs/50489231104) — [sete telas publicadas](https://github.com/domgaga79/sac-gestao-imobiliaria#capturas-de-tela).

Os testes executam as aplicações reais com MariaDB descartável, dados fictícios e Chromium, verificando CSS, marca, resposta HTTP e conteúdo de cada tela. O roteador de testes foi ajustado para servir recursos estáticos. A marca SAC é exibida com o tenant-piloto ASC ativo. Os workflows de galeria são manuais e geram um artefato de imagens; não fazem deploy. Total acumulado nesta etapa: 69 capturas novas nos nove sistemas importados e nos dois imobiliários, sem contar galerias anteriores de outros projetos.

- Validação e pacote após publicação das galerias: [ASC aprovado](https://github.com/domgaga79/asc-gestao-imobiliaria/actions/runs/50489598298) e [SAC aprovado](https://github.com/domgaga79/sac-gestao-imobiliaria/actions/runs/50489538803).


## 19/12/2026 — validação dos seis repositórios privados

Foram externalizadas configurações principais de banco, conexões adicionais e SMTP em 19 arquivos de código, com documentação de migração nos seis projetos. O CI de sintaxe e schema e o novo workflow Gitleaks (histórico disponível, saída redigida) passaram nas revisões consultadas.

| Repositório | CI | Gitleaks |
|---|---|---|
| saldanha | [Aprovado](https://github.com/domgaga79/saldanha/actions/runs/50520473895) | [Aprovado](https://github.com/domgaga79/saldanha/actions/runs/50520473908) |
| sabor-da-casa | [Aprovado](https://github.com/domgaga79/sabor-da-casa/actions/runs/50520477384) | [Aprovado](https://github.com/domgaga79/sabor-da-casa/actions/runs/50520477403) |
| efemero | [Aprovado](https://github.com/domgaga79/efemero/actions/runs/50520480861) | [Aprovado](https://github.com/domgaga79/efemero/actions/runs/50520480830) |
| brabo-acai | [Aprovado](https://github.com/domgaga79/brabo-acai/actions/runs/50520483829) | [Aprovado](https://github.com/domgaga79/brabo-acai/actions/runs/50520483826) |
| acai | [Aprovado](https://github.com/domgaga79/acai/actions/runs/50520486827) | [Aprovado](https://github.com/domgaga79/acai/actions/runs/50520486791) |
| o-pao-caseiro | [Aprovado](https://github.com/domgaga79/o-pao-caseiro/actions/runs/50520490235) | [Aprovado](https://github.com/domgaga79/o-pao-caseiro/actions/runs/50520490232) |

Os links privados exigem autorização. Aprovação do scanner não comprova ausência de credenciais antigas: ainda são necessárias revisão manual do histórico, rotação de credenciais reais, verificação de dados pessoais e direitos de publicação, além de testes funcionais das conexões externas. Nenhum deploy ou alteração de visibilidade foi realizado.

### Inventário complementar dos privados

Foram enumerados 55 commits nas branches padrão consultadas e 53 definições CREATE TABLE nos seis schemas atuais (Saldanha 20, Sabor da Casa 4, Efêmero 4, Brabo Açaí 4, Açaí 4, O Pão Caseiro 17). Não foram encontradas instruções INSERT INTO, REPLACE INTO ou LOAD DATA nos schemas atuais, nem arquivos com extensões zip, rar, 7z, gz, xlsx, csv, pdf, bak ou log nas árvores atuais. Esta triagem não equivale a revisão integral de conteúdo ou histórico; credenciais antigas, dados pessoais em outros formatos e direitos de publicação continuam pendentes.

### Revisão manual de diffs históricos

A revisão de seis commits de correção confirmou 20 atribuições literais não vazias removidas de configurações de banco e SMTP (4 Saldanha, 4 O Pão Caseiro, 3 em cada um dos outros quatro). Não foram registrados valores. A validade das credenciais não foi verificada. A aprovação Gitleaks não elimina a necessidade de rotação e sanitização histórica. Preservar os repositórios privados até concluir a revisão e aprovar um procedimento de limpeza com backup privado e verificação de refs.

### Revalidação após modelos de ambiente e regras de exclusão

Os seis privados receberam `.env.example` sem credenciais e regras adicionais de `.gitignore`. A árvore atual não apresentou arquivos rastreados correspondentes a `.env` (exceto modelo), pem, key, p12, pfx, sql.gz ou sql.zip. Resultados:

| Repositório | CI | Gitleaks |
|---|---|---|
| saldanha | [Aprovado](https://github.com/domgaga79/saldanha/actions/runs/50521269443) | [Aprovado](https://github.com/domgaga79/saldanha/actions/runs/50521269438) |
| sabor-da-casa | [Aprovado](https://github.com/domgaga79/sabor-da-casa/actions/runs/50521261281) | [Aprovado](https://github.com/domgaga79/sabor-da-casa/actions/runs/50521261374) |
| efemero | [Aprovado](https://github.com/domgaga79/efemero/actions/runs/50521266012) | [Aprovado](https://github.com/domgaga79/efemero/actions/runs/50521266063) |
| brabo-acai | [Aprovado](https://github.com/domgaga79/brabo-acai/actions/runs/50521274010) | [Aprovado](https://github.com/domgaga79/brabo-acai/actions/runs/50521273935) |
| acai | [Aprovado](https://github.com/domgaga79/acai/actions/runs/50521278448) | [Aprovado](https://github.com/domgaga79/acai/actions/runs/50521278495) |
| o-pao-caseiro | [Aprovado](https://github.com/domgaga79/o-pao-caseiro/actions/runs/50521281748) | [Aprovado](https://github.com/domgaga79/o-pao-caseiro/actions/runs/50521281700) |

A limpeza histórica e rotação de credenciais continuam pendentes; não houve deploy.

## Reconstrução independente — 19/12/2026

Seis projetos privados foram reconstruídos em repositórios independentes, mantendo os nomes principais e preservando os anteriores como arquivos privados. Foram validados 71 commits sanitizados e 585 arquivos PHP; os seis commits antigos consultados não foram encontrados nos novos repositórios. A verificação é amostral e não comprova ausência de todos os segredos. As 12 execuções de CI e auditoria histórica foram aprovadas nos novos repositórios. Permanecem pendentes a rotação de credenciais, a homologação funcional e a confirmação dos direitos de publicação. Não houve implantação em produção nem mudança para visibilidade pública.

| Projeto | CI | Auditoria histórica |
|---|---|---|
| saldanha | [Aprovado](https://github.com/domgaga79/saldanha/actions/runs/50524717857) | [Aprovado](https://github.com/domgaga79/saldanha/actions/runs/50524720982) |
| sabor-da-casa | [Aprovado](https://github.com/domgaga79/sabor-da-casa/actions/runs/50524726599) | [Aprovado](https://github.com/domgaga79/sabor-da-casa/actions/runs/50524730083) |
| efemero | [Aprovado](https://github.com/domgaga79/efemero/actions/runs/50524734982) | [Aprovado](https://github.com/domgaga79/efemero/actions/runs/50524738700) |
| brabo-acai | [Aprovado](https://github.com/domgaga79/brabo-acai/actions/runs/50524742803) | [Aprovado](https://github.com/domgaga79/brabo-acai/actions/runs/50524745943) |
| acai | [Aprovado](https://github.com/domgaga79/acai/actions/runs/50524749960) | [Aprovado](https://github.com/domgaga79/acai/actions/runs/50524753335) |
| o-pao-caseiro | [Aprovado](https://github.com/domgaga79/o-pao-caseiro/actions/runs/50524757983) | [Aprovado](https://github.com/domgaga79/o-pao-caseiro/actions/runs/50524760872) |
