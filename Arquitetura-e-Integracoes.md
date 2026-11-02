# Arquitetura e integrações

**Mapa técnico** · Componentes versionados e integrações previstas para completar os fluxos.

## Visão da solução

O projeto utiliza frontend **Next.js/TypeScript**, API **NestJS/TypeScript**, **PostgreSQL/Prisma** e execução conteinerizada com **Docker**. O ambiente técnico inclui proxy **Caddy** e workflows no **GitHub Actions**.

Os documentos diferenciam os elementos já implementados das integrações previstas para completar os fluxos de negócio.

### Arquitetura de referência

```mermaid
flowchart TB
    V["Visitante"] --> WEB["Web · Next.js"]
    ADM["Admin / Operador"] --> WEB
    WEB --> API["API · NestJS"]
    API --> DB["PostgreSQL · Prisma"]
    API -.->|previsto| ARQ["Arquivos privados e PDF"]
    API -.->|previsto| MAIL["Serviço de e-mail"]
    INF["Docker · Caddy"] --- WEB
    INF --- API
```

*Diagrama conceitual: as linhas tracejadas representam integrações previstas cuja implementação completa requer evidências próprias.*

| Componente | Finalidade | Referência canônica |
|---|---|---|
| Aplicação Web | Páginas públicas, interfaces administrativas e consumo da API | [Arquitetura Web Apps](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/arquitetura-web-apps.md) |
| API e autenticação | Regras, validação, sessões administrativas e autorização por perfil | [Contratos e domínio](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/modelagem-dominio-contratos-api.md) |
| PostgreSQL e Prisma | Persistência e migrações versionadas | [Arquitetura](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/arquitetura-web-apps.md) |
| Armazenamento privado | Anexos de Cabo Aéreo e PDFs de atendimento | [RFC v2](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/02-escopo/rfc-v2-pac-viii.md) |
| E-mail | Notificações e envio controlado de PDF interno | [Requisitos](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/03-requisitos/requisitos-user-stories-fluxos-metricas.md) |
| Observabilidade | Healthchecks de API, Web e PostgreSQL configurados; logs estruturados, monitoramento de falhas e Sentry previstos na Issue #103 | [Arquitetura](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/arquitetura-web-apps.md) |

## Limites de implementação e segurança

A autenticação administrativa e o controle de acesso foram integrados ao repositório pela [PR #119](https://github.com/bredleyb/bamak-portal/pull/119). A disponibilidade desses recursos em produção depende de publicação controlada e verificação operacional específica.

A aplicação deve validar entradas, restringir endpoints e arquivos privados e proteger segredos. O visitante não recebe o PDF interno pelo portal. Os dados reais de clientes, anexos e credenciais não devem ser incluídos na documentação pública.

## Onde encontrar as decisões

- [Arquitetura geral e diagrama de containers](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/arquitetura-web-apps.md)
- [Entidades, domínio e contratos da API](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/modelagem-dominio-contratos-api.md)
- [Decisões de produto e limites operacionais](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/decisoes-de-produto.md)
- [Migrações em produção](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/operacao-migracoes-producao.md)

<details>
<summary><strong>Como ler o diagrama</strong></summary>

- **Web e API:** componentes versionados no repositório.
- **PostgreSQL/Prisma:** infraestrutura de persistência e migrações versionadas; o estado de aplicação em produção deve ser verificado separadamente.
- **Serviços externos e arquivos privados:** dependências previstas para os fluxos comerciais.
- **Docker/Caddy:** organização técnica da aplicação e infraestrutura.

</details>
