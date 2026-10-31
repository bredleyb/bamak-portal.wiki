# Arquitetura e integraÃ§Ãµes

## VisÃ£o da soluÃ§Ã£o

O projeto utiliza frontend **Next.js/TypeScript**, API **NestJS/TypeScript**, **PostgreSQL/Prisma** e execuÃ§Ã£o conteinerizada com **Docker**. O ambiente tÃ©cnico inclui proxy **Caddy** e workflows no **GitHub Actions**.

Os documentos diferenciam os elementos jÃ¡ implementados das integraÃ§Ãµes previstas para completar os fluxos de negÃ³cio.

| Componente | Finalidade | ReferÃªncia canÃ´nica |
|---|---|---|
| AplicaÃ§Ã£o Web | PÃ¡ginas pÃºblicas, interfaces administrativas e consumo da API | [Arquitetura Web Apps](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/arquitetura-web-apps.md) |
| API e autenticaÃ§Ã£o | Regras, validaÃ§Ã£o, sessÃµes administrativas e autorizaÃ§Ã£o por perfil | [Contratos e domÃ­nio](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/modelagem-dominio-contratos-api.md) |
| PostgreSQL e Prisma | PersistÃªncia e migraÃ§Ãµes versionadas | [Arquitetura](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/arquitetura-web-apps.md) |
| Armazenamento privado | Anexos de Cabo AÃ©reo e PDFs de atendimento | [RFC v2](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/02-escopo/rfc-v2-pac-viii.md) |
| E-mail | NotificaÃ§Ãµes e envio controlado de PDF interno | [Requisitos](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/03-requisitos/requisitos-user-stories-fluxos-metricas.md) |
| Observabilidade | Healthcheck, logs e monitoramento de falhas | [Arquitetura](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/arquitetura-web-apps.md) |

## Limites de implementaÃ§Ã£o e seguranÃ§a

A autenticaÃ§Ã£o administrativa e o controle de acesso foram integrados ao repositÃ³rio pela [PR #119](https://github.com/bredleyb/bamak-portal/pull/119). A disponibilidade desses recursos em produÃ§Ã£o depende de publicaÃ§Ã£o controlada e verificaÃ§Ã£o operacional especÃ­fica.

A aplicaÃ§Ã£o deve validar entradas, restringir endpoints e arquivos privados e proteger segredos. O visitante nÃ£o recebe o PDF interno pelo portal. Os dados reais de clientes, anexos e credenciais nÃ£o devem ser incluÃ­dos na documentaÃ§Ã£o pÃºblica.

## Onde encontrar as decisÃµes

- [Arquitetura geral e diagrama de containers](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/arquitetura-web-apps.md)
- [Entidades, domÃ­nio e contratos da API](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/modelagem-dominio-contratos-api.md)
- [DecisÃµes de produto e limites operacionais](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/decisoes-de-produto.md)
- [MigraÃ§Ãµes em produÃ§Ã£o](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/operacao-migracoes-producao.md)