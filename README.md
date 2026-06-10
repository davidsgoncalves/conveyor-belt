# conveyor-belt

Pipeline runner com **isolamento de contexto por step** para Claude Code.

Cada passo da esteira roda como um subagent separado — recebe input, devolve output. O contexto principal só conhece o nome dos steps e a ordem; nunca carrega as instruções/skills internas dos steps que ainda não vai executar.

## Instalação

Copie `SKILL.md` para uma pasta de skills do Claude Code (por exemplo, `~/.claude/skills/conveyor-belt/SKILL.md` para uso global ou `.claude/skills/conveyor-belt/SKILL.md` no projeto).

## Uso

```
/cb <nome-da-esteira>
```

A esteira é resolvida a partir de `skills-config/conveyors/<nome>.md` no diretório atual (sobe até 3 níveis para cobrir monorepos).

### Formato de uma esteira

```markdown
---
name: <slug>
description: <o que essa esteira faz>
---

# <Título>

## Step 1 — <nome curto>
- mode: <inline | subagent | conveyor>   # opcional, default: subagent
- subagent_type: general-purpose   # exigido se mode: subagent
- conveyor: <sub-esteira>          # exigido se mode: conveyor
- skills: [skill-a, skill-b]   # opcional
- input: <descrição do que esse step recebe>
- output: <descrição do que esse step DEVE devolver>
- instructions: |
    <prompt completo do subagent>

## Step 2 — ...
```

O output do step anterior é anexado automaticamente ao prompt do próximo step como `--- previous step output ---`.

### Composição de esteiras (`mode: conveyor`)

Um step pode rodar **outra esteira** como sub-pipeline, passando adiante o output final dela. O `--- previous step output ---` do pai é injetado no Step 1 da sub-esteira, então a sub-esteira funciona nos dois modos sem flag: standalone (`/cb <sub-esteira>`) ela infere da conversa; chamada por outra esteira, ela recebe o input upstream. Recomendação: no máximo 1 nível de aninhamento (sem enforcement).

## Princípios

- **Isolamento**: cada step é uma chamada `Agent` separada. Nunca executar trabalho de step no contexto principal.
- **Não-interrupção**: roda até o fim sem perguntar. Pausa só em caso grave (operação destrutiva, credencial ausente, ambiguidade que muda o resultado final).
- **Sem improvisação**: se a esteira não existe, falha com mensagem clara — não inventa steps.
- **Composição**: `mode: conveyor` deixa uma esteira reusar outra como bloco. Recomendação de até 1 nível de aninhamento.

Veja `SKILL.md` para a especificação completa.
