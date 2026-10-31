# Operação e publicação

**Operação controlada** · Ambientes, autorização de publicação, migrações e recuperação.

## Ambientes e publicação

O repositório contém configuração de infraestrutura conteinerizada, proxy Caddy, integração contínua e um pipeline de deploy com autorização explícita. Há evidência de publicação técnica anterior; o lançamento oficial depende dos fluxos funcionais, das verificações de operação e da validação da Bamak.

O fluxo de deploy usa controles de autorização e de SHA. Publicações que envolvam migrações requerem preparação e backups conforme a documentação vigente.

### Condições para publicação

```mermaid
flowchart TB
    MAIN["Commit na main"] --> CI["CI do commit"]
    CI --> GATE{"Autorização e SHA conferidos?"}
    GATE -- "não" --> SKIP["Deploy ignorado"]
    GATE -- "sim" --> PREP["Preparação e backup quando aplicável"]
    PREP --> DEP["Publicação controlada"]
    DEP --> VERIFY["Verificação operacional"]
```

*Modelo resumido dos controles documentados. Execute os procedimentos exclusivamente conforme o workflow vigente e a autorização aplicável.*

> [!WARNING]
> Uma CI aprovada não indica publicação em produção. A execução de migrações, alterações na VPS e intervenções em dados exigem autorização específica e plano de recuperação.

## Procedimentos canônicos

| Assunto | Documento |
|---|---|
| Publicação automatizada | [Workflow de deploy](https://github.com/bredleyb/bamak-portal/blob/main/.github/workflows/deploy.yml) |
| Migrações Prisma e precauções | [Operação de migrações em produção](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/operacao-migracoes-producao.md) |
| Backups, testes de recuperação e limitações | [Backups e recuperação](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/backups-e-recuperacao.md) |
| Infraestrutura versionada | [Diretório infra](https://github.com/bredleyb/bamak-portal/tree/main/infra) |
| Evidências de pipelines | [GitHub Actions](https://github.com/bredleyb/bamak-portal/actions) |

## Separação das evidências

- **CI aprovada:** confirma as verificações que realmente foram executadas para determinado commit.
- **Deploy técnico:** requer execução comprovada do workflow e verificações do ambiente publicado.
- **Release funcional:** exige fluxos previstos em funcionamento, testes e critérios de qualidade correspondentes.
- **Lançamento institucional:** exige validações e condições de operação acordadas com a Bamak.

Nenhuma página desta Wiki autoriza intervenção em infraestrutura, alteração de banco ou manuseio de dados reais. Os procedimentos operacionais ficam nos documentos versionados e dependem das autorizações aplicáveis.
