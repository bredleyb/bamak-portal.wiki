# Design e protótipos

**Referência visual** · Marca, biblioteca, protótipos e critérios de handoff do Figma.

O design de referência está no [Figma do Portal Bamak](https://www.figma.com/design/v8isMyxA5VJCqYOimNlGjd/). O [handoff consolidado](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/05-design/style-tile-v3-consolidacao.md) descreve a organização e a utilização das páginas, variantes e especificações.

## Consultar no Figma

- [Fundamentos de design](https://www.figma.com/design/v8isMyxA5VJCqYOimNlGjd/?node-id=120-2): marca, cores, tipografia, composição e iconografia.
- [Biblioteca de componentes](https://www.figma.com/design/v8isMyxA5VJCqYOimNlGjd/?node-id=299-225): componentes, estados e variantes.
- [Portal público](https://www.figma.com/design/v8isMyxA5VJCqYOimNlGjd/?node-id=324-58): telas e estados previstos para visitantes.
- [Experiência guiada](https://www.figma.com/design/v8isMyxA5VJCqYOimNlGjd/?node-id=324-59): solicitação de Cabo Aéreo e alternativas de interação.
- [Painel administrativo](https://www.figma.com/design/v8isMyxA5VJCqYOimNlGjd/?node-id=324-60): acessos e interfaces operacionais.
- [Protótipos navegáveis](https://www.figma.com/design/v8isMyxA5VJCqYOimNlGjd/?node-id=324-61): percursos demonstrativos.
- [Especificações e handoff](https://www.figma.com/design/v8isMyxA5VJCqYOimNlGjd/?node-id=324-62): critérios, rastreabilidade e orientações de implementação.

### Fundamentos da identidade da interface

| Referência | Diretriz no Figma |
|---|---|
| **Cor institucional** | Verde de referência `#00421F` e escala semântica de UI |
| **Títulos** | Archivo Variable |
| **Textos e controles** | Source Sans 3 |
| **Comportamento** | Estados, foco, teclado, contraste e responsividade |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bredleyb/bamak-portal/main/assets/brand/png/bamak-lockup-horizontal-white.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/bredleyb/bamak-portal/main/assets/brand/png/bamak-lockup-horizontal-green.png" />
  <img src="https://raw.githubusercontent.com/bredleyb/bamak-portal/main/assets/brand/png/bamak-lockup-horizontal-green.png" alt="Logotipo horizontal da Bamak" width="380" />
</picture>

> [!NOTE]
> A identidade da interface está detalhada no Figma. O Markdown da Wiki adota a aparência nativa do GitHub e utiliza os ativos de marca como referência visual.

## Handoff e validação

As especificações associam telas, rotas, perfis e estados aos requisitos e fluxos. A implementação deve preservar responsividade, navegação por teclado, foco visível, feedback e controle adequado dos dados exibidos.

Protótipos, testes de componentes, revisão visual em navegador real e validação institucional representam evidências diferentes. O design consolidado no Figma não atesta, por si, que uma tela esteja concluída no sistema.

## Documentação versionada

- [Handoff visual consolidado](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/05-design/style-tile-v3-consolidacao.md)
- [Direção visual das interfaces](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/05-design/direcao-visual-interfaces.md)
- [Hierarquia visual, grid e cards](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/05-design/hierarquia-grid-cards.md)
- [Inventário de telas](https://github.com/bredleyb/bamak-portal/blob/main/docs/pac-viii/04-arquitetura/inventario-telas.md)

<details>
<summary><strong>O que verificar no handoff antes de desenvolver uma tela</strong></summary>

1. Identificador da tela, rota, perfil e requisito associado.
2. Estados previstos: normal, carregamento, erro, vazio, sucesso e permissões, conforme a tela.
3. Comportamento em larguras distintas, teclado, foco e contraste.
4. Evidência da implementação no navegador, teste e eventual validação externa.

</details>
