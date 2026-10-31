# Produto e escopo

**Visão funcional** · Áreas de navegação, perfis e percursos de atendimento.

O Portal Bamak organiza a presença digital institucional e comercial da empresa e o recebimento de demandas que serão tratadas pela equipe humana.

## Áreas previstas

**Público:** Home, Institucional, Aplicações, Catálogo, Cabo Aéreo, FAQ, Comunicação e Contato.

**Administrativo:** Painel, Atendimentos, Comunicação e Configurações. A especificação prevê perfis Administrador e Operador com permissões diferentes.

### Percursos funcionais especificados

```mermaid
flowchart TB
    V["Visitante"] --> P["Portal público"]
    P --> C["FL-01 · Contato geral"]
    P --> A["FL-02 · Cabo Aéreo"]
    M["Usuário administrativo"] --> N["FL-03 · Comunicação"]
    C --> T["Registro para atendimento"]
    A --> F["Ficha e PDF internos"]
    N --> U["Conteúdo publicado"]
```

*Fluxos previstos na especificação. O diagrama não representa o estado de implementação de cada etapa.*

## Três fluxos de negócio

| Fluxo | Percurso previsto | Especificação | Entrega acompanhada em |
|---|---|---|---|
| **FL-01 — Contato geral** | Consentimento, validação, persistência, consulta em Atendimentos e continuidade por canal humano | [RF-CON e RF-ATE](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/03-requisitos/requisitos-user-stories-fluxos-metricas.md) | [#98](https://github.com/bredleyb/bamak-portal/issues/98) e [#97](https://github.com/bredleyb/bamak-portal/issues/97) |
| **FL-02 — Cabo Aéreo** | Solicitação, localização textual, mapa opcional, anexos, consentimento, ficha privada, PDF e envio interno por e-mail | [RF-CAB e RF-ATE](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/03-requisitos/requisitos-user-stories-fluxos-metricas.md) | [#99](https://github.com/bredleyb/bamak-portal/issues/99) e [#100](https://github.com/bredleyb/bamak-portal/issues/100) |
| **FL-03 — Comunicação** | Criação e edição administrativa, rascunho, publicação e exibição pública | [RF-COM e RF-CMA](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/03-requisitos/requisitos-user-stories-fluxos-metricas.md) | [#101](https://github.com/bredleyb/bamak-portal/issues/101) |

No Cabo Aéreo, o mapa é opcional e a localização pode ser descrita em texto. O cadastro de requisitos prevê até cinco imagens JPG, PNG ou WebP de até 10 MB cada. A ficha e o PDF são internos e sujeitos à autorização.

> [!IMPORTANT]
> O atendimento permanece sob responsabilidade da equipe Bamak. No fluxo Cabo Aéreo, localização textual é suficiente; o mapa é opcional, e os anexos e PDFs são privados.

## Limites

O escopo inicial exclui e-commerce, checkout, cálculo de orçamento e viabilidade técnica, CRM/ERP, área privada do cliente e automação comercial avançada. A especificação completa e a distinção entre requisitos, regras e funcionalidades futuras estão na [RFC v2](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/02-escopo/rfc-v2-pac-viii.md) e no [cadastro de requisitos](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/03-requisitos/requisitos-user-stories-fluxos-metricas.md).

**Situação:** os três fluxos estão especificados; sua conclusão requer implementação integrada, testes e evidências de validação. Consulte as Issues vinculadas para verificar cada critério.
