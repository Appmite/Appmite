# Do primeiro layout à troca de tema

[RCF §§2, 5, 11, 16 e 17](../RCF.md) · FT-012, 014, 015, 016, 019, 027 e 041. Estes casos definem aceite futuro. A [caracterização DOM](ensaio-dom.md) registra limites já encontrados no perfil herdado.

## Começar com uma tarefa

| Intenção | Menor decisão necessária | Como saber se funcionou |
|---|---|---|
| Mostrar uma página | Escolher o conteúdo de uma região central. Conservar a hierarquia obrigatória do §2. | Sem cabeçalho, lateral ou rodapé artificiais. Conteúdo acessível com opcionais ausentes. |
| Acrescentar ações | Escolher zona e ordem. Duas ações contíguas seguem a política do perfil. | Ação, ação, busca, ação mantém busca no lugar e a última ação fora do primeiro grupo. Um painel já declarado não ganha outro acionador. |
| Embutir outra página | Escolher página única ou componentes no slot. | Página junto com item ou duas páginas no mesmo slot falham antes de modificar a árvore. Para duas áreas independentes usar um compositor com dois slots identificados. |
| Mudar direção | Distinguir início lógico de lado físico contratado. | Em pai LTR e filho RTL, início do filho à direita. Fechar painel devolve foco ao acionador do filho. O pai não muda. |
| Substituir tema | Identificar escopo e função do valor que muda. | Alternar modo local não troca tema, modo ou foco de irmão. Retirar a substituição recupera o valor herdado. |

No manual, apresentar os caminhos incrementais nessa ordem. Exibir uma composição válida antes da lista de opções. Separar conceitos de nomes de API ainda sem suporte. Não exigir escolha de adaptador para explicar a hierarquia. No teste de uso, pedir a uma pessoa que acrescente a segunda ação e insira uma página sem editar o componente do pai. Registrar escolhas desnecessárias, retornos ao manual, primeiro erro e recuperação sem ajuda. Comparar com a apresentação de todas as opções de uma vez, alternando ordem e mantendo a tarefa. Reprovar perda de função ou necessidade de consultar código privado. Ainda não há resultado com participantes.

## Contraprova do gerador de tema

Base 31f1ea8, Node 22.21.0, Sass 1.93.2. Rodar na raiz Appmite, sem salvar o resultado na fonte.

1. Compilar [main.scss](../src/scss/main.scss) isoladamente. A consulta em [config](../src/scss/global/_config.scss) falha por mapa ausente. Essa prova isolada não avalia o plugin do [Vite](../vite.config.ts).
2. Carregar em memória via esbuild o [hook de configuração](../scripts/InjectionHooks/config.scss.ts), sem modificar o código. Chamar duas vezes config_scss().getContent() na mesma raiz. Comparar com os nomes distintos do [mapa padrão](../src/scss/global/_variables.default.scss) e das variantes [dark](../src/scss/global/skins/_dark.scss) e [red](../src/scss/global/skins/_red.scss).
3. Há 13 nomes distintos entre os três arquivos. Ambas as execuções produziram uma só chave, um apóstrofo associado a A. A extração adiciona o grupo da aspa delimitadora em vez do grupo com o nome. No módulo config em memória, substituir o marcador pelo conteúdo retornado e consultar primary-text-color com o próprio get do módulo. Sass recusou a variável desconhecida. Trata-se do ensaio do hook e do leitor, sem executar o build completo.
4. Há outra incompatibilidade independente. As variantes usam background-color, enquanto a folha principal consulta background. A variante chamada dark declara vermelho e red declara azul. A [geração de seletores](../src/scss/global/_variables.scss) pressupõe um radio marcado anterior a um irmão .app-container. Não comprova escopo de PageZone aninhada, articulação com formulário ou os quatro contextos de G5.

## Decisão de arquitetura

O gerador serve ao build do layout. Não migrar para componentes, portal ou CDN um contador de nomes que depende da ordem de descoberta. Manter contrato semântico público por função e verificar o mapeamento interno por saída. A configuração escolhe o padrão. A fonte Sass descreve os valores. A folha publicada permite consumo e troca sem gerador no cliente. Nenhuma dessas camadas pode redefinir silenciosamente a outra. Aplicar C7.1 dos [contratos globais](https://github.com/Appmite/RCF-transversal/blob/dev/CONTRATOS.md).

A folha principal contém importação de fonte remota, redefinição de html e body, dimensões de viewport e normalização universal de margem, preenchimento e box-sizing. São riscos identificados por inspeção. A compilação direta falhou antes da prova visual dessa folha. Em outro ensaio, a [cadeia antiga de ButtonX](https://github.com/Appmite/componentes/blob/dev/acervo/6c4449e/README.md) alterou de fato a cor de um vizinho sem montar botão.

Para aceitar a saída seletiva, repetir com dois hospedeiros, um elemento externo de referência, fonte indisponível e janela larga com região estreita. Medir cor, margem, preenchimento, largura rolável, foco e requisições antes e depois, em ambas as ordens de carga. Comparar entrada isolada, conjunto, troca de modo e remoção. O perfil de documento só pode alterar o documento que o solicitou. Manter o corte da fachada bloqueado até fechar essas provas e as de MenuX com NavIcon.
