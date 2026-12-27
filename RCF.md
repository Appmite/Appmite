# RCF — AppmiteUI

## 0. Autoridade, finalidade e conformidade

Este RCF especializado está subordinado ao [RCF global da organização Appmite](https://github.com/Appmite/RCF-transversal/blob/dev/RCF.md). Sua leitura, consulta e observância são obrigatórias em toda revisão. Em conflito prevalece o global. A revisão de impacto e as adaptações nos demais repositórios atingidos são condição de conclusão. Esta especificação define o destino e os critérios de aceite. O suporte comprovado depende das evidências indicadas.

Este documento rege a composição estrutural do AppmiteUI. `AGENTS.md` e associados governam a atuação da IA; este arquivo governa o produto. Aplicam-se `AGENTS.md`, `MN-2119`, `MN-DENS`, `MN-PRES`, `MN-REF`, `MN-STATE`, `MN-VAL`, `MN-SCEN`, o cenário `WEB-BROWSER` e a capacidade `WEB-STATIC`.

Fontes consolidadas, já absorvidas por este RCF:

1. requisitos humanos anexados à FT-001, prevalentes no domínio do produto;
2. `assets/ui.svg`, fonte autoritativa da arquitetura visual idealizada, integrante dos contratos dos cabeçalhos prévios;
3. cabeçalhos e contratos públicos de `src/**/*.ts` e `src/**/*.tsx`;
4. `README.md`, configuração, manifests, scripts e comportamento existente conciliável.

Após esta consolidação, fonte, documentação, demo, teste, pacote e artefato DEVEM referenciar este RCF e NÃO DEVEM constituir SSOT paralela. Divergência entre implementação e este documento identifica implementação não conforme; NÃO altera o contrato. Alteração ambígua, regressiva ou interpretativamente arriscada deste RCF exige confirmação humana.

CONTRADIÇÃO DETECTADA: cabeçalhos TS/TSX que qualificam Preact e Vite como `core` vs requisito humano de independência de framework e bundler — Aplicando a regra de maior precedência. Esses cabeçalhos descrevem o adaptador/perfil atual até sua migração e NÃO definem o núcleo normativo.

## 1. Identidade, escopo e raízes

### 1.1 Produto

AppmiteUI é uma biblioteca de layout global para dashboards, sites, blogs e documentação, componível e autoaninhável, destinada a hospedar subaplicativos sem impor framework, bundler, biblioteca visual ou provedor de ícones. O produto fornece geometria, composição, contratos de estado, temas, extensão e adaptadores; NÃO é a aplicação final que decide conteúdo, marca, navegação, telemetria ou regra de negócio do consumidor.

### 1.2 Repositórios e raízes

- **repositório da biblioteca**: este repositório; desenvolve, testa, empacota e demonstra AppmiteUI;
- **repositório consumidor/final**: incorpora AppmiteUI por NPM ou submódulo Git e conserva a decisão final sobre stack, providers, assets e publicação;
- **raiz do repositório**: contém governança, RCF, documentação, manifests, configuração e automação transversal;
- **raiz-fonte**: `src/`; contém implementação da biblioteca e aplicação de demonstração enquanto a segregação física da FT-010 não estiver concluída;
- **raiz da biblioteca atual**: `src/scripts/components/`, estilos associados e utilitários estritamente necessários;
- **raiz da demo atual**: `src/index.html` e `src/scripts/tsx/`;
- **raiz de artefato Web**: `dist/www/`, percebida como `/` na publicação;
- **demais artefatos**: targets declarados em §10, nunca intercambiáveis com `src/` nem com a raiz do repositório.

`modules/jcemTS/`, geradores, testes, configuração de bundler e ferramentas de desenvolvimento NÃO integram automaticamente o runtime público. Código-fonte interno NÃO DEVE vazar para o `/` publicado.

### 1.3 Estado de implementação

TypeScript, TSX e Sass constituem a codificação-fonte padrão. Preact, Vite, DaisyUI, Tailwind, Font Awesome e auxiliares atualmente presentes formam um perfil de desenvolvimento/demo e adaptadores legados, não dependências irremovíveis do produto. As FTs posteriores DEVEM convergir a implementação ao contrato sem breaking change evitável.

## 2. Arquitetura esquelética e composição

TypeScript, TSX e Sass são os formatos-fonte do layout. Transpilar os artefatos de consumo direto conforme G3 e [§15](#15-interoperabilidade-e-apresentação).

### 2.1 Modelo canônico

`assets/ui.svg` define a geometria visual; esta seção define sua semântica verificável:

<img src="assets/ui.svg" alt="Diagrama Layout" style="max-height:30vh;">

#### Notas Explicativas do Diagrama de Interface:

- **Abreviações Taxonômicas:** Os identificadores triliterais no diagrama são abreviações semânticas estritas de nomenclatura (ex: `Btx` = _ButtonX_; `MnX` = _MenuX_).
- **Polimorfismo de Estado do NavIcon:** O componente à direita pertence à mesma classe/tipo conceitual do `NavIcon`, mas é demonstrado em um estado de exibição distinto para ilustrar o comportamento dinâmico do elemento; ele renderiza de forma aberta (expandida) e sobreposta ao `ContentWrapper` — sem paridade de largura com o elemento simétrico à esquerda —, revelando o fundo por transparência conforme o estado literal `'Coll.'` (colapsado) ou `'exp'` (expandido) injetado na propriedade `View`.
- **Filiação Hierárquica:** Os recuos e distâncias de borda exibidos entre componentes pais e filhos servem unicamente como âncoras visuais de filiação estrutural no esquema, não definindo regras mandatórias de _margin_ ou _padding_ de estilização.

```text
PageZone
├─ HeaderZone?                         (pilha vertical)
│  ├─ AnyComponent*
│  └─ HeaderBar*
│     ├─ LeftZone
│     ├─ MiddleZone
│     └─ RightZone
│        └─ AnyComponent | NavIcon | ButtonX | MenuX
├─ EnclosureContent                    (faixa horizontal)
│  ├─ NavIcon?                         (esquerda)
│  ├─ ContentWrapper                   (obrigatório)
│  │  └─ PageZone XOR AnyComponent+
│  └─ NavIcon?                         (direita)
└─ FooterZone?                         (pilha vertical)
```

Um adaptador PODE achatar wrappers no DOM, desde que preserve semântica, ordem, zonas, acessibilidade, geometria e seletores públicos. A ausência de um elemento opcional NÃO altera a posição lógica dos demais.

### 2.2 PageZone

`PageZone` é a unidade raiz e recursiva. DEVE:

- aceitar `HeaderZone` opcional primeiro, `ContentWrapper` obrigatório na região central e `FooterZone` opcional por último;
- materializar `EnclosureContent` como composição de navegação esquerda opcional, conteúdo obrigatório e navegação direita opcional;
- permitir `PageZone` dentro de `ContentWrapper`, formando subaplicativo isolável e autoaninhável;
- exigir, em cada slot de conteúdo, `PageZone` **ou** um ou mais componentes comuns, nunca mistura estrutural ambígua no mesmo slot;
- preservar escopo de classe/dados, tema e configuração de cada subaplicativo sem romper herança deliberada do consumidor;
- rejeitar ou avisar deterministicamente sobre ordem/filho inválido, conforme severidade configurada, sem reordenar conteúdo silenciosamente.

### 2.3 HeaderZone e HeaderBar

`HeaderZone` empilha verticalmente componentes livres e zero ou mais `HeaderBar`. Um `HeaderBar` organiza horizontalmente `LeftZone`, `MiddleZone` e `RightZone`, que juntas ocupam a largura disponível; zona vazia mantém o contrato de alinhamento sem criar conteúdo fictício.

Cada zona aceita componente livre, `NavIcon`, `ButtonX` ou `MenuX`. Sequência de dois ou mais `ButtonX`/`MenuX` fora de `NavIcon` DEVE ser agrupada automaticamente em `NavIcon` ou rejeitada com diagnóstico configurável; item isolado PODE permanecer direto. Busca, título ou extensão equivalente são conteúdo da zona, não pilares novos.

### 2.4 EnclosureContent e ContentWrapper

`EnclosureContent` é horizontal e contém exatamente um `ContentWrapper`, ladeado por até um `NavIcon` à esquerda e outro à direita. `ContentWrapper` ocupa o espaço remanescente, suporta largura plena ou contêiner centralizado e NÃO impõe negócio, roteamento nem framework ao conteúdo.

### 2.5 FooterZone

`FooterZone` é opcional, empilha um ou mais componentes quando presente, adapta altura ao conteúdo e permanece no fluxo normal. PODE alinhar-se ao fim da viewport quando o conteúdo for insuficiente, sem sobrepor o conteúdo ou exigir scroll interno.

### 2.6 NavIcon, ButtonX e MenuX

- `NavIcon` contém um ou mais `ButtonX`/`MenuX`, opera horizontal ou verticalmente e expõe estados `expanded` e `collapsed`. No estado recolhido, preserva ícone e nome acessível; no expandido, apresenta ícone/rótulo conforme configuração.
- Para demonstração e validação, reservar espaço para ação curta, rótulo longo, somente ícone e abertura de painel sem colisão, corte, deformação ou deslocamento do centro. Manter o acionador visível e acessível nos dois estados. A geometria admite conteúdo equivalente fornecido pelo consumidor.
- [componentes](https://github.com/Appmite/componentes/blob/dev/RCF.md) é o único titular da especificação, prototipação, estados, contratos e implementação de ButtonX e MenuX. O acervo existente nestes caminhos está congelado para compatibilidade do perfil legado. Não desenvolver os controles neste repositório.

### 2.7 Overflow e responsividade

Componente da biblioteca NÃO DEVE criar área de scroll própria como solução padrão. Overflow de ações DEVE convergir para agrupamento, menu, recolhimento ou reflow responsivo. A página consumidora conserva scroll documental. Breakpoints mínimos de verificação: `320`, `480`, `768` e `1024` px; dimensões adicionais NÃO PODEM regredir os mínimos.

## 3. Independência, compatibilidade e adaptadores

### 3.1 Núcleo obrigatório

O núcleo público DEVE ser consumível em JavaScript/TypeScript vanilla, sem Vite, React, Preact, Zag.js, Font Awesome, Web Awesome, DaisyUI, Tailwind ou biblioteca equivalente em runtime. Nenhuma API do núcleo PODE expor tipo obrigatório pertencente exclusivamente a essas bibliotecas.

HTML/DOM, CSS e JavaScript padrão constituem o menor denominador de execução no navegador. TypeScript, TSX e Sass são formatos-fonte; o consumidor NÃO DEVE ser obrigado a compilá-los.

### 3.2 Matriz oficial de compatibilidade

A biblioteca DEVE suportar implementação, validação e demonstração nos cenários abaixo. “Com” significa integração nativa opcional por adaptador/provider; “sem” significa funcionamento do núcleo sem a instalação, importação ou dependência transitiva da integração.

| Eixo                     | Cenários obrigatoriamente suportados         | Papel arquitetural                                                      | Obrigatoriedade                                                                                |
| ------------------------ | -------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Vanilla                  | JavaScript, TypeScript e Sass, sem framework | consumo direto do core e estilos/tokens                                 | base portátil; framework e bundler proibidos como requisito                                    |
| Vite                     | sem framework; com React; com Preact         | ferramenta opcional de desenvolvimento, build e ponte para hooks comuns | opcional; nunca contrato do core                                                               |
| Framework                | com React; sem React; com Preact; sem Preact | adaptadores independentes de renderização                               | opcionais e mutuamente dispensáveis                                                            |
| DaisyUI                  | com DaisyUI; sem DaisyUI                     | integração visual de classes/tokens                                     | opcional; nunca requisito funcional ou estilístico mínimo                                      |
| Font Awesome             | com Font Awesome; sem Font Awesome           | provider de ícones                                                      | opcional e substituível; sem provider admite emoji, conteúdo acessível ou implementação manual |
| WebAwesome / Web Awesome | com Web Awesome; sem Web Awesome             | provider/adaptador de primitives Web Components quando aplicável        | opcional e substituível; proibido como dependência obrigatória                                 |
| ZagJS / Zag.js           | com Zag.js; sem Zag.js                       | adaptador opcional de máquinas de estado e interação                    | opcional e substituível; estado básico permanece nativo                                        |

WebAwesome (https://github.com/shoelace-style/webawesome) e ZagJS DEVEM permanecer expressamente presentes nesta matriz; remoção ou redução a dependência implícita constitui regressão normativa. Cada cenário “sem” DEVE ser provado em ambiente independente, sem resolução acidental por `node_modules` compartilhado.

Compatibilidade PODE ser ampliada para novas bibliotecas por novo adaptador/provider, sem alteração do núcleo. Compatibilidade declarada NÃO DEVE ser retirada, bloqueada ou tornada mutuamente exclusiva sem versão principal, migração, fallback e autorização normativa. Adaptador não selecionado NÃO DEVE entrar no artefato do consumidor.

### 3.3 Defaults e decisão do consumidor

Quando um recurso visual exigir ícone ou primitive e o consumidor não fornecer provider, não optar por ausência e não declarar implementação manual, o perfil de conveniência PODE recomendar/usar Font Awesome para ícones e Web Awesome para primitives aplicáveis. Esses defaults:

- DEVEM ser explicitamente substituíveis e desativáveis;
- NÃO DEVEM contaminar o núcleo nem targets que não os selecionem;
- DEVEM falhar com diagnóstico acionável quando o target não puder resolvê-los;
- NÃO DEVEM baixar recurso em runtime sem política/configuração autorizativa.

React, Preact e Vite NÃO são defaults funcionais do núcleo. A demo PODE adotar um adaptador como caso demonstrativo, mas DEVE provar também o consumo vanilla.

### 3.4 Perfis oficiais recomendados

São recomendações oficiais de composição, não dependências obrigatórias, defaults irremovíveis nem condição de suporte:

1. **perfil recomendado principal**: Vite + Preact + ZagJS + Font Awesome + WebAwesome;
2. **perfil recomendado alternativo**: Vanilla + Sass + Font Awesome + WebAwesome.

Todo item desses perfis DEVE poder ser removido ou substituído conforme a matriz da §3.2. O perfil principal prioriza desenvolvimento integrado e interação coordenada; o alternativo prioriza consumo direto com menor camada de ferramenta. Nenhum perfil altera a precedência da configuração do consumidor nem autoriza acoplamento do core.

### 3.5 API e compatibilidade

Exports públicos DEVEM ser classificados em `core`, `adapter`, `provider`, `theme` ou `utility`. Alteração de nome, tipo, ordem, semântica, seletor público, atributo `data-*` ou estrutura observável exige transição versionada. Alias compatível DEVE permanecer durante a janela declarada e emitir aviso somente em desenvolvimento.

## 4. Extensão, hooks e configuração

### 4.1 Pontos de extensão

Consumo por NPM e por submódulo Git DEVE expor mecanismos equivalentes para:

- selecionar adaptador de renderização;
- fornecer factory/renderer de elemento;
- fornecer ícones e primitives;
- resolver classes/tokens/temas;
- observar ou controlar expansão, menu, foco e navegação;
- validar filhos/composição;
- transformar ou excluir assets no build;
- definir base URL, CDN, target e modo offline;
- adicionar adaptador sem alterar o núcleo.

Hook DEVE declarar nome, fase, entrada, saída, ordem, sincronismo, erros e efeito. Hook de consumidor NÃO DEVE mutar fonte versionada nem depender de Vite; plugin Vite é somente uma ponte para o contrato comum.

### 4.2 Configuração central

Configuração de produto DEVE residir sob `config/`, possuir schema/versionamento e ser a única fonte mutável para providers, targets, URLs, modo de assets, tema default, validação e hooks. `config/core.json` permanece configuração operacional da governança e NÃO DEVE receber negócio do AppmiteUI.

A FT-002 DEVE materializar um manifesto de produto e seu schema sob `config/`. Precedência de consumo: opção explícita da API/CLI → ambiente declarado de build → manifesto do consumidor → manifesto/default da biblioteca. Default compilado DEVE conter somente o subconjunto necessário ao target.

### 4.3 Isolamento de subaplicativos

Cada `PageZone` aninhado DEVE aceitar escopo/configuração própria. Herança de tema, providers e hooks ocorre somente quando não houver override local. Identidades de controles, menus e dados DEVEM ser únicas por escopo; evento de uma subaplicação NÃO DEVE alterar outra sem vínculo explícito.

## 5. Estilo, tema e interação

### 5.1 Fonte e saída

Sass é a fonte de estilo padrão. Custom Properties constituem o contrato temático de runtime. DaisyUI, Tailwind, Tailwind Variants, Tailwind Merge e `clsx` PODEM auxiliar adaptadores/build, mas classe pública e funcionamento mínimo NÃO DEVEM exigir que o consumidor instale essas ferramentas.

Classes adicionais do consumidor DEVEM ser aceitas. Resolução de classes DEVE preservar intenção explícita, remover duplicidade/conflito determinístico e emitir warning de desenvolvimento quando houver perda relevante.

### 5.2 Estados

Hover, active, focus, checked, expanded/collapsed, transição e animação DEVEM priorizar CSS, atributos semânticos e estado nativo. JavaScript só entra quando coordenação, acessibilidade ou estado não forem expressáveis com segurança. Ausência/falha de JavaScript opcional NÃO DEVE destruir estrutura ou conteúdo essencial.

### 5.3 Temas

Aplicar o [contrato de migração e retorno da FT-015](docs/contrato-migracao-temas.md). A estrutura da FT-013 delimita as regiões. A raiz de documento exige adesão do proprietário e a entrada incorporada preserva o restante da página. Antes de promover uma tradução, comparar tipo, função, leitura e efeito na versão suportada. Não publicar nome determinado pela ordem de descoberta.

Aplicar o [contrato de temas](https://github.com/Appmite/RCF-transversal/blob/dev/TEMAS.md) à FT-015. Apenas os dois padrões e seus modos integram o projeto. A agregação por target do §6 abrange somente recursos do produto. Cada tema adicional é um arquivo CSS externo independente, com ambos os modos, sob gestão do consumidor. Preservar as propriedades públicas alcançáveis mesmo na ausência desse arquivo durante o build. Os padrões de produto sob §4 não armazenam temas do consumidor.

A biblioteca e a demo DEVEM demonstrar cada composição nas quatro combinações de tema e modo de G5, com escopo próprio por subaplicativo. O alternador da demo DEVE usar ícone compreensível, nome acessível, foco visível, clique/toque e `aria-pressed` ou semântica equivalente. Preferência do consumidor define persistência; ausência de autorização NÃO permite cookie/storage implícito.

### 5.4 Acessibilidade

Componentes DEVEM preservar HTML semântico, navegação por teclado, ordem de foco, nome/estado acessível, contraste, redução de movimento e alvo adequado a toque. A composição deve preservar a semântica, os vínculos e o foco dos controles recebidos, conforme os contratos do titular.

## 6. Build e transpilação seletiva

### 6.1 Princípio

Transpilação DEVE ser agressiva na redução, nunca na compatibilidade contratada. Cada target contém somente código, estilo, token, ícone, fonte, provider, adaptador e configuração efetivamente alcançáveis pelo entrypoint selecionado. Tree-shaking e eliminação de código morto DEVEM ser verificáveis; importar um componente NÃO PODE incorporar a demo ou todos os adapters.

### 6.2 Ícones e estilos

Quando Font Awesome ou provider equivalente for incorporado localmente:

- incluir somente ícones efetivamente referenciados ou declarados em allowlist do consumidor;
- incluir somente estilos necessários a esses ícones e componentes;
- escolher SVG, sprite ou font pelo menor custo total medido para a aplicação final, não por conveniência deste repositório;
- impedir geração integral silenciosa por uso dinâmico; referência não analisável exige manifesto explícito ou fallback configurado.

CSS DEVE ser particionável por componente/tema e agregável por target. Estilo não utilizado NÃO DEVE integrar a publicação.

### 6.3 CDN, cache e offline

Asset compartilhado online DEVERIA usar URL versionada e cacheável quando CDN homologada reduzir custo; quando local for menor/mais rápido ou exigido, DEVE ser emitido uma única vez por artefato e referenciado, não replicado por página. Bundle offline incorpora apenas assets necessários. A aplicação final decide entre CDN, local e manual mediante configuração central.

### 6.4 Reprodutibilidade e licenças

Build limpo e repetido com mesmas entradas/lock/configuração DEVE produzir saída semanticamente idêntica. Dependência e asset publicados exigem licença compatível e rastreável. Todo código-fonte e artefato comentável DEVEM preservar/injetar o cabeçalho de autoria/licença definido pelos metadados reais do repositório, sem inferir dado ausente.

## 7. Demo, testes visuais e GitHub Pages

### 7.1 Demo canônica

O repositório DEVE possuir demo abrangente que execute os mesmos fixtures/casos usados pela validação visual. Deve cobrir, no mínimo:

- esqueleto completo de `assets/ui.svg`;
- HeaderZone com múltiplos HeaderBar e componentes livres;
- zonas esquerda, central e direita vazias e preenchidas;
- NavIcon esquerdo/direito, vertical/horizontal, expandido/recolhido;
- ButtonX com texto, ícone esquerdo, direito, ambos e somente ícone;
- MenuX, agrupamento automático e overflow;
- PageZone aninhado com configuração herdada e sobrescrita;
- conteúdo curto/longo, responsividade mínima e ausência de scroll interno;
- temas claro/escuro, teclado, foco e redução de movimento;
- vanilla e adaptadores opcionais suportados.

### 7.2 Página pública

O target www mantém a demo de layout e seus casos compartilhados com os testes. O [site institucional](https://github.com/Appmite/site/blob/dev/RCF.md) apresenta identidade, propósito e links reais. O [portal](https://github.com/Appmite/docs_site/blob/dev/RCF.md) recebe instalação, uso e referência de arquitetura. O [canal estático](https://github.com/Appmite/cdn/blob/dev/RCF.md) recebe artefatos homologados. As publicações via GitHub Pages preservam a apresentação profissional, leve e acessível e a demonstração integral, sem segunda fonte de casos.

Artefato Pages DEVE ser estático, autônomo, responsivo, sem `src/`, testes, sourcemaps públicos não autorizados, ferramenta de desenvolvimento ou dependência não usada. Base path, `CNAME`, links e assets DEVEM funcionar no endereço publicado.

### 7.3 Tema da demo

Demo e página pública DEVEM oferecer alternância claro/escuro com ícone sol/lua ou equivalente, contraste e acessibilidade. Os dois temas, cada um em claro e escuro, DEVEM cobrir todos os casos. Uma captura isolada não substitui a validação funcional.

## 8. API operacional, scripts e publicação

Scripts existentes de `AGENTS.md` DEVEM ser reutilizados. `package.json` é API operacional pública e DEVE convergir aos comandos universais aplicáveis:

- `dev-live`: servidor configurado por `config/core.json`, atualmente `http://127.0.0.1:4000`, com watch;
- `build`: orquestra targets aplicáveis sem expor Vite como contrato público;
- `check`/`test`: validam RCF, tipos, unidade, integração, artefatos e demo;
- `publish`: publicação de conteúdo/demo, nunca release;
- `release`: versão, pacote, tag e release da biblioteca;
- `update:agents`: atualização da governança, fora do domínio do produto.

Comando especializado DEVE reutilizar orquestrador comum; configuração de Vite permanece detalhe interno. Publicação Pages e publicação NPM são capacidades distintas, idempotentes e rastreáveis. Link NPM e metadados de pacote só PODEM anunciar pacote efetivamente publicado.

## 9. Indexador

Geradores de import map, metadados de tipos, catálogo de componentes e conjunto de ícones são indexadores de build, nunca runtime obrigatório. DEVEM:

- ler somente roots/entradas declarados pela configuração do target;
- produzir saída determinística sob diretório gerado ignorado ou no artefato correspondente;
- registrar origem e hash quando necessário à reprodução;
- falhar diante de referência dinâmica não resolvida que possa causar asset ausente;
- excluir demo, teste, story, build anterior e dependência não selecionada;
- operar com path Windows/Linux e sem depender do cwd implícito;
- NÃO escrever em fonte manual nem converter índice em SSOT.

`scripts/generate-fontawesome.ts`, `scripts/generate-type-metadata.ts`, `scripts/genImportMap.ts` e equivalentes DEVEM convergir a este contrato na FT-003.

## 10. Dist

### 10.1 Targets

A distribuição DEVE separar, no mínimo:

| Target     | Conteúdo                                                                     | Proibições                                        |
| ---------- | ---------------------------------------------------------------------------- | ------------------------------------------------- |
| `lib`      | núcleo framework-agnostic, tipos, CSS/tokens mínimos e exports selecionáveis | demo, bundler, adapter não importado              |
| `adapters` | entradas independentes por React, Preact, Zag.js, providers e integrações    | dependência obrigatória no `core`                 |
| `www`      | página/demo estática para Pages                                              | fonte interna, teste, ferramenta, pacote completo |
| `bundle`   | composição autocontida explicitamente solicitada                             | asset não usado, rede indispensável não declarada |
| `offline`  | subconjunto autônomo sem rede                                                | CDN indispensável, recurso de desenvolvimento     |

Paths físicos definitivos DEVEM ser declarados na configuração do build e espelhados em `package.json`; `dist/www/` permanece o target Web atual. Um target NÃO DEVE reutilizar saída residual de outro.

### 10.2 Pacote

Pacote NPM DEVE declarar nome real, descrição AppmiteUI, versão, licença MPL-2.0, repositório, exports condicionais, tipos, arquivos publicados, peers opcionais e `sideEffects` preciso. Framework/provider opcional DEVE ser peer/entry separado, nunca dependência silenciosa do núcleo. Instalação limpa do tarball é critério de aceite.

## 11. Observabilidade, erros e segurança

Aplicar integralmente C1.1 dos [contratos globais](https://github.com/Appmite/RCF-transversal/blob/dev/CONTRATOS.md), que recebeu este §11. Para o layout indicar a região e a regra de composição afetadas sem serializar os filhos, seus valores ou a configuração recebida. Preservar a árvore válida quando uma extensão opcional falhar. Uma ligação hierárquica inválida não concede autoridade por fallback.

## 12. Validação e critérios de aceite

Cada alteração DEVE executar validação proporcional e registrar evidência na FT. Aceite global exige:

1. **norma**: `agent:rcf`, referências, RCF/README/memória sincronizados;
2. **tipos**: TypeScript estrito e declarações públicas sem tipos de framework no core;
3. **unidade**: composição, props, aliases, classes, hooks e erros;
4. **matriz de consumo**: Vanilla JavaScript/TypeScript/Sass sem framework; Vite sem framework, com React e com Preact; React e Preact sem Vite quando tecnicamente aplicável; com e sem DaisyUI, Font Awesome, WebAwesome e ZagJS; ausência explícita de cada opcional e fallback sem provider de ícones;
5. **build**: target limpo, tree-shaking, conteúdo/bytes, licenças, headers e reprodutibilidade;
6. **visual**: `assets/ui.svg`, [variantes](docs/variantes.svg), dois temas em claro e escuro, 320/480/768/1024 px, foco, teclado, toque, overflow e PageZone aninhada em contêiner estreito;
7. **pacote**: `npm pack --dry-run`, instalação em consumidor limpo e submódulo Git;
8. **Pages**: HTML/asset real renderizado no servidor local e, após publicação autorizada, URL remota;
9. **não regressão**: exports, seletores, estados, adapters e contratos já declarados.

Build verde sem inspeção do artefato/renderização NÃO comprova aceite. Compatibilidade declarada só é considerada implementada quando fixture independente passa sem dependência transitiva indevida.

## 13. Documentação e rastreabilidade

`README.md` apresenta o produto e referencia este RCF; NÃO repete integralmente regras. Cabeçalho TS/TSX descreve o componente e referencia as seções aplicáveis, sem chamar adapter atual de core. `assets/ui.svg` DEVE permanecer versionado e qualquer alteração de geometria exige atualização concomitante deste RCF, fixtures, demo e validação visual.

Toda mudança de requisito, API, arquitetura, target, provider, demo ou publicação DEVE sincronizar RCF, implementação, teste, configuração, README, `.agents/continue.ia` e `handoff.md` aplicáveis na mesma FT.

Na fase de projeto sincronizar o contrato, as provas previstas, as dependências e o estado documental. A obrigação de atualizar os artefatos funcionais na mesma FT permanece aberta até sua execução autorizada. Não antecipar implementação para encerrar uma divergência documental nem marcar a FT funcional concluída porque a especificação avançou.

## 14. Evolução por Frentes de Trabalho

Aplicar a [ordem de engenharia](https://github.com/Appmite/RCF-transversal/blob/dev/ENGENHARIA.md) às fases técnicas do [plano de adequação](docs/adequacao-rcf-agents.md). As frentes abaixo introduzem o plano e não o esgotam. O conjunto visual e a revisão integral correspondente têm decisões de aprovação distintas. Antes da UI de produção exigir ambas e autorização de execução. A migração exige preservar o consumidor anterior, homologar o corte da FT-041 e só depois aceitar globalmente na FT-040.

- **FT-001 — Consolidação normativa do RCF**: absorver fontes, resolver conflitos, criar esta SSOT e sincronizar documentação/estado.
- **FT-002 — Núcleo portátil e contratos de extensão**: separar core/adapters/providers, centralizar configuração e provar consumo sem framework/bundler.
- **FT-003 — Build seletivo e distribuição eficiente**: materializar targets, tree-shaking, assets seletivos, pacote e validação de artefato.
- **FT-004 — Demo profissional e GitHub Pages**: compartilhar fixtures com testes, completar casos/temas e publicar o target estático validado.
- **FT-005 — Correção normativa da estratégia de compatibilidade**: explicitar matriz com/sem, papéis, perfis recomendados e proibição de dependências obrigatórias.
- **FT-006 — Matriz independente de ambientes compatíveis**: materializar fixtures e demonstrações isoladas para todos os cenários oficiais.

FT posterior NÃO PODE antecipar decisão incompatível com dependência anterior. Cada etapa funcional exige validação, atualização da memória e commit próprio; conclusão de FT exige todos os critérios correspondentes e convergência Git definida por `AGENTS.md`.

## 15. Interoperabilidade e apresentação

O [anexo global de G2 e G3](https://github.com/Appmite/RCF-transversal/blob/dev/INTEROPERABILIDADE.md) recebeu integralmente o antigo §15 e a nota 1 sobre CSS/Sass. Aplicação obrigatória à matriz de §3, aos adaptadores e às saídas. A apresentação de componentes internos obedece a G3. A liberdade interna de terceiros não autoriza vazamento de estilos sobre o layout.

## 16. Composição configurável e limites

A unidade de composição é a região com identidade estável no escopo do pai. A configuração DEVE admitir ordem explícita, conteúdo próprio ou externo, agrupamento, alinhamento, distribuição, dimensões intrínsecas, limites, visibilidade, expansão, recolhimento e transição responsiva. A mesma entrada e contexto devem produzir a mesma árvore sem mutar o objeto de origem. Propriedade omitida herda o valor permitido do pai e, na ausência dele, o padrão documentado. Sobrescrita local não escreve no pai. Configuração inválida exige diagnóstico com caminho e regra, sem correção silenciosa.

O XOR de §2.2 incide por slot. Uma página inteira pode ser filha ou um conjunto de componentes pode preencher a região. Um componente de montagem pode expor regiões independentes para duas subaplicações, respeitando o XOR em cada região. Não introduzir segundo ContentWrapper irmão nem supor uma janela global por filho. O encaixe de painel, redimensionamento por arraste, persistência e roteamento pertencem a extensões ou ao consumidor. O layout preserva ordem de leitura, espaço disponível, acesso ao conteúdo e fronteiras de escopo.

Distinguir posição visual de autoridade operacional. A participação no protocolo hierárquico é explícita. O [plano de comunicação e autoridade](TODO.ia.md) permanece integral, incluindo nós folha, descoberta, cache, ciclo de vida, monitoramento, encerramento, recuperação e matriz de perfis. Identificar pai, filho e vínculo antes de propagar mensagens. Recusar ciclos, comando sem autoridade, identidade ambígua ou resposta expirada. Uma falha local não concede controle de irmãos. [Boothtml](https://github.com/Appmite/boothtml/blob/dev/RCF.md) pode comunicar a prontidão inicial sem assumir a árvore de composição ou o controle após a entrega.

A [galeria de casos](docs/estudo-composicao.md) é ilustrativa. O diagrama de §2.1 ancora a geometria de referência, sem impor aparência, conteúdo, dimensões fixas ou catálogo fechado. Preservar composições não convencionais. Cada nova variante deve declarar regiões opcionais, transformação sob restrição de espaço e caso negativo. A demonstração não dispensa os ensaios de §12 e a aprovação de G5.

## 17. Fronteiras verificáveis

Aplicar o [mapa de contratos e migração](docs/fronteiras.md) ao layout. Vincular C1, C2 e C4 globais à árvore e às intenções por escopo, C3, C6 e C7 à [galeria e ao protótipo](docs/prototipos/README.md), C5 à preservação de associação e ordem dos controles hospedados e C8 às entradas por perfil. O [ensaio de 484 combinações](docs/estudo-composicao.md) fundamenta a ordem de §2 e evidencia uma violação de §16. Bloquear remoção de caminhos até comprovar preservação da entrada, seleção independente e compatibilidade. Nenhuma parte deste mapa cria suporte publicado.

### 17.1 Revisão de composição

No [protocolo de G5](https://github.com/Appmite/RCF-transversal/blob/dev/PROTOTIPACAO.md), identificar o quadro de conjunto e contrastar a região com os [tipos e valores verificados](docs/inventario.md). Em cada transformação preservar ordem lógica, foco recuperável, identidade de cada subaplicação e saída da superfície bidimensional. A [comparação visual de áreas amplas e estreitas](docs/adaptacao.svg) fornece casos de ensaio. Interceptar o caso inválido antes de publicar a árvore, incluindo o XOR interno. A classe de interesse do consumidor não pode desaparecer silenciosamente. Ao agrupar um descritor, identificar seu tipo explicitamente e manter um caminho de compatibilidade para o reconhecimento legado. Não decidir a natureza de um componente desconhecido somente pela presença de onClick.

#### Escolhas mínimas e direção

Seguir o [percurso de composição e aceitação visual](docs/contrato-visual.md). O exemplo mínimo não exige tema, provedor, roteador ou registro de todas as regiões opcionais. Para cada perfil, declarar a política de §2.3 antes da montagem. Na composição assistida, agrupar a sequência sem alterar a entrada ou trocar as ações de ordem. No modo estrito, rejeitar a ambiguidade antes de qualquer efeito. Não fundir duas sequências separadas por conteúdo livre nem agrupar outra vez dentro de NavIcon.

Preservar coordenadas físicas explicitamente contratadas no perfil legado. No contrato lógico, início e fim seguem a direção local. A correspondência de nomes legados com o novo perfil exige mapeamento declarado, optativo e versionado. Recusar atribuições contraditórias para a mesma região. Posicionamento não altera a ordem lógica de leitura nem o titular do estado. Testar pai LTR com filho RTL e o inverso, inclusive recolhimento e retorno de foco. Limitar a folha de documento ao perfil expressamente escolhido. O consumo de uma região não pode aplicar reset ao hospedeiro.

### 17.2 Regiões para temas plenos

Consolidar a estrutura da FT-013 antes de fixar os pontos de apresentação da FT-015. Para cada perfil publicar quais regiões lógicas têm representação estilizada estável, onde começa um novo escopo e quais arranjos são possíveis sem mudar o HTML. Um adaptador que achata regiões precisa demonstrar as mesmas capacidades anunciadas. Sem essa prova, restringir o suporte declarado. A árvore de §2 permanece sob controle do layout.

| Região | Liberdade de composição | Condição de recusa |
|---|---|---|
| PageZone | malha local, largura útil, intervalos e fundos | aplicar reset ao documento, invadir filho com base própria ou alterar escolha de outra raiz |
| HeaderZone e HeaderBar | distribuir as zonas existentes em uma ou mais faixas, ajustar alinhamento e espaço | mover comando para outro grupo lógico, trocar ordem de teclado ou ocultar ação sem acesso equivalente |
| EnclosureContent e NavIcon | dimensionar laterais, ajustar margem e apresentação dos estados permitidos | simular expansão só por aparência, introduzir sobreposição que bloqueia saída ou substituir gestão de foco |
| ContentWrapper | área disponível e limites de leitura no contêiner real | mudar o XOR, inserir região ausente ou atravessar a fronteira de composição recursiva |
| FooterZone | ritmo, separadores e empilhamento das partes já presentes | cobrir foco, reordenar leitura ou exigir rodapé onde foi omitido |

Ensaiar a mesma instância larga, estreita e aninhada com conteúdo já editado. Trocar identidade e modo nos dois sentidos e retirar a folha. Verificar o mesmo nó de foco, valores, vínculos, posição recuperável e retorno após fechar painel deslocado. Consultar [reuso por componente](https://github.com/Appmite/componentes/blob/dev/REUTILIZACAO.md) para conteúdo hospedado. O layout fornece contexto, não redefine estados ou partes privadas de controles.
