# Leitura ampliada em 320 pixels CSS

[Estudo de formulário e quatro SVGs no titular dos controles](https://github.com/Appmite/componentes/blob/dev/docs/prototipos/ampliacao/README.md)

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

## Recorte do formulário

A alternativa de uma coluna do quadro 05 passou para componentes em [0aed677](https://github.com/Appmite/componentes/tree/0aed677/docs/prototipos/ampliacao). Preservar os quatro SVGs juntos. A transferência manteve os objetos Git, a geometria e o percurso verificado de ajuda e troca de tema. O conjunto completo continua aqui. A prova do formulário isolado não cobre a navegação geral nem o comportamento responsivo do produto.
