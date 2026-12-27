# O que o navegador monta dentro da página

Prova de [Appmite #1](https://github.com/Appmite/Appmite/issues/1), [#6](https://github.com/Appmite/Appmite/issues/6) e [#7](https://github.com/Appmite/Appmite/issues/7) para FT-014 e FT-027. A [primeira inspeção](estudo-composicao.md) terminava no VNode externo. Nesta repetição o navegador montou também os descendentes.

## Como repetir

1. Usar a revisão 820dcc5, Node 22.21.0, esbuild 0.25.11, Preact 10.27.2 e Chrome 159.0.8154.113 com perfil temporário e rede desligada. Reunir em uma entrada TSX em memória h e render do Preact e exportações homônimas de PageZone, ContentWrapper, HeaderZone, FooterZone, ButtonX, MenuX e NavIcon. Importar cada arquivo de src/scripts/components/N/N.tsx. Empacotar para navegador em IIFE, sem escrita, com react apontando para preact/compat e loaders vazios para CSS e SCSS.
2. Para cada linha montar uma PageZone em div vazio. Criar cada ContentWrapper com className igual a origem. Usar como filha uma PageZone com um único ContentWrapper contendo Filha. Contar page-zone-root e data-section no DOM, ler textContent, desmontar e remover o recipiente. Não carregar CSS externo.
3. Em outro recipiente renderizar 30 vezes o par de valores consecutivos n e n + 1 para n de 0 a 29, mantendo posição e tipo da página e do centro. Acrescentar wrapperClass igual a miolo. Comparar o atributo data-section do mesmo elemento antes e depois da troca de texto, e procurar as duas classes.

| Filhos declarados | Páginas | Seções identificadas | Observação |
|---|---:|---:|---|
| Centro com texto | 1 | 1 | Texto preservado. |
| Centro com página filha | 2 | 2 | Filha renderizada. |
| Centro com filha e texto | 2 | 2 | FilhaTexto, sem diagnóstico do conflito. |
| Centro com duas filhas diretas | 3 | 3 | FilhaFilha, sem separar as regiões. |
| Dois centros irmãos | — | — | Exceção de ordem. |
| Centro sem conteúdo | 1 | 1 | Seção vazia montada. |

Em 30 de 30 comparações, data-section mudou durante a atualização. Nas 30 a classe miolo chegou à div interna e origem não apareceu. [ContentWrapper](../src/scripts/components/ContentWrapper/ContentWrapper.tsx) recebe className, mas repassa uma classe literal. [SectionWrapperBase](../src/scripts/components/SectionWrapperBase/SectionWrapperBase.tsx) gera identificador durante a chamada. A alteração do atributo não prova perda de foco ou troca de nó. O teste não examinou esses efeitos.

## Consequências para a migração

- O XOR de §16 precisa ser verificado na fronteira **interna** da região. Uma composição com duas filhas em slots diferentes continua sendo outra hipótese. A rejeição de centros irmãos não a comprova.
- Registrar separadamente a chave de negócio, o vínculo operacional e o identificador transitório de inspeção. Não usar data-section como prova de identidade estável no TODO hierárquico.
- Antes de retirar a fachada, repetir classe externa e interna com string, função e remoção. Conservar a grafia histórica nos consumidores que a utilizem e verificar se há regras de estilo dependentes da literal.
- A [prova de controle e formulário](https://github.com/Appmite/componentes/blob/dev/ENSAIO-FORMULARIO.md) pertence ao titular dos controles. A propriedade de coleção de MenuX e NavIcon é `itens`. O nome `items` usado no antigo ensaio de mutação externa não serve para montar esses componentes.

Sem folhas de estilo a prova decide apenas estrutura, propriedades e estado inicial. Não usar estes resultados para afirmar compatibilidade CSS, responsividade ou acessibilidade completa.
