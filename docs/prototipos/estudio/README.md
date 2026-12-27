# Estúdio de projetos · revisão 02

[Desktop](desktop.svg) · [Tablet](tablet.svg) · [Celular](mobile.svg)

Abrir o SVG diretamente em Chrome, preservando os três arquivos na mesma pasta. A prévia de imagem do GitHub pode desativar a navegação. A primeira tela é a visão geral. O cabeçalho alterna modo e abre o menu. O rodapé alterna tema, leva ao tamanho seguinte e abre ajuda. Appmite volta ao início. Voltar no navegador recupera o quadro anterior.

São 24 contextos de uso em Linha e Acervo, cada qual em modo claro e escuro e três dimensões, totalizando 288 quadros. Esta revisão amplia o [PDF de referência](../README.md). A numeração abaixo pertence ao SVG. Os arquivos contêm formas e texto editáveis, grupos nomeados e destinos internos. Sem scripts, recursos externos ou armazenamento. A navegação simula resultados escolhidos, sem executar ações de produto.

## Roteiro para avaliação do conjunto

| Percurso | Quadros | Conferência |
|---|---|---|
| Orientação | 01, 02, 03, 17 | Abrir o projeto, alcançar ajuda e retornar sem confundir os destinos com ações de edição. |
| Registro e erro | 04, 05, 08, 06, 24, 07 | Salvar sem data, ler o motivo, selecionar 12 de maio, alternar resumo e salvar. |
| Seleção e arquivo | 18, 19, 23 | Na tela 04, abrir a frente ou consultar arquivos. A prévia do anexo mostra um exemplo preenchido, sem transmissão de arquivo. |
| Notas | 09, 07 | Conferir título, texto, ações agrupadas, rascunho e confirmação. A barra é ilustrativa. |
| Mídia | 10, 11 | Simular reprodução, conferir legenda e posição e reiniciar. Não contém vídeo ou áudio. |
| Dados | 12, 20, 21, 22 | Comparar a fração cumprida em cada frente com sua participação nas 18 entregas. A tabela preserva os números. A galeria usa séries fictícias independentes. |
| Filtro | 01, 13 | Filtrar projetos e retirar o filtro. Distinguir vazio de indisponibilidade. |
| Inicialização | 14, 16, 14, 15, 01 | Pelo menu simular falha, tentar novamente, liberar o essencial, conferir a geometria reservada e concluir. |

## Edição e rastreabilidade

Cada grupo de tela tem identificador quadro-tema-modo-estado. A view de mesmo sufixo determina a área enquadrada. Exemplo de destino no arquivo local — `mobile.svg#acervo-escuro-calendario`. Preservar pares de identificadores, texto editável, destino e áreas de ativação ao modificar uma tela. Os grupos de conteúdo de cada tela permanecem independentes para comparação. A identidade visual segue a [paleta e as restrições de contraste](../avaliacao.md). A alteração de dimensão é uma troca de quadro, sem redimensionamento contínuo.

### Verificação desta revisão

- Ler os XML, conferir um grupo por view, resolver cada href contra o arquivo de origem e percorrer os destinos a partir de cada quadro. Resultado de 3.396 ligações com todos os 288 quadros acessíveis a partir de cada origem.
- Chrome 159.0.8154.113 offline, áreas 1160 × 820, 768 × 910 e 390 × 844. Comparar caixas de texto obtidas por getBBox dentro do mesmo quadro. Nenhum par se sobrepôs e nenhum texto excedeu a área. O ensaio usa as fontes instaladas no Windows.
- Cliques reais de novo registro até erro, calendário, data, opção de resumo e salvamento. A partir do celular, percorrer desktop, tablet e celular mantendo a confirmação. Alternar para Acervo escuro e percorrer falha e recuperação até a visão geral. Inspeção visual de amostras de formulário, calendário, menu, gráficos, mídia e tabela.

Esta é uma proposta de fase 1. O limite do serviço Figma continuou ativo. Os arquivos não comprovam equivalência à autoria no Figma, reprodução temporal, edição livre, envio, sequência de tabulação, leitor de tela ou comportamento real dos componentes. Para decisão registrar revisão Git, temas, quadros, aprovador, data, divergências e restrições. A fase individual permanece condicionada à aprovação dos esboços.

O [estudo de leitura ampliada](../ampliacao/README.md) registra o que ocorre ao dobrar a tipografia nos quadros fixos e apresenta uma alternativa de 320 pixels para o formulário com erro.

### Nomes, alvos e contraste dos desenhos

Em relação a 31f1ea8, cada tamanho recebeu 212 ajustes de nome e título dos links. A marca indica também Início, campos associam rótulo e valor, a opção de resumo distingue os dois estados e cartões incluem Abrir ou Usar com seu contexto. Geometria, texto desenhado e destinos permanecem idênticos. A [orientação do W3C sobre comandos de voz](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html) fundamenta a inclusão das palavras visíveis.

No Chrome 159 offline, para cada link comparar separadamente todos os textos com o nome declarado, ignorando caixa, indicadores gráficos de seleção e avanço e ordinais meramente decorativos. Conferir também cada getBBox. Nas dimensões de autoria não houve texto relevante ausente nem caixa de link menor que 24 em qualquer eixo nos 856, 948 e 1.592 links de celular, tablet e desktop. Em cada quadro, comparar a luminância relativa do preenchimento de texto com o último retângulo sólido anterior que cobre seu centro. Nos 1.808, 1.992 e 2.820 textos amostrados, o menor resultado estimado foi 5,69 para 1.

Esta triagem não mede a área clicável exata, antialiasing, fundos não retangulares, sobreposições, escala reduzida ou indicador de foco. Conferir nomes computados e navegação com tecnologia assistiva antes da aprovação.

### O que usar na próxima revisão

Aplicar a [combinação de meios de G5](https://github.com/Appmite/RCF-transversal/blob/dev/PROTOTIPACAO.md#escolha-e-combinação-dos-meios-de-prototipação) ao [percurso do formulário](https://github.com/Appmite/componentes/blob/dev/OPERACOES.md). Manter o SVG como fonte dos quadros existentes. Reservar imagens geradas para comparar novas direções quando houver dúvida visual concreta. Evitar regenerar o estúdio por imagem. Na autoria colaborativa, priorizar Figma se a operação estiver disponível. Verificar cota da integração e saldo para operações pagas separadamente. O limite encontrado nas revisões anteriores não determina o saldo atual.

A inspeção XML de 79da0eb encontrou 6.620 textos e 3.396 links nos três arquivos. Nos 12 grupos da cena invalido há destinos de modo, tema, tamanho, opções, calendário, arquivos, permanência na cena e retorno ao projeto. Os arquivos não contêm instâncias SVG use, referências var() ou nomes --am1-. A presença de texto editável e o alcance dos destinos não comprovam propagação de variantes ou vínculo das cores com o registro público.

Para verificar equivalência, pedir a outro autor que altere na cópia um estilo compartilhado da ação Salvar, conserve uma exceção local e reabra o material em outro ambiente. Conferir os destinos de ida e volta em cada contexto. Registrar o que mudou e o que permaneceu intacto. Não exigir que cada derivação replique o mecanismo da fonte. Sem prova de propagação, transferência e colaboração manter a equivalência pendente.

Depois do primeiro aceite, reservar ao titular de componentes, quando autorizado, o ensaio HTML/SCSS de foco, edição, validação e envio. Conferir no layout somente a composição, os limites de região e o [retorno da identidade e do modo](../../revisao-estrutura-temas.md#exercício-de-autoria-e-reversão). Salvar no desenho apenas navega para um quadro. Ainda faltam os resultados do navegador e a aprovação do conjunto.
