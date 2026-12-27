# Fronteiras e critérios de migração

Aplicação do [RCF](../RCF.md) e dos [contratos globais](https://github.com/Appmite/RCF-transversal/blob/dev/CONTRATOS.md) ao layout. Inventário da árvore 833d3ed, incluindo as interfaces consumidas pelo legado. A definição documental antecede a materialização das entradas. O manifesto de template não constitui API publicada.

## FT-002 e FT-011 · O que preservar

Cada linha corresponde ao módulo TSX de mesmo nome em [components](../src/scripts/components). Nomes entre chaves variam por instância. Manter grafias observáveis, inclusive anomalias, até transição comprovada.

| Exportação e tipos | Superfície de compatibilidade | Destino |
|---|---|---|
| PageZone, IPageZone | PageZone-jcem-{escopo}, page-zone-root, left e right | core de composição |
| HeaderZone, IHeaderZone | hzone-jcem | core de composição |
| HeaderBar, IHeader, TBarItem | header-jcem-{escopo}, grupos alinhados | core e ligação a controles externos |
| EnclosureContent, IEnclosureContent | enclousure-jcem, navLeft e navRight | arranjo gerado do core |
| ContentWrapper, IContentWrapper | contentwrapper-jcem-className | centro do core |
| SectionWrapperBase, ISectionWrapperBase | section-jcem-{escopo}, data-section, as | estrutura compartilhada |
| FooterZone, IFooterZone | fzone-jcem | core de composição |
| NavIcon, INavIcon, Button e Menu | inav-jcem-{escopo}, data-menu, data-inav, data-navicon, data-collapsable | grupo no layout, fábricas legadas na fachada |
| ButtonX, TBTBIcon, TButtonX | btb-jcem-{escopo}, btb-jcem-center, sufixos licon, ricon e caption | [fronteira importada](https://github.com/Appmite/componentes/blob/dev/RCF.md) |
| MenuX, IMenuX | menu-jcem-wrapper-{escopo}, data-menu | mesma fronteira importada |

As rotas @mod, @comp, @, @tsx, @ts, @scss e @css de [tsconfig.json](../tsconfig.json) são resoluções locais. Não exigir essas rotas do consumidor. Um alias público antigo deve chegar ao mesmo símbolo e emitir aviso somente em desenvolvimento durante toda a janela de transição.

O gitlink modules/jcemTS aponta a d5c9af9. A inspeção dos arquivos disponíveis não atesta checkout limpo do submódulo. Em src/ts/common/ui.ts, TItemX depende de tipos de ButtonX e MenuX por @ext. Essa dependência reversa de tipos já impede a separação limpa, mesmo sem prova de ciclo de execução. O ciclo de execução entre MenuX e NavIcon tem diagnóstico próprio no [estudo](estudo-composicao.md).

- Manter na camada de utilitários apenas identidade (guid), predicados (HAS, isTrue, noEmpty) e emissão de diagnóstico por destino injetável (Logger). Exigir direção única da UI para a utilidade, sem importação de controles.
- Extrair o vocabulário neutro de papel de item, tamanho, sombra, nome, classe e tag. TUISizes, TUIShadow, HtmlTag, TCaption, getEscopo e getCaption precisam de equivalência na fachada. A tipagem de caption e label é exclusiva, mas o caminho permissivo de getCaption pode unir ambos. Preservar o comportamento legado até troca versionada. Rejeitar ambiguidade no perfil estrito.
- Resolver função ou sinal de classe no adaptador. O core recebe classe já resolvida e não importa sinal, VNode ou tipo JSX. Uma extensão recebe identificador estável, região e mecanismo explícito de liberação.

## Contrato neutro proposto

Chave é texto não vazio único entre irmãos. Caminho é a sequência de chaves da raiz à região. A região recebe papel, posição ordenada, visibilidade, limites lógicos e conteúdo discriminado entre página única e sequência de itens. Sequência vazia só em região opcional. Cada item identifica papel e conteúdo sem tipo do renderizador. Ordem usa inteiro não negativo, sem empates explícitos. Medidas aceitam tamanho intrínseco ou comprimento CSS válido para a dimensão. Omissão aplica §16. Valor inválido não equivale a omissão.

Comando contém origem, destino, intenção, identificador de correlação e validade. Resultado contém correlação, estado e motivo. Distinguir rejeição antes da montagem (ordem, XOR, identidade, valor), recusa de operação (vínculo, prazo, ciclo), falta de recurso opcional (alternativa declarada) e indisponibilidade essencial (parar a região afetada). Cada diagnóstico traz categoria, caminho, regra, fase e possibilidade de recuperação. Não ecoar conteúdo privado. Validar antes de publicar efeito. Uma falha de validação mantém a árvore aceita e a entrada do consumidor intactas.

### Aplicação do [TODO hierárquico](../TODO.ia.md)

Descoberta só anuncia capacidade. O registro vincula uma identidade e uma geração a um único pai autorizado. A folha pode participar sem filhos. Encaminhar pedido do topo por cada vínculo, devolver ao pai imediato resultado local e síntese dos descendentes, distinguindo pendência, parcial e terminal. Contar cada geração uma vez. Um prazo vencido não se converte em sucesso. Invalidar cache na troca de vínculo, geração ou capacidade. Ao encerrar, suspender novas operações, resolver ou cancelar pendências, liberar vínculos e ignorar respostas antigas. Recuperação exige nova validação da identidade. Teste discriminante com duas filhas de mesmo nome local em pais diferentes, uma reiniciada antes da resposta e a outra sem protocolo. Só o participante atual pode contribuir. O TODO integral continua exigível.

## FT-006, 017 a 023 e 025 · Seleção de entradas

| Perfil ou entrada lógica | Mapeamento exigido | Exclusão verificável |
|---|---|---|
| Vanilla JS, TS e Sass, cada qual sem framework | JS recebe configuração e elementos, TS expõe os tipos neutros equivalentes, Sass gera apresentação selecionada. | Sem Vite, JSX, reset da aplicação ou provider implícito. |
| Preact | Traduzir props para valores neutros, children em ordem para regiões, chave para identidade, ref para elemento local e listener para uma intenção. Desinscrever na desmontagem. | Sinais resolvidos só no adaptador. Preservar a fachada atual. |
| React | Mesmo mapeamento pela API do próprio renderizador. Reconciliar valor controlado após evento e repetir montagem sem duplicar inscrição. | Sem alias de Preact nem runtime compartilhado por acidente. |
| Vite puro, com React ou com Preact | Transmitir raízes, alvo e fases dos hooks ao mesmo contrato. | Cada execução instala apenas o peer selecionado. |
| Ícone manual ou Font Awesome | Resolver nome e conjunto explícito para um glifo. Nome funcional pertence ao controle. Em falha preservar texto ou alternativa visível e emitir diagnóstico. | Ícone decorativo não recebe segundo nome. Sem catálogo integral embutido. |
| Web Awesome | Ação, divulgação, painel e ícone admitem respectivamente botão/link, details com summary, região semântica e texto. | Sem registro automático global nem download em ausência do provider. |
| Zag.js | Mapear abertura, expansão, foco ativo, seleção e Escape para as intenções do titular. Uma fonte de estado e um retorno de foco. | Sem máquina paralela ou estado retido após desmontagem. |
| DaisyUI e Tailwind | Fundo, superfície, texto, ação e foco mapeiam para tokens semânticos locais. Classes de utilidade só no tema optante. | Retirar plugin, classes e reset sem perder estrutura, estado ou navegação. |

Cruzar cada ambiente aplicável com presença e ausência independentes de DaisyUI, Font Awesome, Web Awesome e Zag.js. São 16 seleções por ambiente antes de variar tema, formato e modo. Separar Tailwind isolado e integração com DaisyUI. Justificar combinações tecnicamente inaplicáveis por capacidade. Cada linha precisa de instalação independente e comparação com base nativa.

Reservar exportações explícitas por core, adapter, provider, theme e utility. Entrada raiz limitada ao núcleo. Subcaminhos por integração sem agregação implícita. Cada entrada aponta ao JS e declaração correspondentes, as de estilo ao CSS ou Sass apropriado. Publicar apenas saídas declaradas, tipos, manual e licenças. Peers de integração opcionais no pacote e necessários só ao perfil escolhido. Declarar efeitos de estilos e registros reais individualmente. Proibir a declaração indiscriminada de ausência de efeitos. Validar a lista efetiva no tarball.

## FT-004, 027 e 032 · Critérios de ensaio

Usar os [seis casos](estudo-composicao.md), o exemplo assimétrico, as 484 entradas e os [quatro contextos](prototipos/README.md). O alternador de §5 mantém o foco, nomeia a dimensão alterada, anuncia o estado escolhido e permite teclado e toque. Uma troca local não modifica a irmã. Capturar árvore, nome, ordem, retângulos, interseções, posição de foco e imagem por estado estabilizado. Fixar fontes, escala, conteúdo e movimento. Comparar estrutura e funções antes de avaliar diferenças de rasterização. Máscara apenas sobre elemento volátil identificado e nunca sobre foco, conteúdo ou controle. Reprovar qualquer perda de operação, leitura ou região, mesmo com pequena diferença visual.

Exigir casos positivo, negativo e de recuperação para toda regra pública aplicável. Mutantes críticos devem ser detectados individualmente, incluindo inverter o XOR, aceitar segundo centro, apagar classe de entrada, trocar escopo, duplicar evento, ignorar descarte e aceitar resposta expirada. Falha sobrevivente bloqueia aceite salvo equivalência demonstrada. Reportar contagens por contrato e perfil, inclusive ausentes, sem diluição em percentual global.

## FT-039 · Retorno e histórico

Classificar quebra de API, DOM contratado, estilo ou comportamento como mudança maior, ampliação compatível como menor e correção compatível como revisão. Prévia tem identificador próprio. Registrar antes da publicação versão, revisão, escopo, diferenças, depreciações, janela, migração, exemplos, formatos, evidências e hashes. Hook anterior valida pacote, autorização e referência de retorno. Hook posterior confirma bytes e consumo por versão. Em falha suspender promoção, manter histórico, apontar à última versão aceita e emitir correção com nova versão. Não reutilizar tag nem regravar artefato. A aprovação de Pages não autoriza release.

## FT-010, 012, 024 e 028 · Mapa de transição física

Aplicar ao [plano de raízes](adequacao-rcf-agents.md) a seguinte ordem de preservação. O mapa é a parte documental da tarefa de configuração.

1. Registrar a lista atual, grafo de entrada, arquivos sem alcance comprovado e hashes em cada revisão. Separar a demo de src/index.html, src/scripts/tsx e folhas exclusivas de src/scss/main para demo, conservando caminhos relativos internos. Antes do movimento confirmar aliases, import map, rotas de assets e base pública. Isolar casos comuns em fixtures e asserções em tests. Não descartar arquivos aparentemente órfãos pelo resultado de uma única entrada.
2. Classificar os oito módulos de estrutura em src/scripts/components entre core, componentes de layout e fachada Preact. Os outros dois têm destino externo já identificado. Manter a origem congelada até eliminar a dependência cruzada. Separar aparência comum de src/scss em themes. Manter tailwind.css restrito à integração selecionada.
3. Manter no produto, fora da configuração gerenciada, seleção de perfil, raiz, entrada, destino, exclusões, recursos, padrão, ordem de hooks e retorno. Separar índices gerados da fonte manual. Reconstruir cada saída a partir de raiz vazia. Exigir que cada import dinâmico seja resolvido por manifesto ou recusado com diagnóstico.
4. Auditar pares de dependências antes da troca. Preset Preact e plugin React são ferramentas de ambientes alternativos. Preact e sinais precisam de comprovação de isolamento. Famílias de ícones e integração React pertencem ao perfil escolhido. Ferramentas Sass, Vite, TypeScript e de testes não acompanham a página. Rastrear clsx, tailwind-merge e tailwind-variants no grafo emitido antes de reclassificá-los. Nenhuma alteração presumida a partir da seção devDependencies.
5. Validar cada transferência isoladamente contra o caminho anterior. Saídas lib, adapters, www, bundle e offline obedecem a §10. Voltar ao grafo e às entradas anteriores se qualquer consumidor perder resolução, comportamento ou recurso. O corte depende de alterações de configuração, aliases e fontes ainda não autorizadas neste ciclo.

O [inventário de oito módulos](inventario.md) registra tipos, opções de entrada e 400 combinações montadas no navegador. As 43 combinações dos dois controles estão no titular especializado.
