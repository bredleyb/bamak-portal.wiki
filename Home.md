# Portal Bamak — Documentação

Esta Wiki é o ponto de entrada para a documentação técnica e de produto do **Portal Bamak**, desenvolvido na linha Web Apps do curso de Engenharia de Software da Católica de Santa Catarina, em parceria com a Bamak Equipamentos LTDA.

O projeto reúne um portal institucional-comercial, um catálogo consultivo, canais de contato e funcionalidades administrativas para organizar solicitações recebidas. O atendimento técnico e comercial permanece conduzido pela equipe da empresa.

## Navegação

| Área | Conteúdo |
|---|---|
| [[Produto-e-Escopo]] | Públicos, áreas do sistema, três fluxos de negócio e limites da primeira versão |
| [[Arquitetura-e-Integracoes]] | Componentes da solução, autenticação, persistência e integrações previstas |
| [[Design-e-Prototipos]] | Figma, handoff, componentes e evidências necessárias de implementação |
| [[Desenvolvimento-e-Qualidade]] | Execução local, requisitos de testes, CI, análise estática e rastreabilidade |
| [[Operacao-e-Publicacao]] | Deploy automatizado, migrações, backups e distinção entre ambiente técnico e release |
| [[Historico-e-Validacao]] | Evolução do PAC VII ao PAC VIII, validação com parceiro e aceite |

## Fontes canônicas

A especificação e os registros técnicos versionados ficam na pasta [`docs/`](https://github.com/bredleyb/bamak-portal/tree/main/docs) do repositório. As páginas desta Wiki oferecem orientação e caminhos de consulta; qualquer mudança de requisito, contrato, arquitetura ou procedimento operacional deve ser registrada no documento canônico correspondente.

- [README do repositório](https://github.com/bredleyb/bamak-portal/blob/main/README.md) — apresentação geral, estado declarado e preparação local.
- [RFC v2](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/02-escopo/rfc-v2-pac-viii.md) — escopo e decisões funcionais.
- [Cadastro de requisitos](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/03-requisitos/requisitos-user-stories-fluxos-metricas.md) — identificadores, critérios de aceite, fluxos e métricas.
- [Issues](https://github.com/bredleyb/bamak-portal/issues) e [Pull Requests](https://github.com/bredleyb/bamak-portal/pulls) — acompanhamento verificável da implementação.

## Interpretação do estado do projeto

Uma funcionalidade pode estar **especificada**, **prototipada**, **implementada**, **testada**, **publicada** ou **validada pela Bamak**. Cada situação exige evidências próprias. Uma interface no Figma ou um teste automatizado aprovado não comprova a conclusão integral de um fluxo nem sua operação em produção.

Para conferir o andamento atual, consulte o [README](https://github.com/bredleyb/bamak-portal/blob/main/README.md), as [Issues abertas](https://github.com/bredleyb/bamak-portal/issues?q=is%3Aissue+is%3Aopen) e as [execuções de CI](https://github.com/bredleyb/bamak-portal/actions).