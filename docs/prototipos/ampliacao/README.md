# Leitura ampliada em 320 pixels CSS

[Linha clara](linha-claro.svg) · [Linha escura](linha-escuro.svg) · [Acervo claro](acervo-claro.svg) · [Acervo escuro](acervo-escuro.svg)

A hipótese de [RCF #3](https://github.com/Appmite/RCF-transversal/issues/3) é que manter o mesmo desenho e aumentar o texto não assegura a leitura. Esta comparação usa o [estúdio de conjunto](../estudio/README.md). São desenhos separados da tela de erro, sem definir uma implementação de controle.

## Contraprova

Abrir em perfil local de Chrome 159.0.8154.113 e comparar, por grupo de quadro, os retângulos de texto via getBBox. Registrar interseção positiva de qualquer par e ultrapassagem da área desenhada. Repetir duplicando somente os valores font-size em memória. A operação simula pressão sobre a geometria fixa. Não reproduz zoom real ou reflow do produto.

| Janela | Fonte usada | Quadros com colisão inicialmente | Com colisão a 200% | Fora da área desenhada a 200% |
|---|---|---:|---:|---:|
| 320 | mobile, largura 390 | 0 | 96 | 90 |
| 480 | mobile, largura 390 | 0 | 96 | 90 |
| 768 | tablet, largura 768 | 0 | 96 | 92 |
| 1024 | desktop, largura 1160 | 0 | 96 | 92 |

O arquivo de celular foi repetido. Não somar as primeiras duas linhas como conjuntos independentes. O desenho original excede a janela em 70 unidades no primeiro caso e em 136 no último. A ausência de colisão interna em escala original não elimina essa diferença.

## Alternativa de composição

Reorganizar o conteúdo principal do quadro 05 em uma só coluna. Duplicar o tamanho de referência de marca, título, rótulos, valor de campo, explicação e botões. Separar Salvar e Cancelar em linhas completas, reservar espaço para o motivo do erro e manter a ajuda junto ao contexto. Aceitar rolagem vertical do documento em vez de reduzir texto ou recortar ações. A faixa de navegação geral foi omitida para isolar o caso do formulário.

No primeiro desenho as caixas de texto de valores vizinhos ainda se tocavam. Aumentar a distância entre linhas dos valores de 41 para 48 unidades e entre linhas do título de 70 para 82 resolveu a colisão. Repetir a comparação nos quatro SVGs com largura 320. A largura rolável foi 320, sem interseções de caixas e sem texto fora das margens de dez unidades nos quatro arquivos. Conferir em outros ambientes com as fontes reais antes de aceitar.

Os links entre temas e modos ficam ao final da página. Os campos e as ações de envio são desenhos. A prova positiva tem alcance de uma situação em quatro contextos. Os demais estados e a adaptação automática da interface continuam sem homologação.
