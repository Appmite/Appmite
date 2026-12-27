# Como compor uma página dentro de outra

Investigação de 26/12/2026 para [composição](https://github.com/Appmite/Appmite/issues/1), [arquitetura](https://github.com/Appmite/Appmite/issues/5), [fronteira dos controles](https://github.com/Appmite/Appmite/issues/6) e [variantes](https://github.com/Appmite/Appmite/issues/7). Base [833d3ed](https://github.com/Appmite/Appmite/tree/833d3ede165c257dd565c5d20f7b0f0db75409dd). Os seis quadros são hipóteses de composição. A seção de ensaios distingue comportamento observado de comportamento desejado.

![Seis estruturas com regiões opcionais, um centro e diferentes usos de aninhamento](variantes.svg)

## Decisão de arquitetura

Preservar uma PageZone como unidade de escopo, com cabeçalho e rodapé opcionais e um centro obrigatório. A página que hospeda o sistema define a rolagem documental. Uma página filha recebe a área de seu contêiner. Forçar altura de uma janela em cada nível compromete essa propriedade. A classe min-h-dvh presente no [perfil legado](../src/scripts/components/PageZone/PageZone.tsx) exige ensaio visual com duas janelas internas de alturas diferentes.

| Região | Decisão e motivo | Prova que pode refutá-la |
|---|---|---|
| HeaderZone e HeaderBar | Preservar várias faixas e permitir conteúdo livre. Left, Middle e Right são referências de alinhamento. Manter a posição central mesmo com um lado vazio. | Título longo, ações só de um lado e zoom. Uma ação inacessível reprova. |
| EnclosureContent | Manter como arranjo gerado. Navegação lateral pertence ao contexto da página, sem obrigar a declarar o invólucro duas vezes. | Retirar uma ou ambas as laterais sem deixar uma coluna vazia ou mudar foco. |
| ContentWrapper | Manter um centro por página e exclusão entre filha direta e coleção comum por região. Painéis paralelos exigem montagem de regiões independentes. | Aceitar duas regiões independentes e diagnosticar filha misturada a texto no mesmo slot. |
| FooterZone | Preservar altura intrínseca e fluxo normal, inclusive quando omitido. | Variar de artigo longo a página curta com teclado virtual sem encobrir ação. |
| NavIcon | Manter orientação e reserva de espaço. Separar o painel de um controle da navegação estrutural do hospedeiro. | Abrir MenuX fora de PageZone e verificar que o layout não é dependência. |
| Subaplicativo | Separar posição física, escopo de tema e autoridade para eventos. Inscrição explícita conforme [TODO](../TODO.ia.md). | Duas instâncias com a mesma chave local não compartilham foco, comando ou estado sem vínculo. |

### Casos de desenho e critérios de teste

1. **Painel administrativo.** Cabeçalho com busca entre dois grupos de ações. A navegação à esquerda pode recolher e as ações à direita podem migrar para uma lista. Testar uma ação isolada, duas consecutivas, nomes longos e abertura junto à borda.
2. **Subaplicação.** Hospedar outra PageZone como único conteúdo direto. Alterar só o tema da filha, desmontá-la e confirmar que a navegação e a configuração da mãe sobreviveram.
3. **Site ou landing page.** Omitir ambas as laterais. Combinar destaque com faixas de larguras distintas. A ordem de leitura deve continuar coerente quando duas colunas viram uma.
4. **Blog.** Centralizar o artigo. Remover rodapé e depois cabeçalho sem gerar lacunas. Usar links de navegação com teclado e texto ampliado.
5. **Documentação.** Na janela larga, restringir apenas o contêiner de leitura. Recolher os índices sem remover o acesso ao conteúdo ou impor dois eixos de rolagem.
6. **Espaço de trabalho.** Distribuir editor, prévia e eventos em regiões do mesmo centro. Arraste e persistência são capacidades da extensão hospedada. Testar remoção da extensão sem perda do conteúdo básico.

Caso adicional para evitar dependência de templates — artigo com destaque assimétrico sobre uma faixa de mídia e navegação deslocada para o final visual. Verificar sequência lógica, contraste, colisões, leitura sem CSS e acesso por teclado. O catálogo não restringe o que o consumidor pode construir.

## Evidências externas e alternativas

| Categoria | Evidência consultada | Consequência para o projeto |
|---|---|---|
| Primitiva | [Every Layout, Sidebar](https://every-layout.dev/layouts/sidebar/) aborda a relação entre lateral e conteúdo. [CSS Containment](https://www.w3.org/TR/css-contain-3/) permite raciocinar sobre condições do contêiner. | Reagir ao espaço local. Um breakpoint exclusivamente da janela não distingue dois painéis de tamanhos diferentes. |
| Estrutura de aplicação | [Mantine AppShell](https://mantine.dev/core/app-shell/) usa regiões fixas. O [código](https://github.com/mantinedev/mantine/blob/master/packages/%40mantine/core/src/components/AppShell/AppShell.tsx) associa configuração a contexto React. [Vaadin App Layout](https://vaadin.com/docs/latest/components/app-layout) exemplifica gaveta e alternador. | Conservar configuração de regiões e alternativa recolhível. Evitar fazer de posicionamento fixo ou contexto React uma condição do núcleo. |
| Painéis | [GridStack](https://gridstackjs.com/demo/nested.html) mostra arraste entre grades aninhadas. [Dockview](https://dockview.dev/docs/core/overview/) trata grupos e instâncias encaixadas. | Usar como casos de extensão. Impor coordenadas e persistência a um artigo aumentaria as decisões necessárias sem contribuir para a leitura. |
| Ações e estados | [Web Awesome](https://webawesome.com/docs/components/button/) distingue link e botão pelo destino. [React Aria](https://react-spectrum.adobe.com/react-aria/Button.html) trata diferentes modalidades de ativação. [Zag](https://zagjs.com/components/react/menu) expõe estado por máquina e identidade. | Exigir semântica e ativação equivalente no titular. Manter máquinas opcionais fora da gramática do layout. |
| Acesso | [WAI, reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) e [navegação por divulgação](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-navigation/) permitem separar navegação, conteúdo e comandos. | Usar a semântica da ação. Uma lista de links não adquire automaticamente o padrão ARIA de menu. |

## Ensaio reproduzido no código existente

Em Node 22.21.0 com esbuild 0.25.11, carregar os módulos TSX da base indicada em memória, no diretório Appmite, com tsconfig.json, plataforma Node, formato CommonJS, bundle sem escrita, alias react para preact/compat e imports CSS/SCSS vazios. Usar a função h do mesmo Preact para criar os filhos. Chamar PageZone como função com a lista em children. Observar o tipo do VNode devolvido, erros e objeto de entrada. Não montar DOM. Este recorte verifica só a fronteira externa.

| Entrada direta | Observado |
|---|---|
| ContentWrapper contendo texto | section, com avisos sobre ausência de cabeçalho e rodapé. |
| HeaderZone, ContentWrapper, FooterZone | section. |
| FooterZone, ContentWrapper | Erro de centro obrigatório na posição 1. |
| Apenas HeaderZone | Erro de centro obrigatório na posição 2. |
| Dois ContentWrapper | Erro de ordem. |
| ContentWrapper com uma PageZone filha | section. |
| ContentWrapper com PageZone filha e texto irmão | section. A chamada externa não assegura o XOR interno. |
| Centro simples e left com className igual a original e items vazio | A chave className desapareceu do objeto original. |

A mutação está nos comandos delete sobre left e right. O ensaio confirmou a esquerda. A extração dos filhos usa igualdade de identidade de tipo. O [ContentWrapper](../src/scripts/components/ContentWrapper/ContentWrapper.tsx) delega ao SectionWrapperBase. A aceitação de uma árvore na chamada externa não prova comportamento dos descendentes após renderização. Incluir o caso misto e entradas congeladas em FT-014/027. Reservar foco, altura, reflow e quatro contextos visuais para FT-032.

## Corte, limites e retorno

[componentes](https://github.com/Appmite/componentes/blob/dev/README.md) conserva os quatro blobs. O ciclo real é MenuX → NavIcon → MenuX, com ambos usando ButtonX. A troca física dos imports sem contrato de painel independente quebraria a resolução atual. Manter esses caminhos somente para o consumidor legado. Aceitar corte após provas de consumo externo limpo, paridade CSS, tipos, temas, nomes acessíveis e custo agregado. Se falhar, continuar com a revisão de origem.

A [revisão dos nove anexos](referencias-visuais.md) foi concluída pela página da issue. O GIF ausente continua excluído. As figuras são documentação de arquitetura. A homologação do produto exige testes de navegador e aprovação formal do protótipo.

## Contraprova de ordem e independência das laterais

Na mesma base e com as mesmas versões do ensaio anterior, usar uma entrada TSX virtual única reexportando PageZone, HeaderZone, ContentWrapper e FooterZone a partir de src/scripts/components/N/N.tsx, com o diretório do projeto para resolução. Assim cada tipo tem a mesma identidade no grafo. Enumerar o produto cartesiano de H, C, F com repetição para cada comprimento de zero a quatro. Para cada letra criar um VNode do tipo correspondente, propriedades vazias e a letra como texto filho. Em cada sequência repetir a chamada externa sem lateral, apenas esquerda, apenas direita e ambas. Cada lateral recebe um novo objeto com items vazio e className A ou B. Contar como aceitação somente retorno de tipo section. Registrar exceções separadamente dos avisos.

| Resultado observado | Quantidade | Interpretação |
|---|---:|---|
| Sequências por perfil | 121 | 1 + 3 + 9 + 27 + 81. |
| Aceitas | 16 | C, HC, CF e HCF em todos os quatro perfis. |
| Falta de centro na posição esperada | 272 | Inclui entrada vazia e duplicação inicial de cabeçalho. |
| Sobras ou ordem inválida | 196 | Inclui centros irmãos e rodapé repetido. |
| Divergência da gramática externa | 0 de 484 | O limite de quatro filhos já inclui excedente para toda forma válida. |
| Perda de className com lateral | 12 de 12 aceitas com lateral | A ordem independe das laterais, a reutilização do mesmo objeto não é segura. |

A prova sustenta preservar a gramática externa. Não sustenta reutilizar a rotina de extração sem correção. O ensaio avalia só o primeiro nível. A segunda verificação é percorrer o [protótipo navegável](prototipos/README.md) da página 1 à 3 e repetir a partir de 17, 49 e 89. Conferir identidade da página, acesso ao menu e retorno à origem. Isso permite julgar hierarquia e alternativas de navegação sem atribuir ao TSX o comportamento simulado.

## De onde vem cada restrição

Para repetir a leitura, consultar o [acervo versionado e suas licenças](https://github.com/Appmite/RCF-transversal/blob/dev/ACERVO.md) e o [índice dos pacotes](https://github.com/Appmite/RCF-transversal/blob/dev/INVENTARIO.md). A maturidade considerada aqui depende da existência de contrato publicado, superfície observável, evidência de manutenção e custo de substituição. O número da versão sozinho não decide adoção.

| Decisão em disputa | Evidência inspecionada | Conclusão para §16 |
|---|---|---|
| Um molde para toda página | [Riebeckite](https://riebeckite.dev/docs/framework/shell-ui) liga conteúdo editorial e shell. Documentação disponível, sem confirmação do pacote. [Snice](https://snice.dev/components) 7.11.0 tem 12 nomes de layout, inclusive layout-blog no adaptador React. | Templates são exemplos úteis. Omitir navegação e combinar regiões livres é mais geral que elevar essas doze opções a tipos do núcleo. |
| Identidade visual junto da árvore | [Open Props](https://open-props.style/) 1.7.23 oferece propriedades. [Timeless](https://github.com/itsjavi/timeless) 0.2.0 distingue tema, CSS e elementos. [42 UI Kit](https://42kit.dev/docs) 0.33.2 inclui app-shell e data-list sob dist/components em distribuição React marcada UNLICENSED. | Resolver tema por escopo e manter subárvore ao alternar. Nenhuma dependência de kit. Verificar estabilidade e direitos antes de qualquer uso de terceiro. |
| Região fixa ou transitória | Mantine 9.9.2 em AppShell.cjs associa offsets e contexto. [PatternFly](https://www.patternfly.org/components/page/) 6.7.0 em dist/esm/components/Page/Page.js coordena lateral e Drawer. [Ant Design](https://ant.design/components/layout/) 6.7.5 em es/layout/Sider.js usa breakpoint e collapsedWidth. Ver [#52853](https://github.com/ant-design/ant-design/issues/52853). | Não transferir o estado de uma instância React à página inteira. Limite de espaço e preferência de expansão são entradas diferentes. Ao crescer, restaurar a preferência sem deslocar o foco. |
| Gaveta dentro de outra aplicação | Vaadin 25.4.1 em src/vaadin-app-layout-mixin.js delimita captura e liberação de foco no painel sobreposto. [Ionic](https://ionicframework.com/docs/api/menu) 9.1.2 em dist/collection/components/menu/menu.js coordena sobreposição e Escape. Ver [rotação e teclado](https://github.com/ionic-team/ionic-framework/issues/29089). | Só a superfície modal ativa restringe foco. Rotacionar enquanto o teclado ocupa a janela, fechar primeiro a filha e depois a mãe. Uma lateral estática não prende foco. |
| Grade editável ou árvore de página | GridStack 14.1.1 em dist/gridstack.d.ts expõe addGrid e addWidget. Dockview Core 8.11.1 em dockviewComponent.d.ts distingue painel e grupo flutuante. [Lumino](https://github.com/jupyterlab/lumino) 2.11.0 em src/dockpanel.ts usa DockLayout e addWidget. | Assinaturas comprovam pontos de integração, não a ergonomia. Hospedar a extensão em região própria com saída por teclado e ordem lógica preservada ao remover painéis. |

Os [oito sistemas de UI e dez ambientes](https://github.com/Appmite/RCF-transversal/blob/dev/PESQUISA.md) tratam interação, linguagem visual e hidratação. Nenhum substitui a gramática estrutural. Os relatos de usuários indicam cenários de teste, sem atribuir a falha às versões consultadas. A escolha de integração específica fica condicionada ao consumo independente e à comparação com o perfil nativo.

O [ensaio posterior de montagem em navegador](ensaio-dom.md) confirmou que os descendentes também admitem o caso misto e duas páginas filhas diretas. Os resultados não alteram a gramática exigida.
