# Portal Bamak — Documentação

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bredleyb/bamak-portal/main/assets/brand/png/bamak-lockup-horizontal-white.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/bredleyb/bamak-portal/main/assets/brand/png/bamak-lockup-horizontal-green.png" />
  <img src="https://raw.githubusercontent.com/bredleyb/bamak-portal/main/assets/brand/png/bamak-lockup-horizontal-green.png" alt="Logotipo horizontal da Bamak" width="480" />
</picture>

**Portal institucional-comercial · Engenharia de Software · PAC VIII / Web Apps**

---

Esta Wiki é o ponto de entrada para a documentação técnica e de produto do **Portal Bamak**, desenvolvido na linha Web Apps do curso de Engenharia de Software da Católica de Santa Catarina, em parceria com a Bamak Equipamentos LTDA.

O projeto reúne um portal institucional-comercial, um catálogo consultivo, canais de contato e funcionalidades administrativas para organizar solicitações recebidas. O atendimento técnico e comercial permanece conduzido pela equipe da empresa.

## Explore a documentação

| Produto e experiência | Engenharia e qualidade | Operação e evidências |
|:---|:---|:---|
| **[Produto e escopo](https://github.com/bredleyb/bamak-portal/wiki/Produto-e-Escopo)**<br>Áreas, perfis, FL-01 a FL-03 e limites do produto | **[Arquitetura e integrações](https://github.com/bredleyb/bamak-portal/wiki/Arquitetura-e-Integracoes)**<br>Web, API, dados e serviços previstos | **[Operação e publicação](https://github.com/bredleyb/bamak-portal/wiki/Operacao-e-Publicacao)**<br>CI, deploy, migrações e recuperação |
| **[Design e protótipos](https://github.com/bredleyb/bamak-portal/wiki/Design-e-Prototipos)**<br>Figma, componentes e handoff | **[Desenvolvimento e qualidade](https://github.com/bredleyb/bamak-portal/wiki/Desenvolvimento-e-Qualidade)**<br>TDD, cobertura, análise estática e PRs | **[Histórico e validação](https://github.com/bredleyb/bamak-portal/wiki/Historico-e-Validacao)**<br>PAC VII, PAC VIII, parceiro e aceite |

> [!TIP]
> Para consultar a situação de uma funcionalidade, abra a página temática e siga os links para requisitos, Issues e Pull Requests. A especificação vigente permanece nos arquivos versionados do repositório.


## Caminho de consulta e validação

```mermaid
flowchart LR
    A["Requisitos e escopo"] --> B["Protótipos e handoff"]
    B --> C["Implementação"]
    C --> D["Testes e CI"]
    D --> E["Publicação autorizada"]
    E --> F["Validação do parceiro"]
```

*O diagrama representa as evidências que precisam ser relacionadas ao longo do projeto; não afirma que todas as fases foram concluídas.*

## Fontes canônicas

A especificação e os registros técnicos versionados ficam na pasta [`docs/`](https://github.com/bredleyb/bamak-portal/tree/main/docs) do repositório. As páginas desta Wiki oferecem orientação e caminhos de consulta; qualquer mudança de requisito, contrato, arquitetura ou procedimento operacional deve ser registrada no documento canônico correspondente.

- [README do repositório](https://github.com/bredleyb/bamak-portal/blob/main/README.md) — apresentação geral, estado declarado e preparação local.
- [RFC v2](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/02-escopo/rfc-v2-pac-viii.md) — escopo e decisões funcionais.
- [Cadastro de requisitos](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/03-requisitos/requisitos-user-stories-fluxos-metricas.md) — identificadores, critérios de aceite, fluxos e métricas.
- [Issues](https://github.com/bredleyb/bamak-portal/issues) e [Pull Requests](https://github.com/bredleyb/bamak-portal/pulls) — acompanhamento verificável da implementação.

## Interpretação do estado do projeto

Uma funcionalidade pode estar **especificada**, **prototipada**, **implementada**, **testada**, **publicada** ou **validada pela Bamak**. Cada situação exige evidências próprias. Uma interface no Figma ou um teste automatizado aprovado não comprova a conclusão integral de um fluxo nem sua operação em produção.

Para conferir o andamento atual, consulte o [README](https://github.com/bredleyb/bamak-portal/blob/main/README.md), as [Issues abertas](https://github.com/bredleyb/bamak-portal/issues?q=is%3Aissue+is%3Aopen) e as [execuções de CI](https://github.com/bredleyb/bamak-portal/actions).
