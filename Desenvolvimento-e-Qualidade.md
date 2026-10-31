# Desenvolvimento e qualidade

## Ambiente local

A execuÃ§Ã£o local utiliza Docker Desktop, Docker Compose e PowerShell. As instruÃ§Ãµes atualizadas estÃ£o no [README do repositÃ³rio](https://github.com/bredleyb/bamak-portal/blob/main/README.md#executar-localmente), junto Ã  explicaÃ§Ã£o do healthcheck.

Para consultar os comandos de execuÃ§Ã£o e a configuraÃ§Ã£o de cada aplicaÃ§Ã£o, utilize tambÃ©m os arquivos em [`apps/api/`](https://github.com/bredleyb/bamak-portal/tree/main/apps/api), [`apps/web/`](https://github.com/bredleyb/bamak-portal/tree/main/apps/web) e os Compose da raiz.

## Testes e rastreabilidade

A linha Web Apps exige TDD e cobertura de testes de **ao menos 75% no backend e 25% no frontend**, aferida com os critÃ©rios oficiais. EvidÃªncias de execuÃ§Ã£o, configuraÃ§Ã£o de cobertura, testes de fluxo e revisÃ£o por pares devem ser identificadas por commit e ambiente.

- [Testes automatizados e cobertura](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/testes-e-cobertura.md)
- [Requisitos e critÃ©rios de aceite](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/03-requisitos/requisitos-user-stories-fluxos-metricas.md)
- [Workflows e execuÃ§Ãµes do GitHub Actions](https://github.com/bredleyb/bamak-portal/actions)
- [CI versionada](https://github.com/bredleyb/bamak-portal/blob/main/.github/workflows/ci.yml)

Os pipelines incluem verificaÃ§Ãµes da API, Web, scripts de deploy e anÃ¡lise estÃ¡tica SonarQube. Resultados aprovados de CI atestam os jobs correspondentes; testes de navegador, validaÃ§Ã£o do parceiro, revisÃ£o externa e publicaÃ§Ã£o estÃ¡vel exigem evidÃªncias prÃ³prias.

## ColaboraÃ§Ã£o e qualidade acadÃªmica

A [Issue #105](https://github.com/bredleyb/bamak-portal/issues/105) acompanha as exigÃªncias de revisÃ£o por pares e testes cruzados por colegas. EvidÃªncias vÃ¡lidas devem identificar atividades reais e respeitar a privacidade dos envolvidos. Bugs devem ser registrados somente apÃ³s reproduÃ§Ã£o.

Outros acompanhamentos relacionados:

- [Testes ponta a ponta, acessibilidade e seguranÃ§a â€” #104](https://github.com/bredleyb/bamak-portal/issues/104)
- [Observabilidade â€” #103](https://github.com/bredleyb/bamak-portal/issues/103)
- [Release estÃ¡vel â€” #106](https://github.com/bredleyb/bamak-portal/issues/106)

Os estados atuais devem ser consultados nas Issues e nos relatÃ³rios produzidos pelos workflows.