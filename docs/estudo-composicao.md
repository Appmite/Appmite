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

Permanecem em aberto a comparação ampliada das referências de #5, a revisão dos nove anexos de #1, a medição em navegador e a validação do protótipo navegável. Nesta consulta, o GitHub forneceu o texto da issue e a consulta web não conseguiu abrir os nove endereços dos anexos. O GIF indicado como ausente na issue não foi presumido. As figuras são documentação de arquitetura e não constituem aprovação de design.
