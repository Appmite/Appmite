# Revisão 10 · origem, composição e retorno

Complemento de [FT-015](contrato-migracao-temas.md) para as etapas 3 e 4 de [Engenharia](https://github.com/Appmite/RCF-transversal/blob/46350c0/ENGENHARIA.md). Base [79da0eb](https://github.com/Appmite/Appmite/tree/79da0eb98e61e0bb9b48d0a8118634376c353177), demais revisões na [matriz](https://github.com/Appmite/RCF-transversal/blob/fb3909f/IMPACTO.md). Inspeção em 27/12/2026 UTC. Sem compilação ou modificação de fontes, pacote ou implantação.

## Que entrega serve de referência?

**Nenhum artefato examinado identifica um mapa distribuído das 30 origens do layout.** Manter a fachada legada e não habilitar tradução automática. Para perfil genuinamente novo usar o [protocolo de primeira referência](https://github.com/Appmite/RCF-transversal/blob/dev/OTIMIZACAO.md). Para consumidor que declare versão anterior, exigir bytes, versão, origem, opções e mapa correlacionáveis. Até então manter o perfil separado sem autorização de corte ou promessa de reversão comprovada.

- Consulta paginada de releases, tags, artefatos de Actions e deployments dos seis titulares no GitHub. Sem tags ou releases listadas. Appmite, componentes, cdn, docs_site e site sem artefatos ou implantações listadas. Pages habilitado em site e docs_site não demonstra versão publicada. O endereço https://appmite.jcem.pro/ retornou 404 na consulta. O [CNAME](../CNAME) do layout contém calc.jcem.pro e não prova entrega da biblioteca.
- Histórico Git disponível sem clone raso. Em 74 revisões do layout, 23 de componentes, 9 de cdn, 11 de docs_site e 8 de site, busca de caminhos sob dist, build e public na raiz, CSS, ZIP, TGZ e TAR.GZ encontrou apenas [tailwind.css](../src/assets/css/tailwind.css) no layout, uma entrada com diretivas. O [manifesto](../package.json) nomeia preact-tsx-scss-template. Esse nome e appmite retornaram 404 no registro público npm. O inventário npm no GitHub Packages da organização retornou 403 por ausência de read:packages. Outros nomes, canais privados, versões removidas e artefatos expirados permanecem desconhecidos.
- [Boothtml](https://github.com/Appmite/boothtml/deployments) teve 19 registros de implantação em 18 revisões distintas. Nove históricos contêm sucesso, incluindo dois para fd33eca. Um registra erro em a89beee e nove mostram apenas inatividade. Não atribuir êxito por inferência. Sete pacotes Pages disponíveis, associados a revisões com sucesso, examinados em memória sem execução. Nenhum conteúdo externo foi incorporado.

### Evidência dos arquivos disponíveis

| Artefato Pages | Revisão Boothtml | Arquivos examinados | SHA-256 do ZIP recebido |
|---|---|---:|---|
| 17958993645 | [dcd1640](https://github.com/Appmite/boothtml/tree/dcd1640) | 424 | `e0ff2dc515c72377ffa6739ea8cdad0d93c6842c599aced4dfb52e915e5f2c7d` |
| 17952480348 | [bfa1e22](https://github.com/Appmite/boothtml/tree/bfa1e22) | 424 | `460c67e6e0f95608af004e1e9592d24fd37edd296bcbde71c7f3c2ebacf86546` |
| 17945991940 | [a9f0855](https://github.com/Appmite/boothtml/tree/a9f0855) | 424 | `f8baf004d2c9275c3f412a81b016c22376eed0f8b6000f4f0826e3fa4b19d1cf` |
| 17944466759 | [131e97d](https://github.com/Appmite/boothtml/tree/131e97d) | 424 | `f5bef648bd5a738bf37a007fb85ae3b5100346c076104f3411c1cfce8f690d4a` |
| 17943541308 | [e5f8403](https://github.com/Appmite/boothtml/tree/e5f8403) | 423 | `1380b56eebe4cd5870c14055f2122eaefadc80ed1d9dd84577ff9d859dcf4f06` |
| 17943484652 | [5b85c9d](https://github.com/Appmite/boothtml/tree/5b85c9d) | 424 | `fbe1a46582129e05c9476e6ccc6fbea2e5acd9acfc5d797a4af8ecb01ba226c2` |
| 17941554228 | [e1c9c3b](https://github.com/Appmite/boothtml/tree/e1c9c3b) | 422 | `db726dd2ebfd925ccda9b8074084d5e7253e83af36d26cce290807f1f24c78b8` |

Método de repetição. Abrir o TAR em cada ZIP de Actions. Ler os arquivos regulares com menos de 30 milhões de bytes e extensão css, scss, sass, js, cjs, mjs, jsx, ts, tsx, html, htm, map, vue, less, svelte, svg ou json. Comparar literalmente as 13 chaves do mapa e as 17 cores com prefixo, sem aceitar letras, dígitos, traço ou sublinhado adjacentes. Contar arquivos por nome, sem somar ocorrências no mesmo arquivo. Em cada pacote apareceram apenas background em 11 arquivos, background-color em 4 e font-family em 23. Nenhum dos outros 27 nomes. Nenhuma ocorrência dos marcadores --am1-, ButtonX, PageZone, $theme-map ou AppmiteUI na mesma amostra.

Contraprova com as 19 revisões Git de Boothtml, inclusive a anterior aos registros de implantação. Mesmas extensões por blob, sem corte por tamanho. Apenas os mesmos três nomes genéricos em 23–24, 6 e 27–28 arquivos respectivamente. Na busca complementar sem Markdown, nenhuma ocorrência textual de --th-, appmite, theme-map ou color-header- nos arquivos pesquisáveis dessas árvores. A diferença de contagem entre fonte e pacote impede usar uma em lugar do outro. A triagem não resolve identificadores calculados, binários ou dependências externas. A coincidência de propriedades CSS usuais não identifica um consumidor da API de temas.

## Conferência dos 30 nomes na fonte

Ler com as duas tabelas de [destino por função](contrato-migracao-temas.md). Estas classes medem leitura literal em src/scss e não autorizam eliminação.

| Grupo | Nomes | Veredito |
|---|---|---|
| 5 consultas literais ao mapa | font-family, global-font-size, global-line-height, background, primary-text-color | [main.scss](../src/scss/main.scss) consulta esses nomes. O gancho não entrega 13 chaves distintas. Sem equivalência de saída. |
| 3 alturas com escalares homônimos | header-height, header2-height, header3-height | A referência Sass direta não comprova consulta ao mapa. [HeaderTer](../src/scss/main/HeaderTer.scss) lê a segunda altura enquanto o deslocamento em main inclui a terceira. Com os [valores de origem](../src/scss/global/_variables.default.scss) a diferença teórica é 0,4rem. Conferir faixa ausente, alturas diferentes e foco após salto. |
| 5 sem chamada literal correspondente | border-radius-base, spacing, header-upper, footer-height, background-color | Não confundir a chave header-upper com a cor de mesmo sufixo. A chave de skin não equivale a background. |
| 12 cores com leitura literal, prefixo --color- | header-upper, header-link, header-primary, header-secondary, header-secondary-text, footer, footer-text, border, sidenav-bg, sidenav-text, hover, accent | A [origem de cores](../src/scss/_themes.scss) precisa chegar ao contexto que lê a propriedade. Não converter accent em espessura ou presumir que a faixa primária aplica sua tinta nominal. |
| 5 cores sem leitura literal, mesmo prefixo | background, text, header-primary-text, header-tertiary, icon | Não concluir ausência de uso externo. A faixa terciária lê o par secundário. Verificar a tinta herdada efetiva em vez de aprovar contraste com uma chave inativa. |

## Onde uma composição falha antes da troca visual

| Caso de FT-013 e FT-014 | Evidência no legado | Decisão e contraprova |
|---|---|---|
| Região central inválida depois de receber a lateral | [PageZone](../src/scripts/components/PageZone/PageZone.tsx#L239-L287) remove a classe do objeto esquerdo antes de verificar o centro. A concatenação precede o teste condicional e a string inicial não vazia torna verdadeira a condição. | Testar objeto imutável e objeto reutilizado em duas páginas, nos dois lados. Rejeitar o centro inválido sem consumir classe ou alterar entrada. Verificar separadamente classes mínimas e recebidas. |
| Centro com página e conteúdo misturados | O [ensaio DOM](ensaio-dom.md) observou ambos montados. [EnclosureContent](../src/scripts/components/EnclosureContent/EnclosureContent.tsx) cria a faixa e um invólucro central. | Validar o conteúdo do slot antes da montagem. Uma página só ou um ou mais componentes. O desenho livre não cria segundo centro. Não usar posição de div para identificar a região. |
| Barra com ação, ação, busca e ação | [HeaderBar](../src/scripts/components/HeaderBar/HeaderBar.tsx#L183-L235) distingue itens por onClick ou itens e omite zona sem conteúdo. | Comparar objeto e elemento declarativo, com e sem agrupamento já explícito. A busca separa sequências. Preservar alinhamento de zona vazia sem fabricar botão. Testar entrada estrita antes de efeitos e perfil assistido sem duplo agrupamento. |
| Filho RTL dentro de pai LTR com painel | [Árvore e fronteiras](../RCF.md#17-fronteiras-verificáveis) requerem coordenação de lado, leitura, foco e dono. O perfil histórico oferece left e right físicos. | Manter lados legados físicos. No lógico inverter início e fim só no filho. Abrir e dispensar painel sem alterar navegação do pai. Não transformar classe interna ou data-section transitório em parte pública. |

## Exercício de autoria e reversão

Resultados **esperados** derivados do [registro 1](https://github.com/Appmite/RCF-transversal/blob/4122e4c/VARIAVEIS.md), sem folha de terceiros no projeto. Um autor localiza a chave pela parte. Outro confere valor computado, origem, efeito, estado e vizinho antes e depois. Repetir nos três formatos e nas duas ordens de carga. Em HTML direto a retirada é uma operação do consumidor.

1. No documento de adesão explícita, pai Linha claro com page #F0F4F9. Colocar filho independente Acervo escuro com page #13221E e irmão que herda o pai. Em incorporação repetir sem adesão do documento, preservando o original externo.
2. No filho com erro e valor editado, mudar apenas para claro. Esperar page #F6F3EA, ink #1D322A, gap 0,625rem e a mesma seleção. Em extensão simples variar apenas a paleta. Reprovar qualquer efeito geométrico. No avançado variar o intervalo permitido e preservar a área útil. No pleno empilhar as zonas presentes sem mudar a ordem de foco, o HTML ou os dados.
3. Com cada nível, testar folha indisponível, parcialmente interpretada e versão incompatível. Observar alerta, base utilizável e política de entrega de [B6](https://github.com/Appmite/boothtml/blob/dcd1640/RCF.md). Se uma escolha posterior já venceu, a anterior não reassume o escopo. No modo direto prever desativação manual da folha incorreta. Uma declaração inválida não garante retorno automático.
4. Retirar só a folha externa mantendo a fronteira. Voltam os valores de Acervo claro mesmo se a ativação inicial ocorreu no escuro. Retirar também a escolha independente e o modo explícito. Com herança permitida, voltam Linha claro, page #F0F4F9 e gap 0,5rem. Inverter os papéis dos temas e repetir. Conferir o mesmo foco, pares de envio, ordem, destino do painel e integridade do irmão. Qualquer divergência mantém o corte bloqueado.

Uma revisão de projeto antecipou os casos de falha. Permanecem sem prova o mapa de uma entrega legada identificável, a resolução completa do gerador, a autoria por terceiros e os efeitos em instalação real.
