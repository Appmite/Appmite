# Inventário de composição · revisão 03

Caracterização dos módulos preservados, sem declarar uma API publicada. A nomenclatura do perfil Preact permite comparar a futura migração. Propriedade sem valor mostrado na coluna de entrada não recebe padrão na desestruturação. Tipo herdado, validação, valor calculado e efeito observado precisam ser lidos separadamente.

## Método e alcance

No [grafo de origem](https://github.com/Appmite/Appmite/tree/7f70442/src/scripts/components), usar TypeScript 5.9.3 em memória para ler cada TSX, localizar declarações exportadas, o primeiro argumento da função de mesmo nome e as chaves de variants das chamadas tv. Os tipos abaixo são transcrições de referência, sem corpo de função. As opções de estilos incluem chaves internas e não ampliam o contrato público.

Usar o [ensaio DOM](https://github.com/Appmite/Appmite/blob/dev/docs/ensaio-dom.md) com os dez módulos reexportados da mesma entrada virtual. Montar cada combinação em uma div nova, registrar a sequência de tag e className de todos os elementos descendentes em ordem documental e desmontar. Assinatura é essa sequência completa, sem valores de formulário ou outros atributos. Zero exceções de montagem no recorte de 400 casos deste titular. A contagem de assinaturas distintas não mede aparência, acessibilidade, comportamento nem paridade sem JS. Referências numéricas remetem à [revisão visual 02](https://github.com/Appmite/Appmite/blob/dev/docs/prototipos/estudio/README.md).

## PageZone

Página e regiões laterais. [Fonte](../../src/scripts/components/PageZone/PageZone.tsx) · Quadros 01–03.

`export interface IPageZone extends Omit<JSX.HTMLAttributes<HTMLElement>, 'size'>, VariantProps<typeof PageZoneVariants> { escopo?: string; classPart?: string; left?: INavIcon; right?: INavIcon; }`

**Entrada da função** — `escopo = 'pagezone'`, `classPart = ''`, `className`, `variant = 'normal'`, `size = 'md'`, `shadow = 'none'`, `compact = false`, `children`, `left`, `right`, `...props`.

**PageZoneVariants** — variant (normal, border, shadow, glass, ghost) · size (xs, sm, md, lg, xl) · shadow (none, sm, md, lg, xl, 2xl) · compact (true, false).

300 combinações de variante, tamanho, sombra e compacto com um ContentWrapper contendo Centro. Foram 300 assinaturas. Não inferir que todos os estilos existem no CSS.

A mesma chave e posição devem preservar a identidade do consumidor. Conferir página dentro de página e alteração de left e right por referência.

## HeaderZone

Conjunto de faixas superiores. [Fonte](../../src/scripts/components/HeaderZone/HeaderZone.tsx) · Quadros 01–03.

`export interface IHeaderZone extends Omit<ISectionWrapperBase, 'as' | 'stack'> { }`

**Entrada da função** — `escopo = 'header'`, `shadow = true`, `container = false`, `debug = false`, `children`, `...props`.

Quatro combinações de shadow e container com texto. Quatro assinaturas. A ocorrência de avisos por não incluir HeaderBar é independente da montagem.

O elemento base recebe header e stack. Conferir foco e altura em duas barras empilhadas.

## HeaderBar

Distribuição de título, busca e ações. [Fonte](../../src/scripts/components/HeaderBar/HeaderBar.tsx) · Quadros 01, 02.

`export type TBarItem = TButtonX | IMenuX | INavIcon;`

`export interface IHeader extends Omit<JSX.HTMLAttributes<HTMLElement>, 'size'> { classPart?: string; left?: (TBarItem | JSX.Element)[]; center?: (TBarItem | JSX.Element)[]; right?: (TBarItem | JSX.Element)[]; searchComponent?: JSX.Element; titleAlign?: 'left' | 'center' | 'right'; variant?: 'normal' | 'sticky' | 'ghost' | 'bordered'; size?: TUISizes; shadow?: TUIShadow; compact?: boolean; escopo?: string; }`

**Entrada da função** — `classPart = ''`, `left = []`, `center = []`, `right = []`, `searchComponent`, `titleAlign = 'left'`, `variant = 'normal'`, `size = 'sm'`, `shadow = 'none'`, `compact = false`, `escopo = 'header'`, `className`, `...props`.

24 combinações de titleAlign (left, center, right), variant (normal, sticky, ghost, bordered) e compact. Cada lado recebeu um span e a busca recebeu um input. Oito assinaturas. titleAlign é retirado das propriedades sem uso observado no corpo da função.

Anunciar somente alinhamento demonstrado. Centralizar geometricamente com laterais desiguais e verificar que o título não esconde a busca.

## EnclosureContent

Corpo gerado entre faixas. [Fonte](../../src/scripts/components/EnclosureContent/EnclosureContent.tsx) · Quadros 01–03.

`export interface IEnclosureContent { navLeft?: ComponentChildren; navRight?: ComponentChildren; children: ComponentChildren; }`

**Entrada da função** — `navLeft`, `navRight`, `children`.

Quatro combinações de ausência e presença de aside em navLeft e navRight com texto ao centro. Quatro assinaturas.

Conferir se a ordem esquerda, conteúdo e direita preserva leitura quando as laterais migram para sobreposição.

## ContentWrapper

Região central. [Fonte](../../src/scripts/components/ContentWrapper/ContentWrapper.tsx) · Quadros 01, 03.

`export interface IContentWrapper extends ISectionWrapperBase { }`

**Entrada da função** — `escopo = 'content'`, `stack = false`, `shadow = false`, `container = false`, `className`, `wrapperClass`, `...props`.

Oito combinações de shadow, container e stack com um texto. Oito assinaturas. A interface herda ISectionWrapperBase.

Verificar a classe externa, a classe interna e a exclusividade entre página e coleção no mesmo espaço.

## SectionWrapperBase

Seção e invólucro interno. [Fonte](../../src/scripts/components/SectionWrapperBase/SectionWrapperBase.tsx) · Quadros 03, 04.

`export interface ISectionWrapperBase extends Omit<JSX.HTMLAttributes<HTMLElement>, 'className'> { stack?: boolean; shadow?: boolean; container?: boolean; escopo?: string; className?: string | (() => string); wrapperClass?: string | (() => string); debug?: boolean; as?: any; }`

**Entrada da função** — `as = 'section' as T`, `stack = false`, `shadow = true`, `container = false`, `escopo = 'section'`, `className`, `wrapperClass`, `debug = false`, `children`, `...props`.

**sectionVariants** — stack (true, false) · shadow (true, false) · container (true, false).

Oito combinações de stack, shadow e container com texto. Oito assinaturas.

Restringir as a uma tag permitida. A troca de dados não deve recriar identidade de negócio.

## FooterZone

Faixa final opcional. [Fonte](../../src/scripts/components/FooterZone/FooterZone.tsx) · Quadros 01, 16.

`export interface IFooterZone extends Omit<ISectionWrapperBase, 'as' | 'stack'> { }`

**Entrada da função** — `escopo = 'footer'`, `shadow = true`, `container = false`, `debug = false`, `children`, `...props`.

Quatro combinações de shadow e container com texto. Quatro assinaturas.

A base recebe footer e stack. Testar remoção, teclado virtual e conteúdo maior que a área disponível.

## NavIcon

Grupo de ações e navegação. [Fonte](../../src/scripts/components/NavIcon/NavIcon.tsx) · Quadros 01–03.

`export interface INavIcon extends Omit<JSX.HTMLAttributes<HTMLDivElement>, 'className'> { itens: TItemX[]; escopo?: string; menuId?: string; ulClass?: string | (() => string); wrapperClass?: string | (() => string); opened?: boolean; orientation?: 'vertical' | 'horizontal'; behavior?: 'toolbar' | 'menu' | 'header'; className?: string | (() => string); as?: any; compact?: boolean; collapsible?: boolean; }`

**Entrada da função** — `as = 'div'`, `menuId`, `escopo = 'global_menu'`, `itens`, `ulClass`, `wrapperClass`, `opened = true`, `orientation = 'vertical'`, `behavior = 'toolbar'`, `className`, `compact = false`, `collapsible = false`, `...props`.

**navIconVariants** — behavior (toolbar, menu, header) · orientation (vertical, horizontal) · opened (true, false) · compact (true, false) · collapsible (true, false).

48 combinações de behavior, orientation, opened, compact e collapsible com uma entrada de kind button e caption Um. Foram 48 assinaturas.

Confirmar que recolher mantém o acesso às ações e que o identificador do grupo não determina o formulário do painel. A associação do menu precisa ser explícita.

## Agrupamento verificado na HeaderBar

Montar na faixa esquerda um descritor com caption Um e onClick inerte. Um descritor produziu um NavIcon. Dois contíguos produziram um só grupo. Os mesmos descritores separados por um span Divisor produziram dois grupos, na ordem Um, Divisor, Um. Um objeto apenas com caption e sem onClick, itens ou VNode não produziu grupo nem texto. Esse caso de fronteira exige diagnóstico no perfil estrito. A declaração de um item precisa ser inequívoca antes do agrupamento.

A [especificação dos dois controles](https://github.com/Appmite/componentes/blob/dev/inventario.md) pertence ao repositório especializado.
