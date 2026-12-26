# Extensão operacional local — Appmite

Esta extensão limita-se ao contexto operacional local do Appmite e permanece subordinada ao `AGENTS.md`, ao `RCF.md` e aos cenários gerenciados aplicáveis.

## Contexto do produto

- O repositório implementa uma biblioteca de interface reutilizável e sua demonstração Web Page Like.
- `RCF.md` é a especificação local subordinada ao RCF global; este arquivo não cria requisito, regra de negócio ou contrato arquitetural.
- `assets/ui.svg` é a fonte autoritativa do esqueleto visual, nos limites normatizados pelo RCF.
- Regras de blog, Jekyll, Minimal Mistakes, posts, conteúdo editorial e pipelines editoriais não se aplicam a este repositório.

## Limites locais

- Extensões locais não substituem nem duplicam `./.agents/core/`, `./.agents/meta/` ou `./.agents/scenarios/`.
- Mudança reutilizável de governança deve seguir a via upstream prevista pelo cenário gerenciado correspondente.
- O estado de execução permanece exclusivamente em `./.agents/continue.ia`; `handoff.md` permanece derivado.

## Revisão transversal obrigatória

Antes de criar, interpretar ou alterar qualquer RCF, consultar o [RCF global](https://github.com/Appmite/RCF-transversal/blob/dev/RCF.md) e os contratos locais envolvidos. Aplicar G1 em toda revisão. Registrar referência da base, impacto por repositório, deltas, evidências e pendências na [matriz](https://github.com/Appmite/RCF-transversal/blob/dev/IMPACTO.md). Bloquear o aceite até resolver conflitos, cobrir as dependências e verificar as adaptações pertinentes. Não propagar detalhes locais aos demais projetos. Manter governança operacional separada dos requisitos do produto.
