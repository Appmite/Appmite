# Estudo 01 · Composição e controles

[Abrir o PDF navegável](composicao.pdf). Baixar e abrir em leitor com links internos quando a prévia do GitHub não os ativar. Entrega de fase 1 para [Appmite #2](https://github.com/Appmite/Appmite/issues/2), [#3](https://github.com/Appmite/Appmite/issues/3), [#5](https://github.com/Appmite/Appmite/issues/5) e [RCF-transversal #2](https://github.com/Appmite/RCF-transversal/issues/2). Estado de revisão, sem aprovação formal.

| Tema e modo | Desktop 1160 × 778 | Tablet 768 × 910 | Mobile 390 × 844 |
|---|---:|---:|---:|
| Linha claro | 1 | 9 | 17 |
| Linha escuro | 25 | 33 | 41 |
| Acervo claro | 49 | 57 | 65 |
| Acervo escuro | 73 | 81 | 89 |

Cada número indica a página inicial. A sequência de oito quadros é visão geral, menu, projeto, ajuda, início da carga, complementação, falha e vazio. Os números identificam dimensões de desenho, não breakpoints obrigatórios. Cenário fictício sem dados pessoais. O modelo de projeto inclui três atividades agregadas com 8/10, 6/8 e 4/6, somando 18/24.

## Roteiro para avaliação

1. Em **Abrir**, entrar em uma tarefa sem perder o contexto global e voltar. O cabeçalho preserva identidade, acesso à navegação e alternância de modo. O centro muda. O rodapé dá acesso à ajuda e ao tamanho seguinte.
2. Em **Menu**, acionar outro destino ou fechar. Trocar de tema. Conferir que modo, tamanho e contexto são mantidos. Em telas menores o trilho dá lugar à navegação sob demanda.
3. Usar **Filtrar** para produzir um estado vazio. Remover o filtro e verificar o retorno à lista. Comparar com **Sem conexão**, que admite nova tentativa e não sugere alterar filtros.
4. Em **Menu**, simular carregamento. O primeiro quadro não revela conteúdo da aplicação. A segunda etapa reserva a geometria dos indicadores e linhas. Concluir a carga. Repetir com falha, nova tentativa e recuperação.
5. Alternar modo e tamanho em cada estado. Testar também a leitura sem cor pelas legendas, números e rótulos. Anotar a página, ação, resultado esperado e observado, barreira e versão.

## Cobertura e titulares

PageZone envolve a tela. HeaderZone e HeaderBar reúnem marca, título e ações. EnclosureContent separa navegação de ContentWrapper. SectionWrapperBase representa o agrupamento de título e conteúdo. A página de projeto reutiliza o centro com escopo de detalhe. FooterZone oferece navegação contextual. NavIcon está representado pelo grupo de destinos, com nomes visíveis e alternativa sem ícone. Os disparadores e a lista aberta representam o espaço de ButtonX e MenuX, cujas variações pertencem a [componentes](https://github.com/Appmite/componentes/blob/dev/RCF.md). O painel, as barras e a lista combinam estados em vez de impor um template. Comparar também as [seis variantes estruturais](../variantes.svg).

**Linha** usa Segoe UI, hierarquia sem serifa, cantos de 5 unidades e contraste azul. **Acervo** usa títulos Georgia, texto Segoe UI, cantos de 16 unidades e acento verde. Os vínculos funcionais e a leitura permanecem equivalentes. Valores na ordem fundo, superfície, texto, texto secundário, ação, texto sobre ação, apoio, borda e progresso.

| Contexto | Valores de referência sRGB em hexadecimal |
|---|---|
| Linha claro | F0F4F9 · FFFFFF · 101F39 · 42546C · 204ABA · FFFFFF · DDE7FF · D7E0EE · 17675F |
| Linha escuro | 10182A · 19253A · F7FAFF · B8C7DF · A7C3FF · 142239 · 2F4165 · 354561 · 7AE2C5 |
| Acervo claro | F6F3EA · FFFEF9 · 1D322A · 526459 · 135A46 · FFFFFF · DBEDE3 · DADDD1 · 94482F |
| Acervo escuro | 13221E · 20312C · FCF6E9 · C3D6CB · A4E7C2 · 102C24 · 304C41 · 40574E · FFB596 |

## Evidência e limites

Verificados 96 quadros e 768 destinos internos, incluindo alcance de todos os quadros a partir de cada origem. Inspeção renderizada de amostras em cada tamanho e ambas as identidades. O PDF serve para comparar configuração, visibilidade e fluxo sem instalar o produto. O limite do serviço de design impediu a gravação do estudo no Figma. Não há equivalência presumida para edição de componentes, efeitos temporais, foco do navegador, leitor de tela ou adaptação contínua. Não usar estes quadros como prova de velocidade ou base de regressão aprovada.

A fase 2 exige aprovação prévia dos esboços. Registrar versão, ator, escopo, páginas, data, condições e decisão expressa. Depois validar os estados completos de cada componente, animações, redução de movimento, ajuda contextual, teclado, leitor de tela e demais exigências de G5. A homologação do protótipo e a autorização de implementação são decisões distintas.

A [avaliação de contraste, cobertura e plataformas](avaliacao.md) registra a restrição das bordas decorativas, os fluxos que faltam e os critérios de decisão por alvo.

A [revisão 02 editável](estudio/README.md) amplia o percurso para 24 estados de conjunto e preserva os dois temas nos três tamanhos. O PDF original permanece como referência histórica.
