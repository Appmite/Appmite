# Revisão de experiência e de plataformas

[Appmite #2](https://github.com/Appmite/Appmite/issues/2) e [#3](https://github.com/Appmite/Appmite/issues/3). Ler o [roteiro e as paletas](README.md) com o [mapa de operações](../fronteiras.md), os [casos estruturais](../estudo-composicao.md) e a [matriz de controles](https://github.com/Appmite/componentes/blob/dev/CONTROLES.md). As medidas abaixo se aplicam às cores de projeto. Nenhum alvo recebeu homologação prática.

## Contraste medido

Separar os canais sRGB de oito bits e dividi-los por 255. Para um canal até 0,04045 dividir por 12,92. Acima disso, somar 0,055, dividir por 1,055 e elevar a 2,4. Combinar os canais lineares com pesos 0,2126, 0,7152 e 0,0722. Dividir a luminância mais clara acrescida de 0,05 pela mais escura acrescida de 0,05. Decidir antes do arredondamento. Razões para um, com duas casas.

| Contexto | Texto na superfície | Secundário na superfície | Texto da ação na ação | Borda na superfície | Progresso no apoio |
|---|---:|---:|---:|---:|---:|
| Linha claro | 16,44 | 7,73 | 7,64 | 1,33 | 5,39 |
| Linha escuro | 14,68 | 8,98 | 9,03 | 1,59 | 6,54 |
| Acervo claro | 13,49 | 6,25 | 8,14 | 1,36 | 5,34 |
| Acervo escuro | 12,68 | 8,98 | 10,50 | 1,75 | 5,50 |

Os três pares de texto superam 4,5 em cada contexto. A borda decorativa fica abaixo de 3 em todos os contextos. Reservá-la a separadores dispensáveis. Para limites necessários à identificação de um controle, usar o tom secundário medido contra a superfície ou outro par verificado. Para foco, verificar a cor contra **ambos** os fundos adjacentes. Em ações preenchidas pode ser preciso um indicador de dois tons. Validar opacidade, sobreposição e estados nas telas reais. Progresso exige ainda o valor textual. Critérios de [texto](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) e [elementos não textuais](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html).

## Especificação da revisão editável

Separar o arquivo de trabalho do consumidor. Reservar páginas para índice e revisão, fundamentos, conjunto, componentes por titular e percursos de validação. Nomear o quadro por produto, revisão, tema, modo, tamanho, região e estado. Ligar origem, destino, ação de retorno e referência da regra. Registrar as interações de teclado, toque e leitor de tela em anotações próprias. Preservar a versão revisada ao abrir uma candidata. A falta de quadros editáveis permanece uma pendência.

| Operação | Cobertura do estudo | Conferência antes da aprovação |
|---|---|---|
| Orientar-se e abrir projeto | Quadros 1 e 3 por sequência | Ordem de leitura, navegação Voltar, escopo da filha, rolagem e restauração de foco. |
| Expandir ou condensar navegação | Quadros 1 e 2 | Recolher sem ocultar destino ativo, indicar mais opções, testar repetição, submenu e RTL. |
| Solicitar ajuda | Quadro 4 | Ajuda acionável por foco e toque. Conteúdo adicional deve ser dispensável, alcançável pelo ponteiro e persistir durante leitura. |
| Carregar, complementar e recuperar | Quadros 5 a 7 | Prazo, cancelamento, retorno tardio, erro sem rede e ausência de denominador. Conferir política do orquestrador e retorno sem deslocamento de geometria. |
| Filtrar sem resultados | Quadro 8 | Diferenciar ausência de dados, filtro válido sem resultado, entrada inválida e falha de transporte. |
| Alternar tema, modo e tamanho | 12 sequências | Estado persistente só quando permitido, herança e substituição local, rotação, contraste forçado, ampliação, movimento reduzido e teclado virtual. |
| Compor regiões livres e conectar filhos | Diagramas, ensaio e TODO | Verificar as combinações não representadas no PDF, comandos recusados, resposta expirada, isolamento e retorno após descarte. |

Para ações críticas em toque projetar área confortável de 44 × 44 pixels CSS ou mais. Auditar o [mínimo AA de 24 × 24 e suas exceções](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) sem deduzir dimensão física a partir do PDF. Em ajuda, seguir o [critério para conteúdo adicional](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html). Não esconder uma instrução indispensável em tooltip. A aprovação do conjunto deve nomear o que foi visto e quais lacunas impedem a fase seguinte.

## Caso de decisão de plataforma

Cenário comum para comparar alternativas — abrir lista em rede lenta, editar em área filha, alternar aplicativo, voltar sem perder foco ou edição e recuperar de falha. Repetir em dispositivo de entrada e de referência, em 2G com latência e banda registradas, frio e quente, além de offline. Medir da solicitação à leitura útil e à primeira ação confirmada, bytes por fase, tempo de quadro durante rolagem, CPU, pico de memória, tempo de retomada e preservação de dados. Controlar versão de sistema, motor, brilho, carga e modo de energia. Comparar a mesma função com e sem ponte nativa. Usar G6 para aceitar amostras e impedir perda acumulada.

| Alvo | Alternativas a comparar | Decisão neste ciclo |
|---|---|---|
| Web | HTML/CSS e módulos diretos, Vite como ferramenta, Preact na fachada, Next.js quando o hospedeiro precisar de renderização no servidor. | Prioridade da biblioteca. Preservar conteúdo de leitura e recursos seletivos. Não exigir hidratação global para o caso básico. |
| Android | [Cordova](https://cordova.apache.org/docs/en/latest/guide/overview/) e [Capacitor](https://capacitorjs.com/docs) para reutilizar a interface web. [Compose](https://developer.android.com/compose) para superfícies locais. | Medir custo da ponte, teclado, botão Voltar, TalkBack e retomada. Priorizar controle da plataforma se integração ou latência for determinante. |
| iOS | Mesmo caso em WebView ou com [SwiftUI](https://developer.apple.com/documentation/swiftui). | Testar áreas seguras, gestos, VoiceOver e retorno após suspensão. Não extrapolar resultados de Android. |
| Linux | Navegador, [Tauri](https://v2.tauri.app/concept/architecture/) com motor do sistema ou [GTK](https://www.gtk.org/). | Medir variação por distribuição, teclado, leitor de tela e memória da janela. |
| Windows | Navegador, Tauri ou [WinUI 3](https://learn.microsoft.com/en-us/windows/apps/winui/winui3/). | Comparar escala entre monitores, alto contraste, acessibilidade e integração com janelas. |

O produto identificado é uma biblioteca web. Nenhum requisito já comprovado justifica exigir instalador ou motor nativo de todo consumidor. A seleção muda se a medição mostrar ganho relevante ou uma capacidade de sistema incontornável. Reutilizar vocabulário, transições e casos. Refletir diferenças de controle e gesto no protótipo antes da aprovação. Uma release compilada deve identificar nome, arquitetura, sistema e versão na forma `<nomeproduto>-<arquitetura>-<os>-<versao>.<ext>`. A avaliação é documental e não atribui números de execução a plataformas sem ensaio.
