# Engenharia de software e estudos

[Voltar ao catálogo](../README.md)

Projetos técnicos do portfólio de Iuri Abreu Garcia. Esta categoria complementa o inventário de subdomínios: reúne repositórios de engenharia e estudos, sem presumir que tenham uma implantação pública ativa.

| Projeto | Competências demonstradas | Repositório |
|---|---|---|
| DevFlow | Angular, NestJS, n8n, análise de risco em pull requests, CI/CD | [devflow-n8n](https://github.com/domgaga79/devflow-n8n) |
| FlowDesk | Angular, ASP.NET Core, PostgreSQL, JWT e RBAC | [flowdesk](https://github.com/domgaga79/flowdesk) |
| Order Management API | Laravel, autenticação, transações, estoque, contrato OpenAPI e testes | [order-management-api](https://github.com/domgaga79/order-management-api) |
| Order Management .NET + Angular | ASP.NET Core, Angular, EF Core, PostgreSQL, transações e Testcontainers | [order-management-dotnet-angular](https://github.com/domgaga79/order-management-dotnet-angular) |
| Backend ERP | NestJS, Prisma, PostgreSQL, JWT, validação e módulos de negócio | [nestJS-backend](https://github.com/domgaga79/nestJS-backend) |
| Raspagem de dados | Python, coleta e organização de registros CSV, deduplicação | [python-raspagem-de-dados](https://github.com/domgaga79/python-raspagem-de-dados) |

## Galeria técnica

Capturas já presentes nos repositórios, com interfaces demonstrativas de engenharia, catálogo e auditoria.

| DevFlow — visão geral | DevFlow — análise de risco |
|---|---|
| [![Visão geral do DevFlow](https://raw.githubusercontent.com/domgaga79/devflow-n8n/main/docs/screenshots/overview.png)](https://github.com/domgaga79/devflow-n8n) | [![Análise de risco do DevFlow](https://raw.githubusercontent.com/domgaga79/devflow-n8n/main/docs/screenshots/risk-analysis.png)](https://github.com/domgaga79/devflow-n8n) |

| FlowDesk — auditoria de estoque | Order Management .NET — cadastro de produtos |
|---|---|
| [![Auditoria de estoque do FlowDesk](https://raw.githubusercontent.com/domgaga79/flowdesk/main/docs/screenshots/inventory.png)](https://github.com/domgaga79/flowdesk) | [![Cadastro de produtos no Order Management](https://raw.githubusercontent.com/domgaga79/order-management-dotnet-angular/main/docs/screenshots/03-products.png)](https://github.com/domgaga79/order-management-dotnet-angular) |

## Explorar também

- [Bacuri Labs](https://github.com/domgaga79/bacuri-labs): utilitários e experimentos históricos.
- [Sistemas e aplicações](../sistemas/README.md): soluções de negócio associadas ao inventário de hospedagem.
- [Perfil profissional](https://github.com/domgaga79): seleção dos principais projetos e galeria demonstrativa.

Consulte os READMEs individuais para requisitos, limitações, testes e forma de execução.

## Qualidade de software

[Inventário de documentação, GitHub Actions e roteiro de validação](QUALIDADE.md) — diagnóstico de automações e critérios de homologação das importações.

## Arquitetura e reprodução dos projetos principais

Os guias descrevem componentes, fluxo de dados, ambiente de teste e limites do escopo publicado. A leitura do código e o CI não substituem uma instalação validada em ambiente de homologação.

| Projeto | Guia técnico |
|---|---|
| AgroSonar | [Arquitetura do cliente Flutter e validação](https://github.com/domgaga79/agrosonar/blob/main/docs/ARQUITETURA.md) |
| Condominaria Express | [Arquitetura e preparação da API/portal](https://github.com/domgaga79/condominaria/blob/main/docs/ARQUITETURA.md) |
| Rede Express | [Arquitetura multitenant e operação](https://github.com/domgaga79/rede-express/blob/main/docs/ARQUITETURA.md) |
| Bacuri Agenda | [Arquitetura e integridade de empresa](https://github.com/domgaga79/agenda-app/blob/main/docs/ARQUITETURA.md) |
| ASC | [Arquitetura Laravel e Legaliza](https://github.com/domgaga79/asc-gestao-imobiliaria/blob/main/docs/ARQUITETURA.md) |
| SAC | [Arquitetura e isolamento multitenant](https://github.com/domgaga79/sac-gestao-imobiliaria/blob/main/docs/ARQUITETURA.md) |
| FlowDesk | [Arquitetura existente](https://github.com/domgaga79/flowdesk/blob/main/docs/ARCHITECTURE.md) |
| Order Management .NET | [Arquitetura existente](https://github.com/domgaga79/order-management-dotnet-angular/blob/main/docs/ARCHITECTURE.md) |
| Order Management API | [Arquitetura e instalação](https://github.com/domgaga79/order-management-api#architecture-overview) |
| DevFlow | [Arquitetura e instalação](https://github.com/domgaga79/devflow-n8n#arquitetura) |

**Pendências:** provisionamento reproduzível de banco/usuários de teste da Condominaria; verificação funcional do cliente AgroSonar contra API de homologação; testes de restauração e deploy separados. Os guias não contêm credenciais reais.
