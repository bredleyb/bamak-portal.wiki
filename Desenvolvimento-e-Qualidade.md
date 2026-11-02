# Desenvolvimento e qualidade

**Qualidade verificável** · Código, testes, análise estática e evidências rastreadas por commit.

## Ambiente local

A execução local utiliza Docker Desktop, Docker Compose e PowerShell. As instruções atualizadas estão no [README do repositório](https://github.com/bredleyb/bamak-portal/blob/main/README.md#executar-localmente), junto à explicação do healthcheck.

Para consultar os comandos de execução e a configuração de cada aplicação, utilize também os arquivos em [`apps/api/`](https://github.com/bredleyb/bamak-portal/tree/main/apps/api), [`apps/web/`](https://github.com/bredleyb/bamak-portal/tree/main/apps/web) e os Compose da raiz.

## Testes e rastreabilidade

A linha Web Apps exige TDD e cobertura de testes de **ao menos 75% no backend e 25% no frontend**, aferida com os critérios oficiais. Evidências de execução, configuração de cobertura, testes de fluxo e revisão por pares devem ser identificadas por commit e ambiente.

- [Testes automatizados e cobertura](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/testes-e-cobertura.md)
- [Requisitos e critérios de aceite](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/03-requisitos/requisitos-user-stories-fluxos-metricas.md)
- [Workflows e execuções do GitHub Actions](https://github.com/bredleyb/bamak-portal/actions)
- [CI versionada](https://github.com/bredleyb/bamak-portal/blob/main/.github/workflows/ci.yml)

Os pipelines incluem verificações da API, Web, scripts de deploy e análise estática SonarQube. Resultados aprovados de CI atestam os jobs correspondentes; testes de navegador, validação do parceiro, revisão externa e publicação estável exigem evidências próprias.

### Verificações automatizadas no GitHub

```mermaid
flowchart TB
    PR["Pull request"] --> API["Job API"]
    PR --> WEB["Job Web"]
    PR --> SCR["Scripts de deploy"]
    API --> SA["SonarQube API"]
    WEB --> SW["SonarQube Web"]
    API --> CHECK["Conferir verificações do commit"]
    WEB --> CHECK
    SCR --> CHECK
    SA --> CHECK
    SW --> CHECK
    CHECK --> REV["Revisar evidências e critérios"]
```

*Os cinco jobs estão representados como verificações distintas. Aprovação técnica, revisão por colegas, teste cruzado e aceite institucional possuem comprovações próprias.*

> [!IMPORTANT]
> Cobertura automatizada indica execução e alcance dos testes medidos; a prática de TDD requer rastreabilidade de seus ciclos. A análise estática precisa ser verificada separadamente do lint.

## Colaboração e qualidade acadêmica

A [Issue #105](https://github.com/bredleyb/bamak-portal/issues/105) acompanha as exigências de revisão por pares e testes cruzados por colegas. Evidências válidas devem identificar atividades reais e respeitar a privacidade dos envolvidos. Bugs devem ser registrados somente após reprodução.

Outros acompanhamentos relacionados:

- [Testes ponta a ponta, acessibilidade e segurança — #104](https://github.com/bredleyb/bamak-portal/issues/104)
- [Observabilidade — #103](https://github.com/bredleyb/bamak-portal/issues/103)
- [Release estável — #106](https://github.com/bredleyb/bamak-portal/issues/106)

Os estados atuais devem ser consultados nas Issues e nos relatórios produzidos pelos workflows.
