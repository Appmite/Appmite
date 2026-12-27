# AppmiteUI — layout global componível para dashboards, sites e blogs

Para avaliar a adoção, começar pelo [percurso mínimo e diagnóstico de temas](docs/contrato-visual.md). O [estúdio](docs/prototipos/estudio/README.md) permite comparar composições. O [titular dos controles](https://github.com/Appmite/componentes/blob/dev/README.md) mantém os estudos isolados. As capacidades previstas abaixo dependem do aceite de cada perfil.

AppmiteUI é uma biblioteca de estrutura de layout autoaninhável para dashboards, subaplicativos, sites e blogs, com ênfase não limitante em WebApps. O núcleo deve ser consumível sem framework ou bundler; integrações com Vite, React, Preact, Zag.js, Font Awesome e Web Awesome são adaptadores/providers opcionais.

O contrato normativo completo está em [RCF.md](RCF.md). O estado das evoluções incrementais está em [handoff.md](handoff.md). O diagnóstico e o roadmap de adequação estão em [docs/adequacao-rcf-agents.md](docs/adequacao-rcf-agents.md). Este README apresenta a arquitetura sem substituir essas fontes.

Para planejar uma mudança, consulte a [sequência de engenharia](https://github.com/Appmite/RCF-transversal/blob/dev/ENGENHARIA.md) e, para temas, o [mapa de transição do legado](docs/contrato-migracao-temas.md). As correspondências orientam a revisão de compatibilidade e ainda dependem das provas de entrega.

`assets/ui.svg` é a fonte autoritativa da arquitetura visual idealizada e integra o contrato dos cabeçalhos TS/TSX consolidados no RCF.

<img src="assets/ui.svg" alt="Diagrama Layout" style="max-height:30vh;">

#### Notas Explicativas do Diagrama de Interface:

- **Abreviações Taxonômicas:** Os identificadores triliterais no diagrama são abreviações semânticas estritas de nomenclatura (ex: `Btx` = _ButtonX_; `MnX` = _MenuX_).
- **Polimorfismo de Estado do NavIcon:** O componente à direita pertence à mesma classe/tipo conceitual do `NavIcon`, mas é demonstrado em um estado de exibição distinto para ilustrar o comportamento dinâmico do elemento; ele renderiza de forma aberta (expandida) e sobreposta ao `ContentWrapper` — sem paridade de largura com o elemento simétrico à esquerda —, revelando o fundo por transparência conforme o estado literal `'Coll.'` (colapsado) ou `'exp'` (expandido) injetado na propriedade `View`.
- **Filiação Hierárquica:** Os recuos e distâncias de borda exibidos entre componentes pais e filhos servem unicamente como âncoras visuais de filiação estrutural no esquema, não definindo regras mandatórias de _margin_ ou _padding_ de estilização.

## Composição e migração

Consultar a [ordem das dez etapas](https://github.com/Appmite/RCF-transversal/blob/dev/ENGENHARIA.md), a [conferência de estrutura e temas](docs/revisao-estrutura-temas.md) e os [limites dos meios de prototipação](docs/prototipos/estudio/README.md#o-que-usar-na-próxima-revisão).

[Estudo navegável de composição](docs/prototipos/README.md) · [Nove referências examinadas](docs/referencias-visuais.md). O estudo está em revisão.

Ver o [estudo com seis composições e ensaios do perfil legado](docs/estudo-composicao.md), o [plano hierárquico](TODO.ia.md) e a [matriz de migração](https://github.com/Appmite/RCF-transversal/blob/dev/IMPACTO.md). As possibilidades descritas são metas de projeto. O perfil existente ainda depende de Preact. A compatibilidade completa aguarda comprovação.

A biblioteca mantém o layout, a navegação estrutural e a demo. [Componentes](https://github.com/Appmite/componentes/blob/dev/README.md) recebeu ButtonX e MenuX. Os antigos caminhos seguem congelados até validar a substituição do ciclo entre NavIcon e MenuX. As figuras mostram o uso desses controles para dimensionar a estrutura.

## Compatibilidade e independência tecnológica

O núcleo utiliza contratos Web padrão e permanece framework-agnostic. Integrações nativas ampliam a experiência sem se tornarem dependências arquiteturais; novos adaptadores e providers podem ser adicionados sem alterar o core. A matriz normativa e seus critérios verificáveis estão no [RCF, §3](RCF.md#3-independência-compatibilidade-e-adaptadores) e no [RCF, §12](RCF.md#12-validação-e-critérios-de-aceite).

| Cenário                  | Modos suportados                                                           |
| ------------------------ | -------------------------------------------------------------------------- |
| Vanilla                  | JavaScript, TypeScript e Sass, sem framework                               |
| Vite                     | sem framework, com React ou com Preact                                     |
| Frameworks               | React ou Preact, ambos opcionais                                           |
| DaisyUI                  | com ou sem                                                                 |
| Font Awesome             | com ou sem; fallback por emoji, conteúdo acessível ou implementação manual |
| WebAwesome / Web Awesome | com ou sem; provider/adaptador opcional                                    |
| ZagJS / Zag.js           | com ou sem; adaptador de estado opcional                                   |

Nenhuma integração da tabela é obrigatória. Compatibilidade declarada não pode regredir, e a ausência de cada opcional deve ser validada sem dependência transitiva acidental.

### Perfis oficiais recomendados

- **Principal:** Vite + Preact + ZagJS + Font Awesome + WebAwesome.
- **Alternativo:** Vanilla + Sass + Font Awesome + WebAwesome.

Os perfis são recomendações oficiais, não requisitos de instalação. Cada item continua substituível ou removível conforme o contrato de providers e adaptadores do RCF.

### Formas de integração e demonstração

- consumo direto do core por JavaScript/TypeScript e CSS gerado de Sass;
- adaptadores independentes para React e Preact;
- provider substituível de ícones, com Font Awesome como opção e fallback sem provider;
- provider/adaptador opcional de primitives com Web Awesome;
- adaptador opcional de estado com Zag.js;
- ponte opcional de build com Vite, sem transformar Vite em API pública.

As demonstrações e fixtures independentes da matriz serão materializadas incrementalmente pelas FT-002, FT-003, FT-004 e FT-006, reutilizando casos comuns sem compartilhar dependências opcionais entre cenários.

## 🔷 Arquitetura Geral

### Regiões e referências externas

- ButtonX (referência externa)
- ContentWrapper
- EnclosureContent
- FooterZone
- HeaderBar
- HeaderZone
- MenuX (referência externa)
- NavIcon
- PageZone

### Hierarquia geral

```
[PageZone] // Global Enclosure / V
│
├── [VHStackHeader] // Vertical Stack / V
│   │                 Origin: header
│   │
│   └── [HeaderZone] // Vertical Stack / V
│       │
│       └── [HeaderBar] // Horizontal Stack / H
│           │
│           ├── [LeftZone] // Slot
│           │   │
│           │   └── (ButtonX / MenuX)
│           │       └── (ICO)
│           │
│           ├── [MiddleZone] // Slot
│           │
│           └── [RightZone] // Slot
│
├── [EnclosureContent] // Horizontal Enclosure / H
│   │
│   ├── [HStack-left] // Vertical Stack / V
│   │   │                Origin: nav
│   │   │                Position: Flow
│   │   │
│   │   └── (NavIcon-left) // Vertical / Collapsed
│   │       │
│   │       └── [ButtonX-MenuX-left]
│   │           │
│   │           ├── (ButtonX)
│   │           ├── (MenuX)
│   │           └── (ICO)
│   │
│   ├── [ContentWrapper] // Vertical Stack / V
│   │   │                  Mandatory
│   │   │                  Origin: section
│   │   │
│   │   ├── (PageZone-reference)^ // Overlay reference
│   │   │
│   │   └── [ContentWrapper-components] // AnyComponent+ / V
│   │       │
│   │       ├── (ContentHeader) // AnyComponent
│   │       │                    Origin: header
│   │       │
│   │       ├── (ContentArticle) // AnyComponent
│   │       │                     Origin: article
│   │       │
│   │       └── (ContentFooter) // AnyComponent
│   │                            Origin: footer
│   │
│   └── [HStack-right] // Overlay Stack / V
│       │                Origin: aside
│       │                Position: Absolute
│       │                Anchor: ContentWrapper
│       │                Flow participation: NONE
│       │                Size effect: NONE
│       │
│       └── (NavIcon-right) // Vertical / Expanded
│           │
│           └── [ButtonX-MenuX-right]
│               │
│               └── [ButtonX-MenuX-right-items] // Horizontal / H
│                   │
│                   ├── (ICO-right-left)
│                   │
│                   ├── (Label-right)
│                   │
│                   └── (ICO-right-right)
│
└── [VHStackFooter] // Vertical Stack / V
    │                 Origin: footer
    │
    └── [FooterZone] // Vertical Stack / V
```

### Em designer ASCII:

```
+==========================================================================+
| [PageZone]  (Global Enclosure / Vertical Layout)                         |
|                                                                          |
|  +====================================================================+  |
|  | [VHStackHeader] (V)                                                |  |
|  |                                                                    |  |
|  |  +----------------------------------------------------------------+|  |
|  |  | [HeaderZone] (V)                                               ||  |
|  |  |                                                                ||  |
|  |  |  +----------------------------------------------------------+  ||  |
|  |  |  | [HeaderBar] (H)                                          |  ||  |
|  |  |  |                                                          |  ||  |
|  |  |  | +----------------+ +----------------+ +----------------+ |  ||  |
|  |  |  | | [LeftZone]     | | [MiddleZone]   | | [RightZone]    | |  ||  |
|  |  |  | |                | |                | |                | |  ||  |
|  |  |  | | [ButtonX/      | |                | |                | |  ||  |
|  |  |  | |  MenuX]        | |                | |                | |  ||  |
|  |  |  | |    └── [ICO]   | |                | |                | |  ||  |
|  |  |  | +----------------+ +----------------+ +----------------+ |  ||  |
|  |  |  +----------------------------------------------------------+  ||  |
|  |  +----------------------------------------------------------------+|  |
|  +====================================================================+  |
|                                                                          |
|  +====================================================================+  |
|  | [EnclosureContent] (H)                                             |  |
|  |                                                                    |  |
|  |  +-------------+  +---------------------------------------------+  |  |
|  |  | HStack-left |  | [ContentWrapper] (V)                        |  |  |
|  |  | (V / Flow)  |  |                                             |  |  |
|  |  |             |  |  [PageZone-reference]^                      |  |  |
|  |  | NavIcon     |  |                                             |  |  |
|  |  | Collapsed   |  |  +--------------------------------------+   |  |  |
|  |  |             |  |  | [ContentHeader]                      |   |  |  |
|  |  | +---------+ |  |  | AnyComponent                         |   |  |  |
|  |  | |ButtonX/ | |  |  +--------------------------------------+   |  |  |
|  |  | |MenuX    | |  |                                             |  |  |
|  |  | |  └[ICO] | |  |  +--------------------------------------+   |  |  |
|  |  | +---------+ |  |  | [ContentArticle]                     |   |  |  |
|  |  |             |  |  | AnyComponent                         |   |  |  |
|  |  |             |  |  +--------------------------------------+   |  |  |
|  |  |             |  |                                             |  |  |
|  |  |             |  |  +--------------------------------------+   |  |  |
|  |  |             |  |  | [ContentFooter]                      |   |  |  |
|  |  |             |  |  | AnyComponent                         |   |  |  |
|  |  |             |  |  +--------------------------------------+   |  |  |
|  |  |             |  |                     +---------------------+ |  |  |
|  |  |             |  |                     | [HStack-right]      | |  |  |
|  |  |             |  |                     | ABSOLUTE OVERLAY    | |  |  |
|  |  |             |  |                     |                     | |  |  |
|  |  |             |  |                     | NavIcon (Expanded)  | |  |  |
|  |  |             |  |                     |                     | |  |  |
|  |  |             |  |                     | +-----------------+ | |  |  |
|  |  |             |  |                     | | ButtonX/MenuX   | | |  |  |
|  |  |             |  |                     | |                 | | |  |  |
|  |  |             |  |                     | | [ICO] [Label]   | | |  |  |
|  |  |             |  |                     | |              [ICO]| |  |  |
|  |  |             |  |                     | +-----------------+ | |  |  |
|  |  |             |  |                     +---------------------+ |  |  |
|  |  +-------------+  +---------------------------------------------+  |  |
|  |                                                                    |  |
|  |  HStack-right sobrepõe parcialmente o ContentWrapper.              |  |
|  |  Não participa do fluxo nem modifica suas dimensões.               |  |
|  +====================================================================+  |
|                                                                          |
|  +====================================================================+  |
|  | [VHStackFooter] (V)                                                |  |
|  |                                                                    |  |
|  |  +----------------------------------------------------------------+|  |
|  |  | [FooterZone] (V)                                               ||  |
|  |  +----------------------------------------------------------------+|  |
|  +====================================================================+  |
|                                                                          |
+==========================================================================+
```

### Legenda:

- (A): componente não obrigatório
- [A]: exatamente 1 elemento do tipo A
- [A+]: 1+ elementos (obrigatório)
- [A*]: 0+ elementos (opcional)
- [A/B] ou [A] / [B]: OR (pode ter A, B ou ambos)
- [A^B] ou [A] ^ [B]: XOR (apenas A ou apenas B)
- [AnyComponent]: qualquer componente válido
- [breadcrumbs]: breadcrumb navigation, elemento de navegação contextual em sites e aplicativos.
- //#1: ButtonX/MenuX não podem aparecer sequencialmente fora de NavIcon
- //#2: Componentes empilhados verticalmente
- //#3: empilhados horizontalmente — ocupam, juntos, toda a área horizontal

### Fluxograma de Composição

```mermaid
graph LR
  %% Nó raiz
  P([PageZone])

  %% Subgrupos
  subgraph HeaderZone
      H[HeaderZone]
      T[HeaderBar]
      L[Left Zone]
      M[Middle Zone]
      R[Right Zone]
  end

  subgraph EnclosureContent
      E[EnclosureContent]
      N[Navicon]
      C[ContentWrapper]
  end

  A[AnyContent]

  subgraph Actions
      B[ButtonX]
      X[MenuX]
  end

  F[FootZone]

  %% Hubs invisíveis
  Hub[" "]
  Hub2[" "]

  %% Ligações principais
  P --> H
  P --> E
  P --> F

  %% Header detalhado
  H --> T
  T --> L
  T --> M
  T --> R

  %% EnclosureContent detalhado
  E --> N
  E --> C
  C --> A
  C -.-> P

  N --> Hub2
  Hub2 --> B
  Hub2 --> X

  %% Footer
  F --> A

  %% Convergência única (L, M, R → Hub → A, X, B)
  L --> Hub
  M --> Hub
  R --> Hub
  Hub --> A
  Hub --> X
  Hub --> B
```

## Desenvolvimento

### 🔍 Overflow

- Nenhum componente **usa scroll**.
- Overflow tratado com submenus ou agrupamentos de forma automática pelo próprio componente.

### Estilos

- Efeitos, transições e estados estruturais priorizam CSS/Sass e APIs nativas.
- Estados controlados via CSS puro (`input`, `:checked`, `:has`, `data-*`, `:focus`,...).
- DaisyUI/Tailwind constituem o perfil atual da demo e não são dependências obrigatórias do núcleo.

### Ícones

- Font Awesome e Web Awesome são providers opcionais e substituíveis.
- O perfil atual usa `@fortawesome/react-fontawesome` no adaptador Preact.
- Ícone fornecido como string deve ser normalizado; formato inválido gera `Logger.warn` em desenvolvimento.
- Build local incorpora somente ícones e estilos efetivamente usados.

### Boas práticas

- Mensagens de log/warn/error via `Logger`
- Manutenção git-friendly (evitar breaking changes)
- Comentários
  - Comentários objetivos para mudanças complexas
  - Comentários de uma única linha são preferíveis, exceto quando para jsDoc
  - Manter a documentação jsDoc do topo do código com ajustes mínimos e pontuais quando necessário
- Todos os componentes permitem sobrescrever estilos por classes/tokens do contrato público.
- Acessibilidade (aria-label quando aplicável)
- Performance (zero JS para estado/animações/transições)
- O perfil atual usa `resolveClassName()` para remover duplicidade e resolver conflitos de classes.
- Layout otimizado para modularidade, performance e clareza de estados

### Perfil atual de desenvolvimento e demo

- DaisyUI
- tailwind-merge
- tailwind-variants
- clsx
- TSX
- Preact
- Vite
- TypeScript
- @fortawesome/react-fontawesome

Esse perfil não define dependências obrigatórias do produto, pelo contrário, ele DEVE se manter independente e soberano. A evolução normativa está dividida em FT-002 (núcleo/adaptadores), FT-003 (build/distribuição seletivos) e FT-004 (demo/Pages).

### Comandos canônicos

- `npm run dev-live`: ambiente local configurado.
- `npm run build`: build orquestrado.
- `npm run check`: validação integrada.
- `npm run agent:rcf`: validação da presença/estrutura do RCF.
- `npm run agent:handoff`: regeneração de `handoff.md` a partir de `.agents/continue.ia`.

## Autoria

JeanCarloEM.

## Repositório

<https://github.com/Appmite/Appmite>

## Licença

Mozilla Public License 2.0 — consulte [LICENSE](LICENSE).

## Protótipo editável de conjunto

[Explorar o Estúdio de projetos](docs/prototipos/estudio/README.md) com formulários, calendário, leitura de dados, falha e recuperação em quatro contextos visuais. A prévia não representa uma release.

### Termos dos desenhos e catálogo

O [catálogo de componentes](https://github.com/Appmite/componentes/blob/dev/CATALOGO.md) identifica ButtonX por E001 e MenuX por E003. As grafias VHStackHeader e outras anotações da hierarquia ilustram grupos ou posições. Usar o §2 do [RCF](RCF.md) para os nomes e cardinalidades de contrato. A regra #1 descreve o resultado final da composição. A entrada com ações consecutivas segue a política de agrupamento ou rejeição de §17.1. Nenhuma categoria de controles exige instalar o catálogo inteiro.
