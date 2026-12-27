# Nove referências de composição

Revisão individual e conjunta de [Appmite #1](https://github.com/Appmite/Appmite/issues/1#issue-6952036151). A visualização da página da issue no navegador permitiu inspecionar as nove imagens em 26/12/2026. O GIF mencionado como ausente continua fora da amostra. Uma imagem comprova disposição ou estados retratados. Os testes da última coluna são propostas de verificação, sem inferir comportamento do software fotografado.

| Anexo, na ordem da issue | Estrutura observada | Separação de responsabilidades e contraprova |
|---|---|---|
| Designer | Duas barras, trilho à esquerda, painel à direita, avisos e solicitações no centro. Na segunda cena o trilho cresce e abre outro nível sobre o centro. | HeaderZone empilha as faixas. NavIcon reserva espaço. O painel de MenuX pertence ao controle. Verificar fechamento de um nível com retorno de foco. A cor da seleção é do tema. |
| Designer (2) | Progresso por etapas, resumo, tabela e lista de opções ancorada no alto à direita. | Barra de ações independente dos passos. Abrir a lista em uma coluna estreita sem ocultar o disparador. O cálculo da operação pertence ao hospedeiro. |
| dashboard-3 | Pesquisa, resultado tabular, contador de aplicações e lista flutuante com item ativo e ações de fechamento. | Separar a identificação da subaplicação da posição visual de seu atalho. Fechar a ativa preservando irmãs. Não tomar os textos ilustrativos como regra de consulta. |
| web-app-nixtio | Três vistas móveis, uma com indicador e lista, outra com destaque e ação e outra com busca e categorias. A barra inferior não é universal. | Omitir cabeçalho e rodapé independentemente. Considerar área segura, teclado e rótulos extensos. Indicador e foto são conteúdo substituível. |
| modelo-site | Navegação por grupos, busca e filtros em faixas independentes, mosaico assimétrico de ofertas e itens. | Um ContentWrapper com um compositor de conteúdo. A geometria dos cartões é interna. Conferir se a ordem de leitura sobrevive ao empilhamento. |
| web-app-ui-droit | Trilho e resumo com indicadores, gráfico, tabela e coluna auxiliar. A variante estreita empilha indicadores e condensa a navegação. | Testar dois centros de larguras diferentes na mesma janela. Reorganizar antes de truncar. Não fazer da quantidade de indicadores uma regra do esqueleto. |
| web-app-logistic | Trilho, lista de pedidos, mapa, ações locais e detalhes em abas. | Lista e detalhe são regiões de uma montagem. Restringir movimento bidimensional ao mapa. Disponibilizar itinerário textual e preservar seleção entre vistas. |
| web-app-ui-miro | Superfície espacial com grupos de ferramentas flutuantes nas bordas, zoom e controles laterais. | Área de trabalho dona de zoom e coordenadas. O layout recebe âncoras independentes e deve permitir navegar fora da superfície. Testar colisão dos grupos com zoom de texto. |
| dashboard-emilio | Barra superior, navegação lateral, preferências globais e regras por linhas com seletor sobreposto. | Separar preferência herdável de edição local. Testar lista aberta na última linha, campos condicionais, erro e retorno ao acionador. |

## O que muda na arquitetura

Os três primeiros anexos separam estrutura persistente de painéis temporários. Os três seguintes exigem omissão de regiões e composição assimétrica. Os últimos três exigem coordenação de conteúdos que têm foco e geometria próprios. Em todos eles a página hospedeira continua dona da navegação global. O tamanho de uma região e a autoridade sobre uma ação são dimensões diferentes.

O modelo atual reconhece centro obrigatório e ordem externa. A chamada isolada de PageZone aceita mistura interna e altera a configuração lateral, conforme o [ensaio](estudo-composicao.md). O perfil atual também usa uma altura mínima de janela e identidade direta de componente. Permanecem sem prova a portabilidade, o isolamento de painéis, a adaptação aninhada e a navegação por teclado. As imagens não resolvem essas lacunas. Usar também artigo sem barras, workspace sem laterais e página com duas montagens em paralelo como controles contra especialização excessiva.

## Alternativas que extrapolam os anexos

![Três pares de arranjos em áreas amplas e estreitas](adaptacao.svg)

| Entrada descritiva do consumidor | Composição esperada e variação | Caso que reprova |
|---|---|---|
| Mapa com busca, ferramentas e rota, sem faixas globais | Centro com superfície externa, busca e ações em grupos ancorados, itinerário textual irmão da superfície. Colocar ações em fluxo quando as âncoras se cruzarem. | Exigir zoom do documento para sair do mapa ou esconder o itinerário. |
| Artigo de abertura assimétrica, sem laterais | Um centro, título, figura com legenda e texto. Redistribuir em duas faixas de alturas independentes com a mesma ordem semântica. | Legenda separada da figura ou mudança da posição do texto na leitura assistida. |
| Manual com índice e leitor autônomos | Um centro com compositor de duas regiões, cada qual recebendo uma página. Reduzir o índice a uma abertura explícita preservando a posição de leitura. | Declarar páginas como irmãs diretas no mesmo slot ou recomeçar a sessão ao recolher. |

As três variações não criam tipos de página. Para expressá-las bastam as opções de presença de região, conteúdo, alinhamento, limite intrínseco e estratégia de redução. Agrupamento e dimensões automáticas devem poder ser substituídos localmente, sem recriar o contrato inteiro. Em mapa e artigo a ordem lógica permanece estável quando a geometria muda. Na aplicação aninhada a identidade permanece estável quando a representação da navegação muda.
