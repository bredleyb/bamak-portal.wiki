# OperaÃ§Ã£o e publicaÃ§Ã£o

## Ambientes e publicaÃ§Ã£o

O repositÃ³rio contÃ©m configuraÃ§Ã£o de infraestrutura conteinerizada, proxy Caddy, integraÃ§Ã£o contÃ­nua e um pipeline de deploy com autorizaÃ§Ã£o explÃ­cita. HÃ¡ evidÃªncia de publicaÃ§Ã£o tÃ©cnica anterior; o lanÃ§amento oficial depende dos fluxos funcionais, das verificaÃ§Ãµes de operaÃ§Ã£o e da validaÃ§Ã£o da Bamak.

O fluxo de deploy usa controles de autorizaÃ§Ã£o e de SHA. PublicaÃ§Ãµes que envolvam migraÃ§Ãµes requerem preparaÃ§Ã£o e backups conforme a documentaÃ§Ã£o vigente.

## Procedimentos canÃ´nicos

| Assunto | Documento |
|---|---|
| PublicaÃ§Ã£o automatizada | [Workflow de deploy](https://github.com/bredleyb/bamak-portal/blob/main/.github/workflows/deploy.yml) |
| MigraÃ§Ãµes Prisma e precauÃ§Ãµes | [OperaÃ§Ã£o de migraÃ§Ãµes em produÃ§Ã£o](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/operacao-migracoes-producao.md) |
| Backups, testes de recuperaÃ§Ã£o e limitaÃ§Ãµes | [Backups e recuperaÃ§Ã£o](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/backups-e-recuperacao.md) |
| Infraestrutura versionada | [DiretÃ³rio infra](https://github.com/bredleyb/bamak-portal/tree/main/infra) |
| EvidÃªncias de pipelines | [GitHub Actions](https://github.com/bredleyb/bamak-portal/actions) |

## SeparaÃ§Ã£o das evidÃªncias

- **CI aprovada:** confirma as verificaÃ§Ãµes que realmente foram executadas para determinado commit.
- **Deploy tÃ©cnico:** requer execuÃ§Ã£o comprovada do workflow e verificaÃ§Ãµes do ambiente publicado.
- **Release funcional:** exige fluxos previstos em funcionamento, testes e critÃ©rios de qualidade correspondentes.
- **LanÃ§amento institucional:** exige validaÃ§Ãµes e condiÃ§Ãµes de operaÃ§Ã£o acordadas com a Bamak.

Nenhuma pÃ¡gina desta Wiki autoriza intervenÃ§Ã£o em infraestrutura, alteraÃ§Ã£o de banco ou manuseio de dados reais. Os procedimentos operacionais ficam nos documentos versionados e dependem das autorizaÃ§Ãµes aplicÃ¡veis.