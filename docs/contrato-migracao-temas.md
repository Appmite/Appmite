# FT-015 · passagem do legado ao contrato de temas

Anexo de [§5.3 e §17.2](../RCF.md). Fonte inspecionada em [a0e08b6](https://github.com/Appmite/Appmite/tree/a0e08b6f4d49dd73f414282e86af55a99e13f65f). Aplicar o [registro CSS](https://github.com/Appmite/RCF-transversal/blob/dev/VARIAVEIS.md) e a [sequência de engenharia](https://github.com/Appmite/RCF-transversal/blob/dev/ENGENHARIA.md). Decisão de projeto. Nenhuma chave antiga passa a ser alias aprovado por constar destas tabelas. Nomes de destino são sufixos públicos após `--am1-`.

## Origem e risco verificável

Consultar a [revisão dos artefatos históricos, estrutura e reversão](revisao-estrutura-temas.md). No acervo examinado não há mapa de entrega que permita promover uma tradução. Conservar este contrato e a fachada até a prova de equivalência.

- [Gancho de configuração](../scripts/InjectionHooks/config.scss.ts) e [função Sass](../src/scss/global/_config.scss). A captura de delimitadores reúne 14 ocorrências em uma entrada inválida. Há 13 nomes distintos. Mesmo recuperando o grupo correto, a enumeração por descoberta é instável. Não permitir que essa enumeração determine a API externa. O ensaio de fonte não substitui executar o fluxo oficial posteriormente.
- [Gancho de temas](../scripts/InjectionHooks/variables.scss.ts), [mapa padrão](../src/scss/global/_variables.default.scss) e [exposição](../src/scss/global/_variables.scss). A descoberta de arquivos de skins não identifica a dupla de padrões. O nome lido pela página difere do nome das skins. O nome de arquivo não certifica cor nem modo.
- [Entrada principal](../src/scss/main.scss) e [módulos de região](../src/scss/main). O alias de [Vite](../vite.config.ts) aponta a src/scss. Oito módulos da subpasta main usam @scss/_variables e nessa revisão o arquivo homônimo está sob global. As chaves textuais de altura no mapa não demonstram declaração dos escalares Sass usados pelos módulos. Exigir prova de resolução completa, inclusive sem Vite. Não presumir que corrigir uma captura resolve todos os passos.
- [Outra convenção de temas](../src/scss/_themes.scss). No recorte de arquivos SCSS sob src/scss, 17 nomes distintos declarados com prefixo `--color-` e 12 nomes em leituras literais de var com esse prefixo. Não foi localizado vínculo direto de _themes na entrada principal. A contagem é estática, não prova presença ou ausência no artefato nem autoriza excluir as cinco chaves restantes.
- A entrada principal importa fonte remota, atinge documento, corpo e seletor universal e usa identificadores fixos de alternadores. Uma biblioteca incorporada não pode redefinir margens do documento, compartilhar IDs entre instâncias ou depender da fonte externa. A troca por seletor irmão de um rádio e de app-container precisa de equivalência no perfil incorporado, em conteúdo aninhado e sem rádio no formulário.

## Decisão para cada uma das 13 chaves de mapa

| Origem | Destino ou titular | Prova antes da substituição |
|---|---|---|
| font-family | font | Comparar fontes disponíveis, reserva local, métrica e reflow offline. |
| global-font-size | size | Comparar raiz própria e alheia, ampliação e legibilidade. |
| global-line-height | leading | O comprimento legado em em não é equivalente a fator herdado. Medir filho com tamanho diferente, diacríticos e CJK. |
| background | page | Confirmar plano da página, sem atingir cartão, painel ou documento alheio. |
| primary-text-color | ink | Conferir fundo efetivo, seleção, links e controles desabilitados. |
| border-radius-base | radius ou panel-radius conforme peça | Separar controle e superfície. Não converter dimensão absoluta sem comparar com a base do usuário. |
| spacing | gap, pad ou stack conforme intenção | Distinguir distância entre itens, espaço interno e blocos. Não propagar uma única troca a todos por coincidência. |
| header-upper | Layout, faixa anterior | Preservar espaço próprio, conteúdo ampliado e visibilidade do foco. |
| header-height | Layout, cabeçalho primário | Verificar origem dos deslocamentos da navegação e do conteúdo. |
| header2-height | Layout, segunda faixa | Confirmar posição real e ausência da faixa opcional. |
| header3-height | Layout, terceira faixa | O [módulo terciário](../src/scss/main/HeaderTer.scss) consulta a segunda altura. A associação exige decisão pela região efetiva e teste das duas alturas distintas. |
| footer-height | Layout, rodapé | Verificar conteúdo livre e aderência sem encobrir o último destino. |
| background-color | Nenhuma equivalência automática | As skins [dark](../src/scss/global/skins/_dark.scss) e [red](../src/scss/global/skins/_red.scss) atribuem respectivamente vermelho e azul. Não converter esses valores em uma base aprovada. Preservar como legado até identificar o efeito consumido. |

As cinco alturas continuam no contrato geométrico do layout. Não declará-las automaticamente como novas variáveis de controle. Mudança que precise de exposição pública deve justificar necessidade independente, tipo, dono, compatibilidade e custo em G6.

## Segunda família de nomes

Nesta tabela a primeira coluna omite somente o prefixo legado `--color-`. A relação indica qual papel avaliar. Conferir o par de contraste e o estado efetivo antes de permitir uma tradução.

| Sufixos legados | Decisão |
|---|---|
| background, text | Examinar page e ink no mesmo plano. Confrontar com o primeiro mapa. Se as origens divergirem, recuperar a precedência observada na versão distribuída. |
| header-upper, header-link | Plano de faixa superior e link. Avaliar surface e link contra o contraste real. |
| header-primary, header-primary-text | Plano de destaque e conteúdo correspondente. Avaliar action e on-action apenas em ação efetiva. Uma faixa decorativa não pode disparar recoloração de comandos. |
| header-secondary, header-secondary-text, header-tertiary | Contextos do layout. Verificar cada fundo com sua tinta. O módulo terciário lê o par secundário. Não inventar uso da chave terciária nem omitir investigação de consumidor externo. |
| footer, footer-text | Avaliar subtle e ink por papel. Verificar rodapé aninhado e contraste de links. |
| icon | Tinta herdada de cada contexto monocromático. Preservar ícones multicoloridos e semântica. |
| border | Distinguir border, line e hairline conforme função da aresta. Não tratar cor como espessura. |
| sidenav-bg, sidenav-text | Avaliar surface ou raised com ink conforme a região. Não alterar geometria, lado ou modalidade. |
| hover, accent | Identificar exatamente a operação. O destaque de link, marca ativa e comando sólido têm pares diferentes. O sufixo novo accent é uma espessura. É proibida a tradução direta da antiga cor para essa dimensão. |

## Prova de corte e retorno

1. Fixar revisão entregue, combinações suportadas, chaves públicas e privadas, consumidores diretos e indiretos, mapa de abreviações efetivamente publicado e evidência das falhas. Se não existir artefato antigo aplicável, documentar o limite de compatibilidade e aplicar o protocolo de primeira referência. Nunca adivinhar o significado de um índice.
2. Conferir unicidade e tipo em todas as transformações. Permutar arquivos, variar a ordem de propriedades, inserir uma chave anterior e selecionar apenas uma entrada. Não aceitar fusão por caixa, pontuação ou normalização Sass. Cada leitura obrigatória precisa de origem resolvida. Toda mudança deliberada exige explicação e cobertura de migração.
3. Em cada formato e perfil comparar a instalação anterior, a candidata e o retorno. Exercitar página própria e incorporada, duas instâncias, painel deslocado, estilos concorrentes, fonte indisponível e inversão de carga. Conferir tipografia, ordem, formulários, foco, dados, cabeçalhos, custos e retirada da folha externa. Importação de controle isolado não pode acionar fonte remota ou reset global.
4. Preservar a combinação anterior até aprovação de equivalência, compatibilidade e retirada. Sem mapa confiável manter o perfil histórico isolado e impedir sua substituição. Sem prova de convivência não ativar os dois caminhos no mesmo escopo. Não incorporar temas de terceiros como casos de teste versionados.
